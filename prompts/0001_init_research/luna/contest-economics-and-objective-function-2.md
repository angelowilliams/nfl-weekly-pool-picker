# Contest economics and objective function

## Scope and bottom line

The pool is a repeated rank-order contest: 155 entrants pay an entry fee, each week’s score is the number of correct binary game predictions, and there are both weekly prizes and season prizes. The optimizer should therefore estimate a *distribution of rank and payout*, not merely maximize expected correct picks. My recommendation is to maintain three separately reported objectives:

1. cash expected value (EV),
2. probability of at least one meaningful prize (and probability of each prize tier), and
3. a risk-sensitive utility objective chosen by the player.

Use cash EV as the default scientific objective, with probability/utility as sensitivity analyses. A claim that a weekly-focused strategy has an edge is credible only if it survives out-of-sample simulation against realistic opponent behavior and remains positive after entry cost, tie rules, and dependence across weeks are included.

The contest literature supports treating prize concentration and risk attitudes as behaviorally important, rather than assuming every entrant is risk-neutral. Experiments find highest effort under winner-take-all contests, but more equitable prize sharing produces higher payoffs and makes effort less sensitive to noise and measured risk aversion ([Winner-take-all and proportional-prize contests](https://www.sciencedirect.com/science/article/pii/S0167268118300234)). A multi-prize risk-aversion model explicitly represents expected utility as probabilities of each rank multiplied by rank prizes ([Multi-prize contests with risk-averse players](https://www.sciencedirect.com/science/article/abs/pii/S0899825621000907)).

## Assumptions to make explicit

These are assumptions, not facts established by the supplied context:

- The weekly prize is 7x and the entry fee is x; the number and amounts of season prizes are currently unspecified.
- A week has (G_t) games. A pick vector (a_t) has one team per game, and realized score (S_t(a_t,omega_t)in{0,ldots,G_t}).
- All 155 entries are eligible every week, or ineligible/late entries can be represented explicitly. Attrition matters for season rank and must not silently be treated as 155 active entrants forever.
- The stated score tiebreaker is a final-game score guess. It gives an ordering only if the rule (absolute error, then possible secondary rules) is fully specified. If it cannot separate players, the rules must say whether prize money is split, carried over, or randomly assigned. Public pick’em rules illustrate both approaches: CBS says a remaining weekly tie splits the weekly prize ([2026 CBS Pick’em rules](https://www.cbssports.com/fantasy/football/games/pickem/rules)); another pool’s rules state equal splitting ([Pick Em! pool rules](https://pickemnfl.com/helpRules.asp)).
- Moneyline probabilities are forecasts, not truth. Convert odds to no-vig probabilities (or model bookmaker margin) and preserve uncertainty/correlation between games.
- The entrant’s pick does not change game outcomes. It can change only their rank, their tie-break score, and possibly the future behavior of other entrants if choices are observable.

## Formal payout model

Let (i) index entrants and (t=1,ldots,T) weeks. Define weekly score (S_{it}), weekly rank (R_{it}), and season score (C_i=sum_t S_{it}) (or the actual rules’ cumulative score). Let (Z_{it}) be the final-game score guess and (Z_t^*) the true final score. A simple tiebreak distance is (D_{it}=|Z_{it}-Z_t^*|); rank is ordered by descending (S), then ascending (D), then any stated secondary rule.

For a weekly prize vector (w_t(r)), weekly cash is

\[
W_{it}=w_t(R_{it}).
\]

For a season prize vector (v(r)), season cash is (V_i=v(R_i^{season})). If ties split the relevant prize, define (K) tied winners and replace the rank prize by (w/K) (or, more generally, divide the sum of occupied rank prizes among tied players according to the written rules). Do not model a tiebreaker as a split if the real rules deterministically resolve it.

The entrant’s total net cash is

\[
X_i=\sum_{t=1}^T W_{it}+V_i-\text{entry fee}-\text{other costs}.
\]

For candidate strategy (a), Monte Carlo estimate

\[
EV(a)=E[X(a)] = \frac1M\sum_{m=1}^M X^{(m)}(a).
\]

Report the decomposition (E[\sum W_t]), (E[V]), entry cost, and their standard errors. A strategy can increase weekly EV while materially reducing season EV, or vice versa; one scalar “points expected” hides that trade-off.

If the weekly purse is exactly (7x), and there is one winner with no tie, the gross weekly prize conditional on winning is 7x. The relevant value is instead

\[
E[W_t]=7x\,P(\text{sole weekly winner})
\]

under a sole-winner rule, or (7x,E[1/K]) times the event probability under equal splitting. Ties are often the largest difference between “probability of finishing first” and cash EV.

## Cash EV, utility, and risk preferences

Risk-neutral cash EV is appropriate if the goal is expected dollars over repeated comparable pools and the entry fee is affordable. A player who values a high chance of any payout should also track

\[
P(X>0),\quad P(W_t>0\text{ for some }t),\quad P(R^{season}\le r),
\]

and downside quantiles such as (q_{0.05}(X)). A useful constrained formulation is maximize (E[X]) subject to (P(X<0)\le\alpha), or maximize (P(X\ge h)) for a specified prize target (h).

For a utility-minded player, use a concave utility such as (u(x)=\log(w_0+x)) (only when (w_0+x>0)) or CRRA (u(x)=((w_0+x)^{1-\gamma}-1)/(1-\gamma)). Optimize (E[u(X)]), not (u(E[X])). Kelly’s original result motivates log-wealth growth for repeated fair/known-odds gambles, but this pool is a finite contest with a fixed entry fee, so Kelly is a sensitivity benchmark rather than a default ([Kelly, “A New Interpretation of Information Rate”](https://onlinelibrary.wiley.com/doi/abs/10.1002/j.1538-7305.1956.tb03809.x)).

Use a nonnegative wealth baseline (w_0) and show results over a grid of (gamma). Never infer a user’s risk aversion from one season’s picks alone: contest research finds the effect of risk aversion on winning probability can be ambiguous and depends on relative advantage ([Contests as selection mechanisms: impact of risk aversion](https://www.sciencedirect.com/science/article/pii/S0167268118300945)). Reference-dependent loss aversion may also change behavior and optimal prize allocation ([Multi-prize contests with expectation-based loss-averse players](https://www.sciencedirect.com/science/article/pii/S0165176521001981)).

## Why a weekly-specialist edge is plausible—and why it may vanish

Suppose entrants choose a mixture of goals. A season optimizer may prefer a conservative, popular pick that protects cumulative score, while a weekly optimizer may choose a less popular but sufficiently likely team to create rank separation. The weekly specialist can have higher (P(\text{weekly sole win})) if (a) opponents’ picks are concentrated, (b) a contrarian outcome has enough model probability, and (c) the specialist’s increased weekly variance is not offset by lower season rank.

However, “different from opponents” is not itself value. For a pick vector (a), the relevant quantity is the joint probability of beating every opponent after scores and tiebreaks:

\[
P(R_{t}(a)=1)=P\left(S_t(a)>\max_j S_{jt}\ \text{or winning the specified tiebreak}
\right).
\]

The edge disappears when opponents are already near-market-optimal, when the contrarian pick’s win probability is too low, when tie splitting is frequent, or when season prizes dominate weekly prizes. It can also be competed away if the pool observes and imitates the specialist.

The hypothesis should be tested as a counterfactual, not asserted from intuition:

- Estimate each entrant’s latent strategy conditional on information available at submission time (market favorite, home/away, public consensus, prior score, season standing).
- Generate opponent pick vectors from that model, including a “balanced” latent type and a “weekly specialist” type.
- For each week, compare market-favorite baseline, maximum weekly-win probability, maximum weekly cash EV, maximum season EV, and a blended objective under identical simulated outcomes.
- Use paired random seeds/common game-outcome draws so strategy differences are not Monte Carlo noise.
- Evaluate distributions, confidence intervals, and the probability that the specialist beats the baseline—not just the mean.

## Incentives and entrant behavior

Prize concentration changes effort and risk-taking. Tournament evidence generally predicts that a larger spread between winner and loser prizes increases effort, while experiments show risk aversion and utility of winning materially affect behavior ([Prize Structure and Information in Tournaments](https://faculty.wharton.upenn.edu/wp-content/uploads/2012/04/Prizestructure.pdf); [Winner-take-all and proportional-prize contests](https://www.sciencedirect.com/science/article/pii/S0167268118300234)). In this pool, “effort” means research, timing, information use, and willingness to choose a nonconsensus team—not changing the game’s probability.

Model an entrant type (k) with a conditional distribution (P(a_{it}\mid k,\mathcal I_t)), and estimate type shares. A utility model for a type can be

\[
U_k(a)=E_k[u_k(X)]-c_k(a)+\eta_k\,P_k(\text{weekly prize}),
\]

where (c_k) captures research/time cost and (eta_k) captures psychological value of a weekly win. This is a behavioral model for opponent generation, not a claim that the optimizer knows each person’s utility. Include persistence (the same entrant’s type across weeks), learning after results, late-season standing effects, and strategic abandonment after falling behind.

## Implementation guidance

Keep payout configuration separate from prediction code. Required inputs include: weekly purse and season purse vectors; tie and tiebreak rules; active entrant count; entry/late-submission rules; and the precise season scoring rule. Add invariant tests that total awarded cash equals the purse under every tie configuration.

For each simulation path:

1. Draw correlated game outcomes from calibrated market probabilities.
2. Draw opponent picks conditional on entrant type and information set.
3. Insert the candidate picks and tiebreak guesses.
4. Score all entrants, apply exact rank/tie logic, and record weekly and season payouts.
5. Aggregate EV, payout probabilities, quantiles, and utility.

Use nested or bootstrap resampling for uncertainty in market probabilities and type shares. Separate training weeks from test weeks; tune no strategy on the held-out weeks. Since one season gives few independent weekly observations, report sensitivity rather than a single overconfident estimate.

## Failure modes

- **Wrong objective:** maximizing expected points rather than expected payout/rank.
- **Tie error:** counting every tied first place as a full 7x win, or splitting a prize when the score tiebreaker would resolve it.
- **Prize ambiguity:** treating “7x” as a guaranteed weekly return without modeling multiple winners or a changing purse.
- **Double counting:** simulating weekly prize and season prize as independent when the same scores determine both.
- **Leakage:** using final outcomes, closing lines, or later standings to model picks that were made earlier.
- **Overfitting archetypes:** fitting many player clusters to one season and mistaking noise for stable preferences.
- **Ignoring dependence:** treating games as independent despite shared information, common weather/news, or correlated market errors.
- **False specialization edge:** finding a higher weekly win rate but a lower cash EV after ties and season payouts.
- **Behavioral nonstationarity:** assuming entrants’ objectives stay fixed after wins, losses, elimination, or public strategy exposure.
- **Utility misuse:** optimizing log utility when total wealth can reach zero/negative, or presenting a risk-sensitive answer as universally optimal.

## Empirical questions that decide the project

1. What fraction of the actual purse is weekly versus season-long, and what exact season prize vector applies?
2. How often do weekly score ties survive the final-score tiebreaker, and how is residual tie money handled?
3. What is the observed distribution of duplicate pick vectors and favorite concentration?
4. Do players near the season lead become more conservative, and do players far behind become more contrarian?
5. Does a player’s pick behavior predict weekly-prize pursuit independently of skill (e.g., contrarian rate, variance, tiebreak dispersion)?
6. Across held-out weeks, does a weekly-EV optimizer improve weekly cash EV without losing more season EV than it gains?
7. How sensitive is the result to no-vig probability calibration, market-error correlation, and entrant-type mixture?
8. Is the strategy robust when all opponents update toward the discovered policy?

## Recommended decision rule

Publish a primary recommendation as the strategy with the highest held-out mean net cash EV, with a statistical uncertainty interval and a transparent payout decomposition. Also publish the Pareto frontier of weekly EV versus season EV and the risk-sensitive results for plausible utility parameters. Call the weekly-specialization hypothesis supported only if it improves net total EV (or a predeclared utility) against the balanced baseline in out-of-sample simulations and remains positive under reasonable tie, market-calibration, and behavioral sensitivities.
