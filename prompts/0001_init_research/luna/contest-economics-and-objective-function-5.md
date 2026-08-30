# Contest economics and objective function

## Bottom line

The picker should optimize **expected net monetary payoff conditional on an explicit contest-rules model**, not “most correct picks,” and should report a distribution of outcomes rather than a single Monte Carlo EV. The natural objective is:

\[
 a^* = \arg\max_{a\in A} E_\theta E_{Y,Z\mid\theta,a}[U(W(a,Y,Z))],
\]

where (a) is the complete weekly pick set (including the score tiebreak guess), (Y) is the game-result vector, (Z) is opponents’ picks and behavior, and \(\theta\) contains win probabilities, opponent archetype parameters, payout rules, and any fee/prize uncertainty. For a risk-neutral player, (U(W)=W), giving expected net profit. For a player who cannot tolerate a low-probability loss, use a declared utility or a constraint (for example, maximize EV subject to (P(W<0)\leq q)). Do not silently mix these objectives.

This framing matters because the contest is a rank-order tournament, not 16 independent bets. A pick’s value depends on the joint field: the probability of earning points, the probability others earn the same points, the prize split under ties, and whether the pick preserves or sacrifices season equity. Tournament research finds that prize spreads affect risk-taking incentives and that participants respond to the incentives implied by the prize structure ([Lee, *Prize and Risk-Taking Strategy in Tournaments*](https://ssrn.com/abstract=603525); [Rosen, *The Distribution of Prizes in a Match-Play Tournament*](https://ssrn.com/abstract=336280)).

## 1. Make the money model explicit before optimizing

Let:

* (x): entry fee;
* (N=155): entries (verify whether this includes our entry);
* (B_w=7x): weekly prize pool, if “7x” means seven entry fees;
* (B_s): season prize pool, currently unknown;
* (T_w), (T_s): tie-sharing rules for weekly and season prizes;
* (C): any non-prize fee, administration deduction, or charity allocation;
* (W_a): payout for action (a).

For a fixed scenario, net profit is (W_a-x) (or (W_a-x-C) if fees are additional). If the weekly prize is exactly (7x), its total amount does **not** depend on (N); (N) primarily changes the chance of beating the field. If instead “7x” is a multiplier of the total pot or a winner’s award, model that separately—this ambiguity can dominate every optimization result.

The season prize should be parameterized, not guessed. Useful scenarios include:

* fixed (B_s\in\{b_1,b_2,\ldots\});
* (B_s=rNx) for an unknown pot fraction (r);
* winner-take-all, top-(k), or proportional rank payouts;
* ties split equally, ties use a secondary rule, or ties roll over.

Publish both gross EV and net EV. A strategy is not +EV merely because its expected award exceeds zero; it is +EV only if (E[W_a-x-C]>0), relative to the relevant alternative (including not entering).

## 2. A payoff engine for 155 entries

For simulation draw one season outcome (Y), then draw each opponent’s pick vector (Z_j) from the behavioral model. Score every entry:

\[
S_i=\sum_{g=1}^{G}1\{P_{ig}=Y_g\}.
\]

For the weekly contest, let (M_w=\max_i S_{iw}), and let (K_w=\{i:S_{iw}=M_w\}). If ties split the pot, entry (i)’s weekly payout is:

\[
W_{iw}=B_w\frac{1\{i\in K_w\}}{|K_w|}.
\]

If the score guess is used as a sequential tiebreak, replace equal-score splitting by a ranking function based on absolute score error (and specify what happens when errors also tie). If the rule says the closest guess wins all or part of the pot, simulate the actual score, not a generic “random tiebreak.” The guess affects money only on the branch where points tie, so its marginal EV is usually small but can be measurable in a 155-entry field.

For a season payout, use the same construction over total season scores, with the exact tie policy. The total payoff is:

\[
W_a=W_{aw}+W_{as};\qquad \Pi_a=W_a-x-C.
\]

Estimate (E[\Pi_a]), (P(\Pi_a>0)), (P(\Pi_a<0)), payout quantiles, weekly-win probability, season-win probability, and covariance between weekly and season awards. Report Monte Carlo confidence intervals (or standard errors) for all strategy comparisons; a small EV difference without an interval is not evidence of an edge.

The 155-entry field makes “contrarian” valuable only through rank effects. A less popular team can improve the chance of being sole leader conditional on winning, but it lowers the unconditional chance of scoring the point. Optimize the full simulated field payoff, not a hand-built penalty for popularity. Opponent picks are dependent (shared information, office discussions, copied consensus), so independent draws from per-player marginals can materially understate ties and concentration.

## 3. Two contests imply a multi-objective problem

The weekly and season contests are distinct objectives. A weighted score such as

\[
J_\lambda(a)=\lambda E[W_{aw}]+(1-\lambda)E[W_{as}]-x
\]

is acceptable only when (lambda) has a monetary interpretation. Do not choose (lambda=0.5) because there are two contests: the scale, frequency, and timing of prizes differ. A season prize paid once and weekly prizes paid many times can have equal total dollars but different utility because of timing and risk.

Prefer a Pareto report: retain actions for which no other action has both higher weekly EV and higher season EV. Then choose using one of:

* declared dollar weights after converting every award to present dollars;
* a constraint, e.g. maximize season EV subject to weekly EV at least a baseline;
* a utility function over total wealth;
* lexicographic priority (e.g., season first, weekly as tie-break).

Show the efficient frontier to the user. The core hypothesis—that others balance contests—should be tested as a behavioral parameter, not hard-coded as a reason to chase weekly money. A participant who optimizes weekly EV may rationally accept a season-EV loss if the weekly pot is sufficiently large; that is an economic prediction to estimate, not a moral or statistical assumption.

## 4. EV versus bankroll and utility

Risk-neutral expected profit is the right objective for a repeat player with a large bankroll and stable rules. A one-season participant faces substantial outcome variance and parameter risk. Let (w_0) be available bankroll and choose:

\[
\max_a E[U(w_0+\Pi_a)].
\]

Examples are logarithmic utility (U(w)=\log w) (only if wealth remains positive), a CRRA utility, or a downside-risk constraint. Kelly’s original idea is to maximize expected log wealth; modern treatments emphasize that this is a utility/growth criterion, not a universal replacement for expected dollars ([Cover & Thomas/Stanford treatment of Kelly](https://isl.stanford.edu/~cover/papers/paper117.pdf)). With one fixed entry, there is no meaningful “bet fraction” to optimize unless the player can buy multiple entries. Still, log utility explains why a slightly higher EV strategy can be inferior when it greatly increases the probability of losing the fee.

Use fractional Kelly only for optional multiple entries and only after shrinkage for model error; never interpret a high simulated Kelly allocation as evidence that the forecast is reliable. Include a hard cap on total entry exposure and an “abstain/not enter” action when allowed.

## 5. Parameter uncertainty is part of the objective

There are at least four uncertain quantities: game probabilities, opponent behavior, season prize/fee (B_s/x), and tie mechanics. Plug-in estimates make the strategy look more certain than it is. Use a hierarchical or bootstrap model:

1. Draw a parameter scenario (	heta) from a posterior/bootstrap distribution.
2. Conditional on (	heta), draw outcomes and opponent picks.
3. Score all candidate actions on the **same draws** (common random numbers) to reduce comparison noise.
4. Rank by posterior mean EV and show credible intervals, worst-case/quantile EV, and probability that an action beats a baseline.

For game probabilities, separate aleatory game randomness from epistemic forecast uncertainty. Market lines are useful information but are not automatically fair probabilities: bookmaker odds contain overround, and research on betting markets explicitly adjusts implied probabilities for this excess ([*Betting market efficiency and prediction in binary choice models*](https://link.springer.com/article/10.1007/s10479-022-04722-3)). Store raw odds, timestamp, market, and the de-vig method. Stress test market probabilities with calibration shrinkage toward 0.5 and plausible error bands.

Do not select a strategy because it wins under one convenient opponent model. Require robustness across behavior scenarios: consensus/chalk, independent market-followers, archetype mixtures, correlated copying, and adversarial “best response.” A strategy that is +EV only under one unvalidated model should be labeled model-dependent, not plus EV.

## 6. Value of information (VOI)

Information has value only if it can change the decision and improve expected utility. The expected value of sample information is:

\[
EVSI=E_X[\max_a E[U(W_a)\mid X]]-\max_a E[U(W_a)],
\]

and should be compared with the cost of collecting, waiting for, and processing (X). The National Academies describes EVPI as an upper bound on what resolving all uncertainty could be worth and EVSI as the value of reducing uncertainty with a feasible sample ([National Academies, *Environmental Decisions in the Face of Uncertainty*](https://www.nationalacademies.org/read/12568/chapter/7)).

Practical VOI tests for this project:

* **Late line update:** simulate whether a new market line changes the chosen pick; multiply the switch probability by the payoff improvement.
* **Opponent submissions:** estimate the value of seeing the field’s actual picks or popularity counts before lock.
* **Prize clarification:** calculate EVSI from learning (B_s), tie split, and fee details. This is likely high-value because prize uncertainty affects the payoff scale directly.
* **Score/tiebreak clarification:** calculate the value of knowing whether the guess is a sole-winner tiebreak or a shared tie-breaker.

The decision value of a line update is not its forecasting accuracy alone. A more accurate estimate that leaves the optimal action unchanged has near-zero VOI. Conversely, a small probability correction can have high VOI when two candidate actions are near an EV crossover.

## 7. Recommended decision rule and stress tests

Default rule: maximize posterior expected **net dollars**, subject to (P(\Pi_a<0)) and bankroll limits chosen by the user. If the weekly/season tradeoff is not specified, return the Pareto frontier and ask for the priority; do not invent a weight.

Every run should include these stress tests:

* (B_s/x) low, central, and high; season winner-take-all versus top-(k);
* weekly tie split versus score-tiebreak winner-take-all;
* 155 versus plausible field-size changes and missing/late entries;
* independent versus correlated opponent picks;
* market probabilities shrunk toward 0.5 and miscalibrated by several percentage points;
* no edge in opponent modeling (all use market favorite) as a baseline;
* season-only, weekly-only, and balanced baselines;
* common-random-number paired comparisons and out-of-sample/backtest evaluation.

Use a minimum practical edge threshold: deploy only if the lower confidence/credible bound of incremental net EV versus the baseline exceeds zero by a margin covering model and operational error. Otherwise choose the simpler, better-calibrated strategy. Track realized calibration and Brier/log loss for game probabilities separately from contest profit; profit alone is too noisy to validate forecasts.

## 8. Common failure modes

* Treating 7× as unambiguous when it may describe a payout, a pot fraction, or a gross award.
* Omitting the entry fee from “EV,” or mixing gross and net values.
* Treating a 155-person rank contest as 155 independent Bernoulli competitors.
* Using de-vigged moneyline probabilities as ground truth rather than a prior/benchmark.
* Optimizing a weighted weekly/season score with arbitrary weights.
* Ignoring shared ties, score-guess ties, ties in the NFL game outcome, or rounding conventions.
* Reporting the maximum of many noisy Monte Carlo estimates without multiple-comparison correction or a held-out test.
* Using last season’s observed picks as if they were the complete behavioral distribution; selection, changed rules, and small samples create parameter uncertainty.
* Calling a strategy “plus EV” when it is positive only under one assumed (B_s), tie rule, or opponent mixture.

## Conclusion

The economically honest product is a scenario-aware decision aid: it displays the payoff rules it assumed, computes joint field outcomes, separates forecast uncertainty from game randomness, and presents EV, downside risk, and the weekly/season Pareto frontier. The strongest first implementation is therefore not a single “optimal picks” output. It is a payoff engine plus sensitivity/VOI dashboard that can say, for example, “this pick is optimal across 82% of plausible prize and opponent scenarios; otherwise the advantage is indistinguishable from simulation noise.” Clarifying the exact season pot and tie rules is likely worth more than fine-tuning a small behavioral coefficient.

