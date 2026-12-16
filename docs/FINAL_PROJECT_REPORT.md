# Final Project Report: AI Power Manager

**Status snapshot:** December 16, 2026  
**Project:** Smart House RL Agent / AI Power Manager

## Executive summary

AI Power Manager is a software prototype for reinforcement-learning-based
energy management in a simulated two-room home. A Proximal Policy Optimization
(PPO) agent proposes lighting and HVAC controls; the simulator applies those
controls and determines the resulting state, energy use, safety behavior, and
reward. Python services expose policy-demo and run data to a Next.js frontend,
which presents run metrics and recorded or paged playback.

The repository contains working simulator, training, evaluation, API, and
frontend components. Current local evaluation artifacts show PPO policies
outperforming the rule-based baseline on the recorded single-run comparison.
These results are preliminary: each comparison uses one seed and a single
100-hour trajectory, and the repository's existing scorecard conflicts with
the current MLflow artifacts. The configured PPO-004 run is not verified as
complete, so no final PPO-004 result is reported.

The project should be described as an integrated prototype in progress, not
as an accepted or production-ready MVP. Several requirements and evaluation
decisions remain open in the authoritative
[MVP requirements](../MVP_REQUIREMENTS.md).

## Problem and objectives

Household energy management must balance energy use and cost with occupant
comfort and safe indoor temperatures. The project explores whether a learned
controller can make these decisions in a reproducible simulated environment.
Its objectives are to:

- Model lighting, HVAC, occupancy, temperatures, tariffs, and energy use in a
  two-room home.
- Train PPO to request device-control actions without directly changing
  physical state or simulator outcomes.
- Evaluate frozen policies using logged trajectories and metrics.
- Expose policies, run records, and simulator playback through backend APIs
  and a web interface.

This is simulation software; the results do not establish savings in a
physical home.

## System design

| Component | Responsibility |
|---|---|
| [Simulator](../Backend/simulator/) | Owns house-state transitions, occupancy and thermal behavior, safety, energy measurements, and scalar reward. The minimum indoor-temperature safety limit is 15 °C. |
| [RL Agent](../Backend/RL_Agent/) | Adapts the environment for Gymnasium, maps observations, decodes PPO actions, trains models, and registers policy versions. |
| [Evaluation](../evaluation/) | Runs a frozen policy, records trajectories, computes scorecards, and logs evaluation records to MLflow. |
| [MVP API](../Backend/API/mvp_api.py) | Provides policy-demo, run, trajectory, and health endpoints. |
| [Legacy API](../Backend/API/api.py) | Provides the separate energy-data API and Random Forest energy-prediction feature; it is not the PPO policy service. |
| [Frontend](../house_frontend/) | Next.js interface for policy and run browsing, metrics, and 3D simulator playback. |

The intended control flow is: house state → observation → policy action →
decoded and validated device commands → simulator transition → next state,
reward, and recorded metrics. The frontend displays these results; it does not
implement house physics or make per-step policy decisions.

The repository has two separate API services: the legacy service defaults to
port 8137 and the MVP service to port 8138. The frontend can use mock data when
`BACKEND_URL` is unset, or proxy requests to the MVP API when configured.
Playback currently uses stateless paged HTTP requests, not a persistent
session with WebSocket or server-sent-event updates.

## Training and policy setup

The checked-in PPO configuration specifies:

- 1,000,000 total timesteps, five parallel environments, and seed 42.
- 1,024 rollout steps, a 168-step episode horizon, and 60-minute simulator
  steps.
- Checkpoints every 20,000 timesteps.
- A six-component `MultiDiscrete` action space for the two rooms' light,
  HVAC mode, and setpoint controls.

These are configured values, not proof that a run reached its target. The
local MLflow database currently contains two `ppo-training-004` runs with
status `RUNNING`; their highest recorded metric steps were 35,000 and 886,410
when inspected. The expected final artifact
`Backend/RL_Agent/reports/ppo_training_004.zip` was not present. Therefore,
PPO-004 training completion, release readiness, and performance are unverified.

The current model directory contains earlier PPO artifacts for versions
001–003. The policy registry already recognizes 004, but its final model file
is unavailable. The [RL implementation checklist](../Backend/RL_Agent/IMPLEMENTATION_CHECKLIST.md)
was last assessed on December 10 and still marks simulator/reward/contract
approval and integration work as pending. The later MLflow runs show activity
not reflected in that checklist; reconcile the checklist with the current
implementation before presenting training as formally approved or complete.

## Evaluation results

The following values were read from the saved trajectory and scorecard
artifacts for the current local MLflow evaluation runs. Each run used seed 42,
100 simulator steps at 60 minutes per step (100 simulated hours), and the
`working_weekday` scenario label. Values are from one trajectory per policy,
not averages across repeated trials.

| Policy | Energy (kWh) | Cost (CAD) | Discomfort (°C-hours) | Lighting waste (room-hours) | HVAC starts | Invalid actions | Total reward |
|---|---:|---:|---:|---:|---:|---:|---:|
| Rule-based baseline | 4.7565 | 0.9513 | 44.0254 | 13 | 56 | 0 | -31.5981 |
| PPO 001 | 1.7488 | 0.3498 | 16.4495 | 9 | 24 | 0 | -14.0297 |
| PPO 002 | 1.6402 | 0.3280 | 11.3269 | 9 | 12 | 0 | -10.8618 |
| PPO 003 | 1.8480 | 0.3696 | 9.3945 | 9 | 24 | 0 | -10.5081 |

In this sample, PPO 003 used 61.1% less energy and recorded 78.7% less
discomfort than the rule-based baseline. PPO 002 used the least energy and had
the fewest HVAC starts, while PPO 003 recorded the lowest discomfort and
highest (least negative) total reward. These observed trade-offs should not be
generalized beyond this single scenario and seed.

### Evaluation record discrepancy

The existing [evaluation scorecard](../evaluation/scorecard.md) does not match
the current local MLflow artifacts. It describes a December 13 evaluation at
15-minute intervals and cites run IDs that are absent from the current local
database. The saved trajectories inspected for this report contain 100
hourly steps, and their metrics differ from the scorecard's table. Treat the
table above as a verified local snapshot, not an approved final benchmark.
Reconcile and regenerate the official scorecard from the intended run
artifacts before using performance claims externally.

## Current validation

Validation commands were run on December 16, 2026:

| Area | Result |
|---|---|
| RL Agent tests | 170 passed, 4 failed. Two policy-registry tests still expect PPO 003 as the default after the registry moved to PPO 004; the callback test sets `_model` while the callback reads `model`; the smoke-training test expects 3,000 timesteps to be divisible by 1,024. |
| Simulator and evaluation tests | 50 passed. |
| MVP API tests | 34 passed. |
| Frontend lint | Failed on three existing `react-hooks/immutability` errors in `Sky.tsx` and `Walls.tsx`. |
| Frontend production build | Passed, including TypeScript checks and static page generation. |

The tests establish component-level behavior, not completion of every MVP
acceptance criterion or validation of a production deployment.

## Limitations and remaining work

1. **Evaluation protocol:** The available comparisons use one seed, one
   scenario label, and 100 hourly steps. Approve a final horizon, matched
   conditions, baseline, scoring protocol, and held-out seeds before making
   formal performance claims.
2. **PPO-004 release:** Resolve the two concurrent `RUNNING` records, identify
   the intended run, confirm it finishes at the configured budget, and verify
   the final model and its matching preprocessing metadata before registering
   or evaluating it.
3. **Contract and training approval:** Resolve the open public state/command
   semantics, simulator boundary, occupancy/profile ownership, and reward and
   evaluation approvals documented in [MVP_REQUIREMENTS.md](../MVP_REQUIREMENTS.md).
4. **Backend and frontend session behavior:** Current playback is a stateless
   paged replay. The MVP target describes session-level controls and backend
   orchestration with updates; confirm whether the current behavior is an
   accepted interim scope or implement the remaining session contract.
5. **Run artifacts and scorecards:** Reconcile the current local MLflow
   database, saved trajectories, and committed scorecard. Ensure final run
   records identify code/config versions and retain the artifacts needed for
   repeatable replay.
6. **Validation:** Fix or update the four failing RL tests and three frontend
   lint errors, then rerun the documented suites and capture the results.

## Conclusion

The project has an end-to-end software foundation: a simulator, PPO policy
pipeline, evaluation tooling, backend APIs, and frontend playback. Current
saved results are promising within a narrow controlled experiment, but the
evaluation record discrepancy, incomplete PPO-004 run, failing checks, and
open MVP decisions prevent a defensible claim of final policy performance or
MVP acceptance. The next milestone is to reconcile the evidence, finalize the
approved evaluation protocol, and verify a frozen policy against it.
