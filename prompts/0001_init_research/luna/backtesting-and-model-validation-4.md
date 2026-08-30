# Backtesting and model validation: adversarial/model-risk memo

## Bottom line

An NFL pool picker should be treated as a small, dependent, non-stationary panel experiment—not as 18 independent observations. A high historical win rate or payout is weak evidence if the data were reconstructed with information available only after kickoff, if the model/rules were repeatedly tuned on the same 18 slates, or if the selected team universe excludes failures. The default deployment decision should therefore be **no-go** until a point-in-time data audit, frozen evaluation protocol, and genuinely untouched forward season are in place.

The risk is well established in adjacent predictive research. Bailey et al. show that ordinary holdouts can be unreliable for investment backtests and propose estimating the probability of backtest overfitting (PBO) using combinatorial symmetric cross-validation ([Bailey, Borwein, López de Prado & Zhu, 2017](https://doi.org/10.21314/jcf.2016.322)). Harvey, Liu and Zhu document how searching many candidate factors produces apparently significant “discoveries” by chance ([Lucky Factors, 2016](https://doi.org/10.1093/rfs/hhv047)). These are not NFL-specific proofs, but the same low-signal, many-designs problem applies.

## Leakage and bias catalogue

| Failure mode | How it can arise in an NFL slate/pool backtest | Required audit/control |
|---|---|---|
| Survivorship/selection bias | Keeping only teams, books, pools, entries, or seasons that still exist; dropping cancelled/postponed games, missing lines, eliminated entries, or bad records; using today’s team identities/divisions retroactively. | Reconstruct the eligible team and pool universe as known at each slate; retain missing/failed observations with explicit missingness codes; report exclusions and compare included vs excluded populations. |
| Look-ahead leakage | Features computed from final game status, post-game injury reports, closing weather, final rosters, season-end ratings, later-adjusted statistics, or a “current” database snapshot. | Every feature gets an `as_of` timestamp and source timestamp. At cutoff, only records published before the actual pick deadline may enter the feature store. Freeze raw files and hashes. |
| Closing-line leakage | Evaluating a pick against a closing spread/total or consensus that was unavailable at the pool’s lock time; using a retrospectively revised line; allowing late market movement to influence a supposedly early pick. | Store line snapshots by book/source and timestamp; use the exact line available at lock (or label the experiment “closing-line oracle” and do not claim live performance). Report alternate results for early, median, and latest attainable snapshots. |
| Target leakage | Encoding the winner, margin, playoff result, survivor elimination, or payout into labels/features; computing a “team strength” from a season aggregate that includes the target week; fitting on rows whose label window overlaps training rows. | Define label horizon before modeling. Enforce temporal ordering and purge overlapping label windows; test an intentionally shuffled-label negative control, which should perform at chance. |
| Leaderboard/selection leakage | Selecting models, features, thresholds, tie-break rules, or the “best” season after inspecting the same evaluation leaderboard; manually reacting to weekly results; reporting only winning configurations. | Keep a trial registry (including failed trials), immutable evaluation set, and a locked model card. One named owner may inspect validation scores; the test set is opened once. |
| Feature leakage through derived rankings | A ranking or percentile calculated over all teams/weeks, normalization using future mean/variance, or a rank built after seeing the full slate. | Fit transformations inside each training fold only; verify that each row’s feature can be regenerated from its as-of snapshot. |
| Noisy realized payouts | Pool survival and payout are heavy-tailed, depend on pool size/entry count, ties, split pots, and other players’ correlated choices; one jackpot can dominate mean ROI. | Separate predictive metrics (log loss/Brier/calibration) from decision metrics (survival, expected share, quantiles). Report median, trimmed, and bootstrap uncertainty; simulate opponent/pool compositions rather than treating one realized payout as ground truth. |
| Line-source/availability bias | A premium historical feed, a line published after lock, or a source with backfilled corrections is unavailable to a live user; timestamps/time zones and book limits differ. | Maintain a source manifest, licensing/access assumptions, latency and missingness statistics; replay acquisition at the intended cutoff. A result requiring inaccessible data is not production-valid. |
| Retroactive rule assumptions | Applying today’s tie, postponement, flex, pool-lock, duplicate-pick, or scoring rules to prior seasons; changing “best pick” definitions after seeing outcomes. | Version rules by season and pool; predeclare how ties, voids, rescheduled games, duplicate teams and abandoned pools are scored. Run sensitivity under plausible historical rule variants. |

## Why 18 slates are especially dangerous

Eighteen slates provide very few independent weekly experiments. Games within a week share weather, officiating, injury/news information and market regime; games involving the same team share latent strength and roster state; weeks are serially dependent through injuries, coaching and ratings. Effective sample size is therefore below the row count. Random row-level cross-validation will leak team/week context and overstate precision. A single season’s realized payout is also a noisy draw from a changing, strategic opponent population, not a stable model parameter.

Repeatedly tuning on those 18 slates (feature inclusion, weights, lookback, risk appetite, “save a team” rules, tie-breaks, and pool assumptions) converts the historical set into training data, regardless of what it is called. Record the number and nature of all trials, including informal analyst decisions. Treat every inspected metric as consumed information. The Oxford Statistical Society explainer describes this as backtest overfitting/p-hacking and emphasizes that searching many variants makes false discoveries likely ([López de Prado et al. discussion, *Significance*](https://academic.oup.com/jrssig/article/18/6/22/7038278)).

## Recommended validation design

1. **Freeze the protocol first.** Version the target, allowed features, cutoff/lock time, line source, scoring rules, pool/opponent assumptions, metrics, and go/no-go thresholds in a dated protocol. Commit a registry of model/rule trials and do not delete null results. Preserve raw point-in-time snapshots, source URLs/IDs, retrieval times, hashes, transformations and code version. NIST’s AI RMF explicitly connects validity/reliability to clearly defined test sets, documentation and ongoing monitoring ([NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1); [NIST validity/reliability guidance](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/)).

2. **Use nested, forward-only validation.** Outer folds are chronological seasons or blocks of weeks: train on the past, tune only within an inner forward split, then predict the next untouched block. Fit imputation, scaling, rankings and calibration separately in each inner training window. For labels/features with multi-day horizons, purge overlapping observations and add an embargo around fold boundaries. Report each outer-fold result, not only the pooled average. With only 18 slates, use blocked season/week splits and state that uncertainty is wide; do not manufacture independent folds through randomization.

3. **Reserve a final forward test.** After protocol lock, hold out the newest season (or future slates) and never use its outcomes for model selection. If only 18 slates exist, the honest output may be “insufficient evidence”; gather more seasons or conduct a prospective paper/live shadow period. A test set used repeatedly is validation, not test.

4. **Use baselines and negative controls.** Compare against uniform random legal picks, market-implied favorite/chalk, a simple historical-strength model, and a no-learning policy. Permute labels within valid week/team blocks, shift features to future weeks, and use placebo cutoff times. The complete pipeline should collapse to chance under these controls; any lift indicates leakage or implementation error. Also test deliberately unavailable closing lines to quantify oracle benefit.

5. **Stress dependence and uncertainty.** Use block bootstrap by week/season (not independent-game bootstrap), cluster uncertainty by team and week, and show sensitivity to missing lines, cutoff latency, injury/news revisions, pool size, opponent concentration, tie handling, and alternate plausible rules. Bound payouts with pessimistic, central and optimistic pool/opponent scenarios; never present a point estimate without a distribution and worst-case drawdown/survival path.

6. **Control multiplicity.** Predeclare one primary endpoint (for example, probability of surviving the season under a specified pool) and a small set of secondary endpoints. Use family-wise error or false-discovery controls for exploratory comparisons, or report selection-adjusted intervals/PBO. The FDA’s multiplicity guidance is a useful formal analogue: increasing endpoints raises false-conclusion risk, so ordering and prespecification are needed ([FDA Multiple Endpoints Guidance, 2022](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/multiple-endpoints-clinical-trials)).

## Go/no-go gate

**No-go** if any required feature lacks point-in-time provenance; if live cutoff lines cannot be replayed; if a negative-control pipeline beats chance; if performance depends on one week, team, book, payout or rule variant; if the final test was inspected/tuned; or if the apparent gain disappears under missingness/latency and dependence-aware uncertainty.

**Conditional go** only after (a) leakage audit passes, (b) all outer forward folds beat the prespecified baseline directionally with calibrated probabilities and no single-fold dependency, (c) the locked forward test meets a prespecified minimum improvement with an uncertainty interval that excludes material harm, and (d) prospective shadow predictions reproduce the same data-access and lock-time process. Even then, cap stakes/entries, monitor drift and realized calibration weekly, and define automatic rollback criteria.

This gate follows a model-risk posture: reproducibility and provenance are evidence; a backtest’s best score is not. The PBO framework is an appropriate diagnostic for the “many variants, short history” problem, but it cannot repair a leaked target or unavailable line source.

## Sources

- [Bailey et al., “The Probability of Backtest Overfitting” (Journal of Computational Finance, 2017)](https://doi.org/10.21314/jcf.2016.322).
- [Harvey, Liu & Zhu, “...and the Cross-Section of Expected Returns” / Lucky Factors (Review of Financial Studies, 2016)](https://doi.org/10.1093/rfs/hhv047).
- [NIST AI Risk Management Framework 1.0 (2023)](https://doi.org/10.6028/NIST.AI.100-1).
- [FDA, Multiple Endpoints in Clinical Trials Guidance for Industry (2022)](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/multiple-endpoints-clinical-trials).
- [Hyndman & Athanasopoulos, rolling-origin time-series cross-validation](https://otexts.com/fpp3/tscv.html).

