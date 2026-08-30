# Game-theoretic pick optimization

## Objective: beat a field, not an average score

In a weekly NFL pool, the action is a rank-order contest. A pick has value from both (a) its probability of being correct and (b) how much it separates the entrant from the other 155 entries. The objective should therefore be stated explicitly: maximize expected contest utility (for example, probability of finishing first or expected prize), subject to the pool's scoring and tie rules—not simply expected wins.

This is the same distinction made in tournament-pool research. Clair and Scarf formulate pool strategy using both event probabilities and opponents' sheets ([*Optimal Strategies for Sports Betting Pools*](https://www.stat.berkeley.edu/~aldous/157/Papers/clair.pdf)). Formal contest theory calls the mapping from strategies to rank probabilities a contest-success function; the prize schedule and field composition are part of that function ([Azrieli & Chambers, 2026](https://doi.org/10.1016/j.geb.2026.02.004)). Those results motivate the framework below, but an NFL weekly pool is not a pari-mutuel market: picks do not move prices, the field may be small and heterogeneous, and the pool's rules determine whether ties split or roll over.

## Differentiation versus 155 entries

Let (p_i) be the model probability that team (i) wins, and (q_i) the estimated fraction of the field selecting it. A simple *conditional leverage* measure is:

\[
L_i = p_i(1-q_i),
\]

which rewards a pick that is both likely and under-owned. A more contest-specific measure compares the chance that the pick improves our score relative to the field:

\[
V_i = p_i[1-F_i(s_i+\Delta)]-(1-p_i)F_i(s_i-\Delta),
\]

where (F_i) is the simulated distribution of opponents' scores conditional on team (i)'s result, (s_i) is our score absent that result, and \(\Delta\) is the pick's scoring weight. In implementation, estimate (V_i) by simulation rather than treating (q_i) as a complete model of the field.

With one entry and 155 opponents, a modestly unpopular *high-probability* pick is usually preferable to a low-probability “lottery ticket.” A pick at 62% win probability and 20% ownership creates a much more repeatable edge than a 35% pick at 3% ownership. Contrarianism is useful only when the probability/ownership gap compensates for the loss in raw hit rate. As field size grows, the winning score tends to be an extreme order statistic; this increases the value of genuine separation, but does not make arbitrary underdogs optimal.

## Scores, ownership, and correlation

Track three different correlations:

1. **Outcome correlation:** games can share latent drivers (weather, quarterback injury, division strength), so independent game simulations understate tail risk.
2. **Score correlation:** the same pick may be worth more in a particular week or scoring system; late-season weighting and survivor/elimination rules can make outcomes path-dependent.
3. **Ownership correlation:** entrants make correlated selections (favorites, nationally discussed teams, same injury information). If the chalk wins, scores cluster; if it loses, the field may collapse together.

The right simulation draws a joint slate outcome, then draws opponent picks from a model of entrant types (chalk-followers, analysts, team loyalists, and conditional late entrants), rather than independently flipping 155 Bernoulli picks. Report the distribution of our rank, tie probability, and prize—not just mean score. Treat ownership projections as uncertain: use a distribution around (q_i), and stress-test a field that is 10–20 percentage points more concentrated on popular teams.

## Chalk concentration and contrarian combinations

Chalk is not intrinsically bad. Concentrated favorites can be optimal when their true probability is high and the pool pays many places. The key risk is *shared failure*: if 70% of the field selects one team, that game determines whether most entries remain tightly bunched. A useful diagnostic is the effective number of distinct pick patterns, (N_{eff}=1/\sum_k w_k^2), where (w_k) is the simulated share of each complete pick vector; low (N_{eff}) indicates a concentrated field.

Contrarian picks should be evaluated as combinations. Two individually attractive under-owned picks may be positively correlated (for example, both benefit from a common weather or quarterback assumption), creating a fragile “all-or-nothing” ticket. Conversely, a moderate contrarian pick paired with otherwise sound chalk can create separation while retaining a live path. For every candidate card, record:

- joint win probability under the model;
- probability of beating the field conditional on each key game outcome;
- expected tie share and probability of a unique first place;
- sensitivity to ownership and probability error.

Avoid rules such as “one upset per week” unless simulation shows they improve contest utility. Contrarian strategy literature on NCAA pools reaches the same broad conclusion: the useful target is a high-probability outcome that the pool under-selects, not upset volume ([*Identifying and Evaluating Contrarian Strategies*](https://citeseerx.ist.psu.edu/document?doi=a7953d248fe4b5fc90e713a74341f810db8b56cb&repid=rep1&type=pdf)).

## Multiple submissions: portfolio construction

If multiple entries are permitted, treat complete pick cards as a portfolio of correlated bets. Maximize the probability that at least one card wins (or expected prize after entry cost), while limiting redundant exposure. A practical greedy procedure is:

1. generate a large candidate set from calibrated game probabilities;
2. select the first card for highest simulated first-place probability;
3. select each additional card by its *incremental* probability of producing a first place not already covered, penalizing overlap in picks and scenario outcomes;
4. cap exposure to any one low-confidence assumption and retain a chalk anchor card.

Use scenario coverage, not merely Hamming distance: two cards differing in three games can still win in exactly the same simulated worlds. Portfolio ideas and Kelly sizing are informative analogies, but Kelly assumes repeatable wealth growth and known payoffs; a one-week, fixed-entry contest has a discontinuous rank payoff and severe model uncertainty. Pari-mutuel research does establish that payouts depend on other bettors and that favorite/longshot patterns can arise from bettor behavior ([Ottaviani & Sørensen, *AER*](https://www.aeaweb.org/articles?id=10.1257/aer.99.5.2129)); it does **not** establish that blindly fading NFL pool favorites is profitable.

## Adaptation to standings and entrant incentives

Known standings change the game. For a trailing entrant with no meaningful downside beyond the entry, maximizing first-place probability can justify more variance. A leading entrant may rationally “match” a likely opponent pick to preserve a tie/lead, especially when the prize schedule rewards avoiding elimination or ties are split. Model each opponent's utility and constraints: remaining lives, bankroll, tie aversion, loyalty, and whether a participant must submit a pick before injury/news information.

Use conditional policies rather than a single unconditional recommendation:

- **Early season / unknown field:** shrink ownership toward a broad prior and emphasize calibrated win probability.
- **Midseason / observed choices:** estimate entrant-specific tendencies and condition on current standings.
- **Final weeks:** simulate strategic responses (leader matching, trailer differentiation) and the exact tie-breaker. If choices are sequential, value late information and avoid assuming simultaneous decisions.

This is a Bayesian game in miniature: observed picks are evidence about opponents, not just votes about teams. Re-estimate field behavior conservatively; 155 entries are enough to reveal concentration but usually not enough to fit many entrant-specific parameters.

## Implementable search and evaluation

Represent a card as a vector of legal team picks. Generate candidates with beam search, mixed-integer optimization, or randomized local search. Score every candidate on the same Monte Carlo slate draws, with opponent cards sampled from the ownership/entrant model. Objectives can include:

\[
U(c)=P(\text{rank}=1)+\lambda_2P(\text{top 3})+\lambda_T E[\text{prize}(c)]-\gamma\,\text{model-risk}(c).
\]

Use common random numbers when comparing cards, then bootstrap slate draws to obtain uncertainty intervals. Keep the Pareto frontier of first-place probability, expected prize, median rank, and worst-case concentration rather than returning one deceptively precise optimum. Re-run with alternative probability calibrations, ownership models, correlation structures, and scoring/tie interpretations. A pick should survive perturbations—not merely win one simulation.

## Optimizer's curse safeguards

Searching thousands of cards guarantees that some will look excellent by noise alone. This is the portfolio analogue of data snooping and backtest overfitting. White's Reality Check provides a bootstrap framework for testing a selected strategy against the full searched universe ([White, 2000, *Econometrica*](https://doi.org/10.1111/1468-0262.00152)); Bailey et al. document how selecting the best among many backtests can badly overstate out-of-sample performance ([*Pseudo-Mathematics and Financial Charlatanism*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659)).

Safeguards suitable for this pool:

- freeze a pre-registered candidate-generation and scoring procedure before looking at the week's realized outcomes;
- use rolling, season-blocked validation and leave-one-season-out checks, never random splits that leak team/news regimes;
- separate probability calibration, ownership estimation, and strategy selection data when feasible;
- shrink extreme probabilities and ownership estimates; show a range, not a point estimate;
- apply a multiple-comparisons penalty or select a robust ensemble of near-optimal cards;
- report out-of-sample rank/prize distributions and the number of candidate strategies searched;
- preserve a simple baseline (all highest-probability picks) and require economically meaningful improvement over it.

The conclusion should be modest: game-theoretic optimization can improve a pool entry's chance of separating from a concentrated field, but it cannot manufacture predictive edge. The strongest evidence is a calibrated model whose advantage persists under alternate field assumptions and genuinely held-out seasons.

