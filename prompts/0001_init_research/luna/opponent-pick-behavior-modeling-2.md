# Opponent pick-behavior modeling: a Bayesian hierarchical choice model

## Scope and estimand

The object to simulate is the distribution of observed entrant picks, not a claim about what a player *should* pick. For entrant (i), week (w), and eligible alternative (j), define (y_{iw}\in\mathcal A_{iw}) and

\[
 p_{iwj}=P(y_{iw}=j\mid\mathcal I_w,H_i),\qquad
 P(y_{1w},\ldots,y_{N_w w}\mid\mathcal I_w,H_{1:N_w}).
\]

The second expression—the joint field distribution—is the forecasting target. Independent marginals can produce an incoherent synthetic field and understate uncertainty in the number of entrants selecting a popular team. Choice-model foundations and conditional logit are covered by [McFadden's discrete-choice work](https://eml.berkeley.edu/~mcfadden/discrete.html) and [Train's *Discrete Choice Methods with Simulation*](https://eml.berkeley.edu/books/choice2.html).

## Recommended hierarchical model

Use a categorical/softmax likelihood with a separate missing-pick process:

\[
 y_{iw}\mid z_{iw}=1\sim\mathrm{Categorical}(p_{iw1:J}),\quad
 p_{iwj}=\frac{\exp(\eta_{iwj})}{\sum_{k\in\mathcal A_{iw}}\exp(\eta_{iwk})},
\]
\[
 z_{iw}\sim\mathrm{Bernoulli}(q_{iw}),\quad
 \mathrm{logit}(q_{iw})=\gamma_0+\gamma^\top m_{iw}+u_i^{miss}.
\]

If a deadline forces a valid pick, omit (z); if late, invalid, or absent records are observed, retain explicit categories. Do not silently treat absence as a random team choice. Rubin's [missing-data framework](https://doi.org/10.1002/9780470316696) makes the missingness assumption part of the estimand.

For team/game (j), use only point-in-time covariates:

\[
\begin{aligned}
\eta_{iwj}={}&\alpha+\beta_M\operatorname{logit}(\pi^{mkt}_{wj})
 +\beta_F Favorite_{wj}+\beta_A Affinity_{ijw}\\
 &+\beta_C\operatorname{logit}(\pi^{cons}_{wj})
 +\beta_S Standing^{asof}_{wj}+\beta_T f(Time_{iw},\Delta t_{iw})\\
 &+a_i+b_w+c_{team(j)}+d_{game(j)}+x_{iwj}^{\top}\theta_i .
\end{aligned}
\]

Here (pi^{mkt}) is a vig-adjusted market win probability available before the deadline (with timestamp), Favorite distinguishes favorite/underdog, Affinity captures entrant-specific team attachment, (pi^{cons}) is lagged or deadline-time consensus share, and Standing(^{asof}) is measured before the pick. Exclude realized results, final standings, post-deadline line moves, or consensus calculated using the target pick. Time may include week, season age, hours-to-kickoff, and a parsimonious smooth trend. Scale continuous predictors and use selective interactions (for example, affinity may matter more in close games).

### Levels and partial pooling

The structure is crossed rather than a simple tree: teams recur across weeks and games, while entrants choose among alternatives. Use crossed random effects where supported:

* **Entrant:** (a_i) is baseline propensity; (\theta_i) contains entrant slopes for market following, favorite preference, consensus imitation, affinity, and time sensitivity. Use (\theta_{ir}\sim N(\mu_r,\tau_r^2)), (a_i\sim N(0,\tau_a^2)), with regularizing half-normal or half-(t) priors on (\tau). This shrinks sparse entrants toward the population while retaining veteran heterogeneity.
* **Week/season:** (b_w) captures pool-wide salience and calendar/rule effects. A mean-reverting evolution (b_w=\rho b_{w-1}+\epsilon_w) represents drift; evolve only plausibly changing coefficients.
* **Team:** (c_t) captures persistent popularity beyond measured market strength. Separate latent team popularity from entrant affinity to avoid double counting. Team-by-week shocks can represent news or primetime salience, but should be strongly regularized.
* **Game/alternative:** (d_g) captures matchup presentation or game salience. Game and team effects are confounded when each game has two teams, so impose sum-to-zero constraints or a reference level.

The core partial-pooling argument is developed in [Gelman and Hill's multilevel-model text](https://www.cambridge.org/core/books/data-analysis-using-regression-and-multilevelhierarchical-models/32A29531C7FD730C3A68951A17A66A23); a practical Bayesian implementation is [Bürkner's `brms` paper](https://doi.org/10.18637/jss.v080.i01). Softmax utilities require a reference alternative, centered effects, or sum-to-zero constraints because adding a common constant changes nothing.

### Common shocks and consensus

Entrants share lines, media, and public consensus, so conditional independence without common shocks understates herd risk. Add observed consensus share while retaining a residual week shock (h_w), use a centered logistic-normal vector of alternative shocks (h_{wj}), or use a Dirichlet-multinomial layer for overdispersed weekly counts. The latter is a count model, not a replacement for entrant histories. If consensus is estimated from this same pool, use leave-one-entrant-out or lagged consensus and propagate its uncertainty; never condition on future observed counts when forecasting them.

## Turnover, sparse histories, and temporal drift

Represent participation as a time-varying panel. A first appearance receives the population prior; a returning entrant carries forward a posterior state. A dynamic entrant coefficient may follow

\[
 \theta_{i,w}=\theta_{i,w-1}+\omega_{i,w},\qquad \omega_{i,w}\sim N(0,Q),
\]

or a mean-reverting AR(1). For an entrant absent in week (w), do not manufacture a choice: skip the choice likelihood, while evolving the latent state only if continued eligibility is known. If eligibility is uncertain, model participation separately and simulate it before picks. Entry/exit may have cohort effects, but do not merge a new person with an old identity on display name alone.

Pool drift can use dynamic coefficients, splines, or a small latent regime model (early season, holiday, playoff). A hidden Markov state (s_w) is useful only with enough repeated weeks; otherwise it is weakly identified. [Rabiner's HMM tutorial](https://doi.org/10.1109/5.18626) describes filtering and posterior state probabilities. Filter using information through (w-1) for a week-(w) forecast; retrospective smoothing is not point-in-time prediction.

## Coherent field simulation

At a forecast cutoff, draw posterior parameters and latent states; then draw participation if uncertain, initialize each entrant's used-team set (U_i), and compute utilities only for legal alternatives (mathcal A_{iw}) (excluding teams in (U_i)). Draw common shocks once per simulated world, then draw picks; if rules impose shared capacity or tie-breaking, draw in a randomized entrant order and update legality. Across weeks, update states only with information that would have arrived by each simulated deadline. Retain the full pick matrix, counts, team usage, and parameter draw. Simultaneous unrestricted picks are conditionally independent given common shocks; do not invent a shared capacity absent from the pool rules.

## Model-family comparison

| Approach | Strength | Main limitation |
|---|---|---|
| Individual | Idiosyncratic veteran behavior | Explodes with sparse entrants; poor cold start |
| Fully pooled | Stable and simple | Erases affinity and heterogeneity |
| Cluster/archetype | Compact behavioral narratives | Hard assignments hide uncertainty; label switching |
| Mixed-effects hierarchy (baseline) | Partial pooling and interpretable covariates | Distributional assumptions need checks |
| Latent-state/dynamic hierarchy | Regimes and entrant evolution | More computation; weak identification in short seasons |

Use mixed effects as the reference. Add dynamic or latent-state terms only when rolling-origin predictive checks show durable gains. Mixtures should use soft assignments and label-ordering constraints.

## Diagnostics, calibration, uncertainty, and failure modes

Evaluate by forward rolling-origin weeks: fit/filter only past records and score held-out picks and held-out weekly count vectors. Report multiclass log loss, ranked probability score, Brier scores for favorite/team events, and calibration by market probability, tenure, week, and popularity. Compare market-only, lagged-consensus, pooled, and empirical entrant baselines.

Posterior predictive checks should reproduce uncertainty bands for team shares, concentration/entropy, favorite-underdog rates, zero repeat-team violations after legality filtering, entrant autocorrelation, missingness, and cross-entrant correlation. Inspect leave-one-week-out residuals for drift and whether random effects memorize teams or entrants. Simulation-based calibration and rank histograms are formalized by [Talts et al.](https://doi.org/10.1214/18-BA1121). Report posterior intervals for popularity, field counts, and downstream pool objectives; propagate market, consensus, latent-shock, parameter, and missingness uncertainty. Perform prior sensitivity for sparse entrants and random-effect scales.

Safeguards include immutable as-of timestamps and feature-availability audits (temporal leakage); explicit participation modeling (selection bias); regularization and posterior-correlation checks (market/favorite/standings/consensus confounding); centered team/time effects (aliasing); common shocks (herd overdispersion); bounded/regularized coefficients (softmax separation); documented regime indicators around rule/UI changes; and legality checks on every generated pick matrix. These are predictive/descriptive effects, not causal claims: a large affinity coefficient means the model expects a pick, not that changing affinity would cause it.
