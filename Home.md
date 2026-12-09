# RS(19,17) SSEC Decoder for HBM3

Fault-tolerant Reed–Solomon single-symbol error-correcting (SSEC) decoder over GF(2¹⁶) for
HBM3 memory, extending the inverse-free decoder of Kwon et al. (IEEE TVLSI 2026).
Maintained by **Riya Das** and **Sayantan Mandal**.

| | |
|---|---|
| **Mod 1** – CSE constant multipliers | 1,667 → 165 XOR2 in the location/magnitude block, proven equivalent to the paper's multipliers |
| **Mod 2** – consistency check | re-computes the syndrome of the corrected word, so faults inside the decoder are detected |
| **Mod 3** – clear and retry | 4-cycle latency, 8 cycles on a retry |
| **Fault injection** | 0 silent data corruptions in 310k faulty words; 100 % of transient faults recovered |

## Start here
- New to the repo → [[Getting Started]]
- Running lint, sims, synthesis, formal → [[Running the Flow]]
- Where outputs and logs go → [[Logs and CI]]
- Something failed → [[Troubleshooting]]
- Making a change → [[Contributing Workflow]]

## Understand the design
- Why it is built this way → [[Design Decisions]]
- How it is verified → [[Verification Overview]], [[Equivalence Checking]]
- Terms → [[Glossary]]
- What comes next → [[Roadmap]]
- Report, slides, citation → [[Publications and Talks]]

## Reference (versioned with the code)
[Theory](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/theory.md) ·
[IP datasheet](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/ip-datasheet.md) ·
[Architecture](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/architecture.md) ·
[Verification plan](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/verification.md) ·
[Results](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/results.md) ·
[Change history](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/supplements/README.md)

> The wiki holds how-to and process pages. Anything that must match a specific version of
> the code (theory, numbers, interfaces) lives in `docs/` in the repository.
