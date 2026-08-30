# Robustness, Operations, and Project Health

## Executive position

Treat this as a once-a-week decision system with a short, auditable production run—not as an always-on trading platform. The objective is a valid, timely pick card and a defensible estimate of incremental expected value (EV). Operational errors (wrong week, stale line, duplicate team, missed deadline) can erase more EV than a sophisticated model can create. Begin with small, deterministic Python modules and a manual approval gate; add infrastructure only after repeated weeks demonstrate that it buys measurable reliability.

This recommendation follows Google’s production-ML guidance: establish the pipeline and a simple baseline first, test infrastructure independently, check freshness, detect silent failures, and monitor code/model/data versions ([Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml/), [production monitoring](https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring)).

## Phased architecture

### Phase 0 — contract and baseline (one-time)

Write a short decision contract before modeling: scoring rules, pool deadline/time zone, eligible games, tiebreak rule, what “EV” means (weekly prize, season utility, or a declared mixture), and the allowed information cutoff. Version this contract. Keep secrets and paid feeds out of the repository.

Use a modest layout:

```text
src/pool_picker/
  schemas.py       # game, line, participant, pick-card records
  ingest.py        # adapters; no modeling
  normalize.py     # names, IDs, timestamps, market signs
  validate.py      # invariants and freshness checks
  features.py      # frozen, cutoff-aware feature construction
  baseline.py      # market favorite and simple alternatives
  simulate.py      # seeded Monte Carlo; explicit utility
  card.py          # ranked recommendation plus reason codes
  report.py        # human-readable and machine-readable artifacts
scripts/           # thin CLI wrappers; no hidden state
tests/fixtures/    # tiny synthetic cases, not mutable production data
config/            # versioned non-secret YAML/TOML
artifacts/         # per-run outputs, hashes, manifests (usually ignored by git)
```

Inputs are append-only snapshots (raw response, retrieval timestamp, source, URL/query, and SHA-256), never overwritten. Normalize into a canonical table with stable game IDs and UTC timestamps, while retaining the raw source. A run manifest records git commit, Python/dependency lock hash, config hash, input hashes, random seed, cutoff, and output hash. Python’s standard `venv` provides an isolated interpreter and packages ([Python documentation](https://docs.python.org/3/library/venv.html)); pin versions in a lock/requirements file.

Use a market-favorite baseline and a deterministic “all favorites” card before clusters or simulation. This makes failures obvious and supplies an honest comparator for claimed EV. If a model cannot beat the baseline out of sample with uncertainty reported, do not deploy it.

### Phase 1 — reproducible backtest

Build a replay command that accepts only dated snapshots and a config revision. Enforce temporal integrity: each feature/line must have been available at the declared cutoff; never use closing lines or later injury information in an earlier simulation. Seed every stochastic component and save the seed. Evaluate calibration (Brier/log loss), pick accuracy, rank/utility, tie-break performance, and uncertainty—not only average points. Use season/week-blocked validation and a naive baseline; avoid tuning repeatedly on the same held-out weeks.

Tests should cover schema and invariants (one game has two distinct teams; each eligible game appears exactly once; no duplicate participant), odds conversion and vig handling, timezone/deadline conversion, missingness, deterministic seed behavior, and “future data rejected.” A tiny synthetic fixture can test every edge case without exposing or modifying real pool data.

### Phase 2 — weekly production run

At the configured information cutoff, ingestion produces immutable source snapshots; validation either passes or blocks publication. Feature/model code reads snapshots, never live endpoints. The run emits JSON/CSV pick card, a concise HTML/Markdown report, simulation summary, validation report, and manifest. Publish a versioned artifact directory or immutable release; GitHub documents that immutable releases lock tags/assets and produce attestations ([immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)).

Keep the final recommendation a policy layer over probabilities: constraints, diversification/risk preference, and pool-specific utility should be explicit and reviewable. The policy must not silently change because a feed changes format.

### Phase 3 — measured upgrades

Only after several clean runs, add player archetype modeling or richer features behind a feature flag. Require champion/challenger comparison against the baseline with a predeclared acceptance rule (for example, improvement in blocked-week utility with a confidence interval and no material calibration regression). An MLflow-like registry or cloud scheduler is optional; a dated folder, manifest, and Git tag are sufficient at this scale. NIST’s SSDF recommendation to collect provenance for release components is a useful integrity standard even for a small script project ([NIST SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)).

## Weekly operating procedure

1. **Open the run.** Copy the week/config into a new run ID. Confirm the pool deadline and time zone from the contract. Record the official schedule and any changes; NFL dates and times are explicitly subject to change ([NFL important dates](https://operations.nfl.com/calendar-events/nfl-important-dates)), and flex scheduling can move games ([NFL schedule operations](https://operations.nfl.com/calendar-events/nfl-schedule/making-the-schedule)).
2. **Acquire redundant lines.** Pull at least two independent, timestamped market sources (or one primary feed plus an archived snapshot). Store raw responses. Normalize home/away, event ID, kickoff, moneyline sign, book/source, and retrieval time. Do not average incompatible markets blindly: retain source-level values and document consensus/selection rule.
3. **Acquire context.** Capture official schedule/injury information and the permitted cutoff. Record “known/unknown” rather than filling missing information with a guess. NFL’s official injury page is a useful authoritative cross-check ([NFL injuries](https://www.nfl.com/injuries/)).
4. **Run preflight.** Fail closed if any game is missing, duplicated, postponed/rescheduled, has an impossible kickoff, stale line, unmatched team, invalid odds, or source disagreement above a configured threshold. Confirm every game’s cutoff precedes kickoff and the pool deadline leaves a human review buffer (e.g., 30 minutes).
5. **Run baseline and candidate.** Execute deterministic validation, baseline, candidate simulations, and report generation. Check that expected number of games/picks equals the schedule and that outputs are reproducible from the manifest.
6. **Review and approve.** A human compares the card with the schedule and raw source snapshots, reviews largest probability/EV sensitivities, missing data, and model-vs-baseline deltas. Approval records reviewer, timestamp, run ID, and exact artifact hash. No automatic submission or overwrite.
7. **Submit and archive.** Submit the approved card manually. Save confirmation/screenshot or receipt, submitted timestamp, and the exact card. If any deadline or feed check fails, use the fallback card (below) and record why.
8. **After games.** Import final results only after the week closes, score the card and tiebreak, and append outcomes to an evaluation log. Do not revise the historical recommendation artifact.

### Preflight checklist (publication blocker)

`contract_revision`; `week/season`; deadline and local/UTC conversion; schedule hash; one canonical record per game; both teams valid and unique; game not postponed; line timestamps and source IDs; at least two sources or documented exception; freshness age; no future information; model/config/data hashes; seed; baseline present; output count; no NaN/infinite probabilities; probabilities in [0,1]; simulation convergence/uncertainty; fallback card generated; reviewer approval.

## Redundancy and fallback policy

Line-source redundancy is for detecting stale/wrong events as much as for improving price. Prefer sources with stable IDs and documented timestamps. Keep a source adapter contract and a parser fixture; if one source disappears, disable that adapter rather than silently substituting fields. Alert on disagreement, not merely on availability. For a source conflict, show both values to the reviewer and use a conservative, preconfigured rule (e.g., median implied probability after explicit vig treatment).

The fallback “market card” is generated before candidate modeling: choose the valid, timestamped favorite for every game from the trusted source consensus. If no valid current line exists, use the last verified snapshot only if it is within the configured age and no schedule/injury event invalidates it; otherwise mark the game for manual choice. Never invent a line. A missing or blocked game should trigger human escalation, not a silent favorite.

## Monitoring and project health

Log per run: source freshness and success, field/schema error counts, schedule reconciliation, line disagreement, missingness, probability distribution, baseline/candidate deltas, simulation effective sample/convergence, runtime, artifact hashes, approval latency, submission status, and post-week score. Track outcome metrics by code/model/data version: accuracy and points, log loss/Brier, calibration, favorite-card lift, utility/EV confidence interval, and tiebreak error. Google specifically recommends schemas, feature tests, model age/freshness, and versioned performance monitoring ([monitoring pipelines](https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring)).

Use simple thresholds with actionable alerts: any preflight failure blocks publication; source age beyond cutoff buffer pages the owner; missing games or changed event IDs require reconciliation; model probability outside bounds is fatal; large baseline divergence requires review; repeated approval/submission lateness triggers schedule changes. A small CSV/JSON run log plus email/calendar reminder is adequate initially. OpenTelemetry’s signal model (metrics, logs, traces) is a useful vocabulary if the system grows ([OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)), but do not pay for a telemetry stack before it solves an observed problem.

## Postmortems and retirement

Within 48 hours of a material incident (wrong card, stale source, missed deadline, unexplained score anomaly), write a blameless one-page postmortem: impact in points/estimated EV, timeline, detection gap, root cause, contributing assumptions, exact run/artifact IDs, immediate containment, one owner and due date per corrective action. Add a regression fixture for every preventable failure. Distinguish operational loss from model variance; do not “fix” a model based on one unlucky week.

Retire a feature/model/source when it is no longer supported, repeatedly violates freshness/schema, increases complexity without measurable out-of-sample or operational benefit, or cannot be explained/replayed. Freeze and archive the last artifact, update the contract and manifest, and keep the baseline available. Retire the whole project if the pool rules/deadline change, data access becomes non-permitted, sustained incremental EV is indistinguishable from zero after costs and uncertainty, or operational burden exceeds the prize opportunity. A dormant project should retain only the replayable archive, documentation, and a clear owner.

## Cost, complexity, and EV risks

| Choice | Cost/complexity | Reliability and EV implication |
|---|---:|---|
| Local Python + `venv`, CSV/JSON snapshots, pytest, cron/reminder | Low | Best starting point; human is the final integration test; risk is missed manual steps. |
| Git tags/immutable releases + hash manifests | Low | Strong replay/provenance; modest process overhead. |
| Two paid line feeds and an injury/schedule cross-check | Medium recurring | Reduces stale/wrong-card tail risk; fees can exceed plausible weekly EV. |
| Cloud object store, scheduler, dashboards, registry | Medium/high | Helps multi-user/always-on operation; introduces credentials, outages, and maintenance that can reduce net EV. |
| Archetypes + large Monte Carlo/complex optimizer | High | May capture behavior, but overfit, simulation noise, data leakage, and false precision can lower actual EV. |

The economic guardrail is net EV: estimated prize utility minus feed/software/time costs and the expected loss from operational failure. Report uncertainty and sensitivity to market probability, player-behavior assumptions, and pool participation. A robust favorite fallback with a 10-minute review is often worth more than a fragile model that arrives after lock. Keep the system boring until evidence—not enthusiasm—justifies complexity.

