# Contest economics and objective function

## Recommendation

Build a rule-accurate, full-season payout simulator and make **expected net cash payout** its default optimization target.  Treat weekly specialization as a testable source of *relative* advantage, not as an established edge.  Until the pool's payout and tie rules are documented and an opponent-pick model beats a simple baseline out of sample, the appropriate production policy is market-probability picks with only robust, simulated payout-improving deviations—not a blanket underdog strategy.

This conclusion follows from the pool facts in the [project brief](../init.md): roughly 155 entries, one point per correct weekly pick, a `7x` weekly award, a final-game-score tiebreak, and a concurrent season contest.  The pool is therefore a repeated rank-order contest, not a collection of independent bets.  Points are an input to rank; rank and tie handling determine cash.

## Economics that must be settled first

Let `x` be the season entry fee, `N` the number of eligible entries, `B_w` the weekly purse, `b_r` the season prize paid to final rank `r`, and `C` any non-prize cost.  The supplied `N ≈ 155` and `B_w ≈ 7x` are not enough to determine a strategy.

Before optimizing, obtain and encode the written answers to these questions:

- Is `7x` gross payout or net profit, fixed or pot-dependent, and paid in every week?  Are multiple weekly places paid?
- What is the complete season-prize vector, including season ties, fees/reserves, refunds, no-shows, and eligibility?
- Does the final-score guess mean combined game score and absolute error?  Does it select a sole weekly winner, and what happens if it too ties?
- How are NFL game ties, postponed/cancelled games, late/missing picks, changes after lock, and Week 18 handled?
- Is this a single already-paid entry, a new-entry decision, or a portfolio of entries?

The budget arithmetic is a useful consistency check, not a fact about the pool: the NFL regular season has 18 weeks and each team plays 17 games ([NFL Football Operations](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule)).  If one fixed `7x` award is paid in all 18 weeks from the 155 entry fees, weekly awards total `126x`, leaving at most `29x` before costs for season prizes.  A different number means that at least one assumption about funding, timing, or the meaning of `7x` is wrong.

For an already-entered player, the fee is sunk when choosing this week's picks; do **not** subtract it again from every weekly choice.  Include it when deciding whether to enter ex ante, and include the incremental fee and correlation with existing entries when evaluating another entry.

## Objective and payout model

For policy `a` (all weekly team choices plus each tiebreak guess), let `Y` be season game outcomes and designated-game scores, `O` be opponents' submissions, and `θ` contain contest rules, market probabilities, and opponent-behavior parameters.  Let `W_w(a,Y,O;θ)` be the weekly payout and `V(a,Y,O;θ)` the season payout.  Net cash is

`X(a) = Σ_w W_w(a,Y,O;θ) + V(a,Y,O;θ) − x − C.`

The risk-neutral objective is

`a* = argmax_a E_θ E[X(a) | θ].`

This expectation deliberately includes both game randomness and uncertainty about the field and rules.  Report gross awards and net profit separately.

For example, with a weekly top-score group `L_w`, award-eligible group size `K_w`, and a split purse, the entrant's weekly payoff is

`W_w = B_w · 1{we are eligible in L_w}/K_w.`

If the stated score tiebreak produces a sole winner, `K_w = 1` after applying it; if an unresolved tie splits or rolls over, model that exact rule.  Thus `B_w × P(our score is maximal)` is generally wrong: the relevant quantity is expected award share.  Apply scoring first, then the score-tiebreak ranking, then any residual-tie rule.  The tiebreak guess is part of the action but has value only in point-tie states; choose it from a calibrated conditional score distribution, not merely to be unusual.

The season and weekly awards must be simulated jointly.  A pick today changes both this week's rank and the cumulative season table, so adding separately optimized one-week probabilities is not a valid season policy.

## Weekly specialization: conditional thesis

A less popular pick can improve weekly cash EV only when its loss in game-win probability is more than offset by increased expected payout share after considering the whole slate, all opponents, ties, and the season prize.  Its value is therefore the paired simulated difference

`Δ(a,b) = E[X(a)] − E[X(b)],`

not a generic “contrarianism” score.  A concentrated field creates leverage when a plausible upset separates the candidate from many otherwise similar entries; a diversified or accurately modeled field removes that leverage.  Picking several underdogs is also a joint tail-risk decision, not a collection of independent improvements.

The premise that other players compromise between weekly and season prizes is an empirical hypothesis.  Model entrants as a state-dependent mixture of, at minimum:

- market/accuracy followers;
- weekly-leverage seekers;
- season-preservers;
- heuristic or noisy players; and
- rank-responsive players whose aggression changes with week, cumulative standing, and remaining opportunity.

Estimate these behaviors using only information available at submission time.  A richer mixture earns its place only if it predicts held-out picks better than a market-favorite/simple-noise baseline using predictive likelihood or proper scoring rules.  Proper scoring rules are designed to assess probabilistic forecasts; market odds also require an explicit overround adjustment before use as probabilities ([Annals of Operations Research](https://link.springer.com/article/10.1007/s10479-022-04722-3)).  Do not interpret that general betting-market evidence as proof of an NFL forecasting edge.

The recommended policy is stateful only after validation: protecting a valuable season position or accepting variance when far behind can be rational under the specified payout function, but neither is a universal rule.  Report the weekly/season Pareto frontier alongside the cash-optimal policy.  If a user instead values season victory, frequent payouts, or downside protection more than dollars, make that preference explicit rather than imposing arbitrary 50/50 weekly/season weights.

## Risk, uncertainty, and information value

For a risk-neutral repeat player, expected net dollars is the primary decision rule.  Alongside it, report `P(X>0)`, probability of each weekly/season prize tier, payout quantiles, probability of no award, expected award share, and paired uncertainty intervals.  For a risk-sensitive user, optimize a declared alternative such as `E[u(W0 + X)]`, `E[X] − λ·CVaR_α(loss)`, or expected cash subject to `P(X<0) ≤ α`; vary the utility/risk parameter rather than presenting it as universal.  Kelly is not the default: this is a fixed-fee, finite rank contest, not a sequence of freely sized bets.

Separate aleatory game results from epistemic uncertainty in market calibration, opponent behavior, prize interpretation, and tie mechanics.  Compare candidate policies on common simulated draws, bootstrap/model-resample parameters, and report the probability that each policy beats the baseline.  Independent opponent draws from marginal pick rates can understate copying, consensus, and ties, so include correlated-field scenarios.

Prioritize information by whether it can change the choice.  Clarifying the season purse and tie protocol is likely higher value than fine-tuning a small behavioral coefficient.  Formally, value-of-information analysis measures the improvement from making a decision with reduced uncertainty; if no possible observation changes the action, its value is zero ([National Academies](https://www.nationalacademies.org/read/12568/chapter/7)).  Useful early VOI checks concern the written prize rules, visibility/timing of opponent picks, and late market updates.

## Implementation priorities

1. **Rules and accounting layer.**  Make purses, eligibility, scoring, tiebreak order, residual ties, and season rank payouts configuration—not assumptions in strategy code.  Add invariants that exactly allocate the configured purse in every tie case.
2. **Full-season payoff engine.**  Per simulation path: draw outcomes (and final score); generate correlated opponent submissions conditional on state; score all entries; apply weekly payouts; update season standings; then apply season payouts.  Its primitive output is the full payout distribution.
3. **Baseline-first comparison.**  Evaluate market-max-probability, simple historical-consensus, season-oriented, weekly-leverage, and combined-cash policies on identical draws.  Optimize the full weekly vector jointly, not game-by-game popularity penalties.
4. **Opponent model with discipline.**  Fit a deliberately small, state-aware archetype model; use rolling/held-out weeks and bootstrap entrants/weeks.  Prevent post-lock leakage from later lines, outcomes, standings, or submissions.
5. **Decision report.**  Show weekly EV, season EV, total net EV, rank/prize probabilities, payout quantiles, overlap/concentration, tie frequency/award share, paired confidence intervals, the Pareto frontier, and scenario results.  Track Brier/log loss and calibration separately from contest profit.

## Required sensitivity and falsification tests

Run at least: low/central/high season purses and winner-take-all versus top-`k`; score-tiebreak sole winner versus plausible split rules; active-field/attrition variants; independent, correlated-consensus, estimated-mixture, and adaptive/adversarial opponents; calibrated market probabilities plus shrinkage/error bands; and risk-neutral plus declared downside-sensitive objectives.  Stress the field model and probability model simultaneously rather than one at a time.

Regard weekly specialization as unsupported (and deploy the simpler baseline) if any of the following holds:

- payout/tie rules remain unknown enough to reverse the recommendation;
- its opponent model does not improve held-out pick prediction over the simple baseline;
- incremental **net** cash EV versus the best baseline has a lower paired confidence/credible bound at or below zero after practical/model error allowance;
- the advantage is driven by a single week, a single fitted archetype, or a particular unvalidated prize interpretation;
- modest probability-calibration or opponent-concentration changes erase it; or
- it raises sole-win probability but not expected award share after ties, or loses more season EV than it gains under the selected objective.

## Principal risks

The major risks are rule ambiguity, gross/net fee confusion, double-counting weekly costs, incorrect tie implementation, market-line leakage, treating market probabilities as truth, independent-field assumptions, opponent adaptation, overfitting one season of roughly 18 weekly observations, and selecting the best of many noisy Monte Carlo strategies.  The honest output may therefore be a transparent, calibrated high-accuracy picker with conditional weekly/season diagnostics—not a claim of durable plus EV.
