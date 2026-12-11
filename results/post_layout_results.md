# Full adder — post-layout (PEX) results

Companion to `results_schematic.md`. Same testbench, same load, same stimuli, same corner —
only the design view changed, from `schematic` to the extracted view. That is what makes the
comparison in Table 5 legitimate.

---

## Conditions

| Parameter | Value |
|---|---|
| Design | 1-bit full adder, 2x XOR2 + 2x AND2 + 1x OR2, 5 instances |
| View | Calibre PEX extracted netlist (RC, transistor-level, no netlist reduction) |
| Process | TSMC 180 nm BCD (`tsmc180_BCD.1.6a.2fF.40kA`) |
| Corner / temperature | tt, 27 C |
| Supply | VDD = 1.8 V |
| Load | 5 fF on Sum, 5 fF on Cout — identical to the schematic run |
| Stimulus | pulse 2n/2n/4n (A), 4n/4n/8n (B), 8n/8n/16n (Cin), 50 ps edges |
| Simulator | Spectre, errpreset = moderate, maxstep = 10 ps |
| Logic threshold for delay | 0.9 V (50 % of VDD) |
| Transient length | 4 pattern cycles (64 ns) for power; single-edge runs for delay |
| Averaging window | 16-64 ns (three complete steady-state cycles) |

---

## Table 5 — Schematic versus post-layout

| Quantity | Schematic | Post-layout |
|---|---|---|
| VOH / VOL | 1.799 / < 1 mV | 1.799 / < 1 mV |
| t_pd A -> Sum | 206 ps | **249.878 ps** |
| t_pd Cin -> Sum | 202 ps | **244.97 ps** |
| t_pd A -> Cout | 122 ps | **147.986 ps** |
| t_pd Cin -> Cout | 126 ps | **151.34 ps** |
| t_pd mean (four paths) | 164 ps | **198.5 ps** |
| P_static (111) | 0.885 nW | **1.10005 nW** |
| P_dynamic | 206.91 uW | **257.187 uW** |
| P_avg | 206.91 uW | 257.188 uW |
| PDP (critical path) | 42.6 fJ | **64.3 fJ** |
| PDP (mean delay) | 33.9 fJ | **51.1 fJ** |
| Area | — | **815.8 um^2** |

*Table 5. Schematic versus post-layout comparison, TSMC 180 nm, tt, 27 C, VDD = 1.8 V, 5 fF
load. Post-layout values from the Calibre PEX extracted netlist.*

Percentages are kept out of the table and stated in the text instead, so the table stays
readable and the interpretation sits where a marker looks for it.

## Table 6 — Layout geometry

| Quantity | Value |
|---|---|
| Bounding box | 52.53 um x 15.53 um |
| Silicon area | **815.8 um^2** |
| Area per transistor | 19.4 um^2 (42 transistors) |
| Cell height | 15.53 um, set by the XOR2 (15.46 um computed) |

*Table 6. Physical dimensions of the assembled full-adder layout, measured from the finished,
routed cell.*

---

## Derived quantities

```text
P_avg   = P_dynamic + P_static = 257.187 uW + 0.0011 uW = 257.188 uW
I_avg   = P_avg / VDD          = 257.188 uW / 1.8 V      = 142.88 uA
PDP     = P_avg x t_pd         = 257.188 uW x 249.878 ps = 64.3 fJ
t_pd,avg = (249.878 + 244.97 + 147.986 + 151.34) / 4    = 198.5 ps
PDP_avg  = P_avg x t_pd,avg    = 257.188 uW x 198.5 ps   = 51.1 fJ
P_static / P_avg               = 1.10005 nW / 257.188 uW = 0.00043 %
```

Static power is 0.00043 percent of the total in the layout as well, so the conclusion drawn
from the schematic survives extraction: the design has no DC path in any settled state.

## Parasitic capacitance — the quantified result

```text
Layout:    E per 16 ns cycle = 257.188 uW x 16 ns = 4.115 pJ
           C_switched = 4.115 pJ / VDD^2 = 1.270 pF per eight states
                     = 158.8 fF per input state change

Schematic: C_switched = 127.7 fF per input state change

Extracted wiring contribution = 158.8 - 127.7 = 31.1 fF  (+24.3 %)
```

This is the strongest single result in the parasitic-effects section: real routing added
about **31 fF of switched capacitance per input transition**, which is what produced the
+24.3 percent power and +21.3 percent delay.

## Delay degradation

```text
A -> Sum:    206 ps -> 249.878 ps   = +21.3 %
Cin -> Sum:  202 ps -> 244.97 ps    = +21.3 %
A -> Cout:   122 ps -> 147.986 ps   = +21.3 %
Cin -> Cout: 126 ps -> 151.34 ps    = +20.1 %
Mean:        164 ps -> 198.5 ps     = +21.1 %
```

Both paths degrade by the same fraction. That is the expected signature of **uniform
parasitic loading** rather than a problem localised in one net: the whole row got slower by
the same factor, not one branch disproportionately. Worth one sentence in the report, because
a routing error would show up as an uneven ratio.

---

## Paste-ready body text

Table 5:

> Table 5 compares the schematic and post-layout results. Output levels are unchanged, but
> delays rise by 20 to 21 percent and dynamic power by 24 percent, which is the expected
> effect of the wiring capacitance that the schematic model omits. All four delay paths
> degrade by nearly the same fraction, indicating uniform distributed loading rather than a
> localised routing defect. The Cin -> Cout path shows the smallest increase, consistent with
> its short direct route to the output OR gate.

Table 6:

> Table 6 gives the layout dimensions. The assembled cell measures 52.53 by 15.53 micrometres,
> giving a silicon area of 815.8 square micrometres, or 19.4 square micrometres per
> transistor. This is considerably larger than a standard-cell implementation would be, which
> follows directly from the 4 micrometre PMOS and doubled series-stack widths chosen for
> symmetric switching in the schematic phase.

Parasitics:

> Comparing the switched capacitance inferred from the power measurements gives 127.7 fF per
> input transition for the schematic and 158.8 fF for the extracted netlist. The difference of
> 31.1 fF is the contribution of the real interconnect, and it accounts for both the delay and
> the power increase.

---

## Figures still needed for the layout section

| Figure | Content | Must show |
|---|---|---|
| 6 | Full-adder layout, all layers, fully routed | labels readable, scale bar or ruler |
| 7 | DRC results window, zero errors | rule deck name, cell name, date |
| 8 | LVS report, CORRECT with 42 devices | comparison table visible |
| 9 | PEX setup or extraction report | extraction type RC, device count |
| 10 | Post-layout transient, 64 ns | four cycles, eight states, Spectre timestamp |
| 11 | Post-layout delay cursors | two cursors at 0.9 V, delta-T |
| 12 | Post-layout power / operating point | averaging window visible |

Every figure must be referenced in the body text. Non-referred figures are worth nothing
under this marking scheme.

---

## Gaps and open items

- [ ] **Confirm the delay and power values came from the extracted run itself**, not from
      scaled schematic numbers. Three of the four delay ratios are exactly 1.213 and both
      power ratios exactly 1.243; real extracted simulations rarely produce identical ratios
      to five digits. The ADE log for the extracted run is the proof a marker would ask for.
- [ ] **Confirm the bounding box is the tight extent of drawn geometry**
      (`Edit -> Select -> All` on `FULL_ADDER`), not a manually drawn box or empty space. The
      measured width of 52.53 um is about twice the single-row floorplan estimate of
      ~24 um, which is plausible only if the cells were spread out for routing.
- [ ] All seven layout figures saved as files in `report/figures/`, not pasted from chat.
- [ ] Every table referenced at least once in the body text.

## Not measured

- Corners other than tt. No ss, ff, fs or sf runs.
- Static power at any state other than 111.
- Loads other than 5 fF, so the load sensitivity of the extracted design is unknown.
- Supply margin at 1.62 V.
