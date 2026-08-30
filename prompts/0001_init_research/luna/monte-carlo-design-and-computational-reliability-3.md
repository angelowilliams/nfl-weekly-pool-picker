# Monte Carlo design and computational reliability

## Bottom line

Treat the simulator as a versioned statistical instrument, not as a loop that happens to call a random-number generator. The quantity to estimate is the expected contest utility of a complete pick vector (including weekly and season payouts and the score tiebreaker), together with uncertainty in the *difference* between candidate vectors. A pick should be called “better” only when that difference is practically meaningful and its Monte Carlo error is small relative to the decision margin. This follows the National Academies’ recommendation that verification and uncertainty quantification be proportionate to the consequence of the decision and defined around explicit quantities of interest (QOIs). [National Academies, *Assessing the Reliability of Complex Models*](https://www.nationalacademies.org/read/13395/chapter/9)

## Simulator contract

Use a small, pure core with explicit inputs and outputs:

```text
simulate_batch(model, candidate_picks, scenarios, rng_stream) -> BatchResult
evaluate_candidate(candidate_picks, scenario_bank) -> Estimate
compare_candidates(candidate_a, candidate_b, scenario_bank) -> PairedEstimate
```

`model` should contain frozen, validated parameters (market probabilities, player/archetype behavior parameters, payout rules, and tiebreak rule). A scenario is an immutable record of all exogenous randomness needed for one hypothetical week/season: game outcomes, opponent picks, final score/tiebreak realization, and any shared latent variables. Candidate evaluation must be a deterministic function of `(candidate_picks, scenario)`; it must not draw fresh random numbers. `BatchResult` should include sufficient statistics, not just a rounded EV: count, sum, sum of squares (or numerically stable online moments), wins/top-place indicators, payout components, and candidate-minus-baseline values.

Define QOIs before implementation: expected points, probability of a weekly win, expected weekly payout, expected season payout, total expected payout/net EV, and probability of positive incremental utility versus a baseline. Keep the accounting decomposition (per-game points, weekly prize, season prize, tiebreak) so a plausible total cannot conceal a broken component.

## Scenario generation and reuse

Separate scenario generation from payoff evaluation. Generate a bank keyed by `(season_id, week, scenario_id, model_version)`, serialize it (or its compact random variates), and reuse exactly the same scenarios for every candidate. This is common-random-numbers variance reduction: paired candidate differences remove much of the noise from identical game and opponent realizations. Never let a candidate’s evaluation alter the scenario bank or consume a shared stream. If memory is limiting, regenerate deterministic chunks from their keys rather than persisting all rows.

Use a factorized scenario representation where possible: uniform variates for each game outcome, latent uniforms for archetype choices, and score/tiebreak draws. Transform those variates through the model. This makes model changes auditable and permits exact replay. Correlations (for example, a shared weather or slate latent) must be represented explicitly; independently sampling every game can produce falsely narrow EV uncertainty.

## Seeds, streams, and parallel execution

Record a root seed, generator/bit-generator name and version, and a stable key-to-stream scheme. In NumPy, the documented pattern is one generator per simulation and `SeedSequence.spawn` for distinct child streams; [NumPy’s bit-generator documentation](https://numpy.org/doc/stable/reference/random/bit_generators/index.html) specifically recommends this for parallel simulations. A stream identity should include logical dimensions such as `root_seed, model_version, week, replicate, chunk, purpose`; do not seed from worker arrival order.

Keep independent streams for game outcomes, opponent behavior, score/tiebreak, and diagnostics. Do not use a process-global RNG, and do not fork a process after it has created a generator: copied state can duplicate simulations. Counter-based generators are an alternative when exact index-addressable replay across workers is important; Random123 describes stateless counter-based streams that vectorize and parallelize well and provide many distinct streams ([Salmon et al., “Parallel Random Numbers: As Easy as 1, 2, 3”](https://random123.com/)).

Parallelism must not change the estimand. Assign fixed scenario IDs/chunks and reduce results in a deterministic order (or use a documented numerically stable reduction). Floating-point addition is order-dependent, so allow tiny cross-platform last-bit differences but test that they cannot change a reported decision at its stated precision. Vectorize across scenarios and games first; then benchmark chunk sizes. Process/thread workers should return sufficient statistics, not huge per-scenario objects. Independent replicates are preferable to one opaque giant run because they support convergence checks, failure restart, and confidence intervals.

## Precision, stopping, and EV risk

For candidate comparison, calculate paired differences \(D_i=U_i(A)-U_i(B)\), \(\hat\Delta=\bar D\), and an uncertainty interval from replicate/chunk variation. The standard Monte Carlo error of a mean is approximately \(s_D/\sqrt n\) for independent draws; report it explicitly. A published review notes that finite-replication Monte Carlo error is often omitted and should be reported ([Morris et al., “On the Assessment of Monte Carlo Error…”](https://pmc.ncbi.nlm.nih.gov/articles/PMC3337209/)).

Use an adaptive, pre-registered stopping rule: continue until the half-width for the incremental EV is below a tolerance tied to the entry fee/prize scale *and* the lower confidence bound exceeds zero by a practical margin. For close candidates, report “indistinguishable at this precision” rather than forcing a ranking. Track the probability that the selected candidate is wrong, expected regret, and tail outcomes (e.g., chance of zero payout), not only mean EV. Reusing scenarios for comparisons is good; using the same scenarios to repeatedly search thousands of candidates and then reporting an unadjusted best estimate creates selection bias. Reserve fresh confirmation scenarios for the final shortlist.

Input uncertainty (estimated player behavior, market probability calibration, and model choice) is separate from finite Monte Carlo error. Use an outer bootstrap/parameter draw for plausible model inputs and an inner simulation for outcomes, then report both components or their combined distribution. NIST emphasizes consistency and reproducible replicates when quantifying uncertainty in Monte Carlo analyses ([NIST, “Consistency in Monte Carlo Uncertainty Analyses”](https://www.nist.gov/publications/consistency-monte-carlo-uncertainty-analyses)).

## Exact enumeration and hybrid methods

For 14–16 binary game outcomes there are only \(2^{14}=16,384\), \(2^{15}=32,768\), and \(2^{16}=65,536\) outcome vectors. Enumerate them exactly when game probabilities and the payoff function are fully specified and there are no continuous or enormous opponent-state dimensions. Weight each outcome vector by its probability; this removes sampling error for the game-outcome layer and is cheap enough to run for every candidate. If games are conditionally correlated, enumerate the binary outcomes conditional on each discrete latent state and integrate/simulate only the latent state.

The full state can still be too large: 155 opponents, archetype transitions, uncertain probabilities, and score tiebreaks create many combinations. A strong hybrid is: exact-enumerate the 14–16 game outcomes (and any small discrete opponent-choice state), while Monte Carlo samples model-parameter uncertainty, opponent latent types, continuous scores, and tie-break distances. Another option is exact dynamic programming over additive point totals, with simulation only for rank/tie interactions. Use brute-force Monte Carlo when latent state generation dominates, but retain exact subcalculations as regression oracles. Cache scenario-level game outcome weights and reuse them across all candidate pick vectors.

## Verification tests and statistical checks

Build tests at three levels.

1. **Invariants and accounting:** every game has exactly one winner; each candidate has one legal pick per game; points are integers in the permitted range; probabilities sum to one; payouts are nonnegative and conserve the stated prize pool; all ties invoke the specified tiebreak; replacing a pick with the realized winner cannot reduce that scenario’s points. Test permutation invariance where game order should not matter.
2. **Analytic toy cases:** one game with probability \(p\) must give pick EV \(p\) points; independent games should produce a Poisson-binomial point distribution; a two-candidate, one-game payout should match direct enumeration. Compare the simulator with exact enumeration for 14–16 games on a tiny model. Test degenerate probabilities 0 and 1, all-identical opponents, zero prize, and a one-entry contest.
3. **Distributional and convergence checks:** compare simulated game frequencies with supplied probabilities (binomial confidence intervals), opponent pick shares with model probabilities, and score/tiebreak distributions with their generating distributions. Run independent replicates and inspect means, variances, quantiles, and paired differences as sample size grows. SciPy documents Monte Carlo goodness-of-fit with explicit RNG control and Monte Carlo null distributions ([`scipy.stats.goodness_of_fit`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.goodness_of_fit.html)); use such tests as diagnostics, not as proof that a misspecified model is correct.

Maintain golden fixtures with fixed seeds and expected sufficient statistics. Golden values should be versioned with the generator and numerical environment; semantic invariants and tolerance-based analytic tests should carry more weight than brittle bit-for-bit snapshots.

## Artifacts, provenance, benchmarking, and recovery

Write a run manifest beside every result: code/package lock or commit, model/data identifiers and hashes, market snapshot timestamp, rules/payout version, root seed, bit generator, stream map, scenario-bank hash, candidate list/order, chunk size, worker count, requested/completed scenarios, stopping rule, hardware, elapsed time, and warnings. Save intermediate chunk summaries atomically with checksums. This permits an interrupted run to resume by scenario ID without double-counting and makes a result explainable weeks later. Preserve failed chunk IDs and exception summaries; retry bounded transient failures, but fail closed on schema/model errors.

Benchmark a fixed scenario bank separately from statistical precision: scenarios per second, candidate evaluations per second, memory per chunk, serialization overhead, and scaling versus workers. Include a serial reference benchmark and verify that parallel speedups do not alter estimates beyond a declared numerical tolerance. Monitor effective throughput and confidence half-width, since optimizing raw draws/sec is useless if it increases variance or loses pairing.

## Recommended delivery sequence

Implement exact one-week enumeration and the pure payoff evaluator first; add deterministic scenario-bank replay and analytic fixtures; then add paired EV estimates and uncertainty reports. Only after serial results pass should vectorization, chunking, and parallel workers be introduced. At decision time, publish the selected pick vector, baseline, paired EV interval, model-input sensitivity, tail-risk summary, scenario-bank/manifest identifiers, and a confirmation-run result. This makes a claimed positive EV a reproducible, falsifiable decision rather than an artifact of a seed, worker schedule, or search over noisy estimates.

