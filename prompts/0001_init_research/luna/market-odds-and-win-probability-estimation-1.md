# Market odds and win-probability estimation

## Recommendation in brief

Treat the market as a time-stamped forecast, not as a probability column supplied by a bookmaker. For each game, store every available moneyline quote and its timestamp, identify the last quote at (or just before) the pool's actual submission deadline, remove the margin, and validate that transformation out of sample. A strong first production specification is:

1. Use a broad, stable panel of regulated books; prefer books with consistently available, competitive NFL prices and retain book identity rather than silently treating all quotes as interchangeable.
2. Convert American odds to raw implied probabilities, then calculate a consensus from several *contemporaneous* books after removing vig.
3. Use proportional normalization as a transparent baseline and Shin probabilities as the primary alternative. Select (or blend) them using rolling, pre-season validation of Brier score/log loss and reliability—not by inspecting the test season.
4. Use the deadline snapshot, not the eventual closing line. Closing prices are useful as a diagnostic benchmark only when they were observable before the pool locked.
5. Shrink the market forecast toward 0.5 when the market is thin, stale, internally dispersed, or far outside the historical calibration range. Blend a football model with market probabilities only when rolling backtests demonstrate incremental calibration and proper-score improvement.

The market probability is an input to the pick/opponent simulation, not itself the final pick. For a single game and no opponent effects, selecting the team with the larger estimated win probability maximizes expected points. The pool's weekly prize and season strategy can make a lower-probability, less-popular pick optimal; that is a portfolio/game-theory decision downstream of probability estimation.

## Moneyline conversion and the vig problem

For American odds (A), the bookmaker's raw (vig-inclusive) implied probability is

\[
q(A)=\begin{cases}100/(A+100),&A>0\\ |A|/(|A|+100),&A<0.\end{cases}
\]

Equivalently, decimal odds (d) give (q=1/d). In a two-outcome market, (M=q_1+q_2-1) is the overround (margin). A quote of -150/+130, for example, yields approximately .600 and .435, a book sum of 1.035 and 3.5% overround. Neither .600 nor .435 is a fair win probability.

At minimum report three columns: raw (q_i), book sum/overround, and fair (p_i). Keep the original price and timestamp for auditability.

### Margin-removal choices

* **Multiplicative/basic normalization:** (p_i=q_i/\sum_jq_j). It is simple, sums to one, and is a useful benchmark. Its implicit assumption is that margin is proportional across outcomes.
* **Additive normalization:** subtract the same amount from each (q_i) so probabilities sum to one (in two-way markets, (p_i=q_i-M/2)). This can become nonsensical near 0/1 and has no compelling reason to allocate margin equally in all markets.
* **Shin:** estimate the insider/informed-bettor parameter (z), then solve Shin's implied-probability equations. It allows margin allocation to vary with outcome probability. Štrumbelj's evaluation over 37 competitions and five team sports found Shin forecasts more accurate than basic normalization and regression alternatives, while also finding meaningful differences among bookmakers; its advantage and source differences shrink as market size rises ([Štrumbelj, *International Journal of Forecasting*](https://www.sciencedirect.com/science/article/pii/S0169207014000533)).
* **Power method:** choose (k) so (\sum_i q_i^k=1), and set (p_i=q_i^k). This is a useful sensitivity check and can represent systematic favorite/longshot distortion, but (k) must be estimated without leakage.

Do not declare one method universally true. Fit/evaluate methods by season or rolling week using Brier score, log loss, ranked probability score (if a tie is represented as a third outcome), calibration intercept/slope, and reliability diagrams. Štrumbelj separately reports that basic normalization can be biased and that the choice can change conclusions about outcome uncertainty ([comment on odds-derived probabilities](https://journals.sagepub.com/doi/abs/10.1177/1527002513519329)).

## Which market and which source

The useful object is a *consensus of liquid, contemporaneous prices*, not a favorite bookmaker selected after seeing outcomes. Capture the same market definition everywhere: NFL moneyline, regulation/game winner settlement, timezone, event ID, and whether overtime is included. Exclude props, futures, alternate lines, and live markets from this estimator.

For practical data collection, an odds aggregator can provide coverage and book-level quotes. The Odds API documents an NFL `h2h` (moneyline) market and says its paid historical NFL featured-market archive reaches back to mid-2020; it also warns that historical availability depends on when a bookmaker was added ([NFL odds page](https://the-odds-api.com/sports/nfl-odds.html), [API documentation](https://the-odds-api.com/liveapi/guides/v4/)). That makes it a candidate source, not proof of complete historical coverage. Preserve provider, book, endpoint, retrieval time, and missingness. Check a sample against a second provider or archived book screen before relying on it.

Some books are restricted by jurisdiction or limit accounts. A high-limit/sharp reference can be informative, but do not assume a single “sharpest” book is always best: the comparative research found bookmaker accuracy differences, and exchange prices are not automatically superior in smaller markets ([Štrumbelj](https://www.sciencedirect.com/science/article/pii/S0169207014000533)). Retail books may reflect promotional pricing, account-specific limits, or stale numbers. Treat these as source features and test them.

## Consensus construction

For each snapshot (t), de-vig each valid book (b) to obtain (p_{b,g,t}), then combine books only if their quote timestamps fall within a defined window (for example, 5–15 minutes). Good defaults are:

* median of fair probabilities (robust to one stale/outlier quote);
* trimmed mean or inverse-variance weighted mean after estimating each book's historical error;
* a logit-scale weighted mean, (\operatorname{logit}(p)=\sum_bw_b\operatorname{logit}(p_b)), which avoids arithmetic averaging's tendency to behave oddly near the endpoints.

Estimate weights using only prior weeks/seasons, cap any one book's weight, and report the number of books, dispersion (IQR/standard deviation), and quote age. A wide panel disagreement is an uncertainty signal, not evidence that the mean is precise. When only one stale quote exists, label the forecast low-confidence and shrink toward a league/week prior.

Do not average raw probabilities before removing vig: books differ in margin, and a high-vig quote then receives disproportionate influence. Do not combine opening quotes from one book with closing quotes from another as though they were a simultaneous consensus.

## Timing, archives, and leakage controls

Define “decision time” as the instant the pool actually locks picks, separately for each game if the pool permits late changes. Use the latest quote whose timestamp is no later than that lock (with a documented grace/latency rule). If picks are submitted once for the week, freeze a weekly snapshot at the real submission deadline. Quotes posted after that instant—including kickoff/closing prices—are unavailable information and create look-ahead bias.

Historical odds must be event-time data, not a table containing only final results and a line labeled “closing.” Store: event ID, scheduled kickoff, quote timestamp in UTC, bookmaker, market/settlement rule, home/away, odds, and source retrieval timestamp. Deduplicate updates, retain line movement, and make missing observations explicit. The closing line is a valuable *ex post benchmark* (e.g., closing-line value and whether it calibrated), but it is not a valid feature for a deadline-time backtest unless the deadline preceded that close and the quote was observable.

NFL lines can move after injuries, weather, inactive announcements, and limits change. Line movement is informative but not a causal probability update by itself. Compare a deadline snapshot with the subsequent close as a diagnostic; never use the movement direction to revise the historical deadline forecast in the same evaluation.

## Limits, liquidity, and uncertainty

Sportsbook quoted prices are not a perfectly continuous exchange-clearing market. In NFL betting, bookmakers adjust prices in response to bets and other information; the NBER's empirical study specifically uses prices and quantities over an NFL season and finds bookmaker price-setting differs from a conventional market-maker mechanism ([Levitt, NBER Working Paper 9422](https://www.nber.org/papers/w9422)). Consequently, a displayed number can be stale, account-limited, promotional, or unavailable at the user's stake.

Track observable proxies for reliability: number of independent books, age of newest/oldest quote, overround, book disagreement, whether both sides are posted, and whether a quote is suspended or repeatedly unchanged. If handle/limits are available, use them; otherwise do not invent liquidity from odds alone. A practical uncertainty interval can combine historical residual error with cross-book dispersion, then widen it for stale/thin snapshots. For simulation, draw (p_g) from a bounded distribution around the consensus (or use bootstrap residuals), rather than pretending the point estimate is known exactly. Keep uncertainty separate from outcome randomness: even a perfectly calibrated (p=.70) loses 30% of the time.

## Ties, pushes, and canceled games

Moneyline prices generally have two sides, but an NFL game can end tied in the regular season. Confirm each source's settlement rule (some markets include overtime; some historical feeds may encode a draw or void). If the pool awards a prediction only for a team win, model a third outcome (p_T) and normalize team probabilities over all three outcomes; if ties are treated as a push/no point, encode that explicitly in the scoring simulator. Do not silently map a tie to a loss for one team. Canceled/postponed games and voided bets should be removed from the weekly opportunity set or modeled under the pool's actual rule, never scored as an ordinary loss.

## Calibration, bias, and favorite–longshot effects

Evaluate probability bins against realized outcomes, with binomial confidence intervals and enough observations per bin. Also calculate Brier score (N^{-1}\sum_i(p_i-y_i)^2), log loss (-N^{-1}\sum_i[y_i\log p_i+(1-y_i)\log(1-p_i)]), calibration slope/intercept, and sharpness (spread of predictions). Use rolling or leave-one-season-out calibration; isotonic regression is flexible but can overfit a single NFL season, so logistic calibration or hierarchical shrinkage is a safer first choice.

The favorite–longshot bias means raw market probabilities may be systematically too high for unlikely outcomes (or the direction can vary by market). NBER evidence documents overestimation of low-probability events in betting/prediction markets ([Snowberg and Wolfers, “Ensuring Calibration on Small Probabilities”](https://www.nber.org/system/files/working_papers/w12060/w12060.pdf)); a sports-market review notes that the apparent direction depends on whether the market is two-way or multi-outcome ([Šebová and Krištofík, *Risks*](https://www.mdpi.com/2227-9091/9/1/22)). Therefore estimate a probability-to-outcome calibration curve for this NFL market, rather than importing a horse-racing correction. Test a power/Shin/linear-logit correction in held-out weeks and constrain it to avoid implausible endpoint probabilities.

## Combining a football model with the market

Use the market as a strong prior/baseline. A football model (ratings, injuries, rest, weather, etc.) should enter only through a pre-registered, out-of-sample combination, for example

\[
\operatorname{logit}(p_{blend})=\alpha+\beta\operatorname{logit}(p_{market})+\gamma\operatorname{logit}(p_{model}),
\]

with coefficients fit on prior seasons/weeks and regularization. Start with market-only, model-only, and fixed blends; compare proper scores and calibration by week, favorite status, market dispersion, and time-to-kickoff. If the model and market share inputs, averaging them does not create independent evidence. A model should earn nonzero weight through incremental held-out performance, not in-sample edge or a handful of dramatic upsets.

For a pool, convert the final (p_g) into the joint Monte Carlo model of other entrants' picks. Expected weekly points for a candidate pick (x_g) are (p_g) (or the appropriate scoring probability with ties), but the weekly-prize EV depends on the probability distribution of *everyone's* scores and the final-score tiebreaker. Market uncertainty should be propagated into that simulation; otherwise tiny, unsupported probability differences will manufacture false certainty about a contrarian pick.

## Diagnostics and failure modes checklist

* Verify American-odds sign parsing, team orientation, overtime/tie settlement, and duplicate event IDs.
* Log raw odds, de-vig method, book count, overround, quote ages, dispersion, and final (p) for every game.
* Test stale-quote thresholds and book inclusion rules on historical data without using outcomes to choose the current-week source.
* Stratify calibration by probability decile, favorite/underdog, home/away, week, and quote age; report uncertainty intervals.
* Compare deadline probabilities with (unavailable-at-decision) closing probabilities only as a separate CLV/diagnostic report.
* Never infer true probabilities from a single bookmaker's margin-inclusive prices, a consensus that mixes timestamps, or a data vendor's unverified “consensus” field.
* Avoid converting a tiny estimated edge directly into a pick: require robustness across de-vig methods, source subsets, and probability uncertainty draws.

The operational default should therefore be a time-aligned, multi-book, de-vigged consensus with Shin and proportional probabilities tracked side by side, rolling calibration, and explicit uncertainty flags. This is transparent enough to backtest and conservative enough that downstream opponent modeling does not overreact to artifacts in odds data.
