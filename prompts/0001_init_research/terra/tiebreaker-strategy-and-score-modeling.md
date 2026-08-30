# Tiebreaker Strategy and Score Modeling

## Recommendation

Treat the score tiebreaker as a **conditional, secondary prize decision**. It is valuable only in simulations where our weekly pick card is tied for the relevant lead. First lock the pool rule in writing. Then use a small, auditable model: a market-anchored **discrete joint distribution of home and away scores**, an opponent-guess distribution estimated from historical cards with substantial shrinkage, and rule-faithful conditional simulation (or exact enumeration) to select the guess with the greatest expected share of the tiebreak prize.

Do not begin with a drive-by-drive simulator, elaborate player archetypes, weather features, or a joint optimizer that changes ordinary picks. Those are possible extensions, but the likely early sources of error are an ambiguous contest rule, score-model miscalibration, sparse opponent data, and failure to account for shared winners.

## 1. Rule confirmation is a prerequisite

“Closest final score” is not a sufficiently specified objective. Obtain and retain the organizer's written answers before producing a definitive recommendation:

- What is guessed and ranked: combined points, home and away scores in a specified order, winning-team score, margin, or another quantity?
- What distance applies: absolute total error, team-by-team Manhattan error, Euclidean error, a lexicographic rule, or closest-without-going-over? Are guesses constrained to non-negative integers or plausible football scores?
- Does the official final include overtime and later statistical corrections? Which game book/source and cutoff are authoritative? How are postponed, cancelled, or rescheduled games handled?
- When distances are equal, is the prize split, awarded by a published secondary rule, carried forward, or randomly drawn? Are duplicate guesses and late revisions permitted?
- Is the final game also one of the ordinary winner picks, and does it count before the tiebreak is invoked?

The NFL's scoring and game-book rules can identify how a final score is recorded, but they do not determine the pool's scoring convention. NFL scoring is inherently integer and uneven: touchdowns are worth six before a try, field goals three, safeties two, and tries one or two points ([NFL Rulebook, Rule 11](https://operations.nfl.com/media/tvglh0mx/2023-rulebook_final.pdf)). The rule engine must therefore operate on discrete outcomes and include the pool's own tie policy.

Until this is resolved, report separate, clearly labeled results for plausible rules rather than silently assuming one. A reasonable *default only if confirmed* is two-sided absolute error on combined points, including overtime, with a specified shared-prize or terminal-tie procedure.

## 2. Forecast distribution: one pragmatic model hierarchy

Let \(Y=(H,A)\) be the final home/away score, \(S=H+A\) its total, and \(M=H-A\) its margin. Maintain a joint probability mass function \(p(h,a)\); derive distributions for \(S\) and \(M\) from it. A total-only tiebreak can optimize from \(p(S)\), but retaining the joint distribution prevents redesign if the rule uses an ordered score and preserves the dependence needed when the last-game winner pick matters.

At the submission deadline, take a timestamped consensus total \(t\) and home-minus-away spread \(m\), using a documented sign convention. Their score locations are approximately

\[
\mu_H=(t+m)/2,\qquad \mu_A=(t-m)/2.
\]

These are anchors, not literal means or a complete score distribution. Market lines contain useful score information, but their uncertainty and calibration error remain material; the cited study finds sportsbook totals and spreads informative about scoring and margin medians ([Dmochowski, 2023](https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0287601)). Preserve the decision-time line—not a later closing line unavailable to the entrant—and use de-vigged moneyline probabilities only as a diagnostic of the model's implied winner probability.

### MVP score model

Use historical, point-in-time games to form a **market-conditioned empirical residual distribution** around \((\mu_H,\mu_A)\), with broad pooling and shrinkage. Condition only on variables with enough data and available at lock (at minimum total/spread; optionally favorite/home status or coarse season regime). Resample or smooth residual score pairs, translate them to the current market anchor, impose non-negative integer bounds, and renormalize the bounded grid. This approach directly preserves discrete score cells, total/margin dependence, and tail behavior without claiming a particular count process is the NFL's true generator.

Calibrate the resulting cells and total/margin distributions in rolling, time-ordered tests. NFL scoring increments cause visible irregularities and key-number concentrations, so a rounded Normal forecast or independently rounded team means can mis-rank nearby legal guesses. The discrete PMF, rather than a generic key-number heuristic, should decide the ranking.

### What to benchmark, defer, and reject

- **Benchmark:** independent Poisson (and, if inexpensive, a negative-binomial or bivariate-count variant) is useful as a transparent comparison, not as the production assumption. It ignores or simplifies overdispersion, shared game environment, and football's scoring combinations. Correlated score models are statistically plausible in sports ([Karlis and Ntzoufras, 2003](https://doi.org/10.1111/1467-9884.00366)); use them only if they improve held-out calibration.
- **Defer:** drive/possession simulations, copulas, latent pace models, detailed injuries/weather, and ensembles add parameters and fragile assumptions. Exact-score NFL work has found betting markets difficult to beat out of sample ([Baker and McHale, *Forecasting exact scores in National Football League games*](https://www.sciencedirect.com/science/article/abs/pii/S0169207012001070)); that is a reason to require evidence before adding complexity.
- **Reject as a default:** rounding the implied scores to a single “plausible” 27–20 score, using only a total normal distribution, or selecting the scoreline mode as if it were automatically contest-optimal.

## 3. Bayes forecast versus contest action

For a confirmed total-only, two-sided absolute-error rule, the prediction that minimizes personal expected error is any median of \(S\):

\[
\arg\min_g E[|S-g|].
\]

For squared error it is the mean; for team-by-team Manhattan loss, coordinate-wise medians are a baseline but the joint distribution is still needed for the contest. A median is a **Bayes action for accuracy**, not necessarily the best pool entry. Proper probabilistic forecasts should be evaluated with proper scores and calibration, rather than with the hit rate of one chosen score ([Gneiting and Raftery, 2007](https://doi.org/10.1198/016214506000001437)).

The actual action maximizes prize utility against other entries. If \(G_{-i}\) are the score guesses of the other members of the tied weekly group and \(d\) is the confirmed distance, select

\[
g^*=\arg\max_g E\left[U(g,Y,G_{-i})\mid \text{our weekly card is tied for the lead}\right],
\]

where \(U\) implements the actual payout. For example, if closest entrants split the prize, \(U=1/k\) when our guess is among \(k\) equal closest guesses, and zero otherwise. A near-median but less crowded integer or score pair can then beat the median. Conversely, moving to an implausible score merely to be different is not an edge.

## 4. Opponent-guess distribution

Estimate the relevant distribution from historical submissions, not from a hypothetical population of independent rational forecasters. Model mass over the rule-relevant representation: score pair where the rule ranks pairs, and total/margin as derived views. At a minimum preserve observable heaping around market-implied, conventional football, and round-number guesses; duplicate and near-duplicate entries are part of the payoff, not noise.

Use a conservative mixture: a smoothed historical histogram plus a simple behavioral baseline centered on the current market and common score patterns. Where history supports it, condition on the opponent's final-game winner pick and the pool population likely to tie; a score guess and winner pick are usually dependent. Apply hierarchical shrinkage to player-level tendencies and treat within-week copying/common public information as correlated rather than independent draws.

Do not use unseen current-week opponent guesses. With incomplete historical cards, label observations complete, partial, or unknown: replay complete rows exactly; give bounds or pre-specified sensitivity simulations for partial rows; exclude unknown guesses from behavioral fitting while retaining verified football outcomes for the score model. If plausible opponent models select different entries, call the recommendation unstable and fall back to the forecast baseline.

## 5. Conditional simulation and the final-game interaction

For each legal candidate guess on a bounded integer grid:

1. Draw or enumerate \(Y\) from the calibrated discrete joint PMF.
2. Generate opponent score guesses from the shrinkage/cluster-aware model.
3. Simulate the full week's game outcomes and opponent winner-pick cards, identify the tied top-score group, and only then apply the rule engine to its guesses.
4. Apply the exact shared-winner or secondary-tie rule and average the payoff.

For a modest score grid, direct enumeration is preferable to noisy Monte Carlo for the final game; use simulation for the wider weekly-card/tied-set process and common random draws across candidates if needed. Report unique-win probability, probability of sharing closest, expected prize share, and uncertainty—not a single unqualified “win probability.”

When the final game is an ordinary pick, its realized score determines both the chosen winner's correctness and the tiebreak distance. Simulate them jointly. If a submitted score must be consistent with the selected winner, restrict candidate score pairs accordingly. Do not condition on a generic tiebreak event independent of the final game; it can select the wrong score guess and incorrectly credit it with card EV.

The weekly objective is prize-weighted, for example:

\[
EV= P(\text{outright weekly win})\,P + P(\text{tied lead})\,E[U\mid\text{tied lead}]\,P,
\]

with the pool's actual payout \(P\) and any relevant season value added separately. Optimize the score guess after holding the winner-pick card fixed in the MVP. Change a game pick only after full joint simulation shows that the incremental tiebreak EV exceeds the lost primary-card EV.

## 6. Validation, fallback, and escalation gate

Use rolling-origin or season-held-out evaluation, with every input frozen at the historical submission deadline. Fit all residual distributions, smoothing, archetypes, and candidate-selection choices inside each training window. Random folds, later line data, later player labels, and choosing the historically realized best guess all leak information.

Evaluate both layers:

- **Forecast quality:** log score for score cells, ranked probability score/CRPS for totals and margins, interval coverage, and calibration/reliability of total, margin, win, and push/tie probabilities.
- **Contest value:** rule-faithful replay of expected tiebreak share and rank, tie density (duplicates, equal minimum distances, residual ties), frequency of reaching the tiebreak, and prize EV relative to the rule-locked baseline. Quantify uncertainty with week/season-block resampling and sensitivity to line timing, overtime, truncation, and opponent-mixture weights.

The deployment fallback is the rule-locked posterior median for the scored target from the market-anchored distribution (with a documented deterministic choice if several medians qualify), no opponent-specific adjustment. If even market data are unavailable, use a recency-weighted historical median of that same target and label its higher uncertainty.

Escalate only if a pre-specified rolling held-out test shows a practically material, robust lift over the fallback—suggested gate: at least a one-percentage-point absolute gain in simulated tiebreak-win probability or comparably material expected-share gain, with its lower uncertainty bound above zero across reasonable rule and opponent-model sensitivities. Also require that \(P(\text{tied lead})\) times that conditional gain times the weekly purse clears an operationally meaningful EV threshold set before testing. Otherwise retain the MVP; a rare tiebreak and sparse history cannot justify complex modeling or weaker winner picks.

## MVP deliverables

- Versioned written pool rules, authoritative-score source, and hand-checked examples of all tie cases.
- Timestamped market inputs; a discrete market-anchored joint score PMF; and documented bounds/renormalization.
- Historical opponent-guess completeness audit, crowding summary, and shrinkage mixture.
- Rule-faithful joint weekly simulation or enumeration, with logged candidate actions and uncertainty.
- Rolling backtest comparing the fallback, market-only baseline, and MVP, plus the escalation gate decision.

This sequence makes the tiebreaker useful without overstating its importance: forecast the discrete game well, predict crowding cautiously, and only exploit differentiation where it produces demonstrated conditional prize value.
