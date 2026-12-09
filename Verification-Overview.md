# Verification Overview

The **Python model** (`model/rs_ssec/`) is the golden reference. Every other layer checks
the RTL or the theory against it, with a different tool, so one tool's blind spot is
covered by another. Full plan and status: [docs/verification.md](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/verification.md).

| Layer | What | Tool | `make` | Establishes |
|---|---|---|---|---|
| L0 | Proofs | paper | – | location, detection guarantee, recovery, exact miscorrection rate (`docs/theory.md`) |
| L1 | Model unit tests | pytest | `test`, `test-all` | field, codec, theorems on all single-bit upsets, headline numbers |
| L2 | Model vs stored vectors | pytest | `test` | the model reproduces every testbench expectation |
| E | Elaboration | slang | `elab` | strict SV elaboration of both tops, 5 configurations |
| Lint | Lint | Verilator `-Wall`, Verible | `lint`, `lint-verible` | no width, naming, unused-signal or style issues |
| L3 | Directed / vector tests | Icarus, Verilator, xsim | `sim`, `sim-verilator`, `sim-xsim` | RTL = expected values incl. latency, 4 testbenches |
| L4 | Constrained random | cocotb | `cocotb` | cycle-level scoreboard vs model on all flags, position, data, latency, counters; functional coverage closure |
| C | Code coverage | Verilator `--coverage` | `cov` | which RTL lines/toggles the regression exercises |
| L5 | Assertions | SVA in xsim | `sim-sva` | port-level properties on every test (needs Vivado) |
| L6 | Statistical campaigns | model | `experiments` | detection, recovery, SDC/DUE rates with 95 % Wilson CIs |
| L7 | Equivalence | ABC `iprove` / Yosys `sat` | `equiv` | Mod 1 equals the paper's multipliers for **all** inputs |
| L8 | Bounded formal | SymbiYosys | `formal` | protocol, latency, flags, counters, codeword property under any input and fault, depth 20 |

## What each kind of check is good for
- **Simulation** (L3, L4) is fast and shows waveforms, but only checks the inputs it is given.
- **Coverage** (C, plus cocotb functional coverage) measures how much of the design those
  inputs reached.
- **Formal** (L7, L8) checks **all** inputs. L7 is complete (combinational logic). L8 is
  bounded: no violation within 20 cycles.
- **Statistics** (L6) give rates with confidence intervals, which formal cannot.

## Configurations
| Name | Parameters | Meaning |
|---|---|---|
| paper | `rs_ssec_decoder USE_CSE=0` | base decoder as in the paper |
| Mod 1 | `rs_ssec_decoder USE_CSE=1` | CSE multipliers |
| FT original | `rs_ssec_decoder_ft USE_CSE=0 ENABLE_CHECK=0` | FT wrapper, no check (reference) |
| FT proposed | `rs_ssec_decoder_ft USE_CSE=1 ENABLE_CHECK=1` | all three modifications |
| FT 19 | `… NPOS=19` | also corrects parity-symbol errors |

## Known open items
- Faults inside the checker's own syndrome block are not modelled yet.
- `out_L`, `out_pos` and the `no_error`/`corrected` distinction are not covered by the check.
- L8 is bounded (depth 20); unbounded proofs (k-induction) are on the [[Roadmap]].
