# Game-theoretic pick optimization

## Decision objective

The right objective is contest equity (expected prize), not the expected number of correct picks. Let (x) denote a complete, legal plan of picks (possibly across all remaining weeks), (Y) the random vector of game outcomes, and (F) the random behavior of the other entries. Let (R(x,Y,F)) be the money paid to our entry. The decision problem is

\[
  \max_{x\in\mathcal X} U(x),\qquad U(x)=E_{Y,F}[R(x,Y,F)].
\]

For a winner-take-all pool with prize (P), (R=P) if our entry is the sole first-place survivor and (R=0) otherwise. With equal sharing, if (K(x,Y,F)) is the number of first-place entries (including ours), then (R=P/K) when we are tied for first, and zero otherwise. A general payout schedule is (R=P_1/K_1+P_2/K_2+\cdots), where (K_r) counts entries tied at rank (r). This explicitly handles outright wins, shared first place, and any published tie-break rule.

If the pool pays a separate tiebreak (for example, closest total score or total points), include its random score (T(x,Y)) and opponent scores in (R). A tiebreak is not “free extra accuracy”: conditional on reaching the tie, the objective is the probability of winning that secondary comparison, multiplied by the probability of reaching the tie. If the rules split exact ties, use the reciprocal of the number tied; if they award the prize to the closest estimate, use the indicator (or a calibrated probability) that our estimate is closest.

The expected number of correct picks, (E[\sum_i 1\{x_i=Y_i\}]), is a useful diagnostic but generally a different objective. It rewards a high-probability pick even when nearly everybody makes it, and it does not price future team-use scarcity, elimination of opponents, prize sharing, or tiebreak position. Maximizing survival probability can similarly disagree with maximizing prize equity.

## Marginal leverage of a pick

For a one-week illustration, let (p_j=P(Y=j)) be our market/model win probability for team (j), and let (q_j) be the probability an opponent entry selects (j) (field popularity). If there are (N) independent opponent entries and all current survivors otherwise have equal value, the number of opponent entries on (j) is (M_j\sim\mathrm{Binomial}(N,q_j)). A rough equal-share equity for selecting (j), conditional on surviving this week, is

\[
  E_j \approx p_j P\,E\left[\frac{1}{1+M_j}\right]
  =p_jP\frac{1-(1-q_j)^{N+1}}{(N+1)q_j}.
\]

The factor (p_j) is survival; the reciprocal term is anti-sharing leverage. For large (Nq_j), it behaves approximately as (p_j/(Nq_j)), so a popular pick must have substantially higher win probability to compensate. For a small pool, sharing is less consequential and the safer pick often dominates. The formula is only a benchmark: opponent choices are correlated, field beliefs can be wrong, and the value of the surviving state changes over the season.

The economically meaningful marginal value is a counterfactual difference, not a fixed “contrarian bonus”:

\[
  \Delta(j\mid x)=E[R(x\text{ with }j,Y,F)-R(x\text{ with baseline},Y,F)].
\]

It includes (i) (p_j), (ii) the probability that the pick eliminates or fails to eliminate competitors, (iii) the resulting number of shares, (iv) future options after consuming team (j), and (v) the tiebreak distribution. A low-popularity underdog has positive leverage only when its survival probability remains acceptable; maximizing (p_j(1-q_j)) or subtracting a fixed ownership percentage is not generally valid.

## Why picks must be optimized jointly

Season picks are coupled by constraints such as “a team may be used at most once,” locked or unavailable games, multiple entries, and information revealed week by week. The product of weekly survival probabilities is affected by which teams are consumed early. A locally best pick can therefore block a much better late-season path. Opponent survival is also coupled: the same game outcome changes the field denominator and our future competition. With correlated game outcomes, treating weeks or games as independent compounds model error and misprices the chance of a sole win.

The NFL-specific Operations Research study by Bergman and Imbrogno presents optimization models for survival pools and reports that planning only partway through the season achieved higher survival probabilities than millions of random strategies; this supports a receding-horizon or joint-plan design rather than independent weekly ranking ([Bergman & Imbrogno, *Surviving a National Football League Survivor Pool*](https://pubsonline.informs.org/doi/10.1287/opre.2017.1633)). For prize optimization, the same season state should additionally carry projected field counts and payout shares.

## Algorithms at NFL scale

Assume roughly 18 weeks, up to 32 teams, and 10–16 games per week. A single entry with one pick per week has a manageable number of legal schedules only after dominance pruning, but explicit outcome and field scenarios make the state space large.

* **Exhaustive enumeration.** Enumerate legal pick schedules and evaluate each under exact outcome scenarios or Monte Carlo. It is transparent and useful as a benchmark on a shortened horizon; it becomes exponential with weeks, entries, alternate picks, and scenario dimensions. Branch-and-bound can prune schedules whose survival upper bound is below the incumbent.
* **Sample-average optimization (SAA).** Draw common random outcome/field scenarios and maximize the average payout over them. It naturally represents shared prizes and nonlinear tiebreaks, and common random numbers make candidate comparisons less noisy. Re-solve with independent validation scenarios and report confidence intervals. The classic SAA method is studied for stochastic discrete optimization in [Kleywegt, Shapiro & Homem-de-Mello, SIAM Journal on Optimization (2002)](https://epubs.siam.org/doi/10.1137/S1052623499363220); asymptotic convergence is not a guarantee that a small, overfit sample gives a good NFL decision.
* **Integer programming.** Binary variables (z_{w,t}) represent a pick, with team-use and availability constraints. Scenario-indexed variables can linearize survival and approximate payout; ownership and opponent-count terms may require a large stochastic MILP, piecewise-linear approximations, or decomposition. MILP gives bounds and certificates when tractable, making it a strong core solver for a reduced scenario set.
* **Dynamic programming (DP).** Use week as the stage and the used-team set, survivor count, and relevant field state as the state. Bellman recursion is exact under Markov and additive/conditional payout assumptions. The used-team subset is (2^{32}) in the worst case, so memoization, dominance, restricted candidate teams, and approximate value functions are essential. DP is especially attractive for receding-horizon decisions when results and field counts update weekly.
* **Stochastic search.** Genetic algorithms, simulated annealing, tabu/local search, cross-entropy, and large-neighborhood search can mutate a schedule and estimate its equity. They scale to awkward constraints and black-box payout simulations, but can overfit simulation noise and provide no optimality certificate. Use common random numbers, elite re-evaluation, multiple seeds, and an untouched validation set.
* **Policy methods.** A policy maps the current state (remaining teams, outcomes, field survivors, injuries/market data) to a pick, rather than committing to a full schedule. Approximate dynamic programming, rollout, policy gradients, or contextual bandits can learn this mapping. They are appropriate when late information is valuable, but require careful off-policy evaluation; the target is expected payout under the policy, not prediction accuracy alone.

At NFL size, a practical hierarchy is: build a transparent MILP/DP or limited enumeration benchmark; use SAA scenarios and decomposition for equity; use stochastic search to generate candidates or solve residual black-box components; and deploy a receding-horizon policy that re-optimizes when information arrives. Always retain a high-survival baseline and compare it on identical simulated seasons.

## Model uncertainty and robustness

There are at least three uncertain inputs: game win probabilities (p), ownership (q), and dependence between games/entries. Market-implied probabilities should be de-vigged and blended with model forecasts, but their calibration error matters more than spurious decimal precision. Ownership is strategic and pool-specific; public percentages are a prior, not truth. Model common shocks (weather, quarterback news, correlated team strength) rather than multiplying marginal probabilities blindly.

Use probability ensembles or posterior draws, then optimize a distribution of payout rather than one point estimate. Useful objectives include expected payout with a risk penalty, a lower quantile of payout, or a chance constraint such as (P(R\ge r)\ge\alpha). Distributionally robust optimization can maximize worst-case expected equity over an uncertainty set around (p,q), or use a weighted blend of nominal and adversarial scenarios. The Operations Research result of Bertsimas, Shtern, and Sturt shows that a two-stage sample-robust approximation can be asymptotically optimal under stated assumptions and can be computationally tractable ([Bertsimas, Shtern & Sturt, *Technical Note—Two-Stage Sample Robust Optimization*](https://pubsonline.informs.org/doi/10.1287/opre.2020.2096)).

Robustness checks should perturb win probabilities, ownership, correlation, pool size, and payout rules; measure how often the selected plan changes; and prefer a stable plan when equity differences fall inside simulation error. Report a point estimate, validation interval, and sensitivity table. A recommendation that wins only under one fragile ownership forecast is not game-theoretically persuasive.

## Implementation implications

The picker should expose both “survival” and “prize equity” rankings, show the assumed (p), (q), pool size, and payout rule, and label leverage as a scenario-based counterfactual. It should optimize all remaining picks subject to team-use constraints, not greedily select the weekly maximum. Tiebreak estimates belong in the same scenario engine. Finally, use common random scenarios for optimization and independent scenarios for validation; otherwise the optimizer will select simulation luck.

