# PiPhone carrier PCB — Phase 6 manufacturing hardening, bring-up, and release review

**Status:** Rev 0.20 post-audit corrections (2026-12-24 user antenna/switch/render/scope corrections; fresh independent read-only audit ACCEPTED for design/package readiness; G6 awaits explicit user release approval) · 2026-12-24 · Requirements baseline:
`requirements.md` **Rev 1.5** (user-approved 2026-12-23 DIM-4 exception for two R3 antenna
cable-relief notches; no other requirements changes). Final saved board:
`piphone.kicad_pcb` SHA-256
`69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`.
Schematic project: `schematics/piphone.kicad_pro` / `schematics/piphone.kicad_sch` hierarchy.
Inputs: `requirements.md` Rev 1.5, `docs/roadmap.md`, `docs/decisions.md`,
`docs/phase5-layout-review.md`, `docs/phase5-mechanical-audit.md`, `docs/rough-layout.md` Rev 5.0,
`docs/symbol-pins.md`. All KiCad/schematic/library modifications were made through Copperpour MCP
tools; KiCad source files were never hand-edited.

## 1. Scope and source discipline

Phase 6 hardened the Phase 5 carrier PCB for manufacturing, added the user-approved antenna
cable-relief edge notches, added bring-up test points throughout the board (now **56** after the
CM5 CC diagnostics TP55/TP56), implemented the user-selected USB-C host-mode hardware CC role
switch (C3), corrected the audited mechanical/antenna/BOM/package/documentation findings, selected
flat antennas for the case-recess layout, verified device fit and under-device clearance, produced
production and installed-device renders, generated the complete manufacturing package including
fabrication/assembly/provisioning notes and paste layers, performed the approved-source recheck
record, and recorded the independent fresh-context audit history. The fresh independent read-only
audit of the final 2026-12-24 corrected snapshot returned ACCEPTED for design/package readiness
(no Critical/Major findings; three minor doc/evidence clarifications applied); no fabrication or
ordering has been performed. Subsequent fresh-context audits and corrections are recorded in §3.2 and §10
(including Q14 OTG_ID gating, ADG1436 truth-table/SEL-2 evidence, source-during-host limitation,
M1 retainer arithmetic, GNSS combo antenna, revision metadata and minor docs). On 2026-12-24 the
user directed that antennas may lie over the battery cutout and must avoid all five MNT-1 mounting
holes, switched the right-angle side buttons to face the right edge, requested render corrections,
and clarified that **case design/fabrication is a separate function/project**. External sourcing,
fabricator impedance, M6 skew and Phase 7 hardware evidence remain unavailable.

## 2. Requirements change — Rev 1.5 DIM-4 exception (user-approved 2026-12-23)

`requirements.md` DIM-4 was amended only for the explicitly approved two antenna cable-relief edge
notches; all other requirements remain unchanged. The approved geometries are unchanged from the
initial Phase 6 package:

- **Top-edge modem cable-relief notch:** semicircular **R3.0 mm** edge relief centered **(77.0, 0.0)**,
  6.0 mm mouth (x 74.0..80.0), 3.0 mm deep (deepest point y = 3.0), inside
  `MODEM_ANT_CABLE_EXIT` x 62..92, y 0..14.5.
- **Left-edge RAK/LoRa cable-relief notch:** semicircular **R3.0 mm** edge relief centered
  **(0.0, 69.5)**, 6.0 mm mouth (y 66.5..72.5), 3.0 mm deep (deepest point x = 3.0), inside
  `RAK_ANT_CABLE_EXIT` x 0..8, y 62..77.

Both are open-edge cable reliefs only; they contain **0 tracks, 0 vias, 0 pads** and do not relax
DIM-1 (118 × 189 mm outline remains), DIM-2, or the single battery cutout requirement. Edge.Cuts
readback on the final board: 12 shapes (10 lines + 2 arcs) in one closed contour. Requirements/
changelog synchronized (Rev 1.5 / Rev 0.20). A direct user direction (2026-12-23) additionally
clarified that the flat antennas are mounted in the **case recess beneath the PCB** at a negative
datum and do not count in the carrier PCB 10.00 mm installed-height calculation; the PCB must
account for a thin **0.1 mm film or air gap** insulating antennas from the PCB, and the PCB is
**not** altered for antenna thickness (see §5 and `docs/phase6-mechanical-fit-audit.md` §4–5).

**2026-12-24 user directions and scope boundary:** antennas **may be placed over the battery
cutout area** (the prior no-battery-overlap constraint is removed); all antenna bodies must avoid
the **five MNT-1 mounting screw holes H4–H8** (all clear, min 6.0 mm at H8/ANT2); SW1–SW4 are
right-angle side-actuated switches rotated so their actuators face the right board edge; render
corrections route cellular cables through the top notch from their device connectors and show
antennas originating at the modem/RAK devices; and the **PiPhone case design and fabrication plan
is a separate function and separate project** from this carrier PCB project (carrier package
contains interface handoff only).

## 3. Final saved board summary and checks

| Item | Final value / evidence |
|---|---|
| Board file | Root `piphone.kicad_pcb`, SHA-256 `69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de` |
| Outline/stackup | 118 × 189 mm, 1.60 mm, 4 copper layers (F.Cu/In1.Cu/In2.Cu/B.Cu), ENIG finish, impedance-controlled stackup (0.20/1.04/0.20 mm FR4, εr 4.5, tan δ 0.02); single right-open battery cutout x 18..118, y 102..171; two approved R3 edge notches |
| Footprints / nets | **403 footprints** (338 original schematic components incl. M1/H9 + 4 new CC role-switch components U35/R99/R100/C160 + **56** bring-up test-point symbols/footprints + 5 board-only MNT-1 mounting holes H4–H8); **470 board nets** (471 including no-net code 0); all component footprints on F.Cu |
| Copper/routing | **5,840 track segments**, **942 vias**, **21 zones** (GND pours/stitching, battery/power corridors, 10 rule areas); title block revision **0.20** (2026-12-23) |
| Phase 6 schematic files changed | 54 TP symbols from initial Phase 6 + new TP55/TP56 on `cm5.kicad_sch`; U35 `ADG1436YRUZ`, R99/R100 22 kΩ, C160 100 nF, R51 1 kΩ and gated `HOST_GATE_DRV`/raw `USB_HOST_EN` wiring on `power.kicad_sch`; project symbol `piphone:ADG1436YRUZ` in `piphone.kicad_sym`; M1 manual-install metadata on `cm5.kicad_sch`; all 8 sheets BOM-enriched with Datasheet/DigiKey fields |
| Final DRC (project run against `schematics/piphone.kicad_pcb` symlink with project rules and schematic parity) | **0 errors / 0 unconnected**; **418 warnings**: 413 board violations (`silk_edge_clearance` 15, `silk_over_copper` 199, `silk_overlap` 199) + 5 `extra_footprint` parity warnings for board-only H4–H8. No dangling tracks/vias, no co-located holes, no clearance/mask/items-not-allowed errors. Evidence: `exports/phase6/review/phase6-drc.json` |
| Final ERC (saved schematic hierarchy, `kicad-cli sch erc --format json --severity-all`) | **0 errors / 9 warnings**, all pre-existing benign `multiple_net_names` rail-alias warnings (`GND`/`GND_S`, `+1V8`/`+1V8_S`, `+3V3`/`+3V3_S`). Evidence: `exports/phase6/review/phase6-erc.json` |
| GND plane connectivity | GND pours via existing stitching; DRC 0 unconnected; TP15/TP16 GND pads in F.Cu pour; U18/U35/C160 ground pads connected |
| Mechanical fit / under-device | **PASS for design-level checks** — `docs/phase6-mechanical-fit-audit.md`, `evidence/phase6/phase6-fit-audit.json` (0 envelope overlaps; 0 under-device height violations; 0 copper/pads/tracks/vias in notches/keepouts; all five MNT-1 screw holes clear of antenna bodies; switch side actuators point right edge; residual J7 locating-hole overlap documented; case scope separate) |

### 3.1 DRC warning dispositions (no error/unconnected items)

- `extra_footprint` (5): board-only MNT-1 mounting holes H4–H8 by design; documented Phase 5/6;
  excluded by schematic parity count expectation.
- `silk_edge_clearance` (15) and `silk_over_copper` (199): pre-existing Phase 5 silkscreen
  placement warnings; Phase 6 test-point/component silkscreen references remain cosmetic /
  assembly-marking warnings, not copper, mask, drill or connectivity violations.
- `silk_overlap` (199): silkscreen reference/label overlaps; intended visible reference/TP labels
  for bring-up; cosmetic.
- No `track_dangling`, `via_dangling`, `holes_co_located`, `clearance`, `items_not_allowed`, or
  `unconnected_items` remain (the initial Phase 6 redundant stubs, duplicate vias and new-route
  DRC issues were cleaned).

### 3.2 Post-audit design corrections applied through Copperpour

| Finding | Correction on final saved board/schematic |
|---|---|
| C3 USB-C host-mode CC role missing | Added U35 `ADG1436YRUZ` dual SPDT (TSSOP-16, powered from `USB_VBUS`, C160 100 nF), R99/R100 22 kΩ Rp pull-ups to `USB_VBUS`. Accurate role topology: U35 D1/D2 are the connector `USB_CC1/2` bus, S1A/S2A connect to R99/R100 Rp to `USB_VBUS`, and S1B/S2B are intentionally NC; STUSB4500 ADG1436 truth table (Rev B Table 7) is INx=0 → SxA off/SxB on, INx=1 → SxA on/SxB off, so `HOST_GATE_DRV=1` connects Rp and `0` disconnects it. U2 `CC1/CC2` (datasheet DS12499 Rev 8 §2.2.1: “CC1 and CC2 are HiZ during reset”) and dead-battery `CC1DB/CC2DB` remain directly on the connector CC bus; the CC1DB/CC2DB path during reset is a Phase 7 bench-verification item. CM5 CC1/CC2 pins 94/96 are isolated to **TP55/TP56**. **Second/third-audit corrections (hardware interlock):** raw CM5 `USB_HOST_EN` (TP30/J3 pin 44/R12/R51 pin1) is gated by the Q12/Q13 source-attach lockout; `PD_ATTACH_N` low turns Q12/Q13 on and pulls `HOST_GATE_DRV` low, disabling U35 IN1/IN2, U3 EN, Q4 host-FET gate drive, Q14 (`USB_OTG_ID` inverter) and asserting U2 RESET together. `HOST_GATE_DRV` is pulled up from raw `USB_HOST_EN` through R51 **1 kΩ** against R5 10 kΩ + R52 100 kΩ pulldowns (≈2.97 V high), routed through F.Cu/B.Cu/In1.Cu/In2.Cu to U2 pin6, U35 IN1/IN2, U3 EN and Q14 gate; DRC 0 errors/0 unconnected, netlist/board nets match. **Remaining limitation:** the hardware lockout detects a source already attached before host mode; it cannot detect a source plugged in after host mode is active because U2 CC is HiZ and only Rp is presented. Firmware must deassert `USB_HOST_EN` and return to sink mode before connecting a charger/source; a compliant source seeing Rp should not assert VBUS, but contention/backfeed with an always-on legacy 5V source remains a Phase 7 bench test. |

| M2 BMP581 under-sensor copper/mask | Removed the under-body GND via and all interior 3V3/SCL chain routing from under U18; all signals fan out radially outward; central F.Mask opening under the sensor body is **1.16 × 1.16 mm (local ±0.58 mm, 20 µm clearance to pad inner edges)** in `piphone:Bosch_LGA-10_2x2_BMP581_exact`. **Second-audit correction:** enlarged the all-copper-layer `BMP581_UNDER_SENSOR_POUR` rule area to the full body envelope **x 51.78..53.82, y 1.98..4.02** and refilled all zones; filled-polygon readback shows **zero copper pour inside the 2.0 × 2.0 mm body on F.Cu/B.Cu/In1.Cu/In2.Cu** — only pad landings and radial fan-out tracks remain. Two GND stitching vias at (31.867,68.808) and (30.669,73.196) restore the F.Cu GND islands separated by the new gating route; DRC 0 errors/0 unconnected. |
| M1 haptics finish/paste/assembly | Removed F.Paste from all three M1 contact pads in `piphone:Vybronics_VC1027B200N_contacts`; board footprint updated; ENIG finish specified in board stackup and Gerber job file; M1 excluded from position placement file (`exclude_from_pos_files=true`); BOM retains M1 as a supplied manual-install part; `exports/phase6/assembly/m1-retainer-specification.md` defines the gold-pad/manual-install treatment and case pocket/retainer specification; M1 worst-case height envelope reconciled to 5.30 mm (nominal installed 4.50 mm). |
| C1/C2 antenna layout & cable height/reach | Replaced antenna selection/layout: 3× TE **L000848-09** (90×20×0.15 mm, MHF4L, 150 mm Ø1.13), 1× Abracon **AANI-FB-0179-4** 5G/4G+GNSS L1 combo (119×19×0.2 mm, MHF4, 150 mm Ø1.13; third-audit correction for shared ANT3 GNSS) and 1× Siretta **ECHO36B/0.25M/IPEX/S/S/26** (110×21×0.2 mm, Ø0.81 mm 250 mm, U.FL/MHF1 low-profile 2.0 mm max class). Antennas are mounted in the non-conductive **case recess beneath the PCB** (negative Z datum) within the 120 × 189.5 mm display footprint, with a **≥0.1 mm insulating film/air gap** to the PCB; the PCB is not altered for antenna thickness. Layout/renders/cable reach/height derivation are in `docs/phase6-mechanical-fit-audit.md` §4–5 and `exports/phase6/assembly/antenna-and-case-installation.md`. |
| C4 STUSB4500 NVM provisioning absent | Added `exports/phase6/assembly/stusb4500-nvm-provisioning.md` (5 V-only fixture, PDO1 5 V/3 A, PDO2 9 V/3 A, PDO3 unused/disabled, readback and release/traveler gates) and referenced it in package/assembly notes. |
| M5 package gaps | Added F.Paste Gerber (B.Paste empty; no paste on M1/TP pads), ENIG/impedance metadata in job file, fabrication drawing/notes (`assembly/fabrication-notes.md`, `piphone-fabrication-drawing.pdf/.png`), assembly notes, power/firmware sequencing notes, M1 spec, antenna installation spec, and expanded manifest/source hashes. |
| M6 high-speed skew/impedance | Fabricator field-solver confirmation remains not requested/unavailable; the saved routing's measured skews remain a documented pre-production/Phase 7 limitation (§7). No claim of impedance/skew compliance is made. |
| M10 documentation/evidence consistency | Rewrote mechanical/sourcing/manufacturing/testpoint/README/decisions/changelog/roadmap/evidence with corrected counts, heights, datasheet facts, 56 TPs, 93 BOM rows, 341 POS rows, 418 DRC warnings + parity, 34/56 inclusive card-shadow TP count (25 strictly interior), XT30U-F mating-plug envelope, earlier cable-reach correction ~118–119 mm/≥31 mm was superseded by the AANI/GNSS layout ~128 mm/≥22 mm, GNSS ANT3 mapping/L1 limitation, and honest unavailable items. |
| Second re-audit corrections | Added SEL-2 acceptance records for U35, M1 and U18 in `docs/symbol-pins.md` §11; documented SIM8260G-M2 ANT3 shared GNSS L1 mapping in mechanical/sourcing/antenna docs; corrected assembly/fab notes (U35 S1B/S2B NC, U2 CC HiZ reset behavior, U18 central mask-with-rest-masked wording, R51 1 kΩ); updated M1 stale Phase 5 cross-reference; added XT30U-F plug envelope and cable-bundle/notch Phase 7 checks; retained M6 skew/impedance residual honestly. |
| Third re-audit corrections | Gated Q14 `USB_OTG_ID` inverter from `HOST_GATE_DRV` (global net renamed board-wide to `HOST_GATE_DRV`, 10 pads, routed via new through-vias; raw `USB_HOST_EN` remains J3.44/R12/R51.1/TP30 only); added ADG1436 truth table/control polarity and STUSB4500 reset quote to SEL-2; documented source-during-host limitation/firmware policy and host power-up sequencing; selected Abracon **AANI-FB-0179-4** 5G/4G+GNSS L1 combo antenna for modem ANT3 and updated case-recess layout (3× L000848-09 + AANI-FB-0179-4 + horizontal Echo 36B); corrected M1 retainer arithmetic (nominal installed 2.90 mm above PCB / 4.50 mm stack, independent worst-case 5.30 mm; case bridge above motor not carrier stack); fixed D101→D1, stale NVM/firmware net names, ODB++ populate note, H3/H9 assembly note, title-block revision 0.20 on board/all schematic sheets; rough-layout Phase 6 pointer. |
| 2026-12-24 user correction (antenna/switch/render/scope) | Antennas moved to MNT-1-hole-clearing layout (ANT0–ANT2 vertical x38–58/60–80/82–102, y87–177 top feeds; AANI ANT3 top row x0–119,y21–40 right feed assumed; LoRa x0–110,y59.9–80.9 left feed at notch); battery-cutout overlap now permitted; all five H4–H8 clear (min 6.0 mm at H8/ANT2); residual LoRa overlap with two J7 NPTH locating-peg holes documented. SW1–SW4 rotated from 90° to **-90° (270°)** in Copperpour so right-angle side actuators face the right board edge; signal pads moved to x=116.8 with four F.Cu stubs rerouted; GND zones refilled; DRC 0/0/418 unchanged. Renders corrected: installed-back shows four cellular cables through top R3 notch to new feeds; antennas-flat-beside-board cables start at actual modem/RAK connectors, not the notch; all switch renders show sideways actuators. Case design/fabrication boundary added throughout docs/package. |

### 3.3 Bring-up test points (56) and minimal-population check

**56 top-side exposed SMD test pads** (TP1–TP56) are documented in `docs/testpoint-map.md`,
`exports/phase6/assembly/piphone-testpoint-map.csv`, `exports/phase6/assembly/
piphone-testpoint-map.png`, and `evidence/phase6/phase6-fit-audit.json`. They are bare PCB
features (symbols/footprints excluded from BOM and placement; no paste). Coverage includes:

- **Power / battery / PD rails (TP1–TP16):** `BAT_PACK_P`, `BAT_PACK_N`, `VSYS`, `USB_VBUS`,
  `CHG_VBUS`, `/POWER/CHG_PMID`, `+5V_SYS`, `+3V3`, `CM5_3V3`, `3V3_PERIPH`, `3V3_CODEC`, `+1V8`,
  `VBAT_MODEM`, `MODEM_VIN`, two `GND` references; plus `MODEM_1V8` at TP46.
- **CM5 operation and USB-C role/CC diagnostics (TP17–TP21, TP31–TP34, TP40–TP41, TP55–TP56):**
  `PWR_HOLD`, `PWR_BUTTON_N`, `PWR_EN`, `/POWER/LATCH_G`, `/POWER/HOLD_B`, `/CM5/BOOT_N`,
  `/CM5/USB_OTG_ID`, `/CM5/VOL_UP_N`, `/CM5/VOL_DOWN_N`, `CM5_UART4_TX`, `CM5_UART4_RX`,
  `USB_HOST_EN` at TP30, and isolated CM5 CC pins 94/96 at **TP55/TP56**
  (`/CM5/{slash}CM5{slash}CC1` / `...CC2`).
- **Device status/output/control (remainder):** PD ATTACH/ALERT/POWER_OK2/POWER_OK3, charger
  status/fuel/temp alerts, USB host fault/enable, modem power/reset/WoWWAN/full-card-power-off,
  RAK reset/UART, SD card detect, sensor interrupts, haptic/speaker/codec/jack/USB mux.
- All 56 TP pads have assigned nets and are connected (DRC 0 unconnected). **34 of 56 TP centers
  lie inside the inclusive CM5/modem/SSD/RAK card shadows (25 strictly interior; boundary
  convention x1≤x≤x2, y1≤y≤y2)** and require the relevant removable card to be removed for
  probing; minimal-population bring-up before card installation has full access.

**Minimal-population boot/display check (design-level only, before Phase 7 hardware test):** with
only the stock battery connected at J2 XT30, CM5 on J3/J4 (plus a microSD for a CM5 Lite variant),
and the official Touch Display 2 ribbon on J10 / 3-position power cable on J11, the carrier has:
battery path through protection/charger/boost/latch to VSYS/+5V_SYS/+3V3/CM5_3V3 rails; CM5
boot/recovery (`BOOT_N`/`nRPIBOOT`, `PWR_BUTTON_N`, `PWR_HOLD`, `PWR_EN`), USB-C/device path and
display DSI video/touch mapping independent of the optional M.2 modem, M.2 SSD and RAK19713 slots;
required power and status nets are exposed at test points above. Optional cards/audio/peripheral
circuitry may remain unpopulated for first bring-up. The STUSB4500 NVM must be provisioned before
connecting any >5 V source. **No physical boot/display/functional testing has been performed
(Phase 7); this is schematic/PCB connectivity and test-access verification, not a hardware pass.**

## 4. Mechanical fit and height summary

Full detail/evidence: `docs/phase6-mechanical-fit-audit.md` and
`evidence/phase6/phase6-fit-audit.json`.

- Board 118 × 189 mm; single battery cutout x18..118/y102..171; two approved R3 notches; zero
  tracks/vias/pads in notches/corridors; MNT-1 H4–H8 present.
- Device envelopes CM5, modem, SSD, RAK, battery, XT30 all inside board/cutout with zero overlap.
- Under-device clearance checked by actual footprint courtyard-bbox overlap: CM5 70 footprints
  (max 2.00 ≤2.50 mm), modem 45 (1.45 ≤2.50), SSD 1 (0.00 ≤2.50), RAK 59 (2.80 ≤3.20); 0
  violations.
- Top-side installed stack (datum PCB bottom 0.00): governing RAK19713 **9.80 mm** including the
  low-profile 2.0 mm-max U.FL plug (1.6 + 4.0 + 4.2; standard 2.5 mm plug would be 10.30 and is
  prohibited); XT30 9.75 including the factory XT30U-F mating plug envelope (12.4 × 10.2 × 5.6 mm
  high, mated pair length 20.1 ±0.5 mm; within J2 8.15 mm vertical envelope and left cutout
  corridor; physical fit Phase 7 unavailable); CM5 9.04; modem 8.60 including 1.7 mm MHF4L plug; display FFC 3.60 and
  power header 4.10 + conservative housing bounds; M1 worst-case 5.30 (nominal 4.50); battery 9.50 separate
  (≤10); display body 14.92 separate case check (DIM-6 unavailable). Antennas/cables are in the
  case recess beneath the PCB at negative Z (user direction); their thickness does not impact the
  carrier top-side 10.00 mm stack; ≥0.1 mm film/air gap and case recess depth ≥1.2 mm over
  trimmed leads/screws are specified.
- Display supplied-cable physical fit/mated height (DSP-5), through-hole lead-trim verification
  (PLT-4), and case/display depth (DIM-6) remain Phase 7/unavailable evidence; no pass is claimed.
  Case design/fabrication is a separate project.
- **Side switches:** SW1–SW4 (E-Switch TL3340AF160QG right-angle side-actuated) are at rotation
  -90° (270°) with actuators facing +X/right board edge; physical actuation by separate case side
  buttons, retention and travel are Phase 7/unavailable.

## 5. Antenna selection, cable routing, and case-recess layout (2026-12-24 user correction)

**User direction (2026-12-24):** antennas **may lie over the battery cutout region**; the prior
no-battery-overlap constraint is removed. The controlling antenna constraint is that all bodies
avoid the **five MNT-1 PCB mounting screw holes H4–H8** (≥5.0 mm centre-to-body clearance; minimum
6.0 mm at H8/ANT2). PiPhone **case design and fabrication are a separate function and separate
project** from this carrier PCB project; this package provides interface coordinates/keepouts for
handoff only.

Selected antennas (sourcing record `docs/phase6-sourcing.md` §2; installation record
`exports/phase6/assembly/antenna-and-case-installation.md`):

- **Cellular (ANT0–ANT2) — 3× TE Connectivity Linx `L000848-09`:** FPC 5G/LTE HDP, 90 × 20 × 0.15 mm, MHF4L
  plug, 150 mm Ø1.13 mm coax, adhesive, 617–5000 MHz; efficiency 50.0–74.1% across its seven
  bands, avg gain -3.0 to -1.31 dBi, VSWR max 1.9–2.9. DigiKey listing active; Mouser observed
  1,998 in stock (recheck at order).
- **Cellular + GNSS (ANT3) — 1× Abracon `AANI-FB-0179-4`:** 5G/4G + GNSS combo FPC,
  119 × 19 × 0.2 mm, MHF4/IPEX-4 plug, 150 mm Ø1.13 mm cable; cellular 698–960/1710–2690/3300–5925
  MHz plus GNSS L1/G1 1565–1612 MHz; VSWR max 3.2/1.5/2.5/2.5/3.3; peak gain 2.6/0.9/4.6/5.7/3.7 dBi;
  max efficiency 73/30/70/71/56%; 50Ω, 5 W. Stock unavailable/order check (Abracon listing
  in-stock-soon); selected under EXC-11 sourcing rationale pending order-time verification.
- **LoRa — 1× Siretta `ECHO36B/0.25M/IPEX/S/S/26`:** FPC 110 × 21 × 0.2 mm, Ø0.81 mm 250 mm
  cable, U.FL/MHF1 low-profile 2.0 mm-max class plug required, adhesive; 863–870/902–928 MHz,
  avg efficiency 75.51/68.45%, VSWR max 1.72/2.12, peak gain up to 7.03/7.19 dBi.
- **Body layout in board-mm back view (revised 2026-12-24):**
  - ANT0 vertical column **x38..58, y87..177**, top feed **(48,87)**;
  - ANT1 vertical column **x60..80, y87..177**, top feed **(70,87)**;
  - ANT2 vertical column **x82..102, y87..177**, top feed **(92,87)**;
  - ANT3 AANI-FB-0179-4 horizontal top row **x0..119, y21..40**, assumed right-end feed
    **(118.5,30.5)** (confirm drawing at receipt);
  - LoRa Echo 36B horizontal **x0..110, y59.9..80.9**, left-end feed **(0,70.4)** aligned at the
    left R3 notch.
  All five bodies lie within the **120 × 189.5 mm** display footprint and have no mutual overlap.
  ANT0–ANT2 and LoRa may overlap the battery cutout/battery body projection (permitted); no
  antenna body overlaps the five MNT-1 mounting holes. Residual ideal-preference overlap: LoRa
  covers the two J7 NPTH socket locating-peg holes at (67,68.5)/(87,68.5); all J1/J2/J12
  through-hole connector bodies are clear. LoRa also passes within ~0.1 mm/~0.02 mm of H3/H9
  latch-hole edges without overlapping; case recess ≥1.2 mm/insulation covers these features.
- **Mounted in non-conductive case recess beneath PCB** with ≥0.1 mm insulating film/air gap to
  PCB back; case recess depth ≥1.2 mm over trimmed through-hole leads, locating pegs and screws;
  **PCB not altered for antenna thickness**. Case design/fabrication is a separate project.
- **Cable routing:** four 150 mm MHF4L cables originate at modem ANT0–ANT3 connectors (front side),
  pass through the top R3 notch, and route in the case recess to feeds. Conservative estimates
  (connector→top notch at (77,2) + 4 mm wrap allowance + notch→feed): ANT0 ~115.1 mm (margin
  ≥34.9 mm), ANT1 ~108.4 mm (≥41.6 mm), ANT2 ~109.4 mm (≥40.6 mm), ANT3 ~75.6 mm (≥74.4 mm);
  worst cellular route **~115 mm**, leaving ≥34 mm for bend/relief. Evidence status for antennas
  is `PASS_WITH_DOCUMENTED_RESIDUAL` because the LoRa body overlaps two non-MNT J7 NPTH locating
  holes (all five mandatory MNT-1 holes are fully clear). AANI feed/exit assumed right
  end pending drawing confirmation. 250 mm 0.81 mm LoRa cable from the RAK19713 LoRa U.FL through
  the left R3 notch goes directly to feed (0,70.4) with ~239 mm excess to coil at ≥9 mm bend
  radius. Bundle/notch clearance remains a Phase 7 physical check.
- **GNSS mapping/selection:** SIMCom V1.11 Table 55/56 for SIM8260G-M2 V1.03/V2.01 maps GNSS L1
  (1565–1610 MHz) onto shared modem **ANT3** (no separate GNSS connector). **Abracon
  `AANI-FB-0179-4`** covers GNSS L1/G1 1565–1612 MHz; installed GNSS/RF performance remains
  **unavailable** pending Phase 7; public distributor stock is not established (Abracon page
  showed in-stock-soon), so order-time recheck is mandatory.
- **Unavailable/limitations:** Siretta datasheet does not print plug height; purchase order must
  specify low-profile 2.0 mm-max plug and incoming inspection must verify (open confirmation). No
  installed RF VSWR/efficiency/radiation/cable-loss/detuning verification exists (Phase 7).
  SIMCom V1.11 Table 59 recommended targets are not fully met by the selected cellular antenna in
  all bands (documented); this is a recorded RF tradeoff, not a pass. The prior Taoglas FXP14
  (low efficiency 36.9/29.5% and 0.2 mm thickness contradiction) and prior Molex 211140 (standard
  2.5 mm U.FL plug → 10.30 mm stack) selections are rejected/superseded.

**Switch orientation correction (2026-12-24):** the selected E-Switch `TL3340AF160QG` is a
right-angle side-actuated switch, not a top-actuated pushbutton, but the saved board had SW1–SW4
at rotation 90° with the actuator/plunger pointing **inward/left**; the renders also drew a
symmetric top-facing button. Through Copperpour, SW1–SW4 were rotated to **-90° (270°)** at the
same origins x=115.9, y=60/71/82/93 so the side actuators face **+X toward the right board edge**
(actuator/body face x≈117.7, 0.3 mm inside x=118) for actuation by the separate case side buttons.
Signal pad 2 moved from x=115.0 to x=116.8; the four F.Cu signal stubs were extended to the new
pads and GND zones refilled. DRC remains 0 errors/0 unconnected (418 warnings unchanged).
Production/installed/antenna/testpoint renders now depict the sideways actuators; physical
side-button actuation/case fit remains Phase 7 (case separate project).

## 6. Renders and mechanical deliverables

Renders updated from the final saved board/placement geometry (deterministic engineering renders,
not photo-real CAD; component bodies shown for footprints without vendor 3D models):

| Render | Content |
|---|---|
| `production-front.png` | Production top/F.Cu assembly rendering with all 403 footprints (incl. U35/R99/R100/C160, 56 TPs, notches/cutout/mounting holes); SW1–SW4 drawn as right-angle side-actuated switches with actuators/arrows facing right edge. |
| `production-back.png` | Production bottom/B.Cu view: B.Cu routing, pads/vias, plated/NPTH holes, mounting holes, notches/cutout, same orientation as front. |
| `installed-front.png` | Installed-device front render: CM5, SIM8260G-M2 modem (ANT0–3, H2), M.2 2230 SSD (H1), RAK19713 (LoRa/BLE connectors, H3/H9), battery in cutout with XT30 leads/plug mated to J2, SIM/SD, display FFC + 3-position power cable connected with tear-away/extension note that it connects to Touch Display 2 (not shown). |
| `installed-back.png` | Installed-device back render updated 2026-12-24: five flat antennas in case recess within 120 × 189.5 display outline — ANT0–ANT2 vertical columns x38–58/60–80/82–102, y87–177 (top feeds), AANI ANT3 top row x0–119,y21–40 (right feed assumed), LoRa x0–110,y59.9–80.9 (left feed at notch); four cellular cables visibly pass from front side through top R3 notch to feeds; LoRa through left notch; dashed 5 mm keepout rings show all five MNT-1 holes clear; notes battery-cutout overlap permitted, ≥0.1 mm film/air gap, no PCB alteration, residual J7 locating-hole overlap, separate case project. |
| `antennas-flat-beside-board.png` | Wide layout drawing updated 2026-12-24: assembled carrier PCB front beside five flat antennas laid flat; each cable starts at the actual device connector (modem ANT0–ANT3 MHF4 receptacles; RAK19713 LoRa U.FL), routes to and through top/left R3 notches, then to the antenna feed; dimensions/labels/GNSS combo/display footprint; notes negative-Z case recess, 0.1 mm film/air gap, battery-cutout overlap permitted, five MNT-1 holes clear, separate case project, Phase 7 RF check. |
| `exports/phase6/assembly/piphone-testpoint-map.png` (+ CSV, `docs/testpoint-map.md`) | **56** TP coordinates/nets/pad diameters and board overview. |

The formal KiCad STEP (`exports/phase6/3d/piphone.step`) and 2D plots are included; the existing
vendor 3D-model gap (missing/broken models for some footprints, plus new test points/board-only
holes) remains a documented limitation; STEP is not a complete mechanical assembly model.

## 7. Manufacturing package, fabrication/assembly completion, and high-speed limitations

Package `exports/phase6/` regenerated from the final saved board/schematic; hashes in
`MANIFEST.sha256` / `SOURCE_SHA256.txt` (full artifacts + source/docs/evidence/images scope).

| Package group | Files / coverage |
|---|---|
| **Gerbers + drill + paste** | `gerbers/`: F_Cu/In1_Cu/In2_Cu/B_Cu, F_Mask/B_Mask, **F_Paste/B_Paste**, F/B_Silkscreen, Edge_Cuts, PTH/NPTH drills, Gerber job file with **"Finish": "ENIG"** and **"ImpedanceControlled": true**. F_Paste excludes M1/TP pads. |
| **Fabrication/assembly instructions** | `assembly/fabrication-notes.md`, `piphone-fabrication-drawing.pdf/.png`, `assembly-notes.md`, `stusb4500-nvm-provisioning.md`, `power-firmware-requirements.md`, `m1-retainer-specification.md`, `antenna-and-case-installation.md` |
| **BOM** | `review/piphone-bom.csv`: **93 grouped rows**; all rows have MPN/Manufacturer/Footprint/Datasheet/Quantity; 92/93 have DigiKey (only J2 intentionally LCSC `C30170175` under EXC-11); new U35/R99/R100/C160 included; 56 TP pads excluded |
| **Placement** | `assembly/piphone-pos.csv`: **341 fitted front-side rows** (M1 excluded manual/chassis-pocket; 56 TPs and 5 board-only holes excluded); KiCad CSV mm coordinate convention documented |
| **Test-point map** | `assembly/piphone-testpoint-map.csv`/`.png` + `docs/testpoint-map.md`: **56 TPs** |
| **Netlists** | `review/piphone-netlist.net` (KiCad schematic netlist), `review/piphone-ipc-d356.net` (IPC-D-356) |
| **CAD / 2D / PDF** | `cad/piphone-ipc2581.xml`, `cad/piphone-odb.zip`, `3d/piphone.step`, `2d/piphone-front.svg`, `2d/piphone-back.svg`, `review/piphone-copper-layers.pdf`. IPC-2581 marks TP1–TP56/H4–H8 `populate=false`; ODB++ has no populate flag—assembly consumers must filter `piphone-pos.csv` or exclude TPs/holes manually. |
| **Renders** | `renders/` five production/installed/antenna images regenerated 2026-12-24 for sideways switches, MNT-1-clearing antenna layout, and corrected cable origins/through-notch routing |
| **Checks** | `review/phase6-drc.json` (0 errors/0 unconnected/418 warnings incl. 5 parity), `review/phase6-erc.json` (0 errors/9 benign), `evidence/phase6/phase6-fit-audit.json` |
| **Hashes** | `SOURCE_SHA256.txt` (all design sources including project/library/footprints), `MANIFEST.sha256` (package artifacts + SOURCE + project docs/evidence/images/sources) |

**High-speed routing / controlled impedance limitation (M6):** the saved board declares
ENIG/impedance-controlled stackup and the fabrication notes state target impedances (USB/SS 90 Ω,
PCIe 85 Ω, DSI 100 Ω) but **no fabricator field-solver confirmation** is in the package (no quote
requested; ordering requires user approval). Measured saved-board segment-length differences
remain significant on some pairs: `PCIE_CLK_N` 89.58 mm vs `PCIE_CLK_P` 75.80 mm (+13.78 mm,
5 vs 2 vias); `CM5_USB3_RX_N` 34.12 vs `CM5_USB3_RX_P` 41.25 mm (-7.13 mm); `CM5_USB3_TX_N`
62.41 vs `CM5_USB3_TX_P` 64.53 mm (2.12 mm); `USB_DN/DP` and `SD_USB_DM/DP` totals differ because
those nets include branches/mux topology, not single point-to-point pairs; DSI `DISPLAY_D0_N/P`
3.26 mm. No length-tuning/skew rework or signal-integrity compliance claim is made; this remains
a pre-production/Phase 7 engineering action (field-solver stackup confirmation and length-match
review or documented data-rate justification with validation). The package does not claim G6
signal-integrity closure beyond the design-level stackup metadata.

## 8. Sourcing / final stock check summary

Detailed record and URLs/dates: `docs/phase6-sourcing.md`. No parts ordered/fabricated. Key
revalidated items: Techship SIM8260G-M2 exact B05 variant 003 **in stock** $220.30 (EXC-1);
RAK19713 active/orderable at RAK/Rokland (EXC-2) with RAK4630 MHF1/U.FL connector documentation;
BatterySpace PL896474H-WR-V1 catalog option with XT30U-F active, 5–7 day lead time, public stock
count unavailable (EXC-3); AMASS XT30PW-M20.G.Y LCSC C30170175 confirmed exact part, LCSC live
count unavailable, JLCPCB/EasyGerber snapshot 9,699 (EXC-11); new cellular antenna TE L000848-09
DigiKey listing active / Mouser observed 1,998 in stock; LoRa antenna Siretta ECHO36B/0.25M active
datasheet, public unit stock unavailable, purchase requires low-profile 0.81 mm U.FL plug
confirmation (EXC-11 rationale); GNSS/cellular ANT3 antenna Abracon AANI-FB-0179-4 datasheet
active but public stock unavailable/non-stocked lead-time path (EXC-11 order-time check). BOM fields completed (93 rows; all datasheet URLs populated;
DigiKey only J2 intentionally LCSC; R51 now in the 1 kΩ group). **Remaining unavailable/sourcing gaps (not passes):** full
93-row live stock/price/lifecycle recheck (SEL-4), selected battery pack safety/certification
evidence, SIM8260G-M2 exact hardware revision/B05 written audio confirmation (MOD-3/MOD-5/MOD-6/AUD-3),
RAK exact stock/connector population at receipt, Siretta stock/low-profile plug written
confirmation, Abracon AANI-FB-0179-4 stock/plug confirmation, and installed GNSS L1/RF
verification. No fabrication/ordering approval is implied; user approval required.

## 9. Independent audit history and unavailable Phase 7 evidence

- **Initial fresh independent audit (pre-correction package):** verdict **REJECTED** with critical
  findings C1 (installed height/cable attachments), C2 (antenna layout/cable reach/hole/copper
  conflicts), C3 (USB-C host CC/DFP role missing), C4 (STUSB4500 NVM safety provisioning absent),
  and major findings M1 (HAP-1 M1 retention/finish/paste), M2 (BAR-1 under-sensor copper/mask),
  M3/M4 (modem/RAK/battery/stock/BOM evidence), M5 (package completeness), M6 (high-speed
  skew/impedance), M7/M8 (firmware-dependent power limits / PLT-4/DSP-5/DIM-6 evidence),
  M9 (antenna datasheet/RF), M10 (documentation/evidence inconsistencies). Findings and closure
  actions are recorded in §3.2; design/file corrections have been applied via Copperpour and all
  affected checks re-run. **A fresh independent read-only audit is required before G6 can be
  accepted; see §10.**
- **Second fresh independent read-only re-audit (of the first corrected package):** verdict **REJECTED**. It independently verified board/netlist/hash consistency, 403 footprints/470 named nets/56 TPs/93 BOM rows/341 POS rows, 418 DRC warnings and 9 ERC warnings; it found residual C3 USB-C host-enable/CC-state documentation/wiring issue, M2 residual GND pour ring under U18, M6 high-speed skew/impedance still open, SEL-2 missing U35 acceptance records, DIM-2/DIM-3 unverified Siretta plug/undocumented XT30 mating plug/cable-reach arithmetic, HAP-1 external case retainer, MOD-3/5/6/AUD-3 unavailable B05 audio and undocumented GNSS mapping, M7 firmware power limits, and minor doc/root-sidecar issues. The design corrections listed in §3.2 were applied afterward; **a fresh independent re-audit is still required before G6 acceptance**.
- **Third fresh independent read-only re-audit (of the second-corrected package):** verdict **REJECTED**; it independently verified hashes, 403 footprints/5,830 segments/940 vias/470 nets, netlist/board parity, DRC/ERC, U18/M2, BOM/POS/56 TPs, Gerbers/drills/paste, IPC-2581/ODB, and most docs; it found residual C3 host-mode source-after-host limitation, Q14 OTG_ID raw gating, missing ADG1436 truth-table evidence, M6 skew/impedance, M1 retainer arithmetic/external acceptance, GNSS L1 antenna coverage, unavailable B05/stock/safety/fabricator evidence, and minor stale refs/D101/revision metadata/ODB populate/H3-H9. The third correction pass applied the design/doc changes in §3.2; **a fresh independent re-audit is required before G6 acceptance**.
- **Fourth/fifth fresh re-audit and final verification (2026-12-23 snapshot):** fifth audit found only a quoted board-hash typo plus minor doc/evidence inconsistencies (no new critical/major hardware defect); the typo/minor corrections were applied and a fresh read-only verification audit returned **ACCEPTED for G6 design-complete/package readiness** on that prior snapshot, with M6/HAP-1/MOD-3/MOD-5/MOD-6/AUD-3, sourcing and Phase 7 still unavailable/not passed.
- **2026-12-24 user correction pass:** antennas moved out of the unintended no-battery-cutout constraint to clear all five MNT-1 holes; SW1–SW4 rotated to -90° so side actuators face the right edge; renders corrected for sideways switches, cables through top notch, and cable origins at device connectors; case design/fabrication scope separated; board hash is now `69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`.
- **Final fresh independent read-only audit (2026-12-24 revised snapshot):** verdict **ACCEPTED** for Phase 6 design/package readiness; no Critical or Major findings. It independently re-ran DRC 0/0/418 and ERC 0/9, verified hashes/manifests/package parity, antenna-to-H4–H8 clearances, SW1–SW4 -90° orientation/pad-2 routing, renders, scope boundary, and evidence JSON. Three minor documentation/evidence clarifications were then applied (historical hash attribution, LoRa evidence status `PASS_WITH_DOCUMENTED_RESIDUAL`, and exact cable-reach component arithmetic); current release claims were unaffected. G6 still requires explicit user release approval and Phase 7 remains unavailable.
- **Phase 7 hardware verification remains not started:** no assembled carrier exists; no
  boot/display/call/cellular-data/LoRa operation has been physically demonstrated. Required tests
  (power/battery/PD/thermal, USB host/device/recovery, display/touch, modem VoLTE/VoLTE/call
  audio, RAK LoRa/UART, sensors/haptics/audio, RF VSWR/efficiency/radiation, mechanical
  fit/mating, PLT-4 lead trim, DSP-5 supplied-cable fit, DIM-6 case envelope, firmware power
  governor/5 W CM5 cap/70% brightness lock) are **unavailable**. The minimal-population boot/
  display path is a design-level connectivity check, not a hardware pass.

## 10. Independent audit findings and closure (Phase 6 step 1–3)

**Initial audit:** completed; findings C1–C4/M1–M10; verdict REJECTED. First correction pass applied (saved board SHA-256 `ec47b8ab...`).

**Second fresh independent read-only re-audit:** of first corrected package; verdict **REJECTED** with residual C3 host-enable/CC documentation, M2 under-body GND pour ring, M6 skew/impedance, SEL-2 records, DIM/XT30/cable-reach arithmetic, HAP-1 external retainer, MOD-3/5/6/AUD-3 B05/GNSS mapping, M7 power limits and minor docs. Second correction pass applied (saved board SHA-256 `8cf0ed...`): hardware source-attach interlock, full U18 body pour keepout + GND stitching, SEL-2 §11, XT30 envelope, TP/cable corrections, GNSS mapping.

**Third fresh independent read-only re-audit:** of second-corrected package; verdict **REJECTED**. Findings: M-1 C3 source-attached-after-host limitation, raw Q14 OTG_ID, missing ADG1436 truth-table evidence; M-2 M6 skew/impedance; M-3 HAP-1 external retainer/arithmetic; M-4 GNSS L1 antenna coverage; M-5 unavailable external/Phase 7 evidence; minors stale NVM/firmware net names, D101 vs D1, missing revision metadata, ODB++ populate note/H3-H9 note, rough-layout pointer, 3D gap. **Third correction pass applied** (pre-2026-12-24 snapshot; 403 footprints, 470 named nets, 5,840 track segments, 942 vias, 21 zones; DRC 0 errors/0 unconnected/418 warnings; ERC 0/9):
- Q14 `USB_OTG_ID` gate moved to `HOST_GATE_DRV`; HOST_GATE_DRV board net renamed globally, 10 pads, routed via two new through-vias (F.Cu/B.Cu/In1.Cu/In2.Cu); raw `USB_HOST_EN` only J3.44/R12/R51.1/TP30; DRC clean; schematic/board netlist match.
- ADG1436 truth table/control polarity and STUSB4500 reset quote recorded in `docs/symbol-pins.md` §11.1; source-after-host limitation and software policy documented in manufacturing review/decisions/assembly notes/power-firmware requirements; host power-up sequencing remains Phase 7 bench verification.
- GNSS ANT3 selection changed to **Abracon AANI-FB-0179-4** 5G/4G+GNSS L1 combo (119×19×0.2 mm, MHF4, 150 mm Ø1.13, GNSS 1565–1612 MHz; stock unavailable/order check); layout updated (3× L000848-09 ANT0–2 + AANI-FB-0179-4 ANT3 + horizontal Echo 36B LoRa; no overlaps/battery conflict); GNSS installed RF remains Phase 7 unavailable.
- M1 retainer arithmetic corrected and ownership/acceptance limitation stated; minor D101→D1, stale NVM/firmware net refs, H3/H9 latches, ODB++ populate filter, rough-layout pointer and title-block revision 0.20 applied; title block revision set on board and all nine schematic files; fabrication/assembly/evidence/render/package exports/hashes regenerated.

**Remaining material/unavailable items after the 2026-12-24 user correction pass:** M6 high-speed
length-skew/field-solver impedance validation; MOD-3/5/6/AUD-3 exact B05 written confirmation;
HAP-1 case-retainer user acceptance/physical retention; M7/CM5/display/modem firmware power
governor and PWR-1/PWR-3/PWR-12/PWR-13 verification; DIM-2/5/DSP-5/DIM-6 physical fit/lead-trim/
height and side-button/case integration (separate case project); RF/plug-height/GNSS installed
tests; residual LoRa overlap with two J7 locating-peg holes clearance; SEL-4 full live stock
check; Siretta/RAK/battery/Abracon stock & written confirmations; user release approval. **The fresh independent re-audit of the 2026-12-24 revised snapshot returned ACCEPTED for
design/package readiness (no Critical/Major findings; three minor doc/evidence clarifications
applied); G6 still requires explicit user release approval, and unavailable evidence remains
reported unavailable (never as pass).**
