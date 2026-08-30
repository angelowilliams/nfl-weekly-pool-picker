# Player Archetypes and Clustering (implementation report)

## Decision summary

Archetypes should be a *behavior model* for opponent picks, not a claim that a person has a permanent psychological type. The minimum viable product (MVP) is a small, regularized mixture model on weekly, player-level pick behavior, with market favorite probability explicitly controlled for. It should improve the pool simulation only if it beats simple baselines in rolling, season-forward validation; an attractive cluster plot is not evidence of betting or pool EV.

Recommended escalation by expected gain per engineering cost:

| Stage | Method | Likely value | Complexity / risk |
|---|---|---:|---|
| 0 | Baselines: independent market-following, population pick rate, and player-specific favorite/non-favorite rates | Essential benchmark | Low |
| 1 (MVP) | 4–6 soft archetypes from standardized residual features; shrink small player histories toward the population; predict pick probability as a mixture over archetypes | High if opponents are heterogeneous | Low–medium |
| 2 | Week- and context-conditioned memberships; exponentially weighted history; out-of-sample recalibration | Medium | Medium |
| 3 | Hierarchical Bayesian dynamic mixture or hidden Markov state model, jointly modeling player and game context | Potentially high in large pools | High, fragile with one season |
| 4 | Joint choice/game model with strategic dependence, score-tiebreaker behavior, and contest-state feedback | Unknown; only after evidence | Very high |

This sequencing follows the practical principle that a parsimonious dynamic Bradley–Terry-style probability model can be updated online while retaining interpretability ([Cattelan, Varin & Firth, 2013](https://doi.org/10.1111/j.1467-9876.2012.01046.x)); it avoids overfitting a roughly 155-player, one-season panel.

## What is being clustered

For each player (i), week (t), and game (g), define (y_{itg}=1) when the player picks the eventual favorite (or the home/team with larger market win probability), and retain the selected team and market probability (p_{tg}). Archetype features should aggregate only information available at submission time:

* favorite-following rate, with bins such as (p<.55), .55–.65, .65–.75, and >.75;
* upset rate and upset *magnitude* (chosen team’s (p), or (1-p));
* concentration: share of picks on the highest-(p) team, entropy of team/game selections, and number of distinct teams;
* confidence response: selected-team probability minus game-average probability, and fraction of picks with (p) above a player-specific threshold;
* home/road, primetime, divisional, public-team, and late-line sensitivity only where the historical feed supports them;
* persistence: repeat team choice, weekly change rate, and correlation with the previous week;
* outcomes are secondary. Do not cluster on points won, future outcomes, or features computed using closing lines if the production decision uses an earlier line.

At least 8–12 weeks (or a prior-season prior) is preferable before estimating a rich player signature. Standardize features using training-period statistics only. Winsorize extreme rates and retain denominators so uncertainty is not mistaken for behavior.

## Residualize market strength explicitly

Raw favorite rate mostly measures the slate’s probability distribution. A player who selects a .75 favorite every week is not behaviorally equivalent to one selecting .55 favorites, even if their raw favorite rate matches. Fit an action model with market probability as an offset or covariate:

\[
\operatorname{logit} P(y_{itg}=1)=\operatorname{logit}(p_{tg})+a_i+b_{k(i),t}+f(\operatorname{logit}(p_{tg})),
\]

where (a_i) is player tendency, (b) is an optional time/contest effect, and (f) is a low-degree spline or probability-bin effect. Cluster players on cross-fitted residual summaries (observed pick minus expected pick), residual upset magnitude, and residual concentration. A simpler MVP is to use favorite-probability bins and calculate shrunk observed-minus-market expected rates in each bin.

Residualization must be cross-fitted in time: fit the population relation on weeks before the feature week. Do not use realized game results to define the market favorite or to tune the residual model. Keep both raw and residual features for explanations; residuals answer “different from what this slate predicts,” not “good or bad.”

## Shrinkage and soft membership

Rates with one or two observations are unusable as hard labels. For a binary rate, use a Beta-binomial posterior (e.g., (\tilde q=(s+\alpha)/(n+\alpha+\beta))) with hyperparameters estimated from prior weeks or set conservatively. For multinomial pick shares, use a Dirichlet prior; for continuous residuals, use a normal-normal partial-pooling estimate. Hierarchical partial pooling is a standard defense against extreme estimates in sparse groups ([Gelman & Hill, *Data Analysis Using Regression and Multilevel/Hierarchical Models*](https://www.stat.columbia.edu/~gelman/arm/)).

Use a Gaussian mixture model (GMM) or Dirichlet-process-like finite approximation for 4–6 clusters, retaining posterior membership (w_{ic}\in[0,1]), rather than assigning each player to one class. GMM responsibilities provide a direct uncertainty measure and support soft clustering ([scikit-learn Gaussian mixture documentation](https://scikit-learn.org/stable/modules/mixture.html)). To prevent arbitrary cluster labels, order/report clusters by interpretable axes (e.g., residual conservatism, upset appetite), and refit with multiple starts. If sample size is too small for GMM covariance estimation, use diagonal covariance or regularized k-means followed by calibrated softmax distances.

## MVP behavior model and simulation interface

Estimate archetype-conditioned choice probabilities, not just a label:

\[
P(y_{itg}=1\mid x_{tg},i)=\sum_c w_{ic}\,\sigma(\operatorname{logit}(p_{tg})+\theta_c^\top z_{tg}),
\]

where (z) includes market bin and observable game context. For a concrete selected team, distribute the non-favorite mass across teams using a baseline (uniform, implied odds, or empirically estimated team/context shares); do not silently treat “not favorite” as one choice. Clip and calibrate probabilities after fitting.

The Monte Carlo pool simulator should, for each simulated week, draw each opponent’s archetype-conditioned pick independently conditional on shared slate covariates, unless a common-shock model is validated. Aggregate ties and final-score tiebreakers using the stated contest rules. Compare candidate pick sets by expected points, weekly-win probability, season survival probability, and the full distribution of rank/prize—not just mean points. Preserve dependence: all simulated players should see the same simulated game outcomes, while their choices may share a latent public/favorite factor.

## Cold starts, weekly evolution, and missingness

* **New player:** use population weights and a market-only behavior model; if a short initial history arrives, update with Beta/Dirichlet pseudo-counts rather than reclustering immediately.
* **Returning player with missing weeks:** distinguish “no entry” from “no upset.” Exponentially weight recent weeks, but retain a long-run prior: (w_{i,t}=\lambda w_{i,t-1}+(1-\lambda)\hat w_{i,t}). Choose (\lambda) by rolling validation.
* **Player entering a new contest regime:** condition memberships on slate difficulty and number of games. Regress or calibrate (w_{ic}) on week-level covariates rather than assuming stationarity.
* **Roster/identity changes:** use stable player IDs; never merge names without an audit trail.

Escalate to a dynamic state model only when held-out likelihood or simulation utility demonstrates persistence beyond recency-weighted static memberships. Dynamic Bradley–Terry work is a useful precedent for time-varying sports strengths, but its existence is not evidence that this small panel can identify many states ([Cattelan et al.](https://doi.org/10.1111/j.1467-9876.2012.01046.x)).

## Cluster explanation and governance

Every cluster artifact should include: size/effective sample size; posterior membership entropy; median and interquartile range for each feature; market-adjusted favorite and upset curves by probability bin; representative player-weeks; and a plain-language label generated from prespecified rules. Use permutation or leave-one-feature-out sensitivity to show which features actually distinguish clusters. Avoid labels such as “smart” or “bad”: archetypes describe choices, while predictive skill is separately evaluated.

Archive model version, feature cutoff, line timestamp, shrinkage prior, random seed, and training weeks. Flag a cluster as unstable when its membership or centroid changes materially across bootstrap samples, time windows, or random initializations. If unstable, collapse it into the parent population model.

## Validation and uncertainty

Validation must be rolling-origin: train through week (t-1), fit features/clusters, predict week (t), then advance. Never cluster the full season before measuring predictions. Compare against (a) market-only logistic model, (b) population residual model, (c) independent player-specific shrunk model, and (d) hard clusters. Report:

* log loss and Brier score for pick probabilities; Brier is explicitly used for sports tournament probability summaries ([Cattelan et al.](https://doi.org/10.1111/j.1467-9876.2012.01046.x));
* reliability diagrams, calibration slope/intercept, and expected calibration error by market-probability bin;
* ranked-probability or top-choice accuracy only as secondary diagnostics;
* held-out predictive log likelihood and posterior predictive checks for upset/concentration distributions;
* bootstrap confidence intervals over weeks (and players where appropriate), not iid row intervals;
* downstream paired simulation: common random seeds, confidence intervals for candidate strategy EV and probability of winning, and sensitivity to archetype count, priors, and line snapshots.

The relevant win is incremental *decision* value: evaluate whether choosing with the archetype simulator changes the best pick set and improves out-of-sample expected prize, not merely whether likelihood improves. A model whose EV lift is within simulation error should not be promoted.

Uncertainty should flow through the simulator. At minimum, bootstrap weeks, refit the clustering/model, and average simulated outcomes across fits. A Bayesian implementation can draw cluster parameters and memberships from posterior samples. Widen uncertainty for cold-start players and for line regimes outside training support; do not convert low confidence into aggressive upset recommendations.

## Practical build order

1. Create leakage-safe player-week feature tables with denominator columns and market timestamps.
2. Implement market-only and population residual baselines, plus Beta/Dirichlet shrinkage.
3. Fit 4–6 diagonal-covariance soft clusters on training residual features; produce cluster cards and stability diagnostics.
4. Add archetype-conditioned pick probabilities and calibration, then connect them to the existing Monte Carlo choice evaluator.
5. Run rolling backtests and report uncertainty in points, weekly prizes, season prizes, and rank.
6. Only if robust lift appears, test recency-conditioned memberships, richer covariance, dynamic states, and strategic/common-shock dependence one at a time.

The stopping rule is important: if archetypes do not beat the shrunk population/player baselines on held-out log loss *and* produce a positive, uncertainty-separated simulated EV lift, retain the simpler model and revisit data quality or contest economics instead of adding clusters.
