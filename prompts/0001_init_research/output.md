# NFL Weekly Pool Picker: Foundational Decision Report

## Executive verdict

The core thesis is **plausible but unproven**. A weekly-prize specialist can, in principle, gain expected value (EV) when the field over-concentrates on high-win-probability teams because entrants also care about season points. In a rank-order contest, a slightly less likely pick can be valuable when it wins in worlds where many competing cards fail. That is a real contest-mechanics effect. It does **not** imply that underdogs, uniqueness, or clustering are intrinsically profitable.

The defensible project is therefore a **payout-aware decision system**, not a better NFL winner classifier. Its advantage, if any, must come from combining good market-derived outcome probabilities with better-than-baseline forecasts of the field and exact prize/tiebreak rules. The correct default when that advantage is weak or fragile is the market-favorite card.

Nothing currently establishes plus EV. The stated 155 entries and weekly payout of `7x` are provisional inputs; `x`, the season-prize vector, and key rules are unspecified. One historical season provides only about 18 weekly decisions and cannot by itself establish a stable plus-EV strategy. The season can support data auditing, model development, and an exploratory chronological replay; a locked prospective shadow period or additional untouched seasons are required for a credible profit claim.

The thesis is falsified for practical purposes if a point-in-time opponent model cannot improve held-out pick probabilities over a simple market/population baseline; if payout-aware cards do not produce a robust positive paired EV increment over the market-only policy; if modest changes in ownership, market probabilities, correlation, or tie rules reverse the choice; if gains are driven by one week or one searched specification; or if the weekly gain is offset by season-prize loss under the owner’s actual objective. A positive retrospective average alone is not sufficient.

## What is known, inferred, assumed, and unknown

| Status | Current statement | Consequence |
|---|---|---|
| Known from the brief | Each correct winner pick is worth one point; a weekly high scorer receives a prize; the pool also has a season contest; a final-game score guess breaks at least some weekly score ties; last season’s picks are available. | The decision must model rank, ties, and both payoff horizons—not merely accuracy. |
| Provisional | Roughly 155 entries and a weekly award described as `7x`. | Use these only as configurable scenarios until verified. Do not hard-code them as facts. |
| Inferred hypothesis | Some entrants may sacrifice weekly differentiation to preserve season points, creating exploitable ownership concentration. | Test via point-in-time choice prediction and paired payout simulation; do not presume it. |
| Explicit MVP assumptions | One user entry; fixed active field; market-based game probabilities; game independence conditional on inputs; simple partially pooled opponent choices; manual submission. | Each assumption must be exposed, stress-tested, and replaced only when richer models show held-out value. |
| Unknown and blocking for financial EV | The value of `x`; whether `7x` is gross, net, fixed, or shared; full season payouts; entry/eligibility rules; exact score-distance rule; residual ties; NFL ties; missing/late picks; postponements; deadlines and revisions; whether opponent picks are visible before lock. | Until resolved, results are conditional utility or model-implied payout—not realized economic EV. |

As an accounting check only: an NFL regular season has 18 weeks and each team plays 17 games ([NFL Football Operations](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule)). If a fixed `7x` is awarded in all 18 weeks, weekly awards total `126x`; with 155 entries that would leave at most `29x` before costs for season prizes. Any different ledger means at least one premise has another interpretation.

## Objective and payoff contract

Let weekly card (a_w) include one team per game and a tiebreak guess. Let (Y) contain game outcomes and final-game scores, (O) opponents’ submissions, (B_w) the verified weekly purse, (b_r) the verified season payout for final rank (r), (x) the entry fee, and (C) data/software/time/operational costs. Under the actual rules, define weekly payout (W_w(a_w,Y,O)) and season payout (V(a_{1:W},Y,O)). Full-season net cash is

\[
X(a_{1:W})=\sum_w W_w(a_w,Y,O)+V(a_{1:W},Y,O)-x-C,
\]

and the risk-neutral objective is

\[
a^*=\arg\max_a E[X(a)].
\]

For an already-paid entry, `x` is sunk for the weekly card decision and must not be subtracted again each week. It belongs in the ex-ante entry decision and total season accounting.

Weekly scoring must be literal: calculate correct-pick points; identify the top-score set; apply the confirmed final-score distance; then apply the residual split/rollover/random rule. If (K_w) entrants remain prize-eligible under a split rule,

\[
W_w=B_w\frac{\mathbf 1\{\text{our entry remains eligible}\}}{K_w}.
\]

Thus `purse × probability of tying for first` is generally wrong; the relevant target is expected **award share**. Report gross payout, net payout, probability of any/sole/shared prize, payout quantiles, and expected points separately.

There are two valid operating modes:

1. **Weekly-specialist research mode:** maximize (E[W_w]), explicitly ignoring season opportunity cost to measure whether the hypothesized weekly edge exists.
2. **Economic decision mode:** jointly value weekly and season payouts, preferably through the exact full-season cash function. If the owner values non-cash goals, use a declared utility or present the weekly/season Pareto frontier; do not hide an arbitrary weight inside “EV.”

The research mode identifies the mechanism; the economic mode decides what to submit.

## Recommended system design

The end-to-end flow should be a set of small, versioned components with immutable inputs and pure decision logic:

```text
rules + deadlines ─┐
raw pick history ──┼─> canonical point-in-time snapshots ─> opponent model ─┐
schedule/results ──┤                                                        ├─> world generator
timestamped odds ──┘─> no-vig market consensus ─> outcome/score models ────┘
                                                                            │
candidate weekly cards + tiebreak guesses ─> exact scorer/payout engine <───┘
                                             │
                              pilot search ─> frozen shortlist
                                             │
                              fresh confirmation worlds
                                             │
                            robust card or market fallback
                                             │
                         timestamped report ─> human approval/submission
```

Suggested interfaces—not implementation—are:

```text
RulesConfig.validate() -> verified rules or blocking errors
SnapshotBuilder.build(as_of) -> immutable Snapshot
MarketModel.predict(snapshot) -> GameProbabilitySet + quality/uncertainty
OpponentModel.predict(snapshot, active_field) -> PickDistribution
ScoreModel.predict(final_game, snapshot) -> discrete P(home_score, away_score)
WorldGenerator.sample(inputs, scenario_id) -> World
Scorer.evaluate(card, tiebreak, world, rules) -> points, ranks, payout
Optimizer.select(candidates, scenario_bank, baseline) -> shortlist
Validator.confirm(shortlist, fresh_scenarios) -> DecisionEvidence
Reporter.render(snapshot, evidence, manifest) -> CardDecision
```

`Scorer.evaluate` must consume no randomness. One simulated world contains shared outcomes, every opponent card, opponent tiebreak guesses, the final-game score, and parameter/common shocks. Every candidate must be scored against the same world.

### 1. Rules and minimum trustworthy data

Before modeling, create a versioned rule contract and a minimum trustworthy dataset. Preserve raw artifacts byte-for-byte with source, retrieval time, hashes, parser version, and permissions. Canonical records should distinguish pool week from NFL week and use stable IDs for entrant, team, game, and source. Key grains are entrant–game–revision (`pick_event`), entrant–game–cutoff (`pick_snapshot`), game–book–quote-time (`market_snapshot`), entrant–week (`tiebreak_guess` and outcome), and versioned game outcome.

Every usable value needs event time, source availability time, and decision `as_of`. It is eligible only if `available_at <= as_of`. Closing lines, outcomes, future picks, end-of-week ranks, and transforms fit on future rows are prohibited. Historical timestamps that cannot be recovered should be labeled approximate and excluded from the primary point-in-time claim. The final workbook is a source, not proof that each value was knowable before lock.

Reconcile games one-to-one against an authoritative schedule and quarantine ambiguity. NFL schedules can change through flex procedures, so workbook position or “week + home team” is not a safe identity key ([NFL flexible scheduling procedures](https://www.nfl.com/international/ways-to-watch/flexible-scheduling-procedures)). Missing, late, invalid, not-entered, and parser-failed picks are distinct states; none is a team choice. Pseudonymize entrants and keep identity mappings separate and access-controlled. De-identification reduces but does not eliminate re-identification risk ([NISTIR 8053](https://www.nist.gov/publications/de-identification-personal-information)).

### 2. Market probability policy

Use a time-aligned, multi-book, de-vigged moneyline consensus at the actual pool lock as the MVP outcome forecast. For American odds (a), margin-inclusive probability is

\[
q(a)=\begin{cases}100/(a+100),&a>0\\|a|/(|a|+100),&a<0.\end{cases}
\]

For a complete two-sided quote from book (b), use transparent proportional de-vigging:

\[
p_{H,b}=\frac{q_{H,b}}{q_{H,b}+q_{A,b}},\qquad p_{A,b}=1-p_{H,b}.
\]

De-vig within each book before aggregation. Group common-feed/ownership books so copied quotes do not masquerade as independent evidence, then use the median cluster probability within a predeclared contemporaneous window. Retain quote age, overround, source count, dispersion, rejected records, and quality flags. A practical normal-quality policy is at least two current independent clusters; otherwise widen uncertainty and invoke a declared stale/single-source/manual fallback. Never use a later quote to fill a pre-lock gap.

Alternative de-vig rules, calibration, or a market-plus-football blend are challengers, not selectable knobs. Promote them only after rolling out-of-sample improvement in Brier score, log loss, and calibration. Proper scoring rules evaluate probability quality without rewarding overconfidence ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)). A later closing consensus is diagnostic only.

### 3. Opponent model; clustering only if earned

The opponent target is a joint distribution of submitted cards at lock, separate from game outcomes. Start with a regularized choice model such as

\[
Y_{iwg}\sim\operatorname{Bernoulli}(p_{iwg}),\quad
\operatorname{logit}(p_{iwg})=f(\operatorname{logit}(m_{wg}))+\beta^Tx_{iwg},
\]

where (m_{wg}) is the de-vig market probability and (x) contains a small, strictly lagged set of available context and entrant-history features. The production challenger is partial pooling:

\[
\operatorname{logit}(p_{iwg})=\eta_{wg}+a_i+b_i\operatorname{logit}(m_{wg}),
\]

with entrant intercept/slope shrunk toward population values. This gives sensible cold starts and avoids treating a few contrarian picks as a stable identity. Participation should be modeled separately where needed.

Simulated cards must preserve dependence. Draw a parameter state and persistent entrant effects once per world; begin with conditionally independent game choices, then add a regularized entrant-week risk factor or shared slate/game shock only if held-out field diagnostics show missing concentration. Validate not just marginal ownership but favorite counts, entropy, duplicate sheets, pairwise correlation, entrant autocorrelation, score/tie distributions, and participation.

Clustering is optional. If attempted, residualize behavior against market strength and slate opportunity, use shrunk continuous features, fit only inside each chronological training fold, limit the predeclared challenge to a small soft mixture, and propagate membership uncertainty. Hard “chalk/contrarian” personalities are not an acceptable production foundation. Keep clusters only if they are stable enough to make predictions, improve held-out log loss/calibration over the hierarchical non-cluster model, and produce a practically material positive lower bound on paired payout EV. Otherwise retain continuous partial pooling and use clusters only for descriptive reporting. Internal silhouette or an intuitive story is not evidence of decision value; cluster validation has no ground-truth labels ([Ullmann et al.](https://wires.onlinelibrary.wiley.com/doi/10.1002/widm.1444)).

### 4. Joint card and tiebreak optimization

For a card (a), score is

\[
S(a,Y)=\sum_g \mathbf 1\{a_g\text{ wins game }g\}.
\]

Optimize expected rule-exact payout, not expected points, uniqueness, a `p/q` ratio, or independent flip scores. The counterfactual value of flipping game (g) is card-level:

\[
\Delta_g(a)=E[P(a\text{ flipped at }g)]-E[P(a)].
\]

With 14–16 games, all (2^G) cards (16,384–65,536) are small enough for exhaustive MVP evaluation. Use a pilot on common worlds to screen obvious losers, freeze a shortlist that always contains the market-favorite baseline, then evaluate that shortlist on fresh independent scenario IDs. This separates search from confirmation and limits the optimizer’s curse.

The tiebreak is a conditional secondary decision. First confirm whether the guess is total points, an ordered score, margin, or something else and the exact distance/residual-tie rule. Model a discrete joint score distribution (p(h,a)), market-anchored by spread (m) and total (t):

\[
\mu_H=(t+m)/2,\qquad \mu_A=(t-m)/2.
\]

For a total-only absolute-error rule, a predictive median minimizes personal expected error, but the contest action maximizes expected prize share against opponent guesses:

\[
g^*=\arg\max_g E[U(g,Y,G_{-i})\mid\text{our card ties for the lead}].
\]

Use a market-conditioned empirical residual score distribution and a heavily shrunk opponent-guess distribution that retains score heaping. Simulate the final-game winner, score, ordinary pick, and tiebreak jointly. In the MVP, optimize the score guess after fixing the winner card; change ordinary picks for tiebreak reasons only if full joint simulation proves a net payout gain. Exact enumeration over a bounded score grid is preferable where practical.

Conceptual weekly procedure:

```text
freeze snapshot and rule version
generate all legal cards; attach market-favorite baseline
for each pilot world:
    draw shared parameters, game outcomes, field cards, score and guesses
    score every card under exact rules
retain baseline plus predeclared contenders
freeze shortlist
for each fresh confirmation world:
    evaluate every shortlisted (card, tiebreak) on that identical world
compute paired EV differences, uncertainty, and stress-scenario stability
return challenger only if every gate clears; otherwise return baseline/no-edge
```

### 5. Monte Carlo reliability

The primary comparison is paired difference (D_{r,c}=P_{r,c}-P_{r,b}), with

\[
\widehat\Delta_{c,b}=\bar D_c,\qquad MCSE(\widehat\Delta)=s_D/\sqrt R.
\]

Report draw count, paired interval, MCSE, success count, any/sole/shared-win probabilities, zero-payout probability, and payout quantiles. Use Wilson or exact intervals for rare binary wins. A 2,000–10,000-world pilot is for rule exercise, variance measurement, and screening—not final claims. Add deterministic batches until a predeclared 95% paired-EV half-width is below a decision-relevant cash tolerance and rankings are stable, subject to minimum and maximum budgets. At the cap, unresolved means unresolved. Use a fixed fresh confirmation budget or a valid repeated-look procedure; stopping when a result becomes attractive is invalid ([Howard et al., 2021](https://doi.org/10.1214/20-AOS1991)).

Exact enumeration of the (2^G) outcome vectors is useful as a regression oracle under fixed independent probabilities; hybrid enumeration may later remove game-layer Monte Carlo noise. It cannot eliminate uncertainty in field behavior, model parameters, or tiebreak guesses. More draws reduce Monte Carlo error, not model misspecification.

Persist root seed, named streams, scenario IDs, input/model/rule versions, candidate ordering, draw/stopping method, and checksums. Use integer scores and currency cents; payouts must conserve the configured purse exactly. Test hand-enumerated tiny pools, symmetric and deterministic cases, cloned cards, entrant/candidate reordering, extreme crowds, and one-worker versus parallel equivalence.

## Point-in-time backtest and evidence standard

Treat the system as a weekly sequential policy. For every historical week (w):

1. Freeze the actual lock `cutoff_w` or a conservative predeclared approximation.
2. Admit only records published by that cutoff.
3. Fit every transform, imputer, calibrator, behavior model, cluster, and hyperparameter using earlier weeks only.
4. Emit and lock one card, tiebreak, probabilities, configuration hash, and seed.
5. Reveal outcomes and recorded submissions only afterward, score the exact rules, then append history.

Use expanding-window rolling origins as primary; a fixed recent window is a predeclared drift sensitivity. Never use random row/game folds. Early cold-start weeks must use frozen fallbacks rather than future data. This prequential framing is standard for sequential forecasts ([Dawid, 1984](https://doi.org/10.2307/2981683)).

Evaluate two distinct estimands:

- **Recorded-field replay:** what the locked card would have earned against actual historical cards and outcomes. This preserves real correlation but is descriptive.
- **Simulated-field evaluation:** expected payout under a frozen, validated field model using only pre-lock information. This is model-conditional EV, not a factual historical result.

All policies receive the same cutoff, eligible slate, actual outcomes, and—when simulated—the same world bank. Minimum baselines are market-favorite; market-only payout optimizer without entrant history; a simple historical/home-strength model; a fixed popularity-aware heuristic; the full policy; and a random legal card as a sanity floor. Ablate calibration, opponent modeling/clustering, recency, tiebreak optimization, and each material feature family.

Score layers separately: game Brier/log loss and reliability; held-out opponent-pick log loss/Brier, ownership error and field concentration; then points, rank, tie rate, award share, payout and net utility. Aggregate strategy differences by week, using paired week/block resampling; games or 155 entrants are not independent policy repetitions. Register the primary estimand, comparator, folds, fallbacks, uncertainty method, and practical threshold before viewing the final holdout. Negative controls—shuffled identities/outcomes within valid blocks, shifted odds, placebo cutoffs, and deliberately forbidden future features—must destroy apparent skill or trigger the leakage audit.

The claim ladder is deliberately strict:

1. probability calibration or proper-score improvement;
2. card points/rank improvement;
3. higher model-implied payout under recorded and plausible simulated fields;
4. positive economic EV robustly replicated in an untouched or prospective period.

Only level 4 supports “plus EV.” One historical season cannot establish it.

## Phased roadmap and gates

### Phase 0 — contract and feasibility

Obtain written rules, payout ledger, deadline/revision policy, data permissions, market-source feasibility, and the owner’s objective. Define a practical EV indifference zone and acceptable downside before results are seen.

**Gate 0:** no-go if material payout/tie/deadline rules remain ambiguous, data use is unauthorized, or historical/live lock-time odds cannot be sourced. Conditional research may continue under labeled scenarios, but financial conclusions may not.

### Phase 1 — trustworthy data and rule engine

Build immutable raw/canonical/snapshot layers, game/team/entrant crosswalks, quarantine, exact scorer, and hand-checked tie/payout fixtures. Add reproducible market-favorite output.

**Gate 1:** proceed only when every modeling record has traceable provenance, game/pick resolution is unambiguous, deadline tests reject injected future data, payout conservation passes, and a clean rerun reproduces hashes and audit counts.

### Phase 2 — MVP weekly research system

Add deadline market consensus, simple pooled opponent model, independent/low/base/high concentration field scenarios, market-anchored discrete score model, exhaustive card enumeration, paired simulation, fresh confirmation, and decision report. Backtest chronologically against all baselines.

**Gate 2:** enter shadow mode only if probability and ownership forecasts are calibrated and no worse than strong baselines within tolerance; simulation MCSE is below the decision margin; the selected card’s paired advantage is positive across plausible sensitivity slices and most folds; and no single week drives it. Otherwise operate the market-favorite baseline and label “no robust edge.”

### Phase 3 — prospective shadow season

Generate and timestamp cards before real locks, preserve immutable artifacts, submit nothing automatically, and score only after weeks close. Track operational failures separately from football/model errors.

**Gate 3:** money-use consideration requires a predeclared prospective threshold, positive baseline-relative utility after costs, no material provenance/calibration failure, no dependence on a single week, and acceptable downside under stressed outcome/field models. A single historical season is insufficient even if its replay looked favorable.

### Phase 4 — measured extensions

Challenge the MVP one component at a time: hierarchical entrant effects; soft clusters; correlated field shocks; calibrated market blend; explicit season-state policy; multi-entry portfolio optimization; richer score model. Each must improve held-out decision value enough to cover complexity and monitoring cost.

**Gate 4:** reject or retire any extension whose lower paired improvement bound does not clear the predeclared practical margin, whose gains vanish under timestamp/model sensitivity, or whose maintenance burden exceeds plausible prize value.

## Operations and project health

Use a small Python package with thin input adapters and pure normalization, feature, simulation, policy, and reporting layers. File-based immutable run directories, a locked environment, tests, and tagged releases are sufficient initially; databases, cloud orchestration, GPUs, dashboards, and automatic submission are unjustified until a measured bottleneck appears.

Every weekly run should confirm rules/week/deadline; snapshot schedule and odds; validate identities, timestamps, freshness, and source agreement; freeze inputs with a review buffer; produce baseline and challenger evidence; require human approval of an exact artifact hash; submit manually; then archive the receipt and append outcomes later. The system must fail closed on ambiguous rules, incomplete slates, stale/mismatched odds, leakage, failed determinism, or missing approval.

Each run manifest should retain cutoff, raw/canonical hashes, code/runtime/config/rule/model IDs, RNG streams and draw counts, validations, warnings, candidate/search policy, output hash, approval, and submission status. This is a proportionate application of provenance principles ([W3C PROV](https://www.w3.org/TR/prov-overview/)). Monitor source freshness/coverage, schema and ID failures, calibration, ownership error, field concentration, MC convergence, baseline-relative utility, and deadline/approval latency. Version any rules, vendor, model, objective, or privacy change and replay relevant tests. Material incidents should freeze artifacts, revert to baseline or abstain, preserve evidence, and add a regression fixture.

## Major risks and mitigations

| Risk | Mitigation |
|---|---|
| Unknown payout/tie rules reverse the optimum | Written rule contract, scenario bounds, and fail-closed Gate 0. |
| Look-ahead through closing lines, standings, picks, or preprocessing | Immutable `as_of` snapshots, rolling refits, injected-future tests, and timestamp audits. |
| Market probabilities treated as truth | Multi-source no-vig consensus, calibration reporting, uncertainty propagation, and stress grids. |
| One season overfits player “types” | Partial pooling, cold-start priors, tiny predeclared model family, fold-local fitting, and prospective confirmation. |
| Independent opponent draws understate copying and ties | Validate sheet-level concentration/duplication and add only regularized common shocks supported out of time. |
| Contrarian heuristic sacrifices too much accuracy | Joint card-level payout evaluation and automatic market-favorite fallback. |
| Search over thousands of cards creates fake winners | Common-world pilot, frozen shortlist, fresh confirmation worlds, practical indifference zone, and logged search breadth. |
| Monte Carlo precision mistaken for model certainty | Separate MCSE from parameter/structural sensitivity; report both; unresolved at budget cap remains unresolved. |
| Rare tiebreak is over-engineered | Rule-first discrete baseline; optimize conditionally; promote sophistication only on material prize-weighted lift. |
| Weekly edge harms season prize | Measure weekly-specialist thesis separately, then use joint cash objective or Pareto frontier for submission. |
| Operational error overwhelms small EV | Manual approval/submission, freshness gates, baseline pre-generation, reproducible manifests, rollback. |
| Costs or legal/privacy constraints erase value | Track net costs, minimize/pseudonymize data, confirm organizer permission and applicable local requirements. |

## Prioritized unanswered questions and data requirements

1. Obtain the complete written rules and payout ledger: `x`; exact meaning/frequency of `7x`; weekly splits/places; season prize vector and ties; scoring of NFL ties; postponements/cancellations; eligibility, missing/late picks, revisions, and residual tiebreak ties.
2. Confirm the true pool lock mechanism: one weekly deadline or game-specific locks; timezone; whether opponent picks/consensus/standings are visible before submission; and whether score guesses must agree with the final-game winner pick.
3. Inventory which historical fields have submission/source timestamps and which are only final retrospective states. Establish whether point-in-time odds snapshots at the actual cutoffs can be obtained from a fixed, permitted source panel.
4. Determine participant identity and participation semantics: entry versus person, multiple entries, churn, aliases, no-shows, and permission/retention constraints.
5. Obtain final-game ordered scores and all opponent tiebreak guesses, including missingness and duplicate guesses, for each historical week.
6. Decide the owner’s actual submission objective: weekly-only experimentation, maximum total expected cash, season-title priority, downside-constrained utility, and whether the existing entry fee is sunk.
7. Predeclare the primary baseline, practical monetary indifference zone, downside tolerance, historical holdout, shadow-period length, and prospective promotion threshold.
8. Seek additional untouched seasons or commit to prospective collection. More entrants within one week improve ownership estimation but do not replace more independent weeks/seasons for strategy validation.

## Recommended next action

Before building any model, conduct a **rules-and-provenance sprint**: obtain the written contest/payout/deadline/tiebreak specification; create the assumptions register; and audit whether historical picks and odds can be reconstructed as of each lock. The deliverable should be a signed-off decision contract plus a go/no-go result for a point-in-time replay. If that gate passes, build the exact scorer and market-favorite baseline first. This is the shortest path to discovering whether the project has a testable edge—and it prevents sophisticated modeling from turning unknown rules or hindsight data into fictitious EV.
