# Game-Theoretic Pick Optimization

## Executive recommendation

Treat a weekly card as a strategic portfolio of binary decisions. The objective is the card's expected share of the *actual* weekly payout, conditional on a probabilistic model of NFL outcomes and a probabilistic model of the other entries. Maximizing expected points is a useful baseline, but is not generally optimal when the prize is awarded to the top score and ties split it. A slightly less accurate but less duplicated card can have greater prize EV.

This is a Bayesian decision problem, not a claim that a Nash equilibrium can be identified from one season of picks. Keep the assumptions explicit, compare against simple baselines, and report sensitivity to field behavior and outcome dependence.

## Formal game

Let games be (g=1,ldots,G), our card be (a=(a_1,ldots,a_G)), and (Y_gin\{0,1\}) indicate whether our selected team wins. Let (S(a,Y)=\sum_g1(a_g=Y_g)). For each opponent entry (j), let (A_j) be its card and (S_j=S(A_j,Y)). If the weekly prize is (W), the exact payoff under equal splitting of first place is

\[
 U(a,Y,A_{1:N}) = W\frac{1\{S(a,Y)>\max_jS_j\} + \tfrac{1}{1+K}1\{S(a,Y)=\max_jS_j\}}{1},
\]

where (K=\#\{j:S_j=S(a,Y)\}). (The first indicator excludes ties; in implementation use a single expression (W/(1+K)) when our score equals the maximum, zero otherwise.) Therefore

\[
 EV(a)=E_{Y,A_{1:N}}[U(a,Y,A_{1:N})].
\]

If there is a separate score tiebreak, replace the tie factor by the rule actually used. For a final-game score guess (z), simulate its true score (T), rank tied cards by (|z-T|), and allocate (W) among the closest tied cards (including further equal-distance ties). Do not model this as an arbitrary small bonus: it can materially alter the value of a card near the modal weekly score.

The season prize should be a separate objective unless the rules make weekly and season prizes jointly dependent. A practical utility is (EV_{week}(a)+\lambda EV_{season}(a)), with λ chosen before looking at outcomes. If bankroll/risk matters, optimize expected utility (E[u(U)]), or impose a lower confidence bound/CVaR constraint; do not silently mix monetary EV and probability of winning.

## Modeling the field

For game (g), estimate a field pick probability (q_g=P(A_{jg}=1)), preferably conditional on entry archetype (c_j), participant history, game time, and market information:

\[
P(A_j=a)=\sum_cP(c_j=c)\prod_g q_{g,c}^{a_g}(1-q_{g,c})^{1-a_g}.
\]

This product is a starting approximation, not a fact. Estimate latent archetypes with shrinkage (for example, hierarchical logistic models), retain player-level heterogeneity, and calibrate predicted ownership against held-out weeks. The field may observe injury/news information unavailable to the model; include a residual “informed field” component rather than assuming the field is merely noisy market-following.

The right counterfactual is the field *without our entry*. If our entry is one of 155 entries, model (N-1) opponents; if our card is added to a fixed observed pool, account for the resulting denominator and any prize-split convention. For multiple entries (a^{(1:M)}), payoff is the sum of each entry's share, but the entries' scores are correlated because they face the same (Y). Optimize the set jointly, not each card independently:

\[
EV(\mathcal A)=E\left[W\sum_{m=1}^M\frac{1\{S(a^{(m)},Y)=\max(S(Y),S(a^{(1:M)}),S_{opponents})\}}{\text{number of tied winners}}\right].
\]

If entries cost (C), subtract (MC). Add constraints such as maximum duplicate-card probability, minimum Hamming distance, or a cap on exposure to any game. Diversification is valuable only insofar as it increases the chance that at least one entry wins; naive “one contrarian per game” can reduce all entries' expected score.

Strategic field effects matter. A rational opponent's pick can depend on its own estimate of ownership and on season standings, but a one-week contest is usually best represented by a behavioral mixture (chalk, market-calibrated, favorite-biased, contrarian, and noisy) rather than solving an overfit equilibrium. Competitive forecast research shows that winner-take-all ranking can induce strategic/extreme reporting even when the underlying scoring rule is proper ([Kartik, Ottaviani & Sørensen, *Incentive-Compatible Forecasting Competitions*](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4410)); hence observed picks are not direct probability reports.

## Outcomes, dependence, and covariance

Convert market prices to no-vig win probabilities, document the vig-removal method and timestamp, then calibrate against historical results. Market probabilities are a strong prior, not truth. Use a latent game-state simulation (team strength, quarterback/injury/news, weather, and common league factors) or a calibrated copula/factor model to generate joint (Y), rather than independently flipping games when evidence suggests common shocks. A factor construction is

\[
P(Y_g=1\mid F)=\operatorname{logit}^{-1}(\alpha_g+\beta_g^TF+\epsilon_g),
\]

with dependence induced by shared (F). At minimum, stress test independent, positive-common-shock, and schedule/team-linked dependence.

For a fixed card, score variance is

\[
Var(S)=\sum_g p_g(1-p_g)+2\sum_{g<h}Cov(Y_g,Y_h),
\]

so covariance changes both tail probability of an exceptional card and the probability of ties. With multiple cards, also calculate the covariance matrix of their scores. This is the same reason portfolio methods must model dependence rather than treat assets as independent; dynamic-copula work provides a useful general reference ([Patton et al., *Portfolio optimisation under flexible dynamic dependence modelling*](https://doi.org/10.1016/j.jempfin.2018.05.001)). Avoid pretending that a correlation estimate from a small NFL sample is precise: use shrinkage and scenario bounds.

## Leverage and favorite/contrarian tradeoff

For a one-game flip from favorite (f) to underdog (u), the local accuracy cost is approximately (p_f-p_u), but the payoff gain depends on how many field cards also select (f). Define a simulation-based leverage quantity

\[
L_g=P(\text{win prize}\mid a_g=u)-P(\text{win prize}\mid a_g=f),
\]

holding all other picks fixed. A useful diagnostic is ownership-adjusted edge, not a universal closed-form formula: evaluate the complete score distribution because one flip changes the chance of being uniquely first, tied first, and out of contention. Contrarian picks are attractive when (i) the favorite is materially over-owned relative to its true probability, (ii) the underdog probability is not too low, and (iii) other card picks leave a plausible path to first. In a small field, duplication is less costly; in a large field, unique high-score tails matter more.

Information can be summarized by card overlap (O(a,b)=G^{-1}\sum_g1(a_g=b_g)), effective uniqueness (1/P(A=a)), and per-game ownership entropy. Never infer leverage from a team's popularity alone: popularity can correctly reflect a high win probability.

## Search algorithms

There are (2^G) cards (roughly 32,768 for (G=15)), so exhaustive enumeration is feasible *if* each card is scored efficiently. The preferred workflow is:

1. Draw (R) joint outcome/field scenarios ((Y^{(r)},A_{1:N}^{(r)})), using common random numbers for every candidate card. Compute each candidate's exact payout, mean EV, standard error, win/tie/lose probabilities, and quantiles.
2. Enumerate all cards for one entry, or use beam search/branch-and-bound when field simulation is expensive. An admissible upper bound for a partial card can use the best possible remaining points and an optimistic zero-duplication payout; prune only if the bound is below the incumbent.
3. Validate the top (K) with fresh random seeds and more scenarios. Rank by a shrinkage estimate of EV, not the largest noisy Monte Carlo estimate.
4. For (M>1), use greedy marginal addition only as a baseline, then local-search/swaps or mixed-integer optimization over the candidate-card pool. Penalize duplicate cards and evaluate the joint payout.

Common random numbers improve pairwise comparisons, but do not reuse the same scenarios for the final uncertainty interval. An exact dynamic program is possible under independent games and a simplified field model by tracking score differences, but Monte Carlo is more flexible for ties, correlated outcomes, archetypes, and tiebreak scores.

## Baselines and diagnostics

Always compare against: (a) pick the market favorite in every game; (b) maximize expected points (\arg\max_a\sum_gp_{g,a_g}), which is game-by-game favorite picking; (c) random cards; (d) popularity-fade thresholds; and (e) a card sampled from the estimated field. Report incremental weekly prize EV and not just points.

Required diagnostics include:

- reliability diagrams, Brier/log loss, and calibration by probability bin for market and outcome models; strictly proper scores are designed for honest probability assessment ([Gneiting & Raftery, *Strictly Proper Scoring Rules*](https://doi.org/10.1198/016214506000001437));
- ownership calibration, archetype stability, posterior predictive checks of pick frequencies and card overlap;
- simulated distribution of our score, field maximum, number of winners, split size, and tiebreak distance;
- EV sensitivity to (q_g), (p_g), field size, common-factor correlation, and prize/tie rules;
- out-of-time backtests with market snapshots and pick-submission cutoffs, preventing injury/news leakage;
- Monte Carlo effective sample size, confidence intervals, rank stability across seeds, and the fraction of scenarios where the selected card wins;
- decision curves: expected points versus prize EV, uniqueness versus EV, and robustness under pessimistic field assumptions.

Use bootstrap/posterior draws for model uncertainty, not only binomial Monte Carlo error. Selection among thousands of cards creates winner's curse: the apparent best EV is biased upward. Report the out-of-sample EV of the selected card and a selection-adjusted interval.

## Robust decision-making and failure modes

Optimize a distribution over plausible models (m), (EV(a)=E_m[EV_m(a)]), and also examine robust criteria such as (\max_a\min_{m\in\mathcal M}EV_m(a)) or a mean minus κ times model-standard-deviation score. A practical ambiguity set perturbs market probabilities, field ownership, archetype weights, and dependence strength within calibrated historical bounds. Do not let robustness become arbitrary pessimism: pre-register perturbation ranges and show the efficient frontier.

Important failure modes are: treating market odds as independent truth; using vig-contaminated or stale lines; extrapolating one season's field to a changed pool; leakage from final picks or closing lines; confusing weekly and season objectives; ignoring entry fees and prize splits; optimizing each game independently; underestimating ties; assuming opponent entries are independent when many copy one source; overfitting archetypes; Monte Carlo noise and winner's curse; and creating many highly correlated entries that look diversified by card labels but have nearly identical scores. A further conceptual failure is claiming “plus EV” from historical hindsight: a positive backtest result is evidence only after strict temporal validation and sensitivity analysis.

The project should first build a transparent simulator with exact rule handling and baselines, then add strategic field models. If the game is zero-sum after fees and all players have the same information, no model guarantees positive EV; the honest deliverable is a calibrated estimate of relative edge and its uncertainty.

