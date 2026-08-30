# Dataset Audit and Feature Engineering

## Decision

Build a versioned, point-in-time data product before attempting player archetypes or Monte Carlo optimization. The reliable unit is not a cell in a final workbook: it is an entrant's submitted (and possibly revised) choice for one scheduled game at a declared cutoff. A final spreadsheet can be an excellent historical source, but it does not by itself prove when a pick, market price, or standing was knowable. Where historical timestamps are absent, retain the data but label the timing assumption and do not claim to have replayed live behavior.

The first target is a minimum trustworthy dataset (MTD): lossless raw inputs, reconciled games and outcomes, auditable final picks, and only deadline-eligible market data. This is sufficient for transparent baselines and cautiously estimated entrant tendencies. With one season and roughly 155 entries, it is not sufficient evidence for a large feature set or stable psychological clusters. Treat archetypes as optional, fold-specific summaries—not as ground truth—and require out-of-time improvement over simpler models.

Tidy, relational records make this separation practical: one observational unit per row and one variable per column [Wickham, *Tidy Data*](https://doi.org/10.18637/jss.v059.i10). NFL schedule and game-book material are appropriate authorities for reconciling game identity and final outcomes; game books contain scores and statistics but are postgame artifacts, hence labels rather than pregame inputs ([NFL Game Books](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books)).

## Data model and grains

Keep raw, canonical, and feature layers separate and immutable by version.

| Layer | Purpose | Non-negotiable provenance |
|---|---|---|
| Raw / landing | Exact received workbook and external responses | hash, source reference, retrieval time, file/sheet/cell or response location, parser version |
| Canonical | Typed, normalized entities and event history | source hash/location, transform version, explicit null/status reason |
| Feature / snapshot | Values materialized as known at one decision cutoff | `as_of_utc`, source version/hash, transformation, availability rule, leakage review |

Use opaque stable IDs. Preserve raw display values for audit, but never join on row number, display name, or a team abbreviation alone.

| Table (grain) | Essential fields and rules |
|---|---|
| `source_asset` (one retrieved artifact) | `asset_id`, SHA-256, source reference, retrieved UTC, parser/version, access/permission record. Never overwrite raw bytes. |
| `pool_week` (pool season/week) | `pool_id`, `season`, `pool_week`, NFL week/type, `pick_deadline_utc`, scoring rule/version, tiebreak game/rule. Pool week and NFL week are separate keys. |
| `entrant` and `entrant_alias` (entry/person mapping) | opaque `entrant_id`; raw/normalized display values; effective dates; mapping decision, reviewer, and confidence. Distinguish an entry from a person or household when the pool permits multiple entries. |
| `team` (franchise identity) | canonical `team_id`, provider IDs/abbreviations, name, validity period. A versioned lookup protects joins across naming and relocation changes. |
| `game` and `game_schedule_version` (scheduled contest / schedule observation) | stable provider `game_id` where available; season/type/week; home/away team IDs; scheduled and actual kickoff UTC; venue/time zone; game status and reschedule history. If a source ID is unavailable, use a documented, collision-checked derived key. |
| `pick_event` (entrant × game × revision) | submitted/received UTC, selected raw and canonical team, status, revision number, source location, acceptance reason. Retain superseded and invalid events. |
| `pick_snapshot` (entrant × game × cutoff) | the last accepted event at the declared cutoff. Enforce at most one eligible pick per entrant/game/cutoff. |
| `outcome_version` (game result source/version) | final home/away scores, winner, completion time, tie/no-contest/postponed status, retrieval time and correction version. |
| `tiebreak_guess` (entrant × pool week) | specified game ID, raw guess, parsed home/away scores, submitted UTC, validity/status. Store the actual tiebreak scoring rule separately. |
| `market_snapshot` (game × book × market × quote time) | raw American odds (and optional spread/total), quote/availability UTC, source, book, market status and snapshot type. Derived implied probabilities must retain their method and raw inputs. |
| `entrant_week_outcome` (entrant × pool week) | correct count, weekly/season points, rank, prize/tiebreak outcome. This is an outcome table, never a same-week feature source. |

The principal model grain is `entrant_id × game_id × pick_deadline` for predicting a choice. Weekly rank and prize logic belong at entrant-week grain; season strategy belongs at entrant-season grain. Do not silently mix these estimands.

## Point-in-time contract and joins

Every usable value needs three distinct times: the underlying event time, when its source made it available, and the feature's `as_of` cutoff. A feature is eligible only when `available_at <= as_of_utc`; use a conservative buffer when a historical timestamp is uncertain. Store UTC plus original timestamp and timezone. `submitted_at`, pick deadline, kickoff, quote time, game completion, and retrieval time are not interchangeable.

Reconcile workbook games to an authoritative schedule using canonical teams, home/away orientation, date/kickoff, and season/week. Require a one-to-one match; quarantine ambiguous, unmatched, or many-to-many rows. Do not join by workbook position or “week + home team” alone: flexible scheduling, postponed games, international games, and changed kickoff times break those assumptions. NFL flexible scheduling explicitly makes initially scheduled games subject to change ([NFL flexible scheduling procedures](https://www.nfl.com/international/ways-to-watch/flexible-scheduling-procedures)). Represent ties, cancellations, postponements, neutral sites, doubleheaders, byes, and postseason separately rather than fabricating normal outcomes.

For odds, join on `game_id`, market, book, and quote time. Store the original American odds and calculate implied probabilities reproducibly: positive `ml` gives `100/(ml+100)`; negative `ml` gives `-ml/(-ml+100)`. For a two-outcome market, normalize the two raw implied probabilities to remove overround and retain the overround itself. A deadline snapshot is not interchangeable with an opening, consensus, or closing line. Do not backfill a closing line as the price available at lock; missing/stale quotes need explicit status and a documented fallback hierarchy.

## Audit, identity, and missingness

Before features, produce a repeatable ingest audit. Inventory sheets, hidden rows/columns, merged cells, formulas, duplicate headers, repeated regions, and parser warnings. Retain blank, `N/A`, `-`, zero, formula error, and unparseable text as distinct raw states. Profile types, allowed values, unique/null counts, and missingness by field, entrant, game, week, source, and time-to-deadline bucket.

Automated contracts should at least enforce:

- unique canonical games and valid distinct home/away teams;
- one resolved entrant and one valid participating team for each accepted pick;
- one final snapshot pick per entrant/game/cutoff, with revisions retained separately;
- valid foreign keys, scores, weeks, and temporal order (quote/pick before the relevant cutoff; result after game completion);
- outcomes whose winner agrees with scores, and no invented score for unplayed games;
- zero unresolved rows in the modeling extract, with all exceptions in a quarantine/adjudication log; and
- repeat import of the same source hash produces the same canonical output and checksums.

Identity needs an audit trail because workbook labels are not necessarily people. Match pool-provided IDs first, then exact conservative normalized values; send other candidates for review. Never merge names differing by initials, suffixes, household membership, or spelling without evidence, and never use later picks or outcomes to decide identity. Track first/last eligible week and membership status so churn is not mistaken for an archetype shift. Run behavioral analyses under reasonable alternate alias decisions when uncertainty remains.

Missingness is a state, not a team selection. Distinguish `not_eligible`, `not_in_pool`, `not_submitted`, `late`, `invalid`, `game_not_offered`, `parser_failure`, and `unknown`. Do not impute a team. It is plausible—not established—that omissions and late edits are strategic, so test their association with timing and prior observable standing, and model participation separately from conditional team choice. Ignoring a missingness mechanism requires assumptions such as missing at random [Rubin, *Inference and missing data*](https://doi.org/10.1093/biomet/63.3.581). Report complete-case and policy-consistent sensitivity results for ambiguous missing picks.

## Feature roadmap

Keep the two predictive problems separate:

1. `P(team wins | deadline-eligible game information)` supplies game uncertainty.
2. `P(entrant picks team | prior entrant behavior, game information, permitted pool information)` supplies opponent-choice simulations.

For each feature, register definition, source fields, source/version, transform, availability rule, null semantics, and owner. Require a source timestamp and `as_of` value; reject features without them.

**Stage 0 — minimum, interpretable baselines.** Use de-vig market probability, favorite and home indicators, and only schedule context demonstrably available by lock. Add strict-prior entrant aggregates: participation, favorite/underdog rate, market agreement, team concentration, and pick accuracy/weekly points as historical descriptive values. Use shrinkage to a population rate, sample-size/minimum-history flags, and uncertainty; a few upset choices are not an archetype. If timely submissions are observable, current-cutoff consensus share may be used only from picks visible before the decision cutoff, with its count and visibility policy. Otherwise omit it.

**Stage 1 — behavioral and contest state.** Add recency-weighted and shrunk preference features: implied-probability-bin choices, contrarianism, entropy/concentration, repeat-pick propensity, submission lead time and revisions, tiebreak participation/calibration, and lagged standings/rank/distance to leader. Use contest-state features only if the pool actually exposed them before the pick deadline. Use leave-one-entrant-out population aggregates where an entrant's own pick would contaminate the statistic.

**Stage 2 — richer, only with timestamped history and demonstrated lift.** Consider line movement, spread/total, multi-book dispersion and quote age; rest, travel, international/neutral-site, short-week, and reschedule status; then dated team strength, injury, weather, and roster information. A source's current historical table is not evidence that its old value was published then.

Defer high-dimensional text/news feeds, unconstrained interactions, per-book microstructure, and elaborate football features until multiple seasons or equivalent repeated history exist. Cluster labels, if used, must be fit entirely within each training fold, have a minimum-size/stability check, and be compared with no-cluster and shuffled-label controls. Continuous, shrunk behavior features are the default.

## Leakage controls and validation

The leakage boundary is the pool's decision deadline. Prohibit final scores/winners, postgame box scores, final weekly rank, season-end standings, future picks/participation, after-lock injuries/news, and closing prices unavailable at lock. Strictly lag rolling statistics. Fit imputation, scaling, encoders, feature selection, clustering, and hyperparameter tuning inside each training fold—not on all seasons first. Scikit-learn likewise defines leakage as use of unavailable information and recommends splitting before preprocessing [common pitfalls and leakage](https://scikit-learn.org/stable/common_pitfalls.html).

Use rolling-origin evaluation at the deadline: train only on earlier locks, freeze the complete pipeline, materialize the next week/block from its allowed snapshot, and score it. Keep all rows from a decision week together when shared game/pool data could leak across the split; add a gap when data-arrival timing is uncertain. Report separate returning-entrant and cold-start/new-entrant performance. `TimeSeriesSplit` exists for time-ordered data and supports an exclusion gap, but fold construction must still respect this panel's shared-week information [TimeSeriesSplit documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html).

Backtest the entire decision process: cutoff, odds snapshot, feature manifest, candidate pick set, simulation seed, pool payout, tie and tiebreak rule. Compare with market favorite, market-only, pool-consensus where live-eligible, and no-behavior baselines. Report probability calibration (Brier/log loss where applicable), pick/points performance, weekly-win and season utility, regret versus feasible picks, and week-clustered uncertainty intervals. Use placebo/permutation checks (for example shuffled entrant identities) and a deliberately forbidden future feature to ensure the leakage test fails when it should. A positive retrospective mean alone is not evidence of positive EV.

## Privacy, acceptance gates, and implementation order

Picks, timestamps, names, and household relationships are behavioral data. Pseudonymize before analysis; keep raw workbooks and the alias key separately encrypted and access-controlled; minimize collection; set retention/deletion rules; and publish only aggregates with small-cell suppression. De-identification reduces linkage risk but does not eliminate re-identification risk [NISTIR 8053](https://www.nist.gov/publications/de-identification-personal-information); use NIST's Privacy Framework to manage it ([NIST Privacy Framework](https://www.nist.gov/privacy-framework)). Rich metadata and provenance are also central to reliable/reusable data under the [FAIR principles](https://www.gofair.foundation/fair-principles).

Do not advance past the MTD until all of the following are true:

1. Raw assets, permissions, hashes, parser versions, and a reviewed data dictionary are recorded.
2. Pool calendar, deadlines, scoring/tiebreak, identity policy, revision policy, and missing-pick policy are documented.
3. Every modeling game and accepted pick resolves uniquely; unresolved exceptions are quarantined, not dropped or guessed.
4. Final pick and tiebreak status is explicit for every expected entrant-game/week; key, range, score, and temporal contracts pass.
5. Each market and feature value has a reproducible as-of source/version; injected future data causes the point-in-time test to fail.
6. A clean rerun recreates audit counts, canonical checksums, fold boundaries, features, and backtest configuration from the manifest.
7. Any strategy claim beats preregistered baselines out of time with uncertainty, and survives reasonable identity, timing, market-fallback, and missingness sensitivity checks.

Implementation order: (1) define contracts, sources, and pool rules; (2) archive raw inputs and build the schedule/team/identity crosswalk with quarantine; (3) create revision-aware cutoff snapshots, outcome versions, and the audit report; (4) add deadline-eligible odds and Stage 0 baselines; (5) run point-in-time rolling backtests; then (6) introduce one Stage 1/2 feature block at a time only when it provides stable out-of-time decision value. This sequence protects the project from producing a polished model on data that could never have existed at the time of the pick.
