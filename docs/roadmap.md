# PiPhone Carrier PCB Roadmap

**Baseline:** 2026-12-24 · design record Rev 0.20 (Phase 6 post-audit/re-audit + 2026-12-24 user antenna/switch/render/scope corrections); **Phase 0 complete — G0 SATISFIED; Phase 1 complete — G1 SATISFIED; Phase 2 complete — G2 SATISFIED; Phase 3 complete — G3 SATISFIED; Phase 4 complete — G4 SATISFIED; Phase 5 complete — G5 SATISFIED; Phase 6 manufacturing package updated after user corrections — fresh independent audit ACCEPTED, G6 pending explicit user release approval and unavailable evidence**  
**Scope:** Continue from the current schematic-library state through a completed, independently
 audited carrier-PCB design and manufacturing release, followed by hardware verification when
 boards are available. PiPhone case design and fabrication are a separate function/project; this
 roadmap covers the carrier PCB project only.  
**Governing inputs:** `requirements.md` (**source of truth and hard limits; Rev 1.5**),
`changelog.md`, `decisions.md`, `rough-layout.md`, and `symbol-pins.md`. The original
`piphone build specifications.txt` was verified line-by-line and fully consolidated into these
records before removal during the 2026-12-23 repository cleanup; see
`build-specifications-traceability.md`.

All design commentary and records remain in markdown files, per specification §6.

## 1. Roadmap at a glance

| Phase | Work | Required exit gate | Exit gate status (blank is unstarted) |
|---|---|---|---|
| 0 | Reconcile baseline, establish `requirements.md`, and make Phase 0 blocking selections | **G0 — requirements baseline and design inputs consistent** | **GO — satisfied 2026-12-21 (Rev 0.12k)** |
| 1 | Finish exact parts, symbols, and footprints | **G1 — library acceptance complete** | **GO — satisfied 2026-12-21 (Rev 0.14)** |
| 2 | Complete and verify the POWER schematic | **G2 — power architecture approved** | **GO — satisfied 2026-12-21 (Rev 0.15)** |
| 3 | Complete all remaining schematic sheets | **G3 — full schematic complete** | **GO — satisfied 2026-12-22 (Rev 0.16)** |
| 4 | Review, export, and freeze the schematic | **G4 — schematic release approved** | **GO — satisfied 2026-12-22 (Rev 0.17)** |
| 5 | Create and verify the carrier PCB | **G5 — layout/mechanical/DRC approval** | **GO — satisfied 2026-12-22 (Rev 0.18)** |
| 6 | Independent audit and manufacturing release | **G6 — design-complete carrier PCB** | **IN PROGRESS — manufacturing package prepared; 2026-12-24 user antenna/switch/render/scope corrections applied and fresh independent audit returned ACCEPTED for design/package readiness; explicit user release approval and unavailable evidence remain** |
| 7 | Bench and functional verification | **G7 — validated assembled carrier** | |

## 2. Current state

| Workflow stage | State at baseline | Evidence |
|---|---|---|
| Requirements baseline | **Rev 1.5 established 2026-12-23** (Rev 1.4 plus user-approved DIM-4 exception for two R3 antenna cable-relief edge notches); source of truth and hard limits; EXC-11 Digi-Key unavailability exception; Rev 1.2 adds HAP-1, IMU-1, OPT-1, BAR-1 and PWR-14–PWR-16; Rev 1.3 adds DIM-4/PLT-3/PLT-4/MNT-1 mounting-hole, cutaway and through-hole clarification; Rev 1.4 adds MOD-5/MSH-1 antenna-routing clarification and CM5-8; no other requirements changes in Phase 6 | `requirements.md` |
| §5.a changelog | Complete through **Rev 0.20** (Phase 6 post-audit + second/third re-audit corrections + 2026-12-24 user antenna/switch/render/scope corrections; detailed changes recorded) | `changelog.md` |
| §5.b component decisions | **Phase 0 selections complete at Rev 0.12k; Phase 1 selections/library complete at Rev 0.13–0.14; Phase 2 power design, analysis and exact part changes complete at Rev 0.15; Phase 3 remaining-sheet design complete at Rev 0.16; Phase 4 review/export/freeze complete at Rev 0.17:** all selected parts have stock/lifecycle and package evidence; Phase 3 adds standard `MCP23017-E/SS` and 2.2 Ω `RC0402JR-072R2L`; Phase 4 adds standard passive fixes C158/C159/R97/R98 and completes MPN/Manufacturer fields for all 337 components; decisions §12 records review, traceability, dispositions and freeze; no new supplier exception needed | `decisions.md` §7–§12, `phase4-schematic-review.md` |
| §5.c rough layout | **Rev 5.0 complete at Rev 0.18:** final vendor-drawing heights, all-part installed-stack table (governing RAK19713 9.80 mm; battery 9.50 mm separate), MNT-1 H4–H8 holes, cutout/battery/XT30 envelope, complete placement/zoning and antenna cable-routing/no-LED/keep-out constraints recorded in §7; no Phase 5 layout items remain | `rough-layout.md` |
| §5.d schematic | **Phase 4 review/export/freeze complete at Rev 0.17; versioned Phase 5 deltas at Rev 0.18:** all eight child sheets populated, wired, reviewed and frozen through Copperpour — 338 components at Rev 0.18 (337 electrical + mechanical latch H9), 462 board nets, 223 explicit no-connect pins; root ERC **0 errors / 9 reviewed benign `multiple_net_names` warnings**; Phase 5 refreshed symbol caches (no `lib_symbol_mismatch`), recorded clean footprint copies and final accepted J1 footprint in `symbol-pins.md` §10; full requirement traceability matrix and SHA-256 freeze hashes saved; final BOM/netlist/ERC evidence in `exports/phase5/review/` | `schematics/piphone.kicad_sch`, all eight child `.kicad_sch` files, `phase4-*`, `exports/phase5/review/`, `symbol-pins.md` §10, `decisions.md` §13.2, prior phase evidence |
| Libraries | **Phase 2/3/4 updates complete at Rev 0.17; Phase 5 versioned compatibility deltas at Rev 0.18:** 66 project symbols; project footprint library includes clean WSON-6/UQFN-10 copies for U5/U19/U28–U30, clean microSD J6 copy (embedded zones converted to board rule areas), clean MEMS mic U31/U32 copies, and final accepted USB-C J1 standard footprint; H9 added for dual mini-PCIe latch; J1/J6/U31/U32 symbol caches refreshed; final ERC 0 errors / 9 reviewed benign warnings; all 338 schematic footprints resolve | `schematics/piphone.kicad_sym`, `schematics/piphone.pretty`, `symbol-pins.md` §10 Rev 0.18 |
| §5.e carrier PCB | **Phase 5 complete at Rev 0.18:** 118 × 189 mm, 1.6 mm, 4-layer board; 343 footprints (338 schematic + 5 board-only MNT holes), 462 nets, 5,696 track segments, 930 vias, 21 zones; single right-open battery cutout; all components top-side; high-current copper reinforcement/pours/thermal vias; final DRC **0 errors / 0 unconnected** with non-electrical warnings dispositioned; ERC 0/9 benign; Gerbers/drill/BOM/netlist/placement/SVG/PCB-PDF/STEP/3D outputs in `exports/phase5/` | `piphone.kicad_pcb`, `phase5-layout-review.md`, `phase5-mechanical-audit.md`, `evidence/phase5/phase5-placement-audit.json`, `exports/phase5/` |
| 2026-12-24 user correction & scope | **Antenna placement revised** to allow battery-cutout overlap while clearing all five MNT-1 mounting screw holes; **SW1–SW4 right-angle side-actuated switches rotated -90° (270°) to face right edge**; renders corrected (cellular cables through top notch; flat-antennas cable origins at modem/RAK connectors; sideways switches); **case design/fabrication separated as its own project**; fresh independent audit returned ACCEPTED for design/package readiness | `docs/phase6-manufacturing-review.md`, `docs/phase6-mechanical-fit-audit.md`, `docs/decisions.md` §14 |
| §5.f independent audit | **Initial fresh-context audit REJECTED (C1–C4, M1–M10); second and third fresh independent re-audits REJECTED** with residual C3 host-gating/Q14/source-after-host/ADG1436 polarity evidence, M2 pour ring (fixed), M6 skew/impedance, SEL-2 (fixed), DIM/XT30/cable-reach, HAP-1 retainer arithmetic/acceptance, GNSS L1 antenna (AANI-FB-0179-4 now selected), B05/stock/fabricator/Phase 7 unavailable evidence, M7 power limits, and minor docs. Third correction pass applied through Copperpour (Q14 gated from `HOST_GATE_DRV`, net renamed board-wide; 403 footprints/470 named nets/5,840 segments/942 vias/21 zones; title-block revision 0.20; DRC 0/0/418; ERC 0/9; GNSS combo/layout; M1 arithmetic; docs/minors). Prior fifth/final read-only verification audit returned ACCEPTED for the 2026-12-23 snapshot; after the 2026-12-24 user antenna/switch/render/scope corrections the **fresh independent read-only audit returned ACCEPTED for design/package readiness** (minor doc/evidence clarifications applied); explicit user release approval and unavailable evidence remain; G6 not complete | `docs/phase6-manufacturing-review.md` §3/§9/§10, `docs/decisions.md` §14, `docs/symbol-pins.md` §11 |
| Hardware validation | Not started; no fabricated or assembled carrier exists | — |

Rev 0.12–0.12k reconciles the open-item register: items 9 and 15 remain resolved at their documented
level; user architecture dispositions are recorded. The user changed from RM520N-GL to a voice-capable
modem, then selected **SIM8260G-M2** as the technical lead with global-first/US-second support and an
approved reputable alternate-source exception. Rev 0.12g proposes Techship `S2-10D2D-Z32KD` / B05,
observed in stock. Rev 0.12i defines the battery policy: **existing stock factory packs only**, with no
custom pack or connector swap; full carrier/installed-component current capability, cutout fit at ≤10 mm
thick, sufficient wire (2 inches preferred, never less than 1 inch excluding the connector), and the
battery connector may overhang into the cutout or be wire-connected into it with its own ≤10 mm height
limit and mandatory cutout-clearance accounting. Rev 0.12j establishes `requirements.md` Rev 1.0 as the
source of truth and records the user's clarified hard power limits and battery gates: **on battery,
total battery power <15 W AND total battery current <5 A** (CM5 7 W budget, optional documented 5 W
software cap if needed; display 1.75 W max at 70% brightness locked on battery); **with USB-C power
connected, 25 W excluding charging** (CM5 12.5 W + carrier 12.5 W) plus a separate thermally limited
charging budget with thermal/power detection and limiting; battery **≥5000 mAh** floor with pack/interface
rated for continuous 5 A/15 W worst-case output; 3-hour heavy-use target achieved via low-power/software
modes rather than 3 hours at full 15 W. **Rev 0.12k completes Phase 0 and satisfies G0:** selected
Techship SIM8260G-M2 `S2-10D2D-Z32KD` / B05 order code (in stock), BatterySpace `PL896474H-WR-V1`
5000 mAh/5 A/9.5 mm factory XT30U-F stock pack + LCSC `XT30PW-M20.G.Y` mating connector, Hirose
`FH12-22S-0.5SH(55)` FFC + Harwin `M20-8890345` power header, Amphenol `10164227-1004A1RLF` CM5
connectors, ATTEND M.2 B/M and mini-PCIe sockets + latches; heights verified for selected major
interfaces. Supplier deviations and evidence are recorded in `decisions.md` §7; `requirements.md`
Rev 1.1 adds EXC-11. Remaining items are Phase 1–7 implementation/verification work, not G0 blockers.
**Rev 0.13 completes Phase 1 and satisfies G1:** all remaining exact parts (STUSB4500QTR PD sink,
TLV320AIC3204IRHBT codec, USB2244I-AEZG-06-TR microSD reader, TPS22965DSGR/AP22653W6-7 load
switches, MCP9808T-E/MS sensor, active NTC/crystal/discretes/passives) selected with active
DigiKey stock evidence or approved exceptions; all custom/package-sensitive symbols and footprints
accepted and recorded in `symbol-pins.md`; final selected-part heights recorded in `rough-layout.md`
Rev 4.0; no unaccepted part placed. Phase 1 gate is GO; Phase 2 POWER schematic is next.
**Rev 0.14 incorporates the user's added full-phone requirements** (`requirements.md` Rev 1.2):
vibration motor/haptics (HAP-1), 9-axis IMU (IMU-1), battery charge/PD feedback and safety
(PWR-14–PWR-16), top-edge proximity + ambient light sensor (OPT-1), and barometer (BAR-1). Exact
Phase 1 selections completed with active DigiKey stock: Vybronics VC1027B200N + TI DRV2605LDGSR
haptics, CEVA/Bosch BNO086 9-axis IMU, ADI MAX17048G+T10 fuel gauge, Vishay VCNL4040M3OE
proximity/ALS, Bosch BMP581 barometer, TI TPD4E05U06DQAR + Diodes SMBJ12A-13-F USB-C ESD/VBUS
protection, KEMET C0603C225K4PACTU 2.2 µF, and Yageo 22 Ω/8.2 kΩ 0402 resistors; symbols/footprints accepted in `symbol-pins.md`
Rev 0.14, heights in `rough-layout.md` Rev 4.1, selections/feedback plan in `decisions.md` §9.
G1 remains satisfied at Rev 0.14; Phase 2 POWER schematic is next (now including the MAX17048
fuel-gauge/feedback signals and updated USB-C ESD).
**Rev 0.15 synchronizes the user's mounting-hole/cutaway/through-hole clarification**
(`requirements.md` Rev 1.3: DIM-4, PLT-3, PLT-4, MNT-1) and **completes Phase 2 / satisfies G2**:
the POWER sheet is populated and verified (162 components, 91 nets, ERC 0 errors, 1 intentional
cross-sheet warning for `PWR_HOLD`; netlist/ERC evidence in `evidence/phase2/phase2-power-netlist.net` and
`evidence/phase2/phase2-power-erc.json`). The design supersedes the unsuitable BQ29700/SI7288 protector with
BQ29702DSER + 2×CSD17578Q3A, adds the 1 µH IHLP5050CEER1R0M01 charger inductor, adds USB-C host
back-to-back P-FET isolation/lockout, completes charger/boost/3.3 V/1.8 V/modem-VBAT/feedback/latch
blocks, and records the current/thermal analysis and mandatory firmware/NVM provisioning items in
`decisions.md` §10. **G2 is GO at Rev 0.15; Phase 3 (remaining sheets) is next.**
**Rev 0.16 completes Phase 3 / satisfies G3 (2026-12-22):** Phase 3 was started on 2026-12-22 at
Rev 0.15 and completed the same day at Rev 0.16. All seven remaining sheets (`cm5`, `usb_data`,
`storage`, `modem_5g`, `meshtastic`, `display`, `audio`) are populated and wired via Copperpour:
171 Phase 3 components added (project total 333), 239 non-unconnected nets, 223 explicit no-connect
pins, 0 ERC errors, 9 benign `multiple_net_names` local-rail-alias warnings, 0 single-pin
non-unconnected nets, 0 shorts, 0 orphans, 0 missing footprints, page-fit clean on all sheets.
The Phase 3 implementation adds CM5 pin/GPIO mapping and I/O expander, USB mux/role/recovery,
M.2 NVMe + USB2244 microSD, SIM8260G-M2 + SIM + 1.8 V audio/UART translation, RAK19713 mini-PCIe,
official display FFC/power header, and complete audio codec/mux/amp/TRRS/earpiece/speaker/mic
architecture; documented in `decisions.md` §11, `symbol-pins.md` Rev 0.16 §9, and
`rough-layout.md` Rev 4.3; evidence in `evidence/phase3/phase3-full-netlist.net` and `evidence/phase3/phase3-full-erc.json`.
**G3 is GO at Rev 0.16; Phase 4 (schematic review, export, and freeze) is next.**
**Rev 0.17 completes Phase 4 schematic review/export/freeze work (2026-12-22):** requirements
Rev 1.4 incorporates the user's antenna-routing and no-indicator-LED/status-to-CM5 clarifications.
Final hierarchy: 337 components, 239 non-unconnected nets, 223 explicit no-connect pins, 0 ERC
errors / 9 reviewed benign rail-alias `multiple_net_names` warnings, 0 single-pin non-unconnected
nets, 0 shorts, 0 orphans, 0 missing MPN/footprint; BOM health 0 findings; 0 design-review errors
with 5 heuristic connection warnings and 5 test-point notes dispositioned. Completed all 128
Phase 3 passive MPN/Manufacturer fields + 0.1 µF→100 nF normalization and audit fixes C158, C159,
R97/R98; applied field autoplace readability cleanup; saved `evidence/phase4/phase4-netlist.net`, `evidence/phase4/phase4-bom.csv`,
`evidence/phase4/phase4-erc.json`, `evidence/phase4/phase4-design-review.json`, `evidence/phase4/phase4-readability.json`, and
`phase4-schematic-review.md` (full requirements/build-spec traceability matrix + SHA-256 freeze
hashes); updated `decisions.md` §12, `changelog.md` Rev 0.17, `symbol-pins.md` Rev 0.17, and
`rough-layout.md` Rev 4.4. **G4 technical conditions met and schematic frozen at Rev 0.17; Phase
5 subsequently completed and G5 satisfied at Rev 0.18 (2026-12-22). No ordering, fabrication, or
Phase 6 work started.**

## 3. Design controls and evidence rules

- `requirements.md` is the source of truth and hard-limit baseline for all further carrier-PCB
  development. Resolve conflicts in its favor; any deviation must be approved by the user and
  recorded in `requirements.md` and `changelog.md` before use.
- Use Copperpour MCP tools for **every** design-file modification; never hand-edit KiCad source
  files. Use absolute paths and read the reliability contract before mutations and dependent
  checks.
- Treat a successful tool response as insufficient by itself: inspect per-item results and use
  readback, netlists, ERC/DRC, renders, or other independent evidence.
- Distinguish live-editor, saved-file, and mixed-source evidence. PCB IPC work must use the exact
  board open in KiCad with IPC enabled; unavailable checks are not passes.
- Each custom/package-sensitive symbol or footprint must satisfy the physical pin-map acceptance
  contract in `symbol-pins.md`, including drawing view, orientation, duplicated pads, exposed pads,
  readback, and rendered inspection where required.
- Record major decisions and revisions in `decisions.md` and `changelog.md`. Apply the §5.b
  criteria in the strict order restated in `requirements.md` §10: DigiKey stock, 10 mm height,
  documentation/reviews, then power/size; use only the approved exceptions and deviation
  procedures in `requirements.md` §11.
- Do not order parts or fabrication without final stock/package checks and user approval.

## 4. Detailed phases

### Phase 0 — Reconcile the baseline and unblock design inputs

1. **Requirements baseline established (Rev 0.12j):** `requirements.md` Rev 1.0 is created as the
   **source of truth and hard-limit baseline** for all further carrier-PCB development. It records
   the carrier-PCB specifics: the hard total dimensions/height datum, total power limits and thermal
   requirements, modem requirements, battery and part requirements, the strict selection criteria
   order, and all approved exceptions with the procedure for using each. All entries that were not
   fully understood or conflicted across the markdown records were clarified by the user before
   inclusion. It intentionally does not fix exact part selection, placement, or rough design/outline;
   requirements define valid choices, precedence, and permitted deviations. The user clarified:
   - **Power:** on battery, total battery power **<15 W AND total battery current <5 A** (both
     simultaneous hard ceilings); CM5 **7 W** initial battery budget, with a documented software cap
     to **5 W** permitted only if necessary for power budgeting; display **1.75 W max** at **70%
     brightness locked on battery**; power supplies must always deliver required voltage; any major
     component budget below its maximum capability must be documented. With **USB-C power connected
     (excluding charging): 25 W total** — CM5 up to **12.5 W**, carrier PCB remaining **12.5 W**.
     Battery charging has a **separate budget** only for charging, maintaining safe thermal/charging
     conditions; charging and phone circuitry require thermal/power detection and power/thermal
     limiting circuitry.
   - **Battery:** capacity **≥5000 mAh floor** (higher preferred, but physical size, availability,
     and price take priority above the floor); pack and interface rated to sustain **5 A/15 W
     worst-case output continuously**; stock factory pack only (no custom/retermination/adapter/
     connector swap); **3-hour heavy-use target** achieved via low-power component selection,
     low-power modes, sleep/shutdown, and software—not by requiring 15 W continuous for 3 hours.
     The selected stock pack governs cutout envelope and connector (MIKROE-4475/XH2.54-2P are
     reference-only); battery may be sourced from any reputable stockist (DigiKey preferred).
   - **USB-C:** device-mode data, recovery flashing, host-mode data with explicit role/select,
     **5 V VBUS sourced in host mode**, plus USB-C power delivery and battery charging when attached.
   - **Dimensions:** hard outline limit only is the **120 × 189.5 mm** Touch Display 2 outline;
     118 × 189 mm and 1.6 mm four-layer are current design choices, not requirements.
   - **Modem:** criteria-based voice-capable 5G modem requirement (M.2 or mini-PCIe, documented
     bidirectional PCM/I2S call audio, global-first/US-second bands) plus the locked current
     **SIM8260G-M2 V1.11 interface envelope** (VBAT 3.135–4.4 V nominal 3.8 V, ≥3 A supply, 1.8 A
     Sub-6 peak, ≥420 µF local capacitance behind GPIO-gated load switch, 1.8 V audio domain).
     Exact MPN/hardware revision/B05 firmware was a selection/G0 confirmation item at Rev 0.12j;
     closed at Rev 0.12k item 8 / `decisions.md` §7.
   `decisions.md` and `changelog.md` Rev 0.12j record these clarifications. **No KiCad design file was
   modified.**
2. **Register reconciled through Rev 0.12g:** items 9 and 15 are resolved at their documented level;
   user architecture dispositions are recorded. The voice-capable modem change, technical-led
   SIM8260G-M2 selection, global/US region priority and alternate-source path are completed user
   decisions. The pre-Rev 0.12k order-code/B05/supplier and battery/display G0 blockers were closed
   in item 8 below; remaining items are Phase 1–7 implementation/verification (items 4, 7, 8, 10,
   12, 13 and 16).
3. **BQ25890 record corrected:** exact RTW package is 4 × 4 mm, **0.5 mm pitch**, 0.8 mm maximum
   height. `symbol-pins.md` now distinguishes 39 footprint pad objects from 25 unique pad numbers;
   final land-pattern/orientation inspection remains Phase 1.
4. **Height datum confirmed:** the user clarified that the 10 mm limit includes the carrier PCB
   and directly mounted hardware, including display cable attachments and the battery connector.
   The case-mounted display body and cutout battery body are excluded from that stack; battery
   thickness and display/case depth are separate checks. `rough-layout.md` Rev 3.7 applies this
   datum, but exact-part verification is still required before any system compliance claim.
5. **Schematic-blocking research disposition:**
   - CM5 official pinout is mapped, including MIPI0/USB3-0 separate physical pins. The user selected
     host/device USB-C with recovery; explicit pin 93/94/96/101 assignment and mux/recovery design
     remain (items 4, 11, 12).
   - Current official documentation lists NVMe boot mode `0x6`; firmware configuration and hardware
     testing remain open (item 3).
   - **USER selected a voice-capable modem change at Rev 0.12e**, superseding RM520N-GL and the
     Rev 0.12c keep-GL/validate-PCM disposition. At Rev 0.12g the user selected **SIM8260G-M2** as
     the technical lead for 5G data and voice, with global support first and US support second, and
     approved a reputable non-DigiKey source with sufficient stock. The former GL USB, ANT0–ANT3 and
     3.0 A/4.0 A values are historical only. Techship art. 11865 variant 003 lists exact global
     `S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2` **in stock, MOQ ≥1**. SIMCom documents broad
     global/US bands; V1.11 documents bidirectional PCM/I2S and VoLTE audio, 1.8 A Sub-6 peak and
     ≥3 A supply. The proposed exact order code still requires supplier confirmation of hardware
     revision, B05 audio/VoLTE and lifecycle, plus ≤10 mm height and USB/recovery/antenna mapping
     (items 1, 2, 13 and 14). Generic SIM8262E-M2 remains unacceptable without an audio-capable variant.
   - Exact low-profile sockets, CM5 socket, battery connector/cutout and display power interface
     remain Phase 1/3 work; the CM5IO reference FFC/ground mapping is documented, but the custom
     display implementation and official power-cable interface remain open (items 5–8).
   - Audio parts/topology remain open. The selected SIM8260G-M2 must have confirmed bidirectional
     PCM/I2S call audio on its exact hardware/B05 firmware and a 1.8 V interface compatible with the
     CM5 codec; no modem audio route is approved (items 10 and 13).
   - Battery/interface research: TinyCircuits ASR00008/ASR00012 and JST BM02B/SM02B are candidates
     only. BM02B with the SHR crimp plug has a JST SH/SHR assembly reference height of 6.3 mm
     (preliminary **7.9 mm** from carrier PCB bottom); the 4.9 mm SR/IDC value is not applicable.
     SM02B has 2.95 mm assembled height but was out of stock in the US DigiKey result.
     ASR00012 has conflicting 5.9 mm versus 8.5 mm maximum dimension documentation, and both TinyCircuits
     SH packs/interface are approximately 1 A. Exact cell capacity, plug/gender, lead, current capability,
     footprint, swelling and cutout fit remain Phase 0/1. The official display instructions preserve
     the three-position cable but do not identify its GPIO connector MPN. Harwin M20-8890345 is only a
     conditional low-profile candidate; physical mating and final mated height must be verified.
   - Direct microSD SDIO is CM5Lite-only, but the user selected universal USB-reader operation on
     USB3-1 at Rev 0.12c. Exact controller selection and common-VBUS review remain (items 4 and 12).
6. **Rev 0.12g records updated:** `decisions.md`, this roadmap and `changelog.md` now record the
   user's SIM8260G-M2 technical-lead selection, global/US priority and alternate-source exception,
   plus the proposed Techship B05 order code and remaining supplier gates. `rough-layout.md` Rev 3.7
   is the current layout record and includes the selected 52 mm modem zone and corrected SH/SHR
   7.9 mm BM-header screening value. `symbol-pins.md` retains its prior package records. **No KiCad
   design file was modified.**
7. **Rev 0.12i stock-only battery policy and candidate research:** `decisions.md`, `rough-layout.md`
   Rev 3.9 and `changelog.md` record the user's full-load, cutout-fit, three-hour-heavy-use and wire-length
   gates. **Only existing stock factory packs are allowed; no custom pack, retermination, adapter or
   connector swap is approved.** Akyga LP906090 has a factory 2.00 mm Pico-Lock housing but uses AWG 26
   leads (3.5 A/contact in the three-circuit rating) and showed 0 stock at Ropla, so it is rejected.
   The preliminary CM5 + modem simultaneous screen is 7.16 A at 3.0 V/90% before other loads; a complete
   budget remains required. Molex Pico-Lock 3.00 mm and JST VH side-entry are connector candidates only,
   with their own height/cutout-clearance and stock-pack verification open. A cutout/wire-located battery
   connector must be ≤10 mm tall and must not impede battery fit.
8. **Phase 0 exact selections and G0 closure (Rev 0.12k):** completed the Phase 0 part selection and
   evidence work recorded in `decisions.md` §7:
   - **Cellular modem:** selected exact Techship art. 11865 variant 003 **SIM8260G-M2
     `S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2` (B05)**, in stock, MOQ ≥1, lifecycle
     `end_of_life=false` (DigiKey `3781-SIM8260G-M2-ND` 0 US stock; approved EXC-1). SIMCom V1.11
     documents the required VBAT 3.135–4.4 V/≥3 A/1.8 A peak/≥420 µF, USB, I2S/PCM 1.8 V pins
     20/22/24/28/60, VoLTE AMR-WB and ANT0–ANT3 definitions for both hardware V1.03/V2.01; carrier
     design uses pins common to both and leaves V2.01-only SIM2 pins 40–48 NC. B05-specific release
     note is not publicly published; end-to-end call audio remains mandatory Phase 7 hardware test.
   - **Modem/storage/Meshtastic sockets + latches:** ATTEND **123A-30B00** M.2 Key B H3.0 (DigiKey
     1,300 stock) + **123A-30L1** latch (860 stock), **123A-30M00** M.2 Key M H3.0 (790 stock) +
     **123A-30L1**, and **119A-40A00-R02** mini-PCIe H4.0 (1,058 stock) + **119A-LATCH-40** H4.0
     latch (3,028 stock).
   - **CM5 connectors:** 2 × Amphenol **10164227-1004A1RLF** (DigiKey 6,232 stock; official 4.0 mm
     stack; 1.6+7.44=9.04 mm, 0.96 mm margin; 1001A1 out of stock).
   - **Display:** Hirose **FH12-22S-0.5SH(55)** 22-pin 0.5 mm bottom-contact right-angle FFC
     (DigiKey 17,612 stock; 2.0 mm height -> 3.6 mm stack) and Harwin **M20-8890345** 3-position
     2.54 mm right-angle SMT power header (DigiKey 4,003 stock; 2.5 mm height -> 4.1 mm header-only
     stack; center pin present-but-NC; official 5 V/covered-middle/GND cable preserved).
   - **Battery/interface:** BatterySpace **PL896474H-WR-V1** (ID #11267 option with factory
     XT30U-F plug; 3.7 V 5000 mAh, 78×65×9.5 mm, 5 A max discharge/5 A PCM, 3 in 18 AWG wire;
     active standard catalog pack option with quantity ordering and 5–7 business-day lead time, no
     explicit stock quantity published; approved EXC-3 battery source) plus AMASS
     **XT30PW-M20.G.Y** horizontal PCB male connector (LCSC C30170175, 7,542 stock observed on LCSC
     product page; 8.15 mm own height; exact AMASS 2023V1 spec: 2-pin right-angle, 5.0 mm pitch,
     20 A max, 600 V DC; new EXC-11 user-authorized Digi-Key exception). Pack body 9.5 mm ≤10 mm
     and fits the reference cutout envelope; mating connector can overhang at the cutout edge (own
     8.15 mm ≤10 mm) or direct-mount at 1.6+8.15=9.75 mm.
   - **Height/system check:** selected major interfaces all ≤10 mm (CM5 9.04, modem 6.90, RAK19713
     9.80, SSD 6.83–7.10, FFC 3.60, power header 4.10, battery connector 8.15 own/9.75 direct,
     battery body 9.5 separate check). Full all-part stack recalculation remains Phase 5.
   - **Supplier deviations:** detailed report recorded in `decisions.md` §7.3 for Techship modem
     (EXC-1), BatterySpace battery (EXC-3), and LCSC XT30 connector (new EXC-11 in
     `requirements.md` Rev 1.1). No other Digi-Key exception was used.
   - `decisions.md` §7 records all selections/evidence; `requirements.md` Rev 1.1 records EXC-11;
     `rough-layout.md` Rev 3.11 records selected heights. **No KiCad design file was modified.**

**G0 — Requirements baseline and design inputs consistent — SATISFIED at Rev 0.12k:** `requirements.md`
Rev 1.1 is the source of truth and all unclear/conflicting entries were clarified by the user before
inclusion. The §2.b height datum and architecture dispositions are confirmed, including universal USB
microSD, host/device USB-C with recovery and host VBUS, the preserved three-position display cable,
SIM8260G-M2 B05/global selection, stock factory battery policy, and Rev 0.12j power/battery limits.
The exact modem order code/firmware/stock, selected stock battery pack + mating connector, display
FFC/power header, CM5 connectors, sockets/latches, and selected-system height checks are recorded in
`decisions.md` §7 and satisfy the G0 design inputs. Remaining items — final footprint/symbol
acceptance, full BOM/placement, all-part stack-up, call-audio/firmware hardware verification, and
other tests — are Phases 1–7 work. **Phase 0 is complete.**

### Phase 1 — Finish component and library readiness

1. Building on the completed Phase 0 selections (`decisions.md` §7), select exact manufacturer part
   numbers and package suffixes for the remaining parts in the strict criteria order restated in
   `requirements.md` §10, observing only the approved exceptions in `requirements.md` §11. The battery
   is selected as BatterySpace `PL896474H-WR-V1` (stock factory pack, XT30U-F) with LCSC
   `XT30PW-M20.G.Y` mating connector; no custom pack, retermination, adapter or connector-swap
   exception is permitted. Display connectors are selected as `FH12-22S-0.5SH(55)` and
   `M20-8890345`; CM5 connectors as 2 × `10164227-1004A1RLF`; module sockets/latches as recorded in
   §Phase 0 item 8. Recheck the accepted RAK19713 and SIM8260G-M2 alternate-source deviations, exact
   Techship order code, hardware revision, B05 firmware, battery stock/lead time, LCSC connector
   stock, and all selected stock/lifecycle at BOM time; RM520N-GL is not a current sourcing selection.
2. Author and verify the **TPS61288 RQQ-11 footprint** from the TI package drawing/land pattern
   (completed in Phase 1, Rev 0.13: `piphone:VQFN-HR-11_RQQ0011A_exact`, 15 pad objects /
   11 unique pad numbers). Do not place an unaccepted custom part in the schematic.
3. Verify the USB-PD sink symbol/footprint against its exact MPN/package (**STUSB4500QTR**
   selected under SEL-1(a), superseding the earlier HUSB238 proposal). Create or select verified
   symbols and footprints for:
   - CM5 module and its 2 × 100-pin board-to-board connectors
   - Selected cellular M.2 Key B, mini-PCIe, and M.2 Key M 2230 sockets + latches (and their footprints)
   - USB-C, microSD, SIM, battery, display FFC/power, and TRRS connectors
   - charger/protection/boost/buck/load-switch circuitry and supporting passives
   - TLV320AIC3204, selected amplifier, microphones, earpiece, speaker, and buttons
   - added phone-function parts (Rev 0.14): Vybronics VC1027B200N vibrator + DRV2605LDGSR haptic
     driver, BNO086 9-axis IMU, MAX17048G+T10 fuel gauge, VCNL4040M3OE proximity/ALS, BMP581
     barometer, TPD4E05U06DQAR USB-C ESD and SMBJ12A-13-F VBUS TVS, and 2.2 µF VCNL4040 reservoir
4. For every custom part, reconcile datasheet leads, symbol pins, and footprint pads; read back
   symbol/footprint data and inspect orientation before acceptance.
5. Replace every estimated socket/connector height with vendor-drawing data and update the
   Z-height budget.

**G1 — Library acceptance complete:** all parts intended for the schematic have verified symbols
and footprints; no unaccepted custom part is placed; final heights are recorded.

**G1 closure (2026-12-21, Rev 0.13):** all remaining exact parts were selected under SEL-1(a)
with active DigiKey stock evidence or approved exceptions; TPS61288 RQQ-11 and all other custom
footprints were authored/read back; STUSB4500QTR replaced HUSB238; all 56 project symbols passed
the pin/footprint consistency audit; physical pin maps, orientation, corrected geometries and
acceptance evidence are recorded in `symbol-pins.md` Rev 0.13; final selected-part heights are in
`rough-layout.md` Rev 4.0; supersessions/deviation status are in `decisions.md` §8. **G1 SATISFIED.**
No schematic placement or PCB modification was performed. **Rev 0.14 supplemental G1 closure:** the
user's five added phone requirements (HAP-1, IMU-1, OPT-1, BAR-1, PWR-14–PWR-16) were added to
`requirements.md` Rev 1.2; eight new symbols/seven exact footprints were accepted in `symbol-pins.md`
Rev 0.14; selections/feedback plan in `decisions.md` §9; heights in `rough-layout.md` Rev 4.1.
**G1 SATISFIED at Rev 0.14.** Next: Phase 2 POWER sheet.

### Phase 2 — Complete and verify the POWER sheet

Implement the confirmed architecture: USB-C → **STUSB4500QTR** 9 V USB-PD sink (automatic 5 V
fallback) → **BQ25890** charging and NVDC power path → protected battery system
(**BQ29702DSER** + back-to-back **2× CSD17578Q3A**; supersedes the unsuitable
BQ29700DSER/SI7288DP-T1-GE3 combination, `decisions.md` §10.3.3) → **TPS61288LRQQR** boost to `+5V_SYS`, with
**TPS563201DDCR** 3.3 V buck, the **AP2112K-1.8** 1.8 V rail, **TPS22965DSGR**/**TPS22918DBVR**
load switches, power latch, gated 3.3 V rails for codec/cards/logic, and a separate modulated
**TPS55288RPMR** SIM8260G-M2 VBAT rail.

- Enforce the hard limits in `requirements.md` §2: on battery **<15 W AND <5 A** total; CM5 **7 W**
  initial battery budget with a documented **5 W** software-cap fallback only if needed for power
  budgeting; display **≤1.75 W** at **70% brightness locked on battery**; power supplies must
  always deliver required voltages. With USB-C power connected (excluding charging), **25 W** total:
  CM5 **12.5 W** + carrier PCB **12.5 W**. Battery charging shall have a separate budget used only
  for charging and maintain safe thermal/charging conditions. Document every major component budget
  below its maximum capability.
- Finalize USB-C power/CC, PD fallback, charger I2C/INT, ILIM, NTC/TS, CE/OTG/QON, battery
  connector, protector IC/back-to-back FETs, battery NTC, and all required decoupling. Include the
  required thermal/power detection and power/thermal limiting circuitry for safe assembled-device
  operation; implement the separate thermally managed battery-charging budget.
- Implement the **battery/PD feedback and safety additions (PWR-14–PWR-16):** add **MAX17048G+T10**
  fuel gauge (I2C 0x36, ALRT low-battery interrupt, 0.1 µF decoupling, independent of pack PCM),
  route STUSB4500 `ATTACH`/`POWER_OK3`/`ALERT` and BQ25890 `STAT`/`INT`/I2C ADC to CM5 GPIO/I2C,
  and implement the USB-C ESD network **TPD4E05U06DQAR** (D+/D−/CC1/CC2) + **SMBJ12A-13-F** on raw
  9 V-capable VBUS. Remove/supersede USBLC6-2SC6 on the USB-C port (its 5.25 V VBUS pin cannot be
  tied to 9 V PD VBUS). Verify short/open/NTC/reverse/backfeed/OV/UV/OC/thermal protection behavior
  across BQ25890, BQ29702 + 2×CSD17578Q3A, AP22653, the Q2/Q3 host-PFET isolation/lockout and NTC
  in the POWER sheet and budget.
- Size the boost inductor, feedback divider, bootstrap/capacitor network, compensation, and
  output capacitance from the datasheet. Include the optional parallel-boost DNP provision only
  if the accepted design requires it.
- Implement the power-latch states: off, button-triggered boot, CM5-held run, sleep/wake, clean
  shutdown, USB attached, and battery-only. Prevent backfeed and accidental battery drain.
- Provide the SIM8260G-M2 regulated **VBAT rail** (3.135–4.4 V, nominal 3.8 V) with at least 3 A
  supply capability, 1.8 A Sub-6 peak handling and ≥420 µF local capacitance behind a GPIO-gated
  load switch, plus the gated 3.3 V rail(s) for codec/cards/logic. Implement the selected
  **TPS55288RPMR** VBAT regulator (set 3.135–4.4 V, nominal 3.8 V; ≥3 A capability) and prove
  voltage droop, conversion losses and thermal behavior in the complete load budget; do not
  substitute a generic 3.3 V rail.
- Verify worst-case current and thermal budgets at minimum battery voltage, 5 V and 9 V input,
  simultaneous CM5/modem/display loads, charge termination, PD fallback, and all protection
  fault states, including proof that the on-battery limits and USB-C 25 W + charging budget are
  never exceeded. Confirm the selected stock battery/connector is rated for continuous 5 A/15 W.
- Run schematic connectivity checks, ERC, and an independent power-tree review; export the
  POWER-sheet netlist for tracing.

**Phase 2 closure at Rev 0.15 (2026-12-21):** implemented on `power.kicad_sch` (162 populated
components, 91 nets); components, values, BOM stock evidence, protection/charger/boost/rail/latch
design review, current/thermal analysis, firmware/NVM provisioning requirements and caveats recorded
in `decisions.md` §10; `symbol-pins.md` Rev 0.15 and `rough-layout.md` Rev 4.2 updated.
Verification: `validate_component_connections` 0 unconnected; `find_orphan_items` 0;
`run_erc` **0 errors, 1 warning** (`PWR_HOLD` single global label, intentionally awaiting CM5
connection in Phase 3); `evidence/phase2/phase2-power-netlist.net` and `evidence/phase2/phase2-power-erc.json` saved. Mandatory
carry-forward items: STUSB4500 NVM programming to 5 V/3 A + 9 V/3 A (PDO3 unused) before >5 V
sources; CM5 I2C configuration of TPS55288 (external FB 0.846 V) before modem load-switch enable;
firmware enforcement of battery <15 W/<5 A and USB-C 25 W/charger/source budgets; Phase 3
`PWR_HOLD`, `PWR_BUTTON_N`, `USB_CC1/2` CM5 connections and host-mode CC/Rp limitation; Phase 7
current/thermal/protection measurements. **G2 — Power architecture approved: SATISFIED
2026-12-21 at Rev 0.15.**

**G2 — Power architecture approved:** charger, protection, boost, rails, and latch pass design
review; ERC errors are resolved; current/thermal analysis and required netlist evidence are saved.

### Phase 3 — Complete the remaining schematic sheets

1. **CM5:** build the official 2 × 100-pin module interface and verify every bus assignment,
   mandatory PCIe control signal, power input, and intentional no-connect.
2. **USB_DATA:** route USB-C USB 2.0 data through the GPIO-controlled mux to CM5 or the optional
   RAK19713 USB path; implement the user-selected host/device + recovery behavior with explicit
   select, ESD, pin 93/94/96/101 role control, and recovery-flashing behavior. Provide **5 V VBUS
   sourcing with current limiting/protection in host mode**, and connect USB-C power delivery and
   battery charging when attached. Do not imply USB-C SuperSpeed support in v1 or use host mode as
   a recovery substitute.
3. **STORAGE:** connect the M.2 Key M 2230 PCIe lane with `PCIe_CLK_nREQ` and `PCIe_nRST`.
   Implement the user-selected USB card reader on USB3-1 DP/DM pins 163/165 for universal eMMC/Lite
   microSD operation. Document eMMC-primary/secondary-drive and Lite/NVMe-boot behavior; direct SDIO
   is not the selected architecture.
4. **MODEM_5G:** connect the selected SIM8260G-M2 M.2 3052 Key B socket using the pin map common to
   the V1.03/V2.01 hardware revisions documented in SIMCom V1.11, including USB/PCIe control,
   firmware-recovery signals, SIM, VBAT power gating and antenna connections (leave V2.01-only SIM2
   pins NC). Add the documented bidirectional PCM/I2S call-audio route for the exact selected B05
   order code and CM5 codec architecture, with the modem's 1.8 V audio domain and MCLK handled
   explicitly; final B05 call-audio validation remains Phase 7. RM520N-GL and its former allocations
   are not current.
5. **MESHTASTIC:** connect RAK19713 power, primary UART, optional muxed USB, and antenna path.
6. **DISPLAY:** reproduce the verified CM5IO ground/FFC mapping for DSI video/touch and preserve the
   user-selected official three-position GPIO power-cable interface (5 V / covered middle / GND);
   verify contact orientation and the exact low-profile mating implementation. Do not use the CM5IO
   +3.3 V rail as display 5 V power or infer a third supply function.
7. **AUDIO:** finalize codec, amplifier, microphone, earpiece, speakerphone speaker, TRRS detect,
   jack insertion routing, and all three operating modes.
8. Place the three side buttons and all remaining GPIO/card-detect/charger-control connections;
   confirm right-edge power/volume buttons and left-edge SD/SIM assignments.
9. **Added phone-function blocks (Rev 0.14):** implement **HAP-1** DRV2605LDGSR + Vybronics
   VC1027B200N vibrator (I2C/EN/IN-TRIG and OUT+/OUT− pads, gold-plated PCB contact pads, no PCB
   cutout); **IMU-1** BNO086 on CM5 I2C/SPI with H_INTN, BOOTN/NRST/CLKSEL/PS straps and CAP 100 nF;
   **OPT-1** VCNL4040M3OE at top edge (I2C 0x60, INT, 0.1 µF/2.2 µF, pins 2/5 tied to GND, optical
   apertures unobstructed); **BAR-1** BMP581 in I2C mode (CSB→VDDIO, SDO→GND, 0x46, INT, vent, no
   copper/solder mask under sensor); and MAX17048 fuel gauge feedback. Assign CM5 I2C buses/GPIOs
   and all required pull-ups/interrupts; document axes/optical/vent/magnetic keep-outs.

**Phase 3 closure at Rev 0.16 (2026-12-22):** started and completed on 2026-12-22; all seven
remaining sheets populated and wired through Copperpour. Evidence: `evidence/phase3/phase3-full-netlist.net`
(333 components, 239 non-unconnected nets, 223 intentional no-connect pins, 0 single-pin
non-unconnected nets, 0 missing footprints); `evidence/phase3/phase3-full-erc.json` (root ERC **0 errors, 9 benign
`multiple_net_names` warnings** at per-sheet local ground/rail alias anchors; Phase 2 `PWR_HOLD`
warning resolved); `validate_component_connections` valid/0 unconnected; 0 orphans; 0 shorts;
`annotate_schematic` dry-run 0 unannotated/duplicates; `check_schematic_page_fit` 0 findings on all
seven sheets; rendered inspection performed. New standard parts: `MCP23017-E/SS` (DigiKey 5,508
active) and 2.2 Ω `RC0402JR-072R2L` (DigiKey 48,716 active; observed 2026-12-22); project library
remains 66 symbols with `CM5_Connector_A` pin 78/86 electrical-type edits recorded in
`symbol-pins.md` §9. Carry-forward items (firmware power-up/sequencing, USB-C host CC limitation,
VCNL/BMP/haptics/card/button/keep-out placement, audio/modem B05 validation, minor text/field
overlap cleanup and optional zero-warning ERC polish) are recorded in `decisions.md` §11.9–§11.10.

**G3 — Full schematic complete:** every sheet is populated and wired, all required nets have a
complete path, intentional no-connects are identified, and cross-sheet labels/hierarchy pins agree.
**SATISFIED 2026-12-22 at Rev 0.16.**

### Phase 4 — Review, export, and freeze the schematic

1. Run ERC and schematic readability/connectivity checks; resolve errors and review every warning.
2. Export and inspect the schematic netlist and BOM. Check for missing power connections,
   duplicate/unintended nets, wrong pin numbers, wrong MPN/package suffixes, and absent footprints.
3. Trace the requirement matrix from `requirements.md` (source of truth) and specifications
   §§0–6 through the sheets: every requirement ID, CM5 variants, eMMC/no-eMMC, display touch,
   cards, buttons, unprotected-battery protection, USB-C host/device/recovery/VBUS/power/charging,
   single battery cutout, M.2 storage, modem, Meshtastic, audio, power/thermal limits, and all
   approved exceptions.
4. Save ERC/netlist/BOM/review evidence and update the changelog. Obtain approval to begin PCB
   creation.

**Phase 4 closure evidence at Rev 0.17 (2026-12-22):** requirements Rev 1.4 clarifications
recorded; ERC 0 errors / 9 reviewed benign `multiple_net_names` warnings (`evidence/phase4/phase4-erc.json`);
337-component netlist with 239 non-unconnected nets, 223 intentional NCs, 0 single-pin
non-unconnected nets, 0 missing MPN/footprint (`evidence/phase4/phase4-netlist.net`); complete 337-row BOM with
Reference/Value/Footprint/MPN/Manufacturer (`evidence/phase4/phase4-bom.csv`); BOM health 0 findings; design
review 0 errors with 5 heuristic warnings and 5 informational test-point notes dispositioned
(`evidence/phase4/phase4-design-review.json`); readability/page-fit reviewed (`evidence/phase4/phase4-readability.json`, all
8 child sheets page-fit clean); full requirements.md Rev 1.4 and build-spec §§0–6 traceability
matrix plus freeze SHA-256 hashes in `phase4-schematic-review.md`; `decisions.md` §12,
`symbol-pins.md` Rev 0.17, `rough-layout.md` Rev 4.4, and `changelog.md` Rev 0.17 updated. User
approval to begin Phase 5 PCB creation was requested at Rev 0.17; Phase 5 was subsequently
completed at Rev 0.18 with G5 satisfied (2026-12-22); no ordering or fabrication started.

**G4 — Schematic release approved:** no unresolved ERC errors; netlist/BOM correspond to the saved
schematic; requirements are traceable; design is frozen or changes are explicitly versioned.
**GO — satisfied 2026-12-22 (Rev 0.17).**

### Phase 5 — Create and verify the carrier PCB

1. Use the current design choice of a 1.6 mm, four-layer board at the 118 × 189 mm outline, within
   the hard 120 × 189.5 mm display outline limit (`requirements.md` DIM-1; the outline and stackup are
   design choices, not hard requirements). Keep all components and connection points on the top side
   as decided, subject to `requirements.md` PLT-3/EXC-5.
2. Implement the **single continuous battery cutout**, opening at the right edge near the bottom,
   sized from the selected stock factory pack BatterySpace `PL896474H-WR-V1` (78 × 65 × 9.5 mm)
   verified dimensions and required clearance; MIKROE-4475 is reference-only and does not fix the
   cutout or connector type (`requirements.md` EXC-4). Place the AMASS `XT30PW-M20.G.Y` mating
   connector on the top face at the cutout edge/overhang or wire-located arrangement facing the cell,
   mating the pack's factory XT30U-F plug; leave no copper, components, or routing in the cutout
   except the user-permitted battery-interface overhang or wire-located connector. Include the
   connector's full envelope in the battery clearance and verify its own ≤10 mm height limit
   (8.15 mm) or direct-mounted 9.75 mm stack; verify the pack 9.5 mm thickness with swelling/lead
   clearance.
3. Preserve the approved zoning: USB-C/audio bottom strip, SD/SIM left edge, right-edge buttons
   and cutout, all four card connections above the battery area, and power flow upward.
4. Place verified footprints and exact mechanical parts. Add flanking mounting provisions for
   USB-C insertion/removal rigidity and verify every side-access opening and connector mating
   direction.
5. Route high-current power with adequate copper/thermal vias and controlled ground returns to
   carry the worst-case 5 A battery / 15 W limits and the USB-C 25 W + charging budgets; route
   PCIe, USB 3.x, USB 2.0, DSI, and other required high-speed pairs according to their datasheets
   (direct SDIO is not approved; microSD uses the USB reader path). Separate audio analog, power
   switching, and RF areas; implement antenna keep-outs.
6. Recalculate the complete installed stack using actual part heights. Confirm the ≤10 mm hard
   limit using the confirmed direct-mounted-hardware datum, and verify the separate battery-body
   thickness, the Rev 0.12i/j cutout/wire-located battery connector's own ≤10 mm limit and cutout
   clearance, and the display/case envelopes.
7. Run DRC against the exact saved/live board with source evidence disclosed. Review every
   violation; generate Gerbers, drill, assembly/placement, BOM, netlist, and mechanical/3D review
   outputs for checking.

**G5 — Layout/mechanical/DRC approval:** DRC errors are resolved or explicitly dispositioned;
outline, single cutout, top-side connections, edge access, heights, clearances, and high-speed
routing are verified against evidence.

**Phase 5 closure evidence at Rev 0.18 (2026-12-22):** saved board 118 × 189 mm, 1.6 mm,
4-layer, 343 footprints (338 schematic + 5 board-only MNT-1 holes), 462 nets, 5,696 track
segments, 930 vias, 21 zones; single right-open battery cutout x 18..118/y 102..171; all 338
components on F.Cu; governing installed stack RAK19713 9.80 mm and XT30 9.75 mm, battery 9.50 mm
separate; high-current copper reinforcement, copper pours and thermal/stitching vias recorded in
`phase5-layout-review.md` §5; final DRC **0 errors / 0 unconnected** with warning dispositions
(silkscreen, redundant stubs, board-only mounting holes) in §6; ERC **0 errors / 9 benign
rail-alias warnings**; verified JLCPCB 4-layer capability recorded; Gerbers, drill, BOM, netlist,
placement, SVG/PDF, STEP and 3D renders in `exports/phase5/`; regenerated
`evidence/phase5/phase5-placement-audit.json`; `phase5-layout-review.md`, `phase5-mechanical-audit.md`,
`decisions.md` §13, `symbol-pins.md` §10, `rough-layout.md` Rev 5.0, and `changelog.md` Rev 0.18
updated. Residual Phase 6/7 items are explicitly tracked (fabricator impedance field-solver
confirmation, missing 3D model files in vendor footprints, silkscreen/dangling-stub cleanup,
fine-pitch/thermal/ripple bench measurements). No ordering, fabrication, Phase 6 audit, or Phase
7 hardware testing was started.

**G5 — Layout/mechanical/DRC approval:** **GO — satisfied 2026-12-22 (Rev 0.18).**

### Phase 6 — Independent audit and manufacturing release

1. Perform §5.f with a **fresh child process/subagent having no prior conversation context**.
   Give it only the specification and project documentation/design exports. Require a read-only
   audit with exact locations, evidence, severity, and recommended corrections; missing evidence
   must be reported as unavailable, never as a pass.
2. Audit both schematic and PCB against `requirements.md` requirement IDs, pin/footprint
   correctness, schematic-to-PCB connectivity, power protection and thermal/power limits, interface
   completeness, mechanical constraints, approved exception scope, and manufacturing data
   consistency.
3. Return findings to the design owner; make fixes only through Copperpour, rerun affected ERC/
   DRC/netlist checks, and obtain a fresh independent audit after material changes.
4. Perform final stock/MPN/package checks at the approved sources and document every remaining
   sourcing deviation, including the RAK19713 and SIM8260G-M2 alternate-source exceptions, the
   BatterySpace battery source (EXC-3), and the LCSC XT30PW-M20 connector source (EXC-11).
5. Generate the final manufacturing package: Gerbers, drill files, BOM with manufacturer/MPN/
   datasheet/footprint, assembly/placement data, and design-review reports. Verify the exported
   files against the frozen source revision.

**G6 — Design-complete carrier PCB:** independent audit findings are closed, final checks pass,
and the complete manufacturing package is ready for user release approval.

### Phase 7 — Hardware verification and acceptance

These tests are not yet performed. Complete them before calling an assembled carrier verified.

1. **Incoming/safety inspection:** verify MPN/package/orientation, solder quality, connector
   mating, protection circuitry, and as-built BOM against the approved package. Use a
   current-limited bench supply/battery simulator initially; connect a Li-ion cell only after
   protection and wiring are verified, following appropriate cell-safety procedures.
2. **Power tests:** verify 5 V USB-C default, 9 V PD negotiation/fallback, charge current and
   termination, separate charging thermal limit, NTC behavior, thermal/power detection and limiting,
   OV/UV/OC protection, boost output at battery extremes and full load, all power-latch states, and
   rail voltage/temperature under simultaneous loads. Prove on-battery operation stays **<15 W AND
   <5 A**, CM5 battery-mode budget (7 W, or documented 5 W software cap if used), display **≤1.75 W
   at 70% brightness locked on battery**, USB-C-connected **25 W excluding charging** split
   (CM5 ≤12.5 W, carrier ≤12.5 W), and required voltage delivery to all parts in every allowed state.
3. **CM5/storage tests:** test representative 4 GB/8 GB and eMMC/Lite modules; verify eMMC boot,
   Lite NVMe boot where supported, M.2 detection/read/write, secondary-drive behavior on eMMC,
   and universal microSD USB-reader operation on every supported CM5 variant.
4. **Display/USB tests:** verify official-display video and touch through the supplied FFC and
   5 V pin 2 / covered middle / GND pin 6 power interface; verify battery-mode 70% brightness lock;
   verify USB-C recovery flashing, device/host data, 5 V host VBUS sourcing, and USB-C power
   delivery/charging without unintended SuperSpeed assumptions.
5. **Modem/Meshtastic tests:** verify SIM, USB enumeration, antennas/GNSS, LTE/5G operation where
   coverage exists, NR disable/LTE-only mode, sleep/power-down and rail gating, plus RAK UART and
   LoRa transmit/receive.
6. **Audio/button tests:** verify handset, speakerphone, and wired-headset modes; microphone and
   jack detection; bidirectional PCM/I2S call audio on the exact B05 SIM8260G-M2 hardware/firmware;
   volume buttons and lock/power behavior including long press.
7. **Mechanical/soak tests:** measure the final installed height, battery fit (selected stock pack
   ≤10 mm thick, ≥5000 mAh, continuous 5 A/15 W capability, lead length), single cutout, side access,
   repeated USB-C insertion, display/chassis fit where available, and run charge/discharge,
   sleep/wake, boot/power-cycle, low-power-mode, and simultaneous-load thermal soak tests within the
   power limits.
8. Record results in a markdown verification report with requirement-by-requirement pass/fail
   evidence and any approved deviations.

**G7 — Validated assembled carrier:** all applicable tests pass, anomalies are resolved or
 formally accepted, and the verification report is complete.

## 5. Open-item disposition map

| Item(s) | Primary closure phase |
|---|---|
| Requirements baseline (`requirements.md`) | **Completed Rev 0.12j (Rev 1.0); updated Rev 0.12k to Rev 1.1 with EXC-11; updated Rev 0.14 to Rev 1.2 with HAP-1/IMU-1/OPT-1/BAR-1/PWR-14–PWR-16; updated Rev 0.15 to Rev 1.3 with DIM-4/PLT-3/PLT-4/MNT-1 mounting-hole/cutaway/through-hole rules; source of truth and hard limits for all further work** |
| Phase 0 part selections / G0 closure | **Completed Rev 0.12k — G0 SATISFIED:** exact modem/B05, battery pack/XT30 connector, display FFC/header, CM5 connectors, sockets/latches selected with stock/height evidence and supplier deviations recorded in `decisions.md` §7; remaining work is Phase 1–7 implementation/verification |
| Phase 1 remaining parts/library / G1 closure | **Completed Rev 0.13 — G1 SATISFIED; updated Rev 0.14 for added phone requirements — G1 SATISFIED:** exact remaining power/audio/logic/clock/discrete/passive plus haptics/IMU/fuel-gauge/ALS/barometer/USB-C-ESD selections, exact footprints and pin-map acceptance recorded in `decisions.md` §8–§9 and `symbol-pins.md` Rev 0.14/0.15; final selected-part heights recorded in `rough-layout.md` Rev 4.1/4.2; no unaccepted part placed |
| 1, 2, 14 — SIM8260G-M2 antennas, VBAT peak current and USB requirements | **Phase 2 VBAT rail + load switch + 844 µF bank Rev 0.15; Phase 3 MODEM_5G + MESHTASTIC + STORAGE complete Rev 0.16 (`decisions.md` §11.4–11.6):** exact Techship `S2-10D2D-Z32KD`/B05 selection and V1.11 common pin map; USB2/USB3.1 with AC caps + ESD, SIM, VBAT gating/control, I2S/UART/WoWWAN translation, RAK UART/USB/reset, M.2 NVMe PCIe lane; onboard modem/card antenna paths retained with Phase 5 keep-outs; TPS55288 I2C config and Phase 7 hardware/audio/RF verification carry forward |
| 3, 4, 11, 12 — CM5 boot, universal USB microSD, power button, USB-C role | **Phase 2 POWER-side pieces complete at Rev 0.15; Phase 3 CM5/USB_DATA/STORAGE/MESHTASTIC implementation complete at Rev 0.16 (`decisions.md` §11.2–§11.4, §11.6):** CM5 J3/J4 pin map + GPIO allocation + I/O expander, `PWR_HOLD` GPIO5, `PWR_BUTTON_N` pin 92, `nRPIBOOT` recovery SW2 pin 93, `USB_OTG_ID` Q14 role inverter pin 101, CC pins 94/96 explicitly NC with STUSB4500 ownership, TS3USB221 mux USB-C/RAK + DSEL blanking, M.2 PCIe lane 0, USB2244 microSD on USB3-1 DP/DM, RAK19713 UART/USB/reset; host-mode CC/Rp limitation and Phase 7 hardware/software validation remain; Phase 4 traceable/frozen at Rev 0.17 (`decisions.md` §12, `phase4-schematic-review.md`) |
| 5–8 — sockets, CM5 socket, battery connector/cutout, custom display implementation/power interface | **Phase 1 selections/library complete Rev 0.13; Phase 3 wiring complete Rev 0.16 (`decisions.md` §11.2, §11.4–11.7):** CM5 J3/J4, M.2 Key M/M.2 Key B/mini-PCIe sockets + latches, microSD/nano-SIM, display FH12 FFC + Harwin 3-position power header (pin 1 5 V / pin 2 NC / pin 3 GND), TRRS/audio/button/sensor wiring all placed; exact cutout/placement and final mated-height checks remain Phases 5 and 7; Phase 4 traceable/frozen at Rev 0.17 |
| 9 — charger/boost/PD | **Completed Phase 2 Rev 0.15 — G2 SATISFIED:** BQ25890 charger/NVDC, STUSB4500 PD sink (mandatory NVM programming to 5 V/3 A + 9 V/3 A), Q1 PD switch, host AP22653 + Q2/Q3 back-to-back PFETs + Q12/Q13 lockout, TPS61288 +5V_SYS boost, TPS563201 3.3 V, TPS22918 gated rails, AP2112 1.8 V, TPS55288 modem VBAT + TPS22965, BQ29702 + 2×CSD17578 protection, latch implemented and analyzed in `decisions.md` §10; firmware provisioning/power-budget and Phase 7 measurements carry forward |
| 10, 13 — audio parts/topology/call-audio path | **Phase 3 audio/modem implementation complete at Rev 0.16 (`decisions.md` §11.5, §11.8):** SIM8260G-M2 M.2 Key B pin map, SIM, VBAT power gating, USB/UART/I2S/control; TXS0108 1.8 V↔3.3 V translation; TLV320AIC3204 codec + three TS3USB221 I2S/MCLK route muxes between CM5 I2S0/GPCLK0 and modem I2S; PAM8302 speaker amp, earpiece on TRRS switch, CTIA headset mic/detect, two CMM mics; B05-specific call-audio and Phase 7 hardware tests remain; Phase 4 traceable/frozen at Rev 0.17 |
| 15 — rough-layout geometry and height datum | **Closure through Phase 5 Rev 0.18 (`rough-layout.md` Rev 5.0 §7):** geometry/datum resolved Rev 0.6/0.12b; requirements Rev 1.2/1.3/1.4 hard limits recorded; final placement, MNT-1 H4–H8 holes, single cutout, battery/XT30 envelope, installed stack (9.80 mm governing), zoning and antenna keep-outs completed `phase5-mechanical-audit.md`; remaining Phase 7 mechanical/fit checks tracked |
| 16 — §2.b datum and battery/display inclusion | **G0 selections closed Rev 0.12k; Phase 1–4 heights Rev 0.14–0.17; Phase 5 final stack and placement completed Rev 0.18 (`rough-layout.md` Rev 5.0, `phase5-mechanical-audit.md`):** BatterySpace pack 78×65×9.5 mm (≤10 mm) + XT30PW-M20 own 8.15/direct 9.75 mm, display FFC 3.6 mm/power header 4.1 mm, stacks CM5 9.04/RAK 9.80/SSD 6.83–7.10/modem 6.90 mm; complete all-part placement/height audit passed; case/chassis and Phase 7 mating/functional checks remain |
| Added phone functions (HAP-1, IMU-1, OPT-1, BAR-1, PWR-14–PWR-16) | **Requirements added requirements.md Rev 1.2; Phase 1 parts/library/height closure Rev 0.14; Phase 2 feedback/ESD/safety implementation Rev 0.15; Phase 3 sensor/haptic/feedback-routing implementation complete Rev 0.16 (`decisions.md` §11.2, §11.9); Phase 4 status/sensor routing to CM5 and no-carrier-LED clarification verified/traceable at Rev 0.17 (`decisions.md` §12.1, `phase4-schematic-review.md` §5):** Vybronics VC1027B200N + DRV2605LDGSR + USBLC6 ESD, BNO086 (0x4A + INT/RC reset), VCNL4040M3OE (0x60 + INT), BMP581 (0x46 + INT), MCP23017-E/SS gather of PD/charger/fuel-gauge/temp alerts and modem/haptic/RAK controls; MAX17048/MCP9808 remain on POWER; Phase 5 placement/keep-outs and Phase 7 verification remain |

## 6. Definition of done

The **design-complete carrier PCB** is reached at G6: complete schematic and PCB, verified
libraries, clean or dispositioned ERC/DRC, final height/mechanical checks, closed independent
audit, and a consistent manufacturing package. The **validated assembled carrier** is reached
only after G7 hardware testing. No fabrication, ordering, or validation claim should be made
without the corresponding evidence.
