# Monte Carlo Design and Computational Reliability

## Decision objective

The simulator should estimate the distribution of *contest outcomes* conditional on a candidate set of weekly picks, not merely the probability that each pick wins. The primary decision quantity is expected payout (including weekly and season prizes); secondary quantities are probability of any payout, probability of winning outright, survival/point distributions, and downside (for example, probability of finishing below a threshold). A candidate should be recommended only when its advantage over credible alternatives is larger than simulation error and is robust to plausible model parameters.

There are two distinct uncertainties:

* **Aleatory uncertainty** is irreducible variation in a simulated season: game results, ties, and opponents' submitted picks. It is sampled within each Monte Carlo replication.
* **Parameter (epistemic) uncertainty** is uncertainty about win probabilities, opponent archetype proportions, correlation strength, scoring/tie rules, or future behavior. It should be represented by an outer draw from a documented parameter distribution or by a sensitivity/scenario grid. Do not fold parameter uncertainty into one unexplained random seed: report conditional (aleatory-only) and marginal (aleatory plus parameter) results separately. This separation follows the measurement-uncertainty practice in the GUM Monte Carlo supplement ([JCGM 101:2008, NIST](https://www.nist.gov/itl/sed/topic-areas/measurement-uncertainty)).

## MVP simulator (one season per replication)

Use a pure, deterministic-by-seed function with immutable inputs and the following tensors (dimensions may be padded/masked for games or weeks of unequal length):

* `p_game[week, game]`: probability of home win, away win, and tie (three outcomes; probabilities sum to one).
* `result[replication, week, game]`: sampled outcome code. Draw it once per replication and reuse it for every candidate (common random numbers).
* `p_pick[archetype, week, game, team]` or a categorical pick policy: opponent choice probabilities conditional on game, available teams, and player state (teams already used, alive status, and optional season/week objective).
* `opponent_pick[replication, opponent, week]`: sampled picks, with an explicit opponent-level latent archetype and shared week/game latent factors to induce overlap.
* `candidate_pick[candidate, week]`: the proposed entry’s legal pick sequence. For a fixed candidate, its own pick is deterministic; if optimizing jointly, retain a candidate axis.
* `alive[replication, entrant]`, `points[replication, entrant, week]`, and `score_guess[replication, entrant]`: state and outputs needed for weekly and season awards.

At each week: sample game outcomes; score every alive entry; eliminate or retain entries according to the actual rules (including how ties are settled); compute weekly leaders and payout splits; update season totals and used-team constraints. At season end, apply season ranking and the final-game score tiebreak to resolve or split ties exactly as the pool rules specify. Keep payout allocation as a separate function so rule changes can be tested without resampling.

For the first implementation, support one pool, one entry per candidate, fixed number of opponents, fixed game probabilities, and a transparent opponent model (independent categorical picks plus an adjustable common-popularity component). Add score guesses only as a tiebreak mark: sample or model opponents' guesses, generate the true final score from a score model, and calculate the specified distance metric. If the real rules split tied prizes, represent fractional payout rather than selecting an arbitrary winner.

## Correlated opponent picks

Independent opponent picks materially understate crowd concentration and the chance of a wipeout or a crowded winner. A practical MVP is a hierarchical categorical model: draw each opponent's archetype once; for each week/game, draw a shared popularity vector (or common shock), then draw that opponent's legal pick conditional on the vector, their archetype, and teams used. This produces realistic positive correlation while preserving heterogeneous behavior. Calibrate correlation and archetype weights from held-out historical weeks later; until then, publish low/central/high correlation scenarios.

Do not correlate game outcomes with picks by accidentally reusing the same random variate. Use independent named streams for game uncertainty, opponent behavior, parameter draws, and score/tiebreak outcomes. Correlation among *entries' picks* is intentional; correlation between a candidate and the sampled crowd should be explicit only when modeling information shared by all participants.

## Candidate evaluation and paired uncertainty

Evaluate all candidates on the same replication's `result` and opponent world. For candidate (c), record payout (Y_{r,c}); compare candidates with paired differences (D_{r,c}=Y_{r,c}-Y_{r,b}) against a baseline (b). Estimate μ and a confidence interval from the replication-level differences, not from separately simulated means. Common random numbers can greatly reduce comparison variance; the operations-research treatment by Yang and Nelson specifically develops simultaneous intervals for design differences using common random numbers and control variates ([Operations Research, 1991](https://doi.org/10.1287/opre.39.4.583)).

For many candidates, avoid declaring the maximum noisy estimate the winner. Use a prespecified indifference zone (e.g., differences below a fraction of the entry fee are practically tied), rank by robust expected payout, and provide simultaneous or multiplicity-adjusted intervals. A candidate's “probability best” may be useful as a diagnostic, but it is not proof that it dominates. Retain the baseline and a simple highest-win-probability policy as controls.

## Budgets and sequential precision

Monte Carlo standard error decreases only as (1/\sqrt{R}); four times as many replications are required to halve it. Use staged budgets rather than one arbitrary huge run:

1. Pilot 2,000–10,000 replications to detect rule bugs, estimate variance, and discard clearly inferior candidates.
2. Expand survivors in batches (for example 10,000 or 50,000), carrying forward the same seeds/replication IDs so paired differences remain valid.
3. Stop when every decision-critical estimate meets a predeclared target: for expected payout, a 95% half-width no larger than 1–2% of the entry fee (or a smaller fraction of the expected candidate gap); for win/share probabilities, an absolute half-width such as 0.5 percentage points; for rare events, require a minimum event count or use a justified rare-event method.
4. Require a minimum replication floor and a maximum cap. If the interval still overlaps the indifference zone at the cap, report “not distinguishable” instead of forcing a pick.

At each batch, calculate sample mean, variance, effective sample size (if weighted), and paired-difference intervals. A sequential interval rule should be treated as an engineering stopping policy whose coverage needs checking; Glynn and Whitt establish conditions for asymptotically valid sequential confidence sets ([Annals of Applied Probability, 1992](https://web.stanford.edu/~glynn/papers/1992/GW92a.html)). Predeclare the metric, confidence level, stopping rule, and candidate set before looking at final rankings to limit optional-stopping and selection bias.

Parameter uncertainty needs its own budget. Use an outer loop of parameter draws (e.g., 100–1,000) and an inner paired aleatory loop; common random numbers should be reused across candidates within each outer scenario. Report variance decomposition (between-parameter versus within-scenario) and rank stability across scenarios. If outer draws are expensive, first use a coarse sensitivity grid for parameters with the largest impact on decision ranking.

## Validation and reliability gates

Validation is higher priority than acceleration because a fast payout bug produces confidently wrong advice.

* Unit-test legal pick constraints, team reuse, game outcome coding, tie treatment, weekly points, season accumulation, score distance, payout splitting, and zero/one-entry edge cases with hand-calculated fixtures.
* Verify invariants per replication: probabilities sum to one; exactly one game result occurs; points equal counted outcomes; no dead entry earns later points; payouts equal the announced purse (subject to explicit rounding); and all candidate comparisons use identical random worlds.
* Run metamorphic tests: making a candidate strictly better on one game cannot lower its points in that game; duplicating an opponent should increase concentration predictably; swapping team labels with swapped inputs should preserve results; and a deterministic 100% win model should yield deterministic game scores.
* Compare Monte Carlo means with exact enumeration on tiny toy seasons and with analytic one-game/binomial cases. Check convergence plots over independent seeds and confirm confidence-interval coverage in synthetic models where the truth is known.
* Perform out-of-sample calibration for game probabilities and opponent picks once data are available. Backtests must freeze information at the historical decision time; never use realized outcomes or post-deadline picks as inputs.

## Reproducibility and explainable outputs

Persist a run manifest: code/version identifier, input snapshot hash, rule version, model specification, parameter-draw seed, replication seed scheme, RNG/library versions, hardware, candidate list, stopping thresholds, and timestamp. Use a counter-based or independently seeded generator with named streams; replication (r) must be reproducible without depending on thread scheduling. Parallel workers may write chunks, but reduction order should be deterministic (or numerical tolerances documented). Store sufficient aggregate statistics and, for audit samples, a small set of complete replication traces.

Every recommendation should explain *why*: estimated payout and interval; difference versus baseline with paired interval; game-level pick win probability; expected opponent overlap/concentration; probability of surviving each week; contribution to weekly versus season payout; parameter-scenario range; and a plain-language uncertainty flag. Show near-ties as near-ties. Include a “what would change the recommendation?” sensitivity (for example, opponent-correlation or win-probability shifts) rather than a single false-precision rank.

## Escalation path and engineering priority

Implement in this order, ranked by likely effect on decision quality:

1. Exact rule engine and validation fixtures, then common-random-number paired candidate evaluation.
2. Correct game probability calibration and explicit tie/score modeling.
3. Opponent correlation and archetype uncertainty; these drive payout equity more than micro-optimizing RNG speed.
4. Sequential precision controls, parameter-uncertainty scenarios, and robust ranking/indifference zones.
5. Only after the above: vectorization, chunked storage, multiprocessing, compiled kernels, quasi-Monte Carlo, control variates, or rare-event importance sampling. Each optimization must reproduce a reference run within stated tolerances.

For a pool of roughly 155 entries, CPU vectorization and chunked arrays are likely sufficient for the MVP; memory should be bounded by processing replication batches rather than retaining all tensors. Multiprocessing improves wall-clock time but complicates reproducibility and can increase serialization cost. GPUs pay off only when many candidates, opponents, or outer scenarios share a regular tensor workload; benchmark end-to-end cost, including transfers and audit output. Cloud execution is justified when a decision deadline requires it, with a pinned environment and a cost cap; otherwise local CPU runs simplify auditability. Variance reduction that preserves paired comparisons is generally a better first investment than buying hardware. Do not introduce quasi-random sequences until discontinuous elimination/payout behavior has been benchmarked, since their benefit depends on smoothness and effective dimension.

## Minimum report contract

The simulator's output artifact should include: recommended candidate (or an explicit tie); expected payout, payout quantiles, and payout probability; weekly and season win probabilities; 95% paired intervals against controls; number of inner/outer replications and stopping reason; sensitivity/rank-stability table; validation status; and full reproducibility manifest. This makes computational reliability a property of the decision record, not merely an implementation detail.

### References

* NIST, *Measurement Uncertainty* and JCGM 101 Monte Carlo propagation guidance: [NIST topic page](https://www.nist.gov/itl/sed/topic-areas/measurement-uncertainty).
* Yang & Nelson, “Using Common Random Numbers and Control Variates in Multiple-Comparison Procedures,” *Operations Research* 39(4), 1991: [DOI](https://doi.org/10.1287/opre.39.4.583).
* Glynn & Whitt, “The Asymptotic Validity of Sequential Stopping Rules for Stochastic Simulations,” *Annals of Applied Probability* 2, 1992: [paper](https://web.stanford.edu/~glynn/papers/1992/GW92a.html).
