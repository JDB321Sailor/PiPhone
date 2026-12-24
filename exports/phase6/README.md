# PiPhone Phase 6 manufacturing package (Rev 0.20 post-audit corrections; 2026-12-24 antenna/switch/render/scope correction)

**Frozen design source of truth for this package:**
- Board: `../../piphone.kicad_pcb` SHA-256
  `69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`
- Schematic: `../../schematics/piphone.kicad_sch` hierarchy in `../../schematics/`
- Requirements: `../../requirements.md` Rev 1.5 (DIM-4 two R3 antenna cable-relief notches
  user-approved 2026-12-23)
- DRC (project run against `schematics/piphone.kicad_pcb` symlink with project rules and schematic
  parity): **0 errors / 0 unconnected**; **418 warnings** (413 board warnings: 15
  `silk_edge_clearance` + 199 `silk_over_copper` + 199 `silk_overlap`, plus 5
  `extra_footprint` parity warnings for board-only H4–H8). Evidence:
  `review/phase6-drc.json`.
- ERC (saved schematic hierarchy): **0 errors / 9 benign rail-alias warnings**
  (`multiple_net_names` GND/GND_S, +1V8/+1V8_S, +3V3/+3V3_S). Evidence: `review/phase6-erc.json`.

## Contents

| Folder/file | Description |
|---|---|
| `gerbers/` | 4 copper Gerbers (`*.gbr`), F/B **paste** Gerbers, F/B mask, F/B silkscreen, Edge_Cuts, PTH/NPTH Excellon drills, Gerber job file (ENIG, impedance-controlled; F_Paste has no M1/TP apertures) |
| `review/piphone-bom.csv` | **93 grouped BOM rows** (Reference, Value, Footprint, MPN, Manufacturer, DigiKey, LCSC, Datasheet, Quantity); excludes 56 bare test-point pads/DNP; includes J2 XT30, new U35/R99/R100/C160 and R51 moved to the 1 kΩ group; all rows have MPN/Manufacturer/Footprint/Datasheet; only J2 intentionally lacks DigiKey (LCSC `C30170175`, EXC-11) |
| `assembly/piphone-pos.csv` | **341 fitted-component front-side placement rows** (M1 excluded as manual/chassis-pocket installed; 56 test points and 5 board-only holes excluded) |
| `assembly/piphone-testpoint-map.csv` / `.png` | **56** bring-up test-point net/coordinate/pad map (TP1–TP56, including new TP55/TP56 CM5 CC diagnostics) |
| `assembly/fabrication-notes.md`, `piphone-fabrication-drawing.pdf/.png` | Fabrication drawing/notes: stackup, ENIG, paste/stencil, mask openings, PLT-4 lead trim, impedance target/limitation, cutout/notches |
| `assembly/assembly-notes.md` | Assembly order, critical component handling (accurate U2/U35 CC role + Q12/Q13 host-gating via `HOST_GATE_DRV`/R51 1 kΩ including Q14 OTG_ID and source-after-host firmware limit, TPS55288, U18 mask/pour keepout), inspection, H1/H2/H3/H9 latches, installed-device scope |
| `assembly/stusb4500-nvm-provisioning.md` | **Mandatory controlled STUSB4500 NVM provisioning procedure/fixture and release gate** (5 V-only fixture; 5 V/3 A + 9 V/3 A; PDO3 disabled) |
| `assembly/power-firmware-requirements.md` | Required boot/firmware sequencing and battery/thermal power-governor limits (Phase 7 implementation, not in PCB package) |
| `assembly/m1-retainer-specification.md` | M1 VC1027B200N ENIG/no-paste/manual-install treatment and required case pocket/retainer specification; corrected installed arithmetic (nominal 2.90 mm above PCB / 4.50 mm from PCB bottom; independent worst-case envelope ≤5.30 mm; case bridge above motor not carrier stack); external retainer user acceptance remains open |
| `assembly/antenna-and-case-installation.md` | Separate-case interface handoff for revised antenna selection/layout (3× TE L000848-09 MHF4L ANT0–2 vertical columns x38–58/60–80/82–102,y87–177 top feeds; 1× Abracon AANI-FB-0179-4 5G/4G+GNSS L1 combo top row x0–119,y21–40; 1× Siretta Echo 36B LoRa x0–110,y59.9–80.9), antennas may lie over battery cutout, all five MNT-1 mounting holes clear (≥5 mm; min 6.0 mm at H8/ANT2), 0.1 mm film/air-gap provision, cable reach worst ~115 mm/≥34.9 mm margin, GNSS installed-RF limitation/order-time stock/plug confirmation, height analysis; residual J7 locating-hole overlap documented |
| `review/piphone-netlist.net` | KiCad schematic netlist |
| `review/piphone-ipc-d356.net` | IPC-D-356 board netlist |
| `review/piphone-copper-layers.pdf` | All four copper layers + Edge.Cuts |
| `review/phase6-drc.json`, `phase6-erc.json` | Final saved-design checks |
| `2d/piphone-front.svg`, `piphone-back.svg` | Front/back 2D plots with 56 test points + notches |
| `3d/piphone.step` | KiCad STEP model (available vendor/simple 3D models; missing-model gap documented — not a complete mechanical assembly model) |
| `cad/piphone-ipc2581.xml`, `piphone-odb.zip` | IPC-2581 XML and ODB++ archive. IPC-2581 lists bare test points and board-only mounting holes with `populate=false` DOCUMENT items; assembly users should filter `populate=false`. ODB++ has no populate flag and lists all 403 refs (TP1–TP56/H4–H8 included) — ODB assembly consumers must use `piphone-pos.csv` or filter bare pads/holes. Revision metadata on board/schematics is 0.20. |
| `renders/` | Production front/back (side-actuated switches facing right edge), installed-device front/back (new antenna layout, cellular cables through top notch), flat-antennas-beside-board (cable origins at modem/RAK device connectors) engineering renders (2026-12-24) |
| `SOURCE_SHA256.txt` | SHA-256 hashes of all design-source files (requirements, board, schematic hierarchy, project, symbol/footprint libraries, library tables) |
| `MANIFEST.sha256` | SHA-256 hashes covering all package artifacts, SOURCE_SHA256, and the project docs/evidence/images/design sources; verify with `sha256sum -c exports/phase6/MANIFEST.sha256` from the repository root |

## Scope and release limits

Manufacturing scope includes every component soldered/attached to the carrier PCB (including the
XT30 battery connector J2, all sockets/connectors/passives, the new CC-role switch U35/R99/R100/
C160, and all carrier ICs) but **excludes** installation of the battery, SIM8260G-M2 5G modem,
RAK19713 LoRa card, CM5, SIM, microSD, M.2 SSD, display, and antennas; those are installed-device
items documented in the installed renders and `../../docs/phase6-manufacturing-review.md` and
`assembly/assembly-notes.md`. The M1 haptic motor is a manual/chassis-pocket installed part (not
reflowed/soldered) per `assembly/m1-retainer-specification.md`. Antennas are off-board flexible
assemblies mounted in the non-conductive case recess beneath the PCB (negative Z datum, not a
carrier-height item; ≥0.1 mm film/air gap required); the PCB is not altered for antenna thickness.
Antennas may lie over the battery cutout region and all five MNT-1 mounting screw holes are clear
(min 6.0 mm at H8/ANT2); residual LoRa overlap with two J7 NPTH socket locating-peg holes is
documented. SW1–SW4 are right-angle side-actuated switches rotated -90° (270°) so their actuators
face the right board edge for the separate case side buttons. **PiPhone case design and
fabrication are a separate function/project**; this package provides interface handoff only.

**No parts ordered and no fabrication submitted.** Full 93-row live distributor stock/price/
lifecycle revalidation, selected battery pack safety/certification evidence, SIM8260G-M2 exact
hardware revision/B05 written confirmation, RAK exact stock and final connector population/
revision, Siretta public stock/low-profile-plug written confirmation, Abracon AANI-FB-0179-4
stock/plug-height/feed-exit confirmation, installed GNSS/RF performance, fabricator controlled-
impedance field-solver confirmation, M6 length-skew/signal-integrity validation, all RF bench
tests, and all Phase 7 hardware testing are **unavailable evidence** and are not passes; see
`../../docs/phase6-sourcing.md`, `../../docs/phase6-mechanical-fit-audit.md`,
`../../docs/phase6-manufacturing-review.md`, and the assembly notes. The manufacturing package is
subject to user release approval and the mandatory SEL-4 order-time recheck. The fresh
independent read-only audit of the 2026-12-24 corrected snapshot returned ACCEPTED for
design/package readiness (no Critical/Major findings; minor doc/evidence clarifications applied).
G6 still requires explicit user release approval; audit status is recorded in
`../../docs/phase6-manufacturing-review.md` §9–§10.
