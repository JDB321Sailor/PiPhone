# PiPhone carrier PCB — Phase 6 mechanical fit, under-device clearance, and antenna accommodation audit

**Status:** Rev 0.20 (post-audit corrections; 2026-12-24 antenna/switch/render/scope correction) · 2026-12-24 · Requirements: `requirements.md` Rev 1.5
(user-approved 2026-12-23 DIM-4 exception for the two R3 antenna cable-relief notches) · Board:
saved `piphone.kicad_pcb` SHA-256
`69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`.
Machine-readable evidence: `evidence/phase6/phase6-fit-audit.json`.

This audit extends the Phase 5 mechanical/height record (`phase5-mechanical-audit.md`,
`rough-layout.md` Rev 5.0) with the Phase 6 edge notches, installed-device envelope check,
under-device component-height check, revised antenna accommodation in the case recess, cable
reach/height analysis, and final saved-board/DRC readback.

## 1. Outline, battery cutout, mounting holes, and approved edge notches

| Item | Verified geometry on final saved board | Requirement / status |
|---|---|---|
| Outline extent | **118 × 189 mm** (within 120 × 189.5 mm display footprint); board thickness 1.6 mm, 4 copper layers | DIM-1 **PASS** |
| Battery cutout | Single continuous right-open cutout **x 18..118, y 102..171** (100 × 69 mm) | DIM-4/DIM-5/EXC-4 **PASS at geometry level** |
| Top antenna cable-relief notch | Semicircular R3.0 mm edge relief centered **(77.0, 0.0)**, mouth **x 74.0..80.0**, deepest **y = 3.0**; inside `MODEM_ANT_CABLE_EXIT` x 62..92, y 0..14.5 | DIM-4 Rev 1.5 approved exception **PASS** |
| Left antenna cable-relief notch | Semicircular R3.0 mm edge relief centered **(0.0, 69.5)**, mouth **y 66.5..72.5**, deepest **x = 3.0**; inside `RAK_ANT_CABLE_EXIT` x 0..8, y 62..77 | DIM-4 Rev 1.5 approved exception **PASS** |
| Edge.Cuts readback | 12 board shapes: 10 lines + 2 arcs in one closed contour; single cutout plus two open-edge notches | Edge Cuts/DRC **PASS** |
| Notch/keepout copper check | 0 tracks, 0 vias, 0 pads inside top notch, left notch, `MODEM_ANT_CABLE_EXIT`, `RAK_ANT_CABLE_EXIT`, or `CM5_ANTENNA_CUTOUT` | `phase6-fit-audit.json` **PASS** |
| MNT-1 mounting holes | H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184), H8 (108,94); five NPTH φ3.2 mm holes | MNT-1 **PASS** |
| Component placement side | All **403** current footprints on **F.Cu**: 338 original schematic components (including M1/H9) + 4 new CC role-switch parts (U35, R99, R100, C160) + 56 added bring-up test points (TP1–TP56) + 5 board-only MNT-1 holes H4–H8; no bottom-side components | PLT-3 **PASS** |

## 2. Installed-device envelopes (display excluded from carrier fit check by requirements)

| Device / envelope | Board-mm rectangle | Extent / interference check |
|---|---|---|
| Raspberry Pi CM5 body (55 × 40 mm) on J3/J4 | x 4..59, y 10..50 | Inside 118 × 189 outline and y < 102; no overlap with modem/RAK/battery/cutout; 3 mm to modem, 4.5 mm to RAK |
| SIM8260G-M2 modem (M.2 3052 B-key, 52 × 30 mm) in J7 | x 62..92, y 18..70 | Inside outline and y < 102; 2 mm to SSD, 32 mm to battery; latch H2 at (77,19) |
| Kingston M.2 2230 NVMe SSD (30 × 22 mm) in J5 | x 94..116, y 18..48 | Inside outline; 56 mm to battery; latch H1 at (105,19) |
| RAK19713 mini-PCIe card (51 × 30 mm) in J9 | x 4..55, y 54.5..84.5 | Inside outline and y < 102; 4.5 mm below CM5, 19.5 mm above battery; latches H3 (8.9,59.45), H9 (8.9,83.65) |
| BatterySpace `PL896474H-WR-V1` pack (78 × 65 × 9.5 mm) | x 38..116, y 104..169 | **Inside battery cutout** x 18..118, y 102..171; 20 mm left connector/lead corridor; 2 mm top/bottom margins; right side open |
| AMASS `XT30PW-M20.G.Y` J2 at cutout edge | body x 22.025..35.975, y 88.5..101.8 | Top face; mating face toward cutout; factory XT30U-F plug (12.4 × 10.2 × 5.6 mm high; mated length 20.1 ±0.5 mm) and 18 AWG leads in left cutout corridor x 18..38 clear of battery body x ≥ 38; plug cross-section inside J2 8.15 mm vertical envelope → 9.75 mm direct stack; physical cable-bend/plug fit Phase 7 unavailable |
| Antennas — revised selection/layout in §5 below | Bodies in case recess beneath PCB, within 120 × 189.5 mm display footprint; all five MNT-1 screw holes clear (min 6.0 mm at H8/ANT2); may overlap battery cutout region per user direction | Not on PCB copper; case recess depth ≥1.2 mm clears bottom-side leads/locating pegs/screws; 0.1 mm insulating film/air gap to PCB back; case design/fabrication is a separate project |
| Display (official Touch Display 2) | Excluded from carrier fit check per EXC-6; 120 × 189.5 mm display footprint used as antenna/overall limit | Display FFC ribbon (J10) and 3-position power cable (J11) shown connected with tear-away/extension note in renders; display body 14.92 mm depth is a separate case/chassis check (DIM-6 unavailable) |

No device-envelope overlap pairs were found; battery/XT30 envelope and clearance match the Phase 5
record. The two notches remove only edge material inside antenna cable corridors and do not reduce
any device envelope or mounting hole.

## 3. Under-device component clearance (installed hardware cannot be impeded)

Components under each module/card shadow were checked using the Phase 5 per-reference heights plus
0.0 mm bare-pad height for test points; new Phase 6 parts U35 (TSSOP-16, 1.1 mm above PCB), R99/
R100/C160 (0402, 0.5 mm above PCB) and TP55/TP56 (bare pads) are included. This revision checks
**actual footprint bounding-box overlap** with each card shadow (not just component-center
containment), excluding the socket/latch interface parts intended for that card.

| Device shadow | Allowed height above PCB | Footprints intersecting shadow extent | Tallest height above PCB | Violations | Result |
|---|---:|---:|---:|---:|---|
| CM5 (x 4..59, y 10..50; excludes J3/J4) | ≤ 2.50 mm | 70 (includes new bare TP55/TP56) | 2.00 mm | 0 | **PASS** (0.50 mm margin) |
| SIM8260G-M2 modem (x 62..92, y 18..70; excludes J7/H2) | ≤ 2.50 mm | 45 | 1.45 mm | 0 | **PASS** (1.05 mm margin) |
| M.2 2230 SSD (x 94..116, y 18..48; excludes J5/H1) | ≤ 2.50 mm | 1 | 0.00 mm (bare test-point pad) | 0 | **PASS** |
| RAK19713 (x 4..55, y 54.5..84.5; excludes J9/H3/H9) | ≤ 3.20 mm | 59 | 2.80 mm | 0 | **PASS** (0.40 mm margin) |

All test points are top-side exposed pads with no fitted body (0.0 mm component height). **34 of 56
test points lie within the inclusive module/card shadow extents (25 strictly interior; boundary
convention x1 ≤ x ≤ x2, y1 ≤ y ≤ y2) and require the relevant removable module/card to be removed
for probing; minimal-population bring-up before card installation is fully accessible.** The remaining TPs are in open board areas or on connector/side-accessible nets.

## 4. Installed height (DIM-2/DIM-3/EXC-6)

Datum 0.00 mm = carrier PCB bottom face; carrier PCB top = 1.60 mm. Hard limit 10.00 mm (measured
from the carrier PCB bottom face upward). Per direct user direction (2026-12-23), flat antennas
are mounted in the **case recess beneath the PCB** at a negative datum; their thickness does not
impact the carrier PCB installed-height calculation and the PCB is not altered for antenna
thickness. A **≥0.1 mm insulating film or air gap** is required between the PCB back and the
antennas/cables.

| Item | Stack from PCB bottom | Margin to 10.00 mm |
|---|---:|---:|
| RAK19713 in mini-PCIe H4.0 socket: 1.6 + 4.0 + 4.2 card/module envelope **including low-profile 2.0 mm-max U.FL plug** (see note) | **9.80 mm** (governing) | 0.20 mm |
| XT30PW-M20.G.Y J2 (own height 8.15 mm / direct 1.6 + 8.15) | **9.75 mm** | 0.25 mm |
| XT30U-F factory mating plug + 18 AWG leads (12.4 long × 10.2 wide × 5.6 high mm; mated pair length 20.1 ±0.5 mm) | Plug cross-section lies inside J2 8.15 mm vertical envelope and cutout left corridor x 18..38; **not additive beyond 9.75 mm** (calculated envelope; physical plug seating/cable bend unavailable Phase 7) | ≥0.25 mm (same 9.75 mm stack) |
| CM5 + 2 × 10164227-1004A1RLF (official 7.44 mm assembled) | **9.04 mm** | 0.96 mm |
| Modem SIM8260G-M2 in M.2 Key B H3.0: 1.6 + 3.0 + 2.3 = 6.90 mm **+ MHF4L plug 1.7 mm max (1.13 mm cable)** | **8.60 mm** | 1.40 mm |
| Mini-PCIe latches H3/H9 | 8.60 mm | 1.40 mm |
| M.2 latches H1/H2 | 7.30 mm | 2.70 mm |
| SSD in M.2 Key M H3.0 | 6.83–7.10 mm | ≥ 2.90 mm |
| Display FFC J10 connector (FH12-22S-0.5SH) + supplied FFC cable exit | 3.60 mm common envelope; cable exits parallel to PCB (thin FFC); ≤ ~4.0 mm conservative | ≥ 6.00 mm; exact supplied cable mating housing/bend DSP-5 physical verification unavailable (Phase 7) |
| Display power header J11 (M20-8890345) + supplied 3-position cable housing | 4.10 mm header; conservative ≤ ~6.6 mm with standard 2.54 mm-pitch 3-position housing envelope | ≥ 3.40 mm; exact supplied-cable physical fit/mated height DSP-5 unavailable (Phase 7) |
| Haptic motor M1 + specified pocket/retainer | **5.30 mm worst-case tolerance envelope** (nominal installed 4.50 mm; earlier 5.00/5.15 records superseded) | 4.70 mm |
| New CC-role parts U35/R99/R100/C160 | 2.7 / 2.1 mm (1.1 / 0.5 above PCB) | ≥ 7.3 mm |
| Added test-point pads (bare copper/mask openings, no parts) | 1.60 mm PCB only | 8.40 mm |
| Battery body in cutout (separate ≤10 mm check) | **9.50 mm** | 0.50 mm |
| Case-mounted display body (EXC-6 separate envelope) | 14.92 mm depth | excluded from carrier stack; DIM-6 case check unavailable |
| Antennas in case recess beneath PCB | **negative Z datum** below PCB bottom; **≥0.1 mm insulating film or air gap** to PCB back per user direction | not part of top-side stack; case recess depth ≥1.2 mm clears trimmed leads/screws |

**RAK19713/U.FL height derivation (C1 correction):** RAK19713 total thickness 4.2 mm = 1.2 mm
mini-PCIe card PCB + 3.0 mm RAK4630 module (1.0 mm module PCB + 2.0 mm shield/components). The
U.FL/MHF1 receptacle sits on the RAK4630 module PCB top, 1.2 + 1.0 = 2.2 mm above the card bottom.
A low-profile **U.FL-LP(V)-040HF-class 0.81 mm-cable plug has 2.0 mm max mated height** from that
surface, placing its top at 4.2 mm above the card bottom — exactly the RAK card/shield envelope
top — so the governing stack remains 1.6 + 4.0 + 4.2 = **9.80 mm**. A standard 2.5 mm-max U.FL
plug would reach 4.7 mm above card bottom (10.30 mm total) and is **prohibited**. The selected
Siretta ECHO36B 0.81 mm cable is specified to be supplied with the low-profile 2.0 mm-max plug;
this connector-body height is an open order-time/incoming-inspection confirmation (see
`exports/phase6/assembly/antenna-and-case-installation.md` §5) and is not claimed verified.

**Display cable mating housings:** exact supplied-cable fit/mated-height remains the DSP-5
physical verification item (unavailable/Phase 7). The conservative bounds above show large
headroom to 10.00 mm; no claim of DSP-5 completion is made.

## 5. Antenna accommodation (case recess, MNT-1 mounting-hole avoidance, cable reach) — 2026-12-24 user correction

**User direction (2026-12-24):** antennas **may be placed over the battery cutout area**; the
prior "no antenna over battery cutout/battery body" constraint was not intended and has been
removed. The controlling antenna-placement requirement is that all antenna bodies stay clear of
the **five MNT-1 PCB mounting screw holes** H4–H8. The carrier project also notes that PiPhone
**case design and fabrication are a separate project/function**; this package hands off antenna
and cable interface coordinates/keepouts, not a case design or fabrication plan.

Selected antennas (full sourcing record in `docs/phase6-sourcing.md` §2 and installation details in
`exports/phase6/assembly/antenna-and-case-installation.md`):

- **Cellular (ANT0–ANT2) — 3× TE Connectivity Linx `L000848-09`:** flexible PCB 5G/LTE HDP
  antenna, **90 × 20 × 0.15 mm**, **MHF4L** plug, **150 mm Ø1.13 mm** coax, adhesive mount,
  617–5000 MHz; datasheet efficiency 50.0/51.5/49.0/58.5/63.6/74.1/59.3%, average gain -3.0/-2.92/
  -3.1/-2.33/-2.0/-1.31/-2.31 dBi, VSWR max 2.9/2.8/2.8/1.9/1.9/2.3/2.0 across its seven bands.
- **Cellular + GNSS (ANT3) — 1× Abracon `AANI-FB-0179-4`:** 5G/4G + GNSS combo FPC,
  **119 × 19 × 0.2 mm**, **MHF4/IPEX-4** plug, **150 mm Ø1.13 mm** cable, adhesive; cellular
  698–960/1710–2690/3300–5925 MHz plus **GNSS L1/G1 1565–1612 MHz**; VSWR max
  3.2/1.5/2.5/2.5/3.3; peak gain 2.6/0.9/4.6/5.7/3.7 dBi; max efficiency 73/30/70/71/56% (avg
  56/28.5/60/56/41%); 50Ω, 5 W. Abracon listing showed in-stock-soon; public distributor stock
  unavailable/order-time check (EXC-11 rationale).
- **LoRa — 1× Siretta `ECHO36B/0.25M/IPEX/S/S/26`:** flexible FPC 868/915 MHz antenna,
  **110 × 21 × 0.2 mm**, **Ø0.81 mm 250 mm** coax, **U.FL/I-PEX MHF-I low-profile-compatible**
  plug, adhesive mount; 863–870/902–928 MHz; average efficiency 75.51%/68.45%, max VSWR 1.72/2.12,
  peak gain up to 7.03/7.19 dBi; ground-plane independent.

| Layout item | Board-mm placement (back view same orientation as front) |
|---|---|
| ANT0 (cellular) | vertical column **x 38..58, y 87..177**; feed/top end **(48, 87)** |
| ANT1 (cellular) | vertical column **x 60..80, y 87..177**; feed/top end **(70, 87)** |
| ANT2 (cellular) | vertical column **x 82..102, y 87..177**; feed/top end **(92, 87)** |
| ANT3 (cellular+GNSS) | horizontal top row **x 0..119, y 21..40**; feed/right end assumed **(118.5, 30.5)** — confirm drawing at receipt |
| LoRa (Echo 36B) | horizontal mid band **x 0..110, y 59.9..80.9**; feed/left end **(0, 70.4)** aligned at the left R3 notch |

- **Display footprint / board fit:** all five bodies lie within the **120 × 189.5 mm** display
  footprint (x -1..119, y -0.25..189.25); no antenna-to-antenna overlap. ANT0–ANT2 vertical
  columns and LoRa extend over the right-open battery cutout region (x18..118, y102..171) and/or
  battery body projection; this is **permitted** per user direction 2026-12-24.
- **MNT-1 mounting-screw-hole avoidance (MANDATORY — checked for all five H4–H8):** every antenna
  body maintains **≥5.0 mm centre-to-body distance** to all five φ3.2 mm NPTH mounting holes
  (covering the hole edge, M3 screw head and courtyard/assembly clearance). Minimum distances:
  H4 (5,5) ≥16.0 mm; H5 (113,5) ≥16.0 mm; H6 (5,184) ≥33.7 mm; H7 (113,184) ≥13.0 mm;
  **H8 (108,94) = 6.0 mm** (nearest body is ANT2 column x82..102, y87..177). **PASS.**
- **Other through-PCB features (ideal preference, not absolute):** all through-hole connector
  bodies J1 (USB-C), J2 (XT30), J12 (TRRS) are clear of all five antenna bodies (with ≥0.5 mm
  body margin; nearest J2-to-ANT0 gap 1.5 mm and J1-to-ANT columns ≥1.9 mm). One residual is
  documented: the LoRa body (x0..110, y59.9..80.9) overlaps the two **J7 M.2 socket NPTH
  locating-peg holes** at (67, 68.5) and (87, 68.5) (the J7 socket body itself is top-side and
  no copper/pad is altered); the LoRa body also passes close to H3/H9 latch holes without
  overlapping (edge gaps ~0.1 mm / ~0.02 mm). The separate case recess shall provide ≥1.2 mm
  local depth and insulation over these locating/latch features; exact physical clearance is a
  Phase 7 fit check (unavailable).
- **Case recess / insulation (user direction 2026-12-23):** antenna bodies and cables are mounted
  in the **non-conductive case recess beneath the PCB** (negative Z from PCB bottom face). A
  **≥0.1 mm polyimide/PET insulating film or air gap** separates the antennas/cables from the PCB
  back face, including over the battery cutout region. **No PCB design changes (cutouts, copper
  clears, thickness changes) are made for antenna thickness.** Case recess depth shall be
  **≥1.2 mm** locally over bottom-side through-hole leads, latch posts, XT30 tails, J7 locating
  pegs and mounting fasteners to clear the PLT-4 ≤1.0 mm trimmed-lead limit plus film/air gap and
  assembly margin. Antenna bodies must not be adhered directly to PCB copper/solder mask,
  fasteners, or protruding locating pegs. Case design/fabrication is a separate project.
- **Cable routing/reach:** four 150 mm MHF4L cellular cables originate at the SIM8260G-M2
  ANT0–ANT3 connectors on the modem card (front side, connectors near x66.5/72.3/81.7/87.5,
  y20.5), route up `MODEM_ANT_CABLE_EXIT`, and pass through the approved **top R3 notch**
  (x74..80, y0..3) to the case recess. New feed positions at the top ends of the vertical columns
  and the right end of top-row ANT3 give conservative estimates (straight front connectors→top
  notch at (77,2) + 4 mm edge-wrap allowance + straight notch→feed):
  **ANT0 ~115.1 mm** (margin **≥34.9 mm**), ANT1 ~108.4 mm (margin ≥41.6 mm), ANT2 ~109.4 mm
  (margin ≥40.6 mm), ANT3 ~75.6 mm (margin ≥74.4 mm) — worst cellular route is now **~115 mm**
  (previously ~128 mm), leaving ≥34 mm for bend/relief/dressing within 150 mm. AANI feed/cable
  exit is assumed right end pending drawing receipt confirmation. The 250 mm 0.81 mm LoRa cable
  routes from the RAK19713 LoRa port (front connector ~(6.2,69.5)) through `RAK_ANT_CABLE_EXIT`
  and the approved **left R3 notch** (x0..3, y66.5..72.5) directly to the LoRa feed at (0,70.4),
  leaving generous excess (~239 mm) to coil/dress in the case recess at ≥9 mm bend radius.
  Bundle/notch clearance and physical cable dressing remain Phase 7 checks (unavailable).
- **GNSS mapping/selection:** SIMCom V1.11 Table 55/56 for SIM8260G-M2 V1.03/V2.01 maps GNSS L1
  (1565–1610 MHz) onto the shared modem **ANT3** port (no separate GNSS connector). ANT3 uses
  **Abracon AANI-FB-0179-4**, which specifies GNSS L1/G1 1565–1612 MHz in addition to cellular
  bands; ANT0–ANT2 remain cellular/diversity ports. Installed GNSS/RF performance remains
  **unavailable** pending Phase 7; public/distributor stock and plug-height/feed-exit confirmation
  remain order-time gates.
- **RF limits / unavailable evidence:** the antennas are mounted on the non-conductive case
  recess, not on PCB copper; no installed VSWR/efficiency/radiation/cable-loss/detuning
  verification is available. Phase 7 RF bench/enclosure testing is required. SIMCom V1.11 Table
  59 recommended targets (>50% efficiency, >-3 dBi average gain, VSWR<2, cable loss limits) are not
  fully met by the selected cellular antenna in all bands (documented above and in sourcing
  record); this is recorded as a known RF tradeoff, not a pass. Exact mated plug-height for the
  Siretta low-profile U.FL plug and AANI MHF4 plug remains an open incoming-inspection
  confirmation (§4). The installed-back render now shows the four cellular cables entering
  from the front side through the top R3 notch and routing to the new feeds; the
  antennas-flat-beside-board render shows each cable originating at its actual on-card device
  connector before passing through the notch.

## 6. Acceptance summary

| Check | Result | Evidence |
|---|---|---|
| CM5/devices/notches within 118 × 189 outline and display footprint | **PASS** | `phase6-fit-audit.json` §`fit_checks`, notch readback, renders |
| Battery body in right-open cutout with connector/lead corridor | **PASS at geometry level** (assembly/retention Phase 7 unavailable) | `fit_checks.Battery_PL896474H`, `envelopes.XT30_J2` |
| No installed-device envelope overlaps or collision | **PASS** | `envelope_overlap_pairs: []`, installed renders |
| Under-device components below shadow clearance (CM5 ≤2.5, modem/SSD ≤2.5, RAK ≤3.2) | **PASS** | `under_device_checks` (0 violations; actual-bbox overlap counts) |
| Antennas fit within display footprint in case recess, **all five MNT-1 screw holes clear (min 6.0 mm at H8/ANT2)**, over battery cutout permitted, connect to modem/LoRa via notches with cable margins ≥34 mm, 0.1 mm film/air gap, no PCB alteration for antenna thickness | **PASS for layout/mechanical provision; evidence layout_status `PASS_WITH_DOCUMENTED_RESIDUAL` for LoRa overlap with two J7 socket locating-peg holes; AANI feed/plug-height/RF/GNSS verification unavailable** | revised installed-back/flat-antenna renders, antenna selection/installation docs, §5 |
| Switch selection/orientation (SW1–SW4) | **PASS design/board orientation:** E-Switch TL3340AF160QG right-angle side-actuated parts; rotated to -90° (270°) so actuators face +X/right edge; F.Cu signal stubs rerouted; DRC 0 errors/0 unconnected; renders updated to sideways buttons. Physical side-button actuation/case fit unavailable Phase 7 (case separate project) | board readback, `docs/phase6-manufacturing-review.md`, renders, `evidence/phase6/phase6-fit-audit.json` |
| Scope boundary | **PASS documentation:** PiPhone case design and fabrication plan is a separate function/project; carrier package contains interface handoff only | README/changelog/decisions/antenna installation doc |
| GNSS mapping/selection (MOD-5) | **Mapping and L1-capable antenna selected; installed RF unavailable** — modem ANT3 shared GNSS L1 per SIMCom V1.11 Table 55/56; Abracon AANI-FB-0179-4 specifies 1565–1612 MHz | §5 GNSS note; Phase 7 GNSS/RF test/stock confirmation unavailable |
| Approved DIM-4 two-notch exception scope respected | **PASS** | notch keepout checks all zero tracks/vias/pads; DRC 0 errors |
| Installed height ≤10.00 mm (top-side carrier stack) / battery ≤10 mm / display separate | **PASS top-side stack (9.80 governing); battery separate; display case DIM-6 unavailable** | §4, RAK plug derivation, Phase 5 height audit |
| Final saved-board DRC | **0 errors / 0 unconnected**; 418 warnings (413 board + 5 schematic-parity extra-footprint warnings for board-only H4–H8) | `exports/phase6/review/phase6-drc.json` |
| Label M1 / U18 / new CC parts | M1 ENIG/paste-free/manual POS-excluded; U18 copper/mask corrected; U35/R99/R100/C160 routed; 56 TPs | board/schematic readback, DRC/ERC |
