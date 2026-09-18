# SLAP-MAPD Coupling

Simulation and RL controllers for the coupled storage-assignment (SLAP) /
multi-agent pickup-and-delivery (MAPD) system studied in the thesis: a
warehouse graph where a periodic storage rule `F` and a routing
controller `pi` (centralised, section-based, or decentralised-learned)
act on the same graph and the same observed traffic state.

**Thesis document (read-only, live compiled PDF via Overleaf):**
https://overleaf.trit.au.dk/read/gjzcpzsxbnpr#67ffc6

This wiki is a companion to the repo's own `README.md`/`docs/` — those
stay the source of truth for anything code-level; this is for the
higher-level picture and history.

## Status

`core/`, `instances/`, the `ExperimentConfig`/`RunMetrics` config models,
and `viz/` (matplotlib + pygame) are implemented and tested (47 unit
tests, three `examples/` scripts). `storage/`, `resolution/`,
`controllers/`, `environment/`, `models/`, `training/` are still
docstring-only stubs — they depend on method-level parameters the thesis
hasn't fixed yet.

## Module layout

- `core/` — graph, agents, tasks, storage state, experiment config
- `instances/` — parametric warehouse generator + instance validation
- `storage/` — storage rules (`F_fix`, `F_dem`, `F_cng`) behind a registry
- `resolution/` — the conflict-resolution operator
- `controllers/` — shared task assignment + swappable routing
  (centralised / section-based / decentralised) behind a registry
- `environment/` — the RLlib `MultiAgentEnv`, spaces/masking, reward
- `models/` — the GNN encoder and policy/value heads
- `training/` — PPO wiring, seeding, training regimes
- `evaluation/` — run metrics and the correctness/validation checks
- `viz/` — warehouse and occupancy plotting (matplotlib static plots,
  pygame interactive renderer)

## Where to look for what

- **Setup / dev environment**: `docs/GETTING_STARTED.md` in the repo
  (shared `~/.venvs/rl` virtualenv, editor setup).
- **Build order**: `docs/implementation_phases.md`.
- **Adding a new storage rule or controller**: `docs/storage_rule_integration.md`
  / `docs/controller_integration.md`.
- **The math this implements**: not in this repo — see the sibling
  `thesis-progress` repo's `temp/problem_formulation_fixed.tex` and
  `temp/method_implementation_skeleton.tex`. This repo implements that
  model; it doesn't restate it.
- **Bug history**: the repo's own `bugs.md` — real bugs found while
  actually running and verifying the code (not just written from a plan
  and assumed correct) — and the same write-ups as closed
  [GitHub issues](../../issues?q=is%3Aissue+is%3Aclosed). Not duplicated
  as a wiki page.

## CLI

Three verbs, matching the thesis's own experimental design rather than a
generic train/evaluate/checkpoint workflow (which only fits the
decentralised controller):

```bash
# Run one (storage rule, controller, load) configuration
slap-mapd simulate --storage-rule fixed --controller centralised --num-agents 10

# Train the decentralised controller only - the other two need no training
slap-mapd train --storage-rule fixed --num-iterations 500

# Run the full experimental grid and write one results table
slap-mapd sweep --config path/to/experiment_grid.yaml
```
