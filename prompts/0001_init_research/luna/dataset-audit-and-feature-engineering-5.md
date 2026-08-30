# Dataset audit and feature engineering

## Opinion in brief

The minimum trustworthy training set is a lossless, append-only record of what each entrant submitted, for which game/week, and when it was submitted, joined to a versioned schedule and the final game result. Preserve the original workbook and every import decision; produce normalized tables for modeling, but never replace the source. A model should first beat simple baselines (market favorite, historical entrant/team rates, and a consensus pick) under walk-forward validation. The proposed “player archetype + market” idea is plausible, but one season and about 155 entrants is far too small for a large feature catalog. Add features in staged blocks and require out-of-time uplift, calibration, and economic/contest utility—not in-sample fit.

## 1. Canonical data model

Use stable opaque IDs rather than names as keys. A `game_id` should be a league/provider ID when available; otherwise derive a documented key from season, week, kickoff timestamp, and canonical home/away team IDs (and retain a collision check). `entrant_id` must be assigned once and kept separate from display names. `team_id` should be a stable league identifier, with a mapping table for abbreviations, relocations, and historical names. Never key a join on a spreadsheet row number or a team abbreviation alone.

Recommended normalized tables:

* `raw_submission_file`: file hash, source/path, received time, parser version, sheet/range, and an immutable copy or pointer to the original.
* `entrant`: `entrant_id`, source display name, aliases, and optional privacy/redaction status.
* `game`: `season`, `week`, `game_id`, home/away `team_id`, scheduled kickoff (UTC), venue/time-zone, status, and schedule-source/version.
* `pick`: one row at entrant–week–game granularity: `entrant_id`, `season`, `week`, `game_id`, `pick_team_id`, submission timestamp (UTC), source row/column, validity/status, and an explicit missing indicator. A uniqueness constraint should allow at most one accepted pick per entrant/game (or represent revisions separately in `pick_revision` and select the rule-defined final submission).
* `outcome`: final home/away points, winner, overtime flag, game completion timestamp, source, and correction/version metadata. Keep postponed/cancelled games as statuses, not fabricated outcomes.
* `tiebreak_guess`: entrant/week/game (or the pool’s specified final-game identifier), guessed home and away scores, submitted time, raw text, parsed values, and validity. Store the exact tiebreak rule separately: absolute total-score error, absolute margin error, or another rule must not be guessed silently.
* `market_snapshot`: game, book/provider, market, quote timestamp, home/away moneyline, spread/total if available, and line status. Store raw quotes plus normalized decimal probabilities and the method used to remove vig.

The NFL describes its official Game Books/Game Summaries as containing every score and stat and exposes them through game centers, making them a strong final-outcome source ([NFL Game Books](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books)). Use a schedule/game-ID source and a separate market source, record both, and reconcile disagreements instead of silently overwriting values.

## 2. Raw preservation, time, and outcome semantics

Keep raw `.xlsx` bytes (or a content-addressed archive), sheet names, cell coordinates, formulas/values as received, and a SHA-256 hash. Normalize into long-form records with a deterministic parser. Every derived row should carry `source_file_hash`, `source_location`, `ingested_at`, `parser_version`, and `transform_version`; this makes a suspicious pick traceable back to a cell.

Use UTC for storage and preserve the original timezone and local timestamp. Distinguish `scheduled_kickoff`, `submission_at`, `market_quote_at`, `game_started_at`, and `game_completed_at`; these are not interchangeable. Define an as-of cutoff (for example, the pool’s actual lock time) and select only information observable by that instant. For a historical “what could we have known?” replay, do not use a later closing line unless it was actually available before lock. A game outcome is unavailable until the game is final; corrections after final should create a new outcome version, not mutate the old training snapshot.

The score label should be computed from final outcomes using the pool’s actual scoring rule: `correct = (pick_team_id == winner_team_id)`, with an explicit treatment for ties, no-contest, postponed, and missing games. Do not convert an unplayed game to a loss. Tiebreak guesses are a separate regression/ranking target and should be evaluated only for weeks where the rule applies; retain both raw guess and parsed numbers so parser errors cannot become model signal.

## 3. Minimum viable trustworthy dataset (MVT)

Before adding any “smart” feature, require these checks:

1. One canonical game row per scheduled contest; no duplicate IDs, impossible team pairings, or week/season mismatches.
2. Every accepted pick resolves to exactly one game and one valid team in that game. Report unknown names and unassigned entrants rather than dropping them.
3. Pick counts by entrant/week and game coverage are auditable; missing submissions and blank cells are distinct from an intentionally omitted pick.
4. Outcomes are final and sourced; winner and score agree, and postponed/cancelled statuses are represented.
5. Submission and quote timestamps are parseable, timezone-aware, and satisfy basic ordering checks (submission before game start; quote as-of its stated time).
6. Re-running the import on the same raw hash yields byte-identical normalized output and the same row-level checksums.
7. A data-quality report records row counts, duplicate counts, invalid references, missingness by field/week, and corrections. Fail closed for identity/outcome errors; warn (and carry an indicator) for optional feature gaps.

This MVT is enough to estimate entrant pick rates, favorite/underdog selection, weekly score, season score, and simple behavior clusters. It is not enough to claim a stable positive expected value: with one season, effective sample size is limited and entrant behavior may change when prizes or rules change.

## 4. Feature roadmap, prioritized by value and risk

### Stage 0: baselines (high value, low complexity)

* Market implied win probability at the latest permitted pre-lock snapshot; preserve both raw odds and vig-removal method.
* Favorite indicator, home indicator, game week, and days/rest only if available as-of lock.
* Entrant rolling pick accuracy, favorite rate, team pick rate, upset rate, and weekly score—computed using prior weeks only.
* Consensus pick share for the current game, computed from submissions available at the same cutoff; include sample count and “unknown consensus” when unavailable.

These features provide interpretable benchmarks. Evaluate market probability directly as a forecast and compare the strategy against always-pick-favorite and entrant-independent random baselines.

### Stage 1: behavior and contest context (medium value, manageable risk)

* Entrant-season progress before the current week: cumulative points, rank/percentile, distance to leader, and recent form. Use only prior results and define whether standings are computed before or after that week.
* Pick concentration: entropy/number of distinct teams, repeat-team rate, and correlation with consensus/market.
* “Weekly-prize pressure” proxies (distance from weekly leader, recent near-win) only when the pool’s payout/ranking timing makes them observable; avoid encoding the eventual weekly score.
* Hierarchical smoothing (entrant/team and entrant/market interactions) with strong shrinkage toward league averages. A raw 2-for-2 upset rate is not evidence of an archetype.

Cluster labels should be fitted inside each training fold, with fixed seeds and a minimum cluster-size rule. Keep the continuous behavior features as the primary representation; a cluster is a useful summary and interpretability aid, not a ground-truth personality.

### Stage 2: richer football and market features (potential value, higher complexity)

* Opening-to-current line movement, spread/total, multiple-book dispersion, and market timestamp age.
* Team strength priors (Elo-like rating, season-to-date efficiency, injuries/rosters, weather) calculated from dated snapshots. Each provider’s publication/revision time matters; “season-end” ratings are leakage.
* Matchup/context variables such as rest, travel, surface, and coach/QB status, only where a reproducible historical feed and release timestamp exist.

These are worthwhile only after the MVT has several seasons or strong repeated historical coverage. Football features can improve prediction of the true winner, while this project’s edge may instead come from predicting *entrant choices*; keep those two targets separate.

### Defer or reject by default

Deep text embeddings, dozens of injury/news indicators, per-book microstructure, and unconstrained interaction terms have high complexity and overfitting risk relative to roughly 155 entrants and one season. Add one coherent block at a time, pre-register the hypothesis, and retain it only if it improves out-of-time log loss/Brier score, calibration, and simulated contest EV across multiple rolling folds.

## 5. Leakage and validation rules

Define an information contract for every feature: `available_at`, source, transformation, and whether it uses outcomes. Any feature that reads current-week picks must use only picks submitted before the prediction cutoff; a post-lock consensus is a future feature. Any rolling statistic must be shifted one decision period. Do not calculate scaling, imputation, clusters, standings, or feature selection on the full season before splitting. Do not let a game’s final score, final line, closing injury status, or post-week entrant rank enter a pre-game row.

Use season/week walk-forward or rolling-origin evaluation. Scikit-learn explicitly warns that ordinary cross-validation can train on future data and evaluate on the past, and provides `TimeSeriesSplit` for time-ordered data ([TimeSeriesSplit documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)). Keep a final untouched season/week block for the last evaluation. If several rows share a game/week, split the whole decision event together; never put one entrant’s same-game information in train and another in test when it would reveal the contemporaneous pool consensus.

Model two linked probabilities: (1) `P(team wins | as-of game information)` and (2) `P(entrant picks team | entrant history, market, and as-of pool information)`. Monte Carlo should sample entrant submissions from (2), score candidate pick sets against (1) or realized outcomes in replay, and include the exact payout/tiebreak rule. Report uncertainty from both layers; a point estimate of “best picks” is not an EV guarantee.

## 6. Missingness, quality monitoring, and reproducibility

Never silently impute a missing pick as an underdog, nor a missing market quote as a fair 50/50 line. Distinguish structural missingness (no quote for a market/book), unavailable-at-cutoff, parser failure, and true blank submission. Add missingness flags, use a documented fallback hierarchy (for example, primary book → agreed consensus → no market feature), and run sensitivity analyses with rows/weeks excluded. For outcomes, block scoring until final status is known.

Monitor each ingest and each weekly run: schema/type changes, duplicate and orphan rates, game-count reconciliation, impossible scores, pick validity, timestamp ordering, missingness by source/week, odds range/line movement, and distribution drift in pick/market features. Alert on abrupt shifts, but do not automatically “repair” data without retaining the bad artifact and correction reason.

Version raw files by hash; version canonical tables and feature definitions; record code commit, dependency lockfile, random seeds, cutoff policy, source URLs, extraction time, and model/config parameters. DVC’s documented workflow tracks data artifacts and pipeline definitions alongside Git and supports reproducing a prior pipeline state ([DVC command reference](https://dvc.org/doc/command-reference/)). A lightweight Git + content hashes is adequate initially; adopt DVC or equivalent when raw market/history files become too large for Git.

## 7. Documentation and decision gates

Maintain a data dictionary with field definition, type, allowed values, units, source, timezone, as-of semantics, null meaning, and transformation. Add a lineage diagram from raw workbook/quote to canonical rows to features to simulation outputs. Keep a “known limitations” log: one-season behavior sample, possible entrant identity changes, pool-rule ambiguity, source revisions, and market availability.

Gate progression as follows: MVT passes integrity/replay checks; Stage 0 beats transparent baselines out of time; Stage 1 adds stable behavioral uplift; Stage 2 earns its maintenance cost across seasons. NIST emphasizes that provenance and metadata are necessary to assess data quality and reliability ([NIST Research Data Framework](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/1500-18/NIST.SP.1500-18r2.html)). That principle is especially important here: an apparently clever strategy is not trustworthy if nobody can reconstruct what was known at the pick deadline or why a row received its label.
