# Market odds and win-probability estimation

## Recommendation in brief

For a weekly pool, implement a timestamped market baseline before attempting a sophisticated team model. At the decision cutoff, ingest the latest pre-kickoff moneyline for each game from a multi-book historical/live feed, convert American prices to implied probabilities, remove the two-way overround, and aggregate across books with a robust median. Store the raw quotes, capture time, and source. Use this probability as the prior for the pool optimizer and retain a confidence/dispersion field. This is likely to improve pool EV more than adding another weak team feature: NFL markets incorporate injuries, weather, and late information that a small local model will otherwise miss. Historical NFL betting-market work finds that apparent inefficiency tends to dissipate out of sample [Gray & Gray, *Journal of Finance*](https://doi.org/10.1111/j.1540-6261.1997.tb01129.x).

## What must be defined

* **Decision time:** define one cutoff (for example, Thursday 12:00 ET, or the actual time the user submits picks). A quote is eligible only if its provider timestamp is at or before that cutoff; never use a later “closing” quote when evaluating an earlier decision. Keep both `observed_at_utc` and the provider's event/last-update timestamp, and convert all times to UTC internally. A late injury report can move a line, so a five-minute timestamp mismatch is material.
* **Event identity:** join by a stable game ID plus season/week/home/away teams. Normalize team abbreviations and handle venue changes, postponed games, and neutral-site games. Keep a snapshot even when one book has no quote; missingness is information about coverage, not a zero probability.
* **Outcome convention:** define `home_win = 1` (including overtime) and use the same convention in labels, calibration, and the pool. NFL games do not have a draw outcome in the pool, so moneyline is a two-outcome market.

## Source and archive choice (in implementation order)

1. **Historical backtest:** use a provider that exposes snapshots/line movement rather than only one closing number. The Odds API documents historical snapshots selected by a requested timestamp and includes NFL moneyline (`h2h`) markets [historical odds documentation](https://the-odds-api.com/historical-odds-data/). SportsDataIO explicitly describes opening, movement, closing prices, and timestamps [NFL workflow guide](https://sportsdata.io/developers/workflow-guide/nfl). These are appropriate paid options when reproducibility and broad book coverage matter.
2. **Low-cost baseline:** use nflverse for game IDs/results and any available schedule-line fields, but treat a single historical line as a validation/benchmark source rather than pretending it is a time-aligned consensus. nflverse documents its NFL packages and data downloads [nflverse](https://nflverse.nflverse.com/). A vendor such as ScoreTape advertises multi-book NFL moneylines back to 1999 [historical odds API documentation](https://scoretape.com/docs); validate retention, book coverage, timestamp semantics, and licensing before committing.
3. **Live operation:** cache provider responses and record retrieval time, HTTP/source metadata, quote status, and all books returned. Do not silently substitute a current quote for a missing historical snapshot. If no quote exists by cutoff, fall back to the most recent earlier quote and flag its age; reject it after a documented maximum staleness (e.g., 24 hours).

Archive the immutable raw payload plus a normalized table. At minimum: game ID, book, market, side, American price, provider timestamp, retrieval timestamp, cutoff, and source version. This makes a pick auditable and prevents look-ahead leakage in walk-forward tests.

## Minimal reliable probability pipeline

For each book's two-sided moneyline, convert American odds (a) to raw implied probability:

\[
q(a)=\begin{cases}100/(a+100)&a>0\\ -a/(-a+100)&a<0.\end{cases}
\]

For home/away raw probabilities (q_H,q_A), the ordinary proportional de-vig estimate is

\[
p_H=q_H/(q_H+q_A),\qquad p_A=1-p_H.
\]

The overround is (q_H+q_A-1). Store it and reject malformed markets (missing side, duplicate side, impossible price, or implausibly large hold). Proportional normalization is transparent and stable for the minimal system. Alternative adjustments matter mainly when the hold is unusually large or there is evidence of favorite-longshot bias: Clarke et al. compare multiplicative, power, and Shin adjustments across bookmaker data and report that the power method often performs best [“Adjusting bookmakers' odds”](https://outlier.bet/wp-content/uploads/2023/08/2017-clarke-adjusting_bookmakers_odds.pdf). Shin's method is a useful sensitivity analysis, not a reason to add complexity on day one.

Aggregate **after** de-vigging. At a cutoff, take the median (p_H) over eligible books (or a 10% trimmed mean with at least five books). Median prevents an outlier, stale quote, or unusually high hold from dominating. If book quality and liquidity metadata are available, use reliability weights learned only from prior seasons; otherwise equal weighting is less fragile. A sharp, low-hold book's latest quote can be retained as an additional feature, but should not be treated as independent evidence when other books follow it.

Output, per game:

`market_p_home`, `market_p_away`, `n_books`, `median_age_minutes`, `overround_median`, `p10/p90` (book dispersion), `source_ids`, and a `quality_flag`.

For fewer than two books, retain the quote but widen uncertainty and mark low quality. If only one side is available, do not invent the complement from a different timestamp; pair sides within a narrow time tolerance or use the last complete snapshot.

## Uncertainty and the meaning of “probability”

The median is an estimate of central market belief, not a distribution over future probabilities. Approximate quote uncertainty using (a) cross-book dispersion, (b) time drift around the cutoff, and (c) historical residual calibration by probability bin. A practical first version reports a bootstrap interval over books, clipped to a minimum width learned from past outcomes; a later version fits a beta distribution whose mean is the calibrated consensus and whose concentration decreases with dispersion, stale age, and low book count. Keep aleatoric game randomness separate from epistemic market uncertainty.

Do not infer that a 70% quote means a 70% chance in every subgroup without testing. Evaluate the actual binary outcome at the same decision horizon. Reliability diagrams compare predicted probability with observed frequency; Brier and log loss are proper scores, although Brier mixes calibration, resolution, and base-rate uncertainty [scikit-learn probability calibration guide](https://scikit-learn.org/stable/modules/calibration.html). Report calibration error by broad bins (e.g., 0.50–0.60, …, 0.90–1.00), season and favorite/underdog bucket, with bin counts and confidence intervals. Also report:

* log loss (penalizes confident misses), Brier score and its reliability/resolution decomposition;
* reliability slope/intercept and expected calibration error (ECE), with caution that ECE depends on binning;
* sharpness (distribution of probabilities), coverage of the uncertainty interval, and performance against a simple home-team/base-rate baseline;
* decision metrics: probability assigned to the selected team, expected pool survival, and regret versus hindsight—not accuracy alone.

Use rolling, season-forward evaluation. Fit any calibrator on earlier games only and freeze it for the next block. Isotonic calibration is flexible but can overfit small samples; sigmoid/Platt calibration is safer initially, while isotonic becomes reasonable with a large calibration sample [scikit-learn calibration methods](https://scikit-learn.org/stable/modules/calibration.html).

## Blending a market prior with a model

Start with market-only. Then add a model through a walk-forward logit blend:

\[
\operatorname{logit}(p)=\alpha+\beta\operatorname{logit}(p_{market})+\gamma\operatorname{logit}(p_{model}),
\]

with regularization and a separate calibration period. Constrain or shrink the market coefficient toward one; only reduce it when out-of-sample log loss/Brier and pool objective improve over multiple seasons. An even safer enhancement is a residual model predicting the market's errors from information known at cutoff (rest, quarterback status, weather), with strict availability timestamps. Never blend a model trained on closing lines with a decision-time market without correcting for the information gap.

Compare market-only, model-only, and blend by season and week. A small improvement in average log loss may not improve a knockout pool: prioritize correct ranking among plausible picks and tail probabilities for high-leverage choices. Use bootstrap or block bootstrap by season to avoid declaring victory from a few games.

## Correlation and pool simulation

For a single weekly pick, cross-game independence is usually an adequate first approximation: there is no shared game outcome. For a full-season pool, however, probabilities are conditional on common latent information (league scoring environment, weather regime, injury news quality), and the same team's strength appears in multiple weeks. More importantly, pool picks are a portfolio: survival and opponent behavior create strategic dependence even when game outcomes are conditionally independent.

Minimal system: simulate each selected game as an independent Bernoulli draw using calibrated (p), and use the optimizer's explicit team-use constraint. Later, add a latent team-strength or league-environment draw, and common shock scenarios for weather/injury uncertainty; validate whether this changes pick rankings before paying for a copula. Do not create artificial correlation merely because games occur in the same week.

## Monitoring and failure handling

Monitor daily and per week: quote freshness, missing-book rate, duplicate/invalid markets, overround distribution, book disagreement, probability range, source/API failures, and changes in book composition. Alert on a sudden shift in median age, a single book supplying most games, or consensus probabilities outside historical ranges. After games, append outcomes and calculate rolling calibration, log loss, Brier, and market-vs-blend residuals. Keep a data-quality dashboard separate from model-performance metrics.

When a provider fails, use the last valid complete snapshot only within the staleness policy and lower confidence; do not backfill with closing odds. Preserve a “no market” pathway (team/model prior plus uncertainty) so one missing feed does not crash the pool. Version the normalization and calibration code and retain the exact input snapshot used to generate submitted picks.

## Priority by likely pool EV impact

1. Correct cutoff timestamps, immutable snapshots, and no leakage.
2. Multi-book de-vigged consensus with freshness and quality flags.
3. Walk-forward calibration and proper scoring/decision evaluation.
4. A conservative market-plus-model blend only when it wins out of sample.
5. Uncertainty-aware ranking and sensitivity checks for close games.
6. Latent correlation and sophisticated vig methods; useful for research and simulation, but unlikely to beat the first four for a small weekly pool.

The cost tradeoff is straightforward: a paid timestamped multi-book archive buys coverage and reproducibility; a free/single-line archive is adequate for a prototype but cannot answer decision-time questions. Spend first on historical snapshots and clean joins, then on calibration and monitoring. Additional model features or correlation machinery should earn their cost through stable, walk-forward improvements in the pool's actual objective.
