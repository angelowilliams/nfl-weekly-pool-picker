# Player archetypes and clustering: a statistical-learning design

## Bottom line

“Archetype” should be treated as a compact, time-indexed description of a participant’s *pick behavior*, not as a discovered personality type. Clusters are useful only if they improve the out-of-sample distribution of the next pick (and, downstream, expected pool prize value) after controlling for the contemporaneous public-information baseline. They are not automatically useful because they have attractive silhouettes or intuitive names. Cluster validity is intrinsically difficult because there are no known “true” labels; internal separation is therefore a diagnostic, not evidence of predictive value ([Ullmann et al., systematic validation framework](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1444)).

Recommended initial design: construct expanding-window, leakage-safe behavioral summaries; fit a small, regularized baseline using those summaries directly; then test whether a low-dimensional cluster representation (preferably soft membership probabilities) adds incremental, temporally validated predictive value. Retain clustering only when gains replicate in later weeks/seasons, survive ablations and player/period holdouts, and translate into positive, risk-adjusted weekly prize EV.

## What can be summarized without leakage

For a participant (i), prediction origin (t), construct (x_{i,t}) only from picks with submission/lock times strictly before (t), plus public information available at the same timestamp. Recompute every feature within each training fold. Never fit a scaler, vocabulary, embedding, cluster, or hyperparameter on future rows and then apply it backward.

Useful behavioral blocks (with explicit missingness and an effective sample-size field) include:

* **Choice profile:** exponentially decayed frequencies by team, favorite/underdog bucket, home/away, spread or win-probability bins, and game-level popularity. Use additive/empirical-Bayes shrinkage toward population rates; a participant with two picks should not look as extreme as one with 80.
* **Concentration and diversity:** entropy, effective number of teams, repeat rate, fraction of weeks selecting the modal team, and number of unique teams. Compute these on prior picks only and retain recency-weighted and all-history variants.
* **Risk and contrarian behavior:** average and dispersion of public implied win probability, disagreement with consensus, tail-pick rate, upset rate, and pick popularity percentile. “Public information” must be frozen to what was observable at lock (for example, an archived line or consensus snapshot), not a later closing line.
* **State and process:** weeks since last pick, recent streaks, consecutive survival/near-miss history if legitimately observable, deadline/late-submission indicator, and pick-switch count when an audit trail exists. Avoid outcomes of games not yet complete at origin (t).
* **Context interactions:** behavior conditional on team, week, season phase, and information regime. Interactions should be strongly regularized or pooled hierarchically because sparse binary histories make unconstrained cross-products unstable.

For a binary team-by-week pick matrix, represent “not selected” carefully: it may mean an unavailable option, no entry, or a deliberate non-choice. Sparse vectors should use a metric aligned to the question. scikit-learn notes that Euclidean distances become problematic in very high dimensions, while (L_1) can suit sparse features and cosine distance is invariant to global scale ([clustering documentation](https://scikit-learn.org/stable/modules/clustering.html?highlight=dbscan)). Normalize only using information available in the training origin. Consider a separate missingness/participation model rather than forcing all zeros to mean preference.

## Candidate methods and what each means

| Method | Strength | Main risk here | Sensible use |
|---|---|---|---|
| **k-means / mini-batch k-means** | Fast, reproducible baseline; centroids are easy to inspect; scales to many rows. | Assumes spherical, equal-variance Euclidean groups; sensitive to scale, initialization, (K), and outliers. Sparse binary centroids can be uninterpretable. | Cluster a carefully reduced, standardized continuous summary, or use spherical/cosine variants for normalized sparse profiles. Treat (K) as a tuning parameter, not truth. The objective and equal-variance limitation are described in the [scikit-learn reference](https://scikit-learn.org/stable/modules/clustering.html?highlight=hdbscan). |
| **Hierarchical (agglomerative/medoid)** | Dendrogram exposes multi-resolution structure; medoids give real representative profiles; flexible distances. | Early merges are irreversible; distance and linkage choices can dominate; quadratic cost may matter. | Explore a small number of behavioral regimes with (L_1), Jaccard, or cosine distance; pre-specify a cut using temporal validation. |
| **Finite mixture / latent class** | Produces membership probabilities and a generative model; latent-class models naturally describe multivariate discrete indicators. | Distributional assumptions can be wrong; small classes and overfitting; likelihood multimodality, label switching, and non-identifiability. Mixture components are only meaningful up to permutation ([Annual Review](https://doi.org/10.1146/ANNUREV-STATISTICS-031017-100325); [label-switching review](https://pmc.ncbi.nlm.nih.gov/articles/PMC8243206/)). | Use Bernoulli/multinomial latent classes with shrinkage, minimum-class-size rules, multiple starts, and posterior uncertainty. Feed posterior memberships—not hard labels—to the predictor. |
| **Model-based clustering / mixture of experts** | Can let cluster-specific next-pick models differ and can optimize predictive likelihood directly. | More parameters and a tempting path to target leakage; classes may reflect transient week/season effects rather than stable players. | Compare against a no-cluster model using nested, walk-forward scoring. Penalize complexity and require future-period replication. |
| **Sequence methods** | Preserve order, recency, transitions, and regime changes. Markov/HMM/state-space models can express switching behavior. | Histories have unequal lengths and are sparse; transition estimates are noisy; arbitrary alignment can create artifacts. | Use only when enough repeated picks exist. A constrained first-order transition summary or HMM with strong pooling is safer than high-order transitions. Dynamic time warping is designed for order-sensitive sequences, but sequence similarity requires a domain-justified distance ([review of subsequence clustering](https://pmc.ncbi.nlm.nih.gov/articles/PMC4130317/)). |
| **Embeddings (SVD/NMF, autoencoder, sequence language model)** | Reduce team-by-week sparsity and capture co-selection or sequential similarity. | Unsupervised dimensions can encode season, identity, or future information; rotations/drift reduce interpretability; high variance with few picks. | Prefer simple, frozen, regularized matrix factorization fitted per origin. Use neural embeddings only as an explicitly out-of-sample benchmark, with strong leakage audits and stability checks. |

Do not select a method solely by silhouette, gap, BIC, or explained inertia. The chosen method should be the one that improves the final decision problem under realistic temporal evaluation. For mixtures, inspect entropy of posterior membership: a class assignment with near-uniform probabilities should contribute little beyond the base model.

## Identifiability, uncertainty, and stability

Cluster labels have no intrinsic identity: relabeling components gives the same partition. In mixtures this is the label-switching problem, and Bayesian posterior simulation can visit equivalent modes ([growth-mixture review](https://pmc.ncbi.nlm.nih.gov/articles/PMC8243206/)). Align labels across folds by matching centroids or, better, compare label-invariant quantities (co-clustering probabilities and predictive distributions). A class can also be statistically non-identifiable when classes overlap, are tiny, or several parameterizations yield nearly the same likelihood. Avoid archetype claims unless membership is separated and substantively replicable.

Quantify uncertainty at several levels: bootstrap/subsample participants and weeks; rerun over seeds, feature windows, distances, and plausible (K); report adjusted Rand/variation-of-information or pairwise co-clustering stability; and propagate soft membership uncertainty into pick probabilities. Stability should be evaluated across *time blocks*, not just random resamples. A cluster that exists only in one season may be a regime artifact. The validation literature explicitly treats stability and validation data as complementary to internal indices ([Ullmann et al.](https://arxiv.org/abs/2103.01281)).

## Predictive and prize-EV validation protocol

At each historical origin (t), fit all preprocessing, dimensionality reduction, clustering, and pick model on data available through (t-1). Predict the next week, roll forward, and preserve the information/lock-time cutoff. Ordinary random k-fold validation can be misleading for serially correlated, non-stationary forecasts; a time-series paper explains why out-of-sample or appropriately structured evaluation is needed ([Bergmeir, Hyndman & Koo](https://robjhyndman.com/publications/cv-time-series/)).

Use a preregistered ladder:

1. Public-information-only baseline (market/consensus, team/game context, and pool constraints).
2. Baseline plus direct behavioral summaries.
3. Baseline plus hard cluster label.
4. Baseline plus soft membership probabilities and cluster-by-context interactions.
5. Robustness alternatives (different windows, distances, (K), and sequence representation).

 Evaluate next-pick log loss/Brier score, top-choice probability, calibration/reliability, and proper scoring intervals. Then simulate the actual pool rule: legal pick set, one pick per participant/week, survival/elimination, ties, prize split, and any entry cost. Estimate weekly prize EV and variance, bootstrap confidence intervals by week/block, drawdown, and sensitivity to field size and payout assumptions. A small log-loss gain is not enough if it does not improve legal pick rankings or expected payout. Conversely, a model can have similar accuracy but better calibrated probabilities; sports-betting evidence specifically reports calibration as more relevant to returns than accuracy ([sports betting calibration study](https://doi.org/10.1016/j.mlwa.2024.100539)). Treat that as supporting evidence, not proof for this pool.

Use paired week-level comparisons against the baseline, with season/block bootstrap rather than treating picks as independent. Reserve the latest contiguous period as a final untouched test. Report uncertainty and multiplicity from trying many representations. A cluster feature earns production status only if incremental value is positive on the final test, directionally consistent across eras, and not dependent on one anomalous week or participant.

## Recommendation

Start with 3–8 archetypes as an exploratory range, but let temporal predictive validation choose whether any (K) is useful. The first production candidate should be a modest, shrinkage-adjusted summary plus either cosine/spherical k-means or a Bernoulli latent class model with soft membership. Keep direct summaries in the model so clusters cannot hide their drivers. Prefer no clustering when it fails to beat direct behavior features, because the extra estimation and monitoring burden can only reduce prize EV if it does not produce stable, calibrated incremental information.

Interpret names descriptively (“high-concentration, consensus-aligned”) and attach prevalence, uncertainty, time stability, and representative feature ranges. Never interpret a cluster as a causal type of person. The correct success criterion is not a compelling story about players; it is replicated improvement in next-pick probabilities and risk-adjusted weekly prize EV under a strictly forward-looking information set.
