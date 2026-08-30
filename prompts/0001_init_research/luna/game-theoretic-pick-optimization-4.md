# Game-Theoretic Pick Optimization: model-risk review

## Bottom line

The optimizer should be treated as a decision aid, not an oracle. In a weekly survivor/pool contest, the objective is usually to maximize the probability of being alive (and, secondarily, the conditional chance of finishing first), not to maximize the expected number of correct picks or a point estimate of expected utility. A complicated optimizer can lose to “pick the strongest favorite” because it compounds three noisy estimates: win probability, opponent ownership, and the contest's tie/elimination mechanics. The default policy should therefore be a conservative favorite baseline, with deviations permitted only when an uncertainty-adjusted edge is both material and stable.

This is a direct instance of the optimizer's curse: selecting the largest estimated value among noisy alternatives makes the selected estimate optimistically biased even when every individual estimate is unbiased. Smith and Winkler recommend Bayesian shrinkage as disciplined skepticism ([Smith & Winkler, *Management Science*, 2006](https://doi.org/10.1287/mnsc.1050.0451)).

## What game is actually being optimized?

Let (i) index available teams, (p_i=P(W_i)) be the team's true win probability this week, and (q_i) be the fraction of opponents selecting it. The pool's future state matters: (s) can encode one's remaining teams, opponents' remaining options, week, and any survival/placement rules. A policy π maps state and observed information to a pick.

For a simple one-week approximation, if all picks are independent conditional on probabilities, the probability of surviving with team (i) is (p_i). That is enough to justify a favorite baseline. Ownership only matters through the joint outcome: a popular pick creates many co-survivors when it wins, while a contrarian pick can create differentiation when it wins but also increases elimination risk. A useful diagnostic—not a universal objective—is:

\[
U_i = P(\text{win with }i) \times P(\text{finish/advance}\mid W_i, q_i, s).
\]

The second term must be simulated from explicit assumptions about opponent behavior. It cannot be inferred from ownership alone. If the pool is small or ownership is stale, optimizing (U_i) may be less reliable than maximizing (p_i).

For a simulated contest with scenarios (z=1,\ldots,M), estimate the survival/placement utility as

\[
\hat U_i = \frac1M\sum_{m=1}^M u(i,z_m).
\]

Do not report a ranking without uncertainty. For bounded utility, the Monte Carlo standard error is approximately

\[
SE(\hat U_i)=\sqrt{\widehat{Var}[u(i,z)]/M}.
\]

Comparing many teams creates a ranking-and-selection problem: even a high-ranked candidate can be there because its simulation noise was favorable. Ranking/selection literature explicitly treats simultaneous comparisons as a source of error requiring multiple-comparison controls ([Goldsman, Nelson & Song, *Winter Simulation Conference*, 1994](https://repository.lib.ncsu.edu/bitstreams/e38db444-5682-4d95-a546-a7916012174d/download)).

## Main failure modes

### Optimizer's curse and winner's curse

The maximum of noisy \hat U values is systematically too high. The effect grows with the number of candidates, model variants, and scenario knobs searched. A one-decimal “edge” is not evidence when dozens of teams, ownership perturbations, and random seeds were tried. Shrink candidate values toward a conservative prior or baseline, and show posterior intervals rather than a single sorted list.

### Uncertain win probabilities

The model's (p_i) is an estimate, not a fact. Injury news, quarterback status, weather, line movement, and model misspecification create both sampling and structural uncertainty. A narrow interval generated only from Monte Carlo simulation understates this risk: it captures simulation error conditional on (p_i), not error in (p_i) itself. Use a calibrated ensemble or a posterior distribution (p_i^{(b)}), and propagate it into every contest simulation.

### Noisy, endogenous ownership

Ownership (q_i) is often a small-sample forecast, and the forecast changes as participants react to the same public information. It is also strategic: an entrant may intentionally avoid the consensus, and late news can shift the distribution. Treat (q_i) as an interval or distribution, not a fixed scalar. Stress at least low/base/high ownership scenarios and include a “copy-the-favorite” adversary. If changing (q_i) over a plausible range changes the recommended team, label the result fragile.

### Correlated candidates and scenarios

Candidate utilities are correlated because teams share opponents, weather regimes, injury assumptions, and contest outcomes. Independent per-team intervals exaggerate effective evidence. Simulate common random numbers and shared latent states (for example, a game-environment or injury/news factor), and compute the covariance of candidate utilities. A diversified-looking list of picks may really be one bet on the same latent assumption.

### Monte Carlo ranking error

Increasing (M) reduces simulation noise but does not fix misspecified (p_i), (q_i), or opponent policy. Use common random numbers when comparing candidates, sequentially allocate simulations to near-ties, and stop ranking when confidence intervals overlap materially. A practical rule is to select (i) only if its lower confidence bound beats the baseline's upper bound by a policy margin; otherwise return the baseline or a tie set.

### Historical overfitting and strategic feedback

Past contests are not independent laboratory trials. Rules, participant composition, information timing, and public models change. Tuning an ownership transform or contrarian bonus on the same seasons used for evaluation is data leakage. Further, publishing recommendations changes future ownership: the policy is part of the game and its own historical performance is not stationary. Forecasting-competition research finds that incentives to “win the competition” can make reports strategically untruthful, and recommends treating competitions as complements to aggregation algorithms ([Anunrojwong, Balseiro & Besbes, *Management Science*, 2023](https://doi.org/10.1287/mnsc.2022.4410)).

## Recommended robust objective

Represent uncertainty by a set or posterior over θ = (p, q, opponent policy, correlation structure, and contest rules). For each candidate, evaluate the lower-tail utility:

\[
V_i = \min_{\theta\in\Theta} E_{z\sim\theta}[u(i,z)]
\]

or a softer risk measure such as a lower posterior quantile (Q_{\alpha}(U_i)), with α around 0.10–0.25 chosen before seeing the week. A regret-aware alternative is

\[
R_i = \max_{\theta\in\Theta}\left(\max_j E_\theta[u(j,z)]-E_\theta[u(i,z)]\right),
\]

then choose the candidate with smallest (R_i), subject to a survival floor. This is intentionally conservative: it prevents a contrarian pick from winning solely under one optimistic ownership model. A Bayesian hierarchical model can partially pool teams/weeks and shrink extreme estimates; posterior predictive simulation naturally propagates parameter uncertainty. The Bayesian adjustment rationale is the central remedy in [Smith & Winkler (2006)](https://doi.org/10.1287/mnsc.1050.0451).

Use a constrained objective rather than an unconstrained “contrarian score”:

\[
\max_i\; Q_{\alpha}(U_i) \quad\text{s.t.}\quad
Q_{\beta}(P(\text{survive}\mid i)) \ge s_{min},
\quad |p_i-p_{base}|\le\delta_p \text{ unless edge evidence passes}.
\]

The baseline can be the highest conservative win-probability team, a market-implied favorite, or a pre-registered ensemble favorite. The “no-edge gate” should return the baseline when (a) the posterior probability that a candidate beats baseline is below a threshold, (b) the lower confidence/credible bound on its utility advantage is non-positive, or (c) the recommendation is unstable across plausible (q), (p), and correlation scenarios.

## Candidate regularization and selection algorithm

1. Build a small candidate set: baseline favorite plus only substantively justified alternatives. Penalize search breadth; do not manufacture candidates from every model permutation.
2. Calibrate (p_i) on rolling, time-ordered data and evaluate with proper scoring rules and reliability plots. Proper scoring rules are designed so truthful probabilities optimize expected score ([Gneiting & Raftery, *JASA*, 2007](https://doi.org/10.1198/016214506000001437)).
3. Model ownership as (q_i\sim D_i), with explicit effective sample size and bounded stress scenarios. Include correlated opponent picks where appropriate.
4. For each posterior/stress draw θ, simulate all candidates on common contest scenarios. Estimate (U_i), lower quantiles, pairwise win probabilities (P(U_i>U_0)), and regret.
5. Apply shrinkage toward the baseline: (\tilde U_i=\lambda_i\hat U_i+(1-\lambda_i)U_0), where λ decreases with posterior variance, candidate complexity, and distance from the baseline. Prefer a fixed, pre-registered λ rule to tuning it weekly.
6. Require a practical margin (m): recommend an alternative only if (Q_{\alpha}(U_i-U_0)>m), (P(U_i>U_0)>\tau), and the recommendation survives all declared stress slices. Otherwise output baseline plus a “no robust edge” explanation.
7. For near ties, return an equivalence set rather than false precision. If the user must choose one, use the baseline tie-breaker.

## Evaluation protocol

Use rolling-origin, season-forward holdouts: freeze the policy and all hyperparameters before each held-out week, simulate only information available at the decision deadline, and compare against (1) strongest favorite, (2) market/consensus favorite, (3) random legal pick, and (4) a simple ownership-aware heuristic. Report survival rate, pool win/top-k rate, calibration/Brier or log score for (p), regret relative to the best hindsight legal pick, and turnover/complexity. Bootstrap by season or contest—not individual games only—to preserve temporal dependence. Include ablations for ownership, uncertainty, and strategic response. A complex policy should be adopted only if gains persist across seasons and beats the favorite baseline after uncertainty intervals; otherwise simplicity is the robust result.

## Operational safeguards

- Version and timestamp inputs; lock a decision deadline and prohibit post-outcome feature leakage.
- Display (p) and (q) intervals, effective simulation count, sensitivity range, and baseline comparison beside every recommendation.
- Flag stale, missing, or highly concentrated ownership and downgrade to baseline.
- Never let Monte Carlo seed, candidate ordering, or tiny unrounded differences decide a pick.
- Keep a permanent audit log of the candidate set, posterior draws, stress grid, and gate outcome.

The key skeptical conclusion is falsifiable: if the optimizer cannot clear its no-edge gate and holdout test against the strongest-favorite baseline, it should not be used to force differentiation. In a finite, noisy pool, declining to claim an edge is itself the game-theoretically rational action.
