# Player Archetypes and Clustering

## Decision

Treat an archetype as a compact, uncertain description of an entrant's *conditional pick policy*, not a personality type or a permanent class. In this pool's likely data regime (about 155 entries and one season), clustering is optional. It earns a place in the opponent-behavior model only if it improves **strictly forward-looking, held-out pick probabilities and simulated prize EV** beyond simpler partial-pooled models. Internal separation, an elbow plot, or an intuitive label is not evidence of value; cluster validity has no known ground-truth labels, so internal validation is only diagnostic ([Ullmann et al.](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1444)).

The default production model should therefore be a market- and context-conditioned, regularized hierarchical choice model. Add clustering only as a small soft-mixture extension after it passes the tests below.

## Unit, information set, and leakage-safe features

Keep a canonical panel keyed by stable entrant ID, week, game, pick/submission timestamp, selected team, and the market snapshot available at the pool deadline. The cluster unit is the **entrant**, represented by an expanding or recency-weighted history of player-week-game choices; games and weeks are repeated, shared choice opportunities, not independent people. Never code a missing entry or unavailable team as a deliberate non-choice.

At prediction origin `t`, construct every feature using only submissions and public information strictly available before the relevant lock time. Refit the feature transformations, market model, shrinkage prior, embedding (if any), and clustering inside each training fold. Exclude closing lines if they were unavailable at submission, realized game results, post-pick standings/points, future aggregate pick shares, and any statistic calculated with later weeks. Timestamping is also necessary before interpreting correlated choices as copying: common information before field choices are visible is not evidence of social influence.

Use a compact, preregistered feature dictionary (roughly 8–15 features), with denominators/effective sample sizes and explicit missingness indicators. Appropriate blocks are:

* **Market-adjusted choice style:** selected-team market probability, favorite/underdog rate by probability bin, probability-weighted upset magnitude, and residual agreement with the market.
* **Concentration and repeat behavior:** entropy/effective number of teams, repeat or modal-team rate, and team-specific residual persistence.
* **Observable context response:** home/away or other supported game context, pick popularity/field visibility when known before choice, submission timing, and interactions with pre-submission rank or contest state.
* **Dynamics:** rolling levels/slopes or early/middle/late summaries, rather than a high-dimensional raw weekly path.

Team loyalty, contrarian behavior, and copying are hypotheses rather than directly observed traits. Repeated selection of a team can be explained by its market strength or availability; identify it only through persistent, out-of-sample residuals. Aggregate pick shares cannot establish individual mechanisms (the ecological-fallacy caution originates with [Robinson, 1950](https://www.jstor.org/stable/2087176)). Similarly, rank-order incentives plausibly change behavior, but the direction should be estimated rather than assuming leaders are conservative or trailers are aggressive ([Lazear & Rosen, 1981](https://www.journals.uchicago.edu/doi/10.1086/261010)).

### Residualize market and slate opportunity

Raw favorite rate conflates preference with the weekly slate: selecting a 75% favorite is materially different from selecting a 55% favorite even if both are favorites. First estimate a pooled, decision-time choice relationship using market probability plus available game/contest context, then calculate each entrant's historical deviation from that expectation. For a binary favorite-oriented summary, an illustrative form is:

\[
\operatorname{logit} P(y_{itg}=1)=\operatorname{logit}(p_{tg})+f(\operatorname{logit}(p_{tg}))+\text{context}_{tg},
\]

where `p` is the pre-deadline, vig-adjusted market probability and `f` is a low-complexity binned or smooth correction. Construct residual features (observed minus predicted choice, residual upset magnitude, residual concentration) **cross-fitted in time**: estimate the population relation only on preceding weeks. Preserve raw features for explanation, but cluster on residual behavior so clusters do not merely rediscover the schedule or favorite availability.

Shrink sparse estimates toward the population: Beta-binomial for binary rates, Dirichlet/multinomial shrinkage for categorical choice shares, and partial pooling for continuous residuals. This is especially important for new entrants, partial histories, rare teams, and missing weeks. Hierarchical pooling is the principled middle ground between unstable no-pooling estimates and pretending every entrant is identical ([Gelman, Hill & Yajima, 2012](https://stat.columbia.edu/~gelman/research/published/HierarchicalCausal.pdf)).

## Models: simple first, soft only if justified

### Required baselines

Before clustering, benchmark a market-only choice model, a pooled market-residual model, and a hierarchical model with entrant random intercepts/slopes (for market deviation, favorite preference, and supported context effects). A continuous latent contrarian/market-agreement score is usually preferable to forcing discrete groups if heterogeneity is mainly one axis. These models retain uncertainty and work for cold starts through a population prior.

### Clustering challenge

If baselines leave repeatable residual heterogeneity, compare only a small, fixed candidate range such as `K = 1..4` (at most 5). Fit appropriately scaled residual summaries—not raw sparse team-by-week vectors—and report both raw and market-adjusted profiles. Robustly standardize continuous features; use Gower-type similarity when a carefully limited mixed feature table is necessary ([Gower, 1971](https://doi.org/10.2307/2528823)).

Hard k-means, medoid, or hierarchical clustering may be useful **exploratory baselines** and can provide representative real profiles, but their geometry, scale, initialization, and linkage can create artificial partitions. A hard label must never be the sole production signal. The preferred cluster formulation, if retained, is a parsimonious finite mixture/latent-class or mixture-of-experts model with distributions suitable for the summaries (for example, binomial/beta-binomial or multinomial components), regularization, multiple starts, a minimum effective class size, and posterior membership probabilities. Model-based clustering distinguishes density fit from useful segmentation and must not be accepted merely because it fits density better ([Biernacki, Celeux & Govaert, 2000](https://doi.org/10.1016/S0167-9473(99)00074-6); [McLachlan, Lee & Rathnayake, 2019](https://doi.org/10.1146/annurev-statistics-031017-100325)).

Do not default to a Gaussian mixture on untransformed binary picks. If data only support a reduced continuous summary, use a strongly regularized diagonal-covariance mixture as a limited benchmark, not proof of a generative story. BIC/ICL can assist model selection; silhouette ([Rousseeuw, 1987](https://doi.org/10.1016/0377-0427(87)90125-7)) and gap ([Tibshirani, Walther & Hastie, 2001](https://doi.org/10.1111/1467-9868.00293)) are secondary diagnostics. None replaces out-of-time prediction and EV.

## Downstream behavioral model and simulation

Clusters are not the final output. They must alter entrant-level probabilities over the actual available teams. Let `w_{i,t,c}` be soft membership and `u_{t,k}` the market/context utility for team `k`; a restrained integration is:

\[
P(a_{i,t}=k)=\operatorname{softmax}_k\left[u_{t,k}+\sum_c w_{i,t,c}g_c(x_{t,k},s_{i,t},F_t)\right].
\]

`g_c` is a small, regularized component-specific adjustment; `s` is legitimately observable entrant/contest state and `F` is observable field information. Integrate membership and parameter uncertainty rather than substituting the most likely class. If membership is diffuse, shrink to the pooled model or abstain from a cluster-specific adjustment. A binary favorite model is not sufficient by itself: its non-favorite mass must be distributed across concrete eligible teams using a calibrated choice model.

The Monte Carlo pool model should share game outcomes across all entrants and preserve the contest's weekly scoring, prize, tie, and final-score tiebreaker rules. Opponent picks may initially be conditionally independent given the shared slate; add a common-shock or copying term only if forward validation supports it. The tiebreaker is a separate decision model with its own information set. Compare the same candidate pick strategy under the clustered and baseline field distributions using common simulation draws, and report expected payout/utility, weekly-win probability, season outcome distribution, and uncertainty—not mean points alone.

## Stability, drift, and cold starts

Assess uncertainty at the entrant/entry level and temporal-block level, not as if every pick were independent. Within every rolling training fold, refit the entire pipeline over participant bootstraps and contiguous-week/block bootstraps; vary defensible feature subsets, missingness rules, seeds, and `K`. Align labels before comparing them, or preferably use label-invariant co-clustering and predictive-distribution comparisons. Report cluster-wise stability (such as Jaccard), ARI/variation-of-information distributions, posterior entropy, class size/effective sample size, and splits/merges. Cluster stability must be assessed cluster by cluster; a single global score can conceal a failed component ([Hennig, 2007](https://doi.org/10.1016/j.csda.2006.11.025)).

Explicitly test early-to-late stability and calibration. A component that moves with news, schedule, or incentives is a time-varying behavioral state, not a persistent player type. Begin with recency weighting plus a long-run prior; only escalate to a dynamic random-effect, state-space, or hidden-Markov model if it improves held-out likelihood or pool utility beyond that simpler treatment. New entrants start from the population/context model with wide uncertainty and update through partial pooling; do not assign them to a nearest cluster after one pick. Treat non-entry separately from an upset choice and maintain stable IDs/audit trails.

## Validation, retention, and abandonment

Use nested rolling-origin backtests: train through week `t-1`, select preprocessing/method/`K` within that training window, predict week `t`, and roll forward. Reserve the latest contiguous period as an untouched final test where feasible; random k-fold is inappropriate for serially dependent, drifting forecasts ([Bergmeir, Hyndman & Koo](https://robjhyndman.com/publications/cv-time-series/)). Evaluate:

* Held-out log loss, Brier score, and calibration/reliability by market-probability bin.
* Rank/top-choice quality only as secondary diagnostics.
* Paired, week-block bootstrap uncertainty for incremental forecast loss and simulation EV.
* Sensitivity to market timestamp, feature window, priors, and pool/payout assumptions.
* Slate-preserving, time-block, and chance-label/null comparisons so a schedule artifact or flexible subgroup fit is not mistaken for signal. A permutation separation test can supplement—not replace—predictive validation ([Park et al., 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC3023458/)).

**Adopt clustering only if all of these hold:** a small `K>1` is reasonably stable across defensible specifications; memberships are sufficiently separated or produce stable predictions; it improves calibrated held-out pick forecasts beyond the hierarchical direct-feature baseline; and its paired simulated **incremental prize EV has a practically material positive lower confidence bound** after complexity/monitoring cost. Lock the candidate specification and keep a log of failed variants before opening the final test, since searching many interesting partitions produces winner's-curse optimism ([Hahn, Hirakawa & Sorensen, 2018](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1006916)).

**Abandon clustering as a production input** if any of the following occurs: `K=1` or continuous effects match held-out performance; separation is only raw favorite rate or other slate exposure; classes are tiny, unstable, or have diffuse membership; gains vanish after correct line timestamps or blocked validation; or the EV interval includes no practically meaningful gain. Report descriptive indices with uncertainty if useful, but do not let archetype labels drive recommendations.

## MVP and escalation path

1. **MVP—no clusters:** leakage-safe panel; decision-time market baseline; pooled residual model; partial-pooled entrant random effects; rolling calibration and pool-EV backtest.
2. **Challenge—soft residual profiles:** a small predeclared mixture/latent-class comparison on shrunk, market-residualized summaries; posterior memberships feed a regularized team-choice model. Retain it only under the adoption rule.
3. **Conditional adaptation:** add validated recency, standings/visibility, and slate interactions one at a time; recalibrate weekly and monitor drift.
4. **Dynamic/strategic extension:** only after repeated held-out lift, test a dynamic state model and then common-shock/social-dependence structure. Do not infer imitation merely from correlated picks; informational-cascade theory is a caution about this distinction, not evidence it occurs here ([Bikhchandani, Hirshleifer & Welch, 1992](https://www.journals.uchicago.edu/doi/10.1086/261849)).

This path deliberately permits the most likely successful conclusion: measurable individual variation exists, but a continuous, partially pooled model forecasts it better than discrete archetypes.
