# Player archetypes and clustering: a skeptical model-risk review

## Bottom line

Clustering should be treated as an optional representation, not as evidence that meaningful “player types” exist. With roughly one season and 155 entries, repeated binary picks, and a different set of available games each week, a visually persuasive partition can be sampling noise, schedule composition, or a proxy for time. The only useful standard is incremental expected value (EV): does a cluster-conditioned decision rule improve out-of-sample expected pool equity or expected utility after accounting for estimation uncertainty, complexity, and operational cost?

The default should therefore be a pooled baseline and a pre-registered, low-dimensional clustering challenge. Retain archetypes only if they are stable under resampling, distinguishable from appropriate nulls, interpretable from pre-specified football variables, and demonstrably better on forward weeks. Stability alone is insufficient: resampling methods can produce stable partitions even when the data have no substantive clusters.

## Why this data regime is hostile to archetypes

* **Small effective sample.** “155 entries” is not necessarily 155 independent observations. Entries from the same person, season, or week share strategy, information, and game availability. The effective sample is smaller still when archetypes are defined from many weekly binary outcomes.
* **Binary outcomes are compositional.** A pick is conditional on the slate: a 0/1 for a team that was not available is structurally different from a genuine decision not to pick it. Represent picks as exposure-aware rates or a team-week choice model; do not cluster raw vectors with missing weeks coded as zero.
* **Changing menus induce artificial similarity.** Two players can look alike because they faced the same schedule, bye weeks, injuries, or public information. Separate “what was available” from “what was chosen.” A distance metric must respect missingness and unequal opportunity sets.
* **One season conflates player style and time.** A cluster discovered from early-season outcomes may simply be a week/regime cluster. Any time-dependent feature (record, injuries, market price, strength of schedule) must be timestamped and available at decision time.
* **The target is decision quality, not taxonomy.** A segment that is descriptively coherent but does not alter calibrated probabilities, pick ranking, or pool survival has no EV value.

## Nulls and comparators to establish first

At minimum, compare any proposed method against the following, with the exact feature construction and scoring rule frozen before looking at held-out weeks:

1. **Chance-label null:** randomly permute archetype labels (preserving cluster sizes) and re-fit the downstream picker. This asks whether the claimed cluster advantage is merely a flexible subgroup fitting noise.
2. **Slate-preserving null:** within each week, permute player/entry choices among comparable available games, or simulate choices from the pooled baseline. Preserve the week’s game set and marginal pick frequencies; otherwise the null is too easy to reject because it destroys schedule structure.
3. **Time-block null:** shuffle labels within time blocks or use block bootstrap. IID permutations are invalid when weekly observations are dependent or drifting.
4. **Feature-only null:** cluster on pre-decision, football-relevant covariates, then compare against a matched random partition and a no-cluster model. This tests whether “archetypes” add information beyond ordinary covariates.
5. **Simple predictive baselines:** pooled logistic/Beta-binomial choice probabilities, week fixed effects, market-implied win probabilities, and a regularized model with a small number of pre-specified interactions. If a cluster model cannot beat these under forward validation, it should not ship.

For a proposed partition, report a global separation statistic and its permutation distribution, not only silhouette or an elbow plot. Park et al. describe a cluster-significance permutation framework that compares within-cluster structure with permuted memberships and warns against treating hierarchical-clustering displays as significance evidence ([Park et al., 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC3023458/)). A significant separation test still does not establish predictive value.

## Stability and predictive validation protocol

Use a time-respecting design: train on earlier weeks and evaluate on later weeks, ideally with rolling-origin folds. Keep all feature engineering, number-of-clusters choice, distance/algorithm choice, and label interpretation inside each training fold. Do not choose `k` on the full season and then report the same season’s EV.

Within each training fold:

* Bootstrap entries at the highest independent unit available (usually person/entry, not individual picks), and separately block-bootstrap weeks. Refit the entire pipeline each time.
* Match clusters across resamples using an optimal label permutation; report pairwise co-clustering probabilities, Jaccard/ARI distributions, assignment entropy, and the fraction of observations that switch clusters. Hennig’s cluster-wise stability work is a useful warning that stability is a property to assess cluster by cluster, not a single global score ([Hennig, 2007](https://doi.org/10.1016/j.csda.2006.11.025)).
* Stress the result across reasonable distance metrics, missing-data handling, algorithms, and feature subsets. A cluster that disappears after one defensible preprocessing choice is not a reliable archetype.
* Evaluate held-out probability quality (log loss or Brier score), rank quality, calibration, and the actual pool objective (survival/equity or utility). Use paired week-level differences and uncertainty intervals; report the distribution, not just the mean.
* Use a paired permutation test or block bootstrap for the difference between cluster and baseline predictions. Repeatedly trying cluster counts, features, and algorithms requires multiplicity control or, more practically, a truly untouched final period.

The practical retention criterion is a positive lower confidence bound (or decision-relevant posterior probability) for out-of-sample EV after a complexity penalty. A tiny average gain with broad uncertainty should be operationally treated as no gain.

## Soft assignments and drift

Hard labels overstate certainty, especially with 155 observations. If clustering is retained, use model-based soft membership probabilities, propagate assignment uncertainty into predictions, and abstain from cluster-specific behavior when the maximum membership probability is low. A mixture-of-experts can shrink cluster-specific effects toward a pooled effect rather than forcing every player into exactly one archetype.

Test drift explicitly. Refit in rolling windows and track membership probabilities, cluster sizes, centroids, and downstream calibration. Compare early-vs-late feature distributions and cluster-conditioned performance. A cluster whose meaning or EV changes with schedule/injuries is a time-varying state, not a stable player archetype; use a time effect or dynamic model rather than relabeling it after every week. Ensure each fold has enough observations per effective parameter; otherwise drift estimates are themselves noise.

## Selection bias and leakage controls

Archetypes are selected for being interesting, separated, or profitable in the same data used to evaluate them. This is a form of winner’s curse: data-driven selection favors positive noise and selected estimates regress on replication ([Hahn, Hirakawa & Sorensen, 2018](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1006916)). Maintain a candidate log, including failed partitions; lock the final specification before touching the test period. Nested forward validation is preferable to a single random split.

Prevent leakage from post-pick outcomes, closing lines, playoff qualification known later, and any aggregate statistic computed using future weeks. Avoid conditioning on survival if survival is itself the outcome being predicted; otherwise clusters can encode the selection mechanism. Cluster labels should be generated using information available at the prediction timestamp, and any label used in production must be versioned so historical predictions can be reproduced.

## Interpretability and visualization safeguards

Show uncertainty, not just colored dots: cluster-size counts, co-clustering heatmaps with week/entry ordering, membership probabilities, and bootstrap intervals for each cluster’s feature means and EV. Use a held-out week indicator or schedule covariates in plots to expose schedule/time confounding. Do not imply causal player traits from observational associations. Avoid naming a cluster (“contrarian,” “risk-seeker”) until the name is supported by pre-specified, out-of-sample behavior; otherwise use neutral IDs. Mark small or unstable clusters as indeterminate and hide them from user-facing recommendations.

## Lower-complexity alternatives if clustering fails

Prefer approaches that borrow strength and preserve uncertainty:

* A pooled logistic/Beta-binomial model with week effects and a few pre-specified interactions (e.g., market probability × pick popularity), with regularization.
* Hierarchical partial pooling for player/entry intercepts and slopes: estimate individual tendencies while shrinking sparse estimates toward the population. This is the standard compromise between complete pooling and unstable no-pooling estimates ([Gelman, Hill & Yajima, *Why We (Usually) Don’t Have to Worry About Multiple Comparisons*, 2012](https://stat.columbia.edu/~gelman/research/published/HierarchicalCausal.pdf)).
* A small, interpretable finite-state rule set (for example, conservative/neutral/aggressive only when thresholds are defined prospectively), evaluated as a pre-specified interaction rather than discovered by clustering.
* Continuous latent scores or random slopes instead of discrete labels; use shrinkage and monotonic constraints where defensible.
* Model averaging/stacking between pooled and modestly heterogeneous models, with weights learned only in rolling validation. If heterogeneity does not improve predictive scoring or the pool EV, keep the pooled model.

## EV decision rule

Before implementation, specify the action-level quantity: expected chance of surviving the pool, expected payout/equity, or a utility function reflecting risk. Compare the cluster policy with the pooled policy on the same future slates, including ties, unavailable games, and any diversification constraints. Include an explicit complexity cost for extra estimation, monitoring, and failure modes. Adopt archetypes only when the incremental EV is practically material, robust across plausible nulls and time splits, and reproducible from decision-time information. Otherwise report the clustering as exploratory analysis and use the partial-pooled baseline.

