# Market odds and win-probability estimation: adversarial/model-risk review

## Bottom line

Moneyline prices are a useful, usually strong baseline for NFL winner probabilities, but they are not an observed probability oracle. A backtest can manufacture positive expected value (EV) by accidentally selecting surviving/high-quality books, using a future line, treating stale or copied quotes as independent evidence, or removing the margin with an unjustified method. The pool has no bet execution, so the relevant object is a calibrated estimate of game outcome probability at the *pick deadline*, not the best price that was visible at any later time.

This is an inference from the project design: an apparent edge is not evidence of exploitable skill unless it survives timestamp, availability, dependence, and uncertainty controls below.

## Threat model

### 1. Odds-provider survivorship and selection

Historical aggregators commonly expose only books/feeds that remain covered, licensed, or commercially available. A provider may also retain only selected markets, or silently drop a bookmaker during outages. This creates survivorship bias: the historical “consensus” may be made from today’s surviving books rather than the set a pool participant could actually observe. A sharp book that closed or was added later can also be backfilled into old weeks, creating hindsight selection. Individual bookmaker quotes are not equally actionable: a limit, jurisdiction, account status, or market suspension determines whether a quote could have been used.

Controls:

- Persist raw responses, provider/book identifiers, retrieval time, event start time, market status, and the provider's stated `last_update`/snapshot time. Never reconstruct the past from a current consensus endpoint.
- Define an availability universe before scoring (for example, books with a valid quote in at least 95% of eligible historical deadlines), and report results separately for all quotes, a fixed-book panel, and a sharp-book-only panel. Do not let availability be chosen after observing returns.
- Keep a data dictionary of book aliases, feed ownership, jurisdiction, and whether one “book” is a skin/white-label copy. If provenance cannot be established, collapse it into one source or exclude it from an ensemble.
- Treat a quote as usable only if the model’s intended jurisdiction/account could have seen it at the deadline; otherwise mark the game missing, not “best available.”

The historical Odds API documentation is explicit that the `date` parameter returns the closest snapshot equal to or earlier than the requested timestamp, which is useful but does not establish that every listed bookmaker was available at that time: [Odds API v4 guide](https://the-odds-api.com/liveapi/guides/v4/).

### 2. Timestamp semantics, stale updates, and leakage

“As of week start,” “retrieved at,” “last updated,” and “game start” are different clocks. A snapshot requested at 10:00 may contain a quote last updated at 08:00; a cached API response may be delivered at 10:05; and an event can be suspended or repriced between the snapshot and the pool deadline. Selecting the minimum/maximum odds over the entire day is direct look-ahead. Interpolating between snapshots can also use information from after submission.

Controls:

- Set one immutable cutoff per weekly contest (in the correct timezone), and use only records whose source timestamp is at or before that cutoff. Add a conservative latency buffer for API polling and publication delay.
- Store both `observed_at` (when the collector received data) and `source_updated_at` (when the source says the quote changed), plus `requested_at`, `snapshot_at`, and `event_start_at`. Reject records with impossible clock orderings or unknown timezone.
- For each game, generate a “what was knowable” audit record: latest eligible quote, age at cutoff, number of updates, and whether the market was suspended. A stale quote should be down-weighted or excluded, with a missingness flag—not silently carried forward.
- Perform a strict time-travel test: rerun the feature builder after deleting all records after each historical cutoff; output must be byte-for-byte identical. Include a test that a post-cutoff line move cannot change a past pick.
- Use closing lines only as a *separate* retrospective benchmark/diagnostic (e.g., closing-line movement), never as the submitted pick input.

### 3. Limits and the meaning of “market probability”

The displayed price can be a thin, low-limit opinion or a promotional/incorrect quote. A book may limit a bettor, cap stake, suspend a market, or accept only a small amount before moving the number. Thus an outlier is not necessarily a tradable edge, and “best price” may be economically unavailable. Since this project chooses winners rather than stakes, limits matter indirectly: they determine which quotes are credible signals and whether an apparent disagreement could persist.

Controls:

- Label each source as reference-only versus plausibly actionable; report a “top-of-market” result only with an explicit assumed accessible book panel.
- Winsorize or trim extreme prices only under a pre-registered rule; show untrimmed and trimmed sensitivity. Never discard outliers solely because they lose.
- Require a minimum number of independent, current quotes for a consensus. If not met, widen probability intervals and fall back to a benchmark rather than manufacture precision.

### 4. Correlated books and pseudo-replication

Books frequently copy a market-maker/feed or react to the same news. Ten nearly identical quotes are not ten independent probability measurements. Weighting every row equally makes confidence intervals too narrow and encourages a false sense of consensus. Conversely, a single stale outlier can dominate a naïve best-price rule.

Controls:

- Cluster by feed/ownership and estimate weights at the cluster level, not per quote. Cap any one cluster’s contribution.
- Use robust location (median or trimmed mean of log-odds) and a dispersion term. Report effective sample size after correlation adjustment.
- Bootstrap by game/week and feed cluster, not by individual bookmaker row. Any claimed EV must remain positive under block bootstrap confidence intervals.

### 5. Missing historical snapshots

Gaps are rarely random: obscure games, early openers, outages, suspended markets, and books with bad news may be missing more often. Forward-filling or using the nearest record on either side of a cutoff can leak information and bias toward well-covered games. A complete-looking panel can therefore be less honest than an incomplete one.

Controls:

- Keep a complete game-by-cutoff ledger with explicit states: observed, stale, suspended, unavailable, and imputed. Imputation is for diagnostics only and must never be the sole production input.
- Report coverage and results stratified by missingness, kickoff proximity, favorite probability, and game primetime/status. Require a pre-specified minimum coverage for deployment.
- Use sensitivity bounds for missing games (benchmark probability, conservative favorite probability, and market-dispersion interval), rather than a single imputation.

## Removing overround (vig) without inventing edge

For a two-way moneyline, convert American odds to raw implied probabilities and note that their sum exceeds one. The excess is bookmaker margin, but the allocation of that margin between teams is unobserved. Proportional/multiplicative normalization, additive normalization, power transforms, and Shin-style methods answer different assumptions. There is no generally correct de-vig transform; selecting the one that produces the best historical EV is overfitting.

Controls:

- Pre-register one primary transform (simple proportional is a transparent baseline) and at least two alternatives, including an allocation that allows favorite–longshot asymmetry. Publish raw probabilities, overround, and the transformed values.
- Fit any bias/de-vig parameters only on earlier seasons or rolling training windows; freeze them for each test week. Do not fit to the same outcomes used to claim performance.
- Treat overround uncertainty as a probability interval in Monte Carlo: sample across approved transforms or a conservative convex hull, then report the fraction of simulations with positive EV.
- Compare against raw consensus, no-vig consensus, a simple historical favorite baseline, and a closing-market benchmark. A model that “wins” only one transform fails the robustness test.

Favorite–longshot bias is documented in fixed-odds college football and basketball markets, with heavy favorites in that study roughly eliminating the bookmaker commission rather than creating free profit: [Berkowitz, Depken & Gandar (2017)](https://doi.org/10.1016/j.qref.2015.11.011). The finding is not automatically transferable to NFL moneylines or to this pool; it is a reason to stress, not to assume, a bias correction. Whelan provides a theoretical account of how risk aversion and disagreement can generate the pattern even in competitive fixed-odds markets: [Whelan (2024), *Economica*](https://doi.org/10.1111/ecca.12500).

## Probability ensemble recommended for the pool

Use a conservative, time-frozen ensemble rather than a single bookmaker or an “optimal” de-vig formula:

1. **Market baseline:** cluster-level median of current, eligible log-odds; calculate proportional de-vig and retain overround/dispersion.
2. **Reference-market variants:** sharp-book cluster and all-book cluster, each with a cap so one source cannot dominate.
3. **Structural baseline:** a season-prior or league-rate model (home advantage and team strength only if available at cutoff), which is deliberately boring and protects against feed-wide errors.
4. **Bias variant:** pre-trained favorite–longshot adjustment, shrunk strongly toward zero and only activated if it improves rolling out-of-sample proper scores.
5. **Mixture:** weights selected in earlier rolling windows by log loss/Brier score with shrinkage toward equal weights; impose a floor on the structural baseline and an uncertainty penalty for stale/low-coverage games.

Evaluate probabilities with strictly proper scores, reliability plots, sharpness, and decision utility—not hit rate alone. Gneiting and Raftery explain why proper scoring rules reward honest probabilities and distinguish calibration from sharpness: [Gneiting & Raftery (2007)](https://doi.org/10.1198/016214506000001437). For each probability bucket, report count, mean forecast, observed frequency, confidence interval, Brier score, and log loss. Calibrate only on temporally prior data; recalibration on the test season is leakage.

## Stress tests for fake backtest EV

Run these as mandatory alternate worlds, with code/configuration frozen before outcomes are read:

- **Timestamp:** cutoff minus/plus 15–60 minutes; source-updated versus collector-received time; remove all records after cutoff; add realistic API delay.
- **Line availability:** fixed-book panel; sharp-only; all-book; random book dropout; worst-case dropout of the apparent best price; no quote older than a pre-set age.
- **Dependence:** one representative per feed cluster; cluster bootstrap; cap any source at 10–25% weight; remove the market-maker cluster entirely.
- **De-vig:** proportional, additive, power/Shin-like, and a margin-allocation interval; include raw-vig probabilities as a deliberately pessimistic benchmark.
- **Bias/drift:** no favorite–longshot correction; correction learned only from prior weeks; correction sign reversed; probability shrinkage toward 0.5 and toward the historical base rate.
- **Missingness:** complete cases versus all games with fallback; no imputation; conservative/wide intervals for low coverage.
- **Decision:** optimize expected weekly score, then test regret against a simple highest-probability pick. Use nested Monte Carlo and include probability/parameter uncertainty, not only simulated game randomness.
- **Placebo and permutation:** shuffle player archetypes across games/weeks and shift odds by one week (which should destroy any genuine alignment). A persistent “edge” indicates leakage or an artifact.

## Acceptance gates

Do not describe the strategy as plus-EV unless all gates pass:

- **Provenance gate:** every production feature has raw source, book/feed identity, timestamps, timezone, cutoff, and availability status; no post-cutoff data; unresolved clock ambiguity causes rejection.
- **Coverage gate:** pre-registered minimum eligible quote/game coverage; missingness and stale records are visible in the report; no hidden forward-fill.
- **Calibration gate:** rolling, season-held-out Brier/log loss and reliability are no worse than the market baseline beyond a pre-set tolerance; confidence intervals account for game/week clustering.
- **Robustness gate:** claimed improvement survives at least the timestamp, fixed-panel, cluster-dependence, and de-vig stress tests. Report median and lower-tail EV, not just the favorable specification.
- **Economic/decision gate:** positive expected score is measured against the simple max-probability baseline and a conservative probability ensemble; it is not inferred from bookmaker payout or an inaccessible best price.
- **Drift gate:** monitor weekly calibration, line age, overround, coverage, and ensemble weight changes. Freeze or revert to the baseline after a control-chart breach or a statistically meaningful calibration deterioration.
- **Reproducibility gate:** archive the exact snapshots/configuration used for every pick and rerun an as-of audit that cannot see later data.

Passing these gates establishes a defensible forecasting process, not guaranteed profit. With only one NFL season and roughly one observation per game, uncertainty will be large; the honest default is to shrink toward the market/structural baseline and label any EV estimate as fragile until it persists across future seasons.
