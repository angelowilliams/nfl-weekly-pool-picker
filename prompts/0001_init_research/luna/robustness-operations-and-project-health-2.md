# Robustness, operations, and project health

## Position

The product is a weekly decision, not a continuously served ML system. The expensive failure is a confident, non-reproducible pick made from an as-yet-unavailable or corrupted input. A small, file-based pipeline with immutable inputs, explicit cutoff times, deterministic simulations, and a human-readable decision packet is therefore preferable to an enterprise platform. Controls should be proportional to expected decision loss: protect the market snapshot, point-in-time boundary, probability calibration, and final pick artifact first; defer distributed serving, feature stores, and elaborate orchestration.

The provenance principle is well captured by the W3C PROV model: record the entities and activities that produced an artifact so its trustworthiness can be assessed ([W3C PROV overview](https://www.w3.org/TR/prov-overview/), [PROV data model](https://www.w3.org/TR/prov-dm/)). In this project, every recommendation should answer: “Which source observations, code revision, model, random streams, and decision rules produced this?”

## A small-project architecture

Keep raw inputs immutable and derived outputs replaceable:

```
sources/API or uploaded files
        -> raw/<season>/<week>/<source>/<retrieved_at>/  (byte-for-byte snapshot + metadata)
        -> canonical/<season>/<week>/                    (validated, normalized tables)
        -> models/<model_id>/                             (parameters, schema, calibration)
        -> simulations/<run_id>/                         (seeds, draws, summaries)
        -> backtests/<run_id>/                            (time-split scores and diagnostics)
        -> decisions/<season>/<week>/<decision_id>/       (picks + evidence + approval)
```

One manifest (JSON or YAML) per run should contain season/week, the decision cutoff in UTC, source URLs or file names, retrieval timestamps, SHA-256 hashes, row counts, schema version, git commit, environment lock-file hash, model ID, simulation configuration, and seed. Raw files are never edited in place. A corrected upstream feed creates a new snapshot and a new run; it does not silently alter history.

Canonical data should have stable keys such as `(season, week, game_id, team)` and preserve both source time and effective time. Keep source fields alongside normalized fields, plus validation status and a reason for every dropped or imputed value. Store moneyline/market observations as observations at a timestamp, not as one mutable “current odds” column.

Models, simulations, and decisions are separate artifacts. A model artifact contains its training-window definition, feature/schema contract, fitted parameters, calibration method, and code commit. A simulation artifact contains the input manifest, model ID, number of draws, seed scheme, and aggregate uncertainty—not merely the winning pick. A decision packet contains recommended picks, alternatives, implied probabilities, expected weekly/season utility, tiebreaker choice, cutoff, data freshness, and a concise human approval record. This makes a result auditable without rerunning a notebook.

## Point-in-time lineage and leakage control

Define one explicit “information available at” timestamp per weekly decision. Features, market prices, injuries, and observed player picks must satisfy `observed_at <= cutoff`; outcomes and post-cutoff revisions cannot enter training features for that decision. Use an as-of join keyed by game and timestamp, and retain the selected source observation ID. Do not backfill old rows with later values without creating a new dataset version.

Train/backtest by chronological week (and, where possible, season), never by random row split. Fit transformations only on the training window and apply them to later weeks. This is not cosmetic: scikit-learn identifies using information unavailable at prediction time as data leakage and recommends fitting preprocessing only on training data ([Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html)). Add a test that constructs a deliberately late feature and fails if it appears in an earlier decision.

For each output field, lineage should be machine-readable enough to trace:

`decision -> simulation -> model + canonical dataset -> raw snapshot(s) -> source request/file`.

The manifest need not implement all of PROV, but should use its useful concepts—entity (file/table/model), activity (ingest/train/simulate), and derivation—to keep the graph intelligible.

## Versioning and reproducibility

Use Git for code, configuration, schemas, and decision rules. Hash raw snapshots and canonical exports; use a lightweight content-addressed directory or DVC only if files become too large for Git. A model or decision must reference immutable hashes, never “latest”. If an experiment is worth comparing, preserve its exact inputs and outputs before changing code.

Lock the Python interpreter and transitive dependencies (for example, a committed lock file and documented OS/architecture). Python’s packaging guidance describes lock files as a way to record exact installed versions for reproducible environments ([Reproducible environments](https://packaging.python.org/en/latest/specifications/section-reproducible-environments/), [tool recommendations](https://packaging.python.org/en/latest/guides/tool-recommendations/)). Record package lock hash, Python version, CPU/BLAS details where numerics matter, and timezone/locale. Upgrade dependencies in a reviewed change that reruns a fixed smoke backtest.

An experiment registry can remain a CSV/SQLite table or MLflow local store. Each run records parameters, metrics, artifacts, tags (purpose, data window, status), and the code/environment hashes. MLflow’s tracking model is a useful reference: runs capture parameters, metrics, code-related metadata, and output artifacts ([MLflow Tracking](https://mlflow.org/docs/latest/tracking)). Do not add a server until concurrent users or artifact volume actually require one.

## Deterministic Monte Carlo

Derive a master seed from an explicit run ID (or require it as an input), then allocate independent named streams for opponent behavior, game outcomes, and tiebreaker simulations. Persist the seed and draw count. Avoid relying on implicit global RNG state, unordered set/dict iteration, or thread scheduling. Fix the ordering of games, players, and candidate pick sets before drawing. NumPy documents `SeedSequence` spawning for distinct random streams ([NumPy random sampling reference](https://numpy.org/doc/stable/reference/random/parallel.html)).

Determinism is a debugging control, not a claim that simulation uncertainty disappeared. Report Monte Carlo standard errors or confidence intervals and rerun with independent seeds as a stability check. If parallel execution is introduced later, verify that it preserves named stream assignment and compare summaries within a predeclared tolerance.

## Tests and CI proportional to risk

Every pull request should run fast unit tests and a tiny deterministic fixture. High-value tests include:

- schema, uniqueness, null/range, timezone, and game-count checks;
- as-of joins and no-future-information tests;
- odds conversion and normalization invariants;
- probability bounds and sum-to-one checks;
- score/tiebreaker and utility calculations against hand-worked examples;
- fixed-seed simulation golden summaries (with tolerance for explicitly nondeterministic numerics);
- serialization round trips and manifest/hash completeness;
- an end-to-end smoke run that emits a decision packet without network access.

CI should fail on lint/type/test errors, missing lock-file updates, schema changes without migration/fixture changes, and accidental use of unpinned “latest” data. A scheduled job may run a replay of a known historical week and flag output drift for review. Pin third-party CI actions by full commit SHA when feasible; GitHub documents this as the stable way to select an action revision ([GitHub security hardening for Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#pin-actions-to-a-full-length-commit-sha)).

## Observability, drift, and health gates

Log structured run events rather than relying on print output: ingest start/end, source status, snapshot hash, age at cutoff, row counts, validation failures, model ID, simulation runtime/draws, and decision publication status. A dashboard is unnecessary at first; a run summary plus email/log alert is sufficient. Prometheus’s guidance distinguishes offline processing and batch jobs and emphasizes metrics for errors and latency ([instrumentation guidance](https://prometheus.io/docs/practices/instrumentation/)).

Before producing picks, enforce gates:

1. All required games exist exactly once and identifiers reconcile across sources.
2. The market snapshot is within a declared freshness window and has not crossed the cutoff.
3. No critical validation error or unresolved missing feature remains.
4. Model calibration/backtest metadata is present and compatible with the schema.
5. Simulation completed the requested draws and output passed probability/utility invariants.

Monitor data drift with simple, interpretable checks: missingness, category/cardinality changes, odds range and vig distributions, player-pick coverage, and feature distribution shifts against a recent baseline. Monitor outcome calibration after games settle (Brier/log loss, reliability bins, and realized-vs-predicted win rates), but do not “fix” a model midweek based on a single outcome. Alert on sustained degradation or a broken contract, not ordinary NFL randomness.

## Outages, stale feeds, and rollback

Use a source hierarchy agreed before the season: primary API, a second approved source, then the last valid snapshot. A fallback must be labeled with source, age, and confidence penalty; never silently substitute. If no sufficiently fresh market exists, produce a “hold/manual review” status or a conservative baseline (for example, last validated market snapshot plus explicit stale-data sensitivity), depending on the predeclared policy. Never blend snapshots from incompatible cutoffs without recording that fact.

Make the last approved decision packet and its manifests easy to locate. Rollback means selecting a prior model/data/run by immutable ID and regenerating only downstream artifacts; it does not rewrite raw data or Git history. Keep a dry-run mode that validates inputs and displays proposed picks without publication. Require a human confirmation before submitting picks, especially after any fallback or gate override.

## Weekly runbook

1. Freeze the cutoff and run ID; fetch and hash all sources. Record failures and ages.
2. Validate snapshots and build canonical data; inspect the run summary and any overrides.
3. Select a pre-registered model/config; do not tune on the current week’s result or leaked information.
4. Run the deterministic simulation and independent-seed stability check; archive artifacts.
5. Review the decision packet: picks, alternatives, EV assumptions, tiebreaker, stale-data flags, and gate status.
6. Human approves or invokes the documented fallback; publish the exact packet.
7. After games settle, ingest outcomes as a new immutable snapshot, score the decision, and append calibration/retrospective notes.

Incident records should include UTC timestamps, affected run IDs, symptom, root cause, whether picks were published, chosen fallback/rollback, and a prevention action. The runbook should define owners and deadlines, but avoid paging infrastructure for a one-person weekly script.

## Priority order

Implement first: immutable raw snapshots and hashes; cutoff-aware lineage; locked environment; deterministic seeds; validation gates; decision packets; and a rollback/fallback procedure. Next: chronological replay tests, experiment registry, calibration/drift reports, and CI dependency checks. Defer feature stores, online serving, Kubernetes, real-time alerting, and elaborate data catalogs until the decision volume or team size makes their operational cost worthwhile. These priorities directly protect the highest-EV-risk failure modes: leakage, stale/wrong odds, silent schema changes, irreproducible simulations, and unreviewed publication.
