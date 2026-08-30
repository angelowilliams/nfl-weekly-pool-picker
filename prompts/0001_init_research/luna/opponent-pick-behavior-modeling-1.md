# Opponent Pick-Behavior Modeling

## Recommendation in brief

Model each entrant's pick in each game as a Bernoulli choice, with the log-odds of picking the home/away team explained by market-implied win probability, team/game covariates, week and standings state, entrant history, and archetype. Use a Bayesian multilevel (hierarchical) logistic model with entrant-level random intercepts and random slopes for market probability, plus archetype-level distributions. This is the best first model for a 155-person pool: it is data-efficient, interpretable, produces posterior predictive uncertainty, and naturally shrinks sparse entrants toward the population.

The model should be evaluated as a *behavioral forecast* (what opponents pick), separately from the football-outcome model (who wins). Simulate both jointly to estimate the distribution of our rank, weekly payout, season payout, ties, and score tiebreakers. The relevant objective is downstream expected payout/risk, not merely pick accuracy.

This framing is supported by sports-pool research: Clair and Letscher explicitly model participant behavior, market/game probabilities, and pool payoffs, finding that accounting for crowd picks can materially outperform score-maximizing strategies ([Clair & Letscher, 2007](https://doi.org/10.1287/opre.1070.0448)). Football-tipster research also finds that experts do not consistently use readily available team-strength information, so an entrant model should estimate how much (if any) weight each person puts on odds rather than assume rational market-following ([Forrest & Simmons, 2000](https://doi.org/10.1016/S0169-2070(00)00050-9)).

## Core model

Define a canonical orientation for each game (for example, team A is the market favorite, or home team). Let (y_{i g t}=1) if entrant (i) picks team A in game (g), week (t). Let (q_{g t}) be the no-vig market probability that team A wins, and use (x_{g t}=operatorname{logit}(q_{g t})), not raw American odds. Then:

\[
y_{igt}\sim\operatorname{Bernoulli}(p_{igt}),\qquad
\operatorname{logit}(p_{igt})=\alpha_i + \beta_i x_{gt} + \gamma^\top z_{igt} + \delta_t + u_g.
\]

Here, \(\alpha_i\) is entrant-specific favorite/chalk bias, \(\beta_i\) is sensitivity to the market, \(z\) includes observable game and information variables, \(\delta_t\) captures week effects, and \(u_g\) is a game-level residual. The sign and orientation must be fixed before fitting; otherwise team/favorite effects can be accidentally reversed.

Use hierarchical priors:

\[
(\alpha_i,\beta_i)\sim N(\mu_{a_i}+B w_i,\;\Sigma_{a_i}),
\]

where \(a_i\) is the entrant's archetype and \(w_i\) are stable profile variables. Archetypes should be *soft* memberships (probabilities or mixture weights), not hard clusters: hard labels overstate certainty and make entrants jump between models. Partial pooling is especially important when each person contributes only a few dozen observations. A multilevel logistic formulation is the standard way to shrink sparse groups toward a common regression while preserving real heterogeneity ([Gelman et al., 2007, multilevel modeling overview](https://www.stat.columbia.edu/~gelman/arm/)).

The pairwise-choice form is closely related to the Bradley–Terry model: a log-odds difference represents relative preference between two alternatives, while the probit analogue uses the normal CDF ([Bradley–Terry diagnostic framework](https://doi.org/10.1111/rssa.12959)). Logistic is preferable initially because odds are already on a logit scale and coefficients are easy to explain. Fit a probit sensitivity model only if held-out scores materially improve; do not select link function by in-sample fit.

## Predictors worth including

* Market: no-vig implied probability, spread/moneyline movement if picks are timestamped, favorite indicator, and market disagreement/dispersion. Clip probabilities away from 0 and 1 before taking logits. Treat the market as an informative baseline, not ground truth.
* Game: home/away, divisional game, primetime, bye/rest, and a modest team-strength or public-favorite indicator. Team fixed effects can absorb persistent popularity, but regularize them heavily; with one season, team identities and current strength are confounded.
* Time/state: week, early/mid/late season, entrant's current season points, rank/percentile, distance from weekly leader, and games remaining. Use only information available when picks were submitted (lag standings and lagged pick summaries).
* Entrant history: exponentially weighted favorite rate, upset rate by market-probability bucket, calibration/reliability of prior picks, recent streak, and response to prior wins/losses. Include exposure counts so “0 upsets” after two observations is not treated like “0 after 100.”
* Archetype: use shrinkage toward archetype means for chalk, contrarian, market-aligned, home-team loyalist, and noisy/near-random behavior. Re-estimate archetype weights sequentially; do not use future weeks when assigning a historical entrant.
* Nonlinearity: use splines or a small set of bins for \(q\) (e.g., 0.5–0.6, …, 0.9+) because people often behave differently on near-picks and overwhelming favorites. Interactions to test include market probability × rank pressure, market probability × week, and favorite bias × archetype. Keep interactions hierarchical and strongly regularized.

Avoid a large feature zoo. The observation count is small relative to possible team, week, and interaction effects; priors and out-of-time validation are more valuable than flexible in-sample prediction.

## Repeated measures and dependence within a weekly card

The independent-Bernoulli likelihood is a useful baseline, but picks by one person in a week are not necessarily independent. A latent “mood,” risk budget, or information shock can make all their choices more chalk or more contrarian. Add a weekly entrant random effect:

\[
\operatorname{logit}(p_{igt})=\eta_{igt}+h_{it},\qquad h_{it}\sim N(0,\sigma^2_{\text{week},a_i}),
\]

and, if data support it, an entrant-level time process \(h_{i,t}=\rho h_{i,t-1}+\epsilon_{it}\). This captures within-card correlation without pretending that every pair of games has a separate parameter. A shared latent factor can similarly represent “public sentiment” across entrants. In simulation, draw these latent effects before drawing a card, so the simulated card has realistic clustering of picks.

Games themselves have correlated outcomes (weather, scoring environment, team latent strength), but opponent *pick* dependence and outcome dependence are different. Keep the behavioral and game-outcome layers separate, then couple them through common game covariates and shared posterior draws. A multivariate probit or copula can be a later sensitivity model; it is not justified by sample size unless residual dependence is clearly detected.

## Strategic adaptation and selection effects

Entrants may react to standings, the observed consensus, or their own prior score. Include lagged state variables and interactions, but do not condition on same-week opponent picks if those picks were unavailable at submission. If the pool reveals picks before lock, model the information set explicitly: consensus share becomes a predictor and can create herding or anti-herding responses.

The entrant may also choose a *risk policy* rather than independently choose each game. A practical approximation is a latent weekly risk intercept (h_{it}), with a state-dependent mean (for example, trailing entrants become more contrarian late in the season). For a structural strategic model, define utility over weekly and season payouts and estimate a random-coefficient discrete-choice model; this is likely underidentified with one season and should be a later extension.

There is an important selection issue: a realized pick is observed only for entrants who submit, and late/absent entrants may differ systematically. Track submission status and, if missingness is informative, add a submission model or report results conditional on active entrants. Never impute an absent pick as a random pick without sensitivity analysis.

## Cold starts, sparse people, and new archetypes

For an entrant with no history, use the archetype/population prior conditioned on game covariates. For a partially observed entrant, posterior shrinkage blends their evidence with the archetype and population. A robust prior should put mass on market-following behavior but allow meaningful contrarian behavior; avoid a near-zero variance prior that mechanically predicts chalk.

Use conservative priors on slopes and correlation matrices. In very small cells, Firth's bias-reduction paper is a useful warning about separation and infinite logistic estimates ([Firth, 1993](https://doi.org/10.1093/biomet/80.1.27)); Bayesian regularization is generally preferable here because it also propagates uncertainty into simulation. For a genuinely new behavioral type, a mixture model or heavy-tailed population prior can prevent one unusual entrant from distorting all others.

## Inference, calibration, and uncertainty

Fit with Bayesian MCMC or a reliable approximate Bayesian method, checking convergence and posterior predictive behavior. Retain posterior draws, not only posterior means. For every future week, draw:

1. population/archetype and entrant parameters;
2. entrant weekly latent risk effects;
3. each opponent's pick probabilities and Bernoulli picks;
4. football game outcomes from a separately calibrated outcome model;
5. pool scores, ranks, ties, tiebreaker distances, and payout.

This nested simulation yields expected value, probability of winning, downside percentiles, and uncertainty in the EV itself. It prevents false precision from plugging point estimates into a nonlinear rank/payout calculation. Use common random numbers when comparing candidate strategies to reduce Monte Carlo noise, and report simulation standard errors.

Assess behavioral probabilities with strictly proper scores: held-out log loss (primary), Brier score, reliability diagrams, calibration slope/intercept, and sharpness. Proper scoring rules reward truthful probabilities ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)); calibration and sharpness should be examined together ([Gneiting, Balabdaoui & Raftery, 2007](https://doi.org/10.1111/j.1467-9868.2007.00587.x)). Use rolling-origin or leave-future-weeks-out validation, never random row splits that leak entrant history or game context. Compare:

* population market-only logistic baseline;
* pooled model with game/week covariates;
* hierarchical entrant model;
* hierarchical model plus archetype and weekly latent effect;
* any dynamic/strategic extension.

Report per-week and aggregate scores, with uncertainty intervals and performance by entrant/archetype and probability bucket. A model that improves log loss but does not improve simulated payout is not automatically useful; evaluate downstream EV, probability of each payout tier, expected rank, and sensitivity to pool size and payout/tie rules. Clair and Letscher's results are a reminder that the payoff objective can differ sharply from maximizing expected correct picks ([paper PDF](https://pubsonline.informs.org/doi/pdf/10.1287/opre.1070.0448)).

## Suggested build sequence

1. Establish a leakage-safe data contract: one row per entrant-game-week, canonical game orientation, odds timestamp, pick timestamp, standings snapshot, and submission indicator.
2. Fit and backtest market-only and pooled logistic baselines.
3. Add entrant random intercept/slope with archetype-level partial pooling; inspect posterior shrinkage and calibration.
4. Add nonlinear market response and only pre-specified interactions.
5. Test weekly latent risk effects using held-out log loss and residual within-card correlation.
6. Add state-dependent adaptation and consensus predictors only when their availability is documented.
7. Integrate posterior draws with the football outcome model and pool payout simulator; optimize our pick set against the full predictive distribution.

The stopping rule should be predictive: retain an added layer only if it improves future-week log loss/Brier or produces stable, out-of-sample downstream EV after accounting for simulation uncertainty. Given one season and roughly 155 entrants, a regularized hierarchical logistic model with a weekly latent risk factor is the highest-complexity model likely to be defensible initially.

## Main cautions

* Do not infer true beliefs from a pick: a person may choose an upset for differentiation even while believing the favorite is more likely to win.
* Do not train on final standings, final scores, closing lines, or revealed consensus when forecasting an earlier submission.
* Do not equate market probability with entrant probability; estimate entrant-specific market sensitivity and popularity bias.
* Do not use accuracy alone. The pool's nonlinear rank and tie payout make tail dependence and uncertainty consequential.
* Do not overinterpret a single season. Treat archetypes and strategic effects as provisional, use priors, and update sequentially when new weeks/seasons arrive.
