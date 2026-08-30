# Contest economics and objective function

## Bottom line

The weekly-specialization thesis is plausible as a *relative* edge, but it is not automatically positive-EV. In a 155-entry contest, a 7× weekly award is a rank-order tournament: the relevant quantity is the probability of receiving a share of the award, not the expected number of correct picks. A strategy that increases variance can improve the chance of being sole first on some slates while reducing expected points and the chance of remaining competitive in the season table. The thesis has positive EV only after (i) the exact prize budget and tie rule are known, (ii) the entrant population's conditional pick distribution is estimated, and (iii) the strategy's win/share probability is shown to exceed its effective cost and opportunity cost under honest out-of-sample simulation.

This is a contest with an endogenous payoff: the value of a pick depends on what 154 other entrants choose. Betting-market probabilities are a useful baseline for game outcomes, but they do not by themselves price the contest.

## Facts, assumptions, and unknowns

### Facts supplied by the brief

* There are approximately 155 entries, one set of picks per entrant per week.
* Each correct straight-up pick earns one point.
* A weekly winner receives approximately 7× the entry fee; tied weekly leaders use the final game's actual score versus submitted score as a tiebreak.
* The same picks also contribute to a season-long contest. The season payout schedule is not supplied.

The existence of common weekly/season formats is consistent with public pool descriptions; for example, [ALA's NFL pick'em description](https://www.alasportspools.com/games/nfl-pickem) explicitly describes weekly records alongside season standings. That is descriptive evidence about formats, not evidence about this pool's exact rules.

### Assumptions that must be made explicit

* “7×” means gross payout (including return of the entry-equivalent) unless the commissioner says it is net profit. If it is net profit, replace 7 by 8 in gross-payoff calculations.
* The weekly prize is funded independently of the season prize, and is paid every scheduled week. If it rolls over, the economics change substantially.
* Scores are the number of correct picks, with no confidence weights; an NFL tie is either a defined loss or has a separately specified rule.
* Entrants submit before the relevant game outcomes and cannot revise picks after lock.
* The market-derived win probability is informative but imperfect, and game outcomes have residual dependence (weather, common injuries, correlated team states, and schedule effects).

Unknowns that prevent a definitive EV claim include the number of paid weekly places, whether a tied award is split or awarded by tiebreak, whether the 7× figure is guaranteed or pot-dependent, season-prize amounts, entry refunds, no-shows, late changes, and the number of games in each week.

## A precise payoff model

Let \(G_w\) be the games in week \(w\), \(a_{igw}\in\{0,1\}\) indicate entrant \(i\)'s pick, and \(Y_{gw}\) indicate the actual winner. Weekly score is

\[
S_{iw}=\sum_{g\in G_w}1\{a_{igw}=Y_{gw}\}.
\]

Let \(R_w=7x\) be the gross weekly award, \(L_w\) the set of highest-scoring entrants, and \(K_w=|L_w|\). With equal split after the tiebreak, entrant \(i\)'s weekly payoff is

\[
W_{iw}=R_w\,q_{iw}/K_w,
\]

where \(q_{iw}\) is 1 if \(i\) qualifies for the awarded tie group and 0 otherwise. If the score tiebreak produces one winner, \(K_w=1\); if the rule instead splits before the tiebreak, use the corresponding split. The expected weekly net value is \(E[W_{iw}]-c_i\), where \(c_i\) is the allocated entry/opportunity cost. Do not use \(7xP(S_i=\max S)\) unless ties are impossible: the correct object is \(7xE[q_i/K_w]\).

For a season strategy (A), define

\[
U(A)=\sum_w 7x\,E[q_w(A)/K_w] + E[P_{season}(A)]-C(A).
\]

The weekly-only strategy is an alternative utility, not a universal optimum. If the entrant values a season title, replace additive dollars with an explicit utility function \(u(\text{wealth},\text{rank})\). A risk-neutral objective is expected dollars; a risk-averse player may rationally prefer a lower-variance strategy even at equal EV. Tournament theory models payoffs as prizes weighted by probabilities of placing at each rank, rather than accuracy alone; see [Boudreau et al., RAND Journal of Economics](https://onlinelibrary.wiley.com/doi/10.1111/1756-2171.12121).

## What 155 entries and 7× imply

If there is one guaranteed 7x award each week and all entrants paid x once for the season, weekly awards consume \(7x\) per week. Across \(T\) paid weeks, they consume \(7Tx\), while the entry pool is \(155x\). Thus the residual available for season prizes is

\[
P_{season,total}=155x-7Tx-\text{fees/reserves},
\]

if all entry money is returned as prizes. At \(T=18\), weekly awards would total \(126x\) and leave only \(29x\) before costs; this is a consistency check, not a claim about the actual schedule or budget. If “7x” is net rather than gross, the weekly outlay is \(8x\) and the residual is smaller. If the weekly award is funded from a separate pot, this calculation does not apply.

For an entrant who is exchangeable with the other 154 and faces one sole winner, \(P(\text{win})\approx1/155=0.645\%\), so a 7x gross award has expected gross value only \(7/155=0.0452x\) per week. A positive edge must come from changing the *relative* probability of winning or sharing; it cannot come from the payout multiple alone. If a strategy's estimated sole-or-shared award probability is \(p_{share}=E[q/K]\), the gross weekly break-even condition against an incremental cost \(c\) is \(7xp_{share}>c\). For a separately purchased one-week ticket costing x, this would require \(p_{share}>14.29\%\), an extremely high bar; for an already-paid season entry, use only incremental costs and opportunity cost, not x again.

## Why specialization can work

Suppose market win probabilities are \(p_g\), and the entrant's chosen side has probability \(p_g\). A contrarian pick can have lower expected score but a higher chance of being unique at the top if it is under-picked by opponents. The useful quantity for game \(g\) is not merely \(p_g\), but a payoff-adjusted leverage function such as

\[
\Delta_g = E[W\mid\text{pick home}]-E[W\mid\text{pick away}],
\]

computed while holding all other picks and opponent behavior in the simulation. This automatically accounts for score thresholds, ties, and the fact that one upset may separate a player from a large mass of identical favorite picks.

However, leverage is slate-dependent. If almost everyone selects a 75% favorite, taking the 25% underdog creates a large score swing but usually loses 75% of the time. It is attractive only when the resulting increase in top-rank/share probability exceeds the loss on the other weeks and any season-title value. With many games, “one upset” choices are correlated through the same score distribution: selecting several underdogs can produce a small chance of a very high score, not independent additive upside.

The market should be treated as a calibrated prior, not ground truth. Academic work finds historical NFL market inefficiencies but emphasizes dependence on period and transaction costs ([Dare and MacDonald, Journal of Financial Economics](https://www.sciencedirect.com/science/article/pii/0304405X9190034H)); methods for converting moneylines to probabilities also differ materially ([Berkowitz, Depken & Gandar](https://journals.sagepub.com/doi/10.1177/1527002517696957)). A separate study reports favorite-longshot bias in US college moneyline markets while finding heavy favorites approximately break even before costs ([Berkowitz, Depken & Gandar](https://www.sciencedirect.com/science/article/pii/S1062976916000041)). These findings do not establish a persistent NFL edge, and model risk is likely larger than any small market anomaly.

## Season-long incentives and behavioral mixture

The same weekly pick affects two prizes, so an entrant's behavior should be modeled as a mixture, not as a single “optimal” archetype:

* **Season maximizer:** usually chooses the highest-probability side to maximize expected cumulative points and avoid falling behind.
* **Weekly hunter:** accepts lower mean score for upper-tail/rank leverage.
* **Risk-sensitive contender:** changes behavior conditionally on current season rank; a leader protects position, while a trailing player takes more variance.
* **Inattentive/noisy entrant:** stale picks, team loyalty, or weak information.
* **Strategic imitator:** waits for public pick percentages or follows a perceived consensus.

The mixture must be conditioned on the state: week, current season rank, games remaining, recent scores, and whether the player is still mathematically live for a season payout. A player already far behind may rationally maximize weekly upside; a leader may sacrifice some weekly EV to preserve season rank. Estimating one stationary cluster per person will overstate the stability of behavior.

The pool is also a repeated game. Once a strategy visibly wins a week, opponents may copy it, reducing its future leverage. Conversely, late injury/news information can make consensus picks more informative. Backtests should therefore include a no-adaptation baseline and an adaptive opponent scenario.

## Tiebreaks, ties, and score uncertainty

Treat the final-score tiebreak as part of the payoff, not as an afterthought. Let \(D_i=|\hat{z}_i-Z|\) be entrant \(i\)'s absolute error for the designated game, with actual score \(Z\). Conditional on a tied top score, the probability of winning is \(P(D_i=\min_jD_j)\), including any residual tie rule. A score forecast near the conditional median can have a different win probability from a mean forecast; use a predictive distribution for \(Z\), not a point estimate. If the tiebreak is only applied after a tie in points, its value is approximately zero on non-tie slates but can be decisive on high-consensus slates.

Simulate exact score ties, shared awards, and the specified tiebreak in that order. Report both sole-win probability and expected award share. An apparent edge that disappears when a 2-way or 3-way split is implemented is not robust.

## Recommended objective and implementation

Use a constrained, risk-aware objective:

\[
\max_A\; E[\text{weekly award}+\text{season award}]
\quad-\lambda\,\operatorname{Var}(\text{payout})
\quad-\rho\,P(\text{catastrophic season deficit}),
\]

with \(\lambda=\rho=0\) for the pure risk-neutral report and a sensitivity grid for plausible risk preferences. Optimize the full pick vector jointly; selecting each game independently by a local “upset edge” is generally wrong because rank is determined by the total score.

Minimum simulation outputs per candidate strategy:

1. Mean weekly score and score distribution.
2. \(P(\text{sole weekly win})\), \(P(\text{top-}k)\), and \(E[q/K]\).
3. Expected weekly dollars, probability of zero weekly payout, and payout variance/CVaR.
4. Season-rank distribution and joint probability of weekly plus season awards.
5. Regret versus all-favorites, market-max-probability, and a simple historical-consensus policy.
6. Calibration (Brier/log loss), pick-frequency error, and sensitivity to market probability shrinkage.

Use probability ensembles rather than one market line: vary each \(p_g\) by a calibrated error distribution and rerun the contest. Evaluate with proper probabilistic scores—[Gneiting and Raftery's strictly proper scoring-rule treatment](https://www.eecs.harvard.edu/cs286r/courses/fall10/papers/Gneiting07.pdf) explains why truthful probabilities are the relevant forecasting target—and keep contest utility separate from forecast accuracy. A strategy may have better Brier score but lower weekly EV, or vice versa.

Use blocked, walk-forward validation by week/season and bootstrap confidence intervals over weeks and opponent realizations. Do not tune archetype parameters and then evaluate on the same historical slate. Because there are only roughly 18 weekly observations per season, report uncertainty prominently; a point estimate such as +0.03x expected value is not persuasive without an interval and sensitivity analysis.

### Sensitivity grid that can falsify the thesis

Run at least these scenarios:

* opponent concentration: independent historical picks, shrunk toward market, and highly consensus;
* market error: well-calibrated, 2–3 percentage-point bias, and regime-shifted probabilities;
* payout rule: sole winner, equal split, and tiebreak winner;
* season value: zero, low, and the actual season-prize schedule;
* behavior: fixed clusters versus rank-conditional adaptation;
* risk: risk-neutral, moderate variance penalty, and high downside aversion.

The thesis is falsified for practical purposes if the weekly-specialized policy has no positive lower confidence bound on incremental expected dollars versus the best simple baseline, if its advantage vanishes under modest (for example, 2–3 percentage-point) probability miscalibration, if it requires an opponent model with no out-of-sample support, or if it improves sole-win probability while reducing expected award share after ties. It is also falsified if adding season prizes and rank-conditioned behavior makes the all-favorites/market policy dominate on the chosen utility function.

## Main pitfalls

* Confusing accuracy with rank probability or EV.
* Counting the x entry fee as a weekly cost after it is sunk.
* Treating 7× as guaranteed net profit without confirming gross/net semantics.
* Ignoring shared payouts, tiebreak ordering, canceled games, and ties.
* Assuming picks and game outcomes are independent.
* Leakage from using closing lines or post-lock information in a pre-lock backtest.
* Overfitting 155 entrant histories into too many archetypes.
* Treating historical player identities as fixed preferences when behavior changes with rank.
* Reporting Monte Carlo standard error while ignoring uncertainty in the opponent and game-probability models.
* Calling a high-variance lottery-ticket strategy “positive EV” when it only has a higher chance of a spectacular outcome.

### Recommendation

Proceed only as a decision-theoretic contest model with the actual payout schedule and tie protocol encoded first. Make the default policy market-max-probability picks plus small, uncertainty-shrunk deviations where simulated *expected award share* improves across opponent and market-error scenarios. Keep a separate weekly-only policy for comparison, but do not call it plus-EV until its incremental expected dollars survive walk-forward validation, tie splitting, season incentives, and the sensitivity/falsification tests above.
