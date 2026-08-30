# Backtesting and Model Validation

## Recommendation

Treat the picker as a **sequential, weekly decision policy**, not merely a game-winner classifier.  Each historical week must be replayed using only information that was available when the pool card locked; the system then produces one immutable card (one winner per game plus a tiebreak score) before results are revealed.  After outcomes are appended, it may learn for the next week.  This is the appropriate prequential/rolling-origin framing for sequential forecasts ([Dawid, 1984](https://doi.org/10.2307/2981683); [Tashman, 2000](https://doi.org/10.1016/S0169-2070(00)00065-0)).

The desired output of the initial historical season is an auditable diagnostic replay, not a claim that the policy is profitable.  Roughly 18 weekly slates are too few and too dependent to establish a durable weekly-prize edge.  In particular, 155 entries in a single contest are not 155 independent repetitions of the proposed policy.

## Honest point-in-time replay

For every pool week `w`, define and freeze `cutoff_w`: the actual pool lock time, or a conservatively predeclared earlier time if that time cannot be recovered.  Build an immutable as-of record containing the source, publication/retrieval timestamp, raw value, and transformation for every input:

* scheduled games and rules in effect that season;
* market quotes (book/source, moneylines, timestamp, quote type), including the raw lines and the stated no-vig transformation;
* news, injuries, weather, standings, ratings, and season-to-date statistics available by the cutoff;
* entrants, their earlier cards, participation, and season state only insofar as those facts would have been observable then; and
* the actual winner and final-game score as post-lock outcomes only.

No feature may contain a final/closing line unavailable at lock, later injury or inactive news, a revised database value with no historical vintage, a season aggregate including the target week, a future entrant card, or a transformation fit using future rows.  A missing timestamp is a failed provenance check: exclude that feature from the primary replay, retain a reason code, and optionally examine it in a clearly labelled approximate/as-of sensitivity analysis.  Never backfill a missing line with a later one because it happens to help the result.

At each origin, the harness should: (1) filter inputs to `published_at <= cutoff_w`; (2) train, calibrate, cluster, and choose all settings with prior data only; (3) emit one card, score guess, probability set, simulation inputs, configuration hash, and random seed; (4) lock those artifacts; (5) reveal the week’s outcomes, score the actual pool rules, and append the newly observed history.  A rerun with the same data vintage, protocol, code/version hash, and seed should be reproducible.  A per-week append-only artifact plus a run manifest is more valuable than a retrospective leaderboard.

The pool scorer must implement the actual rule sequence: game points first, then the final-game score-distance tiebreak among those tied on points, then the pool’s documented residual-tie and prize-sharing rule.  If the historical final score or tie rule is unavailable, do not silently impute it; report points/rank only and mark payout conclusions unavailable.

## Folds, frozen choices, and cold starts

The unit of deployment and primary inferential cluster is a **week**, because games share a deadline, information environment, pool state, and one submitted card.  Use forward-only outer folds:

1. Choose a predeclared minimum history; early weeks are cold-start evaluations, not permission to borrow future data.
2. For outer test week or small contiguous week-block `w`, train only on weeks before `w`.
3. Inside that training history, use further rolling-origin splits to choose the small predeclared family of hyperparameters, calibration method, lookback, archetype count, shrinkage, utility weights, and contrarian threshold.
4. Freeze the selected configuration and test it once on `w`.

An expanding window is the primary specification: it best preserves scarce evidence about recurring entrants.  A fixed recent-window model is a secondary, predeclared drift sensitivity; its window length must be selected only in inner folds.  Do not use random game or row folds: they train on future context and manufacture precision for a time-ordered decision ([TimeSeriesSplit documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html); [Bergmeir, Hyndman & Koo, 2018](https://doi.org/10.1016/j.csda.2017.11.003)).  If data are published with a lag or labels overlap a boundary, use a prespecified gap/embargo and purge affected training observations.

Freeze a deterministic fallback hierarchy for insufficient data—e.g., de-vigged market probabilities, then a simple historical/home-field prior, and a shrinkage-to-population opponent prior.  Score those weeks rather than omitting them.  Recompute all scaling, imputation, feature rankings, player histories, and archetypes at each origin; a cluster learned from the complete season leaks later behavior.

Ideally, develop on several prior seasons, reserve a late contiguous block for final tuning, then lock the protocol and use a newer season untouched for confirmation.  If only the available season exists, every result is exploratory diagnostic replay; a repeatedly inspected tail is validation, not an independent test.  A prospective shadow season is the meaningful confirmation.

## Comparators and ablations

Run every comparator through the identical cutoff, eligible-game set, cold-start rule, ties, and (when simulated) opponent draws.  The minimum baseline ladder is:

1. **Market-favorite card:** select the higher de-vigged market probability with a deterministic tie rule.
2. **Market-only policy:** use market probabilities and the stated contest objective, but no entrant/archetype information.  This isolates the value of field modelling from market uncertainty alone.
3. **Simple historical-strength model:** a deliberately modest Elo/logistic or league/home-field model, with no market input.
4. **Popularity-aware heuristic:** market favorite by default, with a fixed, predeclared rule for a selective contrarian pick based on estimated ownership and win probability.
5. **Full policy:** calibrated game probabilities, entrant/popularity model, and stated weekly/season utility.

Include a random legal card as a lower sanity check.  A closing-information/complete-field oracle may be useful solely to quantify the benefit of unavailable information or expose suspicious performance; it is not deployable and must not be part of the primary comparison.  Compare the full policy with weekly-only and season-only objective versions to test the project’s core tradeoff.  Essential ablations remove, one at a time, market information, opponent model/clustering, recency weighting, calibration, tiebreak optimization, and each material feature family.  Each ablation must be rerun walk-forward, not refit on all weeks.

## Score the components separately from the contest

Keep an additive audit table by game and week: data vintage, model and market probabilities, outcome, calibration residual, selected side, and downstream rank/payout.  This prevents a lucky card from being mistaken for forecasting skill.

**Game forecasts.**  Report log loss and Brier score/skill relative to the de-vigged market and a simple base-rate model, alongside reliability diagrams with bin counts, calibration intercept/slope, and sharpness.  Logarithmic and quadratic scores are strictly proper: they discourage improving a score by overstating certainty ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)).  Break out performance by implied-probability band, favorite/underdog, home/away, week, and market snapshot.  Accuracy and ROC-AUC can be descriptive but are not primary evidence of probability quality.  Interpret calibration bins cautiously in a small sample; Murphy’s reliability/resolution/uncertainty decomposition is a useful diagnosis of Brier changes ([Murphy, 1973](https://doi.org/10.1175/1520-0450(1973)012%3C0595%3ANP%3E2.0.CO;2)).

**Entrant/field model.**  On held-out cards, score predicted side-selection probabilities using log loss or Brier score, compare predicted and observed ownership shares (MAE/RMSE and calibration), and check archetype stability and field concentration/entropy.  Model participation and churn separately from pick choice.  New or sparse-history entrants should shrink toward the contemporary population, rather than receive an overfit personal type.

**Card and contest.**  Per week report points, selected-team expected win probability, favorite/underdog and upset rate, rank/percentile, probability of sole versus shared first, payout distribution (including zero), expected payout, downside quantiles, and tiebreak contribution.  Across the season report points, final rank, total payout, and net payout after the documented fee.  Without a complete rule and payout ledger, call the result *model-implied payout/EV*, not realized financial EV.  Report points-only and full-tiebreak/payout results separately.

## Recorded field versus simulated field

These answer different questions and must never be conflated.

* **Recorded-field replay** uses the actual eligible entrants’ historical cards and actual game results.  It answers descriptively, “What would this locked card have earned in that recorded contest?”  It preserves real correlations, omissions, and pick concentration, but does not prove that the field would be unchanged if the strategy affected behaviour or was observable.
* **Simulated-field evaluation** is the decision-time scenario needed when that week’s opponent cards were unknown.  Sample participation, correlated cards, and tiebreak guesses from the frozen entrant model, conditional only on pre-lock data.  Its payout estimate is conditional on that model—not factual EV.

Validate a field simulator on held-out weeks against entry count, churn, ownership concentration, score/tie distributions, and individual choice probabilities.  Then report separate pessimistic, central, and alternative scenarios—for example market-like independent cards, correlated archetype mixtures, and concentrated-favorite fields.  A result that survives only one unvalidated field assumption is conditional evidence, not a general advantage.

For each week, compare all policies on common actual outcomes and the same bank of simulated opponent/tiebreak draws (common random numbers).  Retain seeds and draw counts, and increase simulations until Monte Carlo error on the paired payout difference is materially below the predeclared decision margin.  This reduces simulation noise; it cannot cure leakage or a misspecified field model.

## Limited-sample inference and search discipline

Report each week’s paired difference against each baseline, plus mean, median, cumulative value, and the across-week distribution.  Use a paired week/block bootstrap for uncertainty, preserving within-week dependence; entrant-level resampling, if used, must preserve repeated-entrant dependence.  A paired sign/permutation test is a transparent small-sample sensitivity check.  Diebold–Mariano-style loss comparisons may be secondary diagnostics, not decisive tests with approximately 18 dependent weekly losses ([Diebold & Mariano, 1995](https://doi.org/10.1080/07350015.1995.10524599)).  Distinguish historical sampling uncertainty from Monte Carlo simulation error, and show the number of weeks, games, entrants, and seasons behind every claim.

Before outcomes in a final holdout are inspected, write a dated protocol naming the primary estimand (recommended: paired incremental expected net payout versus market-only/favorite, under named field scenarios), one primary comparator, the cutoff/folds, fallbacks, metrics, tie conventions, uncertainty method, and practical decision threshold.  Retain a trial registry containing every candidate and informal analyst change.  Selection across model families, windows, snapshots, clusters, or utility weights makes the best observed result optimistic; use a new untouched period for confirmation and, for a fixed searched family, consider a max-statistic/block-bootstrap Reality Check or Superior Predictive Ability analysis ([White, 2000](https://doi.org/10.1111/1468-0262.00152); [Hansen, 2005](https://doi.org/10.1198/073500105000000063)).  These controls have low power in this sample and cannot rehabilitate a leaked backtest.

Predeclare a small claim hierarchy:

1. improved out-of-sample calibration/proper score;
2. improved card points or rank versus strong baselines;
3. higher payout probability or model-implied payout against the recorded/calibrated field;
4. positive economic EV robustly replicated in an untouched or prospective period.

Only the final claim justifies calling the strategy plus EV.  Null or wide-interval results are evidence of insufficient resolution, not proof of no edge.

Run falsification controls before interpretation: shuffled labels/outcomes within valid blocks, random cards matched for pick-rate where useful, deliberately future-shifted features, placebo cutoffs, and an unavailable closing-line oracle.  The normal pipeline should collapse under null controls, while the timestamp audit should flag intentional leakage.  If it does not, halt interpretation and investigate data lineage or scoring.

## Deployment gate and monitoring

**No-go** for money use if any required input lacks point-in-time provenance; any negative control shows unexplained skill; line acquisition at the declared cutoff cannot be replayed; results depend on one week, rule variant, source, or field scenario; the final test was used in tuning; or paired uncertainty includes material harm under plausible scenarios.

**Conditional go to shadow mode** requires reproducible locked artifacts with no cutoff violations, exercised missing-data fallbacks, calibrated game and ownership components with no material degradation versus market baselines, converged simulations, and positive paired contest results across most folds without a single-week driver.  These are operational criteria, not proof of profit.

Shadow mode should generate and timestamp cards at the real deadline, lock them before games, and add outcomes only after each week closes.  Use the same data access and fallbacks intended for live use.  Promote only if the locked prospective period meets its predeclared practical threshold and no material probability-quality or provenance failure occurs; otherwise fall back to the market-favorite card.  Continue weekly monitoring of data latency, missingness, calibration, entrant-model drift, simulation convergence, and realized baseline-relative performance, with a written rollback trigger for a cutoff breach or repeated calibration failure.

The defensible first conclusion may be: “the replay harness is valid, but an incremental contest edge has not yet been identified.”  That is a successful validation outcome and a sound basis for collecting the additional seasons or prospective shadow evidence needed for a stronger claim.
