# Tiebreaker Strategy and Score Modeling

## Executive recommendation

The tiebreaker should be treated as a secondary objective attached to the weekly pick portfolio, not as a reason to change a higher-EV win/loss pick. First obtain the contest's exact rule text: whether distance means absolute points, absolute total-score error, a team-by-team metric, or a lexicographic rule; whether ties can be shared; what happens on an exact tie; and whether the final game is also one of the ordinary picks. These details can change the optimal guess materially.

For an MVP, once the rules are confirmed:

1. Build a discrete joint distribution for the final game's home and away scores, anchored to market total and spread and calibrated to historical NFL score frequencies.
2. Estimate an opponent-guess distribution from prior submissions, with shrinkage toward a simple market-anchor baseline because the historical sample is small and may change by season.
3. Enumerate a bounded grid of legal integer score guesses (rather than optimize a continuous point estimate).
4. For each candidate, simulate the true score and opponent guesses, calculate the probability of being the unique winner and the probability of a shared win under the actual tie policy, and choose the candidate with maximum expected tiebreaker value.
5. Use a deterministic, documented fallback (market modal score or posterior median) when data are missing; log the entire forecast and decision for backtesting.

This is the best first version because the largest avoidable error is usually a misspecified scoring/tie rule or an uncalibrated opponent model, not a sophisticated score-generating model. A calibrated distribution is preferable to an overconfident point forecast: proper-forecasting theory says a predictive distribution should be evaluated as a distribution, using metrics such as log score, Brier score, or CRPS ([Gneiting and Raftery, 2007](https://doi.org/10.1198/016214506000001437)).

## 1. Formalize the decision problem

Let `Y=(H,A)` be the final game's actual integer score, `g=(h,a)` our legal guess, and `G_1,...,G_n` the guesses of other entrants. Let `d(g,Y)` be the contest's closeness loss. If all tied weekly point totals enter the tiebreaker, define a payoff from the official rule, for example:

`U(g,Y,G_1:n) = 1 / (# entrants attaining the minimum d among tied players)`

if the weekly prize is split, or `1{g attains the minimum}` if the prize is awarded jointly. If the prize is shared in proportion to the number of winners, expected weekly prize value is the weekly purse times `E[U]`. If the organizer instead chooses a winner by a secondary rule, encode that rule explicitly. Do not silently assume that “closest” means total-score absolute error.

If our weekly win probability is `p_week(g)` and the tiebreaker only matters conditional on a weekly point tie, the objective can be written as:

`EV(g, picks) = P(our picks win outright) + P(our picks tie for first) * E[U | weekly tie, g]`

(with prize weights as needed). In practice, pick selection and score-guess selection can be optimized sequentially for MVP, then jointly in an extension. A score guess cannot compensate for knowingly lowering the probability of a correct ordinary pick unless the incremental tiebreaker value exceeds that loss.

Required rule questions:

- Is distance `|h-H|+|a-A|`, `|(h+a)-(H+A)|`, Euclidean distance, or something else?
- Does the guess need to be a plausible football score or merely nonnegative integers? Are ties broken by total, winner, submission time, or another criterion?
- Is the final game an ordinary weekly pick? Does its outcome add to the point total before applying the tiebreaker?
- Are multiple closest entrants paid jointly, and how is a purse divided?
- Are postponed/cancelled games and overtime scores handled by the final score as recorded?

## 2. Market-implied score anchors

For a game with consensus closing (or decision-time) total `T` and home-team spread `s` (home minus away convention), the simple implied means are:

`mu_home = (T + s)/2`, `mu_away = (T - s)/2`.

The sign convention must be tested against known favorite/underdog labels. Store both the raw line and transformed means; never round these means before model fitting. A source showing the same decomposition is the [NFL implied season totals calculation](https://github.com/RMSummerlin/impliedseasontotals). Moneyline odds provide a separate win-probability anchor, after removing vig; they should check the score model's implied win probability rather than be mechanically added to it.

Use a line snapshot close to the user's submission deadline and retain opener, each update, and close. The close is generally a strong information baseline, but the decision-time line is what was actually available. Consensus dispersion (books, timestamp, and standard deviation) is useful as an uncertainty feature. Market anchors should be blended with historical team/offense/defense information only if out-of-sample testing demonstrates improvement; market odds are a high bar.

## 3. Discrete predictive distribution

Scores are nonnegative integers with structural dependence (pace, weather, game state, and shared turnovers). An MVP can use a bivariate count model:

- estimate marginal means from `mu_home, mu_away`;
- use a calibrated overdispersion parameter (negative binomial marginals are a reasonable candidate) and a modest dependence parameter;
- truncate scores at a high bound (for example, 70 points per team), then renormalize;
- calibrate the low-score and high-score cells against historical NFL games.

Do not claim Poisson is correct merely because scores are counts. Evidence for North American professional sports finds negative binomial models can fit overdispersed point totals and reports the NFL as only slightly worse under that model than alternatives ([Bayesian analysis of North American professional sports](https://pmc.ncbi.nlm.nih.gov/articles/PMC8283190/)). More elaborate options include a latent game-total/margin model, copulas, or an empirical residual distribution around market means. Select by rolling, season-separated validation, not in-sample likelihood.

For each simulated game, sample `Y` from the joint distribution, preserving correlation between total and margin. If using a total/margin decomposition, sample integer total and integer margin subject to parity and then map to `(H,A)`; this avoids impossible half-point score pairs. If using a score-cell table, directly assign probability to legal `(H,A)` cells. Model overtime consistently with the contest's “final score” convention.

The output must include not just a modal score but `P(Y=(h,a))`, total and margin distributions, and calibration diagnostics. Exact-score mode is a useful candidate, not automatically the optimal tiebreaker guess: against a concentrated opponent distribution, a nearby less-popular score can have greater unique-win probability.

## 4. Modeling opponents' guesses

The relevant opponent distribution is conditional on the population that reaches the tiebreaker, not necessarily all entries. With last season's submissions, estimate:

- a baseline histogram of `(h,a)` and of total/margin;
- archetype-conditioned distributions (market-followers, favorite-biased, round-number guessers, home-team biased, and persistent personal heuristics);
- hierarchical shrinkage by entrant and week, so one unusual guess is not overfit;
- late information effects, such as whether guesses were submitted before or after major injury/weather news, if timestamps exist.

Use a mixture rather than a single artificial “rational opponent”: `q = w*q_historical + (1-w)*q_behavioral_baseline`, with weights selected by rolling validation. A behavioral baseline should include heaping at round scores (20–17, 24–17, 27–24), market-centered values, and a small tail for arbitrary guesses. Preserve entrant-level correlations if people copy the same source or each other; an independent-draw approximation can materially understate shared outcomes.

If there are very few historical seasons, report uncertainty in `q` and avoid fine-grained archetypes. A robust sensitivity analysis should vary mixture weights and recalculate the selected guess. If the recommended guess changes across plausible opponent models, surface that instability rather than presenting false precision.

## 5. Conditional tie simulation and candidate enumeration

For every candidate `g`:

1. Draw or enumerate actual score `Y` from the calibrated discrete distribution.
2. Draw each opponent guess from `q` (or a correlated population model).
3. Compute every player's distance under the official metric.
4. Retain only simulations in which our weekly pick result is tied for the relevant point lead, if the tiebreaker is conditional on that event.
5. Apply the exact shared/unique winner rule and average payoff.

Monte Carlo is easy to extend, but exact enumeration is often feasible and preferable for the final game: a 71-by-71 score grid is only 5,041 actual cells, and candidate guesses can be limited to non-dominated cells within a sensible range. Enumerate all legal candidate guesses (or all cells with meaningful model mass plus behavioral cells), then calculate expected payoff using matrix operations. Use common random numbers across candidates to reduce simulation noise if Monte Carlo is used. Report confidence intervals or effective sample sizes and increase draws until the top candidates are separated by more than simulation error.

The “shared closest outcomes” case is essential. If two or more players have the same minimum distance, a strategy that maximizes the chance of being among the closest may be better than one that maximizes unique wins when the purse is split. Track at least: unique-win probability, tie-for-closest probability, expected share, expected number of co-winners, and probability of an exact score. Never collapse these to one metric without the payout rule.

## 6. Interaction with the final-game pick

If the final game is also one of the weekly win/loss picks, the actual outcome affects both the point total and the tiebreaker. The joint event must be simulated: `Y` determines whether our final-game pick is correct, weekly score, and score-guess loss. Conditional simulation that treats the weekly tie event as independent of `Y` can select the wrong score guess and the wrong game pick.

For MVP, enumerate each complete candidate pick set from the existing pool optimizer, and attach the best score guess (or a small set of robust guesses) to each. Calculate weekly prize EV with the same simulated game outcomes used for pick-set EV. A later joint optimizer can search over pick sets and score guesses together, including risk preferences for the season-long leaderboard. If the final game is not an ordinary pick, keep its score simulation coupled to other games only through shared latent factors (weather/pace/news) when data support that complexity.

## 7. Validation and monitoring

Use strictly time-ordered, season- or week-held-out backtests. Compare market anchor, empirical mode, independent Poisson, negative binomial, and the chosen joint model. Evaluate:

- log loss for exact score cells and score totals;
- Brier/reliability for win, total buckets, and margin buckets;
- CRPS or ranked probability score for total and margin distributions;
- calibration plots by probability bin and by favorite/underdog, total, venue, and weather;
- tiebreaker simulation EV using historical opponent guesses, with rule-faithful replay;
- sensitivity to line timestamp, vig removal, truncation, and opponent-mixture weights.

Proper scoring rules are appropriate for checking probabilistic forecasts, but contest EV is the ultimate decision metric; a model can improve log score while not changing the best legal guess. The paper by [Gneiting and Raftery](https://sites.stat.washington.edu/people/raftery/Research/PDF/Gneiting2007jasa.pdf) provides the theoretical basis. Monitor weekly drift in score residuals, market-vs-model mean error, calibration, opponent guess heaping, entrant participation, and the frequency of shared closest results. Trigger a fallback or wider uncertainty when line data are stale, a game is unusual, or the opponent sample is too small.

## 8. Prioritized roadmap and data contract

| Priority | Incremental weekly EV hypothesis | Complexity | Recommendation |
|---|---|---:|---|
| P0 | Correct rule encoding and shared-payout handling prevents systematic objective errors | Low | Implement first; require rule tests and hand-checked examples |
| P0 | Market total/spread provides a strong mean score anchor | Low | Implement with timestamped line snapshots and vig-aware moneyline check |
| P0 | Discrete calibrated score-cell distribution improves modal/nearby candidate choice | Medium | Implement bounded grid, empirical overdispersion, and held-out calibration |
| P0 | Historical opponent histogram beats assuming all opponents choose the mode | Low–Medium | Implement shrinkage mixture and round-number/heaping features |
| P0 | Conditional tie simulation aligns optimization with actual weekly prize EV | Medium | Implement exact enumeration where practical; include shared outcomes |
| P1 | Entrant archetypes and population correlation improve shared-win estimates | Medium–High | Add only after P0 stability and enough seasons/entries |
| P1 | Joint optimization of final-game pick and score guess captures dependence | High | Add when the final game is an ordinary pick and baseline logs support it |
| P2 | Weather/injury/news and dynamic line movement refine tails | High, fragile | Add only with timestamped historical availability and demonstrable lift |

Minimum data fields: contest rule version and payout split; week/game IDs; home/away teams; final score including overtime indicator; our pick set and score guess; every entrant's pick set and score guess; submission timestamp and revision history; weekly point totals; line source, spread, total, moneyline, timestamp, and vig/market dispersion; venue/roof; weather snapshot available at submission; and model version, random seed, candidate grid, distribution parameters, opponent mixture, selected action, and simulated EV intervals. The last group is needed for reproducible backtests and auditability.

## Bottom line

The MVP policy should maximize expected share of the tiebreaker prize under a rule-faithful discrete simulation, while leaving ordinary game picks unchanged unless the full joint EV calculation justifies a change. Market-implied means, calibrated integer score probabilities, opponent-guess shrinkage, and explicit shared-winner accounting are the highest-value components. Archetypes, correlations, and live news are extensions whose value should be earned in rolling out-of-sample tests.
