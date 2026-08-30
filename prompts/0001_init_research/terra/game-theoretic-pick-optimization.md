# Game-Theoretic Pick Optimization

## Recommendation

Optimize a complete weekly card for **expected net weekly prize**, conditional on a calibrated distribution of game outcomes and of the other entries' cards. Do not optimize expected correct picks, raw uniqueness, or a per-game contrarian score. Those are useful diagnostics and baselines, but none is the contest objective when the weekly prize goes to the highest score and a final-game score estimate resolves score ties.

This is a Bayesian decision problem under model uncertainty, not a claim that one season of picks identifies a Nash equilibrium. The MVP should be a transparent, rule-exact simulator with exhaustive card evaluation, conservative field modeling, paired simulation comparisons, and a default no-edge outcome: submit the market-favorite card when a differentiated card cannot demonstrate a robust advantage.

Survivor-pool methods and full-season dynamic programming are not MVP objectives for this pool: every game is picked each week and the stated weekly prize is score-based. They become relevant only if a future feature explicitly trades weekly prize EV against the separate season-long contest; that tradeoff must be declared as a separate utility, not smuggled into the weekly optimizer. NFL survivor-pool research supports receding-horizon planning under team-use constraints, but it does not establish the objective for a weekly pick'em contest ([Bergman & Imbrogno, *Surviving a National Football League Survivor Pool*](https://pubsonline.informs.org/doi/10.1287/opre.2017.1633)).

## Exact contest objective

Let games be \(g=1,\ldots,G\). A card \(a\) selects one team in each game, \(Y\) is the vector of game outcomes, and

\[
S(a,Y)=\sum_{g=1}^{G}\mathbf1\{a_g\text{ wins game }g\}.
\]

For a simulated world \(\omega=(Y,A_{1:N},T)\), \(A_{1:N}\) are the **other** entries' cards and \(T\) is the final-game total (or whatever random quantity the rules use for the tiebreak). Apply the published rules literally to obtain the entry's gross payout \(P(a,\omega)\): rank all cards by score; among cards tied at the relevant payout boundary, rank their tiebreak guesses by distance from \(T\); split only any remaining exact tiebreak. The weekly decision criterion is

\[
V(a)=\mathbb E[P(a,\omega)]-c,
\]

where \(c\) is the entry fee attributable to the weekly decision (zero if already sunk). For a first-place prize \(W\) that is simply split among score-tied leaders, this reduces to

\[
P(a,\omega)=
  \begin{cases}
  W/K(a,\omega), & S(a,Y)=\max\{S(a,Y),S(A_1,Y),\ldots,S(A_N,Y)\},\\
  0, & \text{otherwise},
  \end{cases}
\]

where \(K\) includes our entry and every co-leader. This formula must be replaced—not approximated—when the final-score guess breaks a score tie. Simulate a candidate tiebreak guess jointly with the card and choose it by the same expected-payout criterion; a frequent score tie makes it consequential.

If weekly and season prizes are intentionally optimized together, precommit to an explicit utility such as \(V_{week}(a)+\lambda V_{season}(a)\), or present a Pareto frontier. Do not call a risk penalty, a season objective, or probability of any payout “EV.”

## Why popularity matters, and what it does *not* imply

Expected points is maximized by picking the higher win-probability side of each game. It ignores whether correct picks are duplicated; weekly prize EV does not. The value of a flip is its paired, card-level counterfactual:

\[
\Delta_g(a)=V(a\text{ with the other side in }g)-V(a).
\]

It reflects accuracy, the score distribution of the whole field conditional on that game result, ties, the tiebreak, and the other picks on the card. A simple \(p(1-q)\), \(p/q\), “fade ownership above X%,” or “one upset per week” rule is therefore rejected as an optimizer. It can be a diagnostic or a candidate generator only.

Here \(p_g\) is the calibrated probability that a selected side wins and \(q_g\) is its projected ownership. In the highly restrictive one-game, independent-entry, equal-share approximation, a side chosen by \(M\sim\mathrm{Binomial}(N,q)\) opponents has conditional sharing factor

\[
\mathbb E[(1+M)^{-1}]
=\frac{1-(1-q)^{N+1}}{(N+1)q}.
\]

This explains why a genuinely over-owned favorite can be worth fading, but it is only a sanity check: actual cards create score-based, joint dependence and entrants often copy common information. Popularity may also be correct information about win probability. Report overlap, card duplication probability, ownership entropy, expected split size, unique-first probability, and rank distribution as explanations—not as standalone objectives.

## World model

Use timestamped, de-vigged market win probabilities as a strong prior, then calibrate them on time-ordered data. Record the odds source, timestamp, and vig-removal method. Assess outcome probabilities with log loss/Brier score and reliability plots; proper scoring rules are specifically designed to reward truthful probabilistic forecasts ([Gneiting & Raftery, *Strictly Proper Scoring Rules*](https://doi.org/10.1198/016214506000001437)). Never use closing lines or post-lock information in a historical decision.

Model outcomes and the field separately.

- **Outcome model.** Begin with calibrated marginal game probabilities. Conditional independence is an acceptable MVP assumption only if it is labelled as such. In sensitivity analysis, perturb probabilities jointly with plausible common-news, quarterback, weather, or model-error factors; covariance affects high-score tails and tie rates. Do not estimate an elaborate copula from one season and present it as known.
- **Field model.** The minimum model draws each opponent card from estimated per-game ownership. The useful next step is a partially pooled mixture of behavioral archetypes (for example market-following, favorite-biased, contrarian, and noisy) with participant history when available. It should preserve cross-game/card correlation caused by copying and common information. Calibrate held-out pick frequencies, card overlap, duplicate-card rate, and field score distribution. Model \(N-1\) opponents when our entry is already in the pool.
- **Uncertainty.** Treat \(p\), ownership \(q\), archetype weights, field size, correlation strength, and tie-rule interpretation as posterior draws or predeclared stress scenarios, not fixed decimals. Include low/base/high ownership concentration and a copy-the-chalk field. A recommendation that changes across plausible slices is fragile.

Observed picks are strategic actions rather than clean probability reports: competitive incentives can induce extreme or strategically distorted forecasts ([Witkowski et al., *Incentive-Compatible Forecasting Competitions*](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.4410)). That supports conservative behavioral modeling; it does not justify attempting to solve a full equilibrium.

## MVP search and simulation

For a 14–16 game slate there are \(2^G\) cards (16,384–65,536). Exhaustive enumeration is the MVP default: it is small enough to be auditable and avoids optimizer-path dependence. Generate every legal card, then score it against common simulated worlds. If compute later requires screening, retain the favourite card and all cards in a declared likelihood/Hamming-radius band, log the excluded set, and periodically compare with full enumeration. Never use an unvalidated probability screen as if it proves the global optimum.

For each replication \(r\), draw one complete world \(\omega_r\)—outcomes, final-game total, and all opponent cards—then calculate every candidate's exact payout in that same world. Common random numbers make differences versus the favourite card paired and usually reduce comparison variance; their effectiveness depends on how the simulations are synchronized, so preserve deterministic RNG consumption and candidate-independent world generation ([Glasserman & Yao, *Some Guidelines and Guarantees for Common Random Numbers*](https://doi.org/10.1287/mnsc.38.6.884)).

Use a three-stage procedure.

1. **Pilot:** evaluate all cards on common worlds and retain a small, predeclared set containing the baseline and contenders. Store per-world payouts and paired deltas, not only means.
2. **Selection:** add common worlds to close contenders, estimate \(\widehat{V}(a)-\widehat{V}(a_0)\) and its paired interval, and use a predeclared, conservative shrinkage/robust score. Sample-average approximation is an appropriate framework for such stochastic discrete optimization, but finite scenario sets still require validation ([Kleywegt, Shapiro & Homem-de-Mello, *The Sample Average Approximation Method for Stochastic Discrete Optimization*](https://epubs.siam.org/doi/10.1137/S1052623499363220)).
3. **Confirmation:** freeze the selected card and evaluate it, the baseline, and retained rivals on fresh independent world batches. Use these batches for reported selection-adjusted uncertainty; do not report the optimization worlds as independent confirmation.

The search maximum is biased upward because thousands of noisy estimates were compared—the optimizer's curse. Limit search breadth, apply a fixed shrinkage rule toward the baseline, retain an equivalence set for economically indistinguishable cards, and report the number of candidates searched; Bayesian adjustment is a principled response to this selection bias ([Smith & Winkler, *The Optimizer’s Curse*](https://doi.org/10.1287/mnsc.1050.0451)). Ranking-and-selection methods exist precisely because simultaneous simulation comparisons raise probability-of-wrong-selection concerns ([Swisher, Jacobson & Yücesan, *Discrete-Event Simulation Optimization*](https://doi.org/10.1145/858481.858484)). More simulation reduces Monte Carlo error but not field-model or probability-model error.

For multiple user entries, optimize the **set** of cards on the same worlds. The gross payout of a portfolio is the sum of shares actually received by its entries, minus all fees. Score overlap alone is insufficient: diversify by incremental payout or unique-winning-world coverage, cap exposure to low-confidence assumptions, and evaluate within-portfolio ties. Greedy marginal addition is a baseline; local swaps over a candidate-card pool are the scalable next step.

## Decision rule, robustness, and no-edge gate

Primary ranking is posterior/stress-average net prize EV. To prevent a weakly estimated contrarian bet from winning on one favorable assumption, select an alternative only when all predeclared gates clear:

1. its paired, independent-confirmation lower interval (or lower posterior quantile) for \(V(a)-V(a_0)\) exceeds a practical monetary margin;
2. its advantage persists across the declared probability, ownership, dependence, field-size, and tie-rule stress slices;
3. its probability/rank/tie explanation shows a plausible mechanism rather than a simulation artefact; and
4. it has passed the same locked, rolling-origin backtest protocol as the baseline.

Otherwise return \(a_0\), the all-market-favorite card, with “no robust weekly-prize edge.” This is a product feature, not an error condition. A lower-tail criterion or an EV-with-downside constraint may be offered as a user-selected risk preference, but its parameter must be chosen before seeing the week and reported separately from expected value.

## Baselines, validation, and explanation

Every run and backtest should compare the selected card against:

- all market-favorite / maximum-expected-points card;
- a field-sampled card and random legal cards;
- a simple, predeclared popularity-aware heuristic, explicitly labelled as a heuristic; and
- the pilot-selected optimizer evaluated on fresh worlds.

Use rolling, decision-time holdouts: freeze model form and tuning before each held-out week, use only lines and pool information available by the submission deadline, and aggregate uncertainty by week/season rather than treating individual games as independent backtest observations. Report net prize EV and its interval, probability of any payout, outright-first and tied-first probabilities, expected rank, score distribution, expected split size, tiebreak-win probability conditional on a score tie, calibration, and incremental results versus the favourite baseline. Adopt complexity only if its advantage survives this protocol.

For each recommendation, produce an audit record containing rules, prize and fee assumptions, input/model versions and timestamps, candidate-generation policy, RNG seeds/world hashes, scenario counts, field assumptions, stress grid, selection/confirmation separation, and gate result. Explain the card with its selected-side win probabilities and ownership intervals, expected score/rank/tie outcomes, and paired single-game flip deltas. State uncertainty plainly: this estimates a relative edge under declared assumptions; it does not prove positive EV in a zero-sum pool after fees.

## Delivery order

1. Implement and test the exact weekly scoring, first-place, tie, final-score-tiebreak, split, and fee engine.
2. Add calibrated market probabilities, an intentionally simple field model, full-card enumeration, common-world simulation, baseline comparison, and immutable run records.
3. Add independent confirmation batches, ownership/outcome sensitivity, no-edge gates, and decision explanations.
4. Only after rolling validation supports value, add hierarchical/correlated field models, outcome-factor scenarios, multi-entry portfolio search, and an explicit weekly-versus-season utility.

This ordering targets the only defensible source of advantage: better-calibrated assessment of both outcomes and what the field will do, converted through the pool's exact payout rules. It rejects false precision, forced differentiation, and proxy objectives that can look sophisticated while lowering prize EV.
