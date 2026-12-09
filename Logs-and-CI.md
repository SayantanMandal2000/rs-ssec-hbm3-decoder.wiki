# Logs and CI

## Local logs
Every `make` task runs through `scripts/logrun.sh`: output appears live in the terminal and
is saved. One `make` command = one run folder.
```
logs/
├── latest -> 20261209-091502/
└── 20261209-091502/
    ├── index.tsv            task, PASS/FAIL, exit code, seconds, log file
    ├── sim.log              everything the task printed (header: command, branch, commit,
    │                        start time; footer: exit code, duration)
    ├── sim/build/sim/iverilog/*.log     tool logs the task wrote (one per testbench)
    ├── equiv.log  equiv/build/equiv/<check>.{abc,sat}.log
    └── ...
```
```bash
make logs                                  # task table of the newest run
less logs/latest/formal.log                # one task (q quits, /ERROR searches)
grep -rn "FAIL\|ERROR" logs/latest/*.log   # every failure line
```
`logs/` and `build/` are git-ignored: logs are never committed.

## CI workflows
| Workflow | Runs on | Jobs |
|---|---|---|
| **CI** | push to `main`, every PR | Model (Python 3.10, 3.12), Ruff, Experiments (smoke), RTL regression (Icarus), cocotb |
| **Open-source EDA** | push to `main`, every PR, weekly | Elaboration (slang), Verilator lint, Verible, Simulation ×2, Code coverage, Yosys synthesis, Equivalence ×5, Formal ×5 |
| **Release** | tag `v*` | tests, wheel, IP bundle attached to the GitHub Release |

CI jobs call the same `make` targets as a local run, so the job log shows the same output.
EDA jobs are advisory until the repository variable `EDA_BLOCKING=true` is set.

## Finding CI output
1. **Actions** tab → pick the workflow → the run (filter by branch).
2. Click a job → expand a step for its full log (search box top right).
3. Run **Summary** page: result tables (synthesis, equivalence, formal, coverage) and a
   PASS/FAIL line per task.
4. Bottom of the Summary: **Artifacts**

| Artifact | Contents |
|---|---|
| `logs-<job>` | the job's `logs/ci/` folder, same layout as locally |
| `sim-*`, `lint-verilator` | per-testbench / per-configuration tool logs, FST waves |
| `synth-yosys` | `summary.md`, stats, logic depth, `yosys.log` |
| `equiv-<check>` | per-engine logs, generated scripts, the AIG |
| `formal-<task>` | `sby` logs, counterexample traces (`*.vcd`, open in GTKWave) |
| `coverage-report` | `summary.md`, `coverage.info`, HTML report, annotated sources |
| `cocotb-results` | `results_*.xml` |

Artifacts are kept 90 days. **Re-run jobs → Re-run failed jobs** reruns without a push.
