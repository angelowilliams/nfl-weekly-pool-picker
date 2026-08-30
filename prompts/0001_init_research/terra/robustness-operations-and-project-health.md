# Robustness, Operations, and Project Health

## Recommendation

Operate the NFL Weekly Pool Picker as a **small weekly decision-support pipeline**, not an always-on betting or ML platform. Its most costly failures are ordinary operational ones—wrong week, stale or mismatched odds, leaked future information, an unreproducible simulation, or a missed lock—not a lack of model sophistication. The system should produce a time-stamped, reviewable pick card, require human approval and manual submission, and fail closed when critical evidence is unknown, stale, contradictory, or late.

The target is a defensible estimate of *conditional* incremental EV, not a claim of guaranteed profit. Define whether the objective is the weekly prize, season standings, or an explicit mixture; keep its payout, tie-break, and entrant-behaviour assumptions visible. Market odds are a useful reference signal, not ground truth. One season and a small pool are weak evidence, so promotion must rest on prospective, chronological performance with uncertainty.

## Proportionate Python architecture

Use a file-based package with pure, testable transformations and thin I/O adapters. Avoid databases, hosted model registries, distributed simulation, Kubernetes, and automatic submission until a measured operating problem justifies them.

```text
src/pool_picker/
  schemas.py       # typed game, odds, entrant, pick-card records
  ingest.py        # file/API adapters only
  normalize.py     # stable IDs, aliases, timestamps, odds conventions
  validate.py      # schema, freshness, contest-rule and safety gates
  features.py      # cutoff-aware derived inputs
  baseline.py      # simple market-favorite / manual baselines
  simulate.py      # seeded Monte Carlo and uncertainty summaries
  policy.py        # explicit weekly/season utility and constraints
  report.py        # decision packet and manifest
scripts/           # thin CLI entry points; no hidden state
config/            # versioned, non-secret TOML/YAML rules and settings
tests/fixtures/    # small synthetic and recorded adapter responses
artifacts/         # immutable run directories, normally outside Git
```

The boundary is intentional: adapters acquire data; normalization creates canonical records; features and simulation never call the network or read the clock; the policy turns probabilities into candidate cards; and reporting records what was reviewed. A `pyproject.toml`, a locked dependency set, and an isolated environment are sufficient at first; Python documents `venv` as its standard isolated-environment mechanism ([Python `venv` documentation](https://docs.python.org/3/library/venv.html)), while PyPA documents reproducible environments and lock files ([PyPA reproducible environments](https://packaging.python.org/en/latest/specifications/section-reproducible-environments/)).

Start with a deterministic market-favorite card and simple alternatives. A behavioural/archetype model is a challenger, not the operating fallback. Do not deploy it unless it improves the declared utility out of sample, with uncertainty reported and no material calibration regression.

## Immutable evidence and replayability

For every fetch, save the raw response or uploaded file byte-for-byte under a dated run directory. Record provider/URL or input filename, request parameters, retrieval time in UTC, source timezone, response status, content SHA-256, and adapter/schema version. A correction from a provider creates a new snapshot and run; it never alters an old one.

Normalize snapshots into canonical tables with stable `game_id` and team/provider IDs, while retaining source labels, source timestamps, and validation status. Use a versioned alias map and fail on unknown or non-one-to-one identifiers. Store odds as timestamped observations, not one mutable “current odds” field. Preserve a versioned copy/hash of the pool rules and of the decision contract: contest, season/week, lock instant/timezone, eligible games, scoring, tiebreak, postponed-game treatment, objective, information cutoff, freshness limits, and fallback policy.

Each immutable run directory should include:

- `manifest.json`: run ID; decision cutoff; raw and canonical input hashes; code commit; Python/runtime and lock-file hash; config/rules/model IDs; seeds; simulation parameters; validations and warnings; output hash.
- A machine-readable card (JSON/CSV), a concise human review report, simulation/uncertainty summary, and baseline card.
- Approval and submission records: reviewer, time, exact artifact hash, and receipt/screenshot reference. Do not store credentials in any artifact.

This is a lightweight application of provenance: record the entities, activities, and derivations needed to assess an output’s trustworthiness ([W3C PROV overview](https://www.w3.org/TR/prov-overview/)). It makes the important question answerable: *what was known before lock, and why did this exact card result?*

Use append-only artifacts and an append-only JSONL/CSV decision log. Keep at least the last known-good input and several successful runs; back up the repository and artifacts to a second location. CISA recommends encrypted offline backups and testing restoration ([CISA StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)). Once per season, restore a tagged revision in a clean environment and replay an archived fixture.

## Point-in-time integrity, determinism, and tests

Every decision has one explicit `as_of` instant. Schedule data, odds, injuries (if used), and observed pool picks must satisfy `observed_at <= as_of`; outcomes, closing prices, and subsequent submissions may not enter that decision. Use as-of joins and retain the chosen source-observation ID. Backtests must be rolling by week/season, and every imputer, scaler, clusterer, or calibration step must be fitted only within the training window. This directly addresses the leakage failure described in [scikit-learn’s common pitfalls guidance](https://scikit-learn.org/stable/common_pitfalls.html).

Use an explicit master seed, stable sorted input order, and separate named random streams for outcomes, opponent behaviour, and tiebreaks. Persist the seed, draw count, and runtime/library versions; do not rely on global RNG state, wall-clock values, unordered iteration, or network ordering. Python notes that reproducibility depends on compatible seeding/implementation conditions ([Python `random` reproducibility notes](https://docs.python.org/3/library/random.html#notes-on-reproducibility)); package/runtime pinning and a golden fixture therefore matter as much as the seed. Report Monte Carlo standard error or intervals—determinism does not eliminate simulation uncertainty.

Run these checks locally and in CI on every change:

- Unit/property tests for odds conversion/vig treatment, scoring, tiebreak distance, payout utility, identifiers, probability bounds, and deadline/timezone conversion (including DST).
- Validation tests for one canonical record per eligible game, two distinct teams, required columns/types/ranges, no duplicates, valid event status, expected output count, and no `NaN`/infinite values.
- Point-in-time tests that deliberately insert a late feature and require rejection; chronological replay tests versus the market-favorite and manual baselines.
- Adapter contract tests with recorded responses for schema/field/ID changes, bad JSON, rate limiting, and empty data; an offline end-to-end synthetic-week smoke test.
- Fixed-seed regression summaries and manifest/hash completeness. Allow explicit tolerances only for documented numerical differences after dependency upgrades.

Evaluate probability quality (Brier/log loss and calibration), the actual weekly/season/tiebreak utility, sensitivity to odds and behavioural assumptions, and stability across plausible seeds. Proper scoring rules are appropriate because they penalize overconfident probabilities ([Gneiting & Raftery, 2007](https://doi.org/10.1198/016214506000001437)).

## Weekly runbook

Use the organizer’s authoritative lock time, store it as a UTC instant plus IANA timezone, and display it in the relevant human timezone. NFL dates/times can change, including through flex scheduling ([NFL schedule operations](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule)); treat a changed, TBD, suspended, postponed, or cancelled game as a new validation event.

1. **Open the run (roughly T−72h to T−24h).** Assign a run ID, confirm season/week, pool rules, deadline, objective, and cutoff. Fetch and snapshot the authoritative schedule and early odds; identify schedule or identity changes.
2. **Refresh and validate (T−24h to T−2h).** Fetch current moneyline observations, preserve each source separately, validate event IDs/home-away convention/market/timestamps, and compare sources. Capture any permitted official context, recording unknowns rather than inventing values.
3. **Freeze inputs and generate (with a review buffer, e.g. T−60m).** Select a pre-registered model/configuration, run all gates, baseline, candidate simulation, sensitivity summary, and fallback card from frozen snapshots.
4. **Review and approve (e.g. T−30m).** Confirm each game, team, kickoff, deadline conversion, odds age, warnings, model-versus-baseline differences, and tiebreak. Approval names the exact artifact hash.
5. **Submit manually (well before lock).** Do not automate entry unless the organizer explicitly permits it and the submission workflow has separately been tested. Save the confirmation/receipt and time. At T−5m, verify receipt rather than recalculate.
6. **Close and learn.** After results settle, ingest them as a new snapshot, score the submitted card, append calibration and operations metrics, and never revise the original recommendation.

Any critical check blocks publication: unclear rules/lock; missing, duplicate, unmatched, or non-final game identity/status; odds outside the freshness rule; invalid market/probability; unresolved source disagreement; future data; failed determinism; incomplete output; missing baseline/fallback; or absent review approval. A warning may be released only if the contract explicitly permits it and the report makes it prominent.

## Odds, API, and deadline failure policy

Predefine a source hierarchy and freshness limits before the season: primary timestamped moneyline source; independently implemented secondary source or archived validated snapshot; then manual review. Use bounded exponential backoff only for transient errors and obey provider rate limits. Authentication, schema, identity, and persistent failures are not retry loops. Cache raw responses by request and retrieval time, with a request budget/concurrency limit.

Do not silently average incompatible books/markets or substitute an unannounced provider. Preserve source-level values; alert on material disagreement and apply only a documented consensus rule after comparable market and vig treatment. A changed parser, unknown team alias, event mismatch, stale quote, or schedule shift quarantines the affected data.

The fallback is generated *before* candidate modelling: a labelled market-favorite card from a validated current consensus. If current odds fail, the last verified matching snapshot may be used only within the declared freshness window, with its age and sensitivity shown and manual approval required. Otherwise output `BLOCKED—MANUAL ACTION REQUIRED`, rather than fabricate a probability or silently choose a favorite. Never submit an incomplete slate.

## Monitoring, governance, and incidents

A structured per-run log plus calendar/email reminders is enough initially. Track source success and age, retries, schema/unknown-ID failures, changed-game count, disagreement, missingness, runtime/draws, reproducibility hash, artifact/approval/submission status and latency, fallbacks/overrides, and post-week score. For the model, track calibration/Brier/log loss, market-baseline comparison, pick concentration/favorite rate, archetype/pick-coverage shifts, and utility intervals by data/code/model version. Google’s monitoring guidance supports checking schema, freshness, versioned performance, and silent pipeline failures ([Google ML production monitoring](https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring)).

Investigate sustained calibration degradation, repeated stale feeds, material unexplained change in pick distribution, participant/payout/rule changes, or schema/provider changes; do not automatically retrain after one upset. Track data shift, incentive/entrant-behaviour change, and outcome noise separately. NFL conditions are nonstationary, so any adaptive update is itself a versioned change requiring a time-ordered test.

Maintain a concise season assumptions register and model card. The register labels assumptions as supported, provisional, or unknown, with owner/date/sensitivity; the model card records intended use, data window, features/provenance, validation, uncertainty, limitations, dependencies, approval, and rollback ID. This is proportionate use of NIST AI RMF’s governance, monitoring, override, incident-response, recovery, and change-management concepts ([NIST AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)).

Classify changes as rules/editorial, vendor/schema, model/feature, objective/payout, or security/privacy. For everything except a pure clarification, record impact and rerun relevant replay tests; require a shadow period for material model, objective, or privacy changes. Keep a short changelog and never make a model, rules, or dependency upgrade immediately before a deadline.

For an incident—wrong card, bad/stale data, missed deadline, privacy exposure, tampering, or unexplained output—freeze the affected artifacts, stop publication/retraining, preserve evidence, use the labelled baseline or abstain, and notify the owner/organizer where appropriate. For material incidents, write a blameless one-page postmortem within 48 hours: impact, timeline, run IDs, root cause, containment, and one owner/due date per fix. Add a regression fixture for every preventable failure.

## Privacy, rules, responsible use, and economics

Use random stable participant IDs; retain only picks/timestamps needed for the stated analysis. Do not collect names, contact/payment details, or infer sensitive traits. Restrict access, keep secrets in the runtime environment or secret store, redact logs/manifests, rotate keys, encrypt backups, set retention/deletion dates, and obtain appropriate organizer/participant permission. Data minimization is consistent with the [NIST Privacy Framework](https://www.nist.gov/privacy-framework). Do not scrape, redistribute, or use sportsbook data contrary to the provider’s terms.

Before paid use or automation, confirm the organizer’s written rules: eligibility/age, entry/prize handling, deadlines/corrections, tie-break, postponed-game treatment, data and automation permissions, disputes, and tax reporting. Legal treatment of a pool depends on the relevant jurisdiction and facts; public odds or a “skill” label do not settle it. Seek qualified local advice where needed. Keep the tool informational, avoid guarantees or pressure to increase stakes, and preserve a pause/opt-out path.

Track **net** EV: estimated contest utility minus data, software, compute, time, and expected operational-loss cost. Local Python, snapshots, tests, a locked environment, tagged releases, and a reminder are P0. A second odds source, automated archival, and simple drift report are P1 after stable weekly operation. Paid feeds, cloud orchestration, dashboards, registries, and complex online learning are P2 only if their measured reliability or EV benefit exceeds their recurring cost and failure surface.

## Deployment and retirement criteria

Begin with a multi-week shadow phase: freeze cards before lock without using them for money, compare them prospectively to the favourite/market/manual baselines, and report calibration, utility, uncertainty, and operations failures. Promote only when the system is reproducible, all gates operate reliably, and incremental utility remains meaningful under sensitivity analysis.

Immediately revert to the labelled baseline or abstain if provenance, rules, legality, privacy, or deadline is unresolved; a critical validation or security failure occurs; leakage is suspected; a source cannot be reconciled; a material unexplained output jump appears; or the pool’s rules/incentives change. Stop deployment and reassess when prospective advantage remains indistinguishable from zero after uncertainty and costs, persistent performance is worse than baseline, or maintenance burden exceeds the plausible prize opportunity. Preserve the replayable archive even if the project is retired.
