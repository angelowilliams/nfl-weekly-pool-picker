# Monte Carlo design and computational reliability

Treat the picker as a stochastic computation, separating numerical Monte Carlo error from football-model and parameter uncertainty. Every reported probability or expected payout needs a named estimand, simulation standard error, and (when inputs are uncertain) a separate calibration/model uncertainty interval.

## Estimands and simulation unit

Let \(D\) be the fixed configuration: schedule, current picks, pool rules, tie policy, and versioned model. One **replicate** draws all random quantities for one complete pool outcome (games, opponents' picks, survivor states, ties and payout randomness). Let \(Y_i\) be its output.

* **Win probability:** \(\theta_W(D)=P_D(W=1)=E_D[W]\), where \(W\) indicates that the target wins.
* **Expected share:** \(\theta_S(D)=E_D[S]\), where \(S\) is the target's fraction of the prize pool (zero if unpaid). If the question is probability of receiving anything, use \(P_D(S>0)\) instead.
* **Payout EV:** \(\theta_P(D)=E_D[P]\), with currency units and gross versus net (entry fee deducted) stated.
* **Card/action comparison:** \(\Delta_{ab}=E[P(a)-P(b)]\), with analogous win/share contrasts.

The sampling unit is the full replicate, not an individual game. Reusing one simulated season across cards is valid for a paired contrast only when the common environment is intentionally held fixed and dependence is retained in the analysis.

## Monte Carlo error, nested simulation, and intervals

For independent replicates, \(\hat\theta=n^{-1}\sum_iY_i\), \(\widehat{\mathrm{SE}}_{\rm MC}=\sqrt{s_Y^2/n}\), and a large-sample interval is \(\hat\theta\pm t_{n-1,1-\alpha/2}\widehat{\mathrm{SE}}_{\rm MC}\). For indicators use Wilson or exact binomial intervals at small counts or near zero/one, rather than a symmetric normal interval. Payouts can be skewed: report quantiles and tail probabilities in addition to the mean.

If an outer draw \(X\) contains an inner simulation, use the law of total variance,
\[
\mathrm{Var}(Y)=\mathrm{Var}\{E(Y\mid X)\}+E\{\mathrm{Var}(Y\mid X)\}.
\]
Allocate inner versus outer effort after measuring both components. If an inner estimate enters a nonlinear winner/payout rule, check finite-inner-sample bias by increasing inner size, analytically integrating where possible, or using an unbiased randomized construction. For dependent sequential outputs, use independent full-season replications or a long-run variance estimate from valid batches; do not count games/time points as independent. Batch-means intervals require approximate independent, approximately normal batch means ([Chen and Kelton, 2007](https://doi.org/10.1177/0037549707086039); [Steiger and Fahle, 2002](https://doi.org/10.1287/mnsc.48.12.1569.438)).

State conditioning explicitly. “Given current-week outcomes” and unconditional season estimates are different estimands; preserve conditioning inputs in the run manifest.

## Rare events and variance reduction

Rare wins can produce zero successes and unstable relative error. Use boundary-valid binomial intervals, increase \(n\) to a predeclared absolute-precision target, or use variance reduction. Under importance sampling with proposal \(Q\), weight each output by \(L=dP/dQ\): \(\hat\theta=n^{-1}\sum_iL_iY_i\). Verify support, likelihood ratios, effective sample size, and weight concentration; a poor proposal can increase variance or yield unstable/infinite variance. See [Juneja and Shahabuddin (2006)](https://doi.org/10.1016/S0927-0507(06)13011-X) and [Rubinstein (1997)](https://doi.org/10.1016/S0377-2217(96)00385-2). Validate IS against crude MC on a tractable case.

Randomized quasi-Monte Carlo (RQMC) is plausible for moderate input dimension and a sufficiently smooth mapping. Independent scrambles/replications provide variance estimates; deterministic low-discrepancy output alone does not. Discontinuous winner/tie indicators and high-dimensional adaptive behavior may eliminate gains, so benchmark RQMC against ordinary seeded MC ([Owen, 2005](https://doi.org/10.1073/pnas.0409596102)).

## Paired cards, selection, and multiple comparisons

For replicate \(i\), evaluate \(a,b\) on the same simulated world and record \(D_i=Y_i(a)-Y_i(b)\). Then \(\hat\Delta=n^{-1}\sum_iD_i\), with \(\widehat{\mathrm{SE}}=s_D/\sqrt n\). Pairing reduces variance when outcomes are positively correlated:
\[
\mathrm{Var}(Y_a-Y_b)=\mathrm{Var}(Y_a)+\mathrm{Var}(Y_b)-2\mathrm{Cov}(Y_a,Y_b).
\]
Use common stream mappings for exogenous randomness and distinct card-specific streams unless shared randomness is the intervention. Check stream consumption alignment; “same seed” alone does not guarantee common random numbers. See [Yang and Nelson (1991)](https://doi.org/10.1287/opre.39.4.583).

For many cards, predeclare the comparison family and use simultaneous max-\(t\), Tukey, or replicate-level bootstrap intervals, or control false discovery. Choosing the best observed card creates optimizer's bias: \(\max_a\hat\theta_a\) is optimistic. Use independent-seed confirmation, nested selection/evaluation, or a ranking-and-selection procedure; do not report search-sample EV as unbiased selected-card EV.

## Sequential stopping and input uncertainty

Predeclare confidence level, absolute half-width \(h\), minimum replicate/batch count, and checkpoints. Stop only when the interval half-width is at most \(h\) and variance estimates are stable. Repeated unadjusted peeking can undercover; use alpha spending/confidence sequences or an independent final confirmation run. Fixed-width stopping is established for simulation averages ([Flegal et al., 2008](https://arxiv.org/abs/math/0601446)). Relative error is unsafe when the true value may be near zero.

MC error holds model parameters \(\phi\) fixed. Separate (1) numerical uncertainty at \(\hat\phi\), summarized by MCSE/CI, from (2) input/model uncertainty over posterior or bootstrap parameter draws, calibration windows, and structural alternatives. Propagate both with outer draws of \(\phi\) and conditional simulation, reporting a variance decomposition or clearly labeled predictive/robust interval. Validate calibration out of sample with log loss/Brier scores, reliability diagrams, and week/season stratification; do not tune and evaluate on the same outcomes.

## Reproducibility, verification, and validation

Record code/data/model versions, rules and conditioning set, parameter snapshot, RNG algorithm, master seed, independent stream allocation, replicate count, variance-reduction method, stopping rule, interval method, and runtime versions. Save replicate-level sufficient statistics (or hashes/outcomes where feasible). Parallel streams must be deterministic and splittable; changing worker count should not silently change assignments.

Test payout conservation, shares summing to one among winners, probabilities in \([0,1]\), obvious monotonicity, symmetry under relabeling equivalent teams/entries, and edge cases (one entrant, no eligible winners, ties, zero prize). Use metamorphic tests and toy cases with analytic probabilities/EV. Compare crude MC with any IS/RQMC method on a tractable instance. Independent reruns and seed changes verify computation, not the truth of the football model.

### Minimum reporting template

Report estimand and conditioning; estimate, replicates, MCSE and interval method; share/payout definitions; card-selection leakage controls; CRN/RQMC/IS/nesting; stopping and multiplicity controls; and a separate parameter/model uncertainty statement. A large simulation count cannot repair an ambiguous estimand or biased selection.
