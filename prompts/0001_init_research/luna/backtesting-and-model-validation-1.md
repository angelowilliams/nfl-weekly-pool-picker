# Backtesting and Model Validation

## Executive recommendation

Evaluate the picker as a **sequential policy**, not as a collection of independently scored game predictions. For each historical week, reconstruct exactly what could have been known at the pick deadline, fit or update models using only earlier information, generate a distribution over opponents' picks and game outcomes, optimize the stated season-plus-weekly contest objective, and freeze the resulting picks. Then compare that frozen policy with predeclared baselines on both game-level probability quality and contest-level outcomes.

The primary estimate should be a rolling-origin (walk-forward) evaluation across all usable 2025–2026 weeks. An expanding-history version is the default when the goal is learning stable player behavior; a recent-window version is a prespecified sensitivity analysis for turnover and regime change. This follows the forecasting literature's recommendation to use rolling origins, recalibration, and multiple test periods rather than a single chronological split ([Tashman, 2000](https://doi.org/10.1016/S0169-2070(00)00065-0)). The sequential framing is also consistent with prequential evaluation: predictions are assessed in the order in which future observations arrive ([Dawid, 1984](https://doi.org/10.2307/2981683)).

The result should be reported as an uncertainty-bearing estimate of incremental expected value, not as proof of a profitable strategy. A single NFL season contains few weekly contests, and 155 entrants are not 155 independent replications of the strategy.

## 1. Define the point-in-time information set

Create an immutable “as-of” record for every game and every entrant-week. The information set for week `w` must include only values whose publication/availability timestamp is at or before the actual pick deadline (or a conservative cutoff chosen in advance). Store both the value and its timestamp/source. Relevant examples include:

* market moneylines, spreads, totals, and sportsbook/market consensus snapshots;
* injuries, inactive designations, weather, travel, rest, and schedule features available then;
* standings, prior results, team ratings, and season-to-date statistics through the prior completed game;
* entrant identities, prior submitted picks, prior scores, participation, and prior-season information only if it would truly have been available to the live picker;
* the tiebreaker target only as an outcome after the week ends—not the actual final score, closing line, or post-deadline injury report.

There should be an explicit “information barrier” test: no feature may be computed from a game result in the forecast week, later injury updates, closing odds when the intended strategy used an earlier snapshot, or the full-season entrant table. If the historical file contains only final/closing values, label the evaluation retrospective and do not call it a live backtest; run a conservative analysis using an earlier available snapshot or omit the feature.

Use one policy for deadlines, such as the latest scheduled game’s pick lock or the pool’s recorded lock time. For each game, retain a market snapshot at a fixed horizon (for example, 24 hours before the relevant kickoff) and, separately, a “last available before lock” snapshot. The former supports comparability; the latter estimates operational performance. Do not silently select whichever snapshot produces the better result.

## 2. Walk-forward design for 2025–2026

Let week `w` be a test period and let `D_<w` contain only weeks before `w`. At each origin:

1. Audit and freeze `D_<w` using the same schema and missing-data rules that would have been available live.
2. Fit game-probability, entrant-behavior, calibration, and payout/utility components on `D_<w` only.
3. Tune hyperparameters, cluster counts, shrinkage, ensemble weights, and decision thresholds only in an inner walk-forward validation within `D_<w`.
4. Produce probabilities for every game and, where relevant, a joint simulation of opponent picks and weekly tiebreak outcomes for week `w`.
5. Select the policy under the predeclared objective, emit the picks and score guess, and never revise them after seeing outcomes.
6. Append week `w` outcomes and eligible observations; move to `w+1`.

Use two predeclared training variants:

* **Expanding:** all prior weeks, with recency weighting or time-varying parameters learned only in the inner validation. This is the primary specification because early entrant behavior is scarce.
* **Rolling:** the most recent `L` weeks, with `L` selected from a small grid in nested validation (for example, a few candidate seasonal windows). This tests whether behavior and market relationships drift. Do not tune `L` on the final weekly outcomes.

The first weeks are cold-start tests, not reasons to borrow future data. Define an operational minimum-history rule and fallback hierarchy in advance: market-implied probabilities with vig removed; a simple historical/base-rate model; and a conservative opponent-pick prior (for example, market probability transformed toward the population pick rate). Report week 1 through the minimum-history horizon separately. If a model cannot be fit, its deterministic fallback must be recorded; excluding those weeks creates survivorship bias.

Because one season is short, also report “leave-one-week-block-out” robustness only as a secondary diagnostic. Random folds are generally inappropriate for a time-dependent deployment problem; time-series cross-validation requires care under serial dependence and nonstationarity ([Bergmeir, Hyndman, and Koo, 2018](https://doi.org/10.1016/j.csda.2017.11.003)).

## 3. What exactly is being evaluated

Maintain separate layers so a good game forecast is not confused with a good contest policy.

### Probability layer

For each game, retain the predicted home/away win probability, the market probability, and the realized binary outcome. Evaluate:

* **Log loss** (negative log likelihood), sensitive to confident errors;
* **Brier score** and Brier skill relative to the market/base-rate benchmark;
* reliability diagrams, calibration intercept/slope, and observed frequency by probability bin;
* discrimination (ROC-AUC) only as a secondary metric, since ranking games is not the contest objective;
* sharpness conditional on calibration, and calibration separately by favorite strength, week, and market snapshot.

Use proper scoring rules for probability comparison; a strategy should not gain credit merely by being overconfident. For finite samples, show binomial/ bootstrap intervals for calibration and avoid interpreting a visually perfect small bin as evidence. The Brier score's decomposition into reliability, resolution, and uncertainty is useful for diagnosing whether an improvement is calibration or genuine separation ([Murphy, 1973](https://doi.org/10.1175/1520-0450(1973)012%3C0595%3ANP%3E2.0.CO;2)).

### Pick layer

For the submitted picks, report weekly and season aggregates of correct picks, accuracy, favorite-underdog pick rate, upset picks, and expected win probability of selected teams. Compare picks to the market favorite and to a fixed favorite rule. Log a pick-level regret quantity: the realized point relative to the best alternative pick under the model's own probability, while keeping the realized outcome out of selection.

For opponent modeling, use proper scoring of each entrant-game pick as a binary forecast of the entrant's choice (not necessarily of the game outcome), Brier/log loss, top-choice accuracy, calibration of predicted pick frequencies, and held-out likelihood of the observed pick matrix. Evaluate clusters/archetypes on held-out weeks and stability (membership/centroid drift), not merely in-sample fit.

### Contest-policy layer

For each week, preserve the full simulated distribution—not only a point estimate—of:

* our weekly points and season-to-date points;
* weekly rank among all observed entrants and probability of being sole/ tied weekly winner;
* final season rank, probability of winning, top-k probability, and expected prize payout;
* expected entry/fee-adjusted profit (if the fee and payout rules are known);
* tiebreaker win probability, with the final-score guess generated before the actual final score.

Use the exact contest scoring and tie rules. If a weekly tie splits the stated prize, model split payouts; if rules award a discrete winner, use the recorded rule. Report expected payout and risk measures (standard deviation, lower quantiles, probability of losing the entry fee), not just expected points. The primary policy metric should be expected net payout, with season-win probability and weekly-win probability as decision-facing secondary metrics.

## 4. Baselines and ablations

Predeclare a ladder of baselines, each run through the same walk-forward clock:

1. always pick the market favorite (with a deterministic tie rule);
2. market probability pick, with no entrant-behavior model;
3. a season-history/base-rate model with no market input;
4. market plus a simple calibrated game model;
5. market plus opponent population pick frequencies;
6. the full stochastic opponent/utility policy;
7. a naïve “weekly-only” policy and a naïve “season-only” policy, to test the proposed tension directly.

Include ablations for no clustering, no recency weighting, no tiebreak optimization, and alternative market snapshots. Every baseline must receive the same information cutoff and have its own cold-start fallback. The crucial comparison is incremental out-of-sample payout/weekly-win EV versus market-favorite, not a comparison with an implausibly weak baseline.

## 5. Nested selection and leakage controls

All choices that can react to outcomes belong inside the training/validation history: feature selection, imputation, scaling, odds de-vig method, cluster number, player inclusion thresholds, recency window, model family, calibration method, Monte Carlo policy parameters, utility weights, and the threshold for making a contrarian pick. A final test week or test block must remain untouched until the policy is locked.

Do not fit a calibration map on the same forecasts used to claim calibration. Generate inner out-of-fold predictions, fit isotonic/logistic calibration there, and apply it to the outer test week. Recompute entrant features and clusters at each origin; assigning archetypes using the complete season leaks future picks. If player IDs disappear or new entrants appear, treat identity and history as time-varying—not as a complete-panel assumption.

Keep a machine-readable audit table with origin, cutoff, training rows, feature timestamps, model/configuration hash, selected policy, market snapshot ID, random seed, and output picks. Fail closed when a timestamp is absent. Never backfill a missing value from a later revision without recording the revision date.

## 6. Entrant turnover and dependence

The 155 observed entries are a changing population. Distinguish:

* returning entrants with usable prior picks;
* entrants new to the current season;
* entrants who skip weeks or enter late;
* duplicate/household entries if contest rules imply dependence.

At each week, evaluate on the entrants actually eligible for that week, and also on a fixed returning-entrant panel as a descriptive sensitivity analysis. Model the entrant population with partial pooling/shrinkage so a new entrant defaults toward population behavior rather than receiving an overfit personal archetype. Report entrant-weighted and week-weighted aggregates; a large field in one week must not dominate silently. For uncertainty, cluster resampling at the entrant and week levels where both sources of dependence matter.

The observed entrants' actual picks can be used as the realized field in a **retrospective counterfactual** only if the policy could have known that week's field before locking. Otherwise, simulate the field from the behavior model and label the result model-dependent. A useful paired analysis evaluates the same realized field under (a) our historical policy picks and (b) every baseline's picks, using common simulated game outcomes or the actual outcomes; this controls for the week/field difficulty when comparing policies.

## 7. Paired counterfactual and Monte Carlo evaluation

For each outer week, draw common random seeds for all policies. In each draw, sample game outcomes from the declared outcome model (or use the realized outcome for the factual score), sample opponent picks from the frozen opponent model when needed, apply exact scoring/ties, and calculate each policy's payout. Common random numbers make policy differences less noisy than independent simulations.

Separate three quantities that are often conflated:

* **Factual score:** our actual picks against the actual week outcomes and actual eligible field.
* **Model-implied EV:** expected payout integrating over game and opponent uncertainty at the lock time.
* **Counterfactual policy difference:** payout under our picks minus payout under a baseline on the same outcome/field draw.

Check Monte Carlo error by increasing draws until the confidence interval for the policy difference is materially smaller than the decision margin. Use antithetic/common draws where valid, and retain simulation seeds and draw counts. Simulation cannot repair leakage or a misspecified population model; it only propagates stated uncertainty.

## 8. Uncertainty with very few weeks

Weekly outcomes are few and highly variable. Report week-level paired differences, the mean difference, median, and distribution across weeks rather than only a pooled p-value. Use a moving-block or week-level bootstrap for season aggregates; if entrant-level resampling is used, preserve within-entrant dependence. Treat normal approximations as rough diagnostics. Bayesian posterior predictive intervals or a hierarchical model may be useful, but distinguish model-based intervals from design-based bootstrap intervals.

For a binary “won weekly prize” outcome, show an exact/binomial or beta-binomial interval and the number of opportunities. For season-win EV, show a simulation interval and a sensitivity range over plausible opponent/game probabilities. A result such as “+0.2 expected weekly wins” is not actionable if its interval spans materially negative and positive payout. Predeclare a practical threshold—for example, lower 95% bound on incremental expected net payout above zero and no material degradation in log loss/Brier skill—before deployment. A threshold is a decision rule, not a claim of statistical certainty.

## 9. Multiple testing and model/strategy selection

Searching many model families, windows, clusters, market snapshots, utility weights, and contrarian thresholds makes the best observed policy optimistic even if every individual backtest is honest. Keep an untouched final block (ideally a later season when available) for confirmation. During the current season, report the full candidate set and selection process, not just the winner.

For formal comparison against a benchmark, use a loss difference defined in advance and consider a reality-check or superior-predictive-ability procedure that accounts for searching over alternatives ([White, 2000](https://doi.org/10.1016/S0304-4076(00)00037-5); [Hansen, 2005](https://doi.org/10.1198/073500105000000063)). With only a few weeks, such tests have low power; failure to reject is not evidence of no edge. If many diagnostics are presented, clearly label exploratory findings and reserve confirmatory claims for predeclared endpoints. Do not repeatedly inspect final-week payout and then retune.

The model-selection target should be the actual deployment loss/utility, but guard against overfitting the contest's rare payout event by requiring a probability-quality floor and shrinkage toward the market baseline. A Pareto-style report—payout EV, weekly-win EV, season-win probability, log loss, and calibration—makes tradeoffs visible.

## 10. Minimum report for the 2025–2026 study

The final report should include: the exact deadline and snapshot policy; a week-by-week train/test diagram; the cold-start rule; all candidate models and inner-fold selection; baseline results; game probability scores and calibration plots; pick and upset rates; weekly rank/win/share/payout distributions; entrant turnover handling; paired policy differences; Monte Carlo error; uncertainty intervals; and every sensitivity analysis that was predeclared.

Use a “no hindsight” checklist before interpreting results:

* Could this value have been downloaded at the stated cutoff?
* Was this entrant present/eligible then?
* Were calibration, clusters, windows, and thresholds trained without the outer week?
* Was the score guess locked before the tiebreaker result?
* Were all compared policies evaluated on identical weeks, fields, and random draws?
* Were negative and null results retained?

The defensible conclusion after one season is therefore conditional: “Under this information cutoff, model-selection protocol, and opponent/game uncertainty model, the policy had estimated incremental EV of X relative to baseline, with interval Y–Z and these failure modes.” It should not be phrased as a guaranteed plus-EV strategy until a genuinely untouched future season or prospective paper-trading period confirms it.

## References

* [Dawid (1984), “Present Position and Potential Developments: Some Personal Views Statistical Theory—The Prequential Approach,” JRSS A](https://doi.org/10.2307/2981683).
* [Tashman (2000), “Out-of-sample tests of forecasting accuracy: an analysis and review,” International Journal of Forecasting](https://doi.org/10.1016/S0169-2070(00)00065-0).
* [Bergmeir, Hyndman & Koo (2018), “A note on the validity of cross-validation for evaluating autoregressive time series prediction,” CSDA](https://doi.org/10.1016/j.csda.2017.11.003).
* [Murphy (1973), “A new vector partition of the probability score,” Journal of Applied Meteorology](https://doi.org/10.1175/1520-0450(1973)012%3C0595%3ANP%3E2.0.CO;2).
* [White (2000), “A reality check for data snooping,” Econometrica](https://doi.org/10.1016/S0304-4076(00)00037-5).
* [Hansen (2005), “A test for superior predictive ability,” Journal of Business & Economic Statistics](https://doi.org/10.1198/073500105000000063).
