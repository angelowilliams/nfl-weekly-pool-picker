# Monte Carlo design and computational reliability

## Scope and threat model

Treat a simulation result as a measurement with two distinct uncertainties: (1) the stochastic error from finite simulation draws and (2) uncertainty in the football/model inputs (injuries, probabilities, schedule assumptions, etc.). A Monte Carlo estimate is not reliable merely because it has many iterations. The estimator, event definition, random-stream architecture, candidate-selection protocol, arithmetic, and stopping/reporting rules must all be testable and auditable.

NIST's uncertainty guidance recommends accounting for covariance and comparing propagated uncertainty with uncertainty from direct repeated analyses ([NIST propagation-of-error guidance](https://itl.nist.gov/div898/handbook/mpc/section5/mpc55.htm); [NIST TN 1297](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-appendix-a-law-propagation-uncertainty)). For this pool, document a model-input uncertainty budget separately from Monte Carlo standard error; do not silently add the same source twice.

## Silent errors to actively hunt

### Payout, ties, and event semantics

Define the estimand before coding: probability a pick survives, probability of a unique winner, expected payout, or probability of any positive payout. Specify whether a tie splits a pot, rolls it over, or is resolved by a tiebreaker; whether a player can select the same team more than once; and whether an eliminated participant contributes to the denominator. A common bug is computing `wins / entrants` while the product actually pays `pot / number_of_winners`, or treating a tie as a loss in one branch and a shared win in another. Edge cases include zero winners, all contestants eliminated in one week, one entrant, and a tie involving every entrant.

### Random-stream contamination

Never give every candidate the same seed, or re-seed inside a candidate loop. Shared streams can make candidates appear artificially identical; accidental stream reuse can make repeated trials exact copies. Conversely, independently sampling each candidate when the intended quantity is a paired comparison discards useful common random numbers and changes variance. L'Ecuyer et al. emphasize that parallel simulation generally requires independently managed streams, not merely many calls to one global generator ([L'Ecuyer et al., 2017](https://doi.org/10.1016/j.matcom.2016.05.005)). Record generator family/version, root seed, stream/substream identifiers, draw counts, and worker-independent assignment.

### Dependence assumptions

Weekly outcomes are not automatically independent: team strength, injuries, weather, and shared opponents induce dependence; picks by several contestants may be correlated because they observe the same information. The opposite failure—sampling a latent season state independently for every week or candidate—can erase intended dependence. Make the dependency graph explicit and test both a fixed-latent-state model and a deliberately independent countermodel. If common random numbers are used to compare candidates, label that as a variance-reduction design, not as evidence that candidates are probabilistically dependent.

### Double-counted model uncertainty

Do not draw (for example) a team's win probability from an uncertainty distribution and then also perturb it with a second “model error” draw representing the same calibration uncertainty. Partition uncertainty into named components (parameter, process, observation, and scenario uncertainty), state correlations, and run an ablation with each component disabled. A hierarchical model should sample shared parameters once per simulated season when that is the intended interpretation, not once per game.

### Rare events and unstable tails

Naive proportions for a rare event can show zero successes and still have a materially nonzero probability. Report the count and an exact/binomial or conservative interval, not just a decimal. For tail probabilities, compare crude Monte Carlo against an importance-sampling or stratified design where feasible, and check effective sample size and weight variance. A run-to-run estimate that moves by more than the declared tolerance, or whose answer is dominated by a handful of weighted draws, must fail release.

### Candidate leakage and selection bias

Candidate generation, ranking, and final scoring must use disjoint randomness and (where applicable) disjoint historical periods. Reusing the same simulated seasons to select the “best” candidate and estimate its reported probability optimistically leaks noise into the estimate. Use a frozen candidate list or nested simulation: outer draws for selection, fresh inner draws for evaluation. Log all candidates considered, not only the winner. If many strategies are searched, adjust the interpretation for the search (or use a held-out evaluation).

### Biased stopping and multiple comparisons

Stopping when a candidate crosses a target probability, or rerunning until a pleasing ranking appears, invalidates ordinary confidence intervals. Predetermine a fixed budget or use an anytime-valid confidence sequence; [Howard et al. (2021)](https://doi.org/10.1214/20-AOS1991) gives finite-sample confidence sequences, and sequential Monte Carlo testing methods explicitly address valid adaptive stopping ([Gandy, 2009](https://doi.org/10.1111/j.1467-9868.2008.00666.x)). Correct for the number of candidates/metrics inspected (family-wise or false-discovery control as appropriate), and preserve an audit trail of failed runs and interim looks.

### Integer, decimal, and ordering errors

Represent entrant counts, wins, ranks, and pot cents as integers. Avoid binary floating-point equality for probabilities and money; define a tolerance and a deterministic tie-break order. Test overflow, underflow, `NaN`/infinity, empty arrays, and decimal rounding at payout boundaries. Ensure sorting is stable and that parallel reduction order cannot change a winner at a threshold. A payout invariant should hold in integer cents exactly: paid cents plus rollover/reserve equals the declared pot (subject to an explicitly documented remainder rule).

### Irreproducible parallel execution

Worker scheduling must not determine which random numbers a candidate receives. Use counter-based RNG or deterministic stream IDs derived from `(root_seed, candidate_id, replicate_id, scenario_id)`, and deterministic reduction/order. Re-running with one worker and many workers should produce identical results (or a documented, bounded last-bit difference). Persist environment, code/model version, configuration, and seed manifest.

## Oracle examples and metamorphic/property tests

Build a tiny, independently hand-computable oracle before trusting realistic simulations:

* One entrant, one week, deterministic favorite: survival and payout are exactly 0 or 1; expected payout equals the declared pot.
* Two entrants, one game, both choose the same team: either both survive and split the pot, or both lose; no branch can produce a unique winner.
* Two entrants choose opposite teams with a 0.5 game: enumerate the four outcome/payout states and verify expected payout and survivor probabilities.
* A forced three-way tie must divide by three (or follow the documented remainder rule); zero winners must follow the explicit rollover policy.
* A deterministic seed with one candidate and one worker is a golden fixture. The same fixture with reordered candidates, batched draws, or different worker counts must preserve per-ID results.

Useful metamorphic properties include: (a) duplicating every entrant should leave the winner probability unchanged while scaling each tied payout appropriately; (b) permuting candidate IDs must permute outputs only; (c) setting all game probabilities to 0.5 and swapping team labels must preserve symmetric results; (d) increasing the number of independent replications should reduce Monte Carlo standard error approximately as (1/\sqrt n), not introduce systematic drift; (e) removing model-uncertainty components should not increase the corresponding variance absent a known covariance effect; (f) payout conservation and probabilities in [0,1] hold for every replicate.

Implement a second, deliberately simple evaluator (enumeration for toy cases, separate language/module for production fixtures). Differential-test it against the optimized implementation over thousands of generated small cases, including ties, duplicate picks, missing data, extreme probabilities, and all-eliminated paths.

## Diagnostics and convergence evidence

For each reported metric, retain (n), success count or weighted moments, estimate, standard error, interval method, and seed manifest. Plot estimates and confidence bands against cumulative draws on log-scaled x axes; include independent replicate trajectories and rank stability of the top candidates. Require that the interval width is below a predeclared decision tolerance and that additional batches do not change the selected candidate beyond a predeclared probability/rank margin. For rare events, use exact binomial/Clopper–Pearson intervals for crude counts and report “zero observed” rather than a false zero probability. Check batch means/autocorrelation when draws are generated by a stateful process.

Run stress scenarios: all teams equal; one team dominant; all picks identical; adversarially correlated injuries; extreme underdogs; no winners; every entrant ties; very large entrant counts; probability values at 0 and 1; and maximum supported season/week counts. These scenarios should be expected, not exceptional, and should never produce non-finite values or silently fall back to defaults.

## Release gates

Block release unless all of the following are true:

1. Estimand, tie/payout rules, dependence graph, uncertainty components, stopping rule, and multiple-comparison policy are versioned and reviewed.
2. Toy oracles, conservation/symmetry properties, differential tests, boundary tests, and one-vs-many-worker reproducibility tests pass.
3. Candidate selection is separated from final evaluation (fresh randomness or held-out draws), with a complete candidate/search log.
4. Convergence plots, confidence intervals/sequences, rare-event diagnostics, sensitivity/ablation results, and rank-stability evidence are attached to the run artifact.
5. Seed manifests and software/runtime versions reproduce the artifact; changing worker count or batch size cannot change decisions beyond documented tolerances.
6. Independent review signs off on payout arithmetic and at least one independently implemented simulation/evaluation path.

### References

* NIST, *Propagation of error considerations*: https://itl.nist.gov/div898/handbook/mpc/section5/mpc55.htm
* P. L'Ecuyer et al., *Random numbers for parallel computers* (2017): https://doi.org/10.1016/j.matcom.2016.05.005
* S. R. Howard et al., *Time-uniform, nonparametric, nonasymptotic confidence sequences* (2021): https://doi.org/10.1214/20-AOS1991
* P. Gandy, *Sequential implementation of Monte Carlo tests with uniformly bounded resampling risk* (2009): https://doi.org/10.1111/j.1467-9868.2008.00666.x
* JCGM, *Evaluation of measurement data—Supplement 1: propagation of distributions using a Monte Carlo method*: https://www.bipm.org/en/committees/jc/jcgm/publications
