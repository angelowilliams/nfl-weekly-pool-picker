# Tiebreaker strategy and score modeling

## Decision target

Let \(H\) and \(A\) be the final home and away scores. The two useful derived quantities are total \(T=H+A\) and margin \(M=H-A\) (with the sign convention made explicit in the pool rules). A forecast should retain a joint probability mass function \(p(h,a)\), not merely two expected scores: totals and margins are correlated, and an exact-score tiebreak needs the cells themselves.

The common absolute-error rule is a decision problem. If the contestant submits an integer score \(a\) and incurs \(L(a,Y)=|a-Y|\), posterior risk is

\[
R(a)=E(|a-Y|\mid\text{information}).
\]

Any posterior median minimizes \(R\); for a discrete distribution, every integer whose cumulative probability crosses one-half is optimal (ties can be broken by the pool's stated convention). This is a Bayes action, not necessarily the most-probable exact score or the posterior mean. The same result applies to total or margin if those, rather than both team scores, are scored. See [Dmochowski (2023), *A statistical theory of optimal decision-making in sports betting*](https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0287601) and [Murphy, *Machine Learning: A Probabilistic Perspective*, §5.7.1.4 (posterior median)](https://www.mit.edu/~mcusi/reverb/Machine_Learning-_A_Probabilistic_Perspective.pdf).

In a pool, however, the objective is usually to win (or share) rather than to minimize one's own error. Given other submitted guesses \(g_j\), the contest action is

\[
\arg\max_a P\{ |Y-a|<\min_j |Y-g_j|\}
\]

with half (or the specified fraction) of the probability assigned to ties. This can favor a less popular integer than the posterior median: moving one point can sacrifice a little expected accuracy while removing a likely shared tie. If opponents' guesses are unknown, model them as a distribution (often a mixture of market-like, fan-favorite, and round-number guesses) and maximize expected contest utility. If the pool first scores winner and only then invokes the tiebreak, condition the score distribution on the chosen winner; do not silently use an unconditional score forecast.

## Translating spread and total into score information

Use a de-vigged closing market total \(t_0\) and home-minus-away spread \(m_0\) as highly informative priors. The implied central scores are approximately

\[
\mu_H=(t_0+m_0)/2,\qquad \mu_A=(t_0-m_0)/2.
\]

These are market-implied locations, not guaranteed means: a spread is a median-like statement about margin and a total may be quoted with a half-point and vig. Fit a calibration layer using historical closing lines (allowing separate home-field, favorite, total, season, and weather effects) rather than treating the line as exact truth. A useful Bayesian formulation puts team/offense, defense, pace, and injury parameters around the market anchor and estimates residual uncertainty from past line errors. Evidence that market lines contain substantial information about score medians appears in [Dmochowski (2023)](https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0287601); the joint predictive content of totals and spreads is also documented in [Arscott (2023), *Market Efficiency and Censoring Bias in College Football Gambling*](https://doi.org/10.1177/15270025221148991) (college football is not NFL, so transportability must be checked).

## Candidate score models

### Independent Poisson baseline

Set \(H\sim\mathrm{Pois}(\lambda_H)\), \(A\sim\mathrm{Pois}(\lambda_A)\), with each intensity a calibrated function of the market-implied score above. It is transparent, easy to simulate, and gives \(T\sim\mathrm{Pois}(\lambda_H+\lambda_A)\) and a Skellam margin. It is a useful benchmark, but NFL points are not generic event counts: touchdowns produce 6 plus a 1/2-point try, field goals produce 3, and safeties 2. Thus it puts probability on many rare or impossible-looking residues and misses dependence created by game state, shared pace, and end-game strategy. It also assumes equal mean and variance and independent team scores.

### Correlated count models

A bivariate Poisson uses \(H=X_1+X_0, A=X_2+X_0\), yielding covariance \(\lambda_0>0\) while retaining count likelihoods. A negative-binomial or Poisson-lognormal mixture handles overdispersion; a copula or conditional count model can permit negative dependence when a high-scoring game by one team reduces the other's possessions. For a sports precedent, see [Karlis & Ntzoufras (2003), *Analysis of sports data by using bivariate Poisson models*](https://doi.org/10.1111/1467-9884.00366), which shows that even modest score correlation changes fit and predictive draw probabilities. NFL-specific estimation should test whether the sign and size of correlation vary with spread, pace, and whether the favorite leads.

### Structure-aware simulation

Prefer a generative simulation when exact-score mass matters. Simulate expected possessions and, for each team's drives, a categorical outcome (touchdown, field goal, safety, punt, turnover, or other), then simulate conversion choice and success after touchdowns. Add score differential, clock, fourth-down decisions, and overtime rules where relevant. This naturally concentrates mass on NFL scoring combinations and produces the joint \(p(h,a)\), \(p(T)\), and \(p(M)\). A simpler approximation is to simulate touchdowns and field goals as separate correlated counts and attach 1/2-point tries; validate its residual mass against real score cells. NFL Rule 11 specifies the core values—touchdown 6, field goal 3, safety 2, and try 1 or 2—in the [official NFL scoring rules](https://nfl-ops-prod-umbraco.azurewebsites.net/rules-officiating/video-explanations/video-rulebook/scoring-plays/).

### Empirical or market-calibrated ensemble

The most defensible production approach is an ensemble: structure-aware simulation (or bivariate count model) supplies shape and dependence, while a closing-line calibration layer supplies location. Blend on the log-score scale or use Bayesian stacking, with weights learned only in rolling historical training windows. Preserve fat tails for blowouts and a separate low-score/shutout component; shrink extreme model probabilities toward empirical market frequencies. Market calibration is a forecast input, not a claim that the market is unbiased—vig, half-point rounding, stale lines, and public bias remain possible.

## NFL discreteness and key numbers

The scoring alphabet (3 and 7 are especially common increments; 2, 6, 8, 9, 10, 13, 14, 17, 20, 21, 24, 27, 28, and 31 arise frequently) creates visible peaks in margin and total distributions. A continuous normal approximation can therefore mis-rank adjacent integers and understate mass at field-goal or touchdown-linked values. Post-process only with a pre-registered method: compare the model's cell probabilities with empirical NFL score frequencies, or use the simulation's scoring-event mechanism. Do not round each team's mean independently and call the result a probability forecast; calculate the median, mode, and contest utility from the full joint mass.

Report probabilities for \(T\) and \(M\), intervals/quantiles, and the top exact score cells. If a betting total is \(t_0\pm0.5\), respect its push convention; for a whole-number line, \(P(T=t_0)\) is a distinct push mass and must not be discarded. Likewise a spread push is \(P(M=s_0)\). The pool's tiebreak may have different rules (nearest absolute total, nearest margin, exact score, or a sequence), so implement those rules literally and document whether ties split, are carried forward, or use a secondary criterion. Handle overtime and official scoring corrections according to the pool's stated source and cutoff.

## Validation and reporting

Use rolling-origin, pre-kickoff evaluation: every forecast must use only information available at submission/line cutoff. Assess the full distribution with logarithmic score (strictly proper), ranked probability score or CRPS for ordered total/margin, and calibration/reliability plots by probability bucket. Also report mean absolute error for the median action, exact-cell log score, coverage of 50/80/95% intervals, and calibration of push/tie events. Compare against independent Poisson, market-only implied scores, and a historical empirical distribution. Bootstrap or season-block uncertainty intervals because games within a season and common market shocks are not independent. Choose hyperparameters by proper scoring rules, not exact-score hit rate; a model can rarely hit the mode while assigning badly calibrated tail mass. Finally, backtest the *contest* objective with realistic opponent-guess distributions: the best forecast under log score need not yield the most pool wins when guesses cluster on round numbers or consensus scores.
