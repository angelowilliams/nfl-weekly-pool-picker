# Theme 10 — Robustness, Operations, and Project Health

## Executive recommendation

Treat the picker as a small, auditable decision pipeline—not as a continuously self-modifying betting bot. The MVP should make one immutable weekly recommendation package from time-stamped inputs, expose uncertainty and data-quality warnings, and require a human to approve and submit it. If a feed is stale, contradictory, unavailable, or arrives after the cutoff, the system must stop or use a clearly labeled conservative fallback; it must never silently substitute data or manufacture confidence. Preserving expected value (EV) includes preserving the ability to explain and reproduce a decision after the games.

The proposed design is Python-oriented, but deliberately portable: pure functions for transformations and simulation, thin adapters for files/APIs, and a command-line orchestration layer that can later be scheduled in CI or a job runner.

## Component boundaries

Keep these boundaries explicit and versioned:

1. **Ingestion adapters.** Read the historical workbook, pool submissions, game schedule, market odds, and final results. Each adapter emits a normalized schema plus source metadata (URL/provider, retrieval time, timezone, response status, and content hash). Adapters should not contain modeling logic.
2. **Canonical data layer.** Normalize team/game identifiers, kickoff times, moneyline format, entrant IDs, pick values, and tiebreaker scores. Enforce uniqueness and validity constraints. Preserve raw immutable files; write normalized snapshots as new artifacts.
3. **Feature and behavior layer.** Derive entrant archetypes and game-level features using only data available at the historical decision timestamp. Separate feature definitions from fitted parameters.
4. **Model and simulation layer.** Given a frozen input snapshot, model version, and seed, produce probabilities, simulated pool outcomes, EV, uncertainty intervals, and sensitivity results. No network calls or wall-clock reads here.
5. **Decision/policy layer.** Apply contest rules, risk limits, missing-data policy, and any objective weighting (weekly prize versus season standing). Emit ranked candidate pick sets and a recommended set; retain alternatives.
6. **Validation and report layer.** Run schema checks, leakage checks, calibration/backtest checks, and sanity checks. Produce a human-readable report and machine-readable manifest.
7. **Operations layer.** Handle deadline scheduling, retries, caching, alerts, approval, export, and archival. It should be possible to rerun any prior stage without rerunning upstream network requests.

This separation permits cheap local backtests and makes a provider change or new model an isolated, reviewable change.

## Configuration and environment

Use a checked-in, documented configuration schema (for example, TOML/YAML validated into typed Python settings), with separate `dev`, `backtest`, and `production` profiles. Configuration should contain timezone, weekly cutoff, provider names, freshness windows, retry limits, simulation count, seed policy, objective weights, and fallback policy. Keep contest rules and payout assumptions as explicit inputs—not constants hidden in code.

Pin the Python interpreter and dependencies. A `pyproject.toml` is the standard project metadata/configuration location, and PyPA now documents a `pylock.toml` specification for reproducible environments ([PyPA specifications](https://packaging.python.org/en/latest/specifications/)). Build a lock file, use a clean virtual environment/container in CI, record the lock hash, OS/architecture, and package versions in every run manifest, and upgrade dependencies deliberately with regression tests. Avoid unpinned “latest” installs and unreviewed transitive dependencies.

Keep secrets out of source, notebooks, logs, and manifests. Inject API keys through the runtime secret store/environment; redact authorization headers and entrant-identifying fields. Apply least privilege, rotate keys, and document provider terms and retention. Historical picks may be personally identifiable in a small pool: use stable pseudonymous entrant IDs, restrict access, encrypt backups, and define deletion/retention periods.

## Data and version lineage

Every artifact needs a manifest containing: source URI/provider, retrieval timestamp in UTC, source timezone, request parameters, HTTP status, raw-file SHA-256, normalized-schema version, code commit, environment lock hash, model/config version, and random seed. Use content-addressed raw snapshots so a later provider correction cannot mutate the evidence behind an old recommendation.

Model lineage must distinguish **observed**, **derived**, and **assumed** values. For each game and entrant, retain the as-of timestamp and provenance of odds, schedule status, injury/status fields (if used), observed picks, and tiebreaker data. Make point-in-time joins mandatory: a backtest may not use closing lines, final injury news, or later entrant behavior that was unavailable at the simulated decision time. Maintain a data dictionary and migration notes whenever the canonical schema changes.

Do not overwrite historical outputs. Store a run manifest, recommendation report, input references, and approval/submission event as an append-only record. This is a practical application of NIST’s emphasis on documented risk, validation, monitoring, and accountability in the [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)—even if the model is statistical rather than “AI.”

## Deterministic experiments and testing

Use explicit, independent random-number-generator objects; derive child seeds from a recorded master seed and stable game/replicate identifiers. Python documents that reseeding can reproduce sequences, while also warning that algorithms can change across Python versions ([`random` documentation](https://docs.python.org/3/library/random.html#notes-on-reproducibility)). Therefore reproducibility means pinning both environment and seed, and retaining a small golden fixture whose expected summary is checked after upgrades. Never rely on global RNG state, unordered iteration, current time, or network response ordering.

Testing tiers:

- **Unit/property tests:** odds conversion, vig removal, identifier mapping, scoring, tie-break distance, payout calculation, cutoff logic, and validation invariants. Include malformed and missing inputs.
- **Contract tests:** each odds/schedule adapter against recorded provider responses or fixtures; verify schema, units, team IDs, and timestamp semantics.
- **Integration tests:** raw-to-report pipeline on a tiny synthetic week, with a deliberately failing provider and stale cache.
- **Statistical tests:** calibration (Brier/log loss), ranking, coverage of simulation intervals, sensitivity to plausible odds and archetype assumptions, and leakage tests. Compare against market-implied and simple baselines.
- **Regression tests:** lock expected recommendation metadata and aggregate metrics, not brittle exact pick outputs when an intentional model change is made.
- **Chaos/runbook drills:** expired credentials, rate limiting, bad JSON, duplicate games, postponed games, clock/timezone errors, partial submissions, and disk/storage failure.

Backtests must use rolling, season/time splits and freeze all transformations inside each training fold. Report confidence intervals and the number of weeks/entries; a one-season result is weak evidence. Track both EV and operational correctness (on-time, complete, reproducible output).

## Weekly schedule and failure-safe operation

Represent deadlines in the pool’s authoritative timezone, convert to UTC internally, and account for daylight-saving changes. A typical schedule is: T−72h ingest schedule and early odds; T−24h refresh and run data-quality checks; T−6h fit/freeze model; T−2h final odds refresh; T−60m generate candidate sets; T−30m human review; T−15m export/submit; T−5m verify receipt. Use a monotonic timer for intervals and a real timezone database for calendar times. Alert well before the cutoff, not at it.

The run should be idempotent: a run key such as `(contest, season, week, as_of_timestamp, config_hash)` prevents duplicate submissions. Separate “generate” from “submit”; submission requires an explicit human approval and records who approved, when, and exactly what was submitted. After submission, save confirmation and a read-only copy of the package.

Failure policy, in descending preference:

1. Use a fresh, validated primary response.
2. Retry transient failures with bounded exponential backoff and provider rate-limit compliance.
3. Use a previously cached response only if it is within a configured freshness window, label its age, and rerun validations.
4. If multiple independent sources agree, permit a documented consensus fallback.
5. Otherwise stop automated recommendation and present a conservative manual baseline (for example, the last valid market snapshot or a specified favorite rule) with an explicit “degraded mode” warning.

Never mix timestamps across games without displaying them; never treat missing odds as 50/50 without labeling that assumption; never submit an incomplete slate. If the fallback is too stale to support the stated EV claim, abstaining from automation is safer than false precision.

## Odds/API reliability and caching

An odds adapter should record market type (moneyline), book/market, home/away convention, update time, region, limits, and whether prices are opening, current, or closing. Normalize American/decimal probabilities consistently and preserve raw prices so transformations are auditable. Detect stale updates, impossible prices, duplicate markets, suspended games, line reversals, and provider disagreement. Treat API availability, terms of use, and historical retention as operational dependencies—not guaranteed facts.

Cache raw responses by request parameters and timestamp with a retention policy. Apply bounded retries only to transient errors; do not retry authentication or schema errors indefinitely. Enforce a request budget and concurrency limit to control cost. A provider change, team renaming, or schedule postponement should trigger a quarantine/alert rather than silently re-keying a game.

## Monitoring, drift, and incident response

Start with inexpensive structured logs and a small health dashboard. Track ingestion success, response age, validation failures, missing-game count, odds-source disagreement, runtime, simulation count, seed/config hash, report generation, approval, submission confirmation, and fallback/degraded-mode use. OpenTelemetry defines vendor-neutral traces, metrics, and logs ([OpenTelemetry documentation](https://opentelemetry.io/docs/)); for this batch system, a run-level trace and structured event log are sufficient initially.

Monitor model health separately from service health: probability calibration, Brier/log loss, market-vs-model residuals, pick concentration, entrant-archetype proportions, feature missingness, and realized weekly/season points. Use control limits and rolling windows rather than reacting to a single upset. Distinguish data drift (team/market/population changes), concept drift (entrant behavior or contest incentives), and outcome noise. Establish a review trigger—not automatic retraining—when drift persists, calibration degrades, provider methodology changes, or contest rules/payouts change. NIST specifically calls for post-deployment monitoring, override, incident response, recovery, and change management in the [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/).

Maintain a short incident runbook: identify affected run and source, freeze evidence, stop submission/retraining, notify the owner, select a documented fallback, and write a postmortem. Do not “repair” a historical run in place.

## Entrant turnover and contest changes

Use stable pseudonymous entrant IDs only when identity continuity is justified. Detect new, returning, inactive, merged, and renamed entrants explicitly; do not impute a long behavioral history to a newcomer. Model participation as missing/structural absence rather than a zero pick. Report archetype uncertainty and shrink small-sample estimates toward a baseline. Refit or recalibrate when the entrant pool, entry count, payout, scoring, tie-break rule, or submission process changes. Keep a contest-rules version in the run manifest.

## Auditability, documentation, and responsible use

Document the objective function in plain language: whether “EV” means expected weekly prize, season prize, or a weighted combination, and how ties and final-score distance affect payouts. Every recommendation report should show inputs’ as-of times, implied probabilities, model assumptions, candidate alternatives, simulation error/intervals, fallback status, and reasons for any override. A reviewer should be able to answer “what did we know, when, and why did we choose this set?” without opening source code.

Keep a README with a one-command dry-run, data dictionary, architecture diagram, runbook, release notes, and a decision log. Add a model card describing intended use, limitations, known data gaps, and validation population. Human review should verify slate completeness, postponed/neutral-site games, odds freshness, objective/payout configuration, and the final exported picks. The system advises; it does not conceal uncertainty or pressure a person to enter money.

Check the pool’s written rules before automation: allowed submission channels, cutoff and correction policy, tie-break definition, duplicate entries, data-source restrictions, and treatment of postponed/cancelled games. Check applicable jurisdictional gambling, prize-contest, tax, privacy, and terms-of-service requirements with the organizer and qualified local counsel; do not infer legality from the use of public odds or a “skill” label. Keep an audit copy of the rules version used for each season.

## Prioritized MVP

**P0 (required before trusting a pick):** canonical schema and validations; immutable raw snapshots and manifest; one reliable odds adapter plus bounded cache; deterministic seeded simulation; explicit point-in-time backtest split; scoring/tie-break tests; timezone-aware deadline; generate/review/submit separation; degraded-mode/manual fallback; structured logs and alerts; secrets redaction; README/runbook.

**P1 (after one successful season of operations):** second odds source and disagreement checks; rolling calibration/drift dashboard; richer entrant turnover handling; artifact registry; CI on a clean locked environment; chaos drills; automated report archival and postmortems.

**P2 (only when justified by measured value):** orchestration service, distributed simulation, sophisticated online updating, and paid data feeds. Estimate marginal EV against recurring API/compute/maintenance cost; a complex system whose failure causes a missed cutoff has negative operational EV.

The governing acceptance test is not merely a profitable backtest: for any week, the owner can reproduce the recommendation from its manifest, identify stale or missing evidence, override it safely, and recover before the contest deadline.

## Primary references

- [Python `random` reproducibility notes](https://docs.python.org/3/library/random.html#notes-on-reproducibility)
- [Python Packaging Authority specifications and reproducible environments](https://packaging.python.org/en/latest/specifications/)
- [NIST AI Risk Management Framework Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
- [NIST AI RMF 1.0 publication](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
