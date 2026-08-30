# Contest economics and objective function: a decision-science view

## Executive recommendation

The optimizer should target expected contest cash (weekly awards plus season award), with risk and model uncertainty reported separately. Expected weekly points and weekly win probability are useful diagnostics, not the objective. A weekly specialist has a plausible edge only if opponents’ behavior is sufficiently concentrated and sufficiently predictable, and only if the specialist’s gain in weekly payout share exceeds its season-prize and survival opportunity cost.

The central assumption—“most entrants compromise between the weekly and season contests”—is a hypothesis, not an economic fact. It should be tested against observed pick behavior and competing behavioral models. Do not hard-code it as the reason a strategy is profitable.

## What is sourced versus what is inferred

Facts supplied by the project brief: there are about 155 entries; each correct game prediction earns one point; there is a weekly prize stated as `7x`; weekly ties use closeness to the actual final-game score; the same weekly points contribute to a season contest. The season payout schedule, tie details, and whether `7x` is gross or net remain unknown.

General decision-science facts are that expected utility evaluates lotteries by expected utility rather than expected dollars, while concavity represents risk aversion ([Teitelbaum, *Expected Utility Theory*](https://doi.org/10.1007/978-1-4614-7883-6_805-1)). Contest experiments find behavior can differ from risk-neutral equilibrium and that risk-taking is affected by contest incentives and opponents ([Astebro et al., *Gambling in risk-taking contests*](https://doi.org/10.1016/j.jebo.2024.02.024)). Prize concentration matters in contest theory: under linear or concave effort costs, a winner-take-all prize can maximize effort ([Moldovanu and Sela, AER](https://doi.org/10.1257/AER.91.3.542)). These sources do not establish how this pool’s entrants behave; that is an empirical modeling question.

## Define the actual objective

For candidate strategy `a`, let `Y` be all game outcomes and final scores, and let `O` be opponent picks. Define weekly score `S_w(a,Y)`, weekly payout `W_w(a,Y,O)`, season payout `V(a,Y,O)`, and total net cash:

`X(a) = sum_w W_w(a,Y,O) + V(a,Y,O) - fee - costs`.

The risk-neutral production objective is:

`EV_cash(a) = E[X(a)]`.

Estimate and report its decomposition into weekly EV, season EV, and costs. A points-maximizing policy can be inferior because points do not pay linearly: a one-point margin near first place can be worth much more than a one-point margin in the middle of the table.

If several tied leaders split a weekly purse, the correct weekly quantity is `7x * E[1/K_w]` conditional on being in the winning tie group, where `K_w` is the number of paid winners. If the score tiebreak deterministically selects one winner, `K_w=1` after the tiebreak. Never substitute `7x * P(our score is maximal)` without representing the tie rule.

The final-score tiebreak is an action, not a cosmetic field. Given the precise rule, simulate point totals first, then apply absolute (or otherwise specified) score error only in point-tie states. A score guess should be a calibrated forecast of the final game’s score; “being different” has no value unless the written rule rewards uniqueness. If multiple guesses remain tied, represent the specified secondary rule or payout split.

## Weekly versus season economics

The weekly objective is `E[W_w]`; the season objective is `E[V]`. They are coupled because this week’s points change cumulative rank and because a strategy can spend a high-probability team now, reducing future options. The combined objective should therefore simulate the full season, not add independently estimated weekly and season probabilities.

The nominal budget is a useful sanity check. If 18 weekly awards are each exactly `7x`, they total `126x`; 155 entry-fees total `155x`, leaving only `29x` before costs for season prizes. This is arithmetic conditional on the brief’s interpretation, not a claim about the rules. Confirm number of paid weeks, rollover, gross/net meaning, season prizes, refunds, and whether the weekly purse is funded separately before optimizing.

For an already-paid entry, the fee is sunk when choosing a pick; subtract it for ex-ante participation and for evaluating a new entry. For a second entry, optimize the joint portfolio payoff: correlated duplicate picks often add less useful diversification than their labels suggest.

## Test the “compromise entrant” assumption

Represent behavior as a mixture of explicit archetypes, rather than a single latent compromise parameter:

* weekly-accuracy: maximizes immediate expected points;
* season-preservation: values cumulative score and future team availability;
* weekly-leverage: trades some win probability for a chance to be uniquely first;
* heuristic/noisy: favorite, home-team, recency, or popularity-following rules;
* state-dependent: changes aggression with current season rank, deficit, or remaining field.

Estimate archetype weights conditional on week, available teams, market probability, and current standings. Use out-of-sample predictive likelihood or proper scoring rules—not the model’s eventual profit—to compare models. Bootstrap entrants and weeks to quantify how uncertain the mixture is. Test the null that a single accuracy/favorite model predicts as well as a weekly/season mixture; reject the compromise hypothesis unless the added complexity improves held-out prediction materially.

There is a strategic feedback problem: opponent picks are not exogenous if participants react to visible ownership or standings. Use at least three counterfactuals: (1) independent stationary opponents, (2) estimated mixture with uncertainty, and (3) adversarial/best-response opponents. A specialist’s claimed edge is credible only if it persists across plausible counterfactuals, or if the report clearly labels the result as conditional.

## Game-theoretic leverage

For a candidate pick vector `a`, simulate the probability of each payout state, including opponents’ scores and ties. The useful marginal quantity is:

`Delta(a,b) = E[X(a)] - E[X(b)]`,

not “how contrarian is `a`.” A contrarian pick is valuable when the outcome that makes it correct causes many opponent entries to lose or remain below our score. If opponents are already diversified, contrarianism mainly sacrifices accuracy. If opponents are highly concentrated, an upset creates tournament leverage—but it still must be weighted by its true probability.

Use a stateful policy: a large season lead may justify preserving rank; a large deficit may justify higher variance. This is a judgment to test, not a universal rule. Tournament evidence shows risk-taking can respond to relative performance and opponent behavior, but generic contest findings should not be treated as NFL-specific estimates ([Astebro et al.](https://doi.org/10.1016/j.jebo.2024.02.024)).

## Risk and estimation uncertainty

Report cash EV alongside `P(X > 0)`, `P(weekly prize)`, `P(season top-k)`, payout quantiles, and probability of zero payout. For a risk-sensitive user, evaluate:

`EU(a) = E[u(W0 + X(a))]`,

with a declared wealth baseline `W0` and sensitivity over concave CRRA or log utility. Also report a chance constraint such as maximize EV subject to `P(X < 0) <= alpha`, or `EV - lambda * CVaR_alpha(loss)`. These are preference choices, not objective truths.

More important here is ambiguity in probabilities. Draw win probabilities from a calibrated uncertainty distribution (market margin, model residual, and game dependence), then report the distribution of `EV_cash(a)` across parameter draws. A strategy that wins only under one point estimate is not robust. Preserve common shocks and game-outcome correlation; independent Bernoulli draws overstate certainty.

## Implementation and sensitivity plan

Implement a full-season Monte Carlo evaluator whose primitive output is the payout distribution. For each simulation: sample correlated game outcomes; generate opponent picks from the selected behavior model; score every entry; apply the exact tiebreak and tie split; update cumulative standings; and record weekly and season cash.

For every candidate policy, vary:

1. opponent archetype weights and behavioral responsiveness;
2. market/model win probabilities and calibration error;
3. game-outcome correlation;
4. tie handling and final-score tiebreak definition;
5. season prize schedule and interpretation of `7x`;
6. risk-aversion parameter and wealth baseline; and
7. number of entries and correlation among our own entries.

Use common random numbers when comparing policies, confidence intervals/bootstraps for Monte Carlo error, and held-out weeks or rolling-origin backtests. Compare at minimum: greedy highest-win-probability, season-planning, weekly-leverage, and combined-EV policies. Include a simple favorite/noisy-opponent baseline so complexity earns its keep.

## Go/no-go criteria

Go to production only if all of the following hold:

* exact payout, eligibility, score, tiebreak, and tie-split rules are documented;
* opponent behavior predicts held-out picks better than a simple favorite baseline;
* the proposed policy’s incremental cash EV is positive after all costs and remains positive across a reasonable uncertainty grid;
* the advantage is larger than Monte Carlo and backtest uncertainty, with no single week or assumption driving it;
* results are not catastrophically sensitive to plausible tie or prize interpretations; and
* the user accepts the stated risk/utility trade-off.

No-go (or report “conditional only”) if the edge disappears under calibrated probabilities, a simple opponent model, or plausible prize/tie rules; if the season prize schedule is unknown; or if the estimated edge is smaller than its confidence interval. The honest deliverable may then be a calibrated high-accuracy picker with transparent weekly/season EV diagnostics, not a claimed plus-EV exploit.

