# PiPhone carrier PCB — Phase 5 mechanical, placement, and height audit

**Status:** Rev 0.18 · 2026-12-22 · Design inputs: `requirements.md` Rev 1.4, `rough-layout.md`
Rev 5.0, `decisions.md` §13 · Evidence basis: saved/live `piphone.kicad_pcb` (343 placed
footprints: 338 schematic components including added mechanical latch H9 + 5 board-only MNT-1
mounting holes) read back through Copperpour; component/courtyard geometry and selected-part
height records in `rough-layout.md` §4.2.

All carrier components and connection points are on the **top side (F.Cu)** except the
EXC-5/PLT-4 battery/UBS-C through-hole leads and the board mounting holes. Coordinates use the
board origin at the upper-left corner, X right 0..118 mm, Y down 0..189 mm.

## 1. Board outline, stackup, and MNT-1 holes

| Item | Verified value | Requirement |
|---|---|---|
| Outline | Single closed Edge.Cuts polygon `(0,0)→(118,0)→(118,102)→(18,102)→(18,171)→(118,171)→(118,189)→(0,189)→(0,0)`; **118 × 189 mm** | DIM-1 (≤ 120 × 189.5 mm) |
| Stackup | **4 copper layers** (F.Cu, In1.Cu, In2.Cu, B.Cu), **1.6 mm**; copper 0.035 mm each; prepreg 0.2 mm / core 1.04 mm / prepreg 0.2 mm, FR4 εr 4.5, tanδ 0.02 | Phase 5 design choice; DIM-1/2 |
| Battery cutout | Single continuous right-open cutout **100 × 69 mm**: x 18..118, y 102..171; opens at right board edge x=118 | DIM-4, DIM-5, EXC-4, EXC-5 |
| Mounting holes (MNT-1) | Five NPTH **φ3.2 mm** M3 holes (`MountingHole:MountingHole_3.2mm_M3`): H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184), H8 (108,94). H8 is above the cutout between cutout midpoint x=68 and far right edge x=118. Courtyard keepout radius 3.45 mm; no component overlaps. | MNT-1 |

The four corner holes H4/H5/H6/H7 and full-width 18 mm bottom strip provide the chassis
hold-down/flanking structure for the bottom USB-C/audio strip; the USB-C receptacle additionally
uses four through-hole shield slots for insertion/removal retention.

## 2. Battery cutout, selected pack, and XT30 connector

- **Selected stock pack:** BatterySpace `PL896474H-WR-V1`, 78 × 65 × 9.5 mm, 5000 mAh,
  continuous 5 A/15 W, factory XT30U-F plug, 18 AWG leads (3 in; ≥ 1 in required / 2 in
  preferred).
- **Cutout clearance envelope:** cutout is 100 × 69 mm. The 78 × 65 mm pack body envelope is
  placed at **x 38..116, y 104..169**, giving 20 mm clear corridor on the left side inside the
  cutout (x 18..38) for the mating XT30 plug, cable bend/strain relief, and lead routing; 2 mm
  right margin to the open edge; 2 mm top and 2 mm bottom clearance (4 mm total vertical
  clearance) for assembly/swelling; the right side is open to the board edge. Pack thickness
  9.5 mm ≤ 10 mm passes the separate battery-body check (EXC-6).
- **Carrier connector J2:** AMASS `XT30PW-M20.G.Y`, top-side at the cutout top edge facing the
  cell: centered at **(29, 95.5), rotation 180°**. Body envelope x 22.025..35.975,
  y 88.5..101.8; the mating face faces the cutout (+Y) at y≈101.8, 0.2 mm from the cutout edge.
  Four through-hole pads occupy (29±2.5, 93.0) and locating NPTH holes at (29±5.5, 98.0), all
  fully on board with > 3 mm clearance to the cutout edge. The mating XT30U-F plug and flexible
  battery leads enter the cutout's left corridor (x 18..38) clear of the pack body at x ≥ 38.
  Connector own height **8.15 mm → 1.6 + 8.15 = 9.75 mm** stack ≤ 10 mm (EXC-5); direct-mount
  stack check also 9.75 mm. No copper, components, or routing occupy the cutout except this
  EXC-5 battery-interface corridor/plug overhang; J2's body/pads remain on board material.

## 3. Final zoning and key mechanical placements

| Zone | Placement |
|---|---|
| **Bottom strip (y 171..189)** | USB-C J1 at **(59, 185.3)** (x=59 bottom-centre; body front flush at bottom edge y=189, opening downward); TRRS J12 at **(22, 180.5)** rot90 (bottom-left, barrel at bottom edge); speaker SPK2 at **(85, 180.3)** rot90; main/secondary MEMS mics U31 (97,179.5) and U32 (104,179.5) beside speaker; vibrator M1 at **(42, 180)** with top-side gold-contact footprint (no cutout); USB2244 U20 at (31.8,175.5) and crystal Y1 (31.5,183.5); USB-PD/ESD/charger-input circuitry clustered around J1 above it. Bottom strip height 18 mm, full width. |
| **Left rail (x 0..18, y 102..171)** | Nano-SIM J8 at **(10.0, 113.0)** rot270 (card opening left, body x 0.31..15.46, y 106.02..118.02); microSD J6 at **(8.9, 153.0)** rot270 (opening left, body x 0.02..17.72, y 145.18..160.88). Both card slots are side-accessible from the left edge; the central rail gap y≈118..145 carries power routing up from the bottom strip to the power band. |
| **Power band (above cutout, y ≈ 86..102)** | J2 at left cutout corner (29,95.5); main inductors L1 (48,93), L4 (66,93), L3 (79,92), L2 (90,92); U4 charger (43,80.8), U13 modem buck-boost (68,81), U8 +5V boost (99,92), U9 3.3 V buck (79,83.5); remaining power passives/ICs clustered around their anchors and under the RAK card shadow where low-profile; power flow converges into the power band and then upward into the card area. H8 at (108,94) is kept clear. |
| **Card area (above cutout, y < 102)** | CM5 module body envelope **x 4..59, y 10..50** (55 × 40 mm landscape): J3 (29,13) and J4 (29,47), both rot 0, connector centres 34 mm apart matching the official CM5 connector geometry; under-module component heights ≤ 2.5 mm. M.2 Key B cellular modem J7 at **(77, 70)** rot180 with H2 latch at (77,19) rot180 and card shadow x 62..92, y 18..70. M.2 Key M 2230 SSD J5 at **(105, 48)** rot180 with H1 latch at (105,19) rot180 and card shadow x 94..116, y 18..48. Mini-PCIe RAK19713 J9 at **(55, 69.5)** rot270 with its card shadow x 4..55, y 54.5..84.5 and **dual latches H3 (8.9,59.45) and H9 (8.9,83.65)** rot180. All four card connections/card envelopes are above the battery cutout (y < 102). |
| **Right edge (above cutout)** | Four E-Switch TL3340 right-angle side-actuated buttons at x=115.9, y=60 (SW3 volume-up), 71 (SW4 volume-down), 82 (SW1 lock/power), 93 (SW2 boot/recovery). **Phase 6 correction (2026-12-24):** the Phase 5 placement was rot90, which put the side actuator on the inward/left side; verified against footprint/STEP geometry and rotated to **-90° (270°)** so actuators/plungers face the right board edge (+X, x≈117.7, 0.3 mm inside edge x=118) for separate case side buttons. H8 at (108,94) remains clear; signal pads at x=116.8. |
| **Top edge (y 0..7)** | Display FFC J10 at **(26, 4.4)** rot180 (opening at top edge, bottom-contact); display power header J11 at **(41, 2.1)** rot180 preserving 5 V / NC centre / GND; VCNL4040 U17 at **(49.2, 3.0)** at top edge with unobstructed optical apertures; BMP581 U18 at **(52.8, 3.0)** with vent/no-copper keep-out; BNO086 IMU U16 at **(59.5, 6.0)** outside module/card shadows and away from inductors/motor; earpiece SPK1 at **(100.5, 3.3)** near top edge. |
| **Antenna cable exit corridors** | Modem card antenna end at y=18 routes upward through the component-free/copper-keepout corridor **x 62..92, y 0..14.5** to the top board edge. RAK card antenna end at x=4 routes left through the component-free/copper-keepout corridor **x 0..8, y 62..77** to the left board edge. Both corridors are rule-area copper keep-outs on F.Cu/In1.Cu/In2.Cu/B.Cu (no traces, vias, pads, or pours); no carrier RF connector is added, per requirements MOD-5/MSH-1 Rev 1.4. |
| **CM5 wireless antenna** | CM5 module antenna end is at the left end of the module body (x=4, left board edge; wireless cutout in CM5 Figure 4 is 6.5 mm wide × 11 mm high at module x 0..6.5, y 10.5..21.5 from module top-left = board x 4..10.5, y 20.5..31.5). The left end x 0..18, y 10..50 has no components. An all-copper-layer rule area `CM5_ANTENNA_CUTOUT` at **x 4..12, y 18.5..33.5 (8 × 15 mm target)** removes ground planes/copper beneath the antenna per CM5 datasheet §4.1.2 (minimum 6.5 × 11 mm; no metal directly beneath; ≥10 mm keep-away around antenna where enclosure allows); the module U.FL is on the module itself (no carrier RF connector). |

## 4. Installed-height audit (DIM-2/DIM-3, EXC-6; datum = carrier PCB bottom 0.00 mm)

Carrier PCB = 1.60 mm. All directly installed top-side components satisfy stack ≤ 10.00 mm:

| Installed assembly / component | Above PCB (mm) | Stack from PCB bottom (mm) | Margin to 10.00 mm | Note |
|---|---:|---:|---:|---|
| **RAK19713 in mini-PCIe H4.0 socket** | 4.0 socket + 4.2 card | **9.80** | 0.20 | Governing stack; card/socket seating verified to drawing envelope |
| **XT30PW-M20.G.Y battery connector** | 8.15 | **9.75** | 0.25 | EXC-5 cutout-edge location; mating plug corridor accounted |
| **CM5 + 2 × 10164227-1004A1RLF** | 7.44 official assembled | **9.04** | 0.96 | Official CM5 mounted height; 2.5 mm under-module clearance enforced |
| Mini-PCIe dual latches H3/H9 (119A-LATCH-40) | 7.00 | 8.60 | 1.40 | Both latches placed |
| M.2 latches H1/H2 (123A-30L1) | 5.70 | 7.30 | 2.70 | Modem + SSD |
| SSD in M.2 Key M H3.0 | 3.0 + 2.23–2.5 | 6.83–7.10 | ≥2.90 | Kingston 2.3 mm card |
| Modem in M.2 Key B H3.0 | 3.0 + 2.3 | 6.90 | 3.10 | SIM8260G-M2 |
| TRRS jack J12 | 4.50 | 6.10 | 3.90 | Bottom-left edge |
| Inductors L1/L4 (IHLP-5050) | 3.50 | 5.10 | 4.90 | Power band |
| Inductors L2/L3 (XAL7030) | 3.10 | 4.70 | 5.30 | Power band |
| USB-C J1 | 3.31 | 4.91 | 5.09 | Bottom-centre edge; shell THT slots |
| Buttons SW1–SW4 | 3.40 | 5.00 | 5.00 | Right edge |
| Vibrator M1 | 3.40 (conservative spring ref) | 5.00 | 5.00 | **Superseded by Phase 6 Rev 0.20:** Phase 6 adopted worst-case envelope 5.30 mm (nominal 4.50 mm), ENIG/no-paste manual install; see `docs/phase6-mechanical-fit-audit.md` and `exports/phase6/assembly/m1-retainer-specification.md` |
| Speaker SPK2 / earpiece SPK1 | 3.00 | 4.60 | 5.40 | Bottom strip / top edge |
| M.2 sockets J5/J7 (bare) | 3.00 | 4.60 | 5.40 | |
| Largest passives (1210) | 2.80 | 4.40 | 5.60 | |
| Display FFC J10 / power header J11 | 2.00 / 2.50 | 3.60 / 4.10 | ≥5.90 | Top edge |
| MEMS mics U31/U32 | 0.95 | 2.55 | 7.45 | Bottom strip; acoustic ports |
| **Battery body in cutout (excluded from carrier stack)** | 9.50 thick | **9.50** separate check | 0.50 | ≤ 10 mm battery thickness (BAT-5) |
| Case-mounted display body (excluded) | 14.92 depth | separate case/chassis check | — | DIM-6/EXC-6 |

The complete installed carrier-hardware stack is therefore governed by RAK19713 at **9.80 mm**,
with 0.20 mm margin below the 10.00 mm hard limit. Under-shadow height limits were enforced in
placement: ≤2.5 mm under CM5 (2.5 mm clearance), ≤2.5 mm under modem/SSD card shadows (3.0 mm
socket clearance), and ≤3.2 mm under RAK card shadow (4.0 mm socket clearance); no shadow-height
violations were found in the placement audit. Component lead protrusion below the carrier PCB is
limited to the allowed through-hole parts (USB-C/XT30/latches); all are mounted top-side with
tails/latches ≤ 1.00 mm below the bottom face where through-hole construction is used, per
PLT-4.

## 5. Sensor, haptic, optical/vent, and keep-out checks

- **OPT-1 / VCNL4040 U17:** at top edge (49.2, 3.0), 2.0 × 4.0 mm body; apertures face outward
  at top edge with no overlying component; local 22 Ω/0.1 µF/2.2 µF components clustered nearby.
- **BAR-1 / BMP581 U18:** at top edge (52.8, 3.0), 2 × 2 mm; the Phase 5 1.8 × 1.8 mm rule area
  was **superseded in Phase 6 Rev 0.20** by full-body all-copper-layer pour keepout
  `BMP581_UNDER_SENSOR_POUR` (x 51.78..53.82, y 1.98..4.02) plus `BMP581_UNDER_SENSOR_CORE`,
  removing the prior under-sensor via/interior 3V3/SCL routing; only pad landings and radial
  fanout tracks remain. Vent path to ambient remains a Phase 7 enclosure check
  (`docs/phase6-mechanical-fit-audit.md`).
- **IMU-1 / BNO086 U16:** at (59.5, 6.0), away from the M1 vibration motor, power inductors
  (L1–L4 at y ≥ 86), and battery/current paths; rigid F.Cu placement, axes aligned with board
  X/Y/Z; no ferrous/magnetic parts placed adjacent.
- **HAP-1 / M1 + DRV2605 U33:** M1 top-side spring-contact pads at (42,180) with no PCB cutout;
  DRV2605 driver placed nearby near the bottom/audio control cluster; height 5.00 mm stack (Phase 6 supersedes to 5.30 mm worst-case envelope (nominal 4.50 mm) and adds ENIG/no-paste/retainer specification).
- **Antenna keep-outs:** three rule areas implemented on all copper layers:
  `MODEM_ANT_CABLE_EXIT` (x 62..92, y 0..14.5), `RAK_ANT_CABLE_EXIT` (x 0..8, y 62..77), and
  `BMP581_UNDER_SENSOR`; microSD footprint embedded keep-outs were converted to five board
  rule areas `MICROSD_KEEPOUT_1..5` on F.Cu around J6 (same local rectangles transformed by
  J6's 270° rotation). The CM5 antenna ground cut-out is added in the copper-zone/keepout stage
  under the left end of the CM5 module.

## 6. Versioned Phase 5 footprint/library notes

- **Affected standard footprints corrected for KiCad 10 debug assertion:** U5/U19/U28/U29/U30
  use project-local `WSON-6_1.5x1.5mm_P0.5mm_clean` and
  `Texas_UQFN-10_1.5x2mm_P0.5mm_clean` copies with the pin-1 `fp_poly` marker closed with three
  unique vertices (identical pads/graphics/courtyard/3D model); this removed the
  `SHAPE_POLY_SET` non-closed-outline assertion during schematic-to-PCB sync.
- **J6 microSD:** project-local `microSD_HC_Hirose_DM3AT-SF-PEJM5_clean` copy identical in
  pads/graphics/courtyard/3D model, with embedded footprint keepout zones removed so Specctra
  DSN export is possible; equivalent keepouts are board rule areas. Symbol/schematic footprint
  updated through Copperpour.
- **U31/U32 MEMS microphones:** project-local `MIC-SMD_CMM-2718AB-38308-TR_clean` retains the
  φ0.50 acoustic NPTH port and pads 1–3 exactly and replaces the single custom segmented GND
  pad 4 arc-ring with four standard SMD rect pads numbered 4 on the same r=0.575 mm ring
  (0.70 × 0.25 mm top/bottom, 0.25 × 0.70 mm left/right) preserving the segmented GND ring
  function while eliminating unsupported custom-pad geometry for DSN export.
- **H9 added:** the selected ATTEND `119A-LATCH-40` dual-latch arrangement requires two latch
  pieces per mini-PCIe card; the frozen schematic contained only H3. Mechanical latch H9 was
  added to `meshtastic.kicad_sch` through Copperpour (same accepted 0-pin symbol/footprint/MPN
  fields) and synced to the board, bringing schematic components to 338 (337 electrical + 1
  mechanical; plus 5 board-only mounting holes = 343 footprints).
- **Final J1/library verification:** USB-C J1 is the accepted standard
  `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` footprint (read back
  after final sync/routing); cached library symbols were refreshed through Copperpour; final ERC
  has 0 errors / 9 benign rail-alias warnings and final board DRC has 0 errors / 0 unconnected
  items. The final placement audit (`evidence/phase5/phase5-placement-audit.json`) confirms all 338 schematic
  footprints on F.Cu and the 5 board-only mounting holes at H4–H8.
- **3D model audit:** `check_3d_models` reports 292 footprints with valid 3D models and 51
  missing/broken model references in existing vendor/project footprints (custom connector/IC
  models and missing library model paths for U19/U28–U30/J8); the STEP/3D renders include all
  available models and the height audit in §4 is based on vendor drawings. Adding missing 3D
  models is a Phase 6 documentation/manufacturing-release cleanup item; no outline, cutout,
  placement or height check depends on a missing model.

## 7. Acceptance summary

| Requirement / check | Result | Evidence |
|---|---|---|
| Outline ≤ 120 × 189.5 mm | PASS 118 × 189 mm | Edge.Cuts readback, stackup readback |
| Single right-open battery cutout, pack fit/clearance | PASS 100 × 69 mm; 78 × 65 pack at x 38..116/y 104..169 with left 20 mm connector/lead corridor, 2 mm right margin, 2 mm top/bottom | Cutout/render readback |
| XT30 top-side at cutout edge facing cell, ≤10 mm | PASS J2 (29,95.5) rot180, 9.75 mm stack; plug corridor in cutout | Placement/pad readback |
| MNT-1 four corner + one above cutout holes | PASS H4–H8 φ3.2 NPTH | Footprint list/pad readback |
| Top-side connections | PASS all components F.Cu; only permitted THT/edge overhang | Component list layer check |
| Zoning: USB-C/audio bottom; SD/SIM left; buttons right above cutout; cards above battery; power upward | PASS | Placement table/render |
| Four card interfaces above battery + mechanical latches | PASS CM5 J3/J4, modem J7/H2, SSD J5/H1, RAK J9/H3/H9; card envelopes y < 102 | Placement/geometry audit |
| Antenna cable routing to PCB edge & keepouts | PASS modem top corridor, RAK left corridor; copper rule areas; no carrier RF connector | Rule-area list/readback |
| All direct hardware ≤ 10.00 mm stack; battery ≤10 mm; display separate | PASS governing 9.80 mm; battery 9.50 mm | Height table above |
| Optical/vent/magnetic/haptic/keep-out constraints | PASS placements and keep-outs recorded | §5 above |
| Top-side/no-LED rule | PASS no LED part loaded; CM5 software indication via schematic CM5-8 | BOM/netlist |
| Final DRC/ERC and 3D review disposition | PASS DRC 0 errors / 0 unconnected, ERC 0 errors / 9 benign warnings; 3D model gaps documented (292 valid/51 missing-or-broken references, not height evidence) | `phase5-layout-review.md` §6–§7, `exports/phase5/review/phase5-drc.json`, `exports/phase5/review/phase5-erc.json`, `exports/phase5/3d/` |
