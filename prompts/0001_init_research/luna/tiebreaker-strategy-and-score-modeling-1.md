# Tiebreaker Strategy and Score Modeling

## Executive recommendation

The pool should publish an exact tiebreaker definition before entries are submitted. “Closest final score” is materially ambiguous: it might mean closest combined points, closest score for each team, an exact-score distance, or “closest without going over.” It also does not say what happens when two guesses have the same distance. Those interpretations can select different winners and induce different optimal guesses.

For a defensible default, define the target as **combined points in the final game**, score both sides of the target (over and under are allowed), and minimize absolute error:

\[
  d(g,s)=|g-s|,
\]

where `g` is the entrant's integer total and `s` is the official final combined score (including overtime). Explicitly specify the source/time for the official score, the submission deadline, whether a postponed/rescheduled game is still used, and a deterministic secondary rule (for example, earliest submission, then split prize). “Closest without going over” is a different game and should not be silently inferred.

NFL scoring is intrinsically discrete: touchdowns are six points before the try, field goals are three, safeties are two, and a try can add one or two points under the official rulebook ([NFL Rulebook, Rule 11](https://operations.nfl.com/media/tvglh0mx/2023-rulebook_final.pdf), pp. 80–84; see also the [NFL scoring explainer](https://nfl-ops-prod-umbraco-author.azurewebsites.net/rules-officiating/video-explanations/video-rulebook/scoring-plays/)). Therefore a score model should produce a probability mass function over integer scorelines, not merely a normal distribution rounded to the nearest point.

## What must be confirmed

At minimum, obtain written answers to these questions:

1. **Target:** Is the target the sum of both teams, the winner's points, each team's points separately, or the exact ordered score (home/away)? Does “final score” include overtime?
2. **Distance:** Is error absolute (`|guess−actual|`), squared error, maximum team error, Manhattan error (`|H−Ĥ|+|A−Â|`), or some other distance? If totals are used, is a guess of 41 against 38 equally good as 35 against 38? Usually yes under absolute distance, but the rules need to say so.
3. **Restriction:** Are overshoots permitted? A price-is-right rule (“closest without going over”) changes the objective and makes an over-total guess ineligible even when it is numerically closer.
4. **Ties within the tiebreaker:** If multiple entrants have equal minimum distance (common when scores are integer-valued), is there a second statistic, earliest submission, random draw, shared weekly win, or carry-forward?
5. **Data convention:** Which game is “last,” which scoreboard/stat provider is authoritative, and when are corrections/final overtime status locked?

These are not edge cases. With integer scores, adjacent guesses can be equally distant whenever the realized score lies halfway between them; with many entrants, duplicate guesses and equal-distance guesses are likely. A rule that does not specify the terminal tie can fail exactly in the situation it was intended to resolve. Common pool variants include total points either side of the actual total and total points “without going over”; examples of the latter appear in [a confidence-pool discussion](https://www.reddit.com/r/fantasyfootball/comments/kofutk/nfl_weekly_confidence_pool/), illustrating why informal wording is unsafe.

## Plausible interpretations and strategic consequences

### Combined total, two-sided absolute distance

This is simplest to explain and least sensitive to which team scores. If the target random variable is `S=home+away`, the Bayes-optimal forecast under absolute loss is a median of `S`; for squared loss it is the mean. Because `S` is discrete, every integer in the median interval can be optimal, so select the value with the highest probability or the least expected *rank* against modeled opponents. A modal total is not automatically optimal under absolute loss.

### Team-by-team or exact-score distance

If the pool asks for `home-away`, one possible rule is separate absolute errors, `|H−Ĥ|+|A−Â|`; another is closeness of the winner's score and loser's score, or a Euclidean distance. These have different optima. For Manhattan loss, coordinate-wise medians are a useful baseline, but dependence between `H` and `A` means the joint distribution still matters. Exact-score contests also need a home/away ordering convention and an explicit tie distance.

### Closest without going over

Under a no-overshoot rule, a guess above the realized total scores zero. The optimal guess generally shifts below the predictive distribution and depends on the number and distribution of opponents. A high mean or median is no longer a safe default. If all entrants use similar public totals, crowded values just below the market total can make a small undercut more valuable than a central forecast.

### Secondary rules

“Closest, then closest winner score,” “closest margin,” “earliest entry,” random draw, and split prize are all reasonable policies but create different incentives. The secondary rule should be fixed before observing the final game and encoded in the backtest. If the organizer wants no residual tie, use a random draw or a published deterministic timestamp; do not invent a rule after the result.

## Recommended joint score distribution

Use the market as an informative prior, then calibrate its scoreline shape rather than treating a spread and total as a complete distribution. Let `T` be the no-vig closing game total and `M` the no-vig closing home-minus-away spread (positive means home favored). A first mapping is

\[
  \mu_H=(T+M)/2,\qquad \mu_A=(T-M)/2.
\]

Team totals, when available, are useful direct checks on these means; moneyline information checks the implied win probability. Remove vig consistently and preserve the point-in-time line available before picks lock. Research finds that sportsbook totals and spreads contain substantial information about eventual scoring; a study in [PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0287601) reports that the sportsbook total explained much of the variation in median total and the spread explained much of the variation in median margin. The broad market-efficiency literature also treats the closing spread as an aggregate forecast, with important uncertainty around any single game ([Rochester economics paper](https://rcer.econ.rochester.edu/RCERPAPERS/rcer_546.pdf)). These sources support market calibration, not blind certainty.

For the mass function, compare three increasingly rich baselines:

1. **Independent count baseline:** negative-binomial or Poisson-like marginals for `H` and `A`, with means anchored to market-implied team scores. Poisson is a transparent benchmark, but NFL scores are more dispersed than a strict Poisson can allow.
2. **Dependent latent-game model (recommended):** draw a shared pace/possessions or game-environment factor, then conditional team scoring counts. This creates positive total dependence and allows a common high/low scoring game state, while the spread controls the allocation between teams.
3. **Empirical residual calibration:** on historical, point-in-time market lines, estimate the residual distribution of `(H−μ_H,A−μ_A)` by total, spread, favorite/underdog, venue, season era, and relevant availability/weather features. Shrink sparse buckets toward a pooled distribution and use a copula or another joint resampling method. This retains NFL-specific discrete score patterns and tail behavior.

The bivariate-count literature provides a principled reason not to assume independent scores: the [Karlis and Ntzoufras paper](https://doi.org/10.1111/1467-9884.00366) introduces dependence between opponents' scores and finds improved fit in sports-score prediction. An NFL-specific Poisson application is available from [Saraiva et al.](https://doi.org/10.5351/CSAM.2016.23.4.297). These are models to benchmark and calibrate, not evidence that Poisson is literally the NFL scoring mechanism.

Finally, map latent counts to legal/scoring-plausible integers. The scoring menu (especially repeated 3- and 7-point scoring events, safeties, and two-point tries) creates uneven support. NFL margins consequently cluster at key numbers such as 3 and 7; the [Washington Post's analysis](https://www.washingtonpost.com/sports/2022/09/20/nfl-margin-victory-point-spreads/) explains the structural reason. This matters most for an exact-score or team-score tiebreaker and for opponent crowding, not because a key-number heuristic can replace a full forecast.

## Modeling entrants and choosing a strategic guess

Estimate the distribution of opponents' submitted guesses from historical pool cards, segmented by experience, entry timing, and whether the entrant appears to use the market total. A useful behavioral mixture includes:

- market followers (rounding to the displayed total or a familiar score such as 27–24);
- favorite-score or narrative guesses;
- home/away scoreline templates;
- contrarians and low/high-total guesses; and
- mechanical defaults (multiples of five, repeated personal numbers).

Then, for each candidate guess, simulate the actual score from the calibrated joint model and opponent guesses from the behavioral model. Score the candidate under the confirmed distance and secondary rule. Optimize the probability of winning the tiebreaker (or expected incremental weekly prize), not just expected closeness. A candidate one point from the predictive median may be inferior if a large fraction of opponents occupy it; a nearby less-crowded integer can have higher winning probability. Report sensitivity to plausible opponent mixtures rather than presenting one “optimal” number as certain.

Calibrate with rolling, point-in-time backtests: probability integral/rank calibration for total and team scores, coverage of prediction intervals, log score or ranked probability score for the scoreline, and the realized distribution of tiebreaker errors. Track **tie density** (duplicate guesses, equal minimum distances, and residual ties) and the fraction of weeks in which the tiebreaker is actually reached. Tail truncation should be explicit; assigning all mass beyond a cap to the cap can artificially favor high guesses.

## Integration with weekly card optimization

The tiebreaker is conditionally relevant. The card's primary objective is weekly points and season objectives; score-guess utility is paid only when the entrant ties for the relevant point total (and may still be irrelevant if another entrant wins outright). A simulation should therefore draw, jointly:

1. game outcomes for all weekly games;
2. opponent pick cards and their weekly point totals;
3. the final game's score and all tiebreaker guesses; and
4. the pool's exact tie-resolution procedure.

Evaluate expected weekly prize, probability of finishing first, and season-long effects under the entrant's card policy. Do not let a high-variance tiebreaker optimization justify a materially worse game-pick card unless the simulated tie probability and prize value support it. Preserve dependence: the final game's outcome affects both its winner pick and its score tiebreaker, and shared game environments can affect score totals and perceived pick popularity. Sensitivity analysis should compare market-only, market-plus-empirical, and behavioral-guess models, with uncertainty intervals around the incremental value of the tiebreaker.

## Bottom line

Confirm the rule in writing; default to two-sided absolute error on combined points with a published residual tie rule. Build a discrete, market-anchored joint distribution for home and away scores, calibrate dependence and NFL scoring support, and choose the guess that maximizes simulated conditional win probability against opponent behavior. Treat the tiebreaker as a small conditional component of the card's overall expected value, not as a standalone score-prediction contest.
