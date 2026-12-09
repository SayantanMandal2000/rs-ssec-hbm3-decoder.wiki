# Equivalence Checking

Mod 1 replaces the paper's independent constant multipliers with a shared
common-subexpression (CSE) network. `make equiv` **proves** that both compute the same
function for every input. It is not a simulation.

## The five checks
| Check | Compares | Inputs |
|---|---|---|
| `bank17`, `bank19` | generated CSE bank vs NPOS × 2 independent multipliers | 2¹⁶ |
| `evg17`, `evg19` | `rs_ssec_err_vec_gen` `USE_CSE=1` vs `USE_CSE=0` | 2³² |
| `dec` | full `rs_ssec_decoder` `USE_CSE=1` vs `USE_CSE=0` | 2³⁰⁴ |

## How it works
Each check is a **miter** (`flow/equiv/equiv_miters.v`): both implementations get the
same inputs, and an output `mismatch` is 1 wherever they differ. The proof shows
`mismatch` is 0 for every input.

| Engine | Method | Strength |
|---|---|---|
| **ABC `iprove`** (default) | Yosys flattens the miter to an and-inverter graph (`build/equiv/<check>.aig`). ABC repeatedly finds internal nodes of the two halves that compute the same function, proves each pair with a small SAT call and merges them (SAT sweeping / fraiging). | XOR-heavy logic collapses; the method of commercial LEC tools |
| **Yosys `sat`** | one SAT problem over the whole cone | simple; can time out on XOR-heavy cones (`evg19`) |

`ENGINE=auto` (default) runs ABC first and falls back to Yosys `sat` if ABC errors or gives
up. It never retries after a counterexample.

## Running
```bash
make equiv                        # all five
CHECKS=evg19 make equiv           # one
ENGINE=sat CHECKS=dec make equiv  # force an engine
TIMEOUT=7200 CHECKS=evg19 make equiv
```

## Reading the result
| Result | Meaning | Action |
|---|---|---|
| `[ OK ] <check>: equivalent (…, abc)` | proven for all inputs | none |
| `MISMATCH: counterexample in log` | the designs differ; the log shows the input | real bug: fix the RTL or the generator |
| `inconclusive: limit … reached` | the engine gave up; **not** a mismatch | raise `TIMEOUT`, or try the other engine |
| `error (see log)` | tool problem | read `build/equiv/<check>.log` |

Logs: `build/equiv/<check>.log` (both engines), `<check>.abc.log`, `<check>.sat.log`, and
the generated scripts `<check>_abc.ys` / `<check>_sat.ys`. In CI each check is its own job
with an `equiv-<check>` artifact.

## History
`evg19` timed out with Yosys `sat` at 600 s; per-check limits and an *inconclusive*
verdict came first, then the ABC engine. See `supplements/patches/06` and `13`.
