# Exact 1-bit Full Adder — 0.18 µm CMOS, custom layout

A hand-drawn full adder: 42 transistors built from five mirror-CMOS cells (2 × XOR2, 2 × AND2,
1 × OR2), sized for symmetric switching, laid out as a single routed row, verified with DRC and
LVS, then extracted and re-simulated with real parasitics.

**Measured after parasitic extraction** (Calibre PEX, TSMC 180 nm, tt, 27 °C, VDD = 1.8 V):

| Metric | Post-layout |
|---|---|
| Mean propagation delay (4 paths) | **198.5 ps** |
| Critical path delay (A → Sum) | 249.9 ps |
| Dynamic power | **257.2 µW** |
| Static power | 1.100 nW |
| Power-delay product | **64.3 fJ** (51.1 fJ on mean delay) |
| Silicon area | **815.8 µm²** — 52.53 × 15.53 µm |
| Output levels | VOH 1.799 V / VOL < 1 mV |

The schematic version of the same design reaches 164 ps and 206.9 µW; extraction costs 21 % delay
and 24 % power. That 31 fF of added switched capacitance per input transition is the result the
project was built to measure.

## Schematic and test bench

![Full adder schematic with test bench](figures/schematic/adder_testbench.png)

*The complete schematic: two XOR_GATE, two AND_GATE and one OR_GATE cell wired hierarchically.
V1, V2 and V3 are the input pulse sources on A, B and Cin — periods 4, 8 and 16 ns with 50 ps
edges, so the inputs count through all eight states — and C1 and C_OUT are the 5 fF output loads.
This is the netlist the extracted layout is measured against, so the comparison in the results
section uses the same stimuli and the same loads on both sides.*

## Design

Sum = A ⊕ B ⊕ Cin is two XOR2 stages. Cout = AB + Cin(A ⊕ B) is two AND2 gates feeding one OR2,
so the carry path reuses the first XOR instead of repeating the logic. Every cell is
complementary CMOS with Wn = 2 µm, Wp = 4 µm, L = 180 nm; the two-deep series stacks in the AND2
and OR2 pull-ups are doubled to 4 µm / 8 µm so the pull-up and pull-down paths stay balanced.
Total gate width is 190 µm (124 µm PMOS + 66 µm NMOS).

| Cell | PMOS widths (µm) | NMOS widths (µm) | Devices |
|---|---|---|---|
| Inverter | 4 | 2 | 2 |
| XOR2 | 8, 4, 4 | 4, 4, 2, 2 | 12 |
| AND2 | 4, 4, 4 | 4, 4, 2 | 8 |
| OR2 | 8, 8, 4 | 2, 2, 2 | 6 |

## Layout

The layout is one row rather than a folded block: the XOR2 is the tallest cell at 15.46 µm and
sets the cell height, and keeping the row flat keeps the carry route short. The Cin → Cout path
shows the smallest extraction penalty (+20.1 %) precisely because that route is direct.

![Full adder layout](figures/layout/full_adder_layout.png)

*Assembled full-adder layout: five cells in one row, supply straps along the top and bottom rails,
inter-cell routing on Metal 2 and Metal 3.*

## Schematic versus post-layout

| Quantity | Schematic | Post-layout | Change |
|---|---|---|---|
| VOH / VOL | 1.799 V / < 1 mV | 1.799 V / < 1 mV | — |
| t_pd A → Sum | 206 ps | 249.878 ps | +21.3 % |
| t_pd Cin → Sum | 202 ps | 244.97 ps | +21.3 % |
| t_pd A → Cout | 122 ps | 147.986 ps | +21.3 % |
| t_pd Cin → Cout | 126 ps | 151.34 ps | +20.1 % |
| t_pd mean | 164 ps | 198.5 ps | +21.1 % |
| P_static | 0.885 nW | 1.100 nW | — |
| P_dynamic | 206.91 µW | 257.187 µW | +24.3 % |
| PDP (critical path) | 42.6 fJ | 64.3 fJ | — |

All three full paths degrade by the same 21.3 % factor. That is uniform distributed loading, not
a routing defect, which would have hit one net harder than the rest.

## Parasitic capacitance

```text
Layout     E per 16 ns cycle = 257.188 uW x 16 ns = 4.115 pJ
           C_switched = 4.115 pJ / (1.8 V)^2 = 1.270 pF per eight states
                     = 158.8 fF per input state change

Schematic  C_switched = 127.7 fF per input state change

Extracted wiring = 158.8 - 127.7 = 31.1 fF  (+24.3 %)
```

## Verification

- **DRC**: clean — the layout passes the TSMC 180 nm rule deck with no errors.
- **LVS**: CORRECT — 7 ports, 26 nets, 21 NMOS + 21 PMOS, plus 14 extractor diodes, matching the
  schematic netlist exactly.
- **Test bench**: three pulse sources with binary-doubling periods (A 4 ns, B 8 ns, Cin 16 ns,
  50 ps edges) so all eight input states appear once per 16 ns; 5 fF load on Sum and Cout;
  power averaged over 16–64 ns; delays measured at the 0.9 V crossing.

![DRC results](figures/verification/drc_results.png)
![LVS report](figures/verification/lvs_report.png)

## Layout cells

| ![XOR2](figures/layout/cell_xor2.png) | ![AND2](figures/layout/cell_and2.png) | ![OR2](figures/layout/cell_or2.png) |
|---|---|---|
| XOR2 — 12 transistors, tallest cell, sets row height | AND2 — 8 transistors, doubled series pull-up | OR2 — 6 transistors, dual of the AND2 |

## Results and simulation

| | |
|---|---|
| ![Inverter VTC](figures/schematic/inverter_vtc.png) | ![Inverter transient](figures/schematic/inverter_transient.png) |
| Reference inverter VTC with supply current | Reference inverter transient response |
| ![Adder transient](figures/transient/adder_transient_1cycle.png) | ![Four cycles](figures/transient/adder_transient_4cycles.png) |
| Full adder, one complete input cycle | Four cycles used for the power average |
| ![Inputs](figures/results/input_waveform_comparison.png) | ![Schematic vs layout](figures/results/schematic_vs_layout_outputs.png) |
| Input stimuli, extracted (top of each pair) versus schematic | Sum and Cout, schematic versus extracted |

## Report

`docs/COEN6511_Project_Report.pdf` — 22 pages, submitted for COEN 451 / COEN 6511 (VLSI Design),
Concordia University, Fall 2026. It covers the logic decomposition, sizing, layout strategy,
simulation setup, DRC/LVS, extraction and the parasitic comparison in full.

Raw numbers are in `results/schematic_results.md` and `results/post_layout_results.md`.

## Tools

Cadence Virtuoso and Spectre (IC6.1.7) for schematic capture, layout and simulation; Calibre for
DRC, LVS and PEX; TSMC 180 nm BCD process (`tt`, 27 °C). No PDK files are included here — the
foundry kit is licensed and stays off this repository.

## Limitations

- Only the `tt` corner at 27 °C was simulated. No ss/ff/fs/sf.
- Static power was measured in one state (A B Cin = 111), not the worst-leakage state.
- Output load was fixed at 5 fF, so load sensitivity of the extracted design is unknown.
- The 815.8 µm² area reflects a full-custom row sized for balanced switching, not a
  density-optimised standard-cell layout.
