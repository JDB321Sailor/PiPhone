# PiPhone carrier PCB — fabrication notes and release drawing (Phase 6, Rev 0.20)

**Board:** `piphone.kicad_pcb` · **Design source hash (saved board):**
`69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`
**Requirements baseline:** `requirements.md` Rev 1.5 (user-approved 2026-12-23 DIM-4 exception for
the two R3 antenna cable-relief edge notches). **Status:** fabrication-ready design package subject
to user release approval and the SEL-4 order-time BOM/stock recheck; no fabrication or ordering has
been submitted.

**Scope boundary (2026-12-24):** this package is the **carrier PCB** fabrication/assembly package;
PiPhone **case design and fabrication are a separate function/project** and are not part of the
carrier fabrication package. Antennas are off-board parts mounted in that separate case recess
(interface layout in `antenna-and-case-installation.md`); PCB copper/outline is unchanged for
antenna thickness.

## 1. Board construction

| Item | Specification |
|---|---|
| Outline | **118.0 × 189.0 mm** maximum; single right-open battery cutout x 18.0..118.0, y 102.0..171.0; two approved R3.0 mm edge notches: top at x 74..80, y 0..3 (center 77.0, 0.0) and left at x 0..3, y 66.5..72.5 (center 0.0, 69.5) |
| Board thickness | **1.60 mm ±10%** finished |
| Layer count | **4 copper layers** (F.Cu / In1.Cu / In2.Cu / B.Cu), all 35 µm (1 oz) base copper |
| Dielectric stack (from saved board stackup) | 0.20 mm prepreg (εr 4.5, tan δ 0.02) / 1.04 mm FR4 core (εr 4.5, tan δ 0.02) / 0.20 mm prepreg — overall 1.60 mm; **fabricator to confirm equivalent 4-layer 1.6 mm stack and controlled-impedance build** |
| Surface finish | **ENIG** (electroless nickel immersion gold), both sides; required for the gold-plated spring-contact pads of M1 (`Vybronics VC1027B200N`) and compatible with all fine-pitch SMT parts |
| Solder mask | Green liquid photoimageable, both sides, LPI; **no solder-mask opening under the U18 BMP581 body except the deliberate central 1.16 × 1.16 mm mask opening** (local ±0.58 mm around U18, leaving 20 µm clearance to the surrounding U18 pad edges per Bosch BMP581 §8.2) |
| Silkscreen | White legend both sides; assembly references on F.SilkS; silkscreen clipping warnings are cosmetic and do not alter copper/mask |
| Via / drill | Standard through vias 0.45 mm pad / 0.20 mm drill unless otherwise shown; NPTH mounting holes 3.2 mm at H4–H8; through-hole connector lead holes as shown in drill files |
| Minimum rules | 0.09 mm minimum copper clearance/track in project rules; 0.20 mm board-edge copper clearance; 0.07 mm hole-to-copper, 0.25 mm hole-to-hole |
| Fiducials | None required for prototype/assembly house optical alignment at the quote tier used; add if the selected assembler requires them |
| Electrical test | Bare-board continuity/isolation test per netlist accepted; do not modify the two R3 notches or battery cutout |

## 2. Gerber / drill / paste set

The package `exports/phase6/gerbers/` contains:

- `piphone-F_Cu.gbr`, `piphone-In1_Cu.gbr`, `piphone-In2_Cu.gbr`, `piphone-B_Cu.gbr`
- `piphone-F_Mask.gbr`, `piphone-B_Mask.gbr`
- **`piphone-F_Paste.gbr`, `piphone-B_Paste.gbr`** (paste/stencil layers; B-side paste is
  intentionally empty because all SMT parts are top-side; M1 spring-contact pads and all TP pads
  have **no paste apertures**)
- `piphone-F_Silkscreen.gbr`, `piphone-B_Silkscreen.gbr`
- `piphone-Edge_Cuts.gbr`
- `piphone-PTH.drl`, `piphone-NPTH.drl`
- `piphone-job.gbrjob` with finish set to ENIG and impedance-controlled stackup metadata

## 3. Controlled impedance and high-speed routing note

The saved board has `impedance_controlled=true` and the 4-layer stackup above. Target
single-ended/differential impedances for the selected interfaces (to be confirmed by the
fabricator's field solver before production):

| Interface / nets | Target | Notes |
|---|---:|---|
| USB 2.0 HS differential pairs (`USB_DP/DN`, `CM5_USB2`, modem/RAK USB) | 90 Ω differential | USB 2.0 data rates; ESD and series/mux placements close to connectors |
| PCIe x1 lane (`PCIE_TX_P/N`, `PCIE_RX_P/N`, `PCIE_CLK_P/N`) | 85 Ω differential | M.2 Key M lane 0 to J5; clock is a 100 MHz differential reference |
| MIPI DSI (`DISPLAY_D0..D3_P/N`, `DISPLAY_CLK_P/N`) | 100 Ω differential | 22-pin display FFC J10; D-PHY lane pair routing |
| M.2/modem SuperSpeed and modem/differential signals | 90 Ω differential | Reference plane continuity across layer transitions |

**Known release limitation (not a pass):** the fabricator's field-solver confirmation is not
included in this package because no fabrication quote/stackup engineering response has been
requested yet (no ordering without user approval). The saved-board routing has measured intra-pair
length differences documented in `../../docs/phase6-manufacturing-review.md` §7 (notably
`PCIE_CLK_N/P`, `CM5_USB3_RX_N/P`, and branch-containing USB/SD nets); matching/tuning and
signal-integrity validation are carried as a pre-production/Phase 7 release action. Do not infer
characteristic impedance from geometry alone.

## 4. Mechanical / fabrication callouts

1. **Battery cutout and edge notches:** route the single right-open cutout and both R3 notches
   exactly; no additional cutouts or slots. The notches contain zero copper/vias/pads on the
   outgoing saved board.
2. **Through-hole leads / PLT-4:** trim all bottom-side through-hole leads (J2 XT30 pins, J1 USB-C
   shield/slot tails, H1/H2 plated latch posts, and any other plated through-hole lead; H3/H9 are NPTH locating/latch hardware with no plated pads) to **≤1.00 mm maximum**
   beyond the carrier PCB bottom face; where the assembly house can trim flush/flush ≤0.5 mm, do so.
   Document the trim operation in the assembly traveler.
3. **M1 haptics:** keep the three M1 contact pads free of solder paste, solder and flux residue;
   ENIG gold is the contact finish. M1 is **not** a reflowed SMT part. Install manually per
   `assembly-notes.md` and `m1-retainer-specification.md`.
4. **U18 BMP581:** no copper pour or via under the 2.0 × 2.0 mm package body; only the 10 pad
   landings and radial fan-out tracks remain (full-body all-layer pour keepout x 51.78..53.82,
   y 1.98..4.02). The central 1.16 × 1.16 mm solder-mask opening under the body must remain open;
   the remainder of the body is solder-masked. Keep the sensor vent path open to ambient air in
   the enclosure (Phase 7 enclosure vent check remains required).
5. **Test points:** 56 top-side exposed pads (TP1–TP56) are bare PCB features, no BOM/POS items.
6. **Mounting holes:** H4–H8 are NPTH 3.2 mm; do not plate. H8 is above the battery cutout between
   cutout midpoint and the right edge per MNT-1.
7. **Battery connector mating envelope:** J2 AMASS `XT30PW-M20.G.Y` (8.15 mm high) mates the factory AMASS XT30U-F plug on the BatterySpace pack (12.4 × 10.2 × 5.6 mm high; mated pair length 20.1 ±0.5 mm); route the 18 AWG leads in the left cutout corridor x 18..38 and do not allow them to press the battery body; exact physical fit/bend remains Phase 7.
8. **Board marking:** add the explicit “PiPhone Rev 0.20” marking on the fab/silkscreen layer (the
   board has revision metadata in its title block/job file but no separate gr_text board-name
   marking); add optional lot/date code in an open area away from exposed pads/contacts and
   coordinate exact legend placement with the selected fabricator.
9. **Side switches:** SW1–SW4 `TL3340AF160QG` are right-angle side-actuated parts rotated -90°
   (270°) with actuators facing the right board edge (+X; actuator face x≈117.7 inside edge x118);
   verify orientation at assembly. Case side-button interface belongs to the separate case project.

## 5. Assembly / package handoff

- **BOM:** `review/piphone-bom.csv` (93 grouped rows; 342 schematic components including M1 and the
  four new CC-role parts, plus bare TPs excluded; see BOM notes below).
- **Placement:** `assembly/piphone-pos.csv` (341 fitted front-side placements; M1 excluded from
  automatic placement because it is manual/chassis-pocket installed; TPs and board-only mounting
  holes excluded).
- **Paste/stencil:** top-side paste Gerber generated from the saved board; M1/TP pads have no paste
  apertures. Stencil thickness per assembler (recommend 0.10–0.12 mm laser-cut stainless for 0402
  and fine-pitch QFN/M.2/CM5 connectors); confirm with the assembly house.
- **Assembly notes, NVM provisioning, power/firmware sequencing, M1 retainer and antenna
  installation:** see the sibling files in this folder. The controlling safety gate is: **do not
  connect a >5 V-capable USB-C source until the STUSB4500 NVM has been programmed and verified**
  (`stusb4500-nvm-provisioning.md`).
- **Ordering:** no parts ordered and no fabrication submitted; user release approval is required
  after the SEL-4 full-BOM distributor stock/MPN/package recheck (see
  `../../docs/phase6-sourcing.md`).

## 6. Document control

- Requirements/baseline: `requirements.md` Rev 1.5; design record Rev 0.20 (`changelog.md`).
- Final board source hash must be re-verified against `SOURCE_SHA256.txt` and `MANIFEST.sha256`
  after any change; do not fabricate from an older snapshot.
- 3D STEP model (`3d/piphone.step`) contains the vendor/simple 3D models available in the project
  library; missing/broken vendor 3D-model gap is documented and STEP is not a complete mechanical
  assembly model.
