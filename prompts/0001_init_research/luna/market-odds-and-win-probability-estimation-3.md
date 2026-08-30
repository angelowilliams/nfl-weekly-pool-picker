# Market odds and win-probability estimation

## Executive recommendation

For a survivor/pool picker, the target should be the **pre-kickoff probability that the selected team wins the game outright**, including overtime and excluding the possibility of a tie only if the product explicitly maps ties to a house rule. This is not the probability of covering a spread, nor the probability of winning a bet at a particular price. Keep those as separate targets.

Use a timestamped, reproducible market snapshot: preferably the latest widely available moneyline immediately before the pool's lock time (or a fixed number of hours before kickoff), with a separate closing snapshot for retrospective evaluation. Never use a closing price to make an earlier decision. Persist book, timestamp, market status, odds format, limit/availability, and game start time.

Convert each book's two-way moneyline to raw probabilities, remove the overround, then aggregate across books using a robust, liquidity-aware consensus. A sharp, stable consensus is the default prior; a bespoke team model should receive weight only when rolling, time-ordered validation demonstrates incremental proper-score skill after calibration and after accounting for market information already embedded in the odds.

## Probability target and notation

For game (g), let (Y_g=1) if team (A) wins outright and (0) otherwise. The forecast is

\[
p_g=P(Y_g=1\mid\mathcal I_{t_g}),
\]

where \(\mathcal I_{t_g}\) is information available at the decision timestamp. If a tie is possible and the pool treats it specially, retain a three-outcome distribution \((p_A,p_B,p_T)\) rather than silently renormalizing a two-way market.

For American moneyline (m), raw implied probability is

\[
q(m)=\begin{cases}100/(m+100),&m>0\\-m/(-m+100),&m<0.\end{cases}
\]

The sum \(Q=\sum_i q_i\) exceeds one because of bookmaker margin/overround. Odds-implied probabilities should therefore not be called “true” probabilities without a margin treatment; overround is explicitly documented in the sports-betting literature ([Cain, Law & Peel, 2003](https://doi.org/10.1111/1467-8586.00174)).

## Removing vig (de-vig)

For a two-way market with raw probabilities (q_A,q_B), implement and log at least these alternatives:

1. **Multiplicative (proportional):** \(p_i=q_i/(q_A+q_B)\). This is transparent and a good baseline.
2. **Additive:** \(p_i=q_i-(Q-1)/2\), clipped only as a last resort. It can become invalid for large margins or very asymmetric prices.
3. **Power:** choose \(k>0\) such that \(q_A^k+q_B^k=1\), then \(p_i=q_i^k\). Estimate (k) from a historical calibration set, not from the single game.
4. **Shin:** solve for the insider-trading parameter and use the resulting probabilities. It is defensible where informed-money asymmetry is plausible, but is more model-dependent.

There is no universally correct de-vig transform: bookmakers can shade prices by bettor preferences, risk, and exposure. The literature finds systematic favorite–longshot effects and bookmaker-specific patterns ([Cain, Law & Peel, 2003](https://doi.org/10.1111/1467-8586.00174); [Goto & Yamada, 2023](https://doi.org/10.1016/j.iref.2023.03.002)). Therefore choose the transform by **rolling out-of-sample log loss/Brier score**, stratified by favorite probability and margin. Do not select the method on the same season used to report performance.

Numerical policy: reject stale, suspended, malformed, or crossed prices; reject (p\notin[\epsilon,1-\epsilon]) with a documented small \(\epsilon\) (for example, (10^{-4})) before log scoring; retain the untrimmed value for audit.

## Snapshot timing and line movement

Maintain two distinct estimands:

* **Operational forecast:** market information available at pool lock (the only valid input for a pick).
* **Closing benchmark:** the last stable pre-kickoff consensus, used only for diagnosis and market-quality evaluation.

A line move is information, not an independent observation. Opening, midweek, and closing prices for one game are highly dependent and often reflect the same underlying news. Treating them as separate books will overstate effective sample size and produce overly narrow uncertainty. Record the full path if available, but use one snapshot per forecast decision; optionally add a “time-to-kickoff” feature only in a model trained with strictly time-ordered splits.

Closing-line value (CLV) is a useful secondary diagnostic: compare the operational fair price with the later closing fair price in log-odds or cents, but do not use CLV as a substitute for realized calibration. Market efficiency is empirical rather than axiomatic; a study of 41 bookmakers across European leagues found efficiency differed across markets ([Angelini & De Angelis, 2019](https://doi.org/10.1016/j.ijforecast.2018.07.008)). NFL-specific historical studies likewise evaluate opening/closing lines separately ([Song, Boulier & Stekler, 2007](https://doi.org/10.1016/j.ijforecast.2007.05.003)).

## Book aggregation and dependence

For each book (j), first de-vig to (p_{gj}). Recommended initial consensus:

\[
\operatorname{logit}(p_g^{M})=
\frac{\sum_j w_{gj}\operatorname{logit}(p_{gj})}{\sum_jw_{gj}},
\]

with weights based on predeclared reliability/liquidity and freshness, then robustly trimmed or median-aggregated. Log-odds averaging prevents a book near 0.50 from dominating merely due to arithmetic scale and keeps the aggregate in (0,1). A simpler normalized arithmetic mean is an acceptable baseline.

Avoid counting copied feeds, books using the same odds provider, or multiple updates from one book as independent. Cluster by operator/feed and cap each cluster's total weight. Estimate weights only from prior seasons, with shrinkage toward equal weights. A practical hierarchy is: exchange/sharp books and highly liquid consensus receive more weight; retail books contribute only when they add genuinely independent coverage. “Best price” is appropriate for a wagering decision, but **not** automatically for estimating the population probability.

Keep a dispersion statistic (weighted standard deviation of logit prices, or interquartile range). Wide dispersion should widen the reported interval and can trigger a “no confident edge” state rather than forcing a precise pick.

## Calibration, shrinkage, and uncertainty

Calibration means that games forecast near (p) win at approximately frequency (p); sharpness means concentration away from the base rate, subject to calibration. Gneiting and Raftery frame probabilistic forecasting as maximizing sharpness subject to calibration ([Gneiting & Raftery, 2007](https://doi.org/10.1111/j.1467-9868.2007.00587.x)).

Evaluate with:

* **Log loss:** \(-[Y\log p+(1-Y)\log(1-p)]\); highly sensitive to unjustified certainty.
* **Brier score:** \((p-Y)^2\); strictly proper and easier to interpret.
* Reliability diagram and calibration intercept/slope, with probability-integral or binomial confidence intervals; use adaptive bins or isotonic/spline plots rather than many sparse fixed bins.
* Discrimination (AUC or rank correlation) only as a supplement; accuracy and AUC do not validate probability magnitudes.
* Skill versus climatology (season/team-independent base rate), raw de-vig market, and closing consensus. Paired bootstrap by game/week gives uncertainty for score differences; block by season to respect temporal dependence.

Both Brier and logarithmic scores are strictly proper, so truthful probabilities optimize expected score ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437); [*Classifier calibration: a survey*, 2023](https://doi.org/10.1007/s10994-023-06336-7)). Use walk-forward evaluation: train/calibrate only on games before the test week, preserve the decision timestamp, and report season-by-season as well as pooled results.

Market and model probabilities are uncertain estimates, not facts. A useful operational interval combines (i) historical calibration uncertainty, (ii) book-to-book dispersion, and (iii) model parameter uncertainty. Use a bootstrap over prior games/books or a Bayesian logistic calibration model; report a central estimate plus 80/95% interval. Do not interpret a narrow interval from thousands of correlated quote updates as high confidence.

Shrink extreme values toward a season/team-neutral prior (\pi) in logit space:

\[
\operatorname{logit}(p^*)=\lambda\operatorname{logit}(p^M)+(1-\lambda)\operatorname{logit}(\pi),\quad0\le\lambda\le1.
\]

Set \(\lambda\) by rolling validation or a hierarchical model; lower it for stale, low-liquidity, high-dispersion, or early-season observations. This guards against de-vig artifacts and rare, overconfident tails.

## When to add a bespoke team model

Use a bespoke model only if it adds information not already priced: verified injury/availability timing, weather/venue effects, personnel matchups, or a carefully specified latent-strength process. First fit a market-only logistic calibration model; then test an incremental model such as

\[
\operatorname{logit}P(Y=1)=\alpha+\beta\operatorname{logit}(p^M)+\gamma z_{\text{team}}.
\]

The model earns production weight only if \(\gamma\) is stable across seasons, improves both log loss and Brier score (with uncertainty intervals excluding practically irrelevant gains), retains calibration, and survives ablations showing the gain is not merely leakage from closing odds. Otherwise it is likely re-learning the market or overfitting sparse team/injury features. Historical comparisons of NFL statistical, expert, and betting-line forecasts illustrate why apparent model complexity need not beat the market ([Song, Boulier & Stekler, 2007](https://doi.org/10.1016/j.ijforecast.2007.05.003)).

## Implementation priorities and tests

1. Define outright-win/tie semantics and a fixed decision timestamp; store immutable quote snapshots and source metadata.
2. Implement American/decimal conversion, market validation, and multiplicative de-vig with unit tests for symmetry, known odds, overround, and extreme prices.
3. Add additive/power/Shin transforms behind a versioned configuration; choose among them only by rolling proper-score validation.
4. Build clustered, freshness-aware consensus plus dispersion and missingness flags; compare median, arithmetic, and logit pooling.
5. Add walk-forward calibration (intercept/slope or isotonic with safeguards), shrinkage, and bootstrap/block-bootstrap intervals.
6. Benchmark operational forecasts against climatology, market-only, and closing consensus; maintain a per-season scorecard and calibration plot.
7. Only then test team-model residuals, with a locked pre-registration of features, cutoff, and success threshold.

## Failure modes to monitor

* Using closing odds to justify a pick made earlier (look-ahead leakage).
* Treating vig-inflated raw probabilities as fair probabilities.
* Applying proportional de-vig despite systematic favorite–longshot or book-specific bias.
* Double-counting correlated books, copied feeds, or repeated line updates.
* Confusing a best available betting price with an unbiased probability estimate.
* Ignoring voids, postponed games, ties, overtime, stale/suspended markets, or alternate market rules.
* Selecting de-vig, weights, calibration, or shrinkage on the test season.
* Reporting only hit rate/AUC and hiding poor tail log loss or calibration.
* Overfitting a bespoke team model to injuries, coach changes, or a single season.
* Understating uncertainty because quote count is large while effective information is small.
