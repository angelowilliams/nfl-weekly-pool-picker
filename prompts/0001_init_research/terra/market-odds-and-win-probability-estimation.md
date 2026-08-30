# Market odds and win-probability estimation

## Decision

Use a **time-aligned, multi-book, de-vigged moneyline consensus as the MVP forecast**. It estimates each team's probability of winning at the pool's actual pick deadline; it is not a claim to know the “true” probability and it is not a betting-price optimization. The probability then feeds the separate entrant-behavior and pool-prize simulation.

This ordering matters. A full-season NFL sample is small, books and quote updates are correlated, and a model can easily look better simply because it used a later price, a selectively surviving book, or a de-vig rule chosen after seeing results. Market-only, with honest uncertainty, is the appropriate production default until an extension proves incremental value in walk-forward testing.

## Define the estimand and information set

For game \(g\), team \(A\), and the pool lock time \(t_g\), forecast

\[
p_{g,A}=P(A\text{ wins under the pool's scoring rule}\mid\mathcal I_{t_g}).
\]

The lock is the real submission deadline, not an arbitrary “week start.” If the pool permits game-specific late changes, use a separate lock for each game; otherwise freeze one weekly snapshot. Store all times in UTC and retain the original timezone. A record is eligible only when its **source update time** is at or before the lock; retrieval time is retained as additional audit information, not substituted for source time.

Keep a separate closing consensus only for diagnostics. The documented Odds API endpoint exposes bookmaker `last_update`, event IDs, start time, and the `h2h` moneyline market; its historical endpoint returns a snapshot at or before a requested date. Those capabilities make a provider a candidate for this workflow, but do not prove complete historical book availability or eliminate the need to archive the raw response ([Odds API documentation](https://the-odds-api.com/liveapi/guides/v4/), [historical-data documentation](https://the-odds-api.com/historical-odds-data/)). A closing line incorporates later injury/news information whenever the pool locks earlier, so using it as a feature is look-ahead leakage.

The target must match pool rules. Confirm whether “pick a winner” gives no point on a tied NFL game, treats it as a push, or uses another house rule. If it is not simply a team-win label, retain the necessary third outcome rather than silently treating one team as the loser. Likewise define postponement/cancellation handling before backtesting.

## MVP probability pipeline

### 1. Preserve auditable raw quotes

For every candidate quote retain immutable raw payload plus normalized fields: provider and provider version, event ID, home/away teams, scheduled kickoff, bookmaker and feed/ownership cluster, market and settlement convention, both American prices, source update time, retrieval/snapshot time, status, and cutoff used. Maintain an explicit per-game state: `observed`, `stale`, `suspended`, `unavailable`, or `invalid`.

Reject a quote with a missing side, duplicate side, invalid/zero price, team/event mismatch, unknown time zone, post-cutoff timestamp, or incompatible settlement rule. Do not forward-fill from after a cutoff, interpolate across it, or fabricate the complementary side from a different timestamp. Retain rejected rows and reasons for audit.

### 2. Convert and remove the book's margin

For American moneyline \(a\), first calculate its margin-inclusive implied probability:

\[
q(a)=
\begin{cases}
100/(a+100), & a>0\\
|a|/(|a|+100), & a<0.
\end{cases}
\]

For a complete two-sided quote, \(Q=q_H+q_A\) and \(Q-1\) is the overround. Raw \(q\) values are not fair win probabilities because they normally sum to more than one. The transparent MVP de-vig rule is proportional normalization:

\[
p_{H,b}=q_{H,b}/(q_{H,b}+q_{A,b}),\qquad p_{A,b}=1-p_{H,b}.
\]

Log raw values, \(Q\), and the transformed probabilities. Proportional normalization is a convention—not a discovery of truth—so it is an especially suitable baseline. Literature on odds transformations finds that performance varies by context and bookmaker rather than establishing a universal correction ([Štrumbelj, 2014](https://www.sciencedirect.com/science/article/pii/S0169207014000533)).

### 3. Aggregate only contemporaneous, independent-enough quotes

De-vig **within each book before aggregation**. At the cutoff, group quotes in a narrow declared simultaneity window and collapse books that share an odds feed/ownership into clusters. Use the median of cluster-level \(p_H\) as the MVP consensus; a trimmed mean or logit-scale weighted mean is a predeclared sensitivity variant, not a data-mined replacement.

Record `n_clusters`, quote ages, median overround, source IDs, and cross-cluster dispersion (IQR or logit-scale standard deviation). Require at least two current independent clusters for a normal-quality consensus. With one or a stale quote, return a low-quality forecast with a wider interval and a documented fallback; do not manufacture confidence. A “sharp” or exchange price may be a useful reference feature, but it cannot be treated as independent from books that follow it, nor is a best available price automatically a population-probability estimate.

### 4. Report uncertainty, not false precision

The point consensus is an estimate. Its uncertainty should combine cross-cluster disagreement, quote age/coverage, variation across approved de-vig rules, and historical calibration error. In the MVP, use a conservative bootstrap of clusters and historical residuals, preserving games/weeks as blocks; output an 80% or 95% interval and a quality flag. For pool simulation, draw whole-week residual/market scenarios where possible rather than independent per-book draws, which would make correlated feeds look like many independent observations.

Separate this epistemic uncertainty from game randomness: a calibrated 0.70 team still loses about 30% of the time. If a contrarian pick wins only because an implausibly narrow point estimate is used, the optimizer is creating fake EV.

## Calibration and evaluation

Evaluate at the same deadline horizon used for the picks. Use time-ordered, walk-forward splits: fit a calibration or any tuning parameter on prior games only, freeze it for the next week/block, then score it. Never select sources, weights, de-vig method, a calibrator, or a shrinkage level on the season being reported as test performance.

Primary measures are binary Brier score \((p-y)^2\) and log loss \(-[y\log p+(1-y)\log(1-p)]\), supplemented by calibration intercept/slope, reliability diagrams with bin counts and uncertainty intervals, and sharpness. Proper scoring rules assess probability quality, whereas hit rate/AUC can conceal poor probability magnitudes; this calibration-versus-sharpness distinction is foundational in probabilistic forecasting ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)). Compare market consensus against climatology/home-rate, raw no-vig alternatives, and (diagnostically only) the later close. Report results by season, probability bin, favorite/underdog, home/away, quote age, book coverage, and missingness.

Use paired/block bootstrap confidence intervals by game week (and by source cluster when resampling quotes). One season cannot reliably identify a favorite–longshot correction or a best bookmaker. The direction of favorite–longshot bias varies by market design and evidence base; it is a hypothesis to test, not a default adjustment ([Cortis, 2021](https://www.mdpi.com/2227-9091/9/1/22)).

## De-vig, calibration, and model blending: escalation path

| Stage | Put into production | Required evidence before advancing |
|---|---|---|
| MVP | Proportional de-vig per valid book; cluster median at the deadline; quality flags and uncertainty; market-only probabilities. | Provenance/time-travel audit and adequate predeclared coverage. |
| Validate | Parallel proportional, additive, power, and Shin outputs; median vs trimmed/logit pooling; a simple prior fallback. Do **not** optimize the current pick from whichever variant looks best. | Rolling Brier/log-loss, reliability, and rank stability across variants. |
| Calibrate | A strongly regularized logistic calibration/shrinkage toward a historical base rate, trained only on earlier seasons/weeks. Prefer this over flexible isotonic calibration while data are sparse. | Repeated held-out improvement in both proper scores without worse tail reliability. |
| Blend | Regularized, time-frozen market-plus-model blend, e.g. \(\operatorname{logit}(p)=\alpha+\beta\operatorname{logit}(p_M)+\gamma\operatorname{logit}(p_{model})\). | Incremental, stable out-of-sample improvement over market-only after feature-availability and closing-line leakage audits. |

Do not promote Shin, power, or a favorite–longshot transformation because it produces the highest historical pool return. Their parameters allocate an unobserved margin and are especially vulnerable to small-sample selection. Treat approved variants as an uncertainty envelope until a predeclared rolling comparison supports one. Similarly, a football model only earns weight if it contains information genuinely available at the cutoff and improves both calibration and proper scores; models built from late injuries, closing prices, or market-derived inputs are generally re-learning or leaking the market.

## Fake-EV threat model and mandatory diagnostics

An apparent pool edge is not credible unless it survives the following checks.

* **Time travel:** remove every post-lock record and regenerate historical features/picks. A later line move must not alter a prior result. Run cutoff-minus/plus 15–60-minute and realistic collection-latency sensitivities.
* **Availability and survivorship:** score a fixed, predeclared accessible book panel separately from all available quotes; show coverage and missingness. Do not select the historical “best” book or a book added to the feed later because it flatters the backtest.
* **Dependence:** cluster copied/white-label feeds, cap cluster weight, and bootstrap by week/cluster. Ten books following one market maker are not ten confirmations.
* **Margin specification:** repeat results across predeclared de-vig transforms and source subsets. An improvement that exists only under one ex post-selected transform fails.
* **Staleness and outliers:** vary the maximum age; remove or down-weight stale/suspended quotes under a fixed rule; show trimmed and untrimmed results. Do not delete a losing outlier after outcomes are known.
* **Missing data:** compare complete cases, conservative fallbacks, and no-imputation results. Gaps are likely informative; no hidden forward fill.
* **Placebos:** shift odds by a week or permute entrant archetypes. Any persistent “edge” after destroying temporal/game alignment signals leakage or a downstream artifact.
* **Decision robustness:** propagate probability and parameter uncertainty through the entrant/pool simulation. Report median and lower-tail weekly-prize EV, candidate-pick rank stability, and regret versus the simple highest-probability-pick baseline—not just the most favorable Monte Carlo mean.

## Acceptance gates and operating policy

Do not call the picker plus-EV unless it passes all of these gates:

1. **Provenance:** every feature is traceable to raw source, book/cluster, timestamps, timezone, cutoff, status, and transformation version; unresolved clock ambiguity rejects the record.
2. **Coverage:** the predeclared minimum current independent-cluster coverage is met, with stale/unavailable games visible. Otherwise use the conservative fallback or decline the market estimate.
3. **Forecast quality:** walk-forward Brier/log loss and reliability are at least no worse than the market-only baseline within predeclared practical tolerance, with block-bootstrap uncertainty.
4. **Robustness:** any claimed downstream EV survives time, fixed-panel, cluster-dependence, de-vig, and missingness stress tests. Report lower-tail results rather than only the winning specification.
5. **Decision relevance:** the gain is measured against the pool's actual baseline strategy and conservative probability ensemble, not inferred from sportsbook payout, closing-line movement, or a price the user could not access.
6. **Reproducibility and drift:** archive the exact snapshot/configuration behind every submitted pick; monitor weekly freshness, coverage, overround, dispersion, calibration, and blend weights. Freeze or revert to market-only when a data-quality or calibration control breaches.

The recommended first release is therefore intentionally modest: reliable deadline snapshots, proportional per-book de-vigging, cluster-robust median consensus, honest uncertainty, and walk-forward calibration reporting. The likely opportunity for this pool is downstream—modeling entrants who balance weekly and season prizes—not pretending a fragile probability transformation has beaten an NFL market.
