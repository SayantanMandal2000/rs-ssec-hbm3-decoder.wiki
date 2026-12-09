# Roadmap

## Done
- RTL: paper decoder, Mod 1 (CSE), Mod 2 (consistency check), Mod 3 (clear and retry),
  `NPOS` 17/19, fault-injection port
- Python golden model, theorems with mechanical checks, experiments E1–E5 with Wilson CIs
- Verification: vector testbenches (Icarus, Verilator, xsim), SVA, cocotb constrained random,
  SymbiYosys bounded proofs, equivalence of Mod 1
- Open-source flow in CI: slang elaboration, Verilator lint, Verible, coverage, Yosys
  synthesis, equivalence, formal; per-task logs locally and as artifacts
- Works from any clone path (spaces included), WSL tested
- IEEE-format report, slides, `supplements/` change history, this wiki

## In progress
- [ ] All five equivalence checks green with ABC `iprove` (incl. `evg19`)
- [ ] Coverage report reviewed; `MIN_LINE` gate set in CI
- [ ] `EDA_BLOCKING=true`, branch protection with EDA checks required
- [ ] Release **v1.2.0** (CHANGELOG, tag)

## Next
| Item | Why |
|---|---|
| Formal fault-injection proof: any single bit flip in the state registers is detected or recovered, never silent | turns "0 SDC in 310k simulated words" into a proof |
| Unbounded proofs (k-induction) for protocol/counter properties | "for all time" instead of "within 20 cycles" |
| Gate-level simulation of the synthesized netlists (`make gls`) | shows synthesis preserved behaviour |
| Netlists and reports attached to each GitHub Release | downloadable deliverables per version |
| sky130 place and route (OpenROAD-flow-scripts) with registered I/O | real area, Fmax, power |
| Power from switching activity (cocotb VCD → OpenSTA) | energy cost of the check |
| Pipelined variant, one word per cycle, valid/ready or AXI-Stream wrapper | HBM3 throughput, drop-in IP |
| FPGA demo (Artix-7) with ILA capture of a live fault injection | hardware demo |
| Mutation testing (`mcy`) | measures testbench quality |

## Research
- FIT-rate reliability model from SEU rates and the exact miscorrection probabilities
- Area / latency / SDC-probability Pareto across RS(19,17), RS(29,27) and the variants
- Protect `out_L` / `out_pos` / status (parity or derive from S′)
- Short paper (e.g. VLSID, iSES, ISCAS) or arXiv preprint; Zenodo DOI for the release
