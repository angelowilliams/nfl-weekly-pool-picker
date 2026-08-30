# Opponent Pick-Behavior Modeling

## Executive recommendation

Treat this as a conditional distribution problem: given the information available when picks lock, estimate the probability that a randomly selected entrant (or a defined entrant segment) picks each team in each game. The useful output is not a single “public pick” percentage; it is a joint sampler for plausible pick sheets. The MVP should be a transparent, regularized panel model driven by market win probability, game context, and each entrant’s lagged history, with a population baseline and optional segment effects. Calibrate it with strictly out-of-sample predictions and benchmark its incremental expected value (EV) against the market-only strategy.

Do not begin with unsupervised clusters or a neural sequence model. With one season and roughly 155 entrants, those additions are likely to increase variance and narrative complexity more than out-of-sample signal. Escalate only when rolling-origin tests show stable, economically meaningful improvement.

## What to predict

For game (g), week (w), entrant (i), and home/team A versus team B, define (Y_{iwg}=1) if entrant (i) picks A. Store the corresponding market probability (m_{wg}), using a timestamped snapshot rather than a closing line that was unavailable at submission. Model:

\[
 P(Y_{iwg}=1\mid x_{iwg},i)=\operatorname{logit}^{-1}(\alpha + f(m_{wg}) + \beta^Tx_{wg} + u_i + z_i^Tq_{wg}).
\]

Here, (x) contains only pre-lock information; (u_i) is a shrunk entrant propensity (e.g., favorite bias); and (q) contains a small number of interpretable game/context indicators. The model is deliberately about *pick behavior*, not game outcomes. The market probability can be the strongest covariate because entrants react to perceived win probability, but do not treat it as truth: public picks may systematically over- or under-select favorites, divisional teams, home teams, or salient teams.

Represent every game with a canonical orientation (team A/team B), and report both probabilities so the optimizer never confuses “pick A” with “pick the actual winner.” The minimum prediction artifact should include:

```text
week, game_id, entrant_or_segment_id, as_of, p_pick_team_a,
model_version, training_cutoff, n_effective_history, uncertainty
```

The sampler must also expose `sample_pick_sheet(seed, week, n)` and, for diagnostics, `marginal_pick_probability(week, game, segment)`. A future joint model can add `sample_entrant_sheet(i, week)` without changing the optimizer contract.

## Feature priority by likely out-of-sample and EV value

1. **Market-implied win probability and favorite/underdog orientation (highest).** Use no-vig implied probabilities where possible, plus line movement and a coarse probability spline or logit transform. This captures the dominant decision cue and lets the model learn behavior relative to market consensus.
2. **Lagged entrant behavior (high if reliably timestamped).** For each entrant, use prior-week and season-to-date favorite rate, underdog rate, home/team loyalty, pick concentration, and disagreement with market. Compute these using history strictly before the prediction origin. Apply shrinkage and minimum-history flags.
3. **Game context visible at lock (medium).** Week number, kickoff timing, primetime indicator, divisional/rivalry indicator, team popularity proxies if legitimately available, and market spread/moneyline movement. Avoid highly granular team dummies until there is repeated evidence; they can encode one season’s fashions.
4. **Entrant persistence and latent style (medium, but interaction-sensitive).** A lagged deviation from the entrant’s baseline can capture hot/cold or recent information, but should be regularized. A random intercept plus one or two random slopes is preferable to dozens of hand-built archetypes.
5. **Clusters (low initially; potentially useful later).** Clustering pick vectors can summarize styles for reporting and priors, but hard cluster membership discards uncertainty and is unstable with few weeks. Use soft segment probabilities or a mixture model only if segments predict held-out picks after controlling for market and history.
6. **High-dimensional or neural sequence features (lowest priority).** Require several seasons or much larger entrant panels, careful temporal validation, and a demonstrated lift in log loss/Brier score *and* optimizer EV. Otherwise they are overfit risk.

The EV value of a feature is not its classification accuracy alone. A small improvement in probabilities near games where our candidate sheet differs from the field can matter more than broad accuracy. Evaluate both proper predictive scores and the downstream contest objective.

## MVP model and escalation path

### MVP: pooled logistic behavior model

Fit a penalized logistic regression with a restricted spline for market probability, week, kickoff, and a small set of context indicators. Add entrant-level features computed from prior picks and a random/intercept-like shrinkage implementation (for example, a ridge-penalized entrant effect). Include a market-only baseline and a global empirical pick rate. Use the simplest model that wins rolling-origin tests; the model should be inspectable and reproducible.

### Stage 2: hierarchical partial pooling

Use a Bayesian or mixed-effects logistic model with entrant random intercepts and, only if justified, random slope on market probability:

\[
u_i\sim N(0,\sigma_u),\qquad v_i\sim N(0,\sigma_v),\qquad
\operatorname{logit}(p_{iwg})=\eta_{wg}+u_i+v_i\operatorname{logit}(m_{wg}).
\]

This is partial pooling: entrants with little history are pulled toward population behavior, while persistent differences are retained. The [Stan hierarchical logistic-regression guide](https://mc-stan.org/docs/2_28/stan-users-guide/hierarchical-logistic-regression.html) explains the complete-pooling/no-pooling extremes and why hierarchical variance determines the degree of pooling. Use weakly informative priors and inspect posterior/predictive stability; do not infer psychological traits from a sparse pick history.

### Stage 3: soft archetypes or mixture-of-experts

Create a small (2–5) segment model only after out-of-sample evidence. Let each entrant have soft weights (r_{ik}), with segment-specific intercept and market slope, and regularize segment parameters toward the population. Prefer a supervised latent class or behavior mixture over clustering first and pretending labels are known. Keep segment uncertainty when sampling. Clusters are useful for scenario summaries (“conservative majority,” “contrarian tail”) and reducing computation when many entrants behave similarly. They are redundant when entrant random effects plus market-relative history already explain the variation, or when cluster assignments change materially between rolling folds.

### Stage 4: joint dependence model

If diagnostics show that independent game draws understate all-favorite/all-underdog sheets, add a latent weekly shock (h_w) (public sentiment, weather/news cycle, or contest-wide conservatism) and/or a copula/factor layer. For example, draw (h_w\sim N(0,\tau^2)), then use it in every game’s pick logit. Keep team/game-specific shocks separate from a common entrant-style shock. A joint model is justified only by held-out dependence metrics and optimizer sensitivity; marginal calibration alone cannot validate correlation.

## Point-in-time training and prediction

Define a prediction origin for each historical week: the exact pick-lock timestamp and the information feed snapshots available then. For origin (t), train on picks and features from weeks strictly earlier than (t); generate predictions for week (t); never recompute historical market values from today’s closing line. Fit feature transforms, calibration, cluster assignments, and hyperparameters inside each training fold. This is a walk-forward/rolling-origin evaluation, the standard approach described by [Hyndman’s time-series cross-validation reference](https://pkg.robjhyndman.com/forecast/reference/tsCV.html) and discussion of why full-history residuals are optimistic ([Hyndman](https://robjhyndman.com/hyndsight/tscv/)).

Maintain immutable records for `observed_at`, `available_at`, `lock_at`, source, and model training cutoff. If a line is updated during the week, either forecast at a fixed operational snapshot or evaluate a separate horizon; do not mix snapshots. Use an expanding window as the default, compare a recent rolling window for regime change, and reserve the latest complete weeks as a final untouched test.

## Cold starts and missingness

For a new entrant, return the population model plus uncertainty—not a fabricated individual style. A practical prior is the historical entrant distribution conditional on market probability; a stronger prior can be a segment mixture. As history accumulates, update lagged features and let hierarchical shrinkage move the entrant gradually. Keep “new entrant,” “partial history,” and “missing pick” as explicit states. Do not treat an unsubmitted pick as an underdog choice. If a market line is unavailable, fall back to consensus/previous snapshot with a provenance flag and widen uncertainty; if a game is missing, fail closed rather than silently altering the game set.

## Calibration and scoring

Optimize log loss and Brier score in addition to accuracy. [Gneiting and Raftery (2007)](https://sites.stat.washington.edu/people/raftery/Research/PDF/Gneiting2007jasa.pdf) establish why strictly proper scoring rules reward truthful predictive distributions. Report reliability diagrams, calibration slope/intercept, expected calibration error (with bin counts), and scores by probability range, week, market favorite bucket, entrant history bucket, and segment.

Calibrate only with predictions generated out of fold. Start with a global logistic (Platt-style) calibrator or Bayesian recalibration; use isotonic only when calibration data are ample. The [scikit-learn calibration guide](https://scikit-learn.org/stable/modules/calibration.html) notes that sigmoid and isotonic have different flexibility/overfitting behavior. A model can have good ranking and poor calibration, and the optimizer needs calibrated probabilities. If uncertainty is important, retain posterior or bootstrap draws rather than only a point-calibrated probability.

## Dependence and probability sampling

There are at least three dependence layers:

1. **Within entrant:** a person’s style makes their weekly picks jointly conservative or contrarian; team loyalty can repeat across games.
2. **Across entrants:** entrants respond to the same market, news, and popular narratives, producing correlated sheets and a large public consensus.
3. **Across games:** common week-level conditions or correlated information can move several pick probabilities together.

The MVP can sample each game independently conditional on an entrant/segment, but should label this as a baseline. Better sampling draws entrant effects once per simulated sheet, then draws games conditionally; a soft segment is sampled once per entrant/week, not independently per game. A shared weekly latent shock can be added later. Always compare simulated pairwise pick correlations, number of unique sheets, favorite-count distribution, and consensus concentration with historical held-out weeks. Avoid forcing a correlation matrix from sparse data: a low-rank factor with shrinkage is more stable.

Use probability sampling, not deterministic top-probability sheets. For each simulation (s), sample a complete plausible field (or weighted entrant population), apply the actual game outcomes or outcome draws as appropriate, score our candidate sheet, and estimate the contest objective. Use common random numbers when comparing candidate sheets so Monte Carlo noise cancels. Report standard errors/confidence intervals and increase simulation count until the ranking of near-tied candidates is stable. Cap or smooth extreme probabilities only through a documented calibration/prior choice; arbitrary clipping can erase the contrarian tail that drives EV.

## Interface to Monte Carlo optimization

The optimizer should consume a versioned `FieldPredictor` interface:

```text
predict_marginals(week, as_of, entrant_scope) -> p[entrant, game]
sample_field(week, as_of, n, seed, dependence="baseline|latent") -> picks[n, entrant, game]
sample_outcomes(week, as_of, n, seed) -> winners[n, game]       # separate game model
metadata() -> model_version, training_cutoff, calibration_version
```

Keep field behavior and game-outcome probabilities separate. The field model says what opponents select; the market/outcome model says what wins. The optimizer can then compute weekly points, season survival, weekly tie-breaker outcomes, and any entry-weighted utility. It should preserve each sampled entrant identity or weight, because a field of 155 independent draws is not equivalent to 155 copies of the marginal public distribution.

For each candidate sheet, retain the same sampled scenarios (common random numbers), expected score, probability of winning the weekly prize, season utility, and uncertainty. Optimize only after establishing a no-model baseline (e.g., market favorite choices); otherwise apparent EV may come from simulation noise or a changed objective.

## Monitoring, retraining, and safeguards

At every week, log feature availability, missingness, prediction distributions, calibration by slice, log loss/Brier score, favorite-count and consensus-share error, pairwise dependence error, and downstream simulated-vs-realized contest metrics. Compare against market-only, population-rate, and last-week-persistence baselines. Monitor population drift (entrant turnover, submission timing, market favorite distribution), data drift, and probability drift. Alerts should trigger review, not automatic model complexity.

Retrain features weekly after results are final; refit the model on a scheduled expanding window, with a recent-window challenger. Refit calibration less frequently or with a conservative rolling history to avoid reacting to one upset-heavy week. Promote a challenger only when it improves predeclared rolling-origin proper scores and has non-negative optimizer EV across multiple folds. Keep model, feature, line snapshot, random seed, and simulation settings versioned so every recommendation is auditable.

## What counts as success

The project succeeds if behavior predictions improve held-out log loss/Brier score and produce a stable, positive decision benefit after Monte Carlo uncertainty and transaction/contest rules—not merely if a cluster has an appealing interpretation. With one season, treat conclusions as hypothesis generation. The recommended first deliverable is a market-relative, pooled/shrunk model plus calibrated independent and entrant-conditional samplers; add clusters, latent dependence, and richer sequence models only when each earns its complexity in forward tests.

### References

- [Stan User’s Guide: hierarchical logistic regression](https://mc-stan.org/docs/2_28/stan-users-guide/hierarchical-logistic-regression.html)
- [Hyndman: time-series cross-validation](https://robjhyndman.com/hyndsight/tscv/)
- [Gneiting & Raftery: Strictly Proper Scoring Rules](https://sites.stat.washington.edu/people/raftery/Research/PDF/Gneiting2007jasa.pdf)
- [scikit-learn: probability calibration](https://scikit-learn.org/stable/modules/calibration.html)
- [Guo et al.: On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html)
