# Dataset Audit and Feature Engineering

## Executive recommendation

Treat the pool as a time-stamped panel, not as a rectangular table of final picks. The prediction event is: *entrant e, for pool week w, submits (or last edits) a pick for game g at time t*. A valid feature is one that could have been known at the chosen decision cutoff, and a valid label is the eventual game result (plus the week score/tiebreak outcome) joined through a stable game identifier. Preserve every submission/revision if available; derive a separate “as-of-lock” snapshot for modeling. If only final spreadsheets survive, explicitly mark timing as unknown and downgrade claims about behavioral adaptation.

This is an inference from the pool design: players can optimize both weekly prizes and the season contest, so missingness, late edits, and entrant survival are likely behavior—not random clerical noise.

## 1. Define the observational units and keys

Use a normalized model with distinct entities:

* `season` (the season start year), `pool_week` (pool’s published week), and `game` (one scheduled contest);
* `entrant` (a persistent person/entry identity);
* `pick_event` (entrant × game × submission version, including submitted-at, edited-at, source file, and status);
* `pick_snapshot` (the latest eligible pick as of a declared cutoff/lock);
* `game_result` (winner, final score, played/cancelled/postponed status, completion timestamp);
* `market_snapshot` (book/source, quote timestamp, moneyline and any implied-probability transformation); and
* `entrant_week_outcome` (correct count, rank, prize/tiebreak fields).

The modeling grain should be explicit: game-level choice (one row per entrant-game at cutoff) for choice behavior; entrant-week for weekly ranking; and entrant-season for season strategy. Never silently mix these grains. A game-level row should have a unique `(pool_id, season, pool_week, game_id, entrant_id, snapshot_cutoff)` key. Enforce one eligible pick per entrant/game at lock, while retaining rejected, duplicated, or superseded versions in an audit table.

Canonical game identity should come from an authoritative schedule key rather than display text. nflverse documents `game_id` as season, week, away team, and home team and calls it the primary identifier across its data frames; it also notes that the season label is the season’s starting year even when games occur in January ([nflreadr schedule dictionary](https://nflreadr.nflverse.com/articles/dictionary_schedules.html)). Use that as a crosswalk candidate, but retain the source’s own ID, original date, and a manual exception table. Team abbreviations, relocated franchises, and home/away orientation should be canonicalized in a versioned team dimension.

**Validation contracts:** game IDs are unique in a schedule snapshot; each pick resolves to exactly one game; each game has exactly two distinct teams; home/away are not inferred from alphabetical order; season/week/type are consistent; and cross-source joins report unmatched and many-to-many rows rather than dropping them.

## 2. Longitudinal entrant identity

An entrant label in a workbook is not necessarily a person. Create an immutable internal `entrant_id`, with a source-label history and an identity-confidence field. Distinguish an entry (which may be sold/transferred), person/household, and account/login if those concepts exist. Handle renamed entries, spelling/case changes, duplicate names, replacement entries, withdrawals, and multiple entries by one person without silently merging them. A season-level “entrant” panel must include entry start/end and eligibility; otherwise a player who disappears looks like a strategically selective participant.

Use conservative deterministic matching (pool-provided identifier first; exact normalized identifier second; manual review for names). Do not use future picks, season rank, or outcomes to resolve identity: that is target leakage. Keep a crosswalk with `source_system`, raw value, normalized value, mapping decision, reviewer, and effective dates. Report analyses both by entry and, where defensible, by person/household; pooling duplicate entries can overstate behavioral evidence.

## 3. Missing-not-at-random picks and revisions

Represent missingness as a process. For every entrant-week-game, distinguish: not eligible, not invited, no submission, submission after cutoff, explicit “no pick,” invalid pick, game omitted because it was not yet on the schedule, and data capture failure. Add indicators and the last-known timestamp; do not impute a missing pick as a random team. Rubin’s missing-data framework says ignoring the missingness mechanism is justified under assumptions such as missing-at-random, not merely because a value is absent ([Rubin, *Inference and missing data*](https://doi.org/10.1093/biomet/63.3.581)).

Here, missingness is plausibly MNAR: a participant may skip when late, losing, uncertain, or unable to submit, and a late entrant may select a favorite or the obvious favorite. This is an inference to test, not a fact established by the file. Compare submission/absence rates by week, entrant history, game kickoff proximity, favorite status, and standings position. For sensitivity analysis, report (a) eligible-only, (b) treat no-pick as a defined operational action if pool rules do so, and (c) bounds or pattern-mixture scenarios for unobserved picks. Include missingness indicators as behavior features only when their availability at prediction time is genuine.

Do not overwrite edits. A revision ledger should contain `pick_version`, event time, received time, prior value, new value, actor/source, and acceptance reason. The model-facing snapshot is the last accepted version at cutoff. A “final pick” export made after games may encode corrections and must not be mistaken for what was knowable at lock.

## 4. Schedule quirks and results joins

Schedule state is time-dependent. NFL flexible scheduling can change the date/time and Week 18 is announced later; the NFL’s current procedure explicitly says initially scheduled games are tentative and subject to change ([NFL flexible scheduling procedures](https://www.nfl.com/international/ways-to-watch/flexible-scheduling-procedures)). Therefore store `scheduled_at` as-of each schedule publication, `actual_start_at`, venue/time zone, and all change events. Week number alone is not a date or a lock period. Postponements, cancellations, ties, neutral/relocated venues, international games, doubleheaders, and bye weeks need explicit statuses.

Join archived lines and results by canonical `game_id` plus source/version, never by “week + home team” alone. Keep pregame lines as observations with quote time, bookmaker/market, timezone, and whether the value is opening, a periodic snapshot, or closing. Do not use a retrospective “closing line” if the strategy’s cutoff predates it. Convert moneylines to implied probabilities with a documented vig treatment; retain raw quotes so transformations can be reproduced. Result data should include source retrieval time and a correction/version field; a later correction cannot retroactively become an input in an earlier backtest.

## 5. Feature availability and leakage controls

Define three times for every feature: `event_time` (when the underlying football event occurred), `available_time` (when the source made it observable), and `asof_time` (the cutoff at which the feature is materialized). A feature passes only if `available_time <= asof_time`. For a rolling feature, use strictly prior games when the decision is before kickoff; for a same-week feature, use only information released before that entrant’s lock. Injury, weather, line movement, announced starters, standings, and other news must be point-in-time snapshots, not current-state backfills.

Leakage examples include: final game result or weekly rank in an entrant’s current-week features; season totals that include the prediction week; a team’s full-season strength; a closing line observed after lock; post-edit “final” picks; identity resolution using later outcomes; and preprocessing (imputation, scaling, category discovery, clustering) fit on future folds. scikit-learn describes leakage as using information unavailable at prediction time and recommends splitting before fitting preprocessing, with pipelines to keep transformations within the training subset ([common pitfalls and leakage](https://scikit-learn.org/stable/common_pitfalls.html)).

Create a feature registry with name, semantic definition, source table/URL, raw columns, transformation, availability rule, timezone, missing-value meaning, and leakage owner. Every generated feature row should carry `feature_asof`, source version/hash, and a provenance reference. Reject a feature lacking an as-of rule.

## 6. Candidate features (with timing-safe definitions)

### Behavioral features

* entrant historical pick rate by team, favorite/underdog, home/away, and implied-probability bins, computed only through prior locks;
* recency-weighted tendencies and stability (entropy/concentration of team choices), with minimum-history/shrinkage flags;
* contrarianism: difference between entrant pick and market favorite, and distance from market-implied probability;
* consensus following: entrant’s agreement with contemporaneous pool consensus, computed from picks already observable at the chosen cutoff (or a separate “eventual consensus” feature explicitly prohibited in live mode);
* edit behavior: number of edits, minutes-to-lock, changed-team indicator, and whether a change follows a line movement—only if event logs and visibility rules support it;
* participation/late behavior: prior submission punctuality, missingness, and response to standings/prize position; and
* contest incentives: prior season score, current rank and weekly gap, but lagged so current-week outcomes never enter.

### Game and market context

* no-vig market win probability, favorite indicator, spread/total if available, and market disagreement across books;
* rest days, travel/time zone, bye status, home/away, international/neutral venue, and short-week indicator;
* team form through the cutoff: rolling win rate, point differential, offense/defense efficiency, turnover and explosive-play rates, with explicit sample sizes and shrinkage;
* opponent-adjusted strength estimated within each training window; and
* schedule congestion, prior overtime, and prior-game result, all lagged.

These are candidate hypotheses, not evidence of positive expected value. Given roughly 155 entries and one season, prefer a small preregistered feature set, strong regularization, and ablations against market-only and simple-consensus baselines.

## 7. Train/backtest design

Use rolling-origin evaluation by lock time. In each fold, train only on earlier locked weeks/seasons, validate on the next block, and test on a later block untouched until scoring. A gap is appropriate where labels, revisions, or feature publication can overlap the boundary. scikit-learn’s `TimeSeriesSplit` documents the rationale—ordinary cross-validation can train on future data and evaluate on the past—and provides a `gap` parameter to exclude observations immediately before the test set ([TimeSeriesSplit documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)).

For this panel, split at the decision-time boundary, then construct each fold’s historical aggregates inside the fold. Prevent entrant leakage according to the estimand: if forecasting existing entrants, historical observations for an entrant may precede the test period; if evaluating generalization to new entrants, hold out entrants and report that harder task separately. Never let the same game’s outcome-derived data or same revision stream cross a fold. Tune hyperparameters and cluster count only in training/validation; reserve a final season/week block for the honest estimate.

Evaluate the actual objective, not only pick accuracy: expected weekly points, season points, weekly-win rate, tiebreak performance, calibration/Brier or log loss for probabilities, and uncertainty intervals across weeks. Use paired comparisons against market favorite, market-probability sampling, and “follow pool consensus.” Account for dependence because all entrants face the same games; bootstrap by week (not individual pick rows) and disclose the small number of independent weeks.

## 8. Data-quality and reproducibility contract

At each ingest, record source URL/provider, retrieval timestamp, file hash, schema/version, timezone, license, transformation version, and row counts. The FAIR principles recommend persistent identifiers, rich metadata, and detailed provenance for reuse ([GO FAIR principles](https://www.gofair.foundation/fair-principles)). Preserve raw immutable artifacts and write normalized, derived tables separately.

Automated checks should fail loudly on duplicate keys, impossible teams/scores, result before kickoff, pick after declared cutoff in a supposedly frozen snapshot, line timestamp after cutoff, unexplained join loss, changing historical values without a new source version, and feature values that differ when materialized at the same as-of time. Produce an audit report with counts by week/source/status and a quarantine table for exceptions. Store a “known at cutoff” manifest per backtest fold so another analyst can reproduce precisely what the strategy was allowed to see.

## Prioritized implementation sequence

1. Write the data dictionary and grain/key contracts; build schedule and team crosswalks with exception logging.
2. Preserve raw pick versions and create lock-time snapshots; quantify missingness and entrant identity uncertainty.
3. Add point-in-time market snapshots and results, with archived source/version metadata.
4. Implement market-only and behavioral baselines, then a small timing-safe feature registry.
5. Run rolling-origin backtests with week-level uncertainty, leakage checks, and sensitivity analyses for MNAR and identity mappings.

The main go/no-go criterion is not an impressive in-sample cluster story. It is whether the same decision-time contract, joins, and provenance can be replayed for a historical lock and produce a calibrated improvement over market and consensus baselines.

