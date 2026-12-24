# PiPhone Changelog

Records major milestones and revision points of the PiPhone carrier PCB design.
Newest entries are placed on top, per original build specification §5.a (verified/consolidated
into `requirements.md` and retained in `docs/build-specifications-traceability.md`). Each entry
begins with a brief summary, followed by the list of changes from the previous revision.

---

## Rev 0.20 — Phase 6 manufacturing hardening, bring-up test points, antenna cable-relief notches, USB-C role switch, and manufacturing package — 2026-12-23 (2026-12-24 user antenna/switch/render/scope correction)

Summary: Phase 6 manufacturing-hardening work on the carrier PCB, including the user-approved
DIM-4 exception for two rounded antenna cable-relief edge notches, bring-up test points, the
user-selected hardware USB-C host-mode CC role switch, corrected BMP581 under-sensor condition,
M1 haptics finish/manual-install treatment, revised flat-antenna selection/case-recess layout,
installed-device/mechanical fit verification, updated production/installed renders, complete
manufacturing/assembly/provisioning package, independent audit history, and three post-audit
correction passes. On **2026-12-24** the user directed antenna/switch/render/scope corrections:
antennas may lie over the battery cutout and must clear all five MNT-1 mounting holes; right-angle
side-actuated switches were rotated to face the right PCB edge; renders were corrected for
sideways switches, cellular cables through the top notch, and cable origins at the device
connectors; and case design/fabrication was separated as its own project. No parts were ordered
or fabricated; the fresh independent read-only audit of this revised snapshot returned ACCEPTED
for design/package readiness (no Critical/Major findings; minor doc/evidence clarifications
applied). Explicit user release approval and Phase 7 hardware testing remain required.

Changes from previous revision:
- **2026-12-24 user correction (antenna placement, side switches, renders, case scope):**
  - **Antennas:** removed unintended "no antenna over battery cutout" restriction; antennas may
    lie over battery cutout/battery region. New layout clears all five MNT-1 mounting screw holes
    H4–H8 with ≥5 mm centre-to-body clearance (min 6.0 mm at H8/ANT2): ANT0–ANT2 vertical
    columns x38–58/60–80/82–102, y87–177 with top feeds (48,87)/(70,87)/(92,87); AANI ANT3
    horizontal top row x0–119,y21–40 right feed assumed (118.5,30.5); LoRa x0–110,y59.9–80.9
    left feed (0,70.4) aligned at left R3 notch. All within 120×189.5 display footprint; no
    antenna-antenna overlap; residual LoRa overlap with two J7 NPTH socket locating-peg holes
    documented; J1/J2/J12 through-hole connector bodies clear. Worst cellular cable path now
    ~115.1 mm with ≥34.9 mm margin; LoRa ~11 mm with ~239 mm excess. PCB unchanged for antennas.
  - **Switches:** verified E-Switch TL3340AF160QG is right-angle side-actuated; prior board
    rotation 90° pointed actuators inward/left. SW1–SW4 rotated through Copperpour to -90° (270°)
    at same origins x=115.9, y=60/71/82/93 so side actuators/plungers face +X/right board edge
    (x≈117.7; 0.3 mm inside edge x118) for separate case side buttons. Signal pad 2 at x=116.8;
    four F.Cu signal stubs extended; GND zones refilled; DRC 0 errors/0 unconnected/418 warnings.
  - **Renders:** regenerated production/installed/antenna images and testpoint map: SW1–SW4 drawn
    as sideways actuators facing right edge; installed-back shows four cellular cables routed
    through top R3 notch to new feeds; antennas-flat-beside-board cables originate at actual
    modem ANT0–ANT3 MHF4 connectors and RAK19713 LoRa U.FL connector, pass through the notch, and
    end at antenna feeds (no longer originating at the notch).
  - **Scope:** PiPhone case design and fabrication plan is a **separate function and separate
    project** from the carrier PCB project; package documents record interface handoff only.
  - **Status:** fresh independent read-only audit of this revised snapshot returned **ACCEPTED**
    for design/package readiness (no Critical/Major findings; three minor doc/evidence
    clarifications applied). G6 still requires explicit user release approval; M6/HAP-1/
    MOD-3/5/6/AUD-3, full sourcing/order-time checks and all Phase 7 tests remain open/unavailable.
- **`requirements.md` Rev 1.5 (user-approved 2026-12-23):** updated DIM-4 with the approved
  exception for two rounded antenna cable-relief edge notches (top edge centered x = 77.0 mm,
  6.0 mm wide × 3.0 mm deep; left edge centered y = 69.5 mm, 6.0 mm wide × 3.0 mm deep), inside
  the existing modem and RAK antenna cable-exit corridors; all other requirements unchanged. A
  direct user direction (not a requirements revision) clarified antennas are mounted in the
  non-conductive case recess beneath the PCB at a negative datum (thickness does not count toward
  carrier DIM-2; ≥0.1 mm film/air gap to PCB; PCB not altered for antenna thickness).
- **Board hardening:** updated board to 403 footprints, 470 named nets, 5,840 track segments,
  942 vias, 21 zones; final saved board SHA-256
  `69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`; DRC 0 errors/0
  unconnected/418 warnings (413 board silkscreen + 5 board-only mounting-hole parity warnings),
  ERC 0 errors/9 benign rail-alias warnings; dangling stubs/duplicate vias cleaned; title-block
  revision 0.20 applied to board and all schematic sheets (Gerber job revision now 0.20).
- **USB-C host CC role switch (user chose “Implement hardware CC role switch”):** added U35
  `ADG1436YRUZ` dual SPDT (TSSOP-16, `USB_VBUS`-powered with C160 100 nF), R99/R100 22 kΩ 1%
  Rp pull-ups (YAGEO `AC0402FR-0722KL`). D1/D2 are connector `USB_CC1/2`; S1A/S2A are Rp;
  S1B/S2B are NC; U2 CC/CCDB remains on connector CC and CC1/CC2 are Hi-Z during U2 reset
  (STUSB4500 DS12499 Rev 8 §2.2.1). Second/third-audit corrections: raw `USB_HOST_EN` is
  hardware-gated by the Q12/Q13 source-attach lockout into `HOST_GATE_DRV`, which drives Q4 gate,
  U3 EN, U35 IN1/IN2, Q14 (`USB_OTG_ID`) and U2 RESET together; R51 changed to 1 kΩ;
  HOST_GATE_DRV global net matched board-wide (10 pads); ADG1436 truth table recorded
  (INx=1 selects SxA/Rp); source-after-host limitation and firmware deassert policy documented;
  isolated CM5 CC diagnostics at TP55/TP56; DRC 0 errors/0 unconnected. Phase 7 host/device/
  backfeed/power-up sequencing bench verification remains required.
- **Bring-up test points:** 56 top-side exposed SMD test pads (TP1–TP56; categories power/PD
  rails, CM5/display/audio/USB control, modem, Meshtastic/LoRa, storage, CM5 CC diagnostics)
  added as schematic symbols/footprints, excluded from BOM/position files and paste; map in
  `docs/testpoint-map.md` and `exports/phase6/assembly/piphone-testpoint-map.*`.
- **BMP581 correction:** removed under-body GND via and interior 3V3/SCL routing; added central
  1.16 × 1.16 mm F.Mask opening under U18 (20 µm clearance to pads; remainder of body masked) in
  the project footprint and board. Second-audit correction: enlarged the all-copper-layer pour
  keepout to the full 2.0 × 2.0 mm body (x 51.78..53.82, y 1.98..4.02) and refilled; filled
  copper readback is zero inside the body—only pad landings/radial fanouts; two GND stitching
  vias restore F.Cu islands; enclosure vent path remains Phase 7.
- **M1 haptics correction:** removed F.Paste from M1 spring-contact pads; ENIG finish configured;
  M1 excluded from automatic placement file; added manual-install/chassis-pocket retainer
  specification (`exports/phase6/assembly/m1-retainer-specification.md`); conservative installed
  height 5.15 mm; third-audit arithmetic correction: nominal installed motor height 2.90 mm above
  PCB / 4.50 mm from PCB bottom; independent worst-case envelope 5.30 mm adopted (earlier 5.15
  target superseded); case bridge is case-side above motor, not carrier stack;
  external case-retainer user acceptance remains open.
- **Antennas revised (2026-12-23 text superseded by 2026-12-24 layout above):** 3× TE Linx `L000848-09` for ANT0–ANT2 (90×20×0.15 mm, MHF4L, 150 mm
  Ø1.13 mm, 617–5000 MHz, efficiency 50.0–74.1%, avg gain -3.0 to -1.31 dBi, VSWR max 1.9–2.9),
  1× Abracon `AANI-FB-0179-4` 5G/4G+GNSS L1 combo for shared ANT3 (119×19×0.2 mm, MHF4, 150 mm
  Ø1.13, cellular 698–960/1710–2690/3300–5925 MHz + GNSS 1565–1612 MHz; VSWR 3.2/1.5/2.5/2.5/3.3;
  max efficiency 73/30/70/71/56%; stock unavailable/order check), and 1× Siretta
  `ECHO36B/0.25M/IPEX/S/S/26` LoRa (110×21×0.2 mm, Ø0.81 mm 250 mm, low-profile 2.0 mm-max
  U.FL/MHF1 class required, 75.51/68.45% efficiency, VSWR 1.72/2.12); layout updated within
  120×189.5 mm display footprint in case recess beneath PCB (negative Z, ≥0.1 mm film/air gap,
  case recess ≥1.2 mm; no PCB alteration; earlier horizontal-row/no-battery-overlap placement
  superseded by 2026-12-24 layout); AANI feed right end assumed (confirm drawing); RAK low-profile
  plug derivation documented; rejected prior FXP14/Molex and L000848 ANT3-only GNSS gap
  documented. Installed RF/GNSS/plug-height confirmation unavailable.
- **STUSB4500 NVM provisioning gate:** added mandatory 5 V-only controlled provisioning
  procedure/fixture (5 V/3 A + 9 V/3 A, PDO3 disabled, readback/traveler) and power/firmware
  sequencing notes (`exports/phase6/assembly/stusb4500-nvm-provisioning.md`,
  `power-firmware-requirements.md`).
- **Manufacturing package:** added F.Paste/B.Paste Gerbers (`.gbr` names), ENIG/impedance job
  metadata, fabrication drawing/notes, assembly notes (corrected U35/U2 topology and U18 mask
  wording), M1 retainer and antenna case-installation docs; BOM 93 rows (all
  MPN/Manufacturer/Footprint/Datasheet; 92/93 DigiKey, J2 LCSC EXC-11; R51 moved to 1 kΩ group),
  POS 341 rows (M1 manual excluded), netlists, CAD/2D/STEP, renders/testpoint map; added SEL-2
  acceptance records for U35/M1/U18 (`docs/symbol-pins.md` §11, including ADG1436 truth table),
  XT30U-F mating-plug envelope, 34/56 inclusive (25 strictly interior) card-shadow TP count,
  ODB++ populate-filter note, H3/H9 latch handling, title-block revision 0.20, D101→D1 and stale
  NVM/firmware net-name fixes, and expanded SOURCE/MANIFEST hash scope. Updated
  `docs/phase6-mechanical-fit-audit.md`, `phase6-sourcing.md`, `phase6-manufacturing-review.md`,
  `docs/decisions.md`, `README.md`, roadmap, and evidence JSON.
- **Independent audit:** initial fresh-context audit returned REJECTED (C1–C4, M1–M10); first
  correction pass applied. Second fresh independent read-only audit returned REJECTED with
  residual C3 host-gating/docs, M2 pour ring, M6 skew/impedance, SEL-2 records, DIM/XT30/cable
  reach, HAP-1 external retainer, MOD-5 GNSS mapping/B05 audio, M7 and minor docs; second
  correction pass applied. Third fresh independent read-only audit returned REJECTED with residual
  C3 source-after-host limitation/Q14 raw OTG_ID/ADG1436 polarity evidence, M6 skew/impedance,
  HAP-1 retainer arithmetic/acceptance, GNSS L1 antenna coverage, unavailable external evidence,
  and minors (stale net refs, D101, revision metadata, ODB populate/H3-H9, rough-layout pointer);
  third correction pass applied as above. **Fresh independent re-audit required before G6.**
  Unavailable evidence (SEL-4 full stock check, battery cert, modem B05 written confirmation,
  RAK/Siretta/Abracon stock/connectors, GNSS installed RF, field-solver impedance confirmation,
  M6 length validation, HAP-1 physical retention, M7 power governor, Phase 7 hardware/RF/
  mechanical tests) is reported unavailable, not passed.

---

## Rev 0.19 — Repository cleanup, README, and build-specification consolidation verification — 2026-12-23

Summary: Reorganized the project into a GitHub-style repository root while preserving the final
KiCad design. Verified the original `piphone build specifications.txt` line-by-line against
`requirements.md` Rev 1.4 and the project markdown records, recorded the traceability mapping,
and removed the original text after verification. Added the project README with overview,
directory rules, final PCB location, local-copy/view instructions, contribution guidance,
issue/PR guidelines, and the mandatory hard-requirements/AI rule; established Apache License 2.0
attribution with the full license text saved in the root `license` file. No electrical design content,
`requirements.md`, or KiCad board copper was changed; final board SHA-256 remains
`def2636055b0a6ab2193c452999f64c23952c4fdab44fc603d640a264b0eaa35`.

Changes from previous revision:
- **Root folder cleanup:** root now contains only `README.md`, `changelog.md`, `requirements.md`,
  `license`, `piphone.kicad_pcb` (single master final PCB design file), and the `images/`
  landing-page folder (copied 3D top/bottom renders from the Phase 5 exports), plus organized
  subfolders `docs/`, `schematics/`, `exports/`, and `evidence/`.
- **KiCad project organization:** moved all schematic sheets (`piphone.kicad_sch` and eight child
  sheets), `piphone.kicad_pro`, `piphone.kicad_prl`, project libraries (`piphone.kicad_sym`,
  `piphone.pretty/`), library tables, and `.history/` into `schematics/`; retained the final board
  at root `piphone.kicad_pcb` with relative link `schematics/piphone.kicad_pcb -> ../piphone.kicad_pcb`.
  Verified the project opens from `schematics/piphone.kicad_pro`, project-path DRC reports
  **0 violations / 0 unconnected items**, netlist export succeeds, and root `piphone.kicad_pcb`
  renders directly in KiCad/kicad-cli. Updated documentation path references accordingly.
- **Docs/evidence/exports:** moved markdown records to `docs/`; Phase 2/3/4/5 JSON/BOM/netlist/
  placement-audit files to `evidence/phaseN/`; Phase 5 Gerber/drill/2D/3D/review outputs to
  `exports/phase5/`. Added `docs/build-specifications-traceability.md` mapping every original
  build-specification section to `requirements.md` IDs and project records; verified no gaps and
  deleted `piphone build specifications.txt` (requirements.md was not modified).
- **README:** added landing-page images, project synopsis, current status, directory explanation
  and maintenance rules (including `license` in the root file list and folder tree), final PCB
  location and KiCad open instructions, local clone/pull instructions, current-state viewing
  guide, and industry-standard issue/PR contribution guidelines; explicitly states the hard rule
  that `requirements.md` cannot be changed or modified without direct user approval and that AI
  contributors/agents must read and strictly follow it.
- **License:** added Apache License 2.0 attribution for the project, saved the full license text
  copied from `https://www.apache.org/licenses/LICENSE-2.0.txt` as the root `license` file, and
  documented at the bottom of `README.md` that the project uses Apache License 2.0 and that the
  `license` file resides in the root directory.
- **No execution work:** no ordering, fabrication, Phase 6 audit, or Phase 7 testing started.

---

## Rev 0.18 — Phase 5 carrier PCB layout, mechanical audit, routing, DRC, and G5 closure — 2026-12-22

Summary: Completed Phase 5 carrier PCB creation from the frozen Rev 0.17 schematic hierarchy:
4-layer 1.6 mm 118 × 189 mm board with single right-open 100 × 69 mm battery cutout, five MNT-1
φ3.2 mm mounting holes, all 338 schematic components (337 electrical + added mechanical latch
H9) plus five board-only holes placed on the top side, full routing, copper pours/keep-outs, DRC
disposition, mechanical/height audit, and Gerber/drill/placement/BOM/netlist/3D/2D review exports.
Resolved the KiCad 10.0.9 debug assertion on non-closed `fp_poly` outlines via versioned
project-local footprint copies, converted embedded/unsupported footprint geometry for Specctra
DSN export (microSD zones as board rule areas; MEMS mic segmented custom pad as equivalent
standard rect pads), and restored USB-C J1 to the exact accepted oval-slot standard footprint
after SES routing. Recorded final placement/cutout/antenna/height evidence in
`docs/phase5-mechanical-audit.md`, `docs/phase5-layout-review.md`, and `evidence/phase5/phase5-placement-audit.json`.
**G5 — layout/mechanical/DRC approval satisfied at Rev 0.18; no ordering or fabrication
performed.** No Phase 6 independent audit or manufacturing-release work was started.

Changes from previous revision:
- **Board setup:** 118 × 189 mm outline within the 120 × 189.5 mm hard limit; one closed polygon
  with the single right-open battery cutout x 18..118, y 102..171; 1.6 mm four-layer stackup
  (F.Cu/In1.Cu/In2.Cu/B.Cu, 0.035 mm copper, 0.2/1.04/0.2 mm FR4 εr 4.5/tanδ 0.02); MNT-1 NPTH
  φ3.2 mm holes H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184), H8 (108,94).
- **Placement/zoning:** all 338 schematic components + 5 holes placed top-side through Copperpour:
  USB-C J1 bottom-centre (59,185.3), TRRS J12 (22,180.5), speaker SPK2 (85,180.3), mics U31/U32,
  vibrator M1 (42,180), U20/Y1 in the bottom strip; SIM J8 (10,113) and microSD J6 (8.9,153) on
  the left rail; power band J2 XT30 (29,95.5) at the cutout edge + L1–L4/U4/U8/U9/U13;
  CM5 body x 4..59/y 10..50 with J3 (29,13)/J4 (29,47) rot0; modem J7 (77,70)+H2 (77,19); SSD
  J5 (105,48)+H1 (105,19); RAK J9 (55,69.5)+latches H3 (8.9,59.45)/H9 (8.9,83.65); four right-edge
  buttons SW1–SW4 at x=115.9; top-edge J10/J11/U17/U18/U16/SPK1. All four card envelopes above the
  battery cutout; no component inside the cutout; zero placement clearance/edge/hole errors (only
  unconnected-item errors before routing).
- **Mechanical/height:** selected pack 78 × 65 × 9.5 mm envelope x 38..116/y 104..169 with 20 mm
  left connector/lead corridor, 2 mm right/vertical clearance; XT30 opening faces cutout with
  9.75 mm stack; under-CM5/module/card shadow height limits enforced (≤2.5/2.5/3.2 mm); governing
  installed stack RAK19713 **9.80 mm** ≤10 mm (0.20 mm margin), CM5 9.04, XT30 9.75, battery body
  9.50 separate; full table in `docs/phase5-mechanical-audit.md` / `docs/rough-layout.md` Rev 5.0.
- **Antenna/keep-outs:** copper rule areas `MODEM_ANT_CABLE_EXIT` (x 62..92, y 0..14.5) and
  `RAK_ANT_CABLE_EXIT` (x 0..8, y 62..77) to the board edge; `BMP581_UNDER_SENSOR` keepout;
  microSD keep-outs as five board rule areas; CM5 left-end wireless-antenna ground cutout and
  component-free left end; no carrier RF connector per MOD-5/MSH-1 Rev 1.4; no LEDs per CM5-8.
- **Footprint/library compatibility (versioned Phase 5 deltas, `docs/symbol-pins.md` §10):** clean
  project-local WSON-6 and Texas UQFN-10 copies with 3-unique-vertex closed pin-1 `fp_poly`
  (fixed KiCad assertion; U5/U19/U28–U30); clean microSD footprint copy without embedded zones
  (J6, equivalent rule areas); clean MEMS mic copy with four standard rect GND ring pads replacing
  custom arc pad (U31/U32); added mechanical H9 second mini-PCIe latch (`119A-LATCH-40`);
  USB-C J1 exact accepted standard footprint restored in final board after temporary DSN-only
  round-drill surrogate. `schematics/piphone.kicad_sym` remains 66 symbols; schematic electrical nets
  unchanged; 338 components (337 electrical + 1 mechanical) + 5 board holes = 343 footprints.
- **Routing/high-current reinforcement:** all 462 declared nets are routed/connected (5,696 track
  segments, 930 vias, 343 footprints); final DRC reports **0 errors / 0 unconnected**. High-current
  paths were reinforced through Copperpour: added parallel wide routes on BAT_PACK_P
  (1.2 mm J2→C15 + two 0.5 mm C15→U4 routes + B.Cu/F.Cu corridor pours 15.1 mm²), BAT_PACK_N
  (+1.5 mm route, 2.7 mm combined with 1.2 mm), PROT_MID (+1.5 mm route, 2.7 mm combined),
  USB_VBUS (+1.5/1.0 mm routes across left rail/bottom/upper path; net 342.6 mm ≥0.8 mm),
  CHG_VBUS (+1.5 mm Q1→C8 and +0.5 mm Q1→near-U4 routes), +5V_SYS (+2.0 mm U8→J11 route, 3.2 mm
  combined), VSYS (+0.3 mm local route), MODEM_VIN (+0.5 mm route), MODEM_SW1 (+1.0 mm route),
  BUCK_SW (+1.0 mm route) and BUCK_BST (+0.5 mm); CHG_PMID received five same-net copper pours
  (91.5 mm² on F.Cu/In2/B.Cu/In1). Thermal/stitching additions include 2×0.45 GND vias in U9,
  1×0.60 GND via in U14, 3 GND stitching vias for new pour islands (24 GND vias total) and the
  footprint thermal-via arrays on U4/U20. IPC-2221/resistance calculations and residual
  fine-pitch/thermal items are recorded in `docs/phase5-layout-review.md` §5.3.
- **DRC/ERC/dispositions:** final `run_drc` on the live-synced saved board (SHA-256
  `def2636055b0a6ab2193c452999f64c23952c4fdab44fc603d640a264b0eaa35`) is **0 errors, 0
  unconnected**, with only non-electrical dispositions: 375 silkscreen legend/outline/edge
  warnings, 6 redundant track stubs, 1 dangling stub via and 5 expected board-only mounting-hole
  `extra_footprint` parity notices; no hole-to-hole/co-located-hole or clearance warnings remain.
  Verified JLCPCB 4-layer 1 oz capability (0.09/0.09 mm trace/space, 0.2 mm drill/0.45 mm via,
  ≥0.20 mm copper-to-edge) and recorded the generic design-review DFM heuristic disposition in
  §2/§6. Final ERC is 0 errors / 9 benign rail-alias warnings; embedded symbol caches for
  J1/J6/U31/U32 were refreshed from the project library with no `lib_symbol_mismatch`.
- **Exports/review:** generated final Gerbers + Excellon drill (12 files), front/back SVG, all-
  copper PDF, front pick-and-place CSV, grouped BOM CSV, KiCad netlist, DRC/ERC JSON, STEP model
  and top/bottom 3D render PNGs under `exports/phase5/`; regenerated
  `evidence/phase5/phase5-placement-audit.json` from final placement (all 338 schematic footprints F.Cu).
  3D model audit recorded 292 valid / 51 missing-or-broken references in vendor/project
  footprints (documented as a model-library gap; height audit uses vendor drawings). Visual
  inspection confirmed outline, single cutout, holes, top-side placement and keep-outs.
  `docs/decisions.md` §13, `docs/rough-layout.md` Rev 5.0, `docs/symbol-pins.md` Rev 0.18,
  `docs/phase5-layout-review.md`, `docs/phase5-mechanical-audit.md`, and `docs/roadmap.md` Rev 0.18 updated;
  no ordering, fabrication, or Phase 6 independent audit started.

---

## Rev 0.17 — Phase 4 schematic review, export, traceability, and freeze complete; G4 approval pending — 2026-12-22

Summary: Completed Phase 4 schematic review/export/freeze for the PiPhone carrier. Incorporated the
user's Rev 1.4 clarifications into `requirements.md` (onboard modem/RAK19713 RF connectors satisfy
the carrier antenna connection point with carrier cable-routing-to-edge requirements; no carrier
indicator LEDs; all status/sensor data routed to CM5 for screen/software processing). Ran root ERC
(0 errors, 9 reviewed benign rail-alias warnings), full connectivity/orphan/short/page-fit checks,
readability/field-autoplace cleanup, netlist/BOM export, BOM health and design-review audits.
Completed MPN/Manufacturer fields on all 128 Phase 3 generic passives, normalized 0.1 µF→100 nF,
and made three targeted audit fixes (C158 local decoupling at U25; R97/R98 display I2C pull-ups;
C159 10 µF +1V8 bulk). Final hierarchy has **337 components, 239 non-unconnected nets, 223
intentional no-connects, 0 missing MPN/footprint, 0 single-pin nets, 0 shorts, 0 orphans, 0 ERC
errors**. Saved `evidence/phase4/phase4-netlist.net`, `evidence/phase4/phase4-bom.csv`, `evidence/phase4/phase4-erc.json`,
`evidence/phase4/phase4-design-review.json`, `evidence/phase4/phase4-readability.json`, and `docs/phase4-schematic-review.md` with full
requirements/build-spec traceability matrix and freeze SHA-256 hashes. Schematic frozen at Rev
0.17; **G4 technical conditions are met and user approval to begin Phase 5 PCB creation is
pending.** No PCB edits, ordering, fabrication, or Phase 5 work was started.

Changes from previous revision:
- **`requirements.md` Rev 1.4:** user-authorized clarifications recorded in MOD-5 (modem RF
  connector satisfies antenna connection point; carrier must route/cable-clearance to PCB edge),
  MSH-1 (RAK19713 onboard antenna connector satisfies connection point; carrier edge cable routing),
  and new **CM5-8** (no carrier indicator lights/LEDs; all indications on PiPhone screen; all
  carrier status/sensor data — battery, charger/PD/fault telemetry, board temperature, USB host
  fault, IMU, proximity/ALS, barometer, haptics, modem/Meshtastic control/status and card
  detection, audio/jack state — routed to CM5).
- **BOM completion:** all 128 Phase 3 generic R/C components now carry exact MPN/Manufacturer
  fields; `0.1uF` values normalized to `100nF` with Murata `GRM155R71C104KA88J`. New BOM export
  `evidence/phase4/phase4-bom.csv` contains all 337 components with Reference, Value, Footprint, MPN, Manufacturer
  (and optional DigiKey/Datasheet columns); `check_bom_health` = 0 findings. SEL-4 final
  distributor stock/lifecycle checks remain before ordering.
- **Phase 4 audit fixes (all standard accepted passives, no new library part):** added **C158**
  100 nF on U25 `USBLC6-2SC6` VBUS (`3V3_PERIPH`→GND) on `modem_5g.kicad_sch`; added **R97/R98**
  4.7 kΩ pull-ups on `DISPLAY_I2C_SDA`/`DISPLAY_I2C_SCL` to `CM5_3V3` on `display.kicad_sch`;
  added **C159** 10 µF on `+1V8`→GND on `audio.kicad_sch`. Cleared the one decoupling audit error
  and the +1V8 bulk-cap warning; remaining connection-audit warnings and all test-point infos
  were reviewed/dispositioned (no unresolved errors).
- **Readability/ERC:** field autoplace applied via Copperpour on seven sheets; `check_schematic_page_fit`
  0 findings on all eight sheets; remaining `check_schematic_overlaps` items are benign dense-pin
  text/anchor-wire cosmetics (`evidence/phase4/phase4-readability.json`). Root ERC remains **0 errors / 9 reviewed
  `multiple_net_names` warnings** at intentional per-sheet rail alias anchors (`evidence/phase4/phase4-erc.json`).
- **Netlist/connectivity:** `evidence/phase4/phase4-netlist.net` = 337 components, 239 non-unconnected nets, 223
  explicit no-connect pins, 0 single-pin non-unconnected nets, 0 missing MPN, 0 missing/unresolved
  footprints; `validate_component_connections` valid/0 unconnected; 0 shorts; 0 orphans.
- **Review/traceability/freeze:** `docs/phase4-schematic-review.md` records full requirement matrix
  (requirements.md Rev 1.4 all IDs and build specifications §§0–6), warning/audit dispositions,
  status/sensor routing table, antenna routing clarification, and SHA-256 freeze hashes of
  schematics, library, project, evidence, and requirements. `docs/decisions.md` §12, `docs/rough-layout.md`
  Rev 4.4, `docs/symbol-pins.md` Rev 0.17 (Phase 4 passive-instance note), and `docs/roadmap.md` updated.
  **G4 technical conditions met; awaiting user approval to begin Phase 5 PCB creation.** No PCB,
  ordering, or Phase 5 work started.

---

## Rev 0.16 — Phase 3 remaining schematic sheets complete and verified; G3 satisfied — 2026-12-22

Summary: Completed Phase 3 by populating, wiring, and verifying all seven remaining schematic
sheets (`cm5`, `usb_data`, `storage`, `modem_5g`, `meshtastic`, `display`, `audio`) through
Copperpour MCP tools. The full hierarchy now contains **333 components** (162 POWER + 171 Phase 3),
**239 non-unconnected nets**, and **223 explicitly flagged no-connect pins**, with **0 ERC errors**
(root `schematics/piphone.kicad_sch`, 9 benign `multiple_net_names` warnings from local ground/rail aliases
tied to power-symbol anchors), **0 single-pin non-unconnected nets**, **0 shorted nets**, **0
orphans**, and **0 missing footprints**. `requirements.md` remains Rev 1.3 unchanged; no PCB
edits, ordering, fabrication, or Phase 4 work started. **G3 is satisfied at Rev 0.16.**

Changes from previous revision:
- **CM5 sheet (`cm5.kicad_sch`, A0):** populated J3/J4 `CM5_Connector_A/B` (all 200 module pins
  mapped/flags), power/ground/decoupling (`+5V_SYS`, `CM5_3V3`), full GPIO allocation (I2C3 on
  GPIO6/7, UART3 GPIO8/9, UART4 GPIO12/13, I2S0 GPIO18–21, GPCLK0 GPIO4, direct control/interrupt
  GPIOs, volume buttons GPIO2/3, `PWR_HOLD` GPIO5, `USB_HOST_EN` GPIO10 + Q14 open-drain
  `USB_OTG_ID` inverter, `USB_MUX_SEL` GPIO11, `AUDIO_ROUTE_SEL` GPIO14, `HAPTIC_TRIG` GPIO27,
  `MODEM_WOWWAN_N` GPIO26), `PWR_BUTTON_N` on pin 92, `BOOT_N` recovery button SW2 on pin 93,
  CC1/CC2 pins 94/96 explicitly NC (STUSB4500 owns CC), pin 101 role control, and explicit NCs for
  unused Ethernet/Fan/SDIO/HDMI/MIPI1/USB3-1-SS/LED/PMIC/EEPROM/1.8 V output pins. Added
  U15 `MCP23017-E/SS` (0x20) for all slow power/charger/PD status and modem/haptic/RAK control
  lines; U16 `BNO086` (0x4A), U17 `VCNL4040M3OE` (0x60), U18 `BMP581` (0x46), U33
  `DRV2605LDGSR` + M1 `Vybronics VC1027B200N` + U34 `USBLC6-2SC6` output ESD, and SW2–SW4 side/
  recovery buttons. Added local decoupling, sensor bias/pull-ups, haptic ESD/pulldowns, I2C/ENV
  pull-ups, and PWR_FLAGs for filtered rails.
- **USB_DATA sheet (`usb_data.kicad_sch`, A1):** U19 `TS3USB221ARSER` muxes CM5 dedicated USB2
  pins 103/105 between USB-C (throw 1, default via R71 100 kΩ pulldown on `USB_MUX_SEL=0`) and
  RAK19713 USB (throw 2); Q15 `AO3400A` + R70 10 kΩ inverts `CHG_DSEL` to disable the mux while
  BQ25890 D+/D− detection is active. USB-C ESD/VBUS protection and host VBUS switch/lockout remain
  on POWER; host role and recovery are explicitly controlled by `USB_HOST_EN`/`USB_OTG_ID`,
  `BOOT_N`/`nRPIBOOT`, and CC pins NC.
- **STORAGE sheet (`storage.kicad_sch`, A1):** J5 `ATTEND_123A-30M00` M.2 Key M + H1 `123A-30L1`
  wired on PCIe lane 0 (PER/RX 41/43, PET/TX 47/49, REFCLK 55/53, CLKREQ 52, RST 50, WAKE 54)
  matching the official CM5IO mapping, power/ground, local 22 µF + 0.1 µF and all unused pins NC;
  U20 `USB2244I-AEZG-06-TR` + J6 `Hirose DM3AT-SF-PEJM5` microSD reader on CM5 USB3-1 DP/DM
  163/165, with 24 MHz Y1 `TSX-3225` (30 pF + 1 MΩ), RBIAS 12.0 kΩ, CRD_PWR 200 mA default FET
  with 1 µF + 0.1 µF, 4-bit SD, card detect to `SD_nCD`, VDD18/VDD18PLL 1 µF, reset RC, TEST/
  SD_WP grounded, and unused SD_D4–D7/EEPROM pins NC. Corrected the earlier USB2244 default FET
  note from 100 mA to the datasheet default 200 mA.
- **MODEM_5G sheet (`modem_5g.kicad_sch`, A0):** J7 `ATTEND_123A-30B00` + H2 `123A-30L1` full
  SIM8260G-M2 V1.11 common pin map: VBAT pins to `VBAT_MODEM` with local 1 µF + 0.1 µF, all GND,
  FULL_CARD_POWER_OFF#/W_DISABLE1#/RESET# control (Q16 open-drain reset with internal 1.8 V
  pull-up, R79 gate pulldown, R84 flight-mode pulldown), CONFIG_0/1/2 grounded, USB2 + ESD U25,
  USB3.1 SuperSpeed with C114/C115 0.1 µF AC coupling to CM5 RX and ESD U24, SIM1 interface to J8
  `JAE SF72S006VBDR2500` via 22 Ω/100 Ω series resistors + U23 ESD + 0.1 µF/100 pF on SIM_VCC,
  and all PCIe/SIM2/I2C/LED/antenna-control/other unused pins NC. Added U21 `TXS0108EPWR` 1.8 V ↔
  3.3 V level translator for I2S (CLK/RX/TX/WS/MCLK), WoWWAN#, and modem UART, with VCCA from
  module VIO_1V8 pin 65 via R76 2.2 Ω + U22 `USBLC6-2SC6` rail/clock ESD clamp, VCCB=`3V3_CODEC`,
  and RC-delayed OE (R77 100 kΩ/C122 0.1 µF). Added PWR_FLAGs for `SIM_VCC` and `MODEM_1V8`.
- **MESHTASTIC sheet (`meshtastic.kicad_sch`, A1):** J9 `ATTEND_119A-40A00-R02` + H3
  `119A-LATCH-40` with RAK19713 power (pins 2/24/39/41/52, 22 µF + 0.1 µF), GND, `RAK_RESET_N`
  (pin 22, R85 10 kΩ pull-up), UART2 (`RAK_UART_RX/TX` to CM5 UART3), USB D−/D+ (pins 36/38 to
  mux throw 2), and unused IO/I2C/reserved pins NC; antenna paths remain the card's onboard dual
  IPEX connectors.
- **DISPLAY sheet (`display.kicad_sch`, A1):** J10 `Hirose FH12-22S-0.5SH(55)` complete verified
  CM5IO FFC mapping for DSI D0/D1/C/D2/D3, CAM_GPIO0/1, SCL0/SDA0, GND, `CM5_3V3` on pin 22; J11
  `Harwin M20-8890345` 3-position power header with pin 1=`+5V_SYS`, pin 2 present-but-NC,
  pin 3=GND, plus local decoupling; CM5 +3.3 V not used for display 5 V.
- **AUDIO sheet (`audio.kicad_sch`, A0):** U26 `TLV320AIC3204IRHBT` (0x18, I2C, external 1.8 V
  AVDD/DVDD, 3V3_CODEC IOVDD/LDOIN, 10 µF REF, reset/bias/decoupling), U28/U29/U30
  `TS3USB221ARSER` external I2S/MCLK route muxes between CM5 I2S0+GPCLK0 and translated modem
  I2S (one `AUDIO_ROUTE_SEL`), U27 `PAM8302AASCR` speaker amp + SPK2 `CMS-150803-088S-X8`, SPK1
  `PUI AR01232MS-SC12-WP-2-R` earpiece on TRRS `TIP_SW` normally-closed contact, J12
  `Tensility 54-00177` CTIA TRRS with 47 µF HPL/HPR coupling, 2.2 kΩ MICBIAS headset-mic bias +
  0.1 µF coupling to IN3, active-low jack detect (`RING1_SW`/R89/R90), and two U31/U32
  `CMM-2718AB-38308-TR` mics on IN1/IN2 with +1V8 RC bias and 0.1 µF coupling. Added PWR_FLAGs
  for `MIC1_VDD`/`MIC2_VDD`.
- **Library/symbol updates (`docs/symbol-pins.md` Rev 0.16 §9):** `CM5_Connector_A` pin 78
  (`GPIO_VREF`) `bidirectional`→`power_in` and pin 86 (`CM5_3.3V`) `power_out`→`passive` (pin 84
  retains `power_out`); J3 refreshed from library, physical pin map unchanged. Added standard
  `MCP23017-E/SS` (Interface_Expansion symbol / SSOP-28 standard footprint; DigiKey 5,508 active
  observed 2026-12-22) and 2.2 Ω 0402 `RC0402JR-072R2L` (DigiKey 48,716 active observed
  2026-12-22) to the design record. Project library remains 66 symbols; no new custom footprint.
- **Documentation/evidence:** `docs/decisions.md` §11 records the complete Phase 3 architecture, GPIO/
  modem/SIM/audio/storage/display decisions, firmware sequencing/role notes, carry-forward items
  and G3 closure; `docs/symbol-pins.md` Rev 0.16 §9 records symbol use/pin-type/new-part acceptance;
  `docs/rough-layout.md` Rev 4.3 adds MCP23017 height (2.00 mm max, 3.60 mm stack) and Phase 3
  placement/keep-out constraints; `docs/roadmap.md` Rev 0.16 updates at-a-glance/current state and
  closes Phase 3/G3. Saved evidence: `evidence/phase3/phase3-full-netlist.net`, `evidence/phase3/phase3-full-erc.json`, seven
  sheet renders; all seven `check_schematic_page_fit` checks clean; root ERC 0 errors / 9 benign
  `multiple_net_names` warnings. Next gate: Phase 4 schematic review/export/freeze.

---

## Rev 0.15 — Requirements mounting clarification synchronized; Phase 2 POWER sheet complete and verified; G2 satisfied — 2026-12-21

Summary: Synchronized the user's mounting-hole/cutaway/through-hole clarification into the baseline
(`requirements.md` Rev 1.3), then implemented and verified the complete POWER schematic in
`power.kicad_sch` (162 populated components, 91 nets) using Copperpour. Corrected the 5 A battery
protection design, added USB-C host-VBUS isolation/backfeed protection, completed the charger,
boost, 3.3 V, 1.8 V, modem-VBAT, fuel-gauge, temperature and power-latch blocks, and recorded the
current/thermal budget review. **G2 is satisfied at Rev 0.15**; ERC reports **0 errors** (1 intentional
cross-sheet warning for `PWR_HOLD`, to be connected to the CM5 in Phase 3). No PCB edits, ordering,
fabrication, or Phase 3 sheet work occurred.

Changes from previous revision:
- **`requirements.md` Rev 1.3:** recorded the user-authorized clarification at design-record Rev 0.15:
  - **DIM-4:** still exactly one continuous battery cutout; drilled PCB mounting holes and component
    hold-down screw holes (e.g., M.2 retention) are not cutaways; through-hole component leads are
    governed by PLT-4.
  - **PLT-3 / PLT-4:** connection points remain top-side except the EXC-5 battery connector and
    through-hole component leads; through-hole structural mounting (e.g., USB-C, battery connector,
    SD reader) is permitted only if the bottom-side leads/body are cut or mounted near flush with
    **≤1.00 mm** protrusion beyond the PCB bottom face; avoidance of through-hole structural mounting
    is preferred; except mounting/screw holes, avoidance of hole cutting is preferred.
  - **MNT-1:** carrier requires **four through holes near the edges of the four PCB corners** plus
    **one additional through hole above the battery cutout**, between the middle of the cutout and
    the far right edge above the cutout.
- **Phase 2 POWER schematic (`power.kicad_sch`, Rev 0.15, A0 sheet):** populated and connected via
  Copperpour; all nets verified against the intended pin map by exported netlist review.
  - **USB-C inlet/PD/ESD:** `USB4105-GF-A-120`; `SMBJ12A-13-F` on `USB_VBUS`;
    `TPD4E05U06DQAR` on USB D+/D− and CC1/CC2; `STUSB4500QTR` VDD from raw `USB_VBUS`, VSYS→GND,
    CC1DB/CC2DB tied to CC1/CC2, VREG_1V2/VREG_2V7 1 µF, VBUS_VS_DISCH 1 kΩ, DISCH 1 kΩ, RESET
    10 kΩ pulldown, ADDR0/ADDR1 grounded (0x28), ATTACH/POWER_OK2/POWER_OK3/ALERT pulled up and
    exported; `VBUS_EN_SNK` drives P-FET `SI4435DDY-T1-GE3` Q1 through 100 Ω with 100 kΩ gate-source
    pull-up between `USB_VBUS` and `CHG_VBUS`.
  - **USB-C host VBUS:** `AP22653W6-7` from `+5V_SYS` with `ILIM=10 kΩ` (2.67 A typical, 2.43 A
    minimum, 2.89 A maximum), 100 µF + 22 µF + 100 nF output, `/FAULT` pull-up; **added back-to-back
    `SI4435DDY-T1-GE3` Q2/Q3** so the AP22653's 6 V-max OUT pin never sees a 9 V PD source on
    `USB_VBUS`, plus `AO3400A` Q4 gate driver, `AO3401A` Q12 / `AO3400A` Q13 hardware lockout
    (inhibits host VBUS whenever STUSB4500 detects a source attach), 100 kΩ/10 kΩ/100 kΩ resistors.
  - **Charger:** `BQ25890RTWR` with `IHLP5050CEER1R0M01` 1 µH / 24 A / 3.5 mΩ inductor (879 in stock,
    active), 1 µF VBUS, 2×10 µF PMID, 47 nF BTST-SW, 10 µF 25 V REGN (C12; effective-capacitance margin over 4.7 µF), 22 µF + 10 µF SYS, 10 µF BAT,
    `ILIM=110 Ω` (3.23 A typical input limit), 5.23 kΩ/30.1 kΩ TS divider + `NCU18XH103F60RB` NTC,
    `CE` 100 kΩ pulldown + CM5 label, OTG→GND, QON NC, DSEL/STAT/INT 10 kΩ pull-ups, D+/D− to
    `USB_DP/USB_DN`. Charge voltage must be firmware-capped **≤4.30 V** (default 4.208 V) below the
    BQ29702 4.35 V OVP.
  - **Battery protection (critical correction):** superseded `BQ29700DSER` + `SI7288DP-T1-GE3`
    (whose 100 mV OCD across ~44 mΩ would trip near 2.3 A at 25 °C) with **`BQ29702DSER`**
    (OVP 4.35 V, UVP 2.8 V, OCC −155 mV, OCD 160 mV ±15 mV, SCD 0.3 V) and **2× `CSD17578Q3A`**
    (9.4 mΩ max each at 4.5 V → 18.8 mΩ total), back-to-back low-side CHG/DSG FETs between
    `BAT_PACK_N` and system `GND`, 330 Ω/0.1 µF BAT filter, 2.2 kΩ V− sense, XT30 battery connector.
    New project symbol **`BQ29702DSER`** (same WSON-6 DSE pinout/footprint as BQ29700).
  - **Fuel gauge/thermal feedback:** `MAX17048G+T10` (I2C 0x36, ALRT to CM5 with 10 kΩ pull-up,
    0.1 µF decoupling); `MCP9808T-E_MS` board temperature sensor with **A0 tied to +3V3 → I2C 0x19**
    (avoids fixed codec address 0x18), ALERT to CM5; 4.7 kΩ I2C pull-ups on `I2C_SCL/I2C_SDA`.
  - **Boost +5V_SYS:** `TPS61288LRQQR` with 2.2 µH `XAL7030-222MEC`, 10 µF + 100 nF input, 2.2 µF VCC,
    100 nF BST, 4×22 µF + 100 µF output, FB divider 49.9 kΩ/6.8 kΩ (5.003 V),
    COMP 12 kΩ + 10 nF series + 10 pF, EN from `PWR_EN`.
  - **3.3 V / 1.8 V / gated rails:** `TPS563201DDCR` (2.2 µH `XAL7030-222MEC`, 33 kΩ/10 kΩ FB →
    3.302 V, 2×10 µF + 0.1 µF input, 2×22 µF + 10 µF output, 100 nF BST, EN via 10 kΩ to
    `+5V_SYS`); two `TPS22918DBVR` load switches with 1 nF CT, QOD tied VOUT, 1 µF input,
    10 µF + 0.1 µF output producing `3V3_PERIPH` and `3V3_CODEC`; `AP2112K-1.8TRG1` from
    `3V3_PERIPH` producing `+1V8` with 1 µF input/output, EN tied VIN.
  - **Modem VBAT:** `TPS55288RPMR` with `IHLP5050CEER4R7M01` 4.7 µH, 2× external `CSD17578Q3A`
    buck-leg FETs, 4×10 µF input, 10 µF 25 V VCC (C51; effective-capacitance margin), 100 nF BOOT1/BOOT2, 49.9 kΩ FSW (400 kHz), 10 nF DITH,
    24.9 kΩ MODE (internal VCC, address 0x75, PFM), 49.9 kΩ ILIM (~6.6 A average limit), 100 kΩ CDC,
    COMP 4.7 kΩ + 10 nF + 100 pF, 4×22 µF + 100 µF output, FB 100 kΩ/28.7 kΩ (≈3.794 V with
    external feedback), ISP/ISN tied to VOUT. Output `MODEM_VIN` → `TPS22965DSGR` load switch
    (`VBIAS=+5V_SYS`, ON=`MODEM_PWR_EN` with 100 kΩ pulldown, 1 nF CT) → `VBAT_MODEM` with
    **8×100 µF + 2×22 µF + 100 nF** local capacitance (844 µF nominal, ≥420 µF requirement).
  - **Power latch/button:** `BSS84` Q9 from `VSYS` to `PWR_EN` with 100 kΩ gate pull-up and 100 kΩ
    `PWR_EN` pulldown; `TL3340AF160QG` power button on `BTN_SW` with 100 kΩ pull-up and 10 kΩ to
    latch gate; CM5 `PWR_HOLD` via `MMBT3904` Q10 (10 kΩ base, 100 kΩ pulldown); `USB_VBUS`
    100 kΩ/100 kΩ divider driving `AO3400A` Q11; button sense to CM5 via `1N4148W` D2 and 10 kΩ
    pull-up to +3V3 (`PWR_BUTTON_N`).
- **Library updates (`docs/symbol-pins.md` Rev 0.15):** added **2 project symbols** (`BQ29702DSER`,
  `IHLP5050CEER1R0M01`) → **66 symbols total** (63 with resolving/matching footprints, 3 legacy
  unreferenced symbols without footprint); changed duplicate output-pin electrical types on
  `TPS55288RPMR` pin 26 and `TPS22965DSGR` pin 8 from `power_out` to `passive` (pin numbers/geometry
  unchanged; remaining pin 11 / pin 7 stay `power_out`) and refreshed both placed symbols; this
  removed 2 ERC `pin_to_pin` errors. Symbol pin maps and physical heights are unchanged
  (`docs/rough-layout.md` Rev 4.2 records the replacement protector and 1 µH inductor).
- **New resistor/passive stock evidence (DigiKey, observed 2026-12-21; recheck BOM-time per SEL-4; no
  new EXC needed):** 330 Ω `RC0402FR-07330RL` 2,239,004 stock active; 5.23 kΩ `RC0402FR-075K23L`
  16,654 stock active; 30.1 kΩ `AC0402FR-0730K1L` 15,880 stock active (RC version 0 stock);
  110 Ω `RC0402FR-07110RL` 46,359 stock active; 6.8 kΩ `AC0402FR-076K8L` 101,768 stock active;
  28.7 kΩ `AC0402FR-0728K7L` 55,704 stock active; 24.9 kΩ `RC0402FR-0724K9L` 1,370,361 stock active;
  `BQ29702DSER` 1,411 stock active (DigiKey
  `296-39945-2-ND` family); `IHLP5050CEER1R0M01` 879 stock active; `CSD17578Q3A` 769 stock active
  (4 used per board). All other power parts were selected in Phase 0/1 with recorded stock.
- **Verification evidence:** `validate_component_connections` = 0 unconnected; `find_orphan_items` =
  0; `find_single_pin_nets` = only intentional cross-sheet `PWR_HOLD` stub (warning, Phase 3 CM5
  connection); **`run_erc` = 0 errors, 1 warning** (isolated `PWR_HOLD` global label, intentional);
  netlist exported to `evidence/phase2/phase2-power-netlist.net`; ERC JSON saved to `evidence/phase2/phase2-power-erc.json`; page-fit
  check found no outside-frame items; 40 minor readability-only label/field text overlaps remain for
  Phase 4 cleanup (dense 2.54 mm pin pitch and adjacent GND labels).
- **Design review / caveats recorded in `docs/decisions.md` §10:** STUSB4500 NVM default PDOs include
  15 V/20 V and **must be programmed** to 5 V/3 A + 9 V/3 A (PDO3 unused) before connecting any
  >5 V-capable source; TPS55288 must be configured over I2C to external FB/REF 0.846 V before
  output enable; host-mode USB-C CC/Rp for direct USB-C peripherals and CM5 CC pins 94/96 remain
  Phase 3/4/7 items; firmware power management must enforce the battery <15 W/<5 A and source
  capability budgets. No ordering, fabrication, PCB edit, or Phase 3 work was performed.

## Rev 0.14 — User-added phone functionality incorporated; Phase 1 selections/library/height closure — 2026-12-21

Summary: Incorporated the user's five additional full-featured-phone requirements (vibrator
motor/haptics, 9-axis IMU, battery/PD feedback and safety circuitry, proximity + ambient-light
sensor, and barometer) into the markdown baseline and completed the corresponding Phase 1 exact
part selections, symbol/footprint acceptance, and height records. **G1 remains satisfied**
(Phase 1 complete at Rev 0.14); no schematic placement, PCB edit, ordering, or fabrication occurred.

Changes from previous revision:
- **`requirements.md` Rev 1.2:** added:
  - **§2.4 / PWR-14:** battery charge/state-of-charge feedback circuit independent of pack PCM,
    I2C telemetry, and hardware low-battery alert for status indicators/low-power-mode enablement.
  - **§2.4 / PWR-15:** external USB-C power present/negotiated and charger status/charge/fault
    feedback to CM5 GPIO/I2C.
  - **§2.4 / PWR-16:** USB-C PD ESD protection for 9 V VBUS and 5.5 V CC/data, host VBUS current
    limiting, and short/open-circuit/NTC/OV/UV/OC/reverse-current/backfeed/thermal protection
    independent of pack PCM.
  - **§8 / HAP-1:** vibrator motor/haptic actuator with dedicated CM5-controlled driver, protection,
    and mounting/retention.
  - **§8 / IMU-1:** 9-axis IMU (accelerometer, gyroscope, magnetometer) for auto-rotation and
    e-compass heading, rigid mounting, magnetic keep-out.
  - **§8 / OPT-1:** proximity + ambient light sensor at top of PCB for enclosure exposure; ear
    detection to disable screen/touch during calls and ALS for brightness adjustment.
  - **§8 / BAR-1:** barometric pressure sensor with open vent for GNSS altitude/indoor floor detection.
  - Renumbered later sections: CM5 interface allocation is §9, part requirements §10, approved
    exceptions §11, compliance §12; updated references accordingly.
- **New Phase 1 selections (`docs/decisions.md` §9; all active/in-stock at DigiKey on 2026-12-21;
  no new EXC-11 needed):**
  - **Haptics:** Vybronics **VC1027B200N** 10 mm × 2.7 mm coin ERM motor (2,901 stock, 1.1 Grms,
    spring contacts, no PCB cutout) + TI **DRV2605LDGSR** 10-VSSOP I2C haptic driver (12,090 stock).
  - **9-axis IMU:** CEVA/Bosch **BNO086** 28-TFLGA 5.2×3.8×1.1 mm SiP (5,650 stock, active;
    accel+gyro+mag + fusion); rejects LSM9DS1 (obsolete), BNO055 (NRND), ICM-20948 (EOL).
  - **Battery fuel gauge/feedback:** ADI/Maxim **MAX17048G+T10** 8-TDFN-EP 2×2 (21,637 stock,
    active) with I2C voltage/SoC and ALRT low-battery interrupt; independent of pack PCM.
  - **Proximity + ALS:** Vishay **VCNL4040M3OE** 8-SMD 2.0×4.0×1.1 mm (69,953 stock, active).
  - **Barometer:** Bosch **BMP581** 10-WFLGA 2×2×0.8 mm (231,515 stock, active).
  - **USB-C ESD update:** TI **TPD4E05U06DQAR** 4-channel 5.5 V array (200,999 stock) for
    D+/D−/CC1/CC2 + Diodes **SMBJ12A-13-F** 12 V VBUS TVS (105,997 stock), superseding USBLC6-2SC6
    on the USB-C port because its 5.25 V VBUS pin cannot tolerate 9 V PD VBUS.
  - **Passive additions:** KEMET **C0603C225K4PACTU** 2.2 µF 16 V 0603 (642,301 stock) for VCNL4040
    anode reservoir, Yageo **RC0402FR-0722RL** 22 Ω (4,452,650 stock) and **RC0402FR-078K2L** 8.2 kΩ
    (144,541 stock) 0402 resistors per VCNL4040 Fig. 18. Existing STUSB4500 `ATTACH`/`POWER_OK3`/`ALERT`,
    BQ25890 `STAT`/`INT`/I2C ADC, BQ29700+SI7288, AP22653 and NCU18XH103F60RB retain/provide the
    remaining feedback and protection.
- **Library acceptance (`docs/symbol-pins.md` Rev 0.14):** added 8 project symbols (`DRV2605LDGSR`,
  `TPD4E05U06DQAR`, `SMBJ12A-13-F`, `MAX17048G_T10`, `VCNL4040M3OE`, `BMP581`, `BNO086`,
  `Vybronics_VC1027B200N`) and 7 exact custom footprints (`Texas_DGS0010A_VSSOP-10_DRV2605_exact`,
  `Vybronics_VC1027B200N_contacts`, `Bosch_LGA-28_3.8x5.2_BNO086_exact`,
  `Maxim_TDFN-8_T822-3_MAX17048_exact`, `Vishay_VCNL4040M3OE_exact`,
  `Bosch_LGA-10_2x2_BMP581_exact`, `Texas_DQA0010A_USON-10_TPD4E05_exact`). All 64 project symbols
  were read back: no bad pin numbers; 61 with Footprint properties resolve and match pad sets;
  3 pre-existing unreferenced legacy symbols have no footprint assignment. Vendor drawing views,
  pin maps, mirrored/rotated landing patterns, readbacks and rendered geometry are recorded.
- **Heights (`docs/rough-layout.md` Rev 4.1):** added all new part heights; tallest new parts are SMBJ12A
  2.21 mm max (3.81 mm stack) and Vybronics motor 2.7±0.1 body / 3.4±0.15 ref (5.15 mm conservative
  stack); all below 10 mm; governing stacks unchanged (RAK19713 9.80, XT30 direct 9.75, CM5 9.04 mm).
  Added placement constraints for top-edge VCNL4040 optical apertures, BMP581 vent/no-copper-under,
  BNO086 magnetic keep-out, and chassis-pocket vibrator mounting.
- **Roadmap:** design record advanced to Rev 0.14; Phase 1 remains **GO — satisfied 2026-12-21
  (Rev 0.14)**; current state and phase plans updated to include new requirements/parts and
  power-feedback/ESD implementation in Phase 2. No `.kicad_sch` or `.kicad_pcb` modification.

## Rev 0.13 — Phase 1 completed: exact remaining parts, library/footprint acceptance, final heights, and G1 satisfied — 2026-12-21

Summary: Completed Phase 1 against `requirements.md` Rev 1.1 and marked **G1 SATISFIED** (Phase 1
complete). Selected exact remaining power/audio/logic/connector/discrete/passive parts from
DigiKey in-stock or approved exceptions, replaced out-of-stock/SEL-1(a) candidates, created and
verified the remaining exact symbols/footprints, corrected physical geometry errors found during
acceptance, and recorded final vendor-drawing heights for every selected part/interface. No
schematic component placement or PCB routing was started; schematic sheets remain unplaced
skeletons for Phase 2.

Changes from previous revision:
- **Phase 1 exact part selections (`docs/decisions.md` §8):** all remaining parts selected with stock
  and lifecycle evidence. Significant selections/supersessions:
  - **USB-PD sink:** STMicroelectronics **STUSB4500QTR** (DigiKey 36,042 stock, active; QFN-24 EP
    4×4, EP 2.7×2.7) replaces HUSB238 under SEL-1(a) (HUSB238 production IC not stocked at DigiKey).
  - **Audio codec:** TI **TLV320AIC3204IRHBT** (same RHB-32 package/silicon; DigiKey 182/986
    stock listings plus Rochester 225; active production) replaces out-of-stock IRHBR.
  - **microSD USB reader:** Microchip **USB2244I-AEZG-06-TR** (DigiKey 17,755 stock, active)
    replaces GL823K-HCY04 (not DigiKey stocked); requires 24 MHz crystal and 12 kΩ 1% RBIAS;
    internal default configuration/no EEPROM.
  - **Load switches:** TI **TPS22965DSGR** (DigiKey 17,415 stock, 5.7 V/6 A WSON-8) replaces
    TPS22975DSGR (0 stock); Diodes **AP22653W6-7** (DigiKey 110,859 stock, 5.5 V/2.1 A SOT-26
    adjustable current limit) replaces TPS2553DBVR (0 stock). **TPS22918DBVR** retained for 3.3 V
    rails (18,054 stock).
  - **Temperature sensing:** Microchip **MCP9808T-E/MS** (6,421 T&R/cut-tape stock; alternate tube 18,731, MSOP-8, I2C) replaces
    TMP102AIDRLR (0 stock); Murata **NCU18XH103F60RB** active NTC (413,881 stock; 10 kΩ ±1%,
    B25/85 = 3434 K, matching BQ25890 recommended 103AT-2 curve).
  - **Discretes:** onsemi **BSS84** (130,267 stock) replaces BSS84,215/BSS84-7-F (0 stock);
    Vishay **1N4148W-E3-08** (56,137 stock) replaces 1N4148W-7-F (0 stock); Alpha & Omega
    AO3400A/AO3401A, Vishay SI4435DDY-T1-GE3, TI CSD17578Q3A, SI7288DP-T1-GE3 retained with
    active-stock evidence.
  - **Clock/crystal:** Epson **TSX-3225 24.0000MF15V-C0** 24 MHz/18 pF/±10 ppm (14,006 stock,
    active) with 30 pF C0G load caps and 1 MΩ parallel resistor.
  - **Inductors:** Coilcraft XAL7030-222MEC (375 Marketplace stock) for charger/boost/3.3 V buck;
    Vishay **IHLP5050CEER4R7M01** (262 stock) for modem VBAT TPS55288.
  - **Active passives:** Murata **GRM155R71C104KA88J** 100 nF (5.43M active), KEMET
    **C0402C105K4PAC7411** 1 µF, GRM155R71E473KA88D 47 nF, GRM155R71C103KA01D 10 nF,
    GRM1555C1H102JA01D 1 nF, GRM1555C1H101GA01D 100 pF (±2% active replacement for out-of-stock
    101JA01D), GRM1555C1H100JA01D 10 pF, KEMET
    C0402C300J5GACTU 30 pF, C0603C475K8PACTU 4.7 µF (0603), GRM21BR61E106KA73L 10 µF (0805),
    KEMET C1210C226K3PACTU 22 µF (1210), Samsung CL32A476KOJNNNE 47 µF (1210), Taiyo Yuden
    MSASL32MAB5107MPNA01 100 µF (1210), and Yageo RC0402FR-07/7W resistor values (10 kΩ 8.33M
    active; 4.7 kΩ RC0402FR-7W4K7L 30k active), replacing out-of-stock/obsolete earlier candidates.
- **Library and footprint acceptance (`docs/symbol-pins.md` Rev 0.13):** 56 project symbols read back
  with no comma/space pin numbers, no missing footprint libraries, and no symbol/footprint pad
  mismatches. New exact footprints: `QFN-36-1EP_6x6mm_P0.5mm_EP4.1x4.1mm_USB2244_exact`,
  `SOT-26_AP22653_exact`, `WSON-8_DSG_TPS22965_exact`, `IHLP-5050CE-01_4R7_exact`. Corrected
  footprints: CMM-2718AB-38308-TR (pad row y=1.415, segmented φ0.90/1.40 ground ring with 0.16 mm
  gaps, true body/courtyard), CMS-150803-088S-X8 (pads x=+3.09/y=±6.95, body/courtyard),
  PUI earpiece body/courtyard, Tensility 54-00177 body/courtyard, ATTEND 119A-40A00-R02 signal
  pad width 0.70→0.60 mm (confirmed by PCIe Mini CEM Rev 1.2 Detail D Pin 1/Pin 2 layout); BQ25890
  separate pins 13–20, TPS61288 separate pins 4/9, SI7288 exact dual PowerPAK pads, TPS55288/
  TPS563201/CSD17578/CM5 exact geometry retained/verified. New project symbols:
  USB2244I-AEZG-06-TR, MCP9808T-E_MS, TSX-3225_24.0000MF15V-C0; renamed TLV320AIC3204IRHBT,
  TPS22965DSGR, AP22653W6-7; obsolete TMP102AIDRLR and GL823K-HCY04 symbols deleted.
- **Final heights (`docs/rough-layout.md` Rev 4.0):** recorded vendor heights for every selected
  part/interface; governing stacks RAK19713 **9.80 mm**, XT30 direct **9.75 mm** (8.15 mm own at
  EXC-5 cutout), CM5 **9.04 mm**, all others ≤7.30 mm/4.90 mm/4.70 mm etc.; Kingston SSD max
  2.3 mm gives M.2 stack **6.90 mm**; battery body 9.5 mm passes separate ≤10 mm thickness check.
  Full all-part system stack remains Phase 5.
- **Supplier/deviation status:** no new EXC-11 deviation needed; all newly selected parts are
  in-stock at DigiKey (Marketplace/Rochester listings noted for TLV320AIC3204IRHBT and XAL7030).
  Existing EXC-1/2/3/11 exceptions remain for modem, RAK19713, BatterySpace pack, and LCSC XT30.
  Recheck stock/lifecycle at BOM per SEL-4; no ordering/fabrication without final checks and user
  approval.
- **Roadmap:** Phase 1 docs/status advanced to **GO — G1 satisfied 2026-12-21 (Rev 0.13)**;
  Phase 2 wording updated from HUSB238 to STUSB4500QTR; Phase 0 records retained. No `.kicad_sch`
  placement or `.kicad_pcb` board modification occurred.

## Rev 0.12k — Phase 0 completed: exact part selections, supplier deviations, and G0 satisfied — 2026-12-21

Summary: Completed the Phase 0 part-selection and evidence work against `requirements.md` and marked
**G0 SATISFIED** (Phase 0 complete). Selected exact modem/order-code/B05 firmware, stock factory
battery pack and mating connector, display FFC and power header, CM5 connectors, M.2/mini-PCIe sockets
and latches, with stock/spec/height evidence. Recorded the Digi-Key supplier deviations (Techship,
BatterySpace, LCSC) and added the user-authorized Digi-Key unavailability exception **EXC-11** to
`requirements.md` Rev 1.1. No KiCad design file was modified.

Changes from previous revision:
- **Phase 0/G0 closure evidence (`docs/decisions.md` §7):** selected and recorded:
  - **CM5 connectors:** 2 × Amphenol **10164227-1004A1RLF** (DigiKey 6,232 stock; 4.0 mm stack ->
    1.6 + 7.44 = **9.04 mm**; 1001A1 1.5 mm out of stock).
  - **Cellular modem:** SIMCom **SIM8260G-M2 Techship art. 11865 variant 003 `S2-10D2D-Z32KD` /
    firmware `22131B05X62M44A-M2` (B05)** in stock, MOQ ≥1, `end_of_life=false` (DigiKey
    `3781-SIM8260G-M2-ND` 0 US stock; EXC-1). SIMCom V1.11 documents required VBAT 3.135–4.4 V
    nominal 3.8 V/≥3 A/1.8 A peak/≥420 µF, USB2/USB3, PCM/I2S 1.8 V pins 20/22/24/28/60, VoLTE
    AMR-WB and ANT0–ANT3 for both V1.03/V2.01 hardware revisions; carrier design uses common pins
    and leaves V2.01-only SIM2 pins 40–48 NC. B05-specific call-audio hardware test remains Phase 7.
  - **Sockets/latches:** ATTEND **123A-30B00** M.2 Key B H3.0 (DigiKey 1,300 stock) + **123A-30L1**
    latch (860 stock); **123A-30M00** M.2 Key M H3.0 (790 stock) + **123A-30L1**; **119A-40A00-R02**
    mini-PCIe H4.0 (1,058 stock) + **119A-LATCH-40** (3,028 stock). Stacks: modem 6.90 mm,
    RAK19713 9.80 mm, SSD 6.83–7.10 mm.
  - **Display:** Hirose **FH12-22S-0.5SH(55)** 22-pin 0.5 mm bottom-contact FFC (DigiKey 17,612
    stock; 2.0 mm -> 3.6 mm stack) and Harwin **M20-8890345** 3-position 2.54 mm right-angle power
    header (DigiKey 4,003 stock; 2.5 mm -> 4.1 mm header-only stack; center pin present-but-NC;
    official 5 V/covered-middle/GND cable preserved).
  - **Battery/interface:** BatterySpace/AA Portable Power **PL896474H-WR-V1** (Product ID 11267
    factory XT30U-F option): 3.7 V 5000 mAh, 78 × 65 × 9.5 mm, 5 A max discharge/5 A PCM, 3 in
    18 AWG wire, factory XT30U-F plug; active standard catalog pack option with quantity ordering
    and 5–7 business-day lead time, no explicit stock quantity published (EXC-3 battery source).
    Mating carrier connector AMASS **XT30PW-M20.G.Y** horizontal PCB male (LCSC C30170175, 7,542
    stock observed on LCSC product page; 8.15 mm own height; exact AMASS 2023V1 spec: 2-pin
    right-angle, 5.0 mm pitch, 20 A max, 600 V DC; EXC-11). Pack body 9.5 mm ≤10 mm; connector
    passes own ≤10 mm at cutout overhang/wire location or direct 1.6 + 8.15 = 9.75 mm. Rejected
    packs documented (Akyga AWG26/3.5 A/0 stock; Fullwat 3 A; no-connector/Jauch bare-wire,
    MIKROE XH3A/PCM3-4A, low-current/thick packs).
- **`requirements.md` Rev 1.1:** added **EXC-11** — user-authorized Digi-Key unavailability exception
  allowing a comparable reputable authorized distributor/manufacturer with sufficient documented
  stock only when Digi-Key has no in-stock part satisfying `requirements.md`, with mandatory
  supplier-deviation justification and BOM recheck.
- **Digi-Key supplier deviation report (`docs/decisions.md` §7.3):** documented why each alternate source
  was necessary and why it is a solid comparable supplier: Techship (modem, EXC-1; exact B05 stock
  vs DigiKey 0 stock), BatterySpace (battery, EXC-3; US battery manufacturer/distributor since 1995
  with in-house assembly/UN38.3 testing vs DigiKey no qualifying stock pack), and LCSC (XT30PW-M20
  connector, new EXC-11; 7,542 stock observed on LCSC product page vs DigiKey no in-stock
  horizontal PCB-mount XT30PW-M within height limit).
- **`docs/roadmap.md`:** baseline advanced to Rev 0.12k; **Phase 0 complete / G0 SATISFIED**; Phase 0
  item 8 records selections/evidence; G0 gate closed; Phase 1/5/6/7 and open-item map synchronized
  (remaining work is later-phase library, schematic, layout, and hardware verification, not G0
  blockers).
- **`docs/rough-layout.md` Rev 3.11:** selected pack/interface heights and G0 closure recorded; selected
  major-interface stack table updated (CM5 9.04, modem 6.90, RAK19713 9.80, SSD max 7.10, FFC 3.60,
  power header 4.10, battery connector 8.15 own/9.75 direct, battery body 9.5 mm separate check).
  Full all-part stack remains Phase 5. No KiCad design file was modified.

## Rev 0.12j — Requirements baseline established and Phase 0 requirements.md task completed — 2026-12-21

Summary: Established `requirements.md` Rev 1.0 as the source of truth and hard-limit baseline for all
further carrier-PCB development, after obtaining user clarification for every unclear or conflicting
entry. Added the `requirements.md` deliverable to Phase 0 of `docs/roadmap.md` and recorded the user's hard
power, battery, USB-C, dimension, and modem-interface requirements. No KiCad design file was modified.

Changes from previous revision:
- **New `requirements.md` (Rev 1.0):** traceable requirement IDs for platform/geometry, hard power and
  thermal limits, battery selection/protection, modem, Meshtastic/storage, display, USB-C, audio/buttons,
  CM5 interface allocation, part/selection criteria, and all approved exceptions with deviation procedures.
  It fixes criteria and hard limits rather than exact part selection, placement, or rough design/outline.
- **Power/thermal clarifications recorded:** on battery, total battery power **<15 W AND total battery
  current <5 A** (both simultaneous hard ceilings); CM5 **7 W** initial battery budget, with a documented
  **5 W** software-cap fallback permitted only if needed for power budgeting; display **≤1.75 W** with
  brightness **locked at 70% on battery**; power supplies must always deliver required voltages; major
  component budgets below maximum capability must be documented. With USB-C connected (excluding battery
  charging), **25 W** total: CM5 up to **12.5 W**, carrier PCB remaining **12.5 W**. Battery charging has
  a **separate, thermally managed budget**; charging and phone circuitry require thermal/power detection
  and power/thermal limiting circuitry.
- **Battery requirements clarified:** capacity **≥5000 mAh floor** (higher preferred, but physical
  size, availability, and price take priority above the floor); stock pack and interface rated to sustain
  **full 5 A/15 W worst-case output continuously**; stock factory pack only, no custom pack/retermination/
  adapter/connector swap; 3-hour heavy-use target via low-power design/software modes rather than 15 W
  continuous for 3 h. The **selected stock pack governs** cutout envelope and connector; MIKROE-4475 and
  XH2.54-2P are reference-only. **DigiKey is preferred, but any reputable distributor/manufacturer stock
  source is valid** under the battery sourcing exception. Cutout/wire-located connector rule and wire
  length (2 in preferred, never <1 in excluding connector) retained.
- **USB-C clarified:** device-mode data, recovery flashing, host-mode data with explicit role/select,
  **5 V VBUS sourcing in host mode** with protection, plus USB-C power delivery and battery charging
  when a USB-C cable is attached; v1 still carries USB 2.0 data only (no SuperSpeed).
- **Modem basis clarified:** criteria-based voice-capable 5G modem requirement (M.2 or mini-PCIe,
  documented bidirectional PCM/I2S call audio, global-first/US-second regional support) plus the locked
  current **SIM8260G-M2 V1.11 interface envelope** (VBAT 3.135–4.4 V nominal 3.8 V, ≥3 A supply, 1.8 A
  Sub-6 peak, ≥420 µF local capacitance behind GPIO-gated load switch, 1.8 V audio domain). Exact
  MPN/hardware revision/B05 firmware remains a G0 selection confirmation item.
- **Dimensions clarified:** hard outline limit is only the **120 × 189.5 mm** Touch Display 2 outline;
  **118 × 189 mm** outline and **1.6 mm four-layer** remain current design choices, not requirements.
- `docs/roadmap.md`: baseline advanced to Rev 0.12j; added requirements.md deliverable and its rules to
  Phase 0 (source of truth, user clarification before inclusion, no exact part selection/placement/rough
  design/outline); synchronized G0 criteria, Phases 1–7 power/battery/USB/modem checks, and the
  open-item map. **G0 remains open** pending exact modem hardware/firmware confirmation, an accepted
  stock battery meeting the new gates, display mating, and system verification.
- `docs/decisions.md` Rev 0.12j: recorded the clarified requirements and updated the battery, power, CM5 USB,
  and open-item statuses. `docs/rough-layout.md` Rev 3.10: applied selected-pack-governs cutout/connector
  clarification and requirements.md authority; no layout geometry changed. No KiCad design file was modified.

## Rev 0.12i — Stock-only battery policy and cutout connector location — 2026-12-21

Summary: Recorded the user's decision to use **existing stock factory packs only**, with no custom pack,
retermination, adapter or connector swap. The user also clarified that the battery connector may overhang
into the cutout or be wire-connected to a connector entering it; in that location the connector has its own
≤10 mm height limit and its envelope must preserve the selected battery's fit.

Changes from previous revision:
- `docs/decisions.md` Rev 0.12i: superseded the conditional connector-exception path; recorded the stock-only
  policy and location rule. Akyga `LP906090` was checked as a factory-plug candidate but rejected: its
  Molex `2053410203` housing matches the 2.00 mm Pico-Lock family, while its AWG 26 leads have only a
  3.5 A three-circuit rating and Ropla showed 0 stock. The preliminary simultaneous CM5/modem screen is
  **7.16 A** at 3.0 V and 90% efficiency before other loads, so the 2.00 mm interface is not accepted.
  Molex Pico-Lock 3.00 mm and JST VH side-entry remain connector candidates only, not approved systems.
- `docs/rough-layout.md` Rev 3.9: added the cutout/wire connector location rule, own-height checks and cutout
  clearance requirement; direct-mounted VH side-entry is 10.10 mm and fails, while top-entry VH fails both
  height paths. No system-level battery or height pass is claimed.
- `docs/roadmap.md`: synchronized G0, Phase 1 stock-only sourcing, Phase 5 cutout/height checks and the open-item
  map. Exact modem supplier confirmation, a suitable stocked battery/interface, display mating and system
  verification remain open.
- No KiCad design file was modified.

## Rev 0.12h — User battery selection/connector policy defined; factory-plug search open — 2026-12-21

Summary: Recorded the user's requirement for a battery connector that supports the carrier's complete
current demand, a cutout-fitting battery no more than 10 mm thick, at least three hours of heavy use,
and sufficient wire for an approved connector swap. A factory-installed correct plug is preferred. If
no manufacturer ships one, a separate connector-swap exception must be approved; it is not approved yet
and is the only battery exception allowed. Wire length must be at least 1 inch excluding the connector,
with 2 inches preferred.

Changes from previous revision:
- `docs/decisions.md` Rev 0.12h: added the selection policy and open-item updates. Molex Pico-Lock 2.00 mm
  `205338-0002` / `2053410202` is recorded only as a candidate: 2.60 mm mated height, 4.20 mm from
  carrier PCB bottom, with connector current ratings still requiring pack/lead/PCB/load verification.
  No factory pack has been accepted and no retermination is approved.
- `docs/rough-layout.md` Rev 3.8: added the Pico-Lock height candidate and the battery fit/current/runtime/wire
  gates. JST VH is excluded by its 12.1 mm preliminary stack; thin/large XH candidates remain unaccepted.
- `docs/roadmap.md`: synchronized G0, Phase 1 exception handling and the open-item map. Exact modem supplier
  confirmation, an accepted battery interface, display mating and system verification remain open.
- No KiCad design file was modified.

## Rev 0.12g — SIM8260G-M2 technical lead selected with alternate-source exception; G0 open — 2026-12-21

Summary: Recorded the user's technical-led modem selection: **SIM8260G-M2** for 5G data and voice,
with global support first and US support second. The user approved a similarly large, reputable
non-DigiKey source with sufficient stock. Techship art. 11865 variant 003 lists exact global
`S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2` **in stock, MOQ ≥1**. SIMCom documents broad
global/US bands, and hardware guide V1.11 documents bidirectional I2S/PCM, VoLTE audio, a 1.8 A
Sub-6 peak and ≥3 A supply. The exact hardware revision and B05 call-audio firmware still require
supplier confirmation; **no G0 or end-to-end call-audio pass is claimed**.

Changes from previous revision:
- `docs/decisions.md` Rev 0.12g: recorded the user's region and sourcing decisions, the proposed exact
  Techship order code, V1.11 band/audio/power evidence, remaining hardware-revision/B05/lifecycle
  gates, and the required nominal-3.8 V modem VBAT rail rather than a generic 3.3 V rail.
- `docs/rough-layout.md` Rev 3.7: updated the preliminary modem zone to the selected 52 mm SIM8260G-M2;
  retained the 6.0/6.9 mm socket/card screening values as unverified candidates.
- `docs/roadmap.md`: synchronized G0, Phase 1 sourcing, Phase 2 modem VBAT power, Phase 3 modem/audio
  implementation and the open-item map. Exact interfaces, battery/display parts and call-audio work
  remain assigned.
- Downloaded SIMCom hardware guide V1.11 and the SIM82XX/SIM83XX AT-command manual into
  `/tmp/opencode/piphone-ds/` for evidence review. No KiCad design file was modified.

## Rev 0.12f — Voice-capable modem candidate matrix and JST height correction; G0 open — 2026-12-21

Summary: Completed read-only replacement-modem research. **SIM8202G-M2** is the leading stock-led
candidate but has unresolved exact order-code lifecycle/audio-revision evidence; **SIM8260G-M2** is
the preferred technical candidate but has 0 US DigiKey stock; **FM160-EAU-01-00** remains an alternate.
No modem is approved. Also corrected the JST SH/SHR crimp-plug BM-header height from the inapplicable
SR/IDC 4.9 mm value to the JST SH/SHR 6.3 mm reference, giving **7.9 mm** from carrier PCB bottom.

Changes from previous revision:
- `docs/decisions.md` Rev 0.12f: added the candidate matrix with exact MPNs, DigiKey observations,
  lifecycle conflicts, M.2 dimensions, USB/PCM/I2S pins, 1.8 V audio domain, peak-current and battery
  interface implications. Target country/carrier/DigiKey region and user sourcing path remain required.
- `docs/rough-layout.md` Rev 3.6: recorded SIM8202G-M2 3042 and SIM8260G-M2 3052 as unapproved candidates
  and corrected the BM02B-SRSS-TB + SHR crimp-plug screening stack to **1.6 + 6.3 = 7.9 mm**.
- `docs/roadmap.md`: synchronized G0, candidate dispositions, sourcing/region decision and corrected battery
  interface evidence. Exact replacement selection and bidirectional audio verification remain open.
- No KiCad design file was modified by this research/documentation update.

## Rev 0.12e — User selected voice-capable modem change; interface blockers recorded; G0 open — 2026-12-21

Summary: Recorded the user's decision to **change to a voice-capable modem**, superseding the earlier
RM520N-GL selection and “keep GL; validate PCM” disposition. No exact replacement MPN is approved yet.
Also recorded new battery/display interface evidence: TinyCircuits SH candidates have approximately 1 A
current limits and ASR00012 has conflicting dimensions; Harwin M20-8890345 is only a conditional display
power-header candidate. G0 remains open for exact modem selection and verification.

Changes from previous revision:
- `docs/decisions.md` Rev 0.12e: withdrew RM520N-GL as the current architecture and its USB3-0, antenna,
  recovery-pin and 4 A peak allocations; updated call-audio, power, open-item and criteria records.
  Added TinyCircuits current/dimension conflicts and the conditional Harwin display-power candidate.
- `docs/rough-layout.md` Rev 3.5: replaced the RM520N-GL card label with a generic voice-capable modem zone,
  withdrew its mechanical/pin assumptions, and added battery-current, ASR00012 and display-mating checks.
- `docs/roadmap.md`: synchronized G0 and Phases 0/1/3; the user modem-change decision is complete, but exact
  replacement selection, documented bidirectional audio, sourcing, height and power evidence remain open.
- No KiCad design file was modified by this documentation update.

## Rev 0.12d — Phase 0 call-audio and low-profile interface research; G0 remains open — 2026-12-20

Summary: Resumed the interrupted read-only research. Quectel RM520N Series Specification V1.7 lists
RM520N-GL as optional VoLTE but RM520N-EU/GP as digital audio plus VoLTE, with digital audio marked
under development; Quectel forum staff also describe GL as data-only. The ttyUSB note remains a
candidate test procedure, not evidence of supported bidirectional PiPhone call audio. Recorded
low-profile SH battery/header candidates without approving an exact replacement part.

Changes from previous revision:
- `docs/decisions.md`: added the V1.7/V1.4 voice-feature distinction, forum evidence and the continuing
  item-13 G0 blocker; added ASR00008/ASR00012 and JST BM02B/SM02B candidate evidence with stock and
  preliminary height calculations.
- `docs/rough-layout.md` Rev 3.4: added candidate battery/header stack rows and retained exact-part and
  power-budget verification tasks.
- `docs/roadmap.md`: preserved G0 as open pending a voice-capable modem decision, authoritative audio
  validation, or an explicit user-approved call-audio deviation.
- No KiCad design file was modified by this research/documentation update.

## Rev 0.12c — User architecture dispositions; call-audio validation remains open — 2026-12-20

Summary: Recorded the user's decisions for universal microSD, cellular call-audio disposition,
battery location/interface, USB-C host/device with recovery, and the official display power cable.
A different low-profile battery is permitted when its shipped plug matches the carrier connector and
is available with the correct mating gender/type. The §2.b datum remains confirmed; no system height
PASS or call-audio validation is claimed.

Changes from previous revision:
- `docs/decisions.md`: selected the USB3-1 USB microSD reader architecture, retained RM520N-GL pending
  PCM call-audio validation, approved a low-profile battery/connector deviation with matching shipped
  plug and availability, removed the §3.c bottom-location conflict, selected host/device USB-C with
  recovery, and preserved the official three-position display power cable.
- `docs/rough-layout.md` Rev 3.3: updated battery placement to the top-side edge of the cutout facing the
  cell, with adjustable location and correct mating gender/type; exact parts remain open.
- `docs/roadmap.md`: synchronized the remaining G0 evidence and Phase 1/3 work. G0 remains open for
  selected-firmware/end-to-end call-audio validation; exact interface selections are assigned to
  Phase 1/2/3 rather than silently treated as completed.
- No KiCad design file was modified by this documentation update.

## Rev 0.12b — User-confirmed §2.b height datum; G0 remains open — 2026-12-20

Summary: Recorded the user's mechanical interpretation of the 10 mm hard limit. The carrier PCB
and hardware directly installed on it are included; the case-mounted display body and battery
body in the cutout are excluded from that stack, while the display cable attachment and battery
connector remain included. Battery thickness and display/case envelope are separate checks.

Changes from previous revision:
- `docs/decisions.md`: replaced the unconfirmed-datum alternatives with the confirmed datum, updated
  the CM5/battery/display status wording, and retained exact-part and connector decisions as open.
- `docs/rough-layout.md` Rev 3.2: applied the confirmed datum to the preliminary stack-up and removed
  the request for another datum decision.
- `docs/roadmap.md`: synchronized the current-state, Phase 0, Phase 5 and open-item records; G0 is not
  complete because microSD, USB role, call audio and battery/display interfaces remain open.
- No KiCad design file was modified by this documentation update.

## Rev 0.12a — Phase 0 audit corrections; G0 remains open — 2026-12-20

Summary: Corrected the Rev 0.12 documentation draft after a read-only consistency audit. The
current records now use the exact 4-bit CM5Lite SDIO pin set, CM5IO J5 ground mapping, the verified
BQ25890 footprint object breakdown, and conditional wording for height, battery and display
interfaces. The documented RM520N-GL ttyUSB PCM path is recorded as a candidate, not an approved
call-audio architecture.

Changes from previous revision:
- `docs/decisions.md`: corrected SDIO pins (57/61/62/63/67/69/75), J5 grounds, USB3-1 common-VBUS
  qualification, display power-cable middle-position treatment, and open-item statuses.
- `docs/symbol-pins.md`: corrected BQ25890 readback to 39 objects = 24 leads + two EP copper objects +
  nine thermal vias + four paste-only apertures; 25 unique pad numbers remain.
- `docs/rough-layout.md` Rev 3.1: marked the saved STEP as legacy/reference evidence, made display-height
  failure conditional on the datum, and labelled the ≈9.8 mm XH value as a generic screening assumption.
- `docs/roadmap.md`: synchronized Phase 0/3 open-item instructions and preserved G0 as incomplete.
- Recorded JST SH and Genesys GL823 only as unaccepted candidates for the battery-interface and
  universal-microSD decisions; no sourcing or architecture deviation is approved by that record.
- **Supersession note:** historical Rev 0.5/0.6 height PASS statements and the Rev 0.10 BQ25890
  “ACCEPTED” statement are not current evidence; final package/land-pattern inspection remains
  Phase 1. Historical entries are preserved for traceability.
- No KiCad design file was modified by this documentation correction.

## Rev 0.12 — Phase 0 evidence reconciliation; G0 remains open — 2026-12-20

Summary: Reconciled the design records with current official CM5/CM5IO, Quectel, battery,
display and package evidence. Withdrawn the previous blanket 10 mm height PASS and the stale
BQ25890 0.4 mm pitch/25-pad-object description. Recorded the remaining user decisions for the
height datum, universal microSD operation, cellular call audio, battery/display interfaces,
and USB-C host/device/recovery role. This is a documentation milestone, not G0 approval.

Changes from previous revision:
- Updated `docs/decisions.md` to Rev 0.12 with CM5 pin 93/94/96/101 USB control facts, separate
  MIPI0/USB3-0 physical-pin mapping, conflicting RM520N-GL call-audio evidence, USB3-1 microSD
  reader proposal, and corrected SSD height range (approximately 2.23–2.5 mm).
- Updated `docs/rough-layout.md` to Rev 3 with a preliminary physical stack-up for both official CM5
  connector options and explicit battery/display envelope alternatives; no system-level PASS.
- Corrected `docs/symbol-pins.md` BQ25890 package data: RTW 24-pin, 4 × 4 mm, 0.5 mm pitch; readback
  distinguishes 39 pad objects from 25 unique pad numbers. TPS61288 RQQ-11 footprint remains blocked.
- Updated `docs/roadmap.md` Phase 0/G0 criteria and open-item ownership; added this changelog entry.
- No schematic, PCB, symbol, footprint, library-table, or project design file was modified.

## Rev 0.11 — End-to-end carrier PCB roadmap created — 2026-12-20

Summary: Created `docs/roadmap.md`, mapping the project from its current Rev 0.10 state through
completed schematic, carrier PCB layout, independent §5.f audit, manufacturing release, and
hardware verification. The roadmap defines evidence-based gates G0–G7 and assigns every open
research item to a closure phase. It also flags two pre-placement documentation issues: stale
statuses for resolved open items 9 and 15, and the BQ25890 0.4 mm versus 0.5 mm package-pitch
inconsistency in `docs/symbol-pins.md`/footprint records.

Changes from previous revision:
- Added `docs/roadmap.md` with current-state baseline, design controls, phase dependencies, detailed
  schematic/PCB tasks, independent-audit requirements, and bench functional/mechanical tests.
- No schematic, PCB, symbol, or footprint design files were modified by this roadmap entry.

## Rev 0.10 — POWER sheet build started: project symbol library + first custom symbols — 2026-12-18

Summary: Began populating the POWER sheet. Created the project symbol library
(`schematics/piphone.kicad_sym`, registered as `piphone`), the pin-map acceptance record file
(`docs/symbol-pins.md`), and two custom symbols from verified datasheet pin tables:
**BQ25890** (SLUSC86D Oct 2022, Figure 7-1 top view — 21 graphical pins incl. stacked
13,14/15,16/17,18/19,20 + EP; footprint `Package_DFN_QFN:Texas_RTW_WQFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm_ThermalVias`
verified via pad readback — ACCEPTED) and **TPS61288** (SLVSFP3C Mar 2022, Table 6-1 — 10
graphical pins incl. SW stack 4,9; footprint BLOCKED: no VQFN-11/RQQ footprint exists in any
library, must be authored from the TI package drawing before schematic placement).

Changes from previous revision:
- New files: `schematics/piphone.kicad_sym` (project symbol library), `docs/symbol-pins.md` (pin-map
  acceptance records per the kicad-library skill contract), `schematics/sym-lib-table` (library
  registration, written by the MCP tool).
- Datasheets downloaded and pin tables verified: BQ25890 (pp. 6–8), TPS61288 (p. 4).

## Rev 0.9 — Power management ICs selected and user-confirmed — 2026-12-18

Summary: Power architecture for the POWER sheet settled and confirmed by the user
(including the USB-PD 9 V sink). Selected: TI BQ25890 charger (5 A switch-mode, NVDC power
path, I2C, VIN 3.9–14 V — DigiKey ~221 in stock), TI TPS61288L sync boost (15 A, 2.5×3 mm
VQFN-HR → +5V_SYS — DigiKey 44,886 in stock; optional parallel second device per TI ref
design PMP40909), WCH HUSB238 USB-PD sink (9 V negotiation for fast charging; KiCad symbol
already exists in the Interface_USB library). Power-latch circuit added (button-set latch,
CM5 `PWR_HOLD` GPIO, PMOS load switch for the boost). USB-C carries USB 2.0 data only in v1
(no SuperSpeed population; CM5 USB 3.0 #2 stays spare). BQ25890/TPS61288L require custom
project symbols created from datasheet pin tables; TPS61088 (earlier candidate) rejected —
0 stock on DigiKey. `docs/decisions.md` §3.5 rewritten accordingly.

Changes from previous revision:
- `docs/decisions.md` §3.5: charger/boost/PD/latch/protection architecture with selected part
  numbers and DigiKey stock status.
- Background stock verification: TPS61088RHLR = 0 on DigiKey (rejected); BQ25890RTWR in
  stock; TPS61288LRQQR 44,886 in stock ($1.12–2.09).

## Rev 0.8 — Schematic phase started (§5.d): sheet hierarchy created — 2026-12-18

Summary: User approved starting the full schematic. Created the hierarchical KiCad
structure via Copperpour MCP tools: root `schematics/piphone.kicad_sch` linked to eight child sheets —
POWER (A4), CM5 (A3), MODEM_5G (A3), STORAGE, MESHTASTIC, AUDIO, USB_DATA, DISPLAY (A4).
Live schematic viewer started for review. Background investigation launched for the
charger/boost power IC selection (open item 9: DigiKey-stock switching charge-management
with power path + synchronous 5 V boost ≥ 4 A; USB-PD sink decision).

Changes from previous revision:
- New files: `power.kicad_sch`, `cm5.kicad_sch`, `modem_5g.kicad_sch`, `storage.kicad_sch`,
  `meshtastic.kicad_sch`, `audio.kicad_sch`, `usb_data.kicad_sch`, `display.kicad_sch`,
  all linked into the root sheet with named sheet boxes.
- No component-level design content yet; block-by-block build to follow (POWER first).

## Rev 0.7 — Audio codec research validated (background investigation) — 2026-12-18

Summary: Independent background investigation into audio codec alternatives completed. The
selected TI TLV320AIC3204 was confirmed as the best candidate: single-chip coverage of all
audio paths (I2S + I2C control, HP amp for the TRRS jack, H-class amp that can directly
drive the earpiece receiver, 2 mic inputs with bias + PGA, DAPL processing), VQFN-32 5×5 mm
≤1.0 mm height, DigiKey in stock ~$4.55 (1000+). Alternatives rejected: TLV320AIC3120
(needs external HP amp, larger package, no advantage); Realtek RT61605 (mono speaker only —
fails the two-speaker requirement). Findings recorded in `docs/decisions.md` §3.7, including a
note that the H-class earpiece drive may allow a mono class-D amp (TPA2006D1) for the
speakerphone — final amp topology remains open item 10 for schematic phase. No design-file
changes; documentation only.

## Rev 0.6 — Layout restructured per user review (§5.c revision) — 2026-12-18

Summary: User approved the rough outline (118 × 189 mm) and directed a zoning revision, now
reflected in `docs/rough-layout.md` Rev 2: battery cutout near the bottom edge, continuing all
the way to the right side of the board (open at the right edge); a bottom strip below the
cutout carrying only USB-C power/data and mic/speaker wiring, sized for USB-C
insert/remove structural rigidity; battery connector + power management above the cutout
with a single power flow upward into the board; all four card connections (CM5, 5G modem,
M.2 drive, Meshtastic) above the battery area; power + volume buttons grouped on the right
edge (Pixel-10 style); SIM/microSD on the left edge; TRRS jack in the bottom area.
Open item 15 (layout review) resolved. §5.d schematic is the next phase.

Changes from previous revision:
- `docs/rough-layout.md` rewritten to Rev 2: new bottom-to-top zoning (bottom strip → cutout →
  power band → card area), revised edge assignments (buttons right side, jack bottom,
  SD/SIM left), updated ASCII sketch, zone height check for the new stacking, and a bottom-
  strip rigidity item added to the §5.e verification checklist.
- `docs/decisions.md` §2 updated with the Rev 0.6 user-directed geometry; open item 15 marked
  resolved.
- Height verification unchanged: worst-case zone remains the CM5 at ≈ 8.3 mm vs. the 10 mm
  hard limit.

## Rev 0.5 — Geometry confirmed; rough layout + height verification complete (§5.c) — 2026-12-18

Summary: User confirmed all major component decisions (RM520N-GL 5G modem, RAK19713, TL3340
buttons, USB-C power+data mux, audio architecture) and clarified the geometry: all
components on the top face including the battery connector; buttons/microSD/SIM on the
edges; PCB outline limited to the 7-inch Touch Display 2 outline (120 × 189.5 mm); one
single battery cutout opening at one PCB edge, with the battery sitting in the hollowed
area (not on the PCB). Created the §5.c rough layout (`docs/rough-layout.md`) with a preliminary
block arrangement (~118 × 189 mm, right-edge cutout) and completed the Z-height
verification: worst-case stack ≈ 8.3 mm (CM5 zone) vs. the 10 mm hard limit.

Changes from previous revision:
- `docs/decisions.md` updated to Rev 0.5 / CONFIRMED status: §2 geometry rewritten per user
  clarification (top-face battery connector; cutout opens at one edge; outline limit =
  display outline; 10 mm read as the PCB-mounted stack); battery connector moved to the top
  face in §3.5; height budget corrected (battery zone ≈ 8.1 mm with the cell sitting in the
  cutout; worst case is now the CM5 zone at ≈ 8.3 mm, margin ≈ 1.7 mm); socket-height
  robustness note added (~1.5 mm tolerance keeps all zones ≤ ~9.8 mm).
- Created `docs/rough-layout.md` (§5.c deliverable): outline constraints and proposed size
  (118 × 189 mm), edge assignments (USB-C bottom center; microSD/SIM/volume keys left edge;
  lock/power right edge above the cutout; display FFC + power header top; TRRS jack
  proposed bottom-right of USB-C), zone/block arrangement with ASCII sketch, battery cutout
  geometry (~101 × 69 mm, right-edge opening — chosen because bottom/top edges conflict
  with USB-C and display hardware), per-zone height table, and a pre-§5.e verification
  checklist (vendor mechanical drawings for the CM5 socket, M.2 Key M/Key B sockets,
  mini-PCIe socket, battery datasheet cutout/connector, RM520N antenna/USB requirements).
- Height verification conclusion: the 10 mm limit is achievable in every zone with ≥ 1.5 mm
  margin; the binding zone is the CM5 (1.6 PCB + ~2.0 socket + 4.7 module ≈ 8.3 mm).
- Added open item 15: user review of the rough layout (cutout edge, outline, zone
  arrangement) before starting the full schematic (§5.d).

## Rev 0.4 — User feedback incorporated: 5G modem requirement + audio subsystem — 2026-12-18

Summary: Recorded user decisions (5G required for the modem; RAK19713 and TL3340 confirmed;
USB-C = power + data via USB 2.0 mux; audio subsystem required; geometry returned for
clarification). Researched and proposed a 5G modem solution (Quectel RM520N-GL, M.2 Key B)
and a complete audio subsystem. Updated the CM5 interface plan, Z-height budget, and open
items. `docs/decisions.md` brought to Rev 0.4.

Changes from previous revision:
- Replaced the LTE modem proposal (EG25-G mini PCIe) with the **Quectel RM520N-GL 5G NR
  Sub-6 M.2 Key B module** (30 × 52 × 2.3 mm, USB 3.x backhaul, Qualcomm SDX62), per the
  user's requirement that 5G is necessary. Documented that no mainstream 5G mini-PCIe card
  exists; spec §0 ("M.2 or mini PCIe") permits the M.2 Key B socket. EG25-G retained only as
  a fallback alternative.
- Documented all three user-requested power mitigations for the modem: 5G disable / band
  restriction / LTE-only (`AT+QNWPREFCFG` modes), sleep mode (`AT+QSCLK`), and power-down
  (`AT+QPOWD` plus a carrier-gated 3.3 V slot rail via load switch).
- DigiKey status for the RM520N recorded: family listed on DigiKey (GLAA variant part number
  exists; AP variant 0 on hand / 24-week lead); immediate stock at sixfab/techship ~$299–300
  → criterion (a) partial/deviation, superseded by the user's explicit 5G requirement.
- Added §3.7 audio subsystem: TLV320AIC3204 codec (DigiKey in stock) + TPA2016D2 stereo
  class-D amp (earpiece + speakerphone) + 2 electret board mics + 3.5 mm TRRS jack with
  detect; handset/speakerphone/headset mode routing defined; call-audio path (modem
  PCM/VoLTE vs. CM5 I2S sharing) flagged as an open item with three candidate approaches.
- Updated the CM5 interface plan: the modem's USB 3.x backhaul frees the single USB 2.0
  port, which now feeds the user-approved USB 2.0 mux (USB-C data / optional RAK19713 USB).
- Updated the Z-height budget: modem zone improved to ≈ 5.7 mm; worst case remains the
  battery zone ≈ 9.7 mm vs. the 10 mm hard limit.
- Added priority verification flags: CM5 USB signal exposure per port (USB 2.0 pair count,
  USB 3.0 SS-only operation); RM520N USB 2.0 requirement; modem 4-antenna + GNSS strategy;
  audio earpiece/jack part selection.
- Geometry interpretation returned by the user as "other clarification needed" — re-
  confirmation pending before rough layout (§5.c).

## Rev 0.3 — Major component decisions documented (§5.b) — 2026-12-18

Summary: Researched and documented proposed major-component selections against the §5.b.i
criteria (DigiKey stock → height ≤ 10 mm → documentation → power/size). Created
`docs/decisions.md` covering the modem, Meshtastic module, buttons, storage/boot, battery/power,
display interface, CM5 bus allocation, and a Z-height budget preview. Selections are
**pending user confirmation** before the rough layout (§5.c) and schematic (§5.d).

Changes from previous revision:
- Proposed cellular modem: Quectel EG25-G Mini PCIe (LTE Cat 4) — DigiKey in stock;
  51 × 30 × 4.9 mm card fits the height budget (≈ 8.5 mm stack). 5G modules rejected per
  §5.b.iii (high power, size).
- Proposed Meshtastic module: RAK19713 Mini PCIe (nRF52840 + SX1262, runs Meshtastic
  on-card, ≈ 7.8 mm stack). Documented criterion-(a) deviation: no M.2/mini-PCIe Meshtastic
  card is carried by DigiKey; RAK19714 (meshtasticd-on-CM5 variant) recorded as the
  alternative.
- Proposed side buttons: E-Switch TL3340AF160QG side-actuated SMD tactile ×3 (DigiKey
  EG4627TR-ND, in stock, ~$0.55); VOL± → GPIO keys, LOCK/POWER → CM5 power-button input.
- Confirmed Touch Display 2 (7″) interface: the DSI connector carries video **and** touch;
  CMIO boards use a 22-pin 0.5 mm FFC (Standard–Mini Display FFC); display is powered via a
  3-pin 5 V/GND GPIO power cable. Carrier needs a 22-pin FPC connector + 3-pin power header.
- Resolved the single-CM5-USB-2.0-port constraint: modem takes USB 2.0; RAK19713 uses UART;
  optional GPIO-controlled USB 2.0 mux footprinted for USB-C data/flashing (user decision).
- Documented the spec-geometry interpretation (top face = component side; battery connector
  and USB-C on bottom edge; SD/SIM/buttons on side edges) for confirmation.
- Drafted the Z-height budget: worst case ≈ 9.7 mm (battery zone) vs. the 10 mm hard limit —
  feasible, but all socket/connector heights flagged for verification in §5.c.
- Recorded 11 open items, including the spec gap: no audio subsystem (codec/speaker/mic) is
  mentioned anywhere in the build specifications — user decision requested.

## Rev 0.2 — Component selection research (§5.b, in progress) — 2026-12-18

Summary: Began selection of the major components (5G/LTE modem, Meshtastic module, buttons)
using the §5.b.i decision criteria, in priority order: (a) DigiKey stock availability,
(b) component height keeping total installed stack ≤ 10 mm, (c) reviews/documentation,
(d) power consumption and physical size.

Changes from previous revision:
- Confirmed CM5 platform facts from official Raspberry Pi sources: 55 × 40 × 4.7 mm module,
  1 × PCIe 2.0 x1, 1 × USB 2.0, 2 × USB 3.0, up to 30 GPIO, eMMC options 0/16/32/64 GB.
  Confirmed all CM5 SKUs (incl. 4 GB / 8 GB RAM, with and without eMMC) share one footprint,
  satisfying §1 and §1.a.
- Confirmed battery reference part MIKROE-4475 (DigiKey 1471-MIKROE-4475-ND): 3.7 V LiPo,
  6 Ah, 99.0 × 67.0 × 8.1 mm, wire leads with connector, DigiKey in stock. Its 8.1 mm
  thickness drives the §3.e cutout geometry and the total-height budget.
- Shortlisted cellular modem candidates: Quectel EG25-G (LTE Cat 4) — mini PCIe variant is
  listed In-Stock on DigiKey (EG25GGB-MINIPCIE / -S); 5G modules considered and set aside
  per §5.b.iii (high power draw, larger size).
- Shortlisted Meshtastic candidates: RAK19713 (mini PCIe, nRF52840 + SX1262, runs Meshtastic
  on-card, USB + UART) and RAK19714 WisMesh Gateway Card (mini PCIe, CH341 + SX1262, radio
  for meshtasticd on the host). DigiKey availability check pending.
- Identified a CM5 interface budget issue to resolve in the schematic: the single CM5 USB 2.0
  port is required by the LTE modem (mini PCIe carries USB 2.0 only), so the bottom-center
  USB-C port (§3.d) needs a defined role (charging vs. data muxing).

## Rev 0.1 — Project kickoff (§5.a) — 2026-12-18

Summary: Project initialized. Build specifications read and analyzed; the §5 work-flow was
adopted as the build guide for the project.

Changes from previous revision (initial revision):
- Read `piphone build specifications.txt`: goal is a CM5-based cellular phone on a single
  carrier PCB; hard ≤ 10 mm installed-height limit (§2.b); top-side connection points (§2.a);
  side buttons vol+/vol−/lock (§2.c); official 7″ touch display connector (§3.a); side
  microSD + SIM (§3.b); bottom Li-Ion connector with on-board protection circuitry (§3.c);
  bottom-center USB-C (§3.d); single battery cutout referencing MIKROE-4475 (§3.e);
  M.2 2230 boot/secondary drive logic (§3.f).
- Inspected existing KiCad project state: empty schematic (`schematics/piphone.kicad_sch`) and PCB
  (`piphone.kicad_pcb`) skeletons, KiCad 10.0, project file `schematics/piphone.kicad_pro` present.
- Established the work-flow order: changelog → component decisions → rough layout + height
  confirmation → full schematic → carrier PCB → independent audit via a child process (§5.f).
- Noted §6: all design comments and documentation live in markdown files, never inside the
  schematic or PCB design files.