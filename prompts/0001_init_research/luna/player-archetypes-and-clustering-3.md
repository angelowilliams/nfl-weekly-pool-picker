# Player archetypes and clustering (behavioral/game-theoretic research note)

## Scope and stance

An entrant’s weekly survivor-pool pick is a decision made under uncertainty, with a rank-order payoff, a finite “used team” inventory, and (often) visibility into other entrants’ choices. An archetype should therefore mean a *predictive, soft hypothesis about a decision policy*, not a personality diagnosis. The useful object is a time-varying distribution over policies, conditional on the slate, standings, available teams, and observed field behavior:

\[
 P(a_{i,t}=k\mid x_{k,t},\,s_{i,t},\,h_{i,t},\,F_t),
\]

where `x` describes game/market conditions, `s` standings and remaining-life state, `h` the entrant’s history, and `F` information about the field. Clustering can provide regularization and interpretation, but it must not be treated as discovering immutable “types.”

## Plausible latent policies and observable signatures

Use a small, overlapping vocabulary. Estimate membership as probabilities (or continuous scores), and permit an entrant to be a mixture or to move between policies.

* **Market-calibrated safety seeker.** Chooses high estimated win probability, often a market consensus favorite; tends to spend strong teams when the survival value is high. Signatures: positive relationship between pick probability and closing win probability; relatively low residual risk after controlling for slate and team availability.
* **Contrarian/field-diversifier.** Accepts some lower win probability to avoid a crowded pick or to gain leverage. Signatures: negative or nonlinear response to field pick share, high conditional uniqueness, and choices that become more differentiated when standings are close. Do not call every unpopular pick contrarian: injury/news timing and missing information can produce the same observation.
* **Team-loyal/fan anchored.** Has an attachment to one or more teams and may pick them despite opportunity cost, or avoid a rival. Signatures: repeated team-specific residuals after market strength, geographic/team-identification covariates if legitimately available, and persistence across opponents. Team identification is empirically associated with behavioral loyalty in sports-fan research, but that association does not establish motive for a particular pool choice (see Wann et al. meta-analysis below).
* **Schedule-budget optimizer.** Treats teams as a portfolio: saves elite teams for future weeks and chooses a still-safe alternative now. Signatures: choices depend on future schedule strength and used-team inventory; apparent “risk tolerance” changes after a strong team is spent.
* **Recency/narrative responder.** Overweights the latest result, headline, quarterback/injury narrative, or salient prime-time game. Signatures: short-lived sensitivity to recent outcomes/news beyond market updates, with stronger effects immediately after salient events.
* **Rule-of-thumb/default picker.** Uses a small set of heuristics (favorite, home team, early game, recognizable team) and may show high within-person consistency. Signatures: sparse feature dependence, sensitivity to availability/UI order, and weak calibration. This is a policy description, not a claim of irrationality.
* **Field follower/cascade participant.** Copies visible consensus or a socially salient peer. Signatures: pick timing after field information, unusually high similarity to contemporaneous popular picks, and dependence on the *sequence* of observed choices. Information-cascade theory explicitly allows following predecessors while ignoring private information, and predicts fragile conformity [Bikhchandani, Hirshleifer & Welch (1992)](https://www.journals.uchicago.edu/doi/10.1086/261849).
* **Standings-contingent gambit.** Changes risk and uniqueness based on relative rank, lives remaining, or end-of-season survival. A leader may protect a lead; a trailing entrant may seek a low-owned outcome. This follows the logic of rank-order contests: ordinal position and prize gaps alter incentives [Lazear & Rosen (1981)](https://www.journals.uchicago.edu/doi/10.1086/261010). The direction is not universal; model the state-dependent response rather than hard-coding “leader conservative.”

These policies can coexist. For example, a fan-anchored entrant may be market-calibrated most weeks and become a standings-contingent gambit late in the season. “Copying” can also be rational information acquisition, not a stable type.

## Critical identification cautions

**Ecological fallacy and confounding.** Aggregate pick shares do not reveal individual preferences. A 70% field favorite can arise from independent rational updating, one copied leader, or a common news shock. Robinson’s classic warning is that group-level correlations need not equal individual-level relationships ([Robinson, 1950](https://www.jstor.org/stable/2087176); an accessible scan is [Berkeley Digital Collections](https://digicoll.lib.berkeley.edu/record/82077/files/C098094044.pdf)). Compute entrant-level residuals only after controlling for slate, market probability, kickoff/news availability, team already used, and standings. Avoid demographic or geographic stories unless measured and justified.

**Label instability and weak identification.** Clusters can rotate, split, or disappear with a new season, a changed ruleset, or a different feature scale. Cluster labels are arbitrary names, not causal variables. Prefer a prespecified feature dictionary and soft mixture model; report uncertainty, cluster stability under resampling/time windows, and sensitivity to the number of components. If two archetypes make the same predictions, retain one broader factor rather than inventing a semantic distinction.

**Context dependence and strategic adaptation.** A choice is an equilibrium response to incentives and information, not a revealed fixed preference. Pick policy can shift with injuries, bye weeks, remaining teams, pool size, rank, prize discontinuities, and whether other picks are visible. Use interactions or a state-space/hidden-Markov formulation with shrinkage toward a population baseline. Treat abrupt changes as possible learning, strategy, or changed information—not automatic “churn.”

**Favorite/team loyalty.** A repeated team pick may reflect high probabilities, schedule convenience, or loyalty. Identify loyalty only through out-of-sample residual persistence and, ideally, independent self-report; never infer it from a single pick. A loyalty prior should be weak and allowed to be overridden by large objective disadvantages.

**Copying and coordination.** Timestamp and information-set matter. A same-team choice before public field information is not evidence of copying; after visibility, it may be social learning, coordination, or merely common access to a market. Where possible, model a social term (lagged field share/peer picks) jointly with latent private-signal quality, and cap its influence to avoid feedback loops. Do not treat correlation among entrants as independent observations.

**Cold-start entrants.** New entrants have no reliable history. Assign the population mixture (or a standings/rules-informed prior), use slate and market features, and maintain broad predictive uncertainty. A short onboarding question (favorite team, risk preference, or whether they see field picks) can be an optional covariate, not a hard label. Re-estimate online with partial pooling; do not force a new entrant into the nearest cluster after one observation. The recommender literature treats absent interaction history as a fundamental user-cold-start problem ([Bobadilla et al., 2012](https://doi.org/10.1016/j.knosys.2011.06.005); comparative review [Lika, Kolomvatsos & Hadjiefthymiades, 2014](https://doi.org/10.1016/j.is.2014.10.001)).

## Validation design

Validation must test future choices, not whether clusters look coherent in-sample.

1. Use chronological, rolling-origin evaluation: fit through week `t`, predict week `t+1`; hold out complete future weeks/seasons where feasible. Never let future field shares, results, or closing lines leak into a prior decision.
2. Compare against simple baselines: market-probability choice, population pick-share model, entrant-specific recency model, and a hierarchical model without clusters. A cluster layer earns its complexity through log loss/Brier score, calibration, top-k likelihood, and decision-relevant expected survival—not silhouette score alone.
3. Evaluate conditional slices: new versus established entrants; early versus late season; leaders versus trailers; high- versus low-visibility pools; favorite-team availability; and major-news weeks. Report uncertainty intervals and per-entrant performance, not only pooled averages.
4. Test stability: bootstrap entrants and weeks, perturb feature definitions, vary component count, and inspect whether posterior memberships and *predictions* persist. Prediction stability matters more than label stability.
5. Use placebo and permutation checks for copying/loyalty signals (e.g., shuffled timestamps or team identities). If the “archetype” vanishes under modest perturbations, keep it as an exploratory hypothesis only.

## How clustering should feed the stochastic field model

Use archetypes as one uncertain layer in a hierarchical choice model. For entrant `i`, let `z_i,t` be a soft mixture over policy components, with a transition model conditioned on standings, remaining teams, news, and field visibility. Each component contributes a modest logit utility adjustment to the baseline market model:

\[
 p_{i,t}(k)=\operatorname{softmax}_k\{\text{market utility}_{t}(k)+\sum_c z_{i,t,c}\,g_c(x_{k,t},s_{i,t},F_t)\}.
\]

Then generate the field jointly or in conditionally dependent blocks: include shared news shocks, a bounded social/copying term, and residual correlation so that 100 entrants are not falsely treated as independent draws. Integrate over uncertainty in `z`, parameters, and field behavior when simulating survival and rank outcomes (posterior/bootstrap draws), rather than plugging in a hard cluster label. Refit or discount stale evidence as the season evolves. Finally, preserve a baseline mixture and an exploration component for cold starts and genuinely novel behavior.

The practical principle is simple: archetypes are interpretable compression and partial pooling for a stochastic behavioral model. They should improve calibrated future predictions and scenario analysis; they should never be used as ground truth about who an entrant “is.”

## References

* Robinson, W. S. (1950), “Ecological Correlations and the Behavior of Individuals,” *American Sociological Review*, 15(3), 351–357. [JSTOR](https://www.jstor.org/stable/2087176); [Berkeley scan](https://digicoll.lib.berkeley.edu/record/82077/files/C098094044.pdf).
* Bikhchandani, S., Hirshleifer, D., & Welch, I. (1992), “A Theory of Fads, Fashion, Custom, and Cultural Change as Informational Cascades,” *Journal of Political Economy*, 100(5). [University of Chicago Press](https://www.journals.uchicago.edu/doi/10.1086/261849).
* Lazear, E. P., & Rosen, S. (1981), “Rank-Order Tournaments as Optimum Labor Contracts,” *Journal of Political Economy*, 89(5), 841–864. [University of Chicago Press](https://www.journals.uchicago.edu/doi/10.1086/261010).
* Wann, D. L. et al. (2022), “Relationship Between Team Identification and Consumption Behaviors: Using a Meta-Analysis,” *Frontiers in Psychology*. [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9136392/).
* Lika, B., Kolomvatsos, K., & Hadjiefthymiades, S. (2014), “Facing the cold start problem in recommender systems,” *Expert Systems with Applications*. [DOI](https://doi.org/10.1016/j.is.2014.10.001).
