# Player archetypes and clustering

## Bottom line

Clustering is worth testing as a descriptive and possibly predictive feature, but it should not be treated as evidence that “favorite-heavy,” “contrarian,” or “team-loyal” people are real, persistent populations. With about 155 entrants and one season of weekly observations, the defensible target is a small number of *probabilistic behavioral profiles* whose out-of-time predictions improve the pool simulation. If clusters are weak or unstable, a regularized hierarchical choice model (continuous player effects, perhaps with shrinkage) is preferable to forced classes.

The most important design choice is the unit: cluster **players**, not individual picks or games. A player is one observational unit with a time series of weekly decisions. Games are repeated choice opportunities and are strongly confounded by common market information; clustering games would mostly rediscover week, team, and favorite status. A player-week representation is useful for feature construction and validation, but not as independent observations for participant clustering.

## What should be clustered?

Use a player-by-feature table, retaining the original player-week-game panel for estimation and validation. Separate features into three conceptual blocks:

1. **Decision style:** proportion of favorites selected, upset rate, pick entropy/concentration, home/away bias, team loyalty, repeated picks, and agreement with the market. For game (g) in week (t), define a pre-kickoff market probability (p_{tg}) (after removing vig) and a signed residual such as pick minus (p_{tg}). Agreement should be measured both as a binary favorite/underdog indicator and as probability-weighted surprise; otherwise a 55%-versus-45% game is treated like a 90%-versus-10% game.
2. **Timing/adaptation:** within-season trends in those measures, reaction to prior-week results, and whether behavior changes with standings or prize incentives. Include slopes or early/middle/late-season summaries rather than every raw week in a distance metric. A player who changes from chalk to contrarian late in the season is behaviorally different from one with the same season average.
3. **Outcomes/context (used carefully):** weekly score, cumulative rank, tiebreaker behavior, and realized accuracy. These are useful for describing profiles, but realized accuracy is partly luck and should not be allowed to define an archetype that is then used to claim predictive skill. For forecasting future picks, use only information available at the prediction time; post-week outcomes belong in labels/validation, not contemporaneous features.

Player exposure differs when entries are missing or late. Every rate must carry a denominator, and small-denominator estimates should be shrunk toward the population mean (or represented by a posterior distribution). Do not impute a missing pick as a contrarian choice. Retain an “observed weeks” feature and run sensitivity analyses for complete-case versus partially observed players.

## Temporal feature construction

Build a canonical panel keyed by player, week, game, and submission timestamp. Join only the market snapshot that would have been available at the pool deadline; closing lines can leak information unavailable to the player. For each player-week, calculate both raw choices and residualized choices relative to the market and game context. Examples:

* favorite share and expected favorite share;
* upset share and expected upset share;
* Brier/log-loss or calibration residuals against (p), while keeping realized outcomes out of the archetype definition;
* weighted contrarian index (sum (1-p)) for selected teams, normalized by available games;
* team loyalty after controlling for whether that team was the market favorite;
* within-week concentration (all chalk, diversified risk, or a few high-surprise picks);
* rolling 3–4-week levels and slopes, plus early/middle/late indicators;
* rank/score state immediately before submission and interactions with high-leverage weeks.

Use contrasts to avoid clustering on opportunities rather than preferences. For example, “selected the Cowboys 12 times” is not loyalty if the Cowboys were a large favorite 12 times; compare that count with a market- or availability-adjusted baseline. Similarly, raw weekly points mostly measure the common game slate. Standardizing each week’s game difficulty and subtracting expected points prevents an easy slate from making everyone appear alike.

One season is too short to identify arbitrary high-dimensional trajectories. Begin with a preregistered, compact feature dictionary (roughly 8–15 features), and test a separate “style only” table against a “style + dynamics” table. Avoid putting highly correlated versions of the same rate into Euclidean clustering; use one interpretable measure or a dimension-reduction step whose weights are reported.

## Distance, scaling, and mixed data

The feature table mixes continuous rates, counts, ordinal standings measures, binary indicators, and possibly missingness. Naive Euclidean distance lets high-variance counts dominate and implicitly says that a unit difference in every variable is equally meaningful. Options, in increasing modeling sophistication:

* Transform counts to rates with denominators, winsorize only with a prespecified rule, and robustly standardize continuous features (median/MAD). Use an explicit weight so style, timing, and reliability blocks contribute comparably.
* Use a Gower-type mixed-variable similarity, which was designed to combine variable types and handle variable-specific ranges and missing values [Gower, 1971](https://doi.org/10.2307/2528823). Report the variable weights and missing-value treatment; Gower is not a solution to arbitrary weighting or dependence.
* Fit a model-based mixture appropriate to the data-generating scale: Bernoulli/multinomial likelihoods for picks or categorical style indicators, beta-binomial/binomial likelihoods for rates, and random effects for repeated weeks. A Gaussian mixture on untransformed binary pick columns is usually a poor generative story.
* If using a continuous embedding (for example, PCA on residualized rates), fit it inside each training fold and report loadings. Do not use a latent component merely because it makes a visually attractive plot.

Keep the market as a benchmark covariate, not automatically as a clustering variable. If the purpose is to model human deviations from the market, cluster residual behavior; if the purpose is to model all observable behavior, report both raw and residual profiles. Otherwise clusters can just be “people exposed to different favorite opportunities.”

## Hard clusters versus soft/latent classes

Hard k-means or hierarchical labels are convenient for a dashboard but imply false certainty. They can still be a useful baseline: run several starts, inspect cluster sizes, and show medoids/prototypes rather than only centroids. Hierarchical clustering is especially sensitive to linkage and distance choices.

The preferred primary analysis is soft assignment: a finite mixture/latent class model or a mixture of player-level random effects. Each player receives posterior probabilities (P(z_i=kmid data)), which can be propagated through the Monte Carlo pool simulation rather than replaced by the maximum-probability class. Model-based clustering explicitly treats components as distributions and uses posterior assignment; see the overview of this framework and its distinction between density fit and useful clustering in [Biernacki, Celeux & Govaert, 2000](https://doi.org/10.1016/S0167-9473(99)00074-6). For mixed picks, use latent classes for categorical summaries or a hierarchical choice model rather than pretending all pick columns are Gaussian.

Classes need not be interpreted as psychological types. “Class 2 has high posterior probability of market agreement and low week-to-week volatility” is an empirical profile. Avoid labels such as “smart” or “reckless,” and do not infer motives from choices. A continuous latent factor (market deviation/contrarian intensity) may fit better than discrete classes. A mixture-of-experts model can let class proportions or behavior depend on standings, week, and prize incentives, but its extra flexibility will be difficult to estimate from one season.

## Choosing the number of groups

There is no universally correct (K). Evaluate (K=1,ldots,4) or 5 under a prespecified feature set and algorithm family, with a strong prior for parsimony. For distance methods, use multiple criteria: silhouette width [Rousseeuw, 1987](https://doi.org/10.1016/0377-0427(87)90125-7), gap statistic [Tibshirani, Walther & Hastie, 2001](https://doi.org/10.1111/1467-9868.00293), bootstrap stability, and substantive interpretability. A high silhouette can still reflect an imposed geometry and does not establish a behavioral mechanism.

For mixtures, compare BIC/ICL and out-of-time predictive log loss. BIC is useful but its regularity assumptions fail in some mixture settings; it can favor components that improve density fit without yielding well-separated, meaningful classes. The finite-mixture review by [McLachlan, Lee & Rathnayake, 2019](https://doi.org/10.1146/annurev-statistics-031017-100325) discusses this distinction and the entropy penalty in ICL. Do not use a likelihood-ratio test as if ordinary regular model conditions held. Prefer the smallest (K) that is stable, has adequate effective sample per class, and improves future pick probabilities or pool EV after accounting for added parameters.

## Stability, uncertainty, and longitudinal validity

Report uncertainty at three levels:

* **Assignment uncertainty:** posterior entropy or the gap between the largest and second-largest class probabilities.
* **Sampling uncertainty:** bootstrap players and, separately, bootstrap weeks or block-resample contiguous weeks. Refit preprocessing and clustering within each replicate; align labels before comparing them.
* **Temporal uncertainty:** fit on early weeks and predict later weeks; then roll the cutoff forward. A profile that exists only after seeing the entire season is not usable for prospective simulation.

Use cluster-wise Jaccard similarity or related resampling diagnostics. [Hennig, 2007](https://doi.org/10.1016/j.csda.2006.11.025) shows that stability can differ sharply by cluster and that a method can make a cluster appear stable because of its own inflexibility. Thus, do not report only one global stability score. Flag tiny clusters, low posterior separation, and cluster splits/merges across resamples.

Longitudinal stability should be assessed as an empirical question: do early-season profiles predict later pick distributions after controlling for the later market and slate? Compare (a) season-level clustering, (b) rolling-window profiles, and (c) a model with time-varying individual random effects. A single season cannot identify “persistent archetypes” if a class has fewer than roughly several dozen player-weeks in the relevant estimation, and even 155 players may yield very small classes after allowing missingness. This is a reason to shrink toward a population mean and to treat class membership as uncertain, not to increase (K).

## Validation and downstream expected value

The clustering objective is not visual separation; it is better behavioral forecasting and ultimately a better pool decision. Use a blocked backtest:

1. Choose a week cutoff. Construct features using only prior submissions, market snapshots, and standings available at that cutoff.
2. Fit scaler/embedding and clusters on the training players/weeks. For a new week, calculate each player’s posterior class (or random effect) and forecast each game pick conditional on market, week, standings, and class.
3. Compare against strong baselines: market-implied independent picks, each-player empirical rates with shrinkage, a single population choice model, and a model with continuous player effects but no clusters.
4. Score probabilistic forecasts with log loss/Brier score and assess calibration. For the actual pool decision, run identical Monte Carlo bankroll/point simulations using the forecast distribution; predeclare the scoring rule and record uncertainty in EV, not just the point estimate.
5. Use nested or rolling validation for feature and (K) selection. A cluster that improves in-sample likelihood but not held-out pick probabilities or simulated chance of winning is not useful.

The target should be conditional choice behavior, not realized weekly points. Realized outcomes have high common-game variance and can create winner’s-club clusters. Estimate whether class information adds incremental lift over market probability and known context. Use paired bootstrap or repeated blocked splits to quantify the incremental EV; do not claim positive EV from one season’s simulation tail. The tiebreaker score can be modeled separately because it is a different decision and may have a different information set.

## Failure modes

* **Market/slate confounding:** clusters are just weeks or favorite availability. Residualize against pre-deadline market probabilities and use week-blocked validation.
* **Outcome leakage:** standings, points, or closing lines are computed after the picks. Freeze timestamps and feature windows.
* **Mechanical favorite cluster:** a distance metric dominated by favorite share hides meaningful differences among market-aware players. Analyze both level and probability-weighted residuals.
* **Sparse loyalty:** a player’s favorite team is observed only a few times. Shrink, include exposure, and avoid team one-hot columns with many rare categories.
* **Overfitting (K), features, or random seeds:** stability and held-out forecast tests must be passed jointly.
* **Class imbalance and tiny clusters:** do not create a “contrarian” class from two unusual entrants; use a continuous effect or merge it.
* **Dependence treated as replication:** 18 weeks of picks from one person are not 18 independent people. Use player/block resampling and hierarchical likelihoods.
* **Identity and privacy leakage:** report anonymized IDs and aggregate profiles; a named “bad picker” label is both ethically unnecessary and statistically fragile.
* **Post-hoc storytelling:** archetype names are hypotheses after inspecting profiles, not confirmatory claims. Keep a feature dictionary and interpretation rules fixed before judging predictive results.

## When to abandon clustering

Abandon hard archetypes if (K>1) is not stable across reasonable distances/features, if posterior assignments are diffuse, if all meaningful separation is one favorite-rate axis, or if a (K=1) or continuous-effects model matches held-out forecasts. Abandon clustering as a forecasting input if it does not beat a shrunken player-level baseline in blocked backtests, or if apparent EV gains disappear when market snapshots and submission timing are corrected.

The fallback should be a hierarchical choice model: game-level market log-odds plus player-specific random intercept/slope for market deviation, favorite preference, team effects with shrinkage, and time-varying state. A dynamic linear model, hidden Markov model, or state-space random effect can represent genuine behavior changes without asserting permanent classes. If the only goal is descriptive communication, use hand-specified indices (market agreement, contrarian intensity, loyalty, volatility) with uncertainty intervals and no cluster labels. This is a successful result: one season may support measurable individual heterogeneity but not discrete archetypes.

## Practical minimum workflow

1. Freeze the information set and create the player-week-game panel.
2. Define a compact style/dynamics feature dictionary; calculate market-residualized features and denominators.
3. Compare robustly scaled distance + Gower baseline with an appropriate soft latent model.
4. Search a small (K) range; use silhouette/gap only as diagnostics, BIC/ICL for mixtures, and player/week block bootstrap for stability.
5. Inspect medoids, class profiles, posterior uncertainty, and early-to-late transition behavior.
6. Run rolling, out-of-time behavioral forecast tests against market-only, pooled, shrunken individual, and continuous-effects baselines.
7. Feed posterior class probabilities—not hard labels—into the pool Monte Carlo only if they add calibrated incremental lift and EV. Refit each week using only information then available.

The go/no-go criterion is prospective utility: a small, stable, interpretable improvement in calibrated pick forecasts and pool-winning probability after market adjustment. Statistical cluster separation alone is not sufficient.

