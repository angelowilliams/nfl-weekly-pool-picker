# Backtesting and Model Validation

## Bottom line

Build a deterministic historical-replay harness before tuning the Monte Carlo strategy. For each historical week, reconstruct exactly what was knowable at the pick deadline, fit only on earlier weeks, generate a distribution over the proposed pick card and simulated opponents, and score the frozen decisions against the actual results. The first deliverable should be an auditable table of week-level predictions, not a claim of positive EV. One season (roughly 18 weekly observations and about 270 games) is useful for finding data and logic bugs, but is far too small to establish a durable edge in weekly prizes.

This is a prequential/rolling-origin design: sequential probability forecasts are evaluated on future observations, the setting described by Dawid's prequential approach ([Dawid, 1984](https://doi.org/10.2307/2981683)). Time-ordered splitting is also recommended by the [scikit-learn `TimeSeriesSplit` documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html), which warns that ordinary cross-validation can train on the future and test on the past. Hyndman's [rolling-origin `tsCV` reference](https://pkg.robjhyndman.com/forecast/reference/tsCV.html) is a useful implementation analogue.

## MVP replay harness

Represent each game and each pool week with immutable timestamps and IDs. At minimum, retain: season/week, game ID, home/away, actual winner, the market snapshot (book, timestamp, moneyline, and source), injury/news features available by the deadline, submitted player cards, and the score-tiebreak outcome. Normalize moneylines to implied probabilities and remove vig within each two-way market; retain the raw lines so the transformation is reproducible.

For each replayed week `w`:

1. Set an explicit `cutoff_w` (the actual submission deadline, or a conservative fixed time before the first kickoff). Filter every input by `published_at <= cutoff_w`; never use closing lines, post-cutoff injury reports, final player cards, or a season-end player label.
2. Fit the player-archetype/popularity model and any probability calibration using weeks `< w` only. If no earlier pool history exists, use a documented prior and mark the week as cold-start rather than silently training on it.
3. Produce (a) game win probabilities, (b) a proposed card, and (c) a seeded Monte Carlo sample of opponent cards and tiebreak guesses. Store the random seed and all inputs. Use the same simulated opponent draws for every strategy compared in that week.
4. Reveal actual winners and the last-game score, then calculate game points, weekly rank/ties, season cumulative points, and the stated score-distance tiebreak. A weekly winner can be represented as 1 (sole winner), fractional `1/n` (if the $7x weekly purse is split), or the pool's actual rule; report the convention.
5. Append only realized outcomes to the history, advance to `w+1`, and repeat. Do not refit retrospectively after seeing all weeks for the headline result.

Implement a `ReplayResult`/parquet-or-JSON artifact per week plus a concise run manifest. A rerun with the same data version, code version, cutoff policy, and seed must be byte-for-byte or numerically identical. Keep a “not available at cutoff” reason for every missing feature; missingness should not be repaired with future information.

## Folds, cutoffs, and model-selection discipline

Use three layers when there is enough history:

* **Development folds:** expanding-window rolling origin, with one test week at a time (or a two-to-four-week block to reduce dependence). Example: train weeks 1–6, test 7; train 1–7, test 8; etc. A fixed-length rolling window can be a secondary comparison for regime change.
* **Selection/validation tail:** reserve the latest contiguous 3–5 weeks for choosing a small number of predeclared design choices (calibration, popularity shrinkage, window length). Never use this tail to advertise final performance.
* **Final pseudo-live holdout:** keep the last 3–5 weeks untouched until the design is frozen. With only one season, call all of these “diagnostic replay,” not independent confirmation; a second season or future live season is the real holdout.

The fold unit must be a week, not an individual game, because games in a week share deadline information and the action is one card. A game-level metric may pool observations for precision, but uncertainty and rank inference should preserve weekly clusters. If using a gap, place it between the final training week and test week to model delayed data publication; [TimeSeriesSplit's `gap` parameter](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html) documents this purpose. Freeze a cutoff matrix that says when lines, picks, injury status, and archetype labels become available. If a source's timestamp cannot be verified, exclude it from the primary result and include it only in a clearly labeled sensitivity run.

Every tuning decision must be nested inside a training/validation fold. Do not select a strategy because it won the same weeks used to estimate archetypes, fit calibration, choose Monte Carlo temperature, or select a favorable random seed. Fix seeds in advance and average over a modest seed set only as a secondary stability check.

## Baselines that must be hard to beat

Report all baselines on the identical weeks, game availability, cutoff, and opponent draws:

1. **Favorite card:** choose the higher no-vig market probability in every game, with a deterministic tie rule. This is the simplest forecast and an important sanity check.
2. **Market-probability sampling:** independently sample each game winner from the no-vig market probabilities, optionally sample several cards and select by the same objective as the proposed model. This tests whether a claimed improvement comes merely from expressing market uncertainty.
3. **Popularity-aware heuristic:** choose the market favorite unless its estimated pool pick share exceeds a predeclared threshold; in that case choose the underdog only when the estimated win-probability gap and simulated field concentration satisfy fixed rules. Use shrinkage to a neutral prior when observed player counts are small.
4. **Historical modal card / majority pick:** where historical cards are available by cutoff, select the most popular side; otherwise fall back to the favorite. This isolates the value of observed crowd behavior.
5. **Oracle diagnostic (not a deployable baseline):** a card informed by final/closing information can quantify the ceiling and expose leakage, but must never enter the primary comparison.

Include a no-skill random card as a lower sanity check. Baselines should use the same tiebreak policy; otherwise the contest comparison is confounded.

## Metrics: components and end-to-end outcomes

Separate forecast quality from contest utility.

**Game-probability components.** For each game and week report log loss (with clipped probabilities only for numerical safety), Brier score, accuracy, favorite accuracy, calibration by probability bin, and sharpness (distribution of predicted probabilities). The Brier score is a proper probability score; Murphy's classic discussion covers skill-score use ([Murphy, 1973](https://journals.ametsoc.org/view/journals/apme/12/1/1520-0450_1973_012_0215_hassfp_2_0_co_2.xml)). Compare calibration and discrimination to the market, not only raw accuracy. Also report probability error by favorite/underdog, home/away, and implied-probability bands.

**Player-behavior components.** On held-out cards, measure per-game side-share MAE/RMSE, Brier/log loss for each player's chosen side where a probabilistic model exists, archetype assignment stability, entropy/concentration of the simulated field, and calibration of predicted ownership (predicted share versus realized share). State the denominator and omit impossible “observed” quantities when a player's card was not available at that cutoff.

**Card and contest metrics.** Per week report card wins, points (correct games), regret versus the best hindsight card, percentile/rank among actual entries and simulated entries, probability of sole or tied weekly first, expected weekly payout, and payout variance. Across the season report total points, final rank, probability of winning under the modeled field, cumulative payout, and maximum drawdown. For the stated score tiebreak, report the absolute last-game score error and rank changes attributable to the tiebreak. EV must be stated relative to entry fee and an explicitly documented payout-splitting rule; without a complete field and payout ledger, report “model-implied EV,” not realized financial EV.

## Paired scenarios and Monte Carlo reuse

The random field is a major source of variance. For every week and seed, draw one common random-number bank of opponent cards, ownership states, and tiebreak guesses. Evaluate the proposed strategy and every baseline against that exact bank; compare paired differences in points, rank, win probability, and payout. This greatly reduces simulation noise and makes an ablation comparison meaningful. Use common actual game outcomes too: each strategy sees the same revealed winners. Publish seed IDs and the number of draws, and verify convergence by increasing draws until the weekly win-probability interval changes less than a predeclared tolerance.

Do not let the proposed strategy sample a different number or easier subset of opponents. If opponent behavior is estimated rather than observed, run scenarios (independent market-like field, popularity-concentrated field, and archetype mixture) and report results separately. A strategy that wins only under one unvalidated field model has conditional, not general, evidence.

## Confidence and honest small-sample reporting

Report week-clustered paired differences, not just aggregate means. Use a paired bootstrap over weeks (resampling whole weeks) for median/mean points and payout differences, and a permutation/sign test on per-week paired differences as a distribution-light check. For weekly win events, give Wilson or exact binomial intervals; for simulated probabilities, give Monte Carlo intervals and distinguish them from historical uncertainty. For calibration, show reliability plots with counts per bin and avoid bins with only one or two games.

With one season, intervals will be wide and weeks are not independent (injury regimes, schedules, and market conditions recur). Avoid “statistically significant” rhetoric based on hundreds of correlated games. Report the number of weeks, games, entries, and unique seasons behind each claim; include all weeks, not just weeks in which the model was eligible. A positive mean payout with a confidence interval spanning zero is an inconclusive result, not evidence of plus EV. Pre-register the primary metric, holdout, and decision rule before looking at the final tail.

## Robustness and ablation suite (in implementation order)

1. **Data/cutoff checks:** perturb the cutoff earlier and later; remove each source; verify no post-cutoff timestamps; test missing lines, postponed games, ties, and duplicate player IDs.
2. **Market checks:** raw versus no-vig probabilities; alternate books or consensus; stale-line filtering; favorite-only fallback.
3. **Model checks:** market only; market plus player ownership; each archetype feature family removed in turn; shrinkage strength; expanding versus fixed window; calibration on/off.
4. **Objective checks:** points-only card selection versus weekly-win probability versus payout EV; alternative ownership concentration and tie-splitting assumptions; tiebreak policy on/off.
5. **Simulation checks:** seeds, draw count, common-random-number reuse, opponent mixture, and correlation structure among picks. Confirm that any edge survives paired comparisons and is not a single-week outlier.

Preserve a model card for each run: intended use, cutoff, training weeks, features, exclusions, hyperparameters, seeds, baselines, primary/secondary metrics, and known failure cases. A small table of per-week deltas is more informative than a single season total.

## Live shadow-deployment gate

Before entering money, run at least one full season (or the longest available period) in shadow mode: generate and timestamp the card at the real deadline, lock it, and record what would have been submitted. Require all of the following as operational gates, not guarantees of profit:

* zero detected cutoff violations and reproducible reruns;
* no material degradation versus the favorite and market-sampling baselines on the predeclared probability metric;
* ownership and probability calibration acceptable in every major probability band, with no single week driving the result;
* paired contest deltas positive in the direction of the objective across most folds, while explicitly tolerating an interval that remains inconclusive;
* Monte Carlo convergence, alerting, and missing-data fallbacks exercised successfully;
* a written stop rule (for example, revert to favorite card after a cutoff breach or repeated calibration failure).

Shadow results should update priors only after the week closes; no live tuning based on the same week's outcome. Even after passing, cap exposure and preserve the favorite card as a safe fallback. The defensible MVP conclusion may simply be “replay harness validated, strategic edge not yet identified.” That is valuable progress and the appropriate conclusion when the sample cannot resolve a small advantage.

## Source notes

* A. P. Dawid, “Present Position and Potential Developments: Some Personal Views Statistical Theory: The Prequential Approach,” *JRSS A* (1984), [DOI](https://doi.org/10.2307/2981683).
* scikit-learn developers, [`TimeSeriesSplit` API documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html).
* Rob J. Hyndman, [`tsCV`: time-series cross-validation / rolling forecast origin](https://pkg.robjhyndman.com/forecast/reference/tsCV.html).
* A. H. Murphy, “Hedging and Skill Scores for Probability Forecasts,” *Journal of Applied Meteorology* (1973), [publisher page](https://journals.ametsoc.org/view/journals/apme/12/1/1520-0450_1973_012_0215_hassfp_2_0_co_2.xml).
