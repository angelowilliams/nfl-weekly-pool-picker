# Monte Carlo Design and Computational Reliability

## Decision contract

The simulator is a statistical instrument for comparing complete pick cards, not a device for finding the most likely winners game by game.  Its unit of simulation is one **complete pool world**: the week (or, later, season) game results, every opponent card, the final-game score/tiebreak outcome, and the payout under the actual rules.  A card is evaluated deterministically in that world.  This avoids the central error of treating games, entrants, or candidate evaluations as independent observations.

Define and version the following quantities before running anything, conditional on a named information set (for example, market lines and submitted picks available at the weekly deadline):

* Gross expected payout, \(\mu_c=E[P_c]\), in cents; and net EV only if the relevant entry fee is explicitly deducted.
* Probability of any payout, \(P(P_c>0)\), probability of sole weekly win, and probability of a tied/shared win.  They are distinct quantities.
* Expected points and, where season play is in scope, expected season payout and total payout.  These are diagnostics, not substitutes for payout EV.
* The decision estimand against a baseline \(b\): \(\Delta_{c,b}=E[P_c-P_b]\).  This is the primary statistic for choosing a card.

The payout definition must say whether ties use the final-score guess, split the prize, or roll over; how an unresolved tie and rounding cents work; whether a weekly and season prize both apply; and how a zero-winner week is handled.  Never equate “win probability” with EV.  A shared payout, a tiebreak loss, and a whole prize have different cash consequences.

## Practical MVP: one-week pool simulation

Start with the weekly prize, one user entry, a fixed number of opponents, fixed current market probabilities, and the real scoring/tiebreak/payout rules.  Add season-state dynamics only after the weekly engine has passed its tests.  One scenario should be produced as follows:

1. Freeze the input snapshot: schedule, market-probability calibration, pool-rule version, candidate list, and an opponent-behaviour configuration.
2. Draw any shared model state once for the scenario (for example, a calibration/strength draw or an explicit week-level regime), then draw all game outcomes conditional on it.
3. Draw each opponent's latent archetype and card conditional on the same scenario.  An MVP opponent model can use archetype-specific categorical team choices plus an adjustable common-popularity shock.  This captures crowd overlap without claiming that an unvalidated, elaborate behavioural model is known.
4. Generate the actual final-game score and opponents' score guesses if the rules need them; compute points, apply the tiebreak exactly, then allocate payout in integer cents.
5. Score every candidate card against this *unchanged* scenario and retain payout, points, winner/tie indicators, and candidate-minus-baseline payout.

Keep scenario generation separate from scoring: `evaluate(card, scenario)` must consume no randomness.  This permits a compact, replayable scenario bank (or deterministic regeneration by scenario ID) and makes comparisons fair.

The base game model should use calibrated marginal win probabilities.  Independence across games is an acceptable **baseline**, not a hidden assertion of truth.  Add a small number of explicit shared factors only when they are meaningful and can be stress-tested; do not manufacture correlation by reusing uniforms.  Opponent-pick concentration is more likely to materially affect a rank-prize contest than a sophisticated game copula, so expose low/central/high crowd-correlation scenarios before attempting fine-grained dependence estimation.  Separate named uncertainty sources—game/score randomness, opponent-submission randomness, parameter/calibration uncertainty, and structural model alternatives—and do not perturb the same uncertainty twice.  This follows standard uncertainty-propagation practice of accounting for covariance and avoiding duplicated components ([NIST propagation-of-error guidance](https://itl.nist.gov/div898/handbook/mpc/section5/mpc55.htm)).

For the first release, report conditional results under fixed inputs plus a sensitivity grid over the assumptions most likely to change the selected card: market calibration, opponent popularity/concentration, and tiebreak/score model.  Once input models are fit from sufficient historical data, use outer parameter/posterior or bootstrap draws and inner pool worlds.  Report between-input and within-scenario variation separately, rather than presenting a single unexplained interval.  Use the law of total variance to budget effort:

\[
\operatorname{Var}(P)=\operatorname{Var}\{E(P\mid\phi)\}+E\{\operatorname{Var}(P\mid\phi)\},
\]

where \(\phi\) is the input-parameter state.  A coarse sensitivity grid is preferable to a pseudo-precise posterior while data and validation are immature.

## Compare cards with paired worlds

All candidates must see the identical games, opponents, score outcome, and shared parameter state for a scenario.  For scenario \(r\), retain \(D_{r,c}=P_{r,c}-P_{r,b}\); estimate \(\widehat\Delta_{c,b}=\bar D_c\) and its MCSE as \(s_{D_c}/\sqrt R\) for independent scenarios.  Common random numbers make nearby cards strongly paired and usually reduce variance; the relevant evidence is the variance of the difference, not two separately simulated EV intervals.  This is the appropriate design for multiple simulated alternatives ([Yang and Nelson, 1991](https://doi.org/10.1287/opre.39.4.583)).

Do not independently simulate each candidate, re-seed inside the candidate loop, or let candidate ordering consume the shared RNG.  Conversely, shared random numbers are a variance-reduction device, not proof that the candidate and crowd are behaviourally correlated.

Search itself creates winner's curse.  Predeclare candidate generation and an indifference zone in cash terms (for example, a small fraction of the entry fee).  Use a pilot to eliminate clearly inferior cards, freeze the shortlist, and estimate its final differences on fresh scenario IDs.  If many cards remain, use simultaneous/replicate-bootstrap intervals or make the final confirmation run the sole basis for the reported selected-card EV.  Log the full candidate/search set and interim looks.  A card whose interval overlaps the indifference zone is a practical tie, not a forced recommendation.

## Precision, stopping, and rare events

For any scenario-level metric \(Y\), report \(\hat\theta=\bar Y\), MCSE \(s_Y/\sqrt R\), the interval method, number of scenarios, and the success count for binary events.  Use Wilson or exact binomial intervals for rare win indicators rather than a symmetric normal interval.  Payouts are skewed, so add payout quantiles and tail/zero-payout probabilities.

Run a modest pilot (roughly 2,000–10,000 paired scenarios) only to exercise rules, measure variance, and screen obvious losers.  Then add independent deterministic batches until the predeclared final criterion is met: a 95% paired-EV half-width below a decision-relevant cash tolerance and stable top-card/rank results across batches and input scenarios.  A sensible initial tolerance is materially smaller than both the entry fee and the indifference zone; it should not be a universal percentage.  Set a minimum and maximum budget.  At the cap, an unresolved comparison remains unresolved.

Repeatedly stopping when an attractive estimate appears invalidates ordinary fixed-time intervals.  Prefer a fixed final confirmation budget; if adaptive stopping is essential, predeclare an alpha-spending/confidence-sequence procedure and preserve every interim result.  Time-uniform confidence sequences are specifically designed for repeated looks ([Howard et al., 2021](https://doi.org/10.1214/20-AOS1991)).  Four times as many ordinary Monte Carlo scenarios only halves MCSE, so buy precision where it changes a decision rather than by default.

Rare-event importance sampling, control variates, stratification, and randomized quasi-Monte Carlo are not MVP requirements.  They may be added only after crude paired Monte Carlo is validated on a tractable case.  Importance sampling requires known likelihood ratios, support checks, effective sample size and weight-concentration diagnostics, and an unweighted audit comparison; unstable weights can make a superficially large run less reliable ([Rubinstein and Kroese, *Simulation and the Monte Carlo Method*](https://onlinelibrary.wiley.com/doi/book/10.1002/9780470043578)).  Randomized QMC requires independent scrambles for error estimates and may offer little with discontinuous rank/tiebreak payoffs ([Owen, 2005](https://doi.org/10.1073/pnas.0409596102)).

## Exact and hybrid opportunities

With 14–16 binary games, there are only \(2^{14}\) to \(2^{16}\) outcome vectors.  When game outcomes are independent and the probabilities are fixed, exact enumeration of those vectors is cheap and removes Monte Carlo error from the game-result layer.  It is especially valuable as a regression oracle for the scoring engine.

Full exact evaluation is normally infeasible because the opponent-card population, parameter state, score guesses, and payout ties multiply the state space.  The useful compromise is hybrid simulation: enumerate game vectors conditionally on a small discrete latent state, while simulating opponent latent types/cards, parameter uncertainty, and continuous score/tiebreak quantities.  Dynamic programming over a simple additive score distribution can also be an oracle, but should not replace direct simulation until it faithfully represents rank and ties.  Do not introduce a complex hybrid merely because it is clever; use it when profiling shows game-outcome sampling is material or when it substantially strengthens validation.

## Reproducibility and computational design

Use a specified modern generator, root seed, generator/library version, and deterministic logical stream map.  Stream identity should derive from stable fields such as `(root_seed, model_version, week, scenario_id, purpose)`, not from candidate order, worker arrival, or global process state.  Keep named independent streams for games, opponent behaviour, score/tiebreak, and parameter draws.  Counter-based generators are a good option for index-addressable parallel replay; Random123 describes why these generators are well suited to parallel streams ([Salmon et al., 2011](https://doi.org/10.1145/2063384.2063405)).

Process fixed scenario chunks in any worker but reduce them in a deterministic order.  One-worker and many-worker runs must yield identical per-scenario outputs, or only a documented last-bit difference that cannot change a decision.  Use integer representations for scores, counts, ranks, and currency cents; specify stable sort and residual-tie policy.  Payout conservation must hold exactly, including its documented remainder/rollover rule.

Every result needs a manifest containing: code commit and locked runtime; input hashes and market timestamp; model, dependence, rule, and conditioning versions; candidate IDs/order; root seed, generator and stream map; parameter-draw IDs; scenario IDs/batches; requested/completed counts; stopping and interval methods; variance-reduction method; worker/chunk configuration; and warnings/errors.  Save batch summaries and checksums atomically, plus a small sample of complete scenario traces.  This allows replay, restart without double counting, and a meaningful audit weeks later.

For a roughly 155-entry weekly pool, begin with a serial reference evaluator, vectorized/chunked CPU batches, and bounded memory.  Profile end-to-end time and confidence-width reduction before adding multiprocessing; accelerate only after the reference result is reproduced within tolerance.  GPU, cloud, RQMC, control variates, and rare-event methods are escalation tools, not substitutes for correct rules or a credible crowd model.

## Verification, validation, and release gate

Build the rule engine before optimization and test it at three levels.

1. **Hand oracles and exact checks.**  Enumerate one-game and tiny-pool cases: one entrant; two identical picks; two opposing 50/50 picks; forced three-way tie; zero winners; zero and deterministic probabilities.  Check expected payout, win/share probability, and all rounding.  Differential-test an optimized evaluator against a simple enumerative/reference implementation on many small generated cases.
2. **Invariants and metamorphic tests.**  In every scenario, each game has one result, each legal card has one pick per game, scores are bounded integers, probabilities lie in \([0,1]\), and payout cents conserve the purse.  Reordering candidate or entrant IDs can only reorder output IDs; cloning a candidate yields exactly zero paired difference; swapping symmetric team labels preserves outputs; a 100% game probability yields a deterministic result; and replacing a pick with the realised winner cannot reduce that card's points in that scenario.
3. **Distributional validation.**  On synthetic data with known parameters, recover the intended game frequencies, opponent pick shares/concentration, tie rates, and known EV ordering with appropriate interval coverage.  On historical backtests, freeze information at the actual weekly deadline and assess market/opponent calibration out of sample; never tune on realised outcomes or post-deadline picks.  Run stress cases—identical crowd cards, extreme underdogs, all ties, no winner, all probabilities 0/1, and maximum supported pool/week sizes—without non-finite values or silent defaults.

Release a recommendation only when the versioned estimand/rules/dependence assumptions have been reviewed; oracle, invariant, differential, boundary, and one-versus-many-worker tests pass; candidate selection and final evaluation use disjoint scenario IDs; convergence/MCSE, sensitivity and rank-stability evidence are attached; and the complete manifest reproduces the artifact.  The decision record should state the selected card (or explicit tie), baseline, expected gross/net payout and quantiles, probabilities of any/sole/shared payout, paired interval, scenario counts and stop reason, input-sensitivity range, validation status, and the assumption most likely to change the choice.  If its incremental EV is not distinguishable from zero or the indifference zone, the correct output is uncertainty—not a claim of an edge.
