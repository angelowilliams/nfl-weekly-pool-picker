# Dataset audit and feature engineering (model-risk review)

This is a pre-implementation audit checklist and feature proposal for the weekly pool picker. It does not assume that the workbook is internally consistent. The unit of analysis should be a **player–contest-week–game decision**, joined to an immutable game identity and to market snapshots available before that decision. NFL schedule data are not static: the league describes an 18-week, 272-game regular season and one bye week per team [NFL Football Operations, “Making the Schedule”](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule/), while its published dates/times are subject to change [NFL Football Operations, “Important Dates”](https://operations.nfl.com/calendar-events/nfl-important-dates). Treating a spreadsheet’s displayed week/date as truth is therefore unsafe.

## 1. Data contract and provenance (recommendation)

Define four source layers, never silently overwrite one with another:

* `submission`: pseudonymous player ID, contest/week, game ID, selected team, tiebreak score, submitted-at timestamp, source file/sheet/cell, and parser version.
* `schedule_snapshot`: game ID, season, scheduled kickoff and venue as known at snapshot time, home/away IDs, status, postponement/reschedule history, and source retrieval timestamp.
* `market_snapshot`: bookmaker/feed, quote type (moneyline/spread), raw quote, implied probability method, quote timestamp and timezone, and whether it is closing/consensus/opening.
* `result`: final status, winner, score, overtime flag, and authoritative publication timestamp. NFL game books contain the score and game statistics [NFL Support, “Game Books”](https://support.nfl.com/hc/en-us/articles/35869678028180-Game-Books).

Every record needs a stable source key plus a hash of raw content. Preserve raw values and normalized values side by side. Record null versus blank versus “N/A,” and record why a row was excluded. A data dictionary must specify types, allowed values, timezone (UTC internally), cardinality, and whether each field is available at the pool deadline.

## 2. Spreadsheet/parsing adversarial checks

Before modeling, run a report-only audit (no automatic repair):

* enumerate sheets, hidden sheets, merged cells, repeated headers, formulas versus cached values, hidden rows/columns, footnotes, and duplicate tabs;
* detect shifted columns and one-row offset errors by checking header positions and expected field types; reject files where a “team” parses as a date/number or a score parses as text without an explicit mapping;
* normalize Unicode whitespace, apostrophes, dashes, case, and Excel date serials; reject ambiguous locale dates and serials outside an allowed season window;
* assert one submission per player/week/game unless an explicit revision/version exists; do not count duplicated rows from copy/paste or shared household entries as independent behavior;
* compare expected games with the canonical schedule: no missing/extra games, exactly two distinct teams, no self-matchup, no impossible duplicate team at the same kickoff, and consistent home/away orientation;
* maintain a quarantine table for every parse failure and a deterministic parser test fixture containing tricky blanks, formulas, merged cells, and aliases.

“Fixing” an ambiguous cell by guessing creates survivorship and label bias. A human should adjudicate quarantined records, with the decision and evidence retained.

## 3. Entity resolution and shared-entry risk

Use canonical team IDs, not display strings. Maintain a versioned alias table (e.g., historical Washington/Oakland/Los Angeles names, abbreviations, punctuation, and venue labels), with effective dates and one-to-many collision checks. A normalized alias must map to exactly one team on a given season/date; otherwise fail closed.

Player identity requires a contest-supplied ID. Names, email fragments, timestamps, IP/device fields, or row order are not safe identifiers. Flag likely shared/duplicated entries using exact duplicate fingerprints (all picks and tiebreak), near-duplicate pick vectors, same submission timestamp, and identical unusual missingness patterns—but do not delete or merge automatically. Cluster membership must be robust to alternate policies: count all entries, one entry per household, and exclude adjudicated duplicates. Report sensitivity.

## 4. Schedule state, byes, postponements, and postseason boundary

Represent a game with immutable `game_id` and an event-history table: initially scheduled kickoff, each announced change, actual kickoff, status, and source timestamps. A postponed game is not a new game and must not receive two labels. A canceled/no-contest game has no winner label and must not be scored as a loss. Re-scheduled games belong to the contest week defined by the pool rules, which may differ from NFL calendar week; store both.

Validate that each regular-season team has 17 games and one bye against the canonical 18-week structure [NFL Football Operations, “Making the Schedule”](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule/). Do not infer a bye from an absent spreadsheet row. Explicitly label preseason, regular season, postseason, Pro Bowl, and Super Bowl; exclude postseason from a regular-season pool unless rules say otherwise. Week 18 has special late scheduling and should use the schedule known at the relevant deadline, not a retrospective final schedule.

## 5. Deadline and market-time integrity

Create a temporal ledger for each player-game: `deadline_at`, `submitted_at`, `market_quote_at`, `kickoff_at`, `result_published_at`. Convert all offsets to UTC while retaining the original timezone/string. Enforce `submitted_at <= deadline_at <= kickoff_at` (or document the pool’s actual rule); reject impossible future timestamps and distinguish missing timestamp from timestamp imputed from file metadata.

For backtests, join the latest quote whose timestamp is at or before the decision/deadline, not today’s close. If only closing lines exist, mark the feature unavailable and run a separate retrospective benchmark; never call it an actionable model. Store bookmaker margin and use a documented de-vig method; compare feeds rather than silently selecting a favorable line. A quote published after submission is post-decision information even if it precedes kickoff.

## 6. Leakage and post-treatment audit

Define a feature’s “as-of” time and require a machine-readable feature registry with owner, source, transformation, availability rule, and leakage test. Scikit-learn’s official guidance identifies leakage as using information unavailable at prediction time and recommends fitting preprocessing only on training data [Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html). Apply that rule to:

* final scores, winners, closing lines, realized margins, injuries announced after deadline, and any post-game “result” field;
* season-end standings, playoff qualification, total season points, future picks, and player clusters fit using future weeks;
* aggregates whose window includes the current game/week (use strict prior-history windows);
* normalization, imputation, feature selection, clustering, and archetype labels fitted on all weeks before a temporal split;
* tiebreak closeness or weekly rank when predicting the same week (these are outcomes, not predictors).

Use walk-forward evaluation: at week *t*, train/fit only on information timestamped before *t*’s deadline, then freeze the model and simulate submission. Include a deliberately leaky “red-team” feature; its suspicious uplift should trigger the test, not be accepted.

## 7. Informative missingness

Missing picks are a behavioral event, not automatically “wrong team.” Keep `pick_missing`, `tiebreak_missing`, `submission_missing`, and reason/status separately. Distinguish no submission, invalid submission, game not offered, player inactive/withdrawn, and parser failure. Rubin’s missing-data work shows that ignoring the missingness process requires assumptions such as missing-at-random [Rubin, 1975](https://onlinelibrary.wiley.com/doi/10.1002/j.2333-8504.1975.tb01053.x); informative missingness is a recognized alternative [Little, 2021](https://doi.org/10.1146/annurev-statistics-040720-031104). Therefore:

* model participation/omission separately from conditional team choice;
* include missingness indicators only when they would be observable at decision time;
* score missing picks under the pool’s actual rule, with a sensitivity range for ambiguous policy;
* report complete-case, explicit-missing, and worst/best plausible bounds;
* never impute a pick from the eventual winner or from another player’s entry.

## 8. Small-sample player histories and proposed features

One season and roughly 18 weeks provide very few observations per player, especially after byes, missing submissions, and schedule changes. Shrink player-level rates toward a population prior (hierarchical/Beta-binomial or empirical Bayes), expose sample size and posterior uncertainty, and cap influence from a single unusual week. Avoid hard clustering as a source of certainty: use soft probabilities over archetypes and compare to a pooled baseline.

Candidate features, all lagged and as-of deadline:

* market: de-vig implied win probability, log-odds, favorite indicator, spread/moneyline disagreement, quote age, and feed disagreement;
* player behavior: prior pick correctness, favorite rate, upset rate, home/away preference, consensus-following residual, contrarian rate, tiebreak participation, and submission lateness—each with count, recency weighting, and uncertainty;
* contest state: cumulative points/rank **as known before the week**, weekly prize proximity, remaining games, and prior tie frequency (only if the pool exposes these before deadline);
* schedule context: bye/rest days, travel/time-zone or international flag, short week, reschedule indicator, and game-count opportunity;
* choice interaction: player latent preference versus market probability, not the realized outcome.

Do not use player names or demographic proxies. Treat “archetype” as a descriptive, unstable latent variable; test whether it generalizes to a later season and whether recommendations materially change under no-cluster and shuffled-cluster controls.

## 9. Validation and go/no-go gates

**Go only if:** (1) 100% of scored game IDs resolve uniquely to canonical teams and status; (2) all timestamps pass temporal-order checks or have documented exceptions; (3) every model feature has an as-of timestamp and provenance; (4) duplicate/shared-entry adjudication and missing-pick policy are documented; (5) walk-forward backtest beats the stated baseline after accounting for ties, omitted games, and multiple testing, with uncertainty intervals and a fully reproducible snapshot; and (6) results survive alternate alias, schedule, duplicate, and missingness policies.

**No-go / quarantine if:** any winner or final score can flow into a pre-deadline feature; closing lines are used as if available at submission; unresolved duplicate game IDs/aliases remain; a postponed game is double-counted; postseason rows enter a regular-season target; parser errors are silently coerced; or claimed plus-EV depends on one week, one player, one bookmaker, or one arbitrary cleaning choice.

Use permutation/placebo tests (shuffle player IDs or future labels), a market-only benchmark, a simple favorite baseline, and a “no behavioral model” strategy. Evaluate calibration and decision utility, not accuracy alone; report bootstrap intervals clustered by week/game and correct for strategy/model selection. The model is not investable evidence merely because a retrospective score is positive.

## 10. Privacy and governance

Pool picks, timestamps, names, and household links can identify people and reveal competitive behavior. Apply purpose limitation, minimum collection, role-based access, encryption, retention/deletion dates, and an audit log. Pseudonymize IDs before analysis; keep the re-identification key separately and do not publish row-level picks. NIST describes de-identification as reducing the ability to link records to individuals [NISTIR 8053](https://www.nist.gov/publications/de-identification-personal-information) and recommends privacy-risk management through its Privacy Framework [NIST Privacy Framework](https://www.nist.gov/privacy-framework). Small groups (e.g., a single unusual player or household) remain vulnerable to re-identification after aggregation, so suppress small cells and obtain informed consent for secondary use.

**Minimum audit artifact:** raw-file hash and access record; parser/version manifest; canonical schedule and alias tables; event/timestamp ledger; quarantine and adjudication log; feature registry; temporal split manifest; model/seed/configuration; baseline and sensitivity results; and a short decision memo recording why the strategy passed or failed each gate.
