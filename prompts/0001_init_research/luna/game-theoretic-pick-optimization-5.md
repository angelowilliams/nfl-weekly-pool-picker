# Game-Theoretic Pick Optimization

## Executive recommendation

The MVP should optimize expected contest payout, not forecast accuracy or raw pick uniqueness. Represent a weekly entry as a binary vector (x\in\{0,1\}^{n}) (14--16 games), and evaluate each candidate against Monte Carlo worlds containing game results, opponent entries, and any tie-break value. For each world, apply the published score, rank, tie-sharing, and tiebreak rules exactly. Estimate mean payout and uncertainty, then choose the candidate with the highest risk-adjusted decision criterion subject to a minimum simulation precision.

For 14--16 binary picks, exhaustive enumeration (16,384--65,536 vectors) is feasible as a *candidate* layer. A practical MVP is: (1) generate all vectors or the top few thousand by forecast likelihood; (2) use common random numbers (the same simulated worlds for every candidate); (3) screen cheaply, retain the top 50--200; and (4) allocate additional simulations to the survivors using paired differences. This keeps the implementation auditable and leaves clear extension points for opponent modeling, adaptive search, and robust optimization.

## Correct objective: expected prize with game interaction

Let (S) be a simulated world. It contains the binary game outcomes, any score/tiebreak random variables, and opponent entries (Y_1,\ldots,Y_m). Let (C(x,S)) be the number of correct picks (or the contest's actual score). Define rank (R_x(S)), tie-group size (K_x(S)), and payout schedule (w_r), where a tied rank receives the corresponding prize split according to the rules. A generic payoff is

\[
  U(x,S)=\sum_r \frac{w_r}{K_x(S)}\,1\{R_x(S)=r\};\qquad
  V(x)=E_S[U(x,S)].
\]

If the contest uses a tiebreaker, include it in (S) and rank tied entries by the exact tiebreak procedure. If a tiebreak is a closest-distance rule, calculate the distance for every tied entry before allocating the prize; do not assume ties have probability zero. If entries can tie on the tiebreak too, retain the resulting (K_x). Include entry fees separately when reporting net EV: (V(x)-\text{fee}). For a finite prize pool, this payoff definition automatically captures the key strategic tradeoff: a popular pick can increase the chance of a high score while reducing the conditional share, whereas a contrarian pick can increase share conditional on being right but may reduce the chance of reaching the payout ranks.

Opponent behavior is part of the game model. At minimum, assign each opponent pick a distribution (q_{jg}=P(Y_{j,g}=1)), calibrated from observed popularity or a transparent prior, and sample correlated entries if the pool has common information or copying. Run sensitivity scenarios (e.g., popularity concentration, independent versus correlated opponents, and optimistic/pessimistic forecast probabilities). A result that changes under plausible opponent models should be labeled model-sensitive rather than presented as a precise optimum.

## Candidate generation for 14--16 games

* **Exhaustive (MVP default):** enumerate every binary vector, deduplicate, and evaluate in chunks. At 65,536 candidates this is small enough for a vectorized payoff engine; it also avoids optimizer seed dependence and is straightforward to audit.
* **Probability screen:** retain vectors in a likelihood band around the forecast mode, or require a minimum product of selected game probabilities. This is a compute shortcut only; report the excluded mass and periodically compare against full enumeration.
* **Structured search:** start from the maximum-likelihood vector, then flip one or two games, retain the best beam, and continue to larger Hamming radii. Use this only when the simulator makes exhaustive evaluation expensive.
* **Branch-and-bound / surrogate bounds:** use an optimistic upper bound on attainable score and payout to prune partial vectors. Bounds must be conservative; an inaccurate bound can silently delete the true optimum.
* **Portfolio output:** if multiple entries are allowed, maximize expected total payout with a concentration/overlap constraint, or optimize the portfolio's probability of at least one payout. Do not independently select entries and assume their outcomes are independent.

## Simulation design and variance reduction

For replication (b=1,\ldots,B), draw one world (S_b), then score *all* candidates against that same world. This common-random-number (CRN) design makes candidate differences strongly paired and often reduces ranking noise. Glasserman and Yao provide conditions, synchronization cautions, and guarantees for CRN in simulation ([Management Science, 1992](https://doi.org/10.1287/mnsc.38.6.884)); the same random-number stream must be consumed in a deterministic order so adding a candidate does not alter existing worlds.

Use independent batches/seeds for final confirmation. Within a batch, retain per-world payoff (and payoff differences versus a baseline), not just means. Report (\hat V=\frac1B\sum_bU_b), standard error, and percentile or bootstrap intervals. Other useful variance controls are stratification by the number of favorite outcomes, antithetic outcome draws when the model supports them, and a control variate based on candidate correct-pick count. Validate that each technique reduces variance rather than assuming it does.

## Allocation, stopping, and uncertainty-aware choice

Use a small pilot (for example, 1--5k worlds) to screen, then spend most budget on candidates near the current leader. With CRN, estimate paired differences (D_b(x)=U_b(x)-U_b(x_0)); select using the confidence interval for (E[D(x)]), not two unrelated intervals. A simple stopping rule is to stop when the leader's lower confidence bound exceeds every rival's upper bound by a practical margin (\delta), or when all remaining candidates are within (\delta) and the decision is economically indistinguishable. Enforce a hard maximum budget and a minimum number of independent batches.

For many candidates, repeated peeking and selecting the largest noisy estimate creates winner's curse. Use a ranking-and-selection procedure, holdout confirmation worlds, or a Bayesian posterior probability that each candidate is best. Simulation-optimization surveys describe ranking/selection and multiple-comparison procedures and their probability-of-correct-selection tradeoffs ([Swisher, Jacobson, and Yücesan, ACM TOMACS, 2003](https://doi.org/10.1145/858481.858484)). Sequential elimination with simultaneous guarantees is described by Hsu and Edwards ([JASA, 1983](https://doi.org/10.1080/01621459.1983.10477046)). A Bayesian CRN-aware allocation approach is discussed by Frazier, Powell, and Dayanik ([arXiv preprint, 2014](https://arxiv.org/abs/1410.6782)).

When payouts are heavy-tailed, mean-EV intervals can be wide. Add a downside statistic (e.g., lower 10th-percentile payout or probability of any payout) and expose a user-selectable policy: pure EV, EV subject to a downside constraint, or posterior-best probability. Avoid silently replacing EV with a risk proxy.

## Baselines and evaluation

Every run should compare at least:

1. forecast mode / highest-probability picks;
2. public-popularity-aware contrarian baseline (small leverage adjustment);
3. random legal entry;
4. optimizer selected on pilot worlds, evaluated on independent holdout worlds.

Measure mean net payout, payout probability, expected rank, tie frequency, and calibration of the world generator. Compare paired differences under identical holdout worlds and repeat across weekly seeds or historical weeks. A raw uniqueness score is only a diagnostic. It is not payout EV: uniqueness can be valuable only insofar as it changes conditional prize share, and an implausible pick can destroy the probability of reaching a winning rank.

## Auditability and explainability requirements

Persist an immutable run record: model/data version, contest rules and prize schedule, timestamp, RNG algorithm and seeds, candidate-generation method, opponent-distribution assumptions, simulation count/batches, stopping rule, and software version. Store candidate bit vectors, forecast probabilities, estimated EV/standard error/interval, baseline deltas, and holdout results. For the selected entry, show per-game marginal probabilities, estimated probability of each score/rank band, expected tie-group size, and a counterfactual table for single-game flips. Include a deterministic replay mode that regenerates a named batch and verifies hashes. Log rejected/pruned candidates and the reason; otherwise an exhaustive-looking optimizer may hide a heuristic screen.

## Prioritized roadmap (EV impact versus engineering complexity)

| Priority | Capability | Expected EV impact | Complexity |
|---|---|---:|---:|
| P0 | Exact rule-aware payoff, opponent model, CRN Monte Carlo, baselines, holdout, audit log | Very high | Medium |
| P1 | Full enumeration plus pilot/final adaptive allocation and paired confidence intervals | High | Low--medium |
| P1 | Sensitivity analysis over opponent concentration and forecast uncertainty | High | Medium |
| P2 | Beam/local search for larger game counts; conservative bounds | Medium | Medium |
| P2 | Bayesian/R&S allocation and posterior probability of best | Medium | High |
| P3 | Correlated opponent/entry model learned from historical pool data | Potentially high | High |
| P3 | Multi-entry portfolio optimization and dependence-aware risk objective | High for multi-entry users | High |
| P4 | Metamodels, importance sampling, antithetic/stratified worlds | Variable; useful at scale | High |

The MVP's acceptance test is not “the optimizer found a unique-looking card.” It is that, under frozen rules and independently regenerated worlds, the selected candidate beats the forecast-mode baseline in estimated net payout with uncertainty reported, and that a replay reproduces the result. 

