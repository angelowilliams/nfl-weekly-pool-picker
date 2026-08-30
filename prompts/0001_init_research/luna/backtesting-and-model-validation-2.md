# Backtesting and model validation (forecasting/statistical-inference perspective)

## Why the design must be prequential

The deployment question is sequential: before each slate, issue probabilities and choose picks using only information available at that time; after games finish, update. This is the **prequential** principle (Dawid, 1984), which evaluates the sequence of forecasts actually produced rather than an implausibly fixed model fit with future information ([Dawid, *JRSS A*](https://doi.org/10.2307/2981683)). Freeze a timestamped information set and code version for every week. Injury reports, lines, and other revisions must be recorded at their then-available cutoff; never backfill a historical forecast with today's data.

With only about 18 NFL weeks, call the result an estimate of performance under one season's conditions, not proof of a stable edge. The primary unit is a **week** (games within a week are correlated through common information and pool rules), while game-level records provide useful secondary diagnostics.

## A feasible walk-forward test

1. Choose an initial training window and a locked evaluation window (ideally several historical seasons for development, with the target season held out). For each evaluation week `t`, fit/recalibrate using weeks strictly before `t`, then emit and archive: game win probabilities, score/total predictive distribution or intervals, opponent pick probabilities/observed picks, candidate picks, and final strategy output. Do not tune thresholds after seeing held-out weeks.
2. Use expanding-window and, as a robustness variant, rolling-window fits. The expanding version estimates learning over time; the rolling version tests concept drift. Report both, with the pre-declared primary one.
3. Replay the exact pool decision process: entry count, lives/strikes, duplicate-pick constraints, ties, deadline, and any randomized tie-break seed. Compare the realized strategy with alternatives generated from the same information (not with hindsight-optimal picks).
4. Keep a final untouched prospective season or late-season block for confirmation. If no independent season exists, label all results exploratory and report that limitation prominently.

## What to score

### Game probabilities

Use strictly proper scores so the forecaster cannot improve expected score by strategically lying. The Brier score (squared error for a binary win event) is interpretable; log loss is more sensitive to overconfident probabilities. Report mean score and skill relative to the market-implied probability (with vig removed), historical league/home-team baseline, and a simple Elo/logistic baseline. Gneiting and Raftery establish propriety and discuss logarithmic and quadratic scores ([JASA 2007](https://doi.org/10.1198/016214506000001437)).

Also report reliability (calibration): bin predictions (pre-specify bins or use reliability diagrams), compare mean forecast to empirical win rate, and fit a calibration intercept/slope on out-of-sample predictions. Report sharpness (spread of probabilities) separately: sharp but miscalibrated forecasts are not good forecasts. The calibration–refinement distinction is formalized by Murphy and Winkler ([*Monthly Weather Review* 1987](https://doi.org/10.1175/1520-0493(1987)115%3C1330%3AAGFFFV%3E2.0.CO%3B2)) and Gneiting, Balabdaoui, and Raftery ([*JRSS B* 2007](https://doi.org/10.1111/j.1467-9868.2007.00587.x)).

### Score guesses and totals

Preserve a full predictive distribution (or quantiles), not only a point score. Use CRPS for a distributional score; use MAE/RMSE only as secondary point summaries. For prediction intervals, report empirical coverage and average width, with interval scores that penalize misses. Evaluate home and away scores jointly where possible, because correlation and game totals matter for pool decisions.

### Opponent picks and the final strategy

Treat an opponent's selection as a forecast only if the model outputs a probability distribution over their picks; score it with multiclass log loss or Brier score. Separately measure decision quality: pick win rate, expected surviving entries, probability of winning/tie, and expected payout under the *pre-declared* pool payout and opponent model. A strategy can improve survival while reducing immediate win probability, so show the full Pareto tradeoff rather than one selected metric.

The primary strategy metric should be a proper, pre-specified utility proxy (for example, expected payout under a frozen generative model), plus realized rank/survival as descriptive outcomes. Do not optimize directly on the realized prize. A single 18-week prize outcome is a high-variance Bernoulli-like draw and cannot establish positive expected value; EV claims require a justified payout/opponent distribution and uncertainty interval, ideally validated on independent seasons.

## Error decomposition and baselines

Maintain an additive audit table by week and game: data vintage/availability, model probability, market probability, outcome, Brier/log loss, calibration residual, and decision/pick. Decompose changes in final results into (a) information/data errors, (b) probability/model error, (c) calibration error, (d) opponent-model error, (e) optimization/constraint error, and (f) luck/realization. Compare against:

- uniform 0.5 game probabilities and league/home-field frequency;
- market consensus (vig-adjusted) and a market-only pick rule;
- Elo/logistic or other deliberately simple model;
- best single-game pick (argmax probability), random legal pick, and a no-op/greedy pool rule;
- ablations: remove market, injuries, scores, opponent model, correlation, and each strategy feature one at a time.

Use identical eligible games, deadlines, and missing-data handling. An ablation is informative only when it is run through the same walk-forward folds; re-fitting an ablation on the full sample is leakage.

## Uncertainty with approximately 18 weekly observations

Report per-week paired differences against each baseline (e.g., log-score difference, payout proxy difference), cumulative differences, and the distribution—not just an average. Use a paired sign test or randomization test over weeks as a transparent small-sample check; do not treat the many games in one week as independent replicates. For intervals, use a block bootstrap over weeks (resample whole weeks, preserving within-week dependence), with sensitivity to block length; a stationary bootstrap is a recognized approach in forecast data-snooping work ([White, *Econometrica* 2000](https://doi.org/10.1111/1468-0262.00152)). A Bayesian hierarchical model can report a posterior for the mean weekly skill difference with a skeptical prior centered at zero, but present prior and likelihood assumptions and do not call a posterior probability a frequentist p-value.

Classical Diebold–Mariano tests compare predictive losses and allow non-Gaussian and serially correlated errors ([Diebold & Mariano, *JBES* 1995](https://doi.org/10.1080/07350015.1995.10524599)); with only 18 weekly losses, use them as sensitivity analysis, not a decisive result. Include effect sizes and uncertainty intervals even when a test is not significant. A null result may simply be low power.

## Researcher degrees of freedom and multiplicity

Before opening held-out outcomes, preregister: data cutoffs, folds, primary score, baselines, feature set, hyperparameters, strategy objective, tie handling, bootstrap/randomization scheme, and one primary comparison. Keep a dated changelog of every attempted specification, including failures. If models are selected after seeing evaluation data, use a new untouched block for confirmation and label the earlier result selected/exploratory.

For a family of many candidate models/ablations, do not report the best raw p-value or winner's score as if preselected. White's Reality Check explicitly addresses data reuse and the chance that the best searched model wins by luck ([White 2000](https://doi.org/10.1111/j.1467-0262.00152)). Hansen's Superior Predictive Ability test is a related, often more powerful alternative ([Hansen 2005](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=264569)). In a small, explicitly defined family, use max-statistic/block-bootstrap adjustment; for many descriptive hypotheses, control false discovery rate with Benjamini–Hochberg ([1995](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)). State whether uncertainty is simultaneous across models or only marginal.

## Preregistration and model card

Publish a short protocol before evaluation: estimand (e.g., mean weekly log-score skill and expected-payout proxy), target population/season, information cutoffs, training and test periods, all baselines, metrics, decision constraints, stopping rule, and uncertainty method. Archive immutable forecast files, random seeds, source-data vintages, and code hashes. A model card should state intended use, out-of-scope use (including gambling/financial guarantees), population and season coverage, missingness, calibration and sharpness plots, subgroup/context breakdowns (home/away, favorites/underdogs), known failure modes, and all post-hoc analyses. Mitchell et al.'s model-card proposal emphasizes documenting performance characteristics and limitations ([*Model Cards for Model Reporting*](https://doi.org/10.48550/arXiv.1810.03993)).

The final report should lead with: prequential sample size (weeks and games), primary pre-registered estimate with block-bootstrap interval, baseline-relative effect, calibration evidence, number of specifications tried, and whether an untouched confirmation period exists. Use cautious language—“compatible with,” “descriptive,” or “no evidence detected”—unless repeated independent seasons support a stronger claim.
