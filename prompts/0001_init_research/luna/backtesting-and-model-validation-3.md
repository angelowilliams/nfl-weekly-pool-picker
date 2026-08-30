# Backtesting and model validation (contest-strategy perspective)

## Bottom line

The unit of analysis is not a game prediction in isolation. It is a timestamped weekly **candidate card** (one winner pick per game, plus the tiebreak score), generated using only information that a real entrant could have possessed at that deadline. Replay that card against the week’s actual results and the observed entrant field. Keep two ledgers separate:

1. **Forecast skill:** probability quality and game-level points.
2. **Contest economics:** probability of winning or sharing the weekly/season prize after the field’s cards, ties, payouts, entry rules, and season state are applied.

An attractive historical result is evidence only for the narrowly defined replay protocol. It is not, by itself, evidence of positive expected value in a future pool.

## A fair historical replay

For each historical deadline (d_w), freeze an information set (I_{w,d}): games and schedule, injuries/news, standings, market quotes and timestamps actually available by the deadline, and any previously completed games. Fit/update the model only with information dated before (d). Generate exactly one immutable card before looking at outcomes or later lines. Store the raw inputs, feature cutoffs, model version, random seed, probabilities, selected winners, tiebreak point estimate, and generation timestamp.

The replay then reveals actual game results and the actual submitted cards. Score each card exactly under the pool rules (one point per correct winner; tiebreak distance only among point-total ties). A valid replay must not use closing odds when the pool deadline preceded their publication, revised injury reports, post-deadline line movement, or knowledge of who ultimately entered. If historical timestamps are unavailable, label the experiment “approximate/as-of” and treat its economic conclusions as weaker.

Use a walk-forward design: train on prior weeks/seasons, predict the next eligible week, then append newly available information. Rolling-origin evaluation is recommended in forecasting because it supplies multiple test periods and reduces sensitivity to one unusual period; see [Tashman (2000), *Out-of-sample tests of forecasting accuracy*](https://doi.org/10.1016/S0169-2070(00)00065-0). A season is a short, dependent test sample, so report season-by-season results and uncertainty rather than pooling everything into one headline number.

## What can and cannot be counterfactual

Game outcomes are replayable facts. The model’s card is a counterfactual decision that must be reconstructed from the frozen information set. The field is more difficult: if a strategy would have changed entrants’ choices, the observed field is not necessarily the field that would have existed. Therefore distinguish:

- **Actual-field evaluation (primary, descriptive):** compare the replayed card with the cards actually submitted. This answers “what would this card have done in that recorded contest?” It preserves real correlation, popularity, omissions, late entries, and strategic behavior.
- **Simulated-field evaluation (scenario, not fact):** draw other entrants’ cards from a model conditioned on their historical archetypes, market probabilities, standings, and participation rules. Report sensitivity across plausible field models, not one supposedly true counterfactual. Validate the simulator by holding out weeks and checking its distributions of entry count, pick concentration, scores, ties, and churn against the observed field.

Do not claim that a simulated field estimates the actual field unless it passes those calibration checks. For a prospective decision, provide a range over field models (for example, independent market-followers, correlated archetype mixtures, and a conservative “all entrants follow the favorite” stress case).

## Objective hierarchy

Pre-register the claim being tested, from weakest to strongest:

1. **Descriptive prediction:** accuracy, Brier/log score, calibration, favorite versus underdog performance.
2. **Incremental forecast value:** improvement over market-implied probabilities, a fixed favorite baseline, and a simple historical-strength baseline on untouched weeks.
3. **Card performance:** weekly points, season points, rank/percentile, probability of being sole or joint weekly leader.
4. **Field-relative edge:** excess probability of a payout versus the recorded or calibrated simulated field, net of entry fee and actual payout-sharing rules.
5. **Economic edge:** positive expected monetary value under a pre-specified field, prize, entry, and churn process, robust across seasons and held-out periods.

Only the last level supports a “plus-EV strategy” claim. High accuracy can still lose a contest if everyone selects the same favorites; a lower-accuracy card can have more equity when it is selectively different on games where the field is concentrated.

## Scores and tests

Retain probabilities, not only hard picks. Use Brier score and log loss for game probabilities, reliability diagrams/bins, and a sharpness-versus-calibration report. Proper scoring rules reward honest probabilistic forecasts; [Gneiting and Raftery (2007), *Strictly Proper Scoring Rules, Prediction, and Estimation*](https://doi.org/10.1198/016214506000001437) gives the formal basis. For card decisions, report mean points, distribution of points, and game-level covariance; use paired week-level differences against each baseline. The [Diebold–Mariano test](https://doi.org/10.1080/07350015.1995.10524599) is a reference for comparing predictive losses, but small NFL samples and cross-game dependence require cautious, preferably block/bootstrap inference.

For payout outcomes, estimate the full distribution (including zero payout), expected dollars, probability of any payout, probability of sole versus shared win, and downside. A point estimate of EV is inadequate when a 155-entry pool has rare, highly skewed winners. Bootstrap by week or season—not individual games as if independent—and show confidence intervals and sensitivity to tie handling.

## Multiple search, selection bias, and falsification

Keep a final untouched evaluation block. All feature choices, archetype definitions, hyperparameters, deadline rules, tiebreak policies, and field-model choices belong to development data only. Log every attempted strategy, including failures. Searching many cards and reporting the best one creates data-snooping bias; [White (2000), “A Reality Check for Data Snooping”](https://doi.org/10.1111/1468-0262.00152) proposes bootstrap inference for whether the best searched model beats a benchmark. The [Bailey et al. (2017), “The probability of backtest overfitting”](https://escholarship.org/uc/item/4w1110bb) framework is a useful warning that repeated historical selection can make holdouts look deceptively strong.

Pre-register falsification tests:

- Permute model labels or replace the proposed model with random cards having the same per-game pick rates; the strategy should not reliably beat those nulls.
- Shift every input timestamp later than the deadline, or deliberately include post-deadline information; performance should expose a measurable look-ahead penalty, proving the audit catches leakage.
- Compare against market favorites using the same eligible market snapshot, and against uniform/random and historical-strength baselines.
- Shuffle outcomes within carefully defined weeks only as a diagnostic; a claimed field edge that survives implausible outcome randomization is likely a scoring or simulator bug.
- Freeze the strategy before a future season and publish cards before kickoff/deadline; prospective paper trading is the strongest falsification of retrospective tuning.

Use a one-sided claim only when its direction was specified in advance. Otherwise report two-sided uncertainty and the entire model-selection record.

## Season feedback and two time horizons

The season contest creates state: current points, rank, games remaining, and the perceived need to chase or protect a lead. A legitimate week-(w) card may condition on standings through week (w-1), but never on week-(w) or later results. Replay this feedback recursively: after scoring week (w), update the state, then generate week (w+1). Do not tune a policy on the final season rank and then call it an out-of-sample test.

Evaluate weekly and season objectives separately. Weekly utility is the chance and dollars of winning that week, including shared prizes. Season utility is final rank, season prize share, or expected dollars. If the user wants a blended objective, define the weights before evaluation; otherwise show a Pareto frontier (weekly payout probability versus season points/rank). A policy that maximizes weekly EV may rationally sacrifice a small amount of season points, particularly when a favorite is extremely popular—but that is an economic hypothesis to test, not an assumption.

## Ties, tiebreaks, and prize sharing

Implement the rules as a deterministic function of the actual result and all cards. First compute winner points. Among cards tied at the weekly maximum, compare absolute error in the final-game score forecast; define the pool’s exact tie convention (total-score distance, and whether the final-score game itself is included as a normal pick). If multiple cards remain tied after the tiebreak, split the weekly prize exactly as the rules specify; never award the whole prize to each tied card in EV calculations.

For simulation, preserve the joint distribution of winner picks and tiebreak guesses. Tiebreaks should not be tuned after seeing final scores. Report both “points-only” and “with tiebreak/payout” results so a tiny tiebreak effect cannot conceal poor game selection. If the historical file lacks final scores, mark payout/tiebreak conclusions unavailable rather than imputing them silently.

## Missing lines, entrants, and data provenance

Market inputs need a declared source, quote type (moneyline/open/current/close), timezone, timestamp, vig-removal method, and missingness rule. Never backfill a missing historical line with a later line. Options, in order of defensibility, are: use another quote demonstrably available before the deadline; omit that game/week from a market-dependent analysis while retaining a separately labeled model result; or impute from a pre-specified model and add an imputation flag/sensitivity range. Do not choose whichever line makes the replay win.

Reconstruct entrant status at each deadline: entry count, late/early submissions, withdrawals, duplicate identities, missing cards, and players who stop submitting. “No submission” is not automatically a random card or a zero-score card; apply the recorded pool rule and show an active-only sensitivity. For simulated fields, model entry and churn separately from pick behavior, and validate both. Report results per entrant count decile or with a fixed-size subsample so a strategy is not credited merely for a weak-field week.

## Minimum reporting table

Every backtest release should include: deadline and information cutoff; eligible market snapshot; training window; model version and all searches; number of candidate policies tried; held-out weeks/seasons; game-level proper scores and calibration; points distribution; rank and payout distribution; sole/shared wins; tie-break outcomes; entry counts/churn; missing-line treatment; actual-field versus each simulated-field scenario; and bootstrap uncertainty. Preserve the generated cards as an append-only audit artifact.

The appropriate conclusion is graded: “improves out-of-sample probability calibration” is materially weaker than “beats market favorites on points,” which is weaker than “raises payout EV against the recorded field,” which is weaker than “has positive prospective monetary EV.” Backtesting should make those claims difficult to overstate.
