# Design Decisions

Short "why" notes. Details and numbers: [design notes](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/design-notes.md),
[architecture](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/architecture.md),
[theory](https://github.com/SayantanMandal2000/rs-ssec-hbm3-decoder/blob/main/docs/theory.md).

## Base: inverse-free location (Kwon et al.)
RS(19,17) over GF(2¹⁶) (polynomial 0x1100B), 17 data + 2 check symbols per 304-bit word.
A single error at position *i* satisfies `S1·αⁱ ⊕ S2 = 0`, so the location needs constant
multipliers and a zero test, with no field inversion. That is why the decoder is pure
combinational logic plus registers.

## Mod 1: common-subexpression elimination (CSE)
The paper builds 34 independent constant multipliers (17 positions × location/magnitude).
They are all linear functions of the same 16-bit S1, so many XOR terms repeat. A generated
shared network (`scripts/gen_cse_bank.py`) computes each term once: **1,667 → 165 XOR2**
in that block (structural count). Equality with the paper's version is proven for all
inputs, see [[Equivalence Checking]].

## Mod 2: consistency check
A d = 3 code guarantees detection of any wrong correction: after a correct fix the
corrected word has a zero syndrome S′. The decoder recomputes S′ and requires
`consistent = (S′ = 0) ⊕ uncorrectable`. A fault inside the decoder (syndrome, claim,
location or corrected-word registers) breaks this relation and is flagged instead of
producing silent wrong data.

## Mod 3: clear and retry
On an inconsistency or an uncorrectable claim, the decoder clears its state and decodes the
word again (CLR state). Transient faults then disappear on the second attempt:
**100 % recovered** in the experiments. Cost: those words take **8 cycles** instead of 4.
Clean and correctable words always take 4.

## `NPOS` = 17 vs 19
As in the paper, only the 17 data positions are searched; a parity-symbol error is reported
uncorrectable with the data intact. `NPOS = 19` also corrects check symbols, for
+24 XOR2 in the shared network.

## Miscorrection is a property of the code
A double error that looks exactly like a single error elsewhere is "corrected" into another
valid codeword. No d = 3 decoder can detect it. The exact rate is derived in the theory:
P₂ = 2.321e-4 (NPOS 17), 2.594e-4 (NPOS 19), 3.836e-4 for RS(29,27).

## RTL style
Verilog-2005 for synthesizable RTL (widest tool support, from Vivado to Yosys); SystemVerilog
only under `verif/`. Asynchronous active-low reset, every register reset, parameters in
UPPER_CASE, one module per file. Generated files (`*_cse_p17/p19.v`, generated testbenches)
are never edited by hand.

## Synthesis snapshot (Yosys, generic gates)
| Variant | Cells | XOR/XNOR | Flip-flops | Logic depth |
|---|---:|---:|---:|---:|
| A_paper | 2,159 | 1,358 | 0 | 22 |
| A_mod1 | 2,077 | 1,380 | 0 | 22 |
| FT_original | 3,477 | 1,489 | 1,026 | 31 |
| FT_proposed | 4,715 | 2,247 | 1,096 | 31 |

Fault tolerance costs gates but not logic depth. Regenerate with `make synth-yosys`.

## Known limitations
- Faults inside the checker's own syndrome block are not modelled yet (they can only cause a
  false alarm or a missed check, never wrong data on their own).
- `out_L`, `out_pos` and the `no_error`/`corrected` distinction do not feed the check.
- 1,366 flip-flops as written; sharing the input buffer with the output registers would
  roughly halve this.
