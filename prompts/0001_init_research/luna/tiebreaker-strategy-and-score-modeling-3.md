# Tiebreaker strategy and score modeling

## Scope and the strategic object

The weekly game is a two-stage contest. First, entrants receive one point per correctly selected winner. Only after conditioning on the event that several entrants have the same maximum (or otherwise tied) number of correct picks does the score guess allocate the prize. Thus the relevant objective is not “minimize expected score error” in isolation. For an entrant (i), it is

\[
  \Pr(i\text{ wins the weekly prize})=
  \sum_k \Pr(K_i=k)\Pr(i\text{ wins the tiebreak}\mid K_i=k),
\]

with the second term itself depending on the distribution of the other entrants who have (K=k). The score guess has no first-order effect when the entrant is not in the tied set, but can have a large marginal value at the upper tail of (K), where one additional tie-breaking win converts a near-zero prize probability into the entire weekly prize (or a share, if rules split ties).

This memo assumes the pool rule in the project brief: predict every game winner, and predict the final score of the last game; among tied weekly point totals, the closest score wins. The exact distance rule (total-points error, two-dimensional team-score error, or another convention) should be recorded explicitly before modeling. The recommendations below cover each case.

## What is actually a contest among tied entrants?

Let (Y=(Y_H,Y_A)) be the realized home/away score and (g_i) an entrant's guess. If the rule uses total points, define (T=Y_H+Y_A), (t_i=g_{iH}+g_{iA}), and loss (d_i=|t_i-T|). If it uses exact team scores, a natural loss is (d_i=\|g_i-Y\|_1) (Manhattan), (\|\cdot\|_2), or lexicographic absolute errors; these are not equivalent. If the rule says “closer to the true final score” without specifying, do not silently choose one: ask the organizer or implement a configurable rule.

Conditional on a tied set (S), entrant (i)'s payoff is

\[
  u_i(g_i;Y,g_{-i})=
  \frac{1\{d_i<\min_{j\in S\setminus i}d_j\}}{1+\#\{j\ne i:d_j=d_i\}}
\]

when exact ties split the prize. The best response is therefore a *contest* choice:

\[
 g_i^*=\arg\max_g\Pr\{d(g,Y)<D_{-i}\mid i\in S\},
\]

where (D_{-i}) is the closest opponent distance. Expected score accuracy is only a proxy. A guess at the modal score can have excellent calibration but poor contest value if many opponents choose the same mode. Conversely, a slightly less likely score can be optimal when it captures a sparsely occupied region of the opponent guess distribution.

The “beauty contest” literature supplies the relevant game-theoretic analogy: players choose numbers to be close to a function of other players' choices, and success requires predicting higher-order beliefs, not merely the underlying random variable. Experimental work finds that people do not generally converge immediately to the fully rational equilibrium; heterogeneous levels of strategic reasoning persist ([Nagel-style guessing-game discussion and experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC5303671/); Duffy and Nagel's robustness experiments are summarized by the [Economic Journal record](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-0297.1997.tb00075.x)). **Inference:** the pool's score tiebreaker is not literally a p-beauty contest—the target is the game score, not a function of guesses—but the same crowd-avoidance logic applies whenever guesses cluster.

## A practical model of entrant guesses

Model the game outcome first, and the entrants second. A score model should produce a joint predictive distribution (p(Y_H,Y_A\mid X)), where (X) includes the pre-submission market moneyline, spread, total, home field, injuries/news available at the deadline, and season information. Baker and McHale present an NFL point-process model for exact scores and report that it was marginally outperformed by the betting market in out-of-sample forecasting; importantly, their model uses spread and over/under information and respects football's multiple scoring modes ([International Journal of Forecasting](https://www.sciencedirect.com/science/article/abs/pii/S0169207012001070)). NFL scoring rules themselves create a non-smooth score distribution: touchdowns, conversions, field goals, and safeties have different point values ([official NFL Rule 11](https://operations.nfl.com/media/gsaaatbb/2023-rulebook.pdf)).

For opponent behavior, use a mixture rather than one normal distribution. A useful conceptual decomposition is:

\[
 q_j(g\mid X)=
 \sum_a \pi_{ja}(X)q_a(g\mid Y\text{-forecast},X),
\]

where archetypes (a) might include:

* market follower: maps spread and total to a conventional score (for example, favored score near “spread plus half the total” and underdog near “half the total minus spread”);
* favorite/underdog narrative picker: rounds one side to a salient touchdown/field-goal score;
* mean/modal forecaster: picks the highest-probability or median score;
* round-number anchor: uses 20–17, 24–17, 27–24, 30–20, etc.;
* contrarian/differentiator: deliberately moves away from a crowded market score;
* low-information/random or persistent personal heuristic.

These labels are modeling conveniences, not claims about individuals. Fit a hierarchical model that allows player-level tendencies to shrink toward population tendencies. Estimate the empirical mass at each score, at totals, at differences, and at distances from the market-implied center. Include a small continuous/noise component so the model does not assign zero probability to unobserved guesses.

### Clustering and strategic differentiation

NFL guesses will predictably cluster for two distinct reasons. First, the market total and spread provide a public common signal. Second, football score increments make some outcomes salient or structurally likely. The official scoring values (3 for a field goal, 6 for a touchdown before a try, 7 after a one-point try, 8 after a two-point try, and 2 for a safety) make 3/7-based scores more natural than arbitrary integers ([NFL scoring rules](https://operations.nfl.com/rules-officiating/2026-nfl-rulebook), [Rule 11 PDF](https://operations.nfl.com/media/gsaaatbb/2023-rulebook.pdf)). Exact-score forecasting research likewise notes that the NFL has several scoring types and that betting markets conventionally publish spread and over/under rather than exact scores ([Baker and McHale](https://www.sciencedirect.com/science/article/abs/pii/S0169207012001070)).

**Inference:** crowding is likely to be strongest near (i) the market-implied score pair, (ii) round tens and common football scores, and (iii) scores that preserve the predicted winner. A rational tie-breaker should therefore optimize against *opponent occupancy*, not simply move to a bizarre “scorigami” score. The move should be large enough to escape the modal bin but small enough to retain meaningful probability under (p(Y)). In a discrete score space, evaluate every plausible pair rather than applying a continuous “add 1 point” rule.

For a candidate (g), Monte Carlo estimate conditional win probability as

\[
 V(g)=E_Y\left[\Pr_{G_{-i}}(d(g,Y)<\min_j d(G_j,Y))\right],
\]

with (G_j) drawn from the behavior model of opponents *conditional on their being in the tied set*. If exact ties split, replace the indicator by the appropriate split payoff. If the player's forecast is also used to generate which winner-pick records tie, jointly simulate winner picks and scores; do not estimate the score tiebreaker against an unconditional population when the tied population is systematically different.

## Dependence between winner pick and score guess

The final-game winner pick and score guess should not be modeled independently. A score pair almost always implies a winner, and people generally make their score guess after (or simultaneously with) choosing the winner. Define (W_i) as the selected winner and (G_i) as the ordered score pair. Estimate

\[
 q_i(G\mid W,X),
\]

or, for totals-only rules, (q_i(T\mid W,X)), with separate distributions for favorite-picked and underdog-picked games. A player choosing the favorite may use 27–17, while an underdog pick may use 24–20; forcing the same score distribution for both creates impossible or strategically distorted simulations. The dependence also runs in the other direction: candidates that maximize tiebreak value may have to obey the chosen winner, so optimize over (g) subject to (\operatorname{winner}(g)=W_i), unless the organizer permits an internally inconsistent guess.

At the pool level, condition on the entrant's entire winner-pick vector, or at least its final-game winner and total correct count. The final-game winner is often a relatively high-consensus pick, so the tied set can overrepresent the market-following archetype. **Inference:** if the last game is a close matchup, score guesses conditional on picking each side may be more dispersed and may exhibit stronger strategic differentiation; if it is a heavy favorite, both (W) and (G) will likely be concentrated, making tiebreak optimization more valuable.

## When does tiebreak optimization materially change weekly EV?

It matters when all three conditions are present:

1. The probability of reaching the tied top score is non-trivial. This is higher in large pools, in weeks with many high-consensus games, and when entrants' pick vectors are correlated.
2. The score guess can materially change the conditional chance of winning the tied set. If opponents are diffuse or the realized score is unlikely under every candidate, optimization has little leverage. If 20% of tied opponents choose one crowded score and the candidate can retain similar outcome probability while moving to a low-occupancy neighbor, leverage is large.
3. The weekly prize is large relative to the season objective. The correct comparison is (\Delta EV_{week}=P(\text{tie})\times P(\text{win tie improvement})\times\text{prize share}), plus any effect on season rank or future eligibility. A change in score guess does not improve the one-point winner score, so it should not be credited outside the tied-event probability.

The gain is likely small in a small pool with a unique weekly leader and large in a 155-entry pool when the top score is frequently shared. It is also larger for a player whose winner picks are already close to the modeled optimum: once winner-pick EV is saturated, the score guess is one of the few remaining levers. **Inference:** use a counterfactual simulation with the same winner strategy and two score policies (calibrated modal forecast versus contest-aware forecast); report the distribution of weekly prize EV, not only average absolute score error.

## Historical estimation without leakage

Use only information available at the actual pick deadline. For each historical week, freeze market lines at a pre-declared timestamp (ideally the pool lock time), freeze injuries and news at that timestamp, and retain the submitted guesses exactly as observed. The realized score and whether an entrant tied are outcomes, unavailable when the guess was made.

Use rolling or expanding, strictly forward validation: train behavior parameters on weeks before week (t), predict week (t), then advance. Do not let a player's later guesses, end-of-season archetype label, final standings, or the realized game score enter the week-(t) feature set. Avoid selecting the “best” score candidate using the realized score; that is direct target leakage. All transformations that learn frequencies (score histograms, clustering, player priors, market calibration) must be fitted inside each training fold.

For each past week, preserve the selection mechanism:

* generate the entrant's modeled winner picks and determine the simulated tied set, or reweight observed entrants by the probability that their pick vector would tie under the proposed strategy;
* estimate (q(G\mid W,X,\text{entrant archetype})), then condition it on (K=k) or on being in the observed top/tied group;
* evaluate proper score-distribution metrics (log score or calibration) separately from contest metrics (tie-win rate, shared-prize EV, and regret versus the best candidate in hindsight);
* use bootstrap resampling by week, not by individual guess alone, because all entrants in a week share the same realized score and market information.

If the historical file does not record submission timestamps, treat market-line timing as uncertain and run sensitivity analyses using opening, midweek, and pre-kickoff snapshots. If it does not record whether ties split the prize, report both winner-take-all and split-prize calculations. Sparse player histories require shrinkage; a player-specific “contrarian” label based on a handful of guesses is more likely noise than exploitable strategy.

## Recommended policy

1. Clarify and encode the distance and prize-splitting rules.
2. Build a joint pre-deadline score distribution using market total/spread and NFL scoring constraints.
3. Fit opponent guess mixtures, including round-number and market anchors, with player-level shrinkage.
4. Estimate score guesses conditional on the chosen final-game winner and on the tied/top-score selection event.
5. Choose the candidate maximizing simulated conditional prize EV, with a modest penalty for model uncertainty; retain the best-calibrated candidate if the EV difference is within uncertainty.
6. Backtest with rolling, timestamp-faithful folds and report whether the tiebreak policy changes prize EV materially—not merely whether it lowers score error.

The central strategic conclusion is conditional: tiebreak optimization is a crowd-modeling problem layered on top of score forecasting. It is worth attention when ties are common and guesses are concentrated; it is not a reason to sacrifice a materially better winner-pick strategy or to chase implausible, unoccupied scores.

## Sources and inference boundary

The NFL scoring values and official game rules are sourced from NFL Football Operations' [2026 rulebook page](https://operations.nfl.com/rules-officiating/2026-nfl-rulebook) and [Rule 11 PDF](https://operations.nfl.com/media/gsaaatbb/2023-rulebook.pdf). The exact-score modeling and market comparison are sourced from Baker and McHale, [“Forecasting exact scores in National Football League games,” International Journal of Forecasting](https://www.sciencedirect.com/science/article/abs/pii/S0169207012001070). Strategic heterogeneity and higher-order reasoning are sourced from experimental guessing-game work ([PMC study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5303671/) and [Duffy/Nagel Economic Journal record](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-0297.1997.tb00075.x)). Claims about this particular pool's clustering, conditional dependence, the size of EV gains, and which archetypes dominate are explicitly marked as inferences and should be tested by the leakage-controlled backtest above.
