# Tiebreaker strategy and score modeling: model-risk review

## Scope and bottom line

The tiebreaker should be treated as a contingent, low-frequency ranking rule. First establish exactly which number is ranked (combined final points, margin, a particular game, or something else), when it is recorded, and how ties are resolved. Only then should a score model be considered. A transparent historical baseline plus a conservative, pre-specified adjustment is generally safer than optimizing a complex score model on a handful of prior tiebreaks.

The NFL's rules are not a substitute for the pool's rules. The current [NFL Rulebook](https://operations.nfl.com/media/ntif5hxb/2025-nfl-rulebook-final.pdf) and official [game-book guidance](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books) should be used to define the authoritative final score, including overtime and any correction. Pool administrators should confirm their own cutoff and source in writing.

## Rule and target ambiguity (must resolve before modeling)

- Confirm whether the target is the final combined score (`home + away`), regulation-only score, a margin, or a designated game/contest total. Do not infer this from column names or examples.
- Confirm whether overtime points count, and how a postponed, cancelled, forfeited, rescheduled, or corrected game is handled. NFL overtime procedures have changed over time; the [2025 rules](https://operations.nfl.com/media/ntif5hxb/2025-nfl-rulebook-final.pdf) are versioned evidence, not proof of the pool's historical convention.
- Specify the timestamp/version used: pre-kickoff line, announced final, or later official correction. Preserve an audit trail to the official game book.
- Define equality and ranking precisely (absolute error versus closest without exceeding; first submitted versus shared place; integer versus decimal guesses). A strategy cannot be evaluated until these are fixed.
- Confirm whether multiple entries by one person are allowed, whether late edits count, and whether a guess can be duplicated. These mechanics can dominate “strategy.”

If any rule is unresolved, report a rule-conditional answer (one result per plausible interpretation) and mark the tiebreak recommendation provisional. Do not silently choose the interpretation that makes a model look best.

## Main model-risk concerns

### Misspecification and changing totals

NFL scoring environments, pace, weather, personnel, officiating, and overtime rules change. A single stationary Normal/Poisson model for total points can be badly misspecified: score totals are discrete, overdispersed, and affected by game state; the two team scores are correlated. Use an interpretable distribution (or an empirical/bootstrap predictive distribution), test residuals and calibration by season/regime, and include a versioned rule/regime indicator when there is enough data. Never extrapolate a historical mean without a sensitivity range.

### Sparse tiebreak observations

There may be few observed tiebreaks relative to the number of plausible features (season, week, favorite, weather, line, submitter behavior). A low sample cannot identify tails, regime shifts, or individual-specific effects. Point estimates should be accompanied by bootstrap or Bayesian intervals, and shrink toward a broad league baseline. If uncertainty intervals overlap, prefer the simpler baseline.

### Rounding, heaping, and digit preference

People often report round totals (multiples of 5 or 10), and some pool interfaces may enforce integer guesses. This creates a mixture of behavioral guess distribution and football outcome distribution; treating guesses as independent continuous observations can produce false precision. Measure the mass at round numbers, model guesses as integer/rounded, and evaluate exact rule-relevant outcomes (absolute error and rank), not only RMSE. [Anchoring meta-analysis](https://pubsonline.informs.org/doi/10.1287/mnsc.2023.03238) documents that arbitrary numeric anchors can shift judgments, a plausible mechanism for correlated/heaped guesses.

### Correlated guesses and common information

Opponents may copy public totals, use the same sportsbook line, or anchor on the previous winner. Their guesses are therefore not independent draws. Estimate the empirical distribution of *distinct information clusters* (identical/near-identical guesses, submitter, week, or visible ordering) and use cluster/block bootstrap where feasible. If opponent guesses are observed only after submission, do not treat them as available features at decision time.

### Selection bias among top scorers

Evaluating only winners/top scorers conditions on an extreme order statistic. The apparently “best” heuristic can be the one that benefited from noise, and its observed edge will regress toward the mean. This is the winner's-curse problem described in [Andrews, Kitagawa & McCrary, “Inference on Winners”](https://academic.oup.com/qje/article/139/1/305/7276491) and the resampling correction literature ([Andrews et al., “projack”](https://academic.oup.com/biostatistics/article/17/1/54/1743740)). Evaluate every eligible entry or use a pre-registered, held-out period; never tune on the top few outcomes and then claim out-of-sample skill.

### Over-optimizing a low-frequency event

If a tiebreak is rarely decisive, a small expected improvement in tiebreak rank may not justify added complexity, operational risk, or degraded primary picks. Multiple candidate transformations (weather buckets, quantile blends, offsets, round-number rules) create implicit multiple comparisons. Require an out-of-sample gain that survives reasonable specification choices and uncertainty—not merely the best backtest score.

## Robust baseline and validation protocol

1. **Rule-locked baseline.** Use the historical median (or a lightly recency-weighted median) of the correctly defined target, with a documented tie policy. Compare against a season/era median and a market-total baseline if that information is legitimately available at cutoff.
2. **Distribution first.** Produce a predictive interval and a point guess from the baseline; do not imply that a point forecast is certain. For a probabilistic model, use proper scoring rules and calibration checks. [Gneiting & Raftery](https://www.tandfonline.com/doi/abs/10.1198/016214506000001437) explain why strictly proper scores reward truthful predictive distributions; [Gneiting et al.](https://rss.onlinelibrary.wiley.com/doi/10.1111/j.1467-9868.2007.00587.x) describe calibration and sharpness diagnostics.
3. **Time-respecting validation.** Use rolling-origin or season-held-out evaluation. Freeze all feature and rule choices before the test period. Random folds can leak common season information and overstate performance.
4. **Decision metric.** Evaluate the actual pool objective (probability of being closest / expected tiebreak rank), plus absolute error and calibration as diagnostics. Report uncertainty via a block bootstrap over weeks/seasons and a sensitivity table for overtime inclusion, rounding, recency weight, and candidate target definitions.
5. **Complexity gate.** Add a feature/model only if its pre-specified held-out improvement exceeds a practical threshold: e.g., at least 1 percentage point absolute increase in simulated probability of winning the tiebreak (or a clearly material expected-rank gain), with the lower confidence bound above zero across plausible rule/rounding specifications. If the tiebreak is rare or the sample is too small to estimate that threshold, use the baseline.

Do not use a model selected by minimizing training error. The [Elements of Statistical Learning model-assessment chapter](https://hastie.su.domains/ElemStatLearn/) emphasizes independent-data assessment because training performance is optimistic after model selection.

## Incomplete historical opponent guesses: fallback policy

Label each historical row as complete, partial, or unknown; do not impute an opponent's guess as if it were observed. For a complete row, calculate the exact rank under the locked rules. For a partial row, report bounds: best/worst possible rank given the missing guesses, and optionally a sensitivity simulation from a *pre-specified* opponent-guess distribution. For unknown rows, exclude from direct opponent-behavior estimation but retain verified football outcomes for the outcome model.

Use multiple imputation only if the missingness mechanism and predictors are defensible; repeat the full ranking calculation across imputations and report the range. If conclusions change across plausible imputations, state that no reliable tiebreak edge is identified. A conservative operational fallback is the rule-locked baseline, rounded according to the interface, with no opponent-specific targeting. Do not use current-week opponent guesses unless the pool explicitly makes them visible before lock and the procedure is documented.

## Minimum deliverables before deployment

- Written pool rule, source, timestamp, overtime/correction policy, and tie/rounding policy.
- A baseline-versus-complex-model table with time-held-out results, confidence intervals, and sensitivity to target definition and regime.
- Counts of complete/partial/unknown opponent guesses, duplicate/round-number frequencies, and dependence diagnostics.
- A pre-registered complexity gate and a fallback value if data are missing or the gate fails.

Given the likely low frequency of decisive tiebreaks, the default recommendation is: lock the rule, use a robust recency-aware median/market-total baseline, apply no opponent-specific optimization unless complete data demonstrate a stable held-out benefit, and preserve uncertainty rather than manufacturing a precise score.
