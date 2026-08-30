# Market odds and win-probability estimation

## Scope and conclusion

Sportsbook prices are useful forecasts, but a quoted price is not automatically a probability: it includes margin, may reflect risk-management/customer flow, and can be stale. For a survivor/pool model, treat market probability as a time-stamped, uncertainty-bearing feature. The recommended default is a robust consensus of current, liquid books (or a sharp exchange/book benchmark), de-vigged with proportional normalization, with power/Shin alternatives used as sensitivity checks. Never use a closing line as a feature when the pool deadline precedes the close.

The recommendations below are engineering choices, not claims that any one de-vig formula recovers “true” probabilities.

## Converting American moneylines

For a two-outcome quote with American moneyline (m), the raw implied probability (q) is:

\[
q = \begin{cases}
100/(m+100), & m>0\\
(-m)/((-m)+100), & m<0.
\end{cases}
\]

Examples: +150 implies 0.4000; -150 implies 0.6000. These are break-even probabilities before accounting for bookmaker margin. Keep full precision internally; round only for display. Validate that moneyline is finite and nonzero, and preserve the timestamp, market type, and whether the line is suspended or stale.

NFL moneyline markets are usually two-sided, but ties and “draw/no action” rules differ by operator. If a tie is a paid third outcome, include it explicitly. For any (K)-outcome market, convert every outcome and normalize jointly; do not force a two-way formula onto a three-way market.

## Removing overround (vig)

Let (q_i) be raw implied probabilities and (S=\sum_i q_i). The overround is (S-1), or ((S-1)\times100%). The margin is economically necessary for a bookmaker to cover costs/profit and means the raw q's generally sum above one; this point and the behavioral complications are reviewed in [Cortis, “Are Sports Bettors Biased toward Longshots, Favorites, or Both?”](https://www.mdpi.com/2227-9091/9/1/22).

### Candidate de-vig transforms

1. **Proportional/multiplicative (baseline).**
   \[
   p_i=q_i/S.
   \]
   It is transparent, preserves the quoted relative shares, works for any (K), and is usually the best reproducible baseline when no information about margin allocation exists.

2. **Additive.** Set (p_i=q_i-c), choosing (c=(S-1)/K). This allocates equal absolute margin, not equal relative margin. It can produce negative values for extreme longshots and should be rejected or clipped only with explicit documentation.

3. **Power/odds-ratio.** Estimate (k>0) and set (p_i=q_i^k/\sum_jq_j^k), or equivalently fit a power transformation in odds space. (k) can be estimated from historical market outcomes with strict time-based cross-validation. This permits favorite–longshot curvature, but estimating (k) from a small NFL sample is noisy and can overfit.

4. **Shin (insider-informed).** Shin's method estimates an insider-trading parameter and allocates margin non-uniformly. It can be defensible for parimutuel-like or multi-outcome markets with informed bettors, but the parameter is not identified by one quote and results can be unstable. Compare it against proportional and power methods rather than treating it as ground truth. The favorite–longshot literature documents that bias direction varies by market structure; see the peer-reviewed review above and [Ottaviani & Sørensen, AER (2009)](https://www.aeaweb.org/articles?id=10.1257/aer.99.5.2129).

For two-way NFL markets, proportional, additive, power, and Shin values should be retained as a small model ensemble or uncertainty range. Select a transform using out-of-sample log loss/Brier score, not historical ROI alone (ROI is noisy and depends on price limits/availability).

## Consensus, exchange, and market-quality controls

An exchange price can be closer to a marginal market-clearing probability than a retail sportsbook price, but it requires commission, sufficient depth, and correct treatment of unmatched orders. Apply commission to the net payoff, inspect available depth, and reject prices with negligible liquidity. A consensus can reduce idiosyncratic bookmaker margin: collect quotes at the same instant, de-vig each valid quote, then use a liquidity-weighted mean or a robust median/trimmed mean. Do not average stale and live quotes equally.

Recommended quote filters:

- Record source, quote timestamp, retrieval timestamp, market status, limits/depth, and whether the quote is an opener, current line, or close.
- Exclude suspended markets, missing sides, impossible prices, and quotes older than a chosen freshness window. Widen or remove the window only when the market is demonstrably inactive.
- Detect outliers in log-odds (or no-vig logit probability), preferably with a median/MAD rule; retain the outlier as a diagnostic rather than silently deleting it. A single stale soft book must not move consensus probability.
- Align event identity, kickoff time, home/away designation, overtime/tie rules, and market settlement. A feed mismatch is more dangerous than a small statistical error.
- If books disagree materially, report dispersion and lower confidence; do not hide disagreement by aggressive trimming.

## Deadline line versus closing line

Define the **deadline line** as the latest valid quote actually observable at (or before) the pool's pick deadline. Define the **closing line** as the final pre-kickoff quote under a specified provider/market convention. Closing lines are valuable for retrospective benchmarking and can incorporate information arriving after a participant's decision, but using them in live selection is look-ahead leakage. Store both when available, while training/live scoring uses only deadline snapshots.

Evidence suggests information accumulates during the week, so line movement is itself informative but not automatically exploitable. In a study of three sequential NFL lines, [Aardal et al., “An intra-week efficiency analysis…”](https://www.sciencedirect.com/science/article/pii/S0927539813000509) found increasing information content through the week alongside some sentiment inefficiencies. Therefore compare (a) probability at the actual decision time, (b) subsequent movement, and (c) the close only for evaluation. Do not claim a deadline forecast is wrong merely because the close moved.

## Calibration and scoring

Evaluate probabilities on held-out seasons/weeks and by probability bins. A reliability diagram compares mean predicted p in a bin with observed win frequency; confidence intervals matter because extreme-probability bins are sparse. Use proper scores:

- Binary Brier score: ((p-y)^2), lower is better.
- Log loss: (-y\log p-(1-y)\log(1-p)), with sensible clipping for numerical stability.
- For (K) mutually exclusive outcomes, multiclass Brier is \(\sum_i(p_i-y_i)^2\), and multiclass log loss uses the probability assigned to the realized outcome.

The Brier score's decomposition into reliability, resolution, and uncertainty is summarized in [Jolliffe, “Some Remarks on the Reliability of Categorical Probability Forecasts”](https://journals.ametsoc.org/view/journals/mwre/136/11/2008mwr2329.1.xml). Use block/bootstrap confidence intervals by week or season because games are temporally clustered and market quotes across books are correlated. Calibration should be assessed at the same horizon used by the pool (deadline, not close), by favorite probability, season, home/away, and market liquidity. A calibrated market can still be unprofitable after vig; accuracy and tradable edge are different questions.

## NFL efficiency: what can and cannot be inferred

The evidence is mixed and period-dependent. [Golec & Tamarkin (1991), “The degree of inefficiency in the football betting market”](https://www.sciencedirect.com/science/article/pii/0304405X9190034H) reported two NFL biases over a fifteen-year historical sample, while noting that transaction costs determine exploitability. More recent work remains non-uniform: [Shank (2018), “Is the NFL Betting Market Still Inefficient?”](https://doi.org/10.2139/ssrn.3022567) reports statistical patterns in spread and totals markets, and [“An Examination of the Money Line Market for National Football League Games” (2024)](https://ideas.repec.org/a/mve/journl/v50y2024i2p87-117.html) reports opening/closing moneyline inefficiencies for 2007–2016. These studies do not establish a persistent, risk-free edge in today's moneyline market: samples, line definitions, multiple testing, market access, limits, and costs differ. Use the market as a strong prior and test any adjustment prospectively.

Favorite–longshot effects are also not a universal correction. The review by Cortis finds evidence for both favorite and longshot bias depending on outcome structure; consequently, a fixed “always favor favorites” adjustment is unjustified without calibration on the target feed and horizon.

## Propagating uncertainty into pool optimization

Do not feed a single overconfident (p_i) into a survival optimizer. Construct a distribution for each game probability from: (i) across-book dispersion, (ii) de-vig-method variation, (iii) time movement around the deadline, and (iv) sampling/calibration error. Practical choices include a logit-normal approximation, a beta distribution matched to mean/variance, or bootstrap resampling of books and historical weeks. Truncate probabilities away from exactly 0/1.

For each draw of the probability vector, recompute the pool objective (for example, probability of surviving all remaining weeks, expected share conditional on survival, or a risk-adjusted utility). Report the mean, lower quantiles, and rank stability of candidate picks. Penalize picks whose apparent advantage disappears under plausible de-vig methods or consensus subsets. When comparing multiple teams in one week, preserve dependence: shared injury/weather/news shocks and common market error mean independent beta draws can understate portfolio risk. A simple conservative implementation is scenario/bootstrap resampling of whole weekly quote panels; a richer model uses correlated latent logit shocks.

## Recommended default specification

1. At the pool deadline, capture fresh, settled two-way moneylines from multiple liquid books plus an exchange/sharp benchmark when available.
2. Convert American prices to q, reject invalid/stale/mismatched quotes, and compute proportional no-vig p per source.
3. Aggregate with a robust median or liquidity-weighted consensus; retain source dispersion.
4. Produce power/Shin (and, if useful, additive) alternatives; use historical deadline-horizon Brier/log loss to weight or reject them.
5. Feed a probability distribution—not just the point estimate—through the pool optimizer and show sensitivity to market source, de-vig method, and plausible line movement.
6. Evaluate prospectively against deadline snapshots, with closing-line movement reported separately as an information/benchmark statistic.

## Sources

- Cortis, “Are Sports Bettors Biased toward Longshots, Favorites, or Both? A Literature Review,” *Risks* (2021): https://www.mdpi.com/2227-9091/9/1/22
- Golec & Tamarkin, “The degree of inefficiency in the football betting market,” *Journal of Financial Economics* (1991): https://doi.org/10.1016/0304-405X(91)90034-H
- Aardal et al., “An intra-week efficiency analysis of bookie-quoted NFL betting lines in NYC,” *International Journal of Forecasting* (2013): https://www.sciencedirect.com/science/article/pii/S0927539813000509
- Shank, “Is the NFL Betting Market Still Inefficient?” *Journal of Economics and Finance* (2018): https://doi.org/10.2139/ssrn.3022567
- Ottaviani & Sørensen, “Surprised by the Parimutuel Odds?” *American Economic Review* (2009): https://www.aeaweb.org/articles?id=10.1257/aer.99.5.2129
- Jolliffe, “Some Remarks on the Reliability of Categorical Probability Forecasts,” *Monthly Weather Review* (2008): https://journals.ametsoc.org/view/journals/mwre/136/11/2008mwr2329.1.xml
