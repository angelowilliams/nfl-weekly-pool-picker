# Dataset audit and feature engineering: reproducible design for an NFL weekly pool

## Bottom line

Treat every recommendation as a *decision made at a stated cutoff*, not as a row in a permanently “corrected” spreadsheet. Preserve the original bytes, retrieval metadata, and parse version; build canonical relational tables with stable identifiers; and generate features with an explicit `available_at` timestamp. Training and backtests must use an as-of (point-in-time) join. This is the most important protection against accidentally using a final score, a later injury report, a closing line, or a revised standings table when those facts were unavailable to an entrant.

The NFL's own Game Statistic and Information System (GSIS) describes gamebooks as reports produced from league-wide game statistics, and says a PDF appears shortly after a game; the NFL support page likewise identifies gamebooks as containing the game's scores and statistics ([NFL GSIS](https://www.nflgsis.com/Help/About.html), [NFL Game Books](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books)). These are useful authoritative references, but the acquisition timestamp still matters: a postgame gamebook is valid for outcome labels, never for a pre-kickoff feature.

## Raw-to-canonical model

Use three layers, each versioned.

1. **Raw/landing.** Store the exact downloaded file or response (PDF, JSON, CSV, HTML), source URL, provider, retrieval time in UTC, HTTP metadata where available, content hash (for example SHA-256), byte count, and a parser/schema version. Never overwrite a raw object. A `source_manifest` row should record success, error, and expected-vs-observed row counts.
2. **Staged/parsed.** Extract fields without silently “fixing” them. Keep source labels, source row numbers, parse warnings, null reasons, and a link to the raw object. This makes an ambiguous team abbreviation or postponed kickoff reviewable.
3. **Canonical/serving.** Normalize names, types, keys, and units into documented tables. Corrections are new versions or mapping rows, not edits to history. Add `valid_from`, `valid_to`, and `available_at` where a value can change or become known later.

A minimal key scheme is `season`, `season_type`, `week`, and a stable `game_id` (provider ID plus a crosswalk, never a name/date concatenation alone). A `team_id` crosswalk maps provider IDs and historical abbreviations to one canonical team, retaining franchise relocation/name history. A game has `home_team_id`, `away_team_id`, scheduled and actual kickoff UTC, venue/time zone, status, and postponement/reschedule history. Enforce one canonical game row and one team-game row per team per game; permit a game to have multiple source observations.

The model should include:

| Grain | Suggested table and fields | Limitations/cautions |
|---|---|---|
| Entrant | `entrant(entrant_id, pool_id, display_name, membership_validity)` | Names are not identities; preserve an opaque ID and avoid demographic inference. |
| Pick | `pick(pool_id, entrant_id, season, week, game_id, submitted_at, selected_team_id, source_row, is_locked)` | Submission time and lock time define what was knowable; late edits and duplicate rows need an audit trail. |
| Game | `game(game_id, season, week, teams, kickoff, status, score, source_version)` | Final score/cover is a label only after completion; overtime and ties need explicit semantics. |
| Week | `week(season, week, regular/postseason, start/end, cutoff_at)` | Bye weeks, international games, flexing, and postponed games defeat simple calendar assumptions. |
| Standings | `standings_snapshot(as_of, team_id, wins, losses, ties, pct, rank, source_version)` | A current table must not be joined to an old week; tie-break ordering can be revised or source-specific. |
| Market | `market_snapshot(game_id, bookmaker/consensus, market_type, side, line, price, captured_at, available_at)` | “Opening,” “consensus,” and “closing” are different products; odds are not necessarily available to pool entrants. |
| Tiebreak | `tiebreak(pool_id, entrant_id, week, submitted_at, value, unit)` | Define whether the target is total points, margin, or another statistic and whether ties are possible. |

Use long-form picks and markets (one observation per entity/selection/time), then create wide model matrices only as a reproducible view. Keep the raw display name alongside canonical IDs so a reviewer can trace a recommendation back to the input.

## Audit workflow

Run an ingest audit before feature generation and fail closed on material anomalies:

- Verify hashes, file sizes, MIME/type, schema version, and retrieval timestamps. Record missing sources rather than substituting a later snapshot.
- Check key uniqueness and referential integrity: every pick references one entrant and one game; every team-game has exactly one home/away role; no game has the same team on both sides.
- Reconcile counts against the expected schedule (for example, games per week and 32-team participation), while allowing documented exceptions for bye, postponed, cancelled, and postseason rows.
- Normalize Unicode, whitespace, punctuation, abbreviations, and time zones deterministically. Maintain a reviewed alias table; reject unknown aliases instead of fuzzy-matching silently.
- Check domains and units (scores are nonnegative integers; spreads/odds have declared sign and scale; dates parse with timezone). Flag impossible kickoff order, duplicate picks, multiple locked picks, or a pick after lock.
- Compare independent sources where practical. Keep disagreements as discrepancy records with source priority and resolution rationale; do not overwrite the losing observation.
- Produce a machine-readable audit report (row counts, null rates, duplicate keys, outliers, unresolved mappings, and temporal violations) and a human-readable data dictionary. CI should fail on new unresolved high-severity findings.

W3C PROV is a useful vocabulary for this lineage: it models entities, activities, and agents involved in producing data and is intended to support quality and trust assessment ([W3C PROV overview](https://www.w3.org/TR/prov-overview/)). Represent a source file as an entity, an ingest/parser run as an activity, and the code/configuration/operator as agents; link each canonical row or feature view to its inputs and run ID.

## Temporal cutoffs and immutable snapshots

Define at least four times: `event_at` (kickoff or game completion), `published_at` (provider publication), `retrieved_at` (our observation), and `available_at` (the earliest time the value could reasonably be used). For a prediction made at `decision_at`, a feature is eligible only if `available_at <= decision_at`; an outcome label must have `event_at` after the decision and be sourced from a post-event snapshot. If publication delay is unknown, use the conservative retrieval time and mark the uncertainty.

Create immutable weekly snapshots keyed by `snapshot_id`, with a manifest of raw hashes, code commit, mapping-table version, feature-registry version, timezone, and cutoff policy. A rerun should reproduce the same snapshot; a source correction creates a new snapshot and a documented diff. Never use a mutable “latest standings” or “latest odds” table in historical evaluation.

Implement feature retrieval as an as-of join on entity key and time. Microsoft’s feature-store documentation explicitly states that point-in-time joins prevent target leakage by selecting values available at the label/observation time ([Microsoft point-in-time join concepts](https://learn.microsoft.com/en-us/azure/machine-learning/offline-retrieval-point-in-time-join-concepts?view=azureml-api-2)); Databricks similarly describes matching by primary key and timestamp with an AS-OF join ([Databricks point-in-time feature joins](https://docs.databricks.com/aws/en/machine-learning/feature-store/time-series)). These are implementation patterns, not permission to assume a provider’s timestamp is the true public availability time.

## Feature registry

Maintain one registry row per feature: stable name, owner, description, entity/grain, formula and unit, source columns, allowed lookback window, `available_at` rule, null/imputation policy, label leakage risk, code version, and test ID. Separate **raw facts**, **derived facts**, and **model features**. Materialize feature values with `feature_value_at`, `computed_at`, and `snapshot_id`; retain the registry and definition used by each run.

Recommended feature families (all computed only from prior games at the cutoff):

- **Game-level:** home/away, rest days, travel/time zone, surface/venue, neutral-site flag, weather if captured before kickoff, and opponent strength. These are contextual and can be missing or revised; weather forecasts must be distinguished from observed weather.
- **Team rolling form:** prior win rate, point differential, offensive/defensive efficiency, turnovers, explosive plays, and exponentially weighted averages over declared windows. Small samples, schedule strength, injuries, and coaching changes make these unstable; expose sample size and avoid postgame box-score leakage.
- **Week-level:** games remaining, bye indicators, schedule congestion, and pool cutoff. Do not derive “week” solely from calendar dates when the NFL flexes or postpones games.
- **Standings:** wins/losses/ties, conference/division rank, and games behind from the snapshot available at decision time. Standings are redundant with prior results and tie-break rules can differ; use them as a snapshot, not a future final ranking.
- **Market:** moneyline/spread/total, implied probability after declaring vig treatment, line movement, and time since capture. Record bookmaker, market type, side, price format, and timestamp. Closing lines are a strong benchmark but are unavailable at earlier cutoffs and can encode information not accessible to all entrants.
- **Pick/entrant:** entrant historical hit rate, team usage, pick concentration, duplicate selection, and submission lead time. These describe behavior, not game strength; strict privacy/access controls are needed, and sparse entrant histories should shrink toward a pool prior.
- **Tiebreak:** submitted total-points estimate, absolute distance from a market total, and historical calibration. The submitted value is available at submission; the realized total is a future label. Do not use the final score or post-lock edits.

Keep features that could be legitimately available but absent as null plus a missingness indicator; distinguish “not applicable” from “not yet published.” Never forward-fill across a decision cutoff unless the registry explicitly permits it.

## Tests and documentation

Unit-test parsers with fixed source fixtures and golden canonical rows. Add property tests for ID normalization, timezone conversion, home/away symmetry, and odds sign conventions. Add temporal tests asserting every feature’s `available_at` is no later than `decision_at`, no rolling aggregate includes the current game, and labels are strictly post-cutoff. Add integration tests for schedule cardinality, team crosswalk coverage, duplicate locked picks, and snapshot reproducibility (same manifest and code yields identical hashes). Include “negative controls”: deliberately inject a final score or closing line and confirm the leakage test fails.

Document the pool rules, lock/cutoff policy, schedule exceptions, source hierarchy, market definitions, units, tie handling, revision policy, and known blind spots. Publish a schema/data dictionary and a feature card per high-impact feature. Track dataset and model evaluations by season/time (rolling-origin or season holdout), not random row splits that mix games from the same week or future seasons. Report coverage, calibration, confidence intervals, and performance against simple baselines; a pool picker is decision support, not evidence that an outcome is predictable.

## Practical limitations

No audit can recover information never captured (late injury news, private pool communication, exact line visibility, or an entrant’s true decision time). Provider revisions create a choice between “what was known then” and “best current historical truth”; preserve both via snapshot IDs and label them clearly. Market prices may be licensed, delayed, or unavailable, and NFL records can change after review. Finally, correlated picks, a small number of weekly observations, and changing rules/teams mean apparent feature importance can be fragile. The durable deliverable is therefore a replayable evidence trail and honest uncertainty, not a single definitive ranking.
