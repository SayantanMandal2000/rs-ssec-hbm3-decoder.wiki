# Glossary

| Term | Meaning |
|---|---|
| **RS(n, k)** | Reed–Solomon code with n symbols per codeword, k of them data. RS(19,17): 17 data + 2 check symbols |
| **GF(2¹⁶)** | Galois field with 65,536 elements; each 16-bit symbol is one element. Addition = XOR |
| **Field polynomial** | the irreducible polynomial defining multiplication in the field, here 0x1100B |
| **α** | primitive element of the field; position *i* is identified by αⁱ |
| **SSEC** | single-symbol error correction: any error confined to one 16-bit symbol is corrected |
| **d (minimum distance)** | 3 for this code: corrects 1 symbol error, detects 2 |
| **Syndrome S1, S2** | values computed from the received word; both 0 = no error |
| **S′** | syndrome of the corrected word, recomputed by the consistency check |
| **Inverse-free location** | finds the error position from `S1·αⁱ ⊕ S2 = 0` without a field inversion |
| **Constant multiplier** | multiplication by a fixed field element; pure XOR logic |
| **CSE** | common-subexpression elimination: shared XOR terms computed once (Mod 1) |
| **NPOS** | number of positions searched: 17 (data only) or 19 (data + check) |
| **Consistency check** | Mod 2: `(S′ = 0) ⊕ uncorrectable` must hold, else a fault is flagged |
| **CLR / retry** | Mod 3: clear state and decode the word again |
| **SDC** | silent data corruption: wrong data reported as correct (the outcome to avoid) |
| **DUE** | detected unrecoverable error: the decoder reports it cannot deliver correct data |
| **Miscorrection** | an error pattern decoded into a different valid codeword; undetectable at d = 3 |
| **SEU** | single-event upset: a radiation- or noise-induced bit flip in a register |
| **Transient / permanent fault** | a flip that disappears on retry / one that stays |
| **Wilson interval** | confidence interval for a proportion, used for experiment rates |
| **Elaboration** | building the design hierarchy with parameters applied, after parsing |
| **Lint** | static checks for suspicious code (widths, unused signals, style) |
| **cocotb** | Python framework for writing testbenches that drive a Verilog simulator |
| **Scoreboard** | testbench component comparing DUT outputs with a reference model |
| **Functional / code coverage** | which scenarios were exercised / which RTL lines and toggles were hit |
| **SVA** | SystemVerilog assertions |
| **Formal verification** | proving properties for all inputs with a solver instead of simulating |
| **BMC** | bounded model checking: no violation within *k* cycles (here 20) |
| **k-induction** | extends BMC to an unbounded proof |
| **Miter** | circuit comparing two implementations; output `mismatch` = 1 where they differ |
| **AIG** | and-inverter graph, the circuit form ABC works on |
| **SAT sweeping / fraiging** | merging internal nodes proven equal, used by ABC `iprove` |
| **Equivalence checking (LEC)** | proving two circuits compute the same function |
| **PDK / Liberty** | process design kit / cell-library timing and area file (sky130) |
| **OSS CAD Suite** | bundle of open-source EDA tools: Yosys, ABC, SymbiYosys, Verilator, solvers |
