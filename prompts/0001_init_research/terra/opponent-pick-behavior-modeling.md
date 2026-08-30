# Opponent Pick-Behavior Modeling

## Recommendation

Forecast opponent behavior as a **point-in-time joint distribution of submitted pick sheets**, conditional on the information available at the pool's lock time. This is a distinct forecasting problem from predicting game winners: market probabilities describe likely outcomes; the behavior model describes which outcomes the field selects. That distinction matters because pool value depends on the field's correlated choices, ranks, weekly and season payouts, and tiebreaks—not merely on expected correct picks. Sports-pool research likewise finds that optimal choices depend on the field and payoff structure, rather than win probabilities alone ([Clair & Letscher, 2007](https://doi.org/10.1287/opre.1070.0448)).

For the current setting (about 155 entrants and initially one historical season), the appropriate target is deliberately modest:

\[
P(\mathbf Y_w\mid\mathcal I_{w,\mathrm{lock}},\,\text{active field}),
\]

where \(\mathbf Y_w\) is the full entrant-by-game pick matrix for week \(w\), and \(\mathcal I_{w,\mathrm{lock}}\) contains only data that was actually observable at lock. The model should output calibrated per-entrant/game marginals *and* sample coherent field sheets. It should not claim to recover entrants' beliefs, psychology, copying, or equilibrium play from picks alone; absent timestamped visibility data, those are predictive associations, not causal effects. Contemporaneous peer choices cannot by themselves identify peer influence apart from common shocks ([Manski, 1993](https://doi.org/10.2307/2298117)).

Begin with a transparent market-relative model and make complexity earn its place through forward validation and payout EV. Do not start with hard clusters, neural sequence models, a full game-theoretic equilibrium, or an unrestricted feature set.

## Data contract and target orientation

Store one row per entrant, game, and week, with a canonical orientation—for example \(Y_{iwg}=1\) when entrant \(i\) selects the market-favored team (or consistently Team A). Save the complementary team and probability so neither the simulator nor optimizer can reverse the orientation. The minimum prediction record should retain `week`, `game_id`, entrant ID (or segment), `as_of`, market snapshot timestamp/source, `p_pick_team_a`, effective prior history, uncertainty, model version, and training cutoff.

Every feature requires an `available_at`/provenance audit. Allowed features include no-vig market probability at the defined operational snapshot, home/favorite orientation, kickoff/primetime and divisional context, and entrant/standings summaries calculated from prior completed weeks. Exclude closing lines that were unavailable at lock, realized results, final standings, post-lock injury/news updates, and final pick percentages. Leakage can also enter through fitting scalers, imputers, target encoders, calibrators, or cluster assignments on future data; these must be fitted inside each training fold ([Kaufman et al., 2012](https://doi.org/10.1145/2382577.2382579)).

Model participation or invalid/missing submission explicitly when it occurs. An absent pick is not evidence of an underdog preference. If the pool requires valid sheets by deadline, condition on active valid entrants; otherwise first simulate submission/eligibility, then simulate picks. If the rules restrict team reuse, survivor eligibility, or other alternatives, enforce the entrant's legal choice set in every training target and every simulated sheet.

## Strong baselines

Build and preserve these forward-tested comparators:

1. Uniform choice between legal teams (a sanity floor).
2. Market-only: a calibrated function of no-vig win probability, preferably logit/spline transformed rather than raw American odds.
3. Smoothed slate/population popularity, including a recency-weighted version; use Laplace/Dirichlet smoothing where counts are sparse.
4. Pooled regularized logistic model using market probability and a small predeclared set of game/context features.
5. Cold-start slate/team-only model, plus lagged or leave-one-entrant-out consensus only when that information was visible before the entrant acted.

The market-only and pooled models are the practical initial decision baselines. An adversarial consensus baseline is useful where published consensus was available, but must omit the focal entrant and respect submission order. Aggregate popularity is not a substitute for entrant-level behavior: ecological patterns can reverse within entrant types or contest states ([Robinson, 1950](https://doi.org/10.2307/2087176)).

## Recommended MVP and partial-pooling upgrade

### MVP: regularized panel logistic model

For each two-team game, fit:

\[
Y_{iwg}\sim\operatorname{Bernoulli}(p_{iwg}),\qquad
\operatorname{logit}(p_{iwg})=f(\operatorname{logit}(m_{wg}))+\beta^\top x_{iwg},
\]

where \(m_{wg}\) is the timestamped no-vig market probability in the chosen orientation. Let \(f\) be a restricted spline or a few prespecified bins: behavior near coin flips can differ from behavior on overwhelming favorites. Keep \(x\) small: favorite/home orientation, week/season stage, kickoff/primetime, divisional status, and a few lagged entrant summaries (favorite rate, market disagreement/upset rate, and team affinity when there is enough prior exposure). Add exposure/minimum-history indicators so two prior observations are not treated as a stable style. Regularize all nonessential coefficients strongly.

This is a behavioral model, not a football model. Market probability is a strong baseline cue but must not be equated with the probability that a particular entrant picks that side. The initial model should be inspectable, versioned, and able to return a probability for a new entrant without inventing a personal history.

### Stage 2: hierarchical partial pooling (recommended production candidate)

Promote to a Bayesian or mixed-effects logistic model only after the MVP is stable:

\[
\operatorname{logit}(p_{iwg})=\eta_{wg}+a_i+b_i\operatorname{logit}(m_{wg}),\quad
\begin{pmatrix}a_i\\b_i\end{pmatrix}\sim N\!\left(\begin{pmatrix}\mu_a\\\mu_b\end{pmatrix},\Sigma\right).
\]

Here \(a_i\) is an entrant's market-relative favorite/contrarian tendency and \(b_i\) their sensitivity to market strength. A team-affinity random effect or one additional entrant slope may be tested later, but not a large random-slope catalogue. Partial pooling shrinks sparse entrants toward the population while preserving repeatable differences; the degree of pooling is learned through the hierarchical variance ([Stan User’s Guide: hierarchical logistic regression](https://mc-stan.org/docs/2_28/stan-users-guide/hierarchical-logistic-regression.html)). Use weakly informative priors, retain posterior draws, and inspect intervals and predictive checks rather than interpreting a sparse entrant coefficient as a trait. This regularization also avoids the separation/infinite-estimate problem that arises with small cells ([Firth, 1993](https://doi.org/10.1093/biomet/80.1.27)).

For cold starts, use the population conditional distribution and its uncertainty. As history accrues, posterior shrinkage gradually individualizes predictions. Track entry/exit and identity carefully; never merge people by display name alone. Compare expanding-window fitting with a recency-weighted challenger to detect drift, but adopt discounting or dynamic coefficients only when forward tests show benefit. New entrants, changed pool rules/UI, roster turnover, and different market-snapshot timing should widen uncertainty and trigger revalidation, not automatic extrapolation.

## Clustering: useful only as a measured extension

Clustering is primarily a reporting and prior-construction tool, not the foundation of the MVP. Hard labels discard uncertainty, can be unstable as a few weeks arrive, and often duplicate entrant random intercepts/slopes. If a compact segment model is later justified, use a supervised soft mixture (roughly 2–5 components) with segment-specific intercept/market slopes, parameters shrunk to the population, and membership probabilities sampled once per entrant/sheet. It may summarize a market-aligned majority and contrarian tail, but should be retained only if it improves future pick forecasts and downstream decisions after market and entrant history are already controlled. Avoid interpreting segments as psychological archetypes.

## Dependence-aware field simulation

Independent Bernoulli draws conditional on fitted marginals are an acceptable diagnostic baseline, not the final field model. They understate common public sentiment and within-entrant sheet coherence. Build dependence progressively:

1. Draw one posterior parameter set per simulated world; retain parameter uncertainty.
2. Draw each entrant's persistent effects once, then generate all games conditional on those effects.
3. If held-out diagnostics show excess covariance or too few extreme chalk/contrarian sheets, add a regularized entrant-week latent risk effect and/or shared slate/game latent shock before drawing picks.

For example, add \(h_{iw}\sim N(0,\sigma^2_{\mathrm{entrant-week}})\) to every game logit for that entrant/week. A shared week/game low-rank factor can represent common news or public narratives across entrants. Draw shocks once per simulated field, not separately per game. Do not force an arbitrary dense correlation matrix from one season; low-rank factors with shrinkage are more identifiable. A logistic-normal or Dirichlet-multinomial count layer is a possible later tool for overdispersed popularity counts, but it does not replace entrant histories.

Validate the sampler—not only marginal probabilities—against held-out weekly popularity histograms, favorite-count distribution, concentration/entropy, unique-sheet counts, pairwise correlations, entrant autocorrelation, missingness, and any legal reuse/survival constraints. The simulator must preserve entrant identity; 155 independent copies of a public marginal distribution are not equivalent to the actual field.

Keep this field sampler separate from the football-outcome sampler. For each candidate pick sheet, use common random numbers to simulate the same posterior field and game-outcome scenarios, then score correct picks, weekly prize/tie-break outcomes, season ranks, and all payout rules. Report expected payout, payout/win probability, downside quantiles, and Monte Carlo standard error—not just expected score.

## Validation, calibration, and adoption gates

Use rolling-origin (walk-forward) validation: for week \(t\), fit every transform, calibration layer, mixture, and hyperparameter only on weeks before \(t\), then predict \(t\). Reserve the latest complete block as an untouched final test. Random row splits leak both persistent entrant behavior and slate-wide shocks. Use blocked cold-start tests for unseen entrants and, when possible, season/roster-churn stress tests. Ordinary leave-one-out is not generally appropriate for a future-time deployment target ([Vehtari, Gelman & Gabry, 2017](https://doi.org/10.1007/s11222-016-9696-4)); rolling-origin forecasting is the relevant design ([Hyndman](https://robjhyndman.com/hyndsight/tscv/)).

Score behavioral predictions with held-out log loss as the primary proper score, Brier score for favorite/team events, and calibration slope/intercept plus reliability plots with bin counts. Proper scoring rules reward honest probability forecasts ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)). Report results by week, market-probability bucket, entrant-history depth, favoredness, and segment; inspect worst folds as well as averages. Calibrate only out-of-fold predictions. Start with conservative logistic/Bayesian recalibration; use isotonic calibration only if validation data are ample, because its flexibility can overfit ([scikit-learn calibration guide](https://scikit-learn.org/stable/modules/calibration.html)).

Require posterior-predictive and feature-family ablations. Test market-only versus pooled, then the hierarchical model, then any mixture/dependence/state layer. Placebo checks such as shuffled entrant IDs or future standings should have no predictive value; a gain that vanishes when a suspect field is removed is evidence of leakage, not an edge.

Adopt model \(M\) over the strongest baseline only when all gates hold on future folds:

\[
P(\Delta\mathrm{EV}_M>0\mid\text{held-out folds})\ge0.90,
\]

with field, outcome, parameter, and Monte Carlo uncertainty propagated. Also require no material deterioration in held-out log score, acceptable calibration/coverage, stable non-negative EV across multiple folds rather than one decisive week, and no catastrophic worst-fold downside beyond a predeclared tolerance. If a richer model fails, retain the strongest simple baseline or a temporally validated shrinkage ensemble. A small accuracy gain alone is not enough to justify an overconfident high-variance field forecast.

## Escalation sequence

1. Freeze the point-in-time data contract and legal-pick/participation rules; establish market-only and pooled baselines.
2. Deliver calibrated marginals plus an independent conditional sampler and payout-aware backtest.
3. Add entrant intercept and market-slope partial pooling; verify cold-start behavior and posterior predictive fit.
4. Test a small set of standings, visible-consensus, and line-movement features only if their timing is documented. These are predictive state variables, not proof of strategic intent.
5. Add soft segments only for incremental held-out signal.
6. Add entrant-week/shared-shock dependence only if field-level posterior predictive checks and optimizer sensitivity show that it changes decisions materially.
7. Consider dynamic state-space, agent-based, or equilibrium models only after multiple seasons with submission timestamps, visibility/revision history, and repeated evidence of state-dependent behavior.

This path maximizes the chance that opponent modeling improves actual pool EV while keeping a one-season study honest about its uncertainty.
