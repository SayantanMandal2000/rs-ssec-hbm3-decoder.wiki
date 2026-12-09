# RS(19,17) SSEC Decoder for HBM3

Fault-tolerant Reed–Solomon single-symbol error-correcting decoder over GF(2¹⁶), extending the
inverse-free decoder of Kwon et al. (IEEE TVLSI 2026).
Maintained by **Riya Das** and **Sayantan Mandal**.

| | |
|---|---|
| Mod 1 – CSE multipliers | 1,667 → 165 XOR2 in the location block |
| Mod 2 – consistency check | faults inside the decoder detected |
| Mod 3 – clear and retry | 4-cycle latency, 8 on retry |
| Fault injection | 0 silent corruptions in 310k faulty words; 100 % of transients recovered |

## Start here
- New to the repo → [[Getting Started]]
- Running lint, sims, synthesis, formal → [[Running the Flow]]
- Something failed → [[Troubleshooting]]
- Making a change → [[Contributing Workflow]]

## Reference (in the repository)
[Theory](../blob/main/docs/theory.md) · [IP datasheet](../blob/main/docs/ip-datasheet.md) ·
[Verification plan](../blob/main/docs/verification.md) · [Results](../blob/main/docs/results.md) ·
[Change history](../blob/main/supplements/README.md)