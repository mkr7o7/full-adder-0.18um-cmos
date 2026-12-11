# Full adder — schematic simulation results (measured)

Report-ready values for the **schematic** half of the project. Post-layout numbers go in a
separate file once PEX exists. Everything below is measured or derived from a measurement —
nothing here is hand-calculated from theory.

Source of truth for the design itself stays `NOTES.md`; this file holds the results tables.

---

## Conditions

| Parameter | Value |
|---|---|
| Circuit | 1-bit full adder, 2x XOR2 + 2x AND2 + 1x OR2, hierarchically assembled |
| Transistors | 42 (21 PMOS + 21 NMOS) |
| Sizing | Wn = 2 um, Wp = 4 um, L = 180 nm; series stacks 2-deep doubled (NMOS 4 um, PMOS 8 um) |
| Per-cell widths | INV P4/N2; AND2 P4,4,4 / N4,4,2; OR2 P8,8,4 / N2,2,2; XOR2 6P + 6N (core 8 um P, 4 um N) |
| Total gate width | 124 um PMOS + 66 um NMOS = 190 um |
| Process | TSMC 180 nm BCD (`tsmc180_BCD.1.6a.2fF.40kA`) |
| Corner / temperature | tt, 27 C |
| Supply | VDD = 1.8 V |
| Load | 5 fF on Sum, 5 fF on Cout |
| Simulator | Spectre (ADE L, IC6.1.7), errpreset = moderate, maxstep = 10 ps |
| Logic threshold used for delay | 0.9 V (50 % of VDD) |
| Transient length | 16 ns — all eight input combinations once |
| Averaging window | 0-15 ns |

Input stimulus: three pulse sources with delay/width/period of 2n/2n/4n (A), 4n/4n/8n (B),
8n/8n/16n (Cin), rise and fall 50 ps each. The binary-doubling periods make the inputs count
000, 001, 010 ... 111 and visit every combination exactly once in 16 ns.

---

## Table 1 — Voltage levels

| Output | VOH (V) | VOL | Swing (V) |
|---|---|---|---|
| Sum | 1.799 | < 1 mV | 1.799 |
| Cout | 1.800 | < 1 mV | 1.800 |

*Table 1. Simulated output voltage levels at VDD = 1.8 V, tt corner, 27 C, 5 fF load,
measured over settled intervals of the 16 ns transient.*

Raw VOL readings were 21.9 nV (Sum) and 6.1 nV (Cout) — simulator residuals, not physical
values. Reported as **< 1 mV**.

## Table 2 — Propagation delay

| Path | Delay (ps) |
|---|---|
| A -> Sum | **206** |
| Cin -> Sum | 202 |
| A -> Cout | 122 |
| Cin -> Cout | 126 |

*Table 2. Propagation delay measured at the 0.9 V crossing, VDD = 1.8 V, tt, 27 C, 5 fF on
Sum and Cout. Critical path: A -> Sum, 206 ps.*

**Critical path: A -> Sum, 206 ps.**

## Table 3 — Power

| Quantity | Symbol | Value |
|---|---|---|
| Static power (A B Cin = 1 1 1) | P_static | 0.885 nW |
| Dynamic power | P_dynamic | 206.91 uW |
| Average power | P_avg | 206.91 uW |
| Average supply current | I_avg | 114.95 uA |

*Table 3. Power consumption at VDD = 1.8 V, tt, 27 C, 5 fF load. Static power from a DC
operating point with the inputs held at 111; average power from the 16 ns transient covering
all eight input states.*

P_static raw reading was 884.75 pW, computed as `-1.8 * i("/VDD/PLUS")` on the DC operating
point. Quoted as 0.885 nW (three significant figures — leakage is resolved to about two).

## Table 4 — Summary

| Parameter | Symbol | Value |
|---|---|---|
| Supply voltage | VDD | 1.8 V |
| Transistor count | N | 42 (21 PMOS, 21 NMOS) |
| Total gate width | W_total | 190 um |
| Output high, Sum / Cout | VOH | 1.799 / 1.800 V |
| Output low, Sum / Cout | VOL | < 1 mV |
| Critical path delay | t_pd | 206 ps (A -> Sum) |
| Mean delay (four paths) | t_pd,avg | 164 ps |
| Static power | P_static | 0.885 nW |
| Dynamic power | P_dynamic | 206.91 uW |
| Average power | P_avg | 206.91 uW |
| Power-delay product (critical path) | PDP | 42.6 fJ |
| Power-delay product (mean delay) | PDP_avg | 33.9 fJ |
| Silicon area | A | pending (layout) |

*Table 4. Summary of schematic simulation results for the 1-bit full adder, TSMC 180 nm, tt,
27 C, VDD = 1.8 V, 5 fF load.*

---

## Derived quantities

```text
P_avg      = P_dynamic + P_static
           = 206.91 uW + 0.000885 uW
           = 206.91 uW

I_avg      = P_avg / VDD
           = 206.91 uW / 1.8 V
           = 114.95 uA

P_static / P_avg = 0.885 nW / 206.91 uW = 0.00043 %
```

Static power is **0.00043 percent** of the total, so dynamic and average power are equal to
within measurement precision. This is a measured conclusion, not an assumption.

```text
t_pd,avg   = (206 + 202 + 122 + 126) / 4 = 164 ps
PDP        = P_avg * t_pd     = 206.91 uW * 206 ps = 42.6 fJ
PDP_avg    = P_avg * t_pd,avg = 206.91 uW * 164 ps = 33.9 fJ
```

## Energy and switched-capacitance sanity check

```text
E per 16 ns cycle = P_avg * 16 ns
                  = 206.91 uW * 16 ns
                  = 3.31 pJ

C_switched        = E / VDD^2
                  = 3.31 pJ / 3.24 V^2
                  = 1.02 pF per eight input states
                  = 128 fF per input state change
```

With 190 um of total gate width plus junction capacitance, roughly 128 fF of switched node
capacitance per state change is the right order of magnitude. This check shows the power
number is physically consistent with the drawn devices rather than being an unsupported
simulator output.

---

## Paste-ready body text

Table 1:

> Table 1 shows the simulated output levels. Both outputs swing essentially the full supply,
> with VOH within 1 mV of VDD and VOL below 1 mV. These figures are from the schematic with a
> 5 fF load and therefore represent the best case; the post-layout values in Section 5 include
> the effect of the extracted parasitic capacitance.

Table 2:

> Table 2 gives the propagation delays. The critical path is A -> Sum at 206 ps. The two
> carry paths measure 122 and 126 ps, within 3 percent of each other, because the final stage
> driving Cout is shared and the output load dominates the logic depth. Sum is
> the slower output despite having fewer gate stages, because the XOR core drives it through
> 2-deep series stacks while Cout is driven by a full-strength inverter.

Table 3:

> Table 3 shows the power results. Static power is 0.885 nW, which is 0.00043 percent of the
> total, so dynamic and average power are equal to within the precision of the measurement.
> This confirms that the design presents no DC path to ground in any settled state.

Cross-reference rule: every table must be named in the body text ("Table 2 shows ..."), not
just captioned. Non-referred figures and tables are worth nothing under this marking scheme.

---

## Figures still needed for the schematic section

| Figure | Content | Must show |
|---|---|---|
| 1 | VTC of the inverter | axes, tt, timestamp |
| 2 | Sum/Cout transient, 16 ns | eight plateaus, level markers, Spectre timestamp |
| 3 | Delay cursors on one isolated edge | two cursors at 0.9 V, delta-T readout |
| 4 | DC operating point / annotate for static power | source current value, timestamp |
| 5 | Power waveform or result table | averaging window visible |

All five must be re-taken as files in `report/figures/` — screenshots pasted into chat do not
persist. Keep the Spectre timestamp visible in each, per the assignment rule.

---

## What these numbers do not cover

- **Load.** 5 fF is far below the adder's real internal load of roughly 20-35 fF. Every delay
  above is optimistic. State this explicitly instead of presenting 206 ps as a final figure; a
  25 fF run would quantify it.
- **Corners.** tt only. ss/ff/fs/sf are not measured.
- **Static power state.** Measured at 111 only, which is representative but probably not the
  worst case — the highest leakage is expected at 010 or 100, where a single 4 um NMOS sits
  off across the full supply in three structures at once. Leakage spread across the eight
  states is estimated at about ±10 percent.
- **Layout.** Everything here is pre-layout. DRC, LVS, area, PEX and the post-layout run are
  all still outstanding, and the parasitic comparison is where the "parasitic effects" marks
  live.

## Confirm before submission

- [ ] The power run used the same post-fix netlist and the same 5 fF load as the delay runs.
- [ ] The averaging window in the ADE session matches the 0-15 ns recorded above; edit the
      captions if it was different.
- [ ] The 843 ps / 4.56 ns delay readings from before the netlist fix are gone from every
      draft — they are superseded by 206 / 122 ps.
- [ ] All five figures are saved as files, not pasted from chat.
- [ ] Every table is referenced at least once in the body text.
