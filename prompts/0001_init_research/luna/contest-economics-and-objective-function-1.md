# Contest economics and objective function

## Bottom line

The picker should optimize *contest payout*, not weekly points or game-by-game accuracy in isolation. The primary production objective should be a Monte Carlo estimate of expected net cash under the actual rules, with separate reporting for (a) weekly-prize EV, (b) season-prize EV, and (c) risk-adjusted utility. A weekly-specialist strategy is plausible, but only conditionally: it has an edge when opponents systematically compromise between objectives and when our model can forecast their picks well enough to exploit ownership without giving back too much win probability.

This report uses the project brief as the source of the pool-specific facts. The external citations below support general contest and forecasting principles; any numerical illustration or proposed rule is explicitly an assumption or recommendation.

## Known economics and immediate implications

The brief says there were 155 entries, fee `x` per entry, and a weekly winner received `7x`. The NFL regular season spans 18 weeks (each team plays 17 games), according to [NFL Football Operations](https://operations.nfl.com/gameday/nfl-schedule/creating-the-nfl-schedule). If there is one weekly award in every week, the nominal weekly allocation is `18 × 7x = 126x`; total entry revenue is `155x`. Thus, under the *assumption* that all entry revenue is paid out and there are no administrative costs or rollover, only `29x` remains for season prizes. That arithmetic is an important sanity check, not a claim about the pool's final rules. Confirm:

- whether the weekly payment really is `7x` in every one of 18 weeks;
- whether a tie is decided by the stated score tiebreaker or whether money is split;
- the season payout schedule and any unpaid/administrative portion;
- whether entries are allowed to win multiple weekly prizes; and
- the exact definition of “closer” (absolute total-score error, and what happens on an exact tie).

An entry fee paid at the start is a sunk cost for choosing among already-entered strategies. For ex-ante participation, however, the correct quantity is expected payout minus fee (and time/administration costs), not expected payout alone. For a second or additional entry, evaluate its incremental payout and its correlation with existing entries; a highly correlated duplicate adds less risk diversification than a genuinely distinct entry.

## Weekly EV versus season EV

Let `a` be a complete set of picks for week `w`, and let `Y_w(a, Z_w)` be its weekly points and `T_w(a, Z_w)` its tiebreak score, where `Z_w` is the vector of game outcomes and the final-game score. Let `O_w` denote the opponents' submitted picks. Define `R_w(a)` as the cash payout under the pool's tie rule. Then the weekly objective is:

`EV_week(a) = E_{Z_w,O_w}[R_w(a; Z_w,O_w)] - c_w`,

where `c_w` is zero for an already-paid season entry, or the relevant incremental cost for a new entry. If exactly one winner is selected by the tiebreaker and the prize is `7x`, then `R_w = 7x × 1{a wins the points-and-tiebreak ranking}`. If tied winners split money, replace the indicator with `1 / number_of_tied_winners`.

The season objective is a rank-based random variable, not the sum of expected weekly points. Let `S(a)` be total regular-season points and `R_season` the season payout according to the final ranking. Then:

`EV_season(a) = E_{Z_{1:18},O_{1:18}}[R_season(a; Z,O)]`.

The expectation must preserve dependencies across weeks: the same opponent archetype, the same model's pick bias, and the same entry's accumulated score affect season rank. Summing a weekly win probability is useful as a diagnostic, but is not equivalent to season payout EV.

The combined cash objective is:

`EV_cash(a) = EV_season(a) + Σ_w EV_week,w(a)`.

Use the actual season/weekly payout amounts rather than treating one season win as interchangeable with one weekly win. If the pool's “7x” means seven times the *entry fee* and `x` is also the season fee, the weekly prizes can dominate the nominal pot as the arithmetic above shows; this is precisely why payout verification is prerequisite to optimization.

## Risk preferences and objective selection

Cash EV is the correct objective for a risk-neutral decision-maker. A user who values a high chance of any return, dislikes a long losing streak, or has multiple correlated entries needs a utility or constraint. Recommended alternatives are:

1. **Expected utility:** maximize `E[u(R_total - fee)]`, with `u` agreed in advance. A concave `u` penalizes payout variance; run sensitivity over several reasonable curvature values rather than pretending one risk attitude is objective fact.
2. **Chance-constrained objective:** maximize `P(R_total ≥ target)` (for example, recovering fees), subject to a minimum `P(season top-k)` or expected payout. This is easy to explain but can be unstable when probabilities are estimated from limited history.
3. **Tail-aware objective:** maximize `EV_cash - λ·CVaR_α(loss)` or report EV alongside downside quantiles. This is useful if the user cannot tolerate a high probability of zero payout.
4. **Multiple-entry portfolio:** maximize expected utility of the sum of all entries, not each entry independently. Penalize or constrain pick overlap so “diversification” reflects outcome correlation, not merely different labels on the same favorites.

Kelly/log-growth is not the default here. The [Stanford Kelly overview](https://theory.stanford.edu/~blynn/pr/kelly.html) explains that Kelly is designed for repeated bets and maximizing expected log wealth. A fixed-fee, finite, rank-contest has nonstandard payoffs and no ability to resize a wager each week; use fractional Kelly only as an optional bankroll-risk analogy, never as the contest's primary objective.

Tournament evidence supports making risk conditional on the current state. In a two-player model, the leader tends to prefer safer actions while a trailing player has incentives to take more risk; the result depends on lead size and outcome correlation ([Harbring, Irlenbusch and others, *Journal of Economic Psychology*](https://www.sciencedirect.com/science/article/pii/S0167487009000348)). For this pool that implies a stateful policy: once our season rank is safely ahead, maximize preservation probability; when far behind, accept more contrarian variance. Do not hard-code “always contrarian” or “always chalk.”

## Can a weekly specialist create an edge?

Yes, but the edge is a contest-game edge, not a magical football-prediction edge. If most players blend season consistency with weekly upside, their picks may be more concentrated on high-probability favorites than a strategy tuned to maximize the probability of being uniquely (or decisively) first for that week. A specialist can exploit this by selecting a lower-probability team when its increase in distinctiveness and tie-win probability exceeds its accuracy loss.

For candidate pick set `a`, estimate:

`P_week_win(a) = Σ_z P(z) · P(a outranks all opponents | z)`,

and compare it with a market-accuracy baseline. The correct decision is not “pick the least popular team”; it is the candidate with the highest simulated payout. A useful decomposition is:

`P_week_win ≈ Σ_z P(z) × P(no opponent beats us on points, and we win the tiebreak | z)`.

The opponent distribution must include ownership/pick behavior, not just team win probabilities. When opponents' picks are highly correlated, an outcome where a consensus favorite loses can move many entries together and make a contrarian week valuable. When opponents already diversify, contrarianism mainly sacrifices point probability. Correlation therefore needs to be modeled explicitly, not inferred from independent player draws.

The weekly/season conflict can also be overstated. A single weekly specialist entry still accumulates all 18 weeks of points, so an aggressive weekly policy may damage season rank. Estimate the *incremental* weekly EV and the resulting season-EV loss relative to the baseline, then choose the policy on the combined payout objective. Compare a pure season policy, pure weekly policy, and a dynamic blend in out-of-sample backtests.

## Ties and the score tiebreaker

The project brief says weekly ties in points are decided by whose final-game score guess is closer to the true final score. This turns the tiebreak guess into a strategic continuous choice. It should be simulated as part of the entry, not appended after team picks. For every outcome simulation:

- calculate points;
- find all entries tied at the maximum;
- calculate absolute score error under the precise rule;
- select the closest (or split exactly as the rules say); and
- record the number of tied entries and payout share.

If the score guess does not affect points, choose a calibrated forecast of the final score conditional on the week’s game state, then consider whether avoiding a central/common guess has any value under the tie rule. Do not claim that a “unique” score is useful unless the rule rewards uniqueness; closeness rewards accuracy. If the tiebreak is only used after a point tie, its expected value is concentrated in near-frontier simulations, so optimizing it globally can be wasted effort.

Tie-breaking is economically material: a deterministic tie-break can make a nominally shared prize a winner-take-all prize. Contest research explicitly studies how the probability and design of tie-breaking affect strategic effort ([Goel and Goyal, “Optimal tie-breaking rules”](https://digitalcommons.isical.ac.in/journal-articles/3557/)). The implementation should therefore support both rule variants (winner by tiebreak; equal split) and report sensitivity.

## Forecast quality and calibration

Use market odds as an input belief, not as a guaranteed truth. For model evaluation, preserve probabilistic forecasts and assess calibration, log loss, and Brier score—not only realized point totals. Proper-scoring-rule theory gives a principled reason: a forecaster who minimizes expected strictly proper loss reports its believed probability; the Brier score is a canonical example ([Annual Review of Statistics, “Proper Scoring Rules for Estimation and Forecast Evaluation”](https://doi.org/10.1146/annurev-statistics-042424-050626)). This separates a genuinely useful probability model from a lucky weekly outcome.

For game outcomes, convert the market's prices to vig-free probabilities, retain uncertainty around the estimate, and test whether the market edge survives plausible calibration error. For opponent behavior, estimate a distribution over archetypes and ownership, then propagate parameter uncertainty in the Monte Carlo. A strategy that wins only under one fitted ownership distribution is not robust EV.

## Proposed implementation objective and reporting contract

The production optimizer should maximize:

`J(a) = E[ R_season(a) + Σ_w R_week,w(a) ] - λ·Risk(a)`,

where `Risk(a)` is either payout variance, a lower-tail loss measure, or a user-selected chance constraint. For a season-state policy, replace `a` with `π(state, week)` and evaluate the entire 18-week policy. Include fee costs only in the ex-ante participation report or incremental-entry comparison.

Every candidate should report:

- weekly win probability and weekly payout EV by week;
- season top-1/top-k probabilities, season payout EV, and total payout EV;
- expected points, points variance, and pick overlap with the simulated field;
- probability and expected share of tied weekly payouts;
- payout quantiles and probability of losing the fee;
- confidence intervals across simulation batches; and
- sensitivity to market calibration, opponent archetype mix, tie rule, and λ.

Use common random numbers when comparing candidate pick sets, so Monte Carlo noise does not masquerade as an edge. Hold out weeks or entire historical players when fitting opponent behavior. Report a baseline (independent market favorite picks) and a shrinkage/robust alternative; do not select a strategy on the same weeks used to tune it.

## Pitfalls and open questions

The largest pitfalls are payout ambiguity, optimizing realized points rather than rank/payout, treating opponent picks as independent, double-counting the weekly prize, leakage from using final game information unavailable at submission, and overfitting one season of 155 entries. Also beware that a market's favorite can be both the most accurate choice and the most commonly selected, while a contrarian choice can be badly underpriced in the simulation if ownership estimates are wrong.

Resolve these questions before declaring plus EV:

1. What are the exact season prizes, weekly number of prizes, and fee/payout accounting?
2. Are weekly ties always resolved by score, or can money be split? Is the tiebreak score the final game's combined score and is absolute error the metric?
3. Can one entry win multiple weekly prizes, and do unclaimed/late/invalid picks affect the field?
4. Are all 18 weeks scored identically, and are postponed/cancelled games handled specially?
5. Is the goal risk-neutral cash EV, probability of any payout, season title probability, or a specified utility?
6. Does the user submit one entry or a portfolio, and is entry count itself a decision?

Until these are answered, the defensible claim is conditional: specialization may create positive expected value against a predictable, compromise-seeking field, but it is not established by the prize ratio alone. The project should make that claim falsifiable through rule-accurate, out-of-sample payout simulation.

