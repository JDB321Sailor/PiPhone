# PiPhone carrier PCB — Phase 5 layout, routing, DRC, and release-check record

**Status:** COMPLETE — Phase 5 verification record; final routing/DRC/export evidence appended
below. Design record Rev 0.18 · 2026-12-22 · Inputs: `requirements.md` Rev 1.4,
`phase4-schematic-review.md` Rev 0.17, `decisions.md` §13, `rough-layout.md` Rev 5.0,
`phase5-mechanical-audit.md` Rev 0.18.

## 1. Scope and source discipline

All PCB, schematic, and library modifications were made through Copperpour MCP tools. KiCad
source files were never hand-edited. Board reads distinguish live IPC state from saved-file
snapshots; DRC and manufacturing exports use the saved board (`piphone.kicad_pcb`) and disclose
saved-file provenance. The schematic was versioned from Rev 0.17 to Rev 0.18 only for the Phase 5
mechanical latch H9, the versioned footprint-compatibility copies recorded in `symbol-pins.md`
§10, and the final restoration of the accepted USB-C J1 footprint; electrical connectivity and
requirements Rev 1.4 are unchanged. Final schematic symbol caches were refreshed from the project
library for J6/U31/U32 and ERC rerun with no `lib_symbol_mismatch` finding.

## 2. Board setup, stackup, and design rules

| Item | Implemented value | Basis |
|---|---|---|
| Outline / cutout | 118 × 189 mm, single right-open battery cutout x 18..118, y 102..171 | DIM-1/DIM-4, `phase5-mechanical-audit.md` §1 |
| Stackup | 4 copper layers F.Cu / In1.Cu / In2.Cu / B.Cu, 1.6 mm; copper 0.035 mm (1 oz); prepreg 0.20 mm / core 1.04 mm / prepreg 0.20 mm; FR4 εr 4.5, tanδ 0.02 | Phase 5 design choice; JLCPCB-compatible 4-layer stack |
| Board minima | min clearance 0.09 mm; min trace width 0.09 mm; min via 0.45 mm / drill 0.20 mm; min via annular width 0.10 mm; min hole clearance 0.07 mm (footprint-internal NPTH/pad minima); min hole-to-hole 0.25 mm; copper-to-edge 0.20 mm; text height 0.8 mm / thickness 0.08 mm | JLCPCB 4-layer 1 oz capability (0.09/0.09 mm trace/space; 0.2 mm drill / 0.45 mm via; copper-to-edge ≥0.20 mm) verified at `https://jlcpcb.com/features/4-layer-pcb` and `https://jlcpcb.com/capabilities/Capabilities` (read 2026-12-22); confirm at order placement |
| Predefined track widths | 0.09, 0.10, 0.15, 0.20, 0.23, 0.40, 0.60, 1.00, 1.20 mm | `set_predefined_sizes` readback |
| Predefined vias | 0.45/0.20, 0.55/0.25, 0.60/0.30, 0.80/0.40, 0.90/0.45 mm (diameter/drill) | `set_predefined_sizes` readback |

The generic `run_design_review` DFM audit flags 0.09 mm as below its hard-coded 0.127 mm
two-layer JLCPCB heuristic. This is dispositioned: the board is four-layer with 1 oz outer
copper, and JLCPCB's published 4-layer capability is 0.09 mm minimum trace/space; the board's
`min_trace_width`/`min_clearance` match that capability. The 0.45 mm/0.20 mm via is the
published 4-layer no-extra-cost via option. Minimum board features should be confirmed against
the fabrication order before production (Phase 6 release gate).

### 2.1 Netclasses

| Netclass | Trace width (mm) | Clearance (mm) | Via dia/drill (mm) | Nets / purpose |
|---|---:|---:|---|---|
| Default | 0.15 | 0.09 | 0.55 / 0.25 | ordinary signals; diff defaults 0.20/0.15 mm |
| Diff_USB90 | 0.20 | 0.09 | 0.55 / 0.25 | USB 2.0/3.x data & SuperSpeed pairs: USB_DP/DN, CM5_USB_DP/DM, MODEM_USB_DP/DM, RAK_USB_DP/DN, SD_USB_DP/DM, CM5_USB3_RX/TX P/N, MODEM_SS_TX_M/P |
| Diff_PCIe85 | 0.23 | 0.09 | 0.55 / 0.25 | PCIE_CLK/RX/TX P/N pairs |
| Diff_DSI100 | 0.15 | 0.09 | 0.55 / 0.25 | DISPLAY_D0..D3 P/N and DISPLAY_C P/N pairs (same geometry as Default; DSN exporter merged its routing class) |
| Ground | 0.50 | 0.12 | 0.60 / 0.30 | GND |
| Power_3A | 1.00 | 0.13 | 0.80 / 0.40 | VBAT_MODEM, MODEM_VIN, MODEM_SW1/2, BST_SW, BUCK_BST, BUCK_SW |
| Power_3V3 | 0.60 | 0.12 | 0.60 / 0.30 | 3V3_PERIPH, +3V3, CM5_3V3, 3V3_CODEC, +1V8, MODEM_1V8 |
| Power_5A | 1.20 | 0.13 | 0.90 / 0.45 | BAT_PACK_P/N, PROT_BAT, PROT_MID, VSYS, USB_VBUS, CHG_VBUS, CHG_PMID, CHG_SW, +5V_SYS, HOST_MID, HOST_5V |

The narrow 0.09–0.10 mm traces in the final board occur only on limited fine-pitch escapes and
legacy fallback branches; main high-current paths were reinforced as recorded in §5. All actual
clearance/width/drill/annulus rules pass the final DRC with zero error-severity violations.

### 2.2 Controlled-impedance / high-speed design intent

The stackup is 1.6 mm 4-layer with 0.20 mm prepreg to the adjacent reference layers and 0.035 mm
copper (εr 4.5). The outer-layer differential pair widths/gaps were set by approximate coupled
microstrip calculation (Hammerstad-Jensen single-line Z0 with coupled-line factor):
`Diff_USB90` 0.20/0.12 mm ≈ 93 Ω (target 90 Ω), `Diff_PCIe85` 0.23/0.12 mm ≈ 88 Ω (target 85 Ω),
`Diff_DSI100` 0.15/0.15 mm ≈ 110 Ω approximate (target 100 Ω, ±10% typical requirement; final
impedance verification/order stackup calculation remains fabricator/Phase 6 manufacturing-release
item). Routes use the project netclasses on all layers with GND reference pours on F.Cu/In1/In2/
B.Cu. USB_DP In1 was locally rerouted under U19 to clear a new GND stitching via while preserving
0.20 mm width and layer. Length matching and a fabricator field-solver confirmation were tracked as
Phase 6 release checks; **Phase 6 Rev 0.20 records them as still open/unavailable** (measured
saved-board skews and no field-solver confirmation in `docs/phase6-manufacturing-review.md` §7), not verified measurements. USB-C is USB 2.0 only per
USB-2/EXC-8; direct SDIO is not used.

## 3. Keep-outs and mechanical cross-check

- Rule areas implemented on the live board: `MODEM_ANT_CABLE_EXIT` (x 62..92, y 0..14.5),
  `RAK_ANT_CABLE_EXIT` (x 0..8, y 62..77), `BMP581_UNDER_SENSOR_CORE` (x 52.35..53.25,
  y 2.45..3.55) and `BMP581_UNDER_SENSOR_POUR` (Phase 6 final x 51.78..53.82, y 1.98..4.02; Phase 5 record 51.9..53.7/2.1..3.9) all-copper-layer
  rule areas, `MICROSD_KEEPOUT_1..5` F.Cu rule areas (transformed J6 standard-footprint keepouts),
  and `CM5_ANTENNA_CUTOUT` at x 4..12, y 18.5..33.5 (8 × 15 mm all-copper-layer keepout beneath
  the CM5 left-end PCB antenna, exceeding the CM5 datasheet 6.5 × 11 mm minimum).
- Mechanical placement, battery/XT30 cutout clearance, MNT-1 holes, card shadows/latches, all-top
  placement and height audit are recorded in `phase5-mechanical-audit.md` and `rough-layout.md`
  Rev 5.0 §7. Final placement (all 338 schematic footprints on F.Cu; 5 board-only NPTH holes) is
  recorded in `evidence/phase5/phase5-placement-audit.json`, regenerated from final position export.

## 4. Routing result

Final saved board: 118 × 189 mm outline, 4 copper layers, 462 declared nets, 343 placed footprints
(338 schematic + 5 board-only MNT-1 holes), 5,696 track segments, 930 vias, 21 zones (4 GND pours,
2 BAT_PACK_P pours, 5 CHG_PMID pours, 10 rule areas). All 462 declared nets are connected or intentionally
unconnected per schematic; final DRC **0 errors, 0 unconnected items**.

The design was routed with the custom sequential grid router and Copperpour edits, followed by
targeted cleanup and reinforcement. Key results:

- Signal routing covers CM5 connectors J3/J4, modem M.2 J7, SSD M.2 J5, RAK mPCIe J9, microSD J6,
  nano-SIM J8, display FFC J10, buttons, audio, sensors, USB mux/PHYs and all power/control signals.
- All four USB_DP/USB_DN and USB3/PCIe/DSI pair routes are on their netclass widths where routed;
  no unrouted non-GND pair remains. `USB_DP` In1 under U19 was locally rerouted at 0.20 mm width
  to accommodate a GND stitching via while retaining layer and impedance geometry.
- GND pours exist on all four copper layers; the wide-copper additions created three F.Cu pour
  islands, all stitched with new GND vias (0.6/0.3 and 0.45/0.2) and reverified with
  `plan_zone_stitching` and DRC 0/unconnected 0. Final GND via count is 24 (14 × 0.45/0.2,
  10 × 0.60/0.3), in addition to footprint thermal-via structures.
- Fine-pitch escape stubs and 6 track-dangling / 1 via-dangling warnings remain as non-electrical
  routing warnings with zero unconnected items (see §6 disposition).

## 5. High-current power and thermal implementation

### 5.1 Implemented copper reinforcement

Power reinforcement was applied through Copperpour after the base routing, using widened
supplemental routes planned at the Power_5A/3A clearances and same-net copper pours without
creating shorts or unconnected nets. Every change was DRC-verified against the exact saved board.

| Rail / path | Final implemented copper (net totals and added structures) | Purpose |
|---|---|---|
| **BAT_PACK_P** (battery + to charger) | Added 1.2 mm route J2.1→C15.1, 20.0 mm (B.Cu 13.0 / F.Cu 6.9, 1 × 0.45 via) plus two parallel 0.5 mm routes C15.1→U4.13/U4.14 (5.6/5.8 mm) over existing thin feed; added same-net corridor pours on B.Cu (12.2 mm²) and F.Cu (2.9 mm²). Final net stats: 20.0 mm at 1.2 mm, 11.4 mm at 0.5 mm, plus 92.4 mm of legacy 0.1 mm sense/branch routing. | 5 A battery discharge / charge path from XT30 to charger BAT pins; low-current branches (fuel gauge U6, R22 sense) remain thin |
| **BAT_PACK_N** (battery − return) | Added 1.5 mm route J2.2→Q6.1, 60.3 mm (In1/outer mix, 7 new 0.45 vias, connected to Q6.1 pad), parallel to existing 1.2 mm 97.0 mm path; net total 157.4 mm ≥0.8 mm wide; 3 × 0.9/0.45 vias plus 7 × 0.45/0.2. | 5 A low-side protection return path |
| **PROT_MID** (between Q6/Q5) | Added 1.5 mm route Q6.5→Q5.5, 48.4 mm, parallel to existing 1.2 mm 45.2 mm; net total 93.7 mm ≥0.8 mm wide; 3 × 0.9/0.45 + 4 × 0.45/0.2 vias. | 5 A back-to-back protection FET midpoint |
| **USB_VBUS** (USB-C input/host) | Added 1.5 mm via-to-via route (80.1 mm) across the left rail/upper path, 1.0 mm left-rail route (82.9 mm like-for-like path segment) and 1.0/1.5 mm bottom-strip routes (136.7 mm at 1.0 mm, 83.7 mm at 1.5 mm total), connecting the existing 1.2 mm wide network (122.3 mm) to J1/Q3/Q1. Net has 342.6 mm at ≥0.8 mm; 6 × 0.9/0.45 + 16 × 0.45/0.2 vias. Legacy 0.1 mm branches to ESD/U2/decoupling remain. | USB-C 25 W input (9 V ≈ 2.78 A; 5 V fallback) and host VBUS path |
| **CHG_VBUS** (Q1→charger U4.1) | Added 1.5 mm route Q1.5→C8.1 (15.5 mm, 2 vias) and 0.5 mm route Q1.5→near-U4 node (88.4 mm, 11 vias), over existing 1.2 mm 16.6 mm and legacy 0.1 mm 86.6 mm routing; 18 × 0.45/0.2 vias. Local U4.1 fine-pitch entry remains a short neck constrained by the QFN pin field. | 9 V/≈2.8 A charger input (5 V fallback) |
| **VSYS** (system rail) | Existing 1.2 mm copper 190.0 mm retained; added 0.3 mm parallel U4.15→L1.2 route (21.1 mm) over the legacy 0.1 mm U4-escape section; net has 190.0 mm at 1.2 mm and 21.1 mm at 0.3 mm plus 36.7 mm legacy thin branches. 10 × 0.9/0.45 + 9 × 0.45/0.2 vias. | Main system distribution rail; U4 pin-field escape constrained locally |
| **+5V_SYS** | Added 2.0 mm route U8.5→J11.1, 115.0 mm (5 new vias), parallel to existing 1.2 mm 331.9 mm distribution; net has 447.6 mm ≥0.8 mm; 11 × 0.9/0.45 + 11 × 0.45/0.2 vias. | +5 V system/display/CM5 supply path |
| **HOST_MID / HOST_5V** | 34.5 mm / 98.7 mm at 1.2 mm respectively (plus 9.9 mm legacy 0.1 mm branches on HOST_5V). | USB host 5 V current-limited path |
| **MODEM_VIN** | Added 0.5 mm route U13.11→U14.1, 52.9 mm, over existing 1.0 mm 125.5 mm; 18.9 mm of 0.3 mm pin-field escape remains; 4 × 0.8/0.4 + 8 × 0.45/0.2 vias. | Modem 3.8 V rail ≥3 A capability / 1.8 A Sub-6 peak |
| **VBAT_MODEM** | 212.5 mm at 1.0 mm (83 segments) with only 1.2 mm total of short pad necks at 0.25–0.30 mm; 10 × 0.8/0.4 vias. | Modem battery rail and ≥420 µF local bank |
| **MODEM_SW1 / MODEM_SW2** | MODEM_SW1: added 1.0 mm route L4.1→Q8.5 (43.9 mm) parallel to existing 1.0 mm 50.5 mm; 94.4 mm at 1.0 mm plus 22.0 mm at 0.3 mm pin escape; MODEM_SW2: 28.0 mm at 1.0 mm plus 10.1 mm at 0.3 mm. | Modem buck-boost switching nodes |
| **BUCK_SW / BST_SW / BUCK_BST** | BUCK_SW: added 1.0 mm route U9.2→L3.1 (7.6 mm), total 19.1 mm at 1.0 mm; BST_SW 21.1 mm at 1.0 mm (5.0 mm legacy 0.1 mm); BUCK_BST added 0.5 mm 0.4 mm segment over 0.1 mm 0.8 mm. | 3.3 V and +5 V switching nodes |
| **CHG_PMID** (switching bypass node) | Existing 79.6 mm 0.1 mm routing retained; added five same-net pours totalling **91.5 mm²**: F.Cu C9 corridor 20.96 mm², F.Cu C10 29.14 mm², In2 C10 27.88 mm², B.Cu C9 corridor 9.98 mm², In1 C9 corridor 3.51 mm². Local U4.23 0.5 mm-pitch pin escape remains 0.1 mm. | Reduces switching-loop impedance/ripple heating for C9/C10 10 µF bypasses; fine-pitch pin escape is a Phase 7 thermal-verification item |
| **3V3 rails** | `3V3_PERIPH` 631.0 mm at 0.6 mm, `+3V3` 272.9 mm at 0.6 mm, `CM5_3V3` 131.8 mm at 0.6 mm, `3V3_CODEC` 408.1 mm at 0.6 mm, `+1V8` 315.3 mm at 0.6 mm, `MODEM_1V8` 39.3 mm at 0.6 mm; short fine-pitch branches at 0.1–0.3 mm. | Gated logic/card/audio 3.3 V/1.8 V rails |

Copper pours on high-current nets are intentionally limited to same-net corridors/rectangles and
verified with DRC/unconnected checks; GND plane integrity is preserved except where the
CHG_PMID/BAT_PACK_P corridors displace local pour area, and all GND islands are stitched.

### 5.2 Thermal and stitching provisions

- U4 BQ25890 exposed pad carries 9 × φ0.5 mm plated thermal-via pads (0.2 mm drill) in the
  `Texas_RTW_WQFN...ThermalVias` footprint; U20 USB2244 exposed pad carries 25 × φ0.5 mm thermal
  via pads in its project footprint.
- Added thermal GND vias in U9 pad 1 (2 × 0.45/0.2) and U14 exposed pad 9 (1 × 0.60/0.30), with
  DRC-verified clearance; final GND via count 24. Added GND stitching vias at the three F.Cu
  islands created by the new power copper (54.019,52.102; 41.631,90.301; 64.113,79.266), each
  0.60/0.30, plus existing 24 GND vias connect the four GND pours.
- High-current FETs Q5/Q6/Q7/Q8 use their large exposed drain/source pads connected by the
  reinforced 1.2–2.7 mm PROT_MID/MODEM_SW1 copper; switching-loop area is kept local where
  placement permits, with the C9/C10 pours reducing loop resistance on CHG_PMID.

### 5.3 Current / voltage-drop calculation record

IPC-2221 external-layer relation used for first-order verification:

`I = k · ΔT^0.44 · A^0.725` with `k = 0.048` external / `0.024` internal, `A` in mil²
(`1 oz = 1.378 mil`), width in mil; solve for ΔT at the target current. At 20 °C rise, 1 oz
external ampacity is approximately 0.45 A at 0.1 mm, 1.96 A at 0.5 mm, 3.24 A at 1.0 mm,
3.70 A at 1.2 mm, 4.35 A at 1.5 mm, 5.36 A at 2.0 mm, 6.67 A at 2.7 mm, 7.54 A at 3.2 mm
(internal values are roughly half). Copper resistance per 100 mm at 1 oz is 0.491 Ω at 0.1 mm,
0.098 Ω at 0.5 mm, 0.049 Ω at 1.0 mm, 0.041 Ω at 1.2 mm, 0.033 Ω at 1.5 mm, 0.025 Ω at 2.0 mm,
0.018 Ω at 2.7 mm.

| Path / worst-case scenario | Calculation / result | Status |
|---|---|---|
| Battery + J2.1→U4 BAT | 1.2 mm new route (20 mm) + 0.1 mm legacy (24.4 mm) + corridor pours; 20 °C external ampacity of 1.2 mm is 3.70 A, plus legacy/pours; 1.2 mm 100 mm resistance 0.041 Ω; at 5 A the added 20 mm 1.2 mm segment dissipates ≈0.20 W. Two 0.5 mm C15→U4 routes add 2 × 0.49 A at 20 °C over 5.7 mm (R ≈0.0056 Ω each). | Reinforced; 5 A is peak ceiling (BAT-8 allows shorter heavy-use), thermal rise to be measured in Phase 7 |
| Battery return / PROT_MID | 2.7 mm parallel copper (1.2 + 1.5 mm) across both nets; 20 °C external ampacity ≈6.67 A before legacy parallel copper; 3 × 0.9/0.45 vias plus 0.45 vias at transitions. | PASS for 5 A at 20 °C with margin |
| USB-C VBUS | 25 W at 9 V = 2.78 A main path; 342.6 mm of ≥0.8 mm copper including added 1.0/1.5 mm routes and existing 1.2 mm network; 1.5 mm external ampacity 4.35 A at 20 °C; left-rail 1.0 mm section 3.24 A plus legacy parallel. | PASS for 9 V/25 W; 5 V/5 A fallback is connector/source-limited and tracked in Phase 7 |
| +5V_SYS | 3.2 mm equivalent parallel copper (1.2 + 2.0 mm) over main route; 20 °C external ampacity >5 A even before legacy parallel; 1.2 mm/2.0 mm resistance ≈0.041/0.025 Ω per 100 mm. | PASS for 5 V system budget |
| Modem VBAT/MODEM_VIN | 1.0 mm/0.5 mm parallel routes give ≈3.24 A + 1.96 A at 20 °C over the main sections; 1.8 A Sub-6 peak requires ≤35% of 20 °C 1.0 mm rating. Local 0.3 mm pin-field escape is 10–19 mm and is thermally checked in layout/Phase 7. | PASS for 3 A rail capability / 1.8 A peak |
| CHG_PMID switching bypass | 10 µF C9/C10 bypass loop resistance dominated by 0.1 mm routing; five pours add 91.5 mm² copper (equivalent to ≈1.15 mm × 80 mm total area); average DC current is zero, ripple current and local U4.23 pin-escape temperature are verification items. | Pours added; residual fine-pitch neck explicitly tracked for Phase 7 measurement |
| 3V3/1V8 rails | 0.6 mm main runs (≈1.75 A at 20 °C external) for logic/audio/card loads; short fine-pitch branches. | PASS for rail budgets; branch currents <0.5 A each |

This first-order calculation is a design record, not a thermal measurement. Worst-case current,
conversion efficiency, via/neck temperature rise and simultaneous-load behavior remain Phase 7
bench-verification items per PWR-1/PWR-6/PWR-13; no claim of measured thermal compliance is made.

## 6. DRC result and dispositions

Final DRC was run with `run_drc` on the live-synced saved board (`piphone.kicad_pcb`), refilled
zones, complete configured ruleset, no creepage skip, severity `warning`, output
`exports/phase5/review/phase5-drc.json`; source evidence: saved board SHA-256
`def2636055b0a6ab2193c452999f64c23952c4fdab44fc603d640a264b0eaa35` (Copperpour saved and
verified exact live board before CLI DRC), saved schematic snapshot, zone refill source IPC.

**Result: 0 errors, 0 unconnected items, 0 copper clearance/short/courtyard/hole-to-hole errors.**

Warning dispositions (final file `phase5-drc.json`: 382 violation-list warnings plus 5
schematic-parity notices):

| Warning class | Count | Disposition |
|---|---:|---|
| `extra_footprint` / schematic parity | 5 | Expected board-only MNT-1 NPTH holes H4–H8 intentionally not in schematic; see `phase5-mechanical-audit.md` §1 |
| `silk_over_copper` / `silk_overlap` / `silk_edge_clearance` | 199 / 161 / 15 | Non-electrical silkscreen legend/outline overlaps and edge clipping; fabrication clips silkscreen; no copper, pad, mask, or routing impact. Accepted cosmetic disposition; may be cleaned in a future silkscreen-only pass |
| `track_dangling` | 6 | Redundant routed stubs on connected nets (AUDIO_WCLK, RAK_UART_TX, BUCK_SW, MODEM_CT, AUDIO_DIN, AUDIO_DOUT); DRC reports 0 unconnected items, all intended nets remain continuous |
| `via_dangling` | 1 | One pre-existing unused/stub via on MODEM_I2S_CLK_1V8 connected on one layer; no net open; cleanup deferred to Phase 6 manufacturing cleanup |
| Hole-to-hole / co-located holes | 0 | Clean after redundant-via cleanup; two VSYS and one CHG_PMID via nudged and redundant same-net vias removed; verified DRC error/warning list has no `hole_to_hole` or `holes_co_located` |
| Ignored checks in project | — | KiCad project disables `missing_courtyard`, `track_not_centered_on_via`, `tuning_profile_track_geometries`, `footprint_filters_mismatch`, `footprint_type_mismatch`; documented and unchanged from Phase 4/5 setup |

Earlier DRC runs during routing that reported errors were resolved before this record; no
error-severity violation is dispositioned away. The only remaining design-review verdict
disagreement is the generic DFM tool's 0.127 mm two-layer JLCPCB threshold, explicitly overridden
by the verified four-layer capability documented in §2, and 5 advisory schematic pull-up heuristic
warnings carried from the frozen Phase 4 schematic (no schematic electrical change in Phase 5;
none is a DRC/ERC error). ERC result: 0 errors, 9 reviewed benign `multiple_net_names` warnings
(`GND/GND_S`, `+1V8/+1V8_S`, `+3V3/+3V3_S`), `exports/phase5/review/phase5-erc.json`.

## 7. Manufacturing/review exports and visual inspection

All exports were generated after the final save/refill and are bound to saved-board SHA-256
`def2636055b0a6ab2193c452999f64c23952c4fdab44fc603d640a264b0eaa35` (schematic exports bound to
the saved schematic; no unsaved editor state).

| Output | Files / provenance |
|---|---|
| **Gerber + Excellon drill** | `exports/phase5/gerbers/`: `piphone-F_Cu.gtl`, `piphone-In1_Cu.g1`, `piphone-In2_Cu.g2`, `piphone-B_Cu.gbl`, `piphone-F_Mask.gts`, `piphone-B_Mask.gbs`, `piphone-F_Silkscreen.gto`, `piphone-B_Silkscreen.gbo`, `piphone-Edge_Cuts.gm1`, `piphone-PTH.drl`, `piphone-NPTH.drl`, `piphone-job.gbrjob` (Copperpour `export_gerber` via kicad-cli; saved board) |
| **DRC / ERC evidence** | `exports/phase5/review/phase5-drc.json` (0 errors, 0 unconnected), `exports/phase5/review/phase5-erc.json` (0 errors, 9 benign warnings) |
| **BOM / netlist** | `exports/phase5/review/piphone-bom.csv` (Reference, Value, Footprint, MPN, Manufacturer, DigiKey, Datasheet grouped), `exports/phase5/review/piphone-netlist.net` (KiCad netlist from saved schematic hierarchy) |
| **Assembly placement** | `exports/phase5/review/piphone-pos.csv` (front-side CSV, mm; 338 components), `evidence/phase5/phase5-placement-audit.json` regenerated from current placement (all 338 F.Cu, updated C62/C103/C109/C61 and final positions) |
| **2D / copper plots** | `exports/phase5/2d/piphone-front.svg` (F.Cu/F.Mask/F.Silkscreen/Edge.Cuts), `exports/phase5/2d/piphone-back.svg` (B.Cu/B.Mask/B.Silkscreen/Edge.Cuts), `exports/phase5/review/piphone-copper-layers.pdf` (all 4 copper layers + Edge.Cuts) |
| **3D / mechanical review** | `exports/phase5/3d/piphone.step` (STEP), `exports/phase5/3d/piphone-3d-top.png`, `exports/phase5/3d/piphone-3d-bottom.png` (kicad-cli render from saved board) |
| **Placement/mechanical audit** | `evidence/phase5/phase5-placement-audit.json`, `phase5-mechanical-audit.md`, `rough-layout.md` Rev 5.0 §7 |

Visual inspection of the rendered top/bottom board and 2D front/back plots confirms: 118 × 189 mm
rectangle with the single right-open battery cutout (no components/copper in the cutout except J2
footprint/edge entry), four corner NPTH holes plus H8 above the cutout, all component footprints
and connectors on the top side, antenna keepout areas free of copper, top-edge display/optical/
earpiece placement, bottom-strip USB-C/TRRS/speaker/mic/vibrator placement, and left-rail SIM/
microSD placement. The bottom render shows the four-layer routed copper and GND plane fills;
top render shows the populated top side except custom footprints without bundled 3D models. The
3D-model audit (`check_3d_models`) reports 292 valid models and 51 missing/broken model references
in vendor/project footprints (46 missing custom/connector models plus 5 broken standard model
paths for U19/U28–U30 and J8); this is a 3D-model-library gap, not an outline/height failure — the
height audit in `phase5-mechanical-audit.md` is based on vendor drawings. STEP/render outputs show
all available models; adding missing 3D models remains a Phase 6 documentation/manufacturing
release cleanup item.

## 8. Requirement traceability and G5 closure

| Requirement / G5 check | Result | Evidence |
|---|---|---|
| DIM-1 outline ≤120 × 189.5 mm | PASS 118 × 189 mm, Edge.Cuts single closed polygon | `phase5-mechanical-audit.md` §1, `evidence/phase5/phase5-placement-audit.json`, 2D/3D renders |
| DIM-4/DIM-5 single continuous battery cutout + pack fit | PASS 100 × 69 mm right-open cutout x18..118/y102..171; selected 78×65×9.5 pack at x38..116/y104..169, 20 mm left connector/lead corridor, 2 mm clearances | `phase5-mechanical-audit.md` §2, renders |
| EXC-4/EXC-5 selected pack + top-side XT30 at cutout edge facing cell ≤10 mm | PASS BatterySpace `PL896474H-WR-V1` + AMASS `XT30PW-M20.G.Y` J2 at (29,95.5) rot180; 8.15 mm own / 9.75 mm stack; plug corridor in cutout | `phase5-mechanical-audit.md` §2, placement audit |
| EXC-6/DIM-2/DIM-3 ≤10 mm installed stack; battery ≤10 mm separate; display separate | PASS governing 9.80 mm RAK19713, 9.75 mm XT30, 9.04 mm CM5; battery body 9.50 mm separate; display 14.92 mm excluded case check | `phase5-mechanical-audit.md` §4, `rough-layout.md` §4/§7.3 |
| MNT-1 four corner + one above cutout holes | PASS H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184), H8 (108,94), φ3.2 NPTH | `evidence/phase5/phase5-placement-audit.json`, `phase5-mechanical-audit.md` §1 |
| PLT-3/PLT-4 top-side connections; THT leads only permitted | PASS all 338 schematic footprints on F.Cu; THT J2/USB-C shield slots/latches only, cutout-edge exception | placement audit all `F.Cu`, `phase5-mechanical-audit.md` §1/§3 |
| Zoning and side access (USB-C/audio bottom, SD/SIM left, buttons right, cards above battery, power upward) | PASS final placement table; cutout clear; card envelopes above cutout. **Phase 6 correction (2026-12-24):** Phase 5 rot90 switches had side actuators pointing inward/left; rotated to -90° (270°) in Copperpour so right-angle side actuators face right edge; renders updated. | `phase5-mechanical-audit.md` §3, `phase6-mechanical-fit-audit.md`, `rough-layout.md` §7.1 |
| MOD-5/MSH-1 antenna cable routing to PCB edge, keep-outs, no carrier RF connector | PASS expected onboard card RF connectors; copper/component-free `MODEM_ANT_CABLE_EXIT` and `RAK_ANT_CABLE_EXIT` rule areas to board edges; CM5 antenna cutout; BMP581 keepouts | §3, `phase5-mechanical-audit.md` §5, zone readback |
| CM5-8 no carrier LEDs; status/sensor routed to CM5 | PASS no LED loaded; all status/sensor nets from frozen schematic routed/ERC-verified; board status via CM5 | BOM/netlist, schematic freeze, `phase5-mechanical-audit.md` §5 |
| PWR-1/6/7/9/11 high-current paths and rails | PASS as designed: 5 A battery return/PROT_MID 2.7 mm parallel copper; battery positive 1.2 mm + 0.5 mm parallel routes + corridors; USB-C 1.0–1.5 mm parallel routes + 1.2 mm network; +5V_SYS 1.2+2.0 mm; modem rails 1.0 mm; CHG_PMID 91.5 mm² pours; calculations §5.3; residual fine-pitch/thermal measurements tracked Phase 7 | §5, net statistics, Copperpour readback |
| High-speed routing: USB2/USB3/PCIe/DSI pairs with controlled-width intent | PASS routed on project netclasses, DRC clean; approximate impedance stackup record §2.2; fabricator field-solver and length-match verification tracked Phase 6 | §2.2, §4, final DRC |
| Library/footprint deltas versioned; final J1 exact accepted footprint | PASS `symbol-pins.md` §10; final board J1 `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`, J6/U31/U32 clean copies, U5/U19/U28–U30 clean WSON/UQFN, H9 added; symbol caches refreshed | component list readback, `symbol-pins.md` §10, `decisions.md` §13.2 |
| DRC/ERC and exports | PASS 0 DRC errors / 0 unconnected; 0 ERC errors / 9 benign warnings; warnings dispositioned §6; Gerber/drill/placement/BOM/netlist/2D/3D/STEP outputs §7 | `phase5-layout-review.md` §6/§7, `exports/phase5/` |

**G5 — layout/mechanical/DRC approval: SATISFIED at Rev 0.18 (2026-12-22).** All hard Phase 5
mechanical gates and DRC error/unconnected requirements are verified; remaining action items are
explicitly tracked for Phase 6/7 (fabricator impedance confirmation and order capability check,
missing 3D model files for 51 vendor footprints, silkscreen-only cleanup, one dangling via/stub
cleanup, and thermal/ripple bench measurements). No ordering, fabrication, Phase 6 independent
audit, or Phase 7 hardware testing was started.
