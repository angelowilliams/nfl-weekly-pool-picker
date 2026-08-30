# Dataset audit and feature engineering

## Scope and position

This is a design memo, not an inspection of the workbook or execution of project code. The historical workbook should be treated as an event log of submitted choices, not as a modeling-ready table. The recommended first deliverable is a versioned, tidy relational dataset plus an audit report. Tidy data (one observation per row, one variable per column, one observational unit per table) improves both cleaning and analysis [Wickham, *Tidy Data*](https://doi.org/10.18637/jss.v059.i10). NFL’s official schedule and game books are appropriate reconciliation authorities for games, dates, scores, and statistics [NFL schedule](https://www.nfl.com/schedules), [NFL Game Books](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books).

The central modeling unit should be `entrant_id × season × pool_week`, with a separate `game` table and a long `pick` table. Preserve raw values and provenance; derive normalized values in a subsequent layer. This makes it possible to distinguish a genuine behavioral signal from a parsing artifact and to replay the exact information available at the pick deadline.

## Evidence, assumptions, and recommendations

**Evidence.** NIST’s quality guidance calls out data definitions, relationships between fields, missing/anomalous values, temporal aspects, provenance, and fitness for use as explicit assessment concerns [NIST AI RMF data exploration guidance](https://www.nist.gov/document/14evaluationbreakoutreportpdf). NIST defines reproducibility as substantially reproducing results with identical data and methods, with transparency about data, assumptions, and procedures [NIST information quality standards](https://www.nist.gov/director/nist-information-quality-standards). FAIR guidance likewise recommends rich metadata, interoperability, and detailed provenance [GO FAIR principles](https://www.gofair.foundation/fair-principles).

**Assumptions to verify with the pool administrator.** A “week” means the pool’s scoring week rather than simply the NFL calendar label; submitted picks may have late edits; one row/column may encode multiple games; entrants can join, leave, rename, or submit on behalf of another person; and the tiebreak score applies to the specified final game. Moneyline snapshots may not be available at the exact deadline. None of these should silently become a data rule: record them in a data contract and mark unresolved cases.

**Recommendation.** Build three immutable layers:

1. `raw`: byte-identical source files, source URI/path, retrieval timestamp, SHA-256, workbook/sheet/cell coordinates, and parser version.
2. `canonical`: normalized entities, typed values, explicit nulls, and one-to-many relationships.
3. `features`: deadline-safe, point-in-time features with a manifest naming source, as-of timestamp, transform, and leakage status.

## Proposed schema and data dictionary

| Table | Required fields | Meaning / constraints |
|---|---|---|
| `source_asset` | `asset_id`, `sha256`, `source_ref`, `retrieved_at_utc`, `parser_version` | Immutable provenance and reproducibility record. |
| `pool_week` | `season`, `pool_week`, `nfl_week`, `pick_deadline_utc`, `scoring_close_utc`, `tiebreak_game_id` | Explicit mapping between pool and NFL calendars; deadline is the information cutoff. |
| `entrant` | `entrant_id`, `display_name_raw`, `display_name_normalized`, `first_seen`, `last_seen`, `identity_confidence`, `identity_source` | Use a stable pseudonymous ID. Never infer two people are the same from name alone without a documented rule. |
| `game` | `game_id`, `season`, `nfl_week`, `kickoff_utc`, `home_team_id`, `away_team_id`, `status`, `home_score`, `away_score`, `winner_team_id` | One row per scheduled game; scores/winner are postgame labels and must be unavailable to pre-kickoff features. |
| `team` | `team_id`, `canonical_name`, `official_abbreviation`, `valid_from`, `valid_to` | Versioned lookup for relocations/name changes. NFL publishes team abbreviation codes in its rulebook [NFL team codes](https://operations.nfl.com/rules-officiating/2026-nfl-rulebook). |
| `pick` | `entrant_id`, `pool_week`, `game_id`, `submitted_at_utc`, `pick_team_id`, `pick_raw`, `is_valid`, `revision_no`, `source_cell` | Long form; enforce exactly one final pick per entrant/game at the cutoff, while retaining revisions. |
| `tiebreak` | `entrant_id`, `pool_week`, `game_id`, `guess_home_score`, `guess_away_score`, `guess_raw`, `submitted_at_utc` | Parse score as two nonnegative integers; retain unparseable text and missingness reason. |
| `market_snapshot` | `game_id`, `market`, `book`, `captured_at_utc`, `home_ml`, `away_ml`, `draw_ml`, `source_ref` | Keep raw odds and market metadata; calculate vig-adjusted implied probabilities only from the snapshot available before the deadline. |
| `weekly_result` | `entrant_id`, `pool_week`, `correct_count`, `rank`, `weekly_points`, `season_points`, `tiebreak_error` | Outcome table generated after games finish; never join into training features for the same week. |

Store both `nfl_week` and the pool’s `pool_week`; bye weeks, international games, postponed games, and doubleheaders make positional columns unreliable. A canonical `game_id` should be a stable source identifier where available; otherwise derive a collision-checked key from season, kickoff, and sorted team IDs, retaining the derivation rule.

## Audit checklist

### Structure and types

- Inventory every sheet, hidden row/column, merged cell, formula, header, footer, duplicate header, and repeated section; record coordinates and parser warnings.
- Produce row/column counts, inferred type, allowed values, min/max, unique count, and null count for every field.
- Assert primary-key uniqueness (`game_id`, and `entrant_id + pool_week + game_id` for final picks), foreign-key coverage, and no impossible scores, teams, weeks, or timestamps.
- Preserve blank, `N/A`, `-`, zero, and formula-error as distinguishable raw states before canonical nulling.

### Missingness and anomalies

Report missingness by sheet, week, entrant, game, and submission-time bucket; test whether missingness is concentrated among late submissions, particular entrants, or games. Treat missingness as potentially informative (a skipped game, non-participation, or parsing failure), but never impute a pick as a team. Add reason codes such as `not_submitted`, `not_in_pool`, `parser_failure`, `not_applicable`, and `unknown`; add an indicator only when its semantics are understood. Flag duplicate submissions, contradictory revisions, impossible tiebreak scores, and a pick on a game outside that pool week for adjudication.

### Entrant identity and turnover

Create an alias map from raw display names to stable pseudonyms, with confidence (`exact`, `administrator-confirmed`, `probable`, `unresolved`) and an audit trail. Normalize case/whitespace only for candidate matching; do not collapse names differing by initials, household, or suffix without evidence. Quantify entrants first/last seen by week, entrant-week participation, joiners/leavers, and name changes. Run behavioral clustering only on historical observations available at that point and report sensitivity to unresolved identities; otherwise turnover can masquerade as archetype change.

### Games, teams, picks, and tiebreak extraction

Normalize team names through a versioned lookup and retain raw text. Reconcile each workbook game to the authoritative schedule by season/week/date/home-away teams; require one-to-one matching and quarantine ambiguous matches. Parse picks from cells using an explicit grammar (team token, optional punctuation); never use fuzzy matching without an approval queue. Capture revisions and choose the latest valid pick submitted by the deadline, not the last value in the workbook. Parse the tiebreak as `(home_score, away_score)` only when ordering is documented; calculate absolute total-score error and absolute margin error separately. Confirm which “last game” is the tiebreak game from the pool rule, not workbook order.

### Timing

Convert all timestamps to UTC while retaining original timezone and raw string. Define `submitted_at`, `deadline`, `kickoff`, and `captured_at` distinctly. For every feature, store `as_of_utc`; a feature is eligible only if its source timestamp is no later than the submission deadline (with a conservative buffer for uncertain timestamps). Games already kicked off at submission should be explicitly handled by policy—exclude, lock, or model as a separate state. Late/retroactive edits are labels for a data-quality report, not evidence available to a live strategy.

### Market joins

Join odds by canonical `game_id`, book/market, and snapshot time—not by row order or team string. Keep American odds, convert to raw implied probabilities (`100/(ml+100)` for positive, `-ml/(-ml+100)` for negative), and normalize over the mutually exclusive outcomes to remove overround; retain the overround itself. Record line movement, missing books, stale snapshots, and whether a price is opening, closing, consensus, or a contemporaneous quote. Do not substitute a closing line for a deadline line in backtests. Use a fixed source hierarchy and preserve source failure status.

## Candidate deadline-safe features

Features should be generated from prior weeks only unless explicitly labeled “current-week pre-deadline.” Candidate groups:

- **Market/game:** vig-adjusted home win probability, log-odds, home-field indicator, kickoff rest/time-zone/travel proxy, divisional/conference indicator, and market disagreement/dispersion.
- **Entrant behavior:** rolling pick rate by team and favorite/underdog bucket, rolling agreement with market favorite, contrarian rate, unique-team concentration, repeat-pick/streak propensity, pick entropy, participation rate, average submission lead time, revision count, and tiebreak calibration/error. Use shrinkage toward the population mean and minimum-history flags; raw rates from a handful of picks are unstable.
- **Population/strategic:** fraction of entrants selecting each team, market-vs-pool disagreement, entrant’s percentile of season standing before the week, prior weekly rank, cumulative points, and estimated contest-risk state. Compute these from information available immediately before the deadline and use leave-one-entrant-out versions where the entrant’s own pick would contaminate a population statistic.
- **Tiebreak:** prior absolute total and margin errors, bias toward high/low totals, and calibration by game context. Keep tiebreak prediction separate from winner-pick modeling because its target and payoff differ.

Do not treat player names, raw cell positions, postgame scores, final standings, or future-season participation as predictors. Avoid high-dimensional team one-hot variables without season-aware treatment; team identity and schedule structure evolve.

## Leakage traps and validation design

The primary leakage boundary is the pick deadline, not game kickoff alone. Common traps are using closing odds, final scores, postgame injuries/box scores, final season rank, the eventual weekly winner, full-season entrant statistics, or a randomly shuffled split. Scikit-learn explicitly warns that ordinary cross-validation can train on future data and evaluate on the past; its `TimeSeriesSplit` is intended for ordered data and supports a `gap` between train and test [TimeSeriesSplit documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html). Also beware preprocessing fitted on all weeks, population rates including the target entrant’s future pick, duplicated revisions, and team-name joins that accidentally match a later game.

Use rolling-origin evaluation: train on weeks strictly before validation week, freeze transforms/encoders/imputation, then score the next week; include a gap for data-arrival latency. Group all rows from a week together so games in one week do not cross folds. For entrant-behavior models, assess a cold-start split (new entrant) and a returning-entrant split. Backtest the complete decision process, including available odds, submission deadline, candidate pick set, simulation seed, and contest scoring. Compare against transparent baselines: market favorite, random valid pick, pool-majority pick, and a no-clustering strategy. Report log loss/Brier if probabilities are produced, pick accuracy, points, weekly win rate, regret versus the best feasible pick set, calibration, and uncertainty intervals—not only mean EV.

## Provenance, reproducibility, and privacy

Maintain a manifest containing source hashes, retrieval times, schema version, team-map version, timezone database version, odds conversion formula, feature definitions, code/package lockfile, random seeds, fold boundaries, and configuration. Every feature column should have a machine-readable lineage entry (`source_table`, `source_fields`, `as_of_rule`, `transform`, `allowed_nulls`, `leakage_review`). A clean-room rerun should recreate row counts, hashes, audit findings, and model outputs within declared floating-point tolerance. FAIR’s emphasis on metadata and provenance supports this practice [GO FAIR](https://www.gofair.foundation/fair-principles); NIST similarly emphasizes traceable methods and supporting data [NIST](https://www.nist.gov/director/nist-information-quality-standards).

Pool picks are behavioral data about identifiable people. Keep raw names and contact information out of the modeling artifact; replace names with random, non-semantic IDs, encrypt the raw workbook and alias key, apply least-privilege access, and publish only aggregate results. Set retention/deletion rules and obtain participant permission appropriate to the pool. NIST describes de-identification as removing identifying information so records cannot be linked to specific individuals, while warning that re-identification risk must be considered [NISTIR 8053](https://www.nist.gov/publications/de-identification-personal-information); its Privacy Framework is designed to identify and manage privacy risk [NIST Privacy Framework](https://www.nist.gov/privacy-framework). Avoid releasing small-cell archetype summaries that make a person obvious.

## Acceptance criteria (before modeling)

1. Every source asset has a hash, owner/permission record, parser version, and immutable raw copy.
2. A reviewed data dictionary and pool-week calendar define each field, unit, timezone, allowed values, null reason, and target role.
3. All game rows reconcile one-to-one to an authoritative schedule; all team aliases map through a versioned lookup; unresolved rows are zero in the modeling extract.
4. Pick extraction has a documented revision/deadline rule, with 100% of final picks classified as valid, missing-with-reason, or quarantined; tiebreak parsing has the same status.
5. Primary/foreign-key, range, duplicate, temporal, and score invariants pass automatically; an audit report records counts and exceptions.
6. Each feature passes a point-in-time test proving no source timestamp exceeds its as-of deadline; a deliberate “future value” test demonstrates that leakage checks fail when leakage is injected.
7. Rolling-origin and cold-start backtests are reproducible from the manifest, with frozen preprocessing per fold and fixed seeds.
8. Model tables contain pseudonymous entrant IDs only; raw identity data are access-controlled, and aggregate reporting meets a small-cell privacy threshold.
9. The strategy must beat stated baselines out of sample with uncertainty reported; otherwise the evidence is insufficient to claim positive EV.

## Short operational checklist

Before accepting a new weekly file: hash and archive it; inventory sheets and formulas; validate the calendar and schedule join; append raw submissions and revisions; resolve identity aliases; run schema/range/key/timestamp checks; snapshot deadline-eligible odds; generate the feature manifest; freeze the week; then run the backtest and record seed/configuration. Never repair the raw file in place.
