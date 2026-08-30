# Opponent pick-behavior modeling (behavioral/game-theory angle)

## Executive view

An entrant is not simply drawing an independent Bernoulli pick with probability equal to a team’s win probability. The entrant chooses a complete weekly vector after considering (i) the probability of being correct, (ii) how many opponents will share that correct answer, (iii) the season and weekly prize objectives, (iv) current rank and beliefs about other entrants, and (v) effort, information, and salient loyalties. Thus the relevant object is a conditional distribution over *pick sheets*, with dependence across games and entrants.

The practical implication is to begin with a calibrated, interpretable discrete-choice model and a correlated latent-variable simulator. Only after out-of-sample tests establish signal should the project add dynamic strategic state, social information, or a full equilibrium model.

## What entrants may optimize

For game (g), let (p_g) be the market-calibrated probability that the entrant’s selected team wins and (q_g) the entrant’s forecast of the fraction of rivals selecting that team. A useful reduced-form utility is

\[
U_{ig}(a)=\beta_i\log p_g(a)+\gamma_i\,\text{uniqueness}_g(a)+\eta_i\,\text{loyalty}_{ig}(a)+\xi_{ig}(a),
\]

where uniqueness can be approximated by (-\log(q_g(a)+\epsilon)). This is not a claim that players calculate logarithms; it is a convenient random-utility representation of the tradeoff between reliability and differentiation. In a weekly winner-take-most contest, a low-probability pick can have positive value because it wins more often *conditional on being one of few entrants who chose it*. In the season contest, however, preserving expected points and avoiding a catastrophic week may dominate.

The objective should be modeled as a mixture of utilities rather than a single “risk preference”: season rank, weekly prize, probability of any payout, expected rank, and regret/reputation can carry separate weights. Contest theory and experiments predict strategic risk-taking in dynamic winner-take-all settings: leaders tend to choose safer actions and followers riskier actions ([Strategic risk-taking in dynamic contests](https://doi.org/10.1016/j.jebo.2022.03.011)). A sports-pool analysis makes the same strategic point operationally: optimal picks depend on field size and the distribution of other picks, not win probabilities alone ([Optimal Strategies for Sports Betting Pools](https://www.stat.berkeley.edu/~aldous/157/Papers/clair.pdf)).

## Behavioral mechanisms to represent

### Standings and prize horizon

Condition choices on current cumulative score, rank percentile, distance to the nearest payout threshold, gap to the leader, weeks remaining, and the size of the weekly prize. A leader has little reason to accept variance when a broadly shared favorite preserves the lead; a trailing entrant may need a differentiated outcome to catch up. The effect should be nonlinear: being one point from a payout cutoff differs from being far outside it, and the final week differs from an ordinary week.

Use a dynamic latent “risk posture” (r_{it}), updated from standings and recent outcomes, rather than forcing a single static coefficient. Include separate transition effects for winning/losing the prior week (hot-hand and gambler’s-fallacy narratives are competing hypotheses). Do not assume that risk-taking is intrinsic risk tolerance: the dynamic contest evidence explicitly finds strategic risk-taking disconnected from standard risk preferences ([Strategic risk-taking in dynamic contests](https://doi.org/10.1016/j.jebo.2022.03.011)).

### Public pick percentages, copying, and coordination

If current pick percentages are visible before submission, they are both information and a strategic target. Entrants may:

* copy the apparent consensus because it is a focal point, a low-effort heuristic, or reputationally safe;
* treat consensus as noisy information and update toward it, especially when uncertain;
* deliberately anti-herd to obtain a unique weekly result; or
* coordinate informally (family, workplace groups, shared advice), generating clusters that are correlated for reasons invisible in the pick file.

These mechanisms are observationally different only when submission order, timestamps, and the information each entrant saw are recorded. Experimental forecasting work finds that contradictory accuracy and coordination incentives can make subjects forecast consensus rather than truth ([Strategic coordination in forecasting](https://doi.org/10.1016/j.frl.2015.02.001)). Other research finds both herding and anti-herding, so impose neither as a prior certainty: tests should estimate the sign and magnitude by context ([Who herds?](https://doi.org/10.1016/j.jfineco.2005.07.006)).

Model social influence with a lagged, information-set-specific consensus (C_{g,t}), not the final full-sample percentage (which leaks future choices). A simple term is (\rho_i C_{g,t}), with ρ allowed to vary by entrant skill, experience, and time-to-deadline. For endogenous consensus, use leave-one-out percentages and submission-order variation; if everyone submits simultaneously, causal copying is not identified from similarity alone.

### Probability biases and salient narratives

Market probabilities are a benchmark, not necessarily entrant beliefs. Possible covariates include favorite/underdog status, home team, prime-time or rivalry status, media salience, recent upset, injuries, and team identity. Probability weighting may overemphasize small chances; the favorite–longshot literature documents systematic distortion and distinguishes risk preference from probability misperception ([Explaining the Favorite–Long Shot Bias](https://doi.org/10.1086/655844), [review of the bias](https://doi.org/10.3390/risks9010022)). In a pool, “loyalty” can be an entrant random effect for selecting a team, while “narrative” is a game-week covariate. Shrink loyalty heavily: one season supplies little evidence about persistent fandom versus a matchup-specific reason.

### Deadline effects and effort

As kickoff approaches, news arrives, the visible consensus may move, and the cost of research falls or rises. Separate calendar time from information arrival and model the probability of a last-minute revision. A deadline indicator alone can falsely attribute injury/news effects to psychology. Compare early and late submissions on games whose market line moved versus games whose line did not; a residual late contrarian shift is evidence for strategic differentiation, while convergence after line movement is consistent with information updating.

## Identifiability and observability

Historical picks reveal choices and realized outcomes, but not private beliefs, the consensus visible at decision time, communications, intended objective, or whether an entrant copied another entrant. The classic “reflection problem” shows why contemporaneous peer choices cannot by themselves identify peer influence versus common shocks or selection ([Manski, *Identification of Endogenous Social Effects*](https://doi.org/10.2307/2298117)). In this application, all entrants also face the same games and market information, creating strong correlated effects.

Minimum useful fields are entrant ID, week, submission timestamp, complete pick vector, score/rank immediately before submission, and the market snapshot available at that time. Highly valuable additions are revision history, visible pick percentages, entry group/relationship, and stated weekly-versus-season objective. Without these, report behavior as predictive association, not causal copying.

Identifiability is especially weak for:

* **Skill versus confidence:** a favorite picker may be better calibrated or simply more conservative.
* **Uniqueness preference versus private information:** an upset pick can reflect a real injury signal or desire to differentiate.
* **Loyalty versus team fundamentals:** team identity correlates with location, media coverage, and market prices.
* **Herding versus common information:** everyone can independently observe the same line, injury, or TV narrative.
* **Copying versus coordination:** near-identical sheets may arise from shared advice, a common spreadsheet, or the same optimization heuristic.

Use preregistered exclusion rules and sensitivity bounds. At minimum, compare models with and without social variables, evaluate leave-one-season/week-out, and avoid claiming a causal social coefficient from one pool season.

## Recommended models, from simple to complex

1. **Baseline independent model.** For entrant (i), fit a logistic choice using market log-odds, home/away, favorite indicator, and game/order effects. Add entrant random intercepts and team random effects. Calibrate probabilities; this is the falsifiable benchmark.

2. **Random-utility uniqueness model.** Add a latent expected popularity (q_g) (historical popularity, or contemporaneous leave-one-out percentage) and estimate a market-versus-uniqueness coefficient. Use a multinomial/logit choice between the two teams, with a week-level random shock.

3. **Hierarchical archetype model.** Let entrant coefficients (market sensitivity, contrarianism, loyalty, late revision, and standings response) come from a small mixture of distributions. Prefer partial pooling over hard clustering; clusters should be predictive and stable in held-out weeks, not merely descriptive.

4. **Correlated entrant simulator.** Draw a week/game latent shock (Z_g) (shared news/narrative), entrant latent skill/style (\theta_i), and optional group shock (H_c). Generate choices with a logistic mixed model, e.g. 
   (P(Y_{ig}=1)=\operatorname{logit}^{-1}(X_{ig}\beta+\theta_i+\lambda_g Z_g+\kappa_cH_c)). A beta-binomial or logistic-normal layer for popularity can reproduce overdispersion and tail concentration. Sample the latent shocks jointly, then sample all entrants’ sheets conditional on them; do not simulate each pick independently.

5. **Dynamic state-space / agent-based model.** Update each entrant’s risk posture and belief about popularity after observed submissions, scores, and rank. Use this only with timestamps and repeated seasons; otherwise it is weakly identified and likely to overfit.

6. **Game-theoretic equilibrium benchmark.** Solve a simplified simultaneous contest with known (p_g), field size, prize schedule, and risk-neutral or CRRA players. Compare observed choices with equilibrium comparative statics (larger field or more top-heavy prize should increase differentiation). Treat equilibrium as a benchmark for counterfactuals, not as a claim that entrants are fully rational.

For the pool’s EV calculation, simulate opponent sheets and game outcomes jointly, score every simulated contest including weekly and season prizes and the tiebreaker, and optimize against the distribution of outcomes. Report EV, payout probability, and downside—not only expected points. Use posterior/predictive draws so model uncertainty itself affects the recommended pick.

## Empirical falsification tests

Predefine tests that could disconfirm the behavioral story:

1. **Independent-choice test:** after controlling for market probability, game and week effects, does residual within-week pick covariance exceed what independent Bernoulli draws imply? Compare observed pairwise covariance and popularity variance to posterior-predictive simulations.

2. **Uniqueness test:** does the upset/contrarian rate increase when the entrant is far behind, near a payout cutoff, or in the final weeks? A null or opposite effect weakens the standings-risk mechanism.

3. **Leader/follower test:** conditional on equal market probabilities and pre-week rank, do leaders choose more popular favorites and trailers less popular picks? This is the direct contest-theory comparative static.

4. **Popularity response test:** with timestamped visibility, does a later entrant move toward the prior leave-one-out consensus? Test both herding and anti-herding, and interact with uncertainty and entrant experience. Randomly ordered or hidden-consensus weeks, if available, are much stronger than regression controls.

5. **Line/news separation test:** compare late revisions following market moves with late revisions absent market moves. If behavior follows the line only, social-copying claims should be reduced.

6. **Loyalty test:** estimate repeat team effects after controlling for market probability, home status, rivalry, and media salience. Out-of-sample persistence across seasons is required before calling the effect fandom.

7. **Copy/coordination test:** near-duplicate complete sheets should occur more often within known social groups and submission windows than across groups. A permutation test preserving game-level popularity can distinguish genuine sheet-level dependence from common favorites.

8. **Calibration test:** bucket predicted entrant probabilities by market edge, consensus, rank state, and deadline. If the model’s claimed contrarian segment is not calibrated or does not improve held-out log score/Brier score, do not use it for EV optimization.

9. **Placebo test:** standings variables from a future week, shuffled entrant IDs, or a randomly assigned “consensus” should have no predictive power. Significant placebo effects indicate leakage, shared week shocks, or overfitting.

10. **Ablation and decision test:** compare the actual recommended pick strategy under independent, correlated, and behavior models. If picks and payout distributions barely change, the complex behavior model is not decision-useful even if statistically interesting.

## Bottom line

Treat opponent behavior as uncertain, correlated, and state-dependent. Build the independent calibrated baseline first; then add uniqueness and standings in a hierarchical random-utility model; then add latent shared shocks and group dependence. Preserve uncertainty in all Monte Carlo layers. The strongest evidence for exploitable behavior is not an attractive in-sample coefficient—it is a stable, out-of-sample improvement in the distribution of contest payouts, surviving leakage controls and placebo tests.
