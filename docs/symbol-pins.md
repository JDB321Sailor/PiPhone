# PiPhone — Custom Symbol/Footprint Pin-Map Acceptance Records

Status: **Rev 0.20 — Phase 1 acceptance retained; Phase 2 POWER-sheet symbol additions/type edits accepted; Phase 3 remaining-sheet symbol use/type edit and new standard-part evidence accepted; Phase 4 review/export/freeze accepted at Rev 0.17; Phase 5 PCB creation added versioned footprint compatibility copies and the second mini-PCIe mechanical latch H9; Phase 6 added/verified U35 ADG1436YRUZ, modified M1 and BMP581 footprints, 56 standard test-point pads and R51 value; G1–G4 satisfied, G5 satisfied; G6 pending independent re-audit; 2026-12-23.**
Per the Copperpour `kicad-library` skill's physical pin-map acceptance contract, this file records
the acceptance evidence for every custom or package-sensitive part intended for the schematic.
All commentary lives here (markdown), never in design files (spec §5/§6, `requirements.md` SEL-2/SEL-5).

Evidence standard: package drawing view and orientation stated per part; pin numbers read from the
manufacturer datasheet package drawing and checked against the pin-function table/electrical
requirements; symbols and footprints read back with Copperpour `get_symbol_info` /
`get_footprint_info`; custom footprint geometry additionally plotted from the saved footprint
readback and compared with the vendor land pattern. Project symbols are in `schematics/piphone.kicad_sym`;
project footprints are in `schematics/piphone.pretty`. Standard KiCad symbols/footprints are referenced by
their library IDs and were read back from `/usr/share/kicad/symbols` and `/usr/share/kicad/footprints`.

---

## 1. Compute Module 5 interfaces

### 1.1 CM5 module interface — `CM5_Connector_A`, `CM5_Connector_B`

- Reference: Raspberry Pi Compute Module 5 datasheet Release 5 (2026-12-17), §4.2, Appendix B pin
  table; official `CM5IO` reference design/PCB files (used for the connector land geometry).
- Connector MPN: Amphenol **10164227-1004A1RLF**, BergStak 0.4 mm, 100-position receptacle,
  4.0 mm stack (DigiKey 6,232 stock, active).
- Drawing/datasheet view: top view of the 100-pin receptacle land pattern; contacts numbered 1–100
  in two rows, pitch 0.40 mm, row centres at ±1.54 mm, pad size **0.20 × 0.70 mm**, outer row span
  3.78 mm, overall pad-array span 19.60 mm, pin 1/2 at the +X end with odd pins on the −Y row.
- Footprint: `piphone:CONN-SMD_100P-10164227-1004A1RLF`; readback: **100 SMD pads**, pad 1
  `(9.8, −1.54)`, pad 2 `(9.8, +1.54)`, pad 99 `(−9.8, −1.54)`, pad 100 `(−9.8, +1.54)`, each
  `0.20 × 0.70 mm`; pin-1 silkscreen marker at the +X/−Y corner; F.Fab body envelope 19.8 × 3.78 mm.
- Symbol A: `piphone:CM5_Connector_A`, pins 1–100 = CM5 physical pins 1–100 (including
  `PWR_Button` 92, `nRPIBOOT` 93, `CC1` 94, `CC2` 96, `CAM_GPIO0` 97, `CAM_GPIO1` 100,
  `SD_PWR_ON` 75, `SCL0` 80, `SDA0` 82, `CM5_3.3V` 84/86, `CM5_1.8V` 88/90). Cross-checked
  against the CM5IO netlist mapping.
- Symbol B: `piphone:CM5_Connector_B`, pins 1–100 = CM5 physical pins 101–200 (including
  `USB_OTG_ID` 101 → symbol 1, `PCIe_CLK_nREQ` 102 → 2, `PCIE_nWAKE` 104 → 4,
  `PCIE_PWR_EN` 106 → 6, `PCIe_nRST` 109 → 9, `VBUS_EN` 111 → 11, PCIe RX 116/118 → 16/18,
  PCIe TX 122/124 → 22/24, MIPI0 115–141 → 15–41 odd/pairs, USB3-0 128–142 → 28–42,
  USB3-1 157–171 → 57–71, USB 2.0 103/105 → 3/5).
- Readback: 100/100 symbol pins match footprint pad set; no comma/space pin numbers; no warnings.
  **Accepted.**

---

## 2. Module sockets and latches (ATTEND)

### 2.1 Mini-PCIe socket — `ATTEND_119A-40A00-R02`

- Reference: ATTEND 119A-40A00-R02 drawing Rev 5.1, “Recommend Layout (Top View)” p.2, and
  PCI Express Mini Card Electromechanical Specification Rev 1.2, Figure 2-13 Detail D (Pin 1 lower
  row, Pin 2 upper row).
- MPN: ATTEND **119A-40A00-R02**, mini-PCIe 52-pin, H4.0, 0.8 mm pitch; DigiKey
  `4827-119A-40A00-R02CT-ND`, 1,058 stock (Phase 0).
- Land pattern (top view): 52 signal pads, **0.60 × 2.00 mm**, pitch 0.80 mm per row, row centres
  **±4.10 mm**, rows staggered 0.40 mm, key gap 4.00 mm between positions 15/16 and 17/18; pin 1
  lower row at x = −11.8 mm, pin 2 upper row at x = −11.4 mm; hold-down pads **2.30 × 3.20 mm** at
  x = ±14.65 mm, y = +3.50 mm; NPTH **φ1.60 mm** at (−12.5, 0) and **φ1.10 mm** at (+12.5, 0).
- Footprint: `piphone:ATTEND_119A-40A00-R02_mPCIe_H4.0`; readback: 52 numbered pads 1–52 with
  correct odd/even row split, 2 `MP` pads, 2 NPTH; pad width corrected from 0.70 to **0.60 mm**
  during Phase 1; F.Fab/courtyard retained; plotted geometry verified against drawing.
- Symbol: `piphone:ATTEND_119A-40A00-R02`, pins `P1`–`P52` (passive) + `MP`; readback pin set
  matches footprint pads plus MP. **Accepted.**

### 2.2 Mini-PCIe latch — `ATTEND_119A-LATCH-40`

- Reference: ATTEND 119A-LATCH-40 drawing Rev 1.0 B3, recommended layout; two latch positions at
  24.20 mm pitch about the card centreline; each latch uses **φ0.70 mm** and **φ1.35 mm** holes
  separated 3.00 mm horizontally and 2.05 mm vertically.
- MPN: ATTEND **119A-LATCH-40**, H4.0; DigiKey `4827-119A-LATCH-40CT-ND`, 3,028 stock.
- Footprint: `piphone:ATTEND_119A-LATCH-40_mPCIe_Latch_H4.0`, NPTH only: φ0.70 at `(0,0)`,
  φ1.35 at `(3.00, 2.05)`; readback verified. Symbol: mechanical **0-pin** symbol
  `piphone:ATTEND_119A-LATCH-40` (MP pin removed during Phase 1 so it does not inject a phantom
  electrical pin). Drawing maximum latch/envelope height 7.00 mm above PCB (stack 1.6 + 7.0 =
  **8.60 mm**, still ≤10 mm); two latches are required per socket. **Accepted.**

### 2.3 M.2 Key B socket — `ATTEND_123A-30B00`

- Reference: ATTEND 123A-30B00 drawing, recommended layout (top view), Key B; 67 contacts
  (positions 1–11, 20–75; key removes 12–19).
- MPN: ATTEND **123A-30B00**, M.2 Key B, H3.0, 0.5 mm pitch; DigiKey `4827-123A-30B00TR-ND`,
  1,300 stock.
- Land pattern: 67 signal pads **0.30 × 1.55 mm**, pitch 0.50 mm, row centres **±3.775 mm**,
  pin 1 at (−9.25, −3.775), pin 2 at (−9.00, +3.775), signal span ±9.25 mm; hold-down pads
  **1.20 × 2.75 mm** at x = ±10.35 mm, y = −3.00 mm; NPTH **φ1.10 mm** at (−10, +1.5) and
  **φ1.60 mm** at (+10, +1.5).
- Footprint: `piphone:ATTEND_123A-30B00_M2_B_H3.0`; readback: 67 pads 1–11 and 20–75, 2 `MP`
  pads, 2 NPTH; plotted geometry matches drawing (key span dims 2.50 top / 2.00 bottom; 13.50
  right group). Symbol `piphone:ATTEND_123A-30B00`: pins `P1`–`P11`, `P20`–`P75`, `MP`;
  readback matches. **Accepted.**

### 2.4 M.2 Key M socket — `ATTEND_123A-30M00`

- Reference: ATTEND 123A-30M00 drawing Rev 1.3, recommended layout (top view), Key M; 67 contacts
  (positions 1–58, 67–75; key removes 59–66).
- MPN: ATTEND **123A-30M00**, M.2 Key M, H3.0, 0.5 mm pitch; DigiKey `4827-123A-30M00TR-ND`,
  790 stock.
- Land pattern: same 0.30 × 1.55 pads, ±3.775 rows, ±9.25 signal span, ±10.35/−3.00 hold-down and
  asymmetric φ1.10/φ1.60 NPTH as Key B; pin 1 `(−9.25, −3.775)`, pin 2 `(−9.00, +3.775)`,
  pin 58 at x=+5.00 lower row, pin 67 at x=+7.25 upper row, pin 75 at `(9.25, −3.775)`.
- Footprint: `piphone:ATTEND_123A-30M00_M2_M_H3.0`; readback 67 numbered pads 1–58 and 67–75,
  2 `MP`, 2 NPTH; plotted geometry matches drawing (5.50/10.50 group spans). Symbol
  `piphone:ATTEND_123A-30M00`: pins `P1`–`P58`, `P67`–`P75`, `MP`; readback matches.
  **Accepted.**

### 2.5 M.2 latch/standoff — `ATTEND_123A-30L1`

- Reference: ATTEND 123A-XXL1_B_3.1 drawing, “Recommended Layout (Top View)” for M.2 Latch
  30/40/58; 123A-30L1 = H3.0 class, dims: hole spacing **17.00 mm**, pad centres/widths:
  centre pad **3.60 × 2.30 mm** at `(0, −2.15)`, side pads **2.20 × 2.20 mm** at x = ±10.40 mm,
  y = +1.23 mm, **φ1.10 mm** plated holes at x = ±8.50 mm, y = 0, inner side-pad span 18.60 mm,
  overall vertical 5.63 mm, side-pad top offset 0.13 mm.
- MPN: ATTEND **123A-30L1**; DigiKey `4827-123A-30L1CT-ND`, 860 stock (active).
- Footprint: `piphone:ATTEND_123A-30L1_M2_Latch_H3.0`; readback: two TH pads numbered `MP`
  (φ1.10 drill, φ1.70 copper) at ±8.50 mm; three SMD pads numbered `MP` (2.20×2.20 at ±10.40,
  +1.23; 3.60×2.30 at 0, −2.15). Symbol `piphone:ATTEND_123A-30L1`: single `MP` pin; pin set
  matches. Height per drawing H-class 3.0; published Dim.H 5.7 mm (stack 1.6 + 5.7 = **7.30 mm**
  ≤10 mm). Two latches required (Key B modem + Key M SSD). **Accepted.**

---

## 3. Connectors, audio and user-interface parts

### 3.1 USB-C receptacle — `USB_C_GCT_USB4105`

- Reference: GCT USB4105 drawing / USB4105-GF-A-120 datasheet; top mount horizontal 16P USB 2.0
  USB-C receptacle, height ~3.31 mm; DigiKey 81,575 stock, active.
- Symbol `piphone:USB_C_GCT_USB4105`: A1 GND, A4/A9/B4/B9 VBUS, A5 CC1, B5 CC2,
  A6/B6 D+, A7/B7 D−, A8 SBU1, B8 SBU2, A12/B1/B12 GND, SH shield.
- Footprint: standard `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`;
  readback pads A1/A4/A5/A6/A7/A8/A9/A12/B1/B4/B5/B6/B7/B8/B9/B12/SH match symbol pins exactly;
  orientation/contact side checked against GCT drawing. **Accepted.**

### 3.2 microSD socket — `Hirose_DM3AT-SF-PEJM5`

- Reference: Hirose DM3AT-SF-PEJM5 drawing; microSD push-push connector with card detect, height
  **1.68 mm**; DigiKey 56,292 stock, active.
- Symbol `piphone:Hirose_DM3AT-SF-PEJM5`: 1 DAT2, 2 DAT3/CD, 3 CMD, 4 VDD, 5 CLK, 6 VSS,
  7 DAT0, 8 DAT1, 9 DET_B, 10 DET_A, SH SHIELD (11 pins).
- Footprint: standard `Connector_Card:microSD_HC_Hirose_DM3AT-SF-PEJM5`; readback pad numbers
  1–10 and SH match symbol pins; standard land pattern has no missing/extra numbered pads.
  **Accepted.**

### 3.3 Nano-SIM socket — `JAE_SF72S006VBDR2500`

- Reference: JAE SF72S006VBDR2500 drawing, nano-SIM push-push with detect, height **1.25 mm**;
  DigiKey 8,169 stock, active.
- Symbol `piphone:JAE_SF72S006VBDR2500`: C1 VCC, C2 RST, C3 CLK, C5 GND, C6 VPP/SWP, C7 I/O,
  CSW, DSW, SH (9 pins; standard ISO SIM contacts; C4/C8 absent on nano-SIM).
- Footprint: standard `Connector_JAE:JAE_SIM_Card_SF72S006`; readback pad numbers C1, C2, C3,
  C5, C6, C7, CSW, DSW, SH match symbol pins; orientation verified against JAE drawing.
  **Accepted.**

### 3.4 Display FFC connector — `Hirose_FH12-22S-0.5SH_55`

- Reference: Hirose FH12-22S-0.5SH(55) drawing; 22-position, 0.5 mm pitch, bottom-contact
  right-angle ZIF, height **2.0 mm**; DigiKey 17,612 stock, active.
- Symbol `piphone:Hirose_FH12-22S-0.5SH_55`: pins `P1`–`P22` + `MP`; footprint standard
  `Connector_FFC-FPC:Hirose_FH12-22S-0.5SH_1x22-1MP_P0.50mm_Horizontal`; readback pads 1–22 +
  MP match; contact orientation is bottom-contact (host contacts face down) and pin-1 side is
  marked. **Accepted.**

### 3.5 Display GPIO power header — `Harwin_M20-8890345`

- Reference: Harwin M20-8890345 drawing, recommended PCB layout: 3 pads **1.02 × 3.17 mm** on
  **2.54 mm** pitch; right-angle 3-position SMT header, height **2.5 mm**; DigiKey 4,003 stock,
  active.
- Footprint: `piphone:Harwin_M20-8890345_1x03_P2.54mm_Horizontal`; readback pads 1/2/3 at
  x = −2.54/0/+2.54 mm, y = 0, each 1.02×3.17 mm; matches drawing. Symbol
  `piphone:Harwin_M20-8890345`: pins 1–3; passive; readback matches. Center pin remains
  present-but-NC per DSP-4/DSP-5/EXC-7. **Accepted.**

### 3.6 Battery connector — `XT30PW-M20.G.Y`

- Reference: AMASS XT30PW-M20 product specification 2023V1, PCB layout and product dimensions
  (right-angle 2-pin PCB male, 5.0 mm pitch, **8.15 mm height**, 20 A max, 600 V DC; mates the
  selected factory pack's XT30U-F plug).
- Footprint: `piphone:AMASS_XT30PW-M20.G.Y_exact`; readback: pad 1 (`+`) TH at
  `(+2.5, +2.5)` with φ1.80 drill / φ2.50 copper; pad 2 (`−`) TH at `(−2.5, +2.5)`; NPTH
  φ1.10 at `(±5.5, −2.5)`; geometry matches drawing PCB layout (11.00 mm NPTH pitch, 5.00 mm
  contact pitch, 5.00 mm row offset). Drawing top-view `+` marking maps to pad 1 after the
  90° orientation mapping to the PCB-layout view. Symbol `piphone:XT30PW-M20.G.Y`: pins 1 `+`,
  2 `−`, passive; readback matches. **Accepted.**

### 3.7 TRRS jack — `Tensility_54-00177`

- Reference: Tensility 54-00177 drawing, P.C.B Layout top view: six pads **1.5 × 2.0 mm** (top
  row 2,4,5; bottom row 1,3,6), NPTH **φ1.5 mm** at x = ±3.50 mm, row centres ±3.50 mm, 2.5 mm
  and 7.0 mm hole dimensions; body length 14 mm, main body width 6.3 mm, height **4.5 mm**.
- Footprint: `piphone:AUDIO-SMD_Tensility_54-00177_exact`; readback pads 1 (−3.9,+3.5),
  2 (−3.9,−3.5), 3 (−0.5,+3.5), 4 (+3.3,−3.5), 5 (+5.5,−3.5), 6 (+5.0,+3.5), each
  1.5×2.0 mm; NPTH φ1.5 at (±3.5,0); F.Fab main body 12×6.3 mm plus front barrel 2×5.0 mm;
  courtyard −8.25…+6.50 × ±4.75 mm. Symbol `piphone:Tensility_54-00177`: 1 SLEEVE,
  2 RING2, 3 RING1, 4 TIP, 5 TIP_SW, 6 RING1_SW; matches drawing. **Accepted.**

### 3.8 MEMS microphone — `CMM-2718AB-38308-TR`

- Reference: Same Sky CMM-2718AB-38308-TR datasheet 09/11/2024, p.2 mechanical drawing and
  “Recommended PCB Layout Top View”: body 1.85×2.75×0.95 mm; pads 1–3 **0.30×0.55 mm** at
  x = +0.59/0/−0.59 mm and y = ring centre +1.415 mm (dimension chain 0.50 to package centre
  line, 0.64 to pad top, 0.55 pad height); terminal 1 output (right), 2 GND, 3 VDD, 4 GND;
  pad 4 is an annular GND ring **φ0.90 inner / φ1.40 outer**, split into four arcs by 0.16 mm
  gaps; acoustic port φ0.25 mm.
- Footprint: `piphone:MIC-SMD_CMM-2718AB-38308-TR_exact`; readback: NPTH φ0.50 at `(0,0)`
  (sound port, within inner ring); pads 1/2/3 at `x = +0.59/0/−0.59`, `y = +1.415`, size
  0.30×0.55; pad 4 custom at `(0,−0.575)` with four 0.25-side stroked arcs of radius 0.575
  centred on `(0,0)` giving outer φ1.40 / inner φ0.90 with four 0.16 mm gaps; F.Fab body
  rect `x −0.925…+0.925`, `y −0.875…+1.875` (package centre at y=+0.50); courtyard
  `±1.175, −1.125…+2.125`. Readback after correction confirmed; symbol
  `piphone:CMM-2718AB-38308-TR`: 1 OUTPUT, 2 GND, 3 VDD, 4 GND; pin set matches.
  **Accepted.**

### 3.9 Earpiece receiver — `PUI_AR01232MS-SC12-WP-2-R`

- Reference: PUI Audio AR01232MS-SC12-WP-2-R drawing: 12×6 mm body; contact-point pattern pads
  **1.5 × 2.0 mm** separated 10.80 mm centre-to-centre, 1.3 mm from speaker centre to top edge
  → pad centre y = +2.3 mm; working height **2.25 ± 0.3 mm**, free height **2.95 ± 0.3 mm**;
  spring contacts. No polarity mark is shown on the contact pattern; pad 1 is assigned to the
  left contact (`−5.4 mm`) and pad 2 to the right (`+5.4 mm`) for consistent acoustic phase.
- Footprint: `piphone:SPK-SMD_AR01232MS-SC12-WP-2-R_exact`; readback pads 1 (−5.4,+2.3) and
  2 (+5.4,+2.3), each 1.5×2.0 mm; F.Fab body rect 12×6 mm centered at origin; courtyard
  x ±6.25 mm, y −3.25…+3.55 mm. Symbol `piphone:PUI_AR01232MS-SC12-WP-2-R`: 1 `+`, 2 `−`,
  passive. **Accepted.**

### 3.10 Speaker — `CMS-150803-088S-X8`

- Reference: Same Sky CMS-150803-088S-X8 datasheet 09/11/2024, p.2 mechanical drawing and
  recommended PCB layout top view: body **15 × 8 × 3.0 ± 0.3 mm**; two pads **2.0 × 2.0 mm** at
  x = +3.09 mm from vertical centreline, y = ±6.95 mm from horizontal centreline.
- Footprint: `piphone:SPK-SMD_CMS-150803-088S-X8`; readback pads 1 `(3.09, −6.95)` (top) and
  2 `(3.09, +6.95)` (bottom), 2×2 mm; F.Fab body 8×15 mm centered at origin; courtyard
  x ±4.35, y ±8.20 mm; pin-1 marker near pad 1. Symbol `piphone:CMS-150803-088S-X8`: pins 1/2
  passive. Footprint previously had body/pad-origin mismatch; corrected and re-readback.
  **Accepted.**

### 3.11 Side tact switch — `E-Switch_TL3340AF160QG`

- Reference: E-Switch TL3340 datasheet P021301 rev B, P.C. mounting drawing: three signal pads
  at x = −1.225/0/+1.225 mm, y = −0.90 mm, widths 0.75/0.60/0.75 mm, length 1.80 mm; two
  mechanical pads x = ±1.85 mm, y = +1.05 mm, 1.30×0.90 mm; NPTH φ0.90 mm at (±2.125, 0);
  actuator length 3.40 mm, body height 3.3 mm; SPST-NO (3 schematic terminals, pins 1/2/3).
  Right-angle side-actuated package: local -Y end is the actuator/plunger end; board placement
  rotation -90° (270°) maps it to +X/right board edge (Phase 6 correction 2026-12-24, previously
  rot90 pointed inward).
  DigiKey 141,508 stock, active.
- Footprint: `piphone:E-Switch_TL3340AF160QG`; readback: pads 1/2/3 and two `MP` pads and two
  NPTH match drawing; plotted geometry matches. Symbol `piphone:E-Switch_TL3340AF160QG`: pins
  1/2/3 passive. **Accepted.**

---

## 4. Power, mixed-signal and logic ICs

### 4.1 USB-PD sink — `STUSB4500QTR`

- Reference: STMicroelectronics STUSB4500 datasheet, QFN-24 EP (4×4 mm, 0.5 mm pitch, exposed
  pad 2.55–2.80 mm) and pin table; DigiKey 36,042 stock, active. Replaces HUSB238 under
  SEL-1(a) because HUSB238 was not stocked at DigiKey as a production IC (evaluation only).
- Symbol `piphone:STUSB4500QTR`: 1 CC1DB, 2 CC1, 3 NC, 4 CC2, 5 CC2DB, 6 RESET, 7 SCL, 8 SDA,
  9 DISCH, 10 GND, 11 ATTACH, 12 ADDR0, 13 ADDR1, 14 POWER_OK3, 15 GPIO, 16 VBUS_EN_SNK,
  17 A_B_SIDE, 18 VBUS_VS_DISCH, 19 ALERT, 20 POWER_OK2, 21 VREG_1V2, 22 VSYS,
  23 VREG_2V7, 24 VDD, 25 EP GND.
- Footprint: standard `Package_DFN_QFN:QFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm`; readback pads
  1–24 + EP25 match symbol; EP 2.7×2.7 mm is within ST datasheet 2.55–2.80 mm; orientation
  pin 1 top-left matches ST top view; height ~1.0 mm. **Accepted.**

### 4.2 Single-cell charger / NVDC power path — `BQ25890`

- Reference: TI BQ25890 datasheet SLUSC86D, §7 Figure 7-1 and pin-function table, top view,
  pin 1 upper-left, counter-clockwise; RTW 24-pin WQFN 4×4 mm, 0.5 mm pitch, exposed PowerPAD
  (EP), max height **0.8 mm**; TI recommends 103AT-2 NTC. DigiKey 211 stock, active.
- Symbol `piphone:BQ25890`: **25 graphical pins, one per unique lead 1–24 plus 25 EP** (the
  duplicated BAT/SYS/PGND/SW leads 13/14, 15/16, 17/18, 19/20 are now separately numbered pins
  13–20 with the same names; no comma pin numbers remain):
  1 VBUS, 2 D+, 3 D−, 4 STAT, 5 SCL, 6 SDA, 7 INT, 8 OTG, 9 ~{CE}, 10 ILIM, 11 TS, 12 ~{QON},
  13 BAT, 14 BAT, 15 SYS, 16 SYS, 17 PGND, 18 PGND, 19 SW, 20 SW, 21 BTST, 22 REGN, 23 PMID,
  24 DSEL, 25 EP.
- Footprint: standard `Package_DFN_QFN:Texas_RTW_WQFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm_ThermalVias`;
  readback: 24 numbered lead pads + EP pad/thermal-via copper numbered 25 + paste apertures;
  matching unique pad numbers 1–25; EP 2.7×2.7 mm; orientation pin 1 top-left matches Figure 7-1.
  **Accepted.**

### 4.3 Battery protection IC — `BQ29700DSER`

- Reference: TI BQ2970 datasheet, DSE 6-pin WSON 1.5×1.5 mm, 0.5 mm pitch, no exposed pad;
  DigiKey 5,701 stock, active. Pin table: 1 NC, 2 COUT, 3 DOUT, 4 VSS, 5 BAT, 6 V−.
- Symbol `piphone:BQ29700DSER`: pins 1–6 with those names/types (1 no_connect, 2/3 output,
  4/5 power_in, 6 passive).
- Footprint: standard `Package_SON:WSON-6_1.5x1.5mm_P0.5mm`; readback pads 1–6 match symbol;
  pin 1 top-left; height ≤0.8 mm. **Accepted.**

### 4.4 Synchronous boost +5V_SYS — `TPS61288LRQQR`

- Reference: TI TPS61288 datasheet SLVSFP3C, RQQ0011A VQFN-HR 11-pin 2.5×3.0 mm, example board
  layout drawing 4225610/A, top view; DigiKey 45,301 stock, active.
- Symbol `piphone:TPS61288` (Value `TPS61288LRQQR`): 1 FB, 2 COMP, 3 PGND, 4 SW, 5 VOUT,
  6 EN, 7 VIN, 8 BST, 9 SW, 10 AGND, 11 VCC — **separate pins 4 and 9** (the old comma pin
  `4,9` was split; no comma pin numbers remain).
- Footprint: `piphone:VQFN-HR-11_RQQ0011A_exact`; readback: 15 pad objects covering 11 unique
  pad numbers, with the L-shaped perimeter pads 1, 3, 5, 7 represented by duplicate-number
  rectangles matching TI’s land pattern; top view orientation pin 1 top-left; no EP; plotted
  geometry compared with TI drawing 4225610/A. **Accepted.**

### 4.5 Modem VBAT buck-boost — `TPS55288RPMR`

- Reference: TI TPS55288 datasheet, RPM0026A VQFN-HR 26-pin 4.0×3.5 mm, example board layout
  drawing 4224618/A, top view; DigiKey 19,233 stock, active.
- Symbol `piphone:TPS55288RPMR`: pins 1–26 with names 1 DR1L, 2 DR1H, 3 VIN, 4 EN/UVLO,
  5 SCL, 6 SDA, 7 DITH/SYNC, 8 FSW, 9 PGND, 10 AGND, 11 VOUT, 12 ISP, 13 ISN,
  14 FB/INT, 15 MODE, 16 CDC, 17 ILIM, 18 COMP, 19 VCC, 20 BOOT2, 21 SW2, 22 BOOT1,
  23 SW1, 24 PGND, 25 SW2, 26 VOUT.
- Footprint: `piphone:VQFN-HR-26_RPM0026A_exact`; readback: 30 pad objects for 26 unique pad
  numbers with L-shaped corner pads 1, 7, 13, 19 built from duplicate-number rectangles per TI
  drawing; pin 1 top-left; plotted geometry checked. **Accepted.**

### 4.6 3.3 V buck — `TPS563201DDCR`

- Reference: TI TPS563201 datasheet, DDC0006A SOT-23-6 thin (1.1 mm max height), example board
  layout drawing 4214841/E; DigiKey 10,485 stock, active.
- Symbol `piphone:TPS563201DDCR`: 1 GND, 2 SW, 3 VIN, 4 VFB, 5 EN, 6 VBST.
- Footprint: `piphone:SOT-23-6_DDC_TPS563201_exact`; readback pads 1–3 left and 4–6 right,
  `1.10 × 0.60 mm` at x = ±1.35 mm, y = −0.95/0/+0.95 mm; pin 1 top-left; matches TI DDC
  example layout; plotted geometry checked. **Accepted.**

### 4.7 Load switches

- **`TPS22965DSGR` — modem VBAT load switch.** TI TPS22965 datasheet DSG0008A WSON-8
  2.0×2.0 mm, 0.5 mm pitch, max height 0.8 mm, 5.7 V/6 A, 16 mΩ; DigiKey 17,415 stock, active.
  Replaces TPS22975DSGR (DigiKey 0 stock). Symbol `piphone:TPS22965DSGR`: 1/2 VIN, 3 ON,
  4 VBIAS, 5 GND, 6 CT, 7/8 VOUT, 9 EP (GND). Footprint
  `piphone:WSON-8_DSG_TPS22965_exact`: readback pads 1–4/5–8 `0.50 × 0.25 mm` at x = ±0.95 mm,
  y = −0.75/−0.25/+0.25/+0.75 mm, EP pad 9 `0.90 × 1.60 mm`; matches TI example board layout
  4218900/E; pin 1 top-left; plotted geometry checked. **Accepted.**
- **`TPS22918DBVR` — 3.3 V rail load switch.** TI TPS22918 datasheet SOT-23-6 DBV, 2 A, 5.5 V;
  DigiKey 18,054 stock, active. Symbol `piphone:TPS22918DBVR`: 1 VIN, 2 GND, 3 ON, 4 CT,
  5 QOD, 6 VOUT. Standard footprint `Package_TO_SOT_SMD:SOT-23-6`; readback pads 1–6 match
  symbol, pin 1 top-left. Height ≤1.45 mm. **Accepted.**
- **`AP22653W6-7` — USB-C host VBUS switch.** Diodes AP22653 datasheet DS41186 Rev 5-2,
  SOT26 Type A1, 3.0–5.5 V, up to 2.1 A, adjustable current limit 125 mA–2.665 A, active-high
  enable, active-low fault; DigiKey 110,859 stock, active. Replaces TPS2553DBVR (DigiKey 0
  stock). Symbol `piphone:AP22653W6-7`: 1 IN, 2 GND, 3 EN, 4 /FAULT (open-drain), 5 ILIM,
  6 OUT; standard pin map matches Diodes table. Footprint `piphone:SOT-26_AP22653_exact`:
  readback pads 1–3 left / 4–6 right, `0.90 × 0.70 mm` (radial × pitch-direction) at x = ±1.25 mm,
  y = −0.95/0/+0.95 mm; matches Diodes suggested pad layout (X=0.70, Y=0.90, C=0.95, G=1.60,
  Y1=3.40, rotated into the standard pin-row orientation); pin 1 top-left; height ≤1.45 mm.
  **Accepted.**

### 4.8 Codec and audio amplifier

- **`TLV320AIC3204IRHBT`.** TI TLV320AIC3204 datasheet SLOS602E, RHB0032E VQFN-32 5×5 mm,
  0.5 mm pitch, EP 3.45×3.45 mm, max height 1.0 mm; active production; DigiKey `296-32391-2-ND`,
  986 Marketplace + 225 Rochester stock (same silicon/package as out-of-stock `IRHBR`; suffix
  T = 250-piece reel). Symbol `piphone:TLV320AIC3204IRHBT` pins 1–32 + 33 EP: 1 MCLK,
  2 BCLK, 3 WCLK, 4 DIN/MFP1, 5 DOUT/MFP2, 6 IOVDD, 7 IOVSS, 8 SCLK/MFP3, 9 SCL/SS#,
  10 SDA/MOSI, 11 MISO/MFP4, 12 SPI_SELECT, 13 IN1_L, 14 IN1_R, 15 IN2_L, 16 IN2_R,
  17 AVSS, 18 REF, 19 MICBIAS, 20 IN3_L, 21 IN3_R, 22 LOL, 23 LOR, 24 AVDD, 25 HPL,
  26 LDOIN/HPVDD, 27 HPR, 28 DVSS, 29 DVDD, 30 LDO_SELECT, 31 RESET#, 32 GPIO/MFP5,
  33 EP. Footprint standard `Package_DFN_QFN:Texas_RHB0032E_VQFN-32-1EP_5x5mm_P0.5mm_EP3.45x3.45mm`;
  readback pads 1–32 + EP33 match symbol; pin 1 top-left; EP matches TI RHB0032E.
  **Accepted.**
- **`PAM8302AASCR`.** Diodes PAM8302A datasheet, MSOP-8 3×3 mm, 0.65 mm pitch; DigiKey 61,663
  stock, active. Symbol `piphone:PAM8302AASCR`: 1 SD#, 2 NC, 3 IN+, 4 IN−, 5 VO+, 6 VDD,
  7 GND, 8 VO−. Standard footprint `Package_SO:MSOP-8_3x3mm_P0.65mm`; readback pads 1–8 match;
  pin 1 top-left; height ≤1.1 mm. **Accepted.**

### 4.9 Storage reader, mux, level translator and LDO

- **`USB2244I-AEZG-06-TR` — microSD USB 2.0 card-reader controller.** Microchip USB224x
  datasheet DS00001979A; 36-QFN 6×6 mm, 0.5 mm pitch, max height 0.90 mm, 3.3 V supply with
  internal 1.8 V regulators, 24 MHz crystal, internal default configuration (no EEPROM needed;
  default SD internal card-power FET 100 mA). DigiKey 17,755 stock, active; replaces GL823K-HCY04
  (not stocked at DigiKey). Symbol `piphone:USB2244I-AEZG-06-TR`: 37 pins; 1 LED, 2 USB+,
  3 USB−, 4 SD_D1, 5 SD_D0, 6 VDD33, 7 SD_D7, 8 SD_D6, 9 SD_CLK, 10 SD_D5, 11 SD_CMD,
  12 NC, 13 VDD18, 14 VDD33, 15 NC, 16 NC, 17 NC, 18 RESET_N, 19 NC, 20 SD_D4,
  21 CRD_PWR, 22 VDD33, 23 SD_D3, 24 NC, 25 SD_D2, 26 SD_nCD, 27 RXD/SDA, 28 TEST,
  29 NC, 30 SD_WP, 31 TXD/SCK, 32 XTAL2, 33 XTAL1, 34 VDD18PLL, 35 RBIAS, 36 VDDA33,
  37 EP GND. Footprint `piphone:QFN-36-1EP_6x6mm_P0.5mm_EP4.1x4.1mm_USB2244_exact`; drawing
  reference is Microchip Figure 4-3 **top view** (pin 1 at lower-left; pins 1–9 along bottom
  left→right, 10–18 right side bottom→top, 19–27 top right→left, 28–36 left side top→bottom).
  Readback: 36 perimeter pads `0.28 × 0.90 mm`, inner row gap 4.725 mm, pitch 0.50 mm;
  EP pad 37 `4.10 × 4.10 mm`; 5×5 thermal-via array drill 0.30 mm/pad 0.50 mm; pin-1 silkscreen
  marker at lower-left; F.Fab 6×6 mm; plotted geometry checked. **Accepted.**
- **`TS3USB221ARSER` — USB 2.0 1:2 mux.** TI TS3USB221A datasheet, RSE UQFN-10 1.5×2.0 mm,
  0.5 mm pitch, max height ~0.6 mm; DigiKey 2,588+ stock, active. Symbol
  `piphone:TS3USB221ARSER`: 1 1D+, 2 1D−, 3 2D+, 4 2D−, 5 GND, 6 OE#, 7 D−, 8 D+,
  9 S, 10 VCC. Standard footprint `Package_DFN_QFN:Texas_UQFN-10_1.5x2mm_P0.5mm`; readback
  pads 1–10 match; orientation checked against TI RSE package drawing. **Accepted.**
- **`TXS0108EPWR` — 8-bit level translator.** TI TXS0108E datasheet, PW TSSOP-20 4.4×6.5 mm,
  0.65 mm pitch, max height 1.2 mm; DigiKey 27,494+ stock, active. Symbol
  `piphone:TXS0108EPWR`: 1 A1, 2 VCCA, 3 A2, 4 A3, 5 A4, 6 A5, 7 A6, 8 A7, 9 A8, 10 OE,
  11 GND, 12 B8, 13 B7, 14 B6, 15 B5, 16 B4, 17 B3, 18 B2, 19 VCCB, 20 B1. Standard
  footprint `Package_SO:TSSOP-20_4.4x6.5mm_P0.65mm`; readback pads 1–20 match; pin 1 top-left;
  verified against TI PW pinout. **Accepted.**
- **`AP2112K-1.8TRG1` — 1.8 V LDO.** Diodes AP2112 datasheet, SOT-25 (SOT-23-5), 600 mA,
  fixed 1.8 V; DigiKey 91,973 stock, active. Symbol `piphone:AP2112K-1.8TRG1`: 1 VIN,
  2 GND, 3 EN, 4 NC, 5 VOUT. Standard footprint `Package_TO_SOT_SMD:SOT-23-5`; readback pads
  1–5 match; pin 1 top-left; height ≤1.3 mm. **Accepted.**
- **`USBLC6-2SC6` — USB ESD protection.** ST USBLC6-2SC6 datasheet, SOT-23-6; DigiKey 125,711
  stock, active. Symbol `piphone:USBLC6-2SC6`: 1/6 I/O1, 2 GND, 3/4 I/O2, 5 VBUS. Standard
  footprint `Package_TO_SOT_SMD:SOT-23-6`; readback pads 1–6 match; pin 1 top-left; height
  ≤1.45 mm. **Accepted.**

### 4.10 Temperature sensing, crystal and NTC

- **`MCP9808T-E/MS` — board temperature sensor.** Microchip MCP9808 datasheet DS20005095B,
  MSOP-8 3×3 mm, 0.65 mm pitch, I2C, ±0.5 °C, 2.7–5.5 V; DigiKey 6,421 stock on
  T&R/cut-tape listing (alternate tube MCP9808-E/MS 18,731), active. Replaces TMP102AIDRLR (DigiKey 0 stock). Symbol `piphone:MCP9808T-E_MS`: 1 SDA,
  2 SCL, 3 Alert, 4 GND, 5 A2, 6 A1, 7 A0, 8 VDD (matches datasheet Table 3-1). Standard
  footprint `Package_SO:MSOP-8_3x3mm_P0.65mm`; readback pads 1–8 match; pin 1 top-left;
  height ≤1.1 mm. **Accepted.**
- **`TSX-3225 24.0000MF15V-C0` — 24 MHz crystal.** Epson TSX-3225 series datasheet: 24 MHz,
  ±10 ppm, 18 pF load, 40 Ω ESR, 4-SMD 3.2×2.5×0.6 mm; package top view #1 bottom-left,
  #2 bottom-right, #3 top-right, #4 top-left; #2/#4 are cover ground, #1/#3 crystal. DigiKey
  14,006 stock, active. Symbol `piphone:TSX-3225_24.0000MF15V-C0` (copied from
  `Device:Crystal_GND24`): pins 1/3 passive crystal, pins 2/4 GND (stacked at same connection
  point). Footprint standard `Crystal:Crystal_SMD_SeikoEpson_TSX3225-4Pin_3.2x2.5mm`; readback
  pads 1/2/3/4 at (−1.1,+0.8), (+1.1,+0.8), (+1.1,−0.8), (−1.1,−0.8), size 1.4×1.15 mm;
  matches Epson recommended land pattern and pin numbering. **Accepted.**
- **`NCU18XH103F60RB` — NTC thermistor.** Murata NCU18XH103F60RB datasheet 05/02/2025:
  10 kΩ ±1% at 25 °C, B25/50 = 3380 K, **B25/85 = 3434 K** (reference), max 5 V, 0603
  1.6×0.8 mm; DigiKey 413,881 stock, active. BQ25890 recommends a 103AT-2 NTC
  (10 kΩ, B25/85 = 3435 K); the NCU18XH103F60RB matches the 10 kΩ/B25-85 curve within 1 K.
  Symbol `piphone:NCU18XH103F60RB`: 2 passive pins; standard footprint
  `Resistor_SMD:R_0603_1608Metric`; readback pads 1/2 match. Height 0.8 mm max.
  **Accepted.**

---

## 5. Power discretes and passives

### 5.1 Dual N-channel protection MOSFET — `SI7288DP-T1-GE3`

- Reference: Vishay SI7288DP datasheet, PowerPAK SO-8 Dual, top view pin map: 1 S1, 2 G1,
  3 S2, 4 G2, 5/6 D2, 7/8 D1; PowerPAK SO-8 Dual recommended minimum pads drawing 71655
  (Rev K), top orientation D1 upper / D2 lower.
- Symbol `piphone:SI7288DP-T1-GE3`: pins `4:G2`, `3:S2`, `2:G1`, `1:S1`, `5:D2`, `6:D2`,
  `7:D1`, `8:D1` (corrected in Phase 1; pins were previously misassigned).
- Footprint `piphone:PowerPAK_SO-8_Dual_SI7288_exact`: readback 10 pad objects: pins 1–4
  `1.27×0.61` at x = −2.67; merged D2 pad + fingers numbered 5/6, merged D1 pad + fingers
  numbered 7/8 at x = +0.69/+2.795; matches pad drawing (6.61 overall × 4.42, 3.81×1.65
  drain pads, 1.27 pitch, 0.82 gap, 1.02×0.61 fingers). Plotted geometry checked.
  Height 1.12 mm max. **Accepted.**

### 5.2 P-channel and N-channel power/small-signal devices

- **`SI4435DDY-T1-GE3`.** Vishay P-channel −30 V/−11.4 A SOIC-8; DigiKey 36,544 stock, active.
  Symbol `piphone:SI4435DDY-T1-GE3`: 1/2/3 S, 4 G, 5/6/7/8 D; standard footprint
  `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm`; readback pads 1–8 match; pin 1 top-left; height
  ≤1.75 mm. **Accepted.**
- **`CSD17578Q3A`.** TI 30 V N-channel NexFET, VSONP-8 3.3×3.3 mm Q3A; DigiKey 769 stock,
  active. Symbol `piphone:CSD17578Q3A`: 1/2/3 S, 4 G, 5/6/7/8 D, 9 EP/D. Footprint
  `piphone:VSON-8_DNH_Q3A_CSD17578_exact`: readback pads 1–4 left `0.63×0.50` at x = −1.44,
  y = −0.97/−0.33/0.33/0.97; pads 5–8 drain fingers `0.46×0.50` at x = +1.525; pad 9
  `1.90×2.45` at x = +0.385; matches TI Q3A recommended PCB pattern; plotted geometry checked.
  Height ≤1.0 mm. **Accepted.**
- **`AO3400A`.** Alpha & Omega 30 V N-channel SOT-23; DigiKey 65,110 stock, active. Symbol
  `piphone:AO3400A`: 1 G, 2 S, 3 D; standard footprint `Package_TO_SOT_SMD:SOT-23`; readback
  pads 1–3 match; height ≤1.1 mm. **Accepted.**
- **`AO3401A`.** Alpha & Omega −30 V P-channel SOT-23; DigiKey 448,295 stock, active. Symbol
  `piphone:AO3401A`: 1 G, 2 S, 3 D; standard SOT-23 footprint; readback matches; height
  ≤1.1 mm. **Accepted.**
- **`BSS84` (onsemi).** onsemi BSS84 −50 V/−130 mA P-channel SOT-23; DigiKey 130,267 stock,
  active. Replaces Nexperia BSS84,215 and Diodes BSS84-7-F (both 0 DigiKey stock). Symbol
  `piphone:BSS84` (derived from TP0610T): 1 G, 2 S, 3 D; standard SOT-23 footprint; readback
  matches; height ≤1.1 mm. **Accepted.**
- **`MMBT3904` (Diotec).** Diotec MMBT3904 40 V/200 mA NPN SOT-23; DigiKey 4,483 stock, active.
  Symbol `piphone:MMBT3904`: 1 B, 2 E, 3 C; standard SOT-23 footprint; readback pads 1–3
  match; height ≤1.1 mm. **Accepted.**
- **`1N4148W-E3-08` (Vishay).** Vishay 75 V/150 mA fast switching diode, SOD-123; DigiKey
  56,137 stock, active. Replaces 1N4148W-7-F (DigiKey 0 stock). Symbol `piphone:1N4148W`:
  1 K, 2 A; standard footprint `Diode_SMD:D_SOD-123`; readback pads 1/2 match; SOD-123
  polarity pad 1 = cathode; height ≤1.1 mm. **Accepted.**

### 5.3 Power inductors

- **`XAL7030-222MEC`** (Coilcraft, 2.2 µH, 12.9 A/18 A sat, 15.07 mΩ max, 3.1 mm max height;
  DigiKey Marketplace 375 stock, active). Symbol `piphone:XAL7030-222MEC`: pins 1/2 passive;
  standard footprint `Inductor_SMD:L_Coilcraft_XAL7030-222`; readback pads 1/2 at x = ±2.36 mm,
  `1.78 × 6.50 mm`, inner gap 2.94 mm — matches Coilcraft recommended land pattern
  (7.5 ± 0.5 mm body, 3.1 mm max height). **Accepted.**
- **`IHLP5050CEER4R7M01`** (Vishay, 4.7 µH, 10 A/24 A sat, 15 mΩ max, 3.5 mm max height;
  DigiKey 262 stock, active). Symbol `piphone:IHLP5050CEER4R7M01`: pins 1/2 passive; exact
  footprint `piphone:IHLP-5050CE-01_4R7_exact`: readback pads `3.00 × 3.30 mm` at x = ±5.8025 mm
  (outer span 14.605 mm, inner gap 8.605 mm), body 13.2×12.9 mm, height 3.5 mm max; matches
  Vishay IHLP-5050CE-01 typical pad layout for values ≥0.68 µH (3.3/8.255/14.605 mm drawing;
  standard library IHLP-5050 pads were not used because their geometry did not match the CE-01
  ≥0.68 µH land pattern). **Accepted.**

### 5.4 Standard passive symbols and footprints

Generic `Device:R`, `Device:C`, and `Device:L` symbols were read back with 2 passive pins each
and no pre-assigned footprint; at schematic capture they are assigned the exact MPN/package from
`decisions.md` §8 and the corresponding verified standard KiCad footprint:

| Package | Symbol | Footprint | Verified pads |
|---|---|---|---|
| 0402 resistor | `Device:R` | `Resistor_SMD:R_0402_1005Metric` | 1/2, 1.0×0.5 mm body land |
| 0402 capacitor | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` | 1/2 |
| 0603 capacitor / NTC | `Device:C` / `Device:Thermistor_NTC` | `Capacitor_SMD:C_0603_1608Metric` / `Resistor_SMD:R_0603_1608Metric` | 1/2 |
| 0805 capacitor | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` | 1/2 |
| 1206 capacitor | `Device:C` | `Capacitor_SMD:C_1206_3216Metric` | 1/2 |
| 1210 capacitor | `Device:C` | `Capacitor_SMD:C_1210_3225Metric` | 1/2 |

Selected passive MPNs and active-stock evidence are listed in `decisions.md` §8.3. Generic
standard symbols have no comma/overlapping pin numbers and their footprint pad numbers match by
construction; exact MPN/lifecycle/stock is rechecked at BOM per SEL-4.

---

## 6. Superseded/rejected parts and library cleanup

- **HUSB238** — replaced by **STUSB4500QTR** under SEL-1(a) (HUSB238 not stocked at DigiKey as a
  production part; eval board only). STUSB4500QTR standard symbol/footprint accepted above.
- **TPS2553DBVR** — replaced by **AP22653W6-7** (DigiKey 0 stock; AP22653 in stock).
- **TPS22975DSGR** — replaced by **TPS22965DSGR** (DigiKey 0 stock; TPS22965 in stock).
- **TMP102AIDRLR** — replaced by **MCP9808T-E/MS** (DigiKey 0 stock); obsolete project symbol
  deleted.
- **GL823K-HCY04** — replaced by **USB2244I-AEZG-06-TR** (not stocked at DigiKey; USB2244 in
  stock); obsolete project symbol deleted.
- **TLV320AIC3204IRHBR** — renamed/superseded by **TLV320AIC3204IRHBT** (same silicon/package,
  in-stock 250-reel suffix; IRHBR showed 0 DigiKey stock).
- **BSS84,215 / BSS84-7-F** — replaced by onsemi **BSS84** (both old variants 0 DigiKey stock).
- **1N4148W-7-F** — replaced by Vishay **1N4148W-E3-08** (old variant 0 DigiKey stock).
- **USBLC6-2SC6 (USB-C port)** — superseded at Rev 0.14 by **TPD4E05U06DQAR** for D+/D−/CC1/CC2
  plus **SMBJ12A-13-F** on raw VBUS. USBLC6-2SC6's VBUS pin is only rated to 5.25 V and cannot be
  tied to 9 V PD VBUS; the legacy symbol remains in the project library but must not be used on the
  USB-C port.
- **LSM9DS1TR / BNO055 / ICM-20948 (9-axis IMU candidates)** — rejected: LSM9DS1TR is Obsolete at
  DigiKey; BNO055 is Not For New Designs; ICM-20948 is EOL (LTB Apr-2026/LTS Oct-2026). **BNO086**
  selected active/in stock with drop-in BNO08x pinout and newer lower-idle-power 14-bit fusion.
- **BMP390 / LPS22HH (barometer candidates)** — rejected for 0 DigiKey stock; **BMP581** selected
  active/in stock (231,515) with smaller/lower-power 2×2 mm package. LPS25HB was active/in stock
  but larger/older; BMP384 only 139 stock.
- **VZ43FM1B8230001L / VG1040003D (vibrator alternatives)** — rejected: SMD VZ43FM1B8230001L
  recommends a PCB slot under the rotating counterweight and is 0.60 Grms; LRA VG1040003D is 4.0 mm
  thick and requires manual resonance setup/pogo contacts. **VC1027B200N** selected; no PCB cutout
  needed and 1.1 Grms with 2.7 mm body.
- Unused legacy symbols retained in the project library but not intended for the schematic:
  `1N4001`, `AP2204K-1.5`, `MCP9804_MSOP` (parent of MCP9808 symbol), `Micro_SD_Card_Det2`,
  `Q_NMOS_GSD`, `Q_NPN_BEC`, `TPS562200` (parent of TPS563201 symbol), `TP0610T` (parent of
  BSS84), `USBLC6-2P6`. Obsolete custom footprint files (`AUDIO-SMD_PJ-342C`,
  `MIC-SMD_3P-L2.8-W1.9-P0.95-TR`, `MIC-SMD_4P-L2.8-W1.9_LMA2718B381-OA7`,
  `BUZ-SMD_HDR-120632ZA-9P`, etc.) remain on disk because no footprint-delete tool is available;
  they are not referenced by any accepted symbol and must not be used.
- All **64 project symbols** were read back on 2026-12-21 after the Rev 0.14 additions: no comma/space
  pin numbers, no symbol/footprint pad-set mismatches, and no missing footprint libraries for
  accepted symbols. **Phase 1 acceptance complete.**

---

## 7. User-added phone-functionality parts — Rev 0.14 acceptance records

The following parts implement `requirements.md` Rev 1.2 HAP-1, IMU-1, PWR-14/PWR-15/PWR-16, OPT-1,
and BAR-1. Each was authored/copied through Copperpour and read back after creation; footprint
geometry was plotted from the saved `.kicad_mod` readback and compared with the vendor drawing.
All heights are recorded in `rough-layout.md` Rev 4.1.

### 7.1 Haptic driver — `DRV2605LDGSR`

- Reference: TI DRV2605L datasheet SLVSBO7O, §5 Pin Configuration and Functions (p. 4–5), DGS0010A
  VSSOP-10 package outline (p. 70) and Example Board Layout (p. 71); 10-pin VSSOP, 3.0×3.0 mm body,
  0.5 mm pitch, 1.1 mm max height.
- Drawing view/orientation: top view; pin 1 top-left, pins 1–5 down the left side, pin 10 top-right
  and pins 6–10 up the right side (top→bottom right side 10, 9, 8, 7, 6). Pin map from datasheet:
  1 REG, 2 SCL, 3 SDA, 4 IN/TRIG, 5 EN, 6 VDD/NC, 7 OUT+, 8 GND, 9 OUT−, 10 VDD.
- Symbol `piphone:DRV2605LDGSR` (copied from standard `Driver:DRV2605LDGS`): readback pins match
  1–10 exactly; pin 6 VDD/NC, pin 10 VDD, pin 8 GND, outputs 7/9, I2C 2/3, control 4/5. Accepted.
- Footprint `piphone:Texas_DGS0010A_VSSOP-10_DRV2605_exact`: readback 10 pads, each **1.45 × 0.30 mm**
  rounded-rectangle (R0.05 equivalent), at x = ±2.2 mm (4.4 mm row centers), y = −1.00, −0.50, 0,
  +0.50, +1.00 mm, matching TI's example land pattern (not the generic KiCad MSOP-10 footprint,
  which uses 1.5×0.35 pads at 4.2 mm centers). F.Fab body 3.0×3.0 mm; courtyard around pads/body.
  Plotted geometry verified; pin-1 marker present. **Accepted.**

### 7.2 Vibrator motor — `Vybronics_VC1027B200N`

- Reference: Vybronics VC1027B200N product specification A/1, §2 electrical ratings (3.0 V,
  2.4–3.6 V, 80 mA max), §4/5, and drawing No. 11/11: coin motor Ø10.0 ±0.1 mm, body thickness
  2.7 ±0.1 mm, reference height 3.4 ±0.15 mm over the spring contacts; "Electric Contact Area"
  detail shows three rounded-corner (R0.5) contact pads.
- Drawing view/orientation: contact-area view is the PCB-side/electrical contact face; three pads
  lie on a horizontal centerline: left and right outer pads marked **+**, center pad marked **−**.
  The drawing dimensions give overall pad span **5.4 mm**, center pad **1.8 mm** wide, **0.5 mm**
  gaps to the side pads, side pads therefore **1.3 mm** wide, and pad height **3.0 mm** (1.5 mm above
  and below the centerline).
- Symbol `piphone:Vybronics_VC1027B200N`: pins 1 `+` and 2 `−`, both passive; reference prefix `M`.
  Readback confirms two unique pin numbers 1/2. Accepted.
- Footprint `piphone:Vybronics_VC1027B200N_contacts`: readback 3 SMD pads:
  pad **1** at (−2.05, 0) and (+2.05, 0), each **1.30 × 3.00 mm** roundrect R0.5; pad **2** at
  (0, 0), **1.80 × 3.00 mm** roundrect R0.5. Unique pad numbers {1,2} match symbol pins. Outer
  pad edges are at x = ±2.70 mm (5.40 span), center pad edges at ±0.90 mm, gaps 0.50 mm — exactly
  the drawing. F.Fab shows the Ø10 mm circular body plus the side contact-holder tab outline to
  x = +7.2 mm; F.CrtYd covers body+tab (−5.25…+7.45 mm X, −5.25…+5.25 mm Y); F.SilkS circle and
  pin-1 dot. Plotted geometry verified. **Accepted.**
- Mounting note: spring contacts are not soldered; the motor is held in a chassis/housing pocket
  (silicone boot/retainer) pressing downward on the body against gold-plated PCB pads. This is a
  mechanical Phase 5/7 integration and cutout-clearance item.

### 7.3 Battery fuel gauge — `MAX17048G_T10`

- Reference: Analog Devices/MAX17048 datasheet Rev 7 (11/16), pin/bump table p. 6; order/package
  table p. 18 gives 8-TDFN-EP package **T822+3**, outline **21-0168**, land pattern **90-0065**.
  Package outline 21-0168 Rev M and land pattern 90-0065 Rev E were read directly.
- Drawing view/orientation: package top view has pin-1 index area in lower-left; bottom view shows
  pin 1 lower-right, pads along top/bottom edges. Mapping to top view: bottom edge left→right pins
  1–4, top edge left→right pins **8,7,6,5**; pin map: 1 CTG, 2 CELL, 3 VDD, 4 GND, 5 ALRT, 6 QSTRT,
  7 SCL, 8 SDA, EP GND.
- Symbol `piphone:MAX17048G_T10`: readback pins 1 CTG, 2 CELL, 3 VDD (power_in), 4 GND (power_in),
  5 ALRT (open_collector), 6 QSTRT (input), 7 SCL (input), 8 SDA (bidirectional), 9 EP (power_in);
  values match datasheet. Accepted.
- Footprint `piphone:Maxim_TDFN-8_T822-3_MAX17048_exact`: land pattern 90-0065 rotated to the
  package top-view orientation. Readback: 8 signal pads **0.30 × 0.70 mm** at x = −0.75, −0.25,
  +0.25, +0.75 mm, y = +0.99 mm (pins 1–4) and y = −0.99 mm (pins 8,7,6,5); center exposed pad
  **1.38 × 0.80 mm** (pin 9). This matches Maxim 90-0065 (0.70×0.30 pads at ±0.99 row centers,
  0.50 pitch, EP 0.80×1.38 rotated 90°). F.Fab body 2.0×2.0 mm; courtyard covers pads/body; pin-1
  marker at lower-left. Plotted geometry verified. **Accepted.**
- Application note: MAX17048 VDD (pin 3) and CELL (pin 2) connect to the battery positive terminal;
  CTG (pin 1) and QSTRT (pin 6) to GND; VDD bypass 0.1 µF to GND; EP to GND; I2C 0x36; ALRT pin 5
  active-low open-drain to CM5 GPIO with external pull-up.

### 7.4 Proximity + ambient light sensor — `VCNL4040M3OE`

- Reference: Vishay VCNL4040 datasheet Rev 2.0 (20-Jan-2026), Pin Descriptions p. 2, Application
  Information p. 7, Package Information Fig. 14 and Layout Pad Information Fig. 15 p. 14.
- Drawing view/orientation: top view 2.0 ±0.1 mm wide × 4.0 ±0.1 mm tall × 1.1 ±0.05 mm high
  (1.15 mm max), optical LED Ø1.2 and sensor Ø1.1 lenses; top view pin 1 lower-right, pins 1–4 up
  the right side and pin 5 upper-left, pins 5–8 down the left side. Pin map: 1 GND, 2 CATHODE_SENSOR,
  3 VDD, 4 ANODE, 5 CATHODE_LED, 6 INT, 7 SDAT, 8 SCLK.
- Symbol `piphone:VCNL4040M3OE`: readback pins match 1–8; INT open_collector, SDAT bidirectional,
  SCLK input, VDD/GND power_in, cathode/anode passive. Accepted.
- Footprint `piphone:Vishay_VCNL4040M3OE_exact`: readback 8 pads **0.70 × 0.725 mm** at x = ±0.70 mm
  (1.40 mm center-to-center) and y = −1.6125, −0.5375, +0.5375, +1.6125 mm (1.075 mm pitch), with
  top-view pin mapping 4/3/2/1 on the right (top→bottom) and 5/6/7/8 on the left (top→bottom),
  matching Fig. 15 and Fig. 14. F.Fab body 2.0×4.0 mm; courtyard covers pads/body; pin-1 marker at
  lower-right. Plotted geometry verified. **Accepted.**
- Layout/application: per datasheet Fig. 18, pin 3 VDD is fed from VDD through a **22 Ω** series
  resistor with **0.1 µF** at pin 3; pin 4 Anode ties directly to VDD with **2.2 µF** reservoir to
  GND; **2.2 kΩ** I2C pull-ups and **8.2 kΩ** INT pull-up; cathodes pins 2 and 5 tied together
  externally to GND; place at top PCB edge for unobstructed optical window (OPT-1).

### 7.5 Barometer — `BMP581`

- Reference: Bosch Sensortec BMP581 datasheet BST-BMP581-DS004-13, Table 28 Pin Description p. 46,
  Figure 23 pin-out, package outline Fig. 29–31 (p. 68–69), landing pattern Fig. 32 (p. 69).
- Drawing view/orientation: 10-pin metal-lid LGA 2.0×2.0 mm, **0.80 mm max height**, pin-1 corner
  top-left in top view. Bottom view labels pads top row 8,9,10; right side 1,2; bottom row 5,4,3;
  left side 7,6. Mirrored to top view: pin 1 upper-left, pin 2 lower-left; pins 3–5 along bottom
  left→right; pin 6 lower-right; pin 7 upper-right; pins 8–10 along top right→left. Pin map:
  1 VDDIO, 2 SCK, 3 VSS, 4 SDI, 5 SDO, 6 CSB, 7 INT, 8 VSS, 9 VSS, 10 VDD.
- Symbol `piphone:BMP581`: readback pins 1–10 match names/types; VDD/VDDIO/VSS power_in, SDI/SDO
  bidirectional, SCK/CSB input, INT output. Accepted.
- Footprint `piphone:Bosch_LGA-10_2x2_BMP581_exact`: landing-pattern Fig. 32 mirrored from bottom
  view to top view. Readback: 6 edge pads **0.30 × 0.325 mm** (pins 3,4,5,8,9,10) at x = −0.50, 0,
  +0.50 mm and y = ±0.7625 mm; 4 side pads **0.325 × 0.30 mm** (pins 1,2,6,7) at x = ±0.7625 mm and
  y = ±0.25 mm; center-to-center spans 1.525 mm; no center pad. Matches Fig. 32 (pad = footprint
  +25 µm per side, 0.075 mm body-edge offset, 0.5 mm side-pad spacing). F.Fab body 2.0×2.0 mm;
  courtyard covers pads/body; pin-1 marker at upper-left. Plotted geometry verified. **Accepted.**
- Layout/application: CSB tied to VDDIO for I2C; SDO tied to GND (address 0x46); SDI/SDA and SCK
  with pull-ups; VDD/VDDIO 1.71–3.6 V (use 3.3 V); no vias/traces/copper pours under the body beyond pad landings/radial fanouts and central 1.16 × 1.16 mm mask opening per Phase 6 §11.3 (original Phase 1 wording superseded); original datasheet intent:
  datasheet §8.2; pressure port/vent open to ambient (BAR-1).

### 7.6 9-axis IMU — `BNO086`

- Reference: CEVA BNO08X datasheet Rev 1.17 (2023), Figure 1-6 pin descriptions p. 10, package
  outline Fig. 7-1 p. 53, landing pattern Fig. 7-2 p. 54. Package 28-TFLGA, 5.20×3.80 mm,
  **1.18 mm max height** (nominal 1.1 mm).
- Drawing view/orientation: package top view 5.20 mm wide × 3.80 mm tall with pin-1 corner at
  **top-left**; bottom view shows pin 1 at top-right and pad rows along the long edges. Datasheet
  landing pattern Fig. 7-2 is drawn rotated 90° clockwise from the package top view (3.80 mm wide ×
  5.20 mm tall), so it is used directly as the footprint orientation with pin 1 **top-right**:
  left side top→bottom pins 6,7,8,9,10,11,12,13,14,15; right side top→bottom pins
  1,28,27,26,25,24,23,22,21,20; top edge left→right pins 5,4,3,2; bottom edge left→right pins
  16,17,18,19. Pin functions: 1 RESV_NC, 2 GND, 3 VDD, 4 BOOTN, 5 PS1, 6 PS0/WAKE, 7/8 RESV_NC,
  9 CAP (100 nF to GND), 10 CLKSEL0, 11 NRST, 12/13 RESV_NC, 14 H_INTN, 15 ENV_SCL, 16 ENV_SDA,
  17 SA0/H_MOSI, 18 H_CSN, 19 H_SCL/SCK/RX, 20 H_SDA/H_MISO/TX, 21–24 RESV_NC, 25 GND,
  26 XOUT32/CLKSEL1, 27 XIN32, 28 VDDIO.
- Symbol `piphone:BNO086`: readback 28 pins match the datasheet names/numbers; NC pins are
  no_connect, power pins power_in, H_INTN output, host/env I2C bidirectional. Accepted.
- Footprint `piphone:Bosch_LGA-28_3.8x5.2_BNO086_exact`: readback 28 pads:
  - 20 side pads **0.675 × 0.25 mm** at x = ±1.5625 mm, y = ±0.25, ±0.75, ±1.25, ±1.75, ±2.25 mm
    (0.50 mm pitch; outer edges at body edge ±1.90 mm);
  - 8 top/bottom pads **0.25 × 0.575 mm** at y = ±2.3125 mm, x = ±0.25, ±0.75 mm (outer edges at
    ±2.60 mm).
  This matches Fig. 7-2 (0.675 mm side-pad length, 0.25 mm width, 0.575 mm top/bottom-pad length,
  0.25 mm width, 0.25 mm center offsets, 3.8×5.2 mm body). F.Fab body 3.8×5.2 mm; courtyard
  covers pads/body; pin-1 marker at upper-right. Plotted geometry verified. **Accepted.**
- Operation notes: I2C selected with PS1/PS0 low, SA0 strap sets 0x4A/0x4B, H_INTN to CM5 GPIO,
  BOOTN 10 kΩ pull-up to VDDIO, NRST pull-up/GPIO, CLKSEL0 tied high for internal oscillator,
  CLKSEL1 unconnected, 100 nF on CAP pin 9, 3.3 V VDD/VDDIO, 2.2–4.7 kΩ I2C and ENV pull-ups;
  keep magnetometer clear of magnetic/ferrous parts (IMU-1).

### 7.7 USB-C low-voltage ESD array — `TPD4E05U06DQAR`

- Reference: TI TPD4E05U06 datasheet SLVSBO7O (Dec 2012, rev Aug 2024), Table 4-2 pin functions
  p. 4, DQA0010A package outline p. 28, Example Board Layout p. 29. USON-10, 1.0×2.5 mm body,
  0.5 mm pitch, **0.55 mm max height**.
- Drawing view/orientation: top view/land pattern has pin 1 top-left, pins 1–5 down left side,
  pin 10 top-right and pins 6–10 up right side (top→bottom right side 10,9,8,7,6). Pin map:
  1 D1+, 2 D1−, 3 GND, 4 D2+, 5 D2−, 6 NC, 7 NC, 8 GND, 9 NC, 10 NC.
- Symbol `piphone:TPD4E05U06DQAR` (copied from `Power_Protection:TPD4E05U06DQA`): readback
  pins 1–10 match; pin 8 GND changed to power_in to match pin 3; NC pins 6,7,9,10 are free/NC.
  Accepted.
- Footprint `piphone:Texas_DQA0010A_USON-10_TPD4E05_exact`: readback 10 roundrect pads
  **0.565 × 0.20 mm** for the 8 signal pins and **0.565 × 0.40 mm** for GND pins 3 and 8, at
  x = ±0.4175 mm (0.835 mm center-to-center), y = −1.00, −0.50, 0, +0.50, +1.00 mm, matching TI
  example land pattern p. 29. F.Fab body 1.0×2.5 mm; courtyard covers pads/body; pin-1 marker at
  upper-left. Plotted geometry verified. (Generic KiCad USON-10 footprint was not used because it
  uses 0.30×0.55 uniform pads and lacks the wider GND pads.) **Accepted.**
- Application mapping: D1+ = USB-C D+ (A6/B6), D1− = D− (A7/B7), D2+ = CC1 (A5), D2− = CC2 (B5);
  GND pins 3/8 to GND; NC 6/7/9/10. SBU1/SBU2 are not used in USB 2.0-only v1 and remain NC.

### 7.8 USB-C VBUS TVS — `SMBJ12A-13-F`

- Reference: Diodes Incorporated SMBJ5.0A–SMBJ200A datasheet DS19002 Rev 20-2, package outline
  and suggested pad layout p. 5–6. SMB (DO-214AA), 12 V reverse standoff, 13.3 V minimum
  breakdown, 19.9 V max clamp, 600 W; package height **2.21 mm max** (dimension C 1.96–2.21 mm).
- Symbol `piphone:SMBJ12A-13-F` (copied from `Device:D`): pins 1 K (cathode), 2 A (anode), passive.
  Accepted.
- Footprint standard `Diode_SMD:D_SMB`: readback pads 1 and 2 at x = −2.15 and +2.15 mm, each
  **2.50 × 2.30 mm**, center-to-center **4.30 mm**, gap 1.80 mm, overall span 6.80 mm — exactly
  matches Diodes' suggested pad layout (X=2.50, Y=2.30, C=4.30, G=1.80, X1=6.80). Pad 1 is the
  cathode (standard diode footprint cathode band/silkscreen at pad 1 side); the package cathode
  band corresponds to pad 1. Height max 2.21 mm. **Accepted.**
- Application: unidirectional TVS from raw USB-C VBUS to GND (cathode to VBUS, anode to GND),
  protecting STUSB4500/BQ25890 and the connector against ESD/surge on the 9 V-capable PD rail.

### 7.9 Standard passives and height records

- The new 2.2 µF 0603 capacitor selection **KEMET C0603C225K4PACTU** uses the existing generic
  `Device:C` symbol and standard footprint `Capacitor_SMD:C_0603_1608Metric` (pads 1/2), height
  0.87 mm max. The new 22 Ω **Yageo RC0402FR-0722RL** and 8.2 kΩ **Yageo RC0402FR-078K2L** resistors
  use generic `Device:R` and standard `Resistor_SMD:R_0402_1005Metric` (pads 1/2). All other new
  decoupling/pull-up values use the already-selected 0402/0603 parts recorded in `decisions.md`
  §8.1/§9.2.
- All new parts' final heights are recorded in `rough-layout.md` §4.2; the tallest new part is the
  SMBJ12A at 2.21 mm (3.81 mm stack) and the vibrator motor body is 2.8 mm max (3.55 mm reference
  over spring contacts, 5.15 mm original conservative stack; Phase 6 adopted worst-case 5.30 mm (nominal 4.50 mm)). All remain below the 10 mm hard limit.

### 7.10 Final project-library audit (Rev 0.14)

All **64 project symbols** in `schematics/piphone.kicad_sym` were read back on 2026-12-21 after the new
symbols/footprints were added: no comma/space pin numbers; **61 symbols carry a Footprint property**,
each resolves to an existing library/footprint, and each symbol pin-number set matches its
footprint's unique pad-number set (with intended duplicated/multiple pads handled, e.g., SI7288DP
merged D pads, CM5 100-pin sets, and VC1027B200N's two outer pads tied to pin 1). The remaining 3
symbols are pre-existing unreferenced legacy symbols with no assigned Footprint property
(`Micro_SD_Card_Det2`, `Q_NMOS_GSD`, `Q_NPN_BEC`) and are not intended for the schematic. All new
custom footprint geometry was plotted and compared with the vendor drawings above. **Phase 1/G1
acceptance complete at Rev 0.14.**

---

## 8. Phase 2 POWER-sheet symbol additions and edits (Rev 0.15)

### 8.1 Battery protection IC — `BQ29702DSER`

- Reference: TI `BQ2970, BQ2971, BQ2972, BQ2973` datasheet SLUSBU9I (revised Aug 2024), Table 5-1
  and Figure 5-1 (DSE 6-pin WSON top view), and §9.2 Typical Application Figure 9-1. Pin map:
  **1 NC, 2 COUT, 3 DOUT, 4 VSS, 5 BAT, 6 V−**. Same DSE package/pinout as the previously accepted
  `BQ29700DSER`; BQ29702 differs only in factory-programmed thresholds (OVP 4.35 V, UVP 2.8 V,
  OCC −155 mV, OCD 160 mV, SCD 0.3 V).
- Symbol `piphone:BQ29702DSER` readback: 6 pins — pin 1 `NC` type `no_connect`, pin 2 `COUT`
  output, pin 3 `DOUT` output, pin 4 `VSS` power_in, pin 5 `BAT` power_in, pin 6 `V−` passive;
  value `BQ29702DSER`; fields MPN `BQ29702DSER`, Manufacturer `Texas Instruments`, DigiKey
  `296-39945-1-ND`. **Accepted.**
- Footprint standard `Package_SON:WSON-6_1.5x1.5mm_P0.5mm` read back with pads 1–6; matches the
  6 symbol pins exactly; standard KiCad land pattern already accepted for BQ29700. No custom
  footprint required. Height ≤0.8 mm (2.40 mm stack). **Accepted.**
- Schematic placement use: U5 in `power.kicad_sch`; NC pin flagged no-connect.

### 8.2 Charger inductor — `IHLP5050CEER1R0M01`

- Reference: Vishay Dale `IHLP-5050CE-01` datasheet Document 34105; part `IHLP5050CEER1R0M01`
  is 1.0 µH ±20%, DCR max 3.5 mΩ, saturation current 24 A, 3.5 mm max height, same 5050 CE-01
  package/land pattern as the accepted `IHLP5050CEER4R7M01` (the exact `piphone:IHLP-5050CE-01_4R7_exact`
  footprint implements the Vishay ≥0.68 µH land pattern: 3.0×3.3 mm pads, 14.605 mm outer span,
  8.605 mm inner gap).
- Symbol `piphone:IHLP5050CEER1R0M01` readback: 2 passive pins (1/2), value/MPN
  `IHLP5050CEER1R0M01`, Manufacturer `Vishay Dale`, DigiKey `541-1017-1-ND`. Footprint
  `piphone:IHLP-5050CE-01_4R7_exact` readback pads 1/2 match symbol pins. **Accepted.**
- Stock/lifecycle: DigiKey product page (observed 2026-12-21) In-Stock **879**, Active,
  `541-1017-1-ND` cut tape / `541-1017-2-ND` reel; recheck at BOM time. Used as L1 charger
  inductor; height 3.5 mm (5.10 mm stack).

### 8.3 Electrical-type-only symbol edits (physical pin maps unchanged)

- **`TPS55288RPMR` pin 26 (`VOUT`)**: `power_out` → `passive`. Pin 11 (`VOUT`) remains `power_out`
  and continues to drive the `MODEM_VIN` net; pin 26 physical pin/pad and `VOUT` name unchanged.
- **`TPS22965DSGR` pin 8 (`VOUT`)**: `power_out` → `passive`. Pin 7 (`VOUT`) remains `power_out`;
  pin 8 physical pin/pad and `VOUT` name unchanged.
- Reason: both symbols have two separately drawn `VOUT` pins that are tied together on the same
  output net; KiCad ERC `pin_to_pin` reported power-output-to-power-output errors. Changing one
  duplicate pin of each to `passive` preserves the electrical/physical pin map and leaves one
  `power_out` driver per rail. Both placed symbols (U13, U14) were refreshed with
  `update_symbols_from_library` (no pin moves); ERC then reported 0 errors. **Accepted at Rev 0.15.**

### 8.4 Phase 2 project-library audit (Rev 0.15)

`schematics/piphone.kicad_sym` now contains **66 symbols**: **63 carry Footprint properties** that resolve
and match their footprint pad-number sets, and the same 3 pre-existing unreferenced legacy symbols
(`Micro_SD_Card_Det2`, `Q_NMOS_GSD`, `Q_NPN_BEC`) have no Footprint property. No new custom
footprints were needed in Phase 2 (`BQ29702DSER` uses the standard WSON-6 footprint;
`IHLP5050CEER1R0M01` reuses the accepted IHLP-5050CE-01 exact footprint). The 162 placed POWER-sheet
components all use accepted symbols/footprints; no unaccepted part is placed. **Phase 2 library
acceptance complete at Rev 0.15.**

---

## 9. Phase 3 remaining-sheet symbol use and Rev 0.16 acceptance updates

### 9.1 CM5 connector electrical pin-type edit (physical pin map unchanged)

`CM5_Connector_A` in `schematics/piphone.kicad_sym` was edited through Copperpour `edit_symbol_pins` at
Rev 0.16 after the Phase 3 hierarchical ERC found two pin-type-only conflicts on the otherwise
correct CM5IO pin map:

- **Pin 78 `GPIO_VREF`:** `bidirectional` → **`power_in`**. `GPIO_VREF` is a supply input for the
  CM5 GPIO bank and is tied to `CM5_3V3` per the CM5 datasheet; battery/GPIO-bank supply semantics
  match `power_in`.
- **Pin 86 `CM5_3.3V`:** `power_out` → **`passive`**. Pin 84 remains `power_out`, so the
  `CM5_3V3` rail still has one power-output driver; pins 84/86 are the two parallel CM5 3.3 V
  output balls and are both wired to `CM5_3V3`. This follows the Phase 2 duplicate-VOUT pin-type
  precedent without changing electrical connectivity.

Readback: `CM5_Connector_A` still has **100 pins**, pin numbers/names/geometry unchanged, matching
the accepted footprint pad set; placed symbol **J3** on `cm5.kicad_sch` was refreshed from the
library with `update_symbols_from_library` (no pins moved). No other project-library symbol was
changed in Phase 3; the project library remains **66 symbols** (63 with resolving/matching
footprints and the same 3 legacy unreferenced symbols).

### 9.2 New standard-library part used in Phase 3 — `MCP23017-E/SS`

The CM5 GPIO bank (28 GPIOs total, with fixed I2C/UART/I2S/MCLK and direct control/interrupt
assignments) required a small I2C I/O expander for the slow power/charger/PD status and control
lines. **Microchip `MCP23017-E/SS`** was selected under SEL-1(a): DigiKey part
`MCP23017-E/SS-ND`, **5,508 In Stock**, **Active**, SSOP-28 5.30 mm body, observed 2026-12-22
(recheck at BOM per SEL-4). No new custom symbol or footprint was created:

- **Symbol:** standard KiCad `Interface_Expansion:MCP23017x-x-SS` (28 pins, value overridden to
  `MCP23017-E/SS`, with MPN/Manufacturer/DigiKey fields). Readback pin map: 1–8 `GPB0`–`GPB7`,
  9 `VDD`, 10 `VSS`, 11/14 `NC`, 12 `SCK`, 13 `SDA`, 15/16/17 `A0/A1/A2`, 18 `~{RESET}`,
  19 `INTB`, 20 `INTA`, 21–28 `GPA0`–`GPA7`.
- **Footprint:** standard KiCad `Package_SO:SSOP-28_5.3x10.2mm_P0.65mm`; readback
  **28 pads numbered 1–28**, pad set matches symbol pins exactly.
- **Known symbol quirk / ERC handling:** GPA7 (pin 28) and GPB7 (pin 8) are typed `output` in the
  KiCad library symbol although they are bidirectional GPIOs on the part. Pin 28 receives
  `MCP9808 ALERT` (`TEMP_ALRT_N`) through a **100 Ω series resistor R95** (`MCP_TEMP_ALRT`), which
  provides net separation and ESD/protection and avoids an output-to-output ERC error; pin 8 drives
  only the passive `RAK_RESET_N` pull-up/reset line.
- **Height:** 2.00 mm max per Microchip 28-lead SSOP package drawing (3.60 mm stack on 1.6 mm PCB);
  recorded in `rough-layout.md` Rev 4.3 §4.2.
- **Use:** U15 on `cm5.kicad_sch`, I2C address `0x20` (A0/A1/A2 grounded), VDD from `3V3_PERIPH`,
  0.1 µF + 1 µF decoupling, `~{RESET}` 10 kΩ pull-up + 0.1 µF, `INTA` to CM5 GPIO22 with 10 kΩ
  pull-up, `INTB` no-connect. **Accepted at Rev 0.16.**

### 9.3 New passive value used in Phase 3

- **2.2 Ω 0402 resistor** — Yageo **`RC0402JR-072R2L`**, 2.2 Ω ±5% 1/16 W 0402, active DigiKey
  **48,716 In Stock** (`311-2.2JRCT-ND`) observed 2026-12-22. Used only as **R76** in series with
  the SIM8260G-M2 `VIO_1V8` pin 65 output (`MODEM_VIO_RAW` → `MODEM_1V8`), per SIMCom V1.11
  §3.16/Table 14 recommendation; generic `Device:R` and `Resistor_SMD:R_0402_1005Metric` (already
  accepted). All other Phase 3 passives use values/MPNs already selected in Phase 1/2; **R96** is
  the already-selected 0 Ω `RC0402JR-070RL` used to strap BMP581 SDO low without tying the
  bidirectional SDO pin directly to a power-output flag. Recheck stock at BOM per SEL-4.

### 9.4 Reused accepted parts and Phase 3 placement audit

All Phase 3 components use symbols/footprints already accepted in §§1–8 or the standard
`MCP23017-E/SS` record above: `USBLC6-2SC6` (U22/U25/U34), `TPD4E05U06DQAR` (U23/U24),
`TS3USB221ARSER` (U19/U28/U29/U30), `TXS0108EPWR` (U21), `TLV320AIC3204IRHBT` (U26),
`PAM8302AASCR` (U27), `DRV2605LDGSR` (U33), `BNO086` (U16), `VCNL4040M3OE` (U17),
`BMP581` (U18), `CMM-2718AB-38308-TR` (U31/U32), `Tensility_54-00177` (J12),
`PUI_AR01232MS-SC12-WP-2-R` (SPK1), `CMS-150803-088S-X8` (SPK2), `Vybronics_VC1027B200N` (M1),
`E-Switch_TL3340AF160QG` (SW2–SW4), `USB2244I-AEZG-06-TR` (U20), `TSX-3225_24.0000MF15V-C0` (Y1),
`ATTEND_123A-30M00`/`30B00` + `123A-30L1` (J5/J7/H1/H2), `ATTEND_119A-40A00-R02` +
`119A-LATCH-40` (J9/H3), `Hirose_FH12-22S-0.5SH_55` (J10), `Harwin_M20-8890345` (J11),
`Hirose_DM3AT-SF-PEJM5` (J6), `JAE_SF72S006VBDR2500` (J8), `AO3400A` (Q14–Q16), CM5 connectors
J3/J4, and the selected generic 0402/0603/0805/1210 passives. The exported Phase 3 netlist reports
**333 components, 0 missing footprints**; all 171 Phase 3 component placements were made through
Copperpour and verified by saved-file readback, root ERC, connectivity checks, and rendered sheets.
**Phase 3 library/symbol audit complete at Rev 0.16.**

### 9.5 Phase 4 additions and freeze audit (Rev 0.17)

Phase 4 added only four standard passive instances using already-accepted generic `Device:R` /
`Device:C` symbols, verified footprints, and previously selected MPNs/Manufacturers: **C158**
100 nF 0402 (`GRM155R71C104KA88J`, Murata) on U25 `USBLC6-2SC6` VBUS; **R97/R98** 4.7 kΩ 0402
(`RC0402FR-7W4K7L`, YAGEO) display I2C pull-ups; **C159** 10 µF 0805 (`GRM21BR61E106KA73L`,
Murata) on +1V8. No symbol or footprint library definition was changed in Phase 4; `schematics/piphone.kicad_sym`
remains **66 symbols**, no unaccepted custom part is placed, and all 337 schematic components have
resolving footprints and MPN/Manufacturer fields (see `phase4-schematic-review.md` and
`evidence/phase4/phase4-bom.csv`). Schematic frozen at Rev 0.17. **Phase 4 library/symbol review complete at
Rev 0.17.**

---

## 10. Phase 5 PCB footprint compatibility and mechanical additions (Rev 0.18)

All changes below were made through Copperpour library/schematic/PCB tools and read back; they are
versioned deltas to the frozen Rev 0.17 schematic/library and preserve the electrical pin maps,
accepted packages, and vendor land patterns. They were required to complete Phase 5 PCB creation
and Specctra routing/DRC workflow.

### 10.1 Closed-outline polygon mitigation for WSON-6 / Texas UQFN-10 (`U5`, `U19`, `U28–U30`)

KiCad 10.0.9 debug builds asserted in `SHAPE_POLY_SET::AddOutline()` while adding PCM footprints
whose standard `fp_poly` pin-1 marker repeated its first point as the last vertex. Project-local
copies were authored with identical pads, courtyard, silkscreen, fabrication geometry and 3D model,
with the pin-1 `fp_poly` expressed as a closed three-unique-vertex polygon:

- `piphone:WSON-6_1.5x1.5mm_P0.5mm_clean` (replaces `Package_SON:WSON-6_1.5x1.5mm_P0.5mm` on
  U5 BQ29702DSER): 6 SMD pads matching the standard land pattern; pad/courtyard graphics read
  back equal except the duplicate closing vertex.
- `piphone:Texas_UQFN-10_1.5x2mm_P0.5mm_clean` (replaces
  `Package_DFN_QFN:Texas_UQFN-10_1.5x2mm_P0.5mm` on U19/U28/U29/U30 TS3USB221ARSER): 10 SMD pads
  matching the standard land pattern; graphics read back equal except the duplicate closing vertex.

The project symbols `BQ29702DSER` and `TS3USB221ARSER`, the five placed schematic instances, and the
synced PCB footprints were updated through Copperpour. Schematic-to-PCB sync subsequently completed
for all footprints without the assertion dialog.

### 10.2 microSD socket J6 (`Hirose_DM3AT-SF-PEJM5`)

The standard KiCad `Connector_Card:microSD_HC_Hirose_DM3AT-SF-PEJM5` footprint contains five embedded
F.Cu keepout zones which the Specctra DSN exporter rejects. Project-local
`piphone:microSD_HC_Hirose_DM3AT-SF-PEJM5_clean` was created with **identical 14 pads (1–10 + 4×SH),
silkscreen, fab, courtyard and 3D model** and no embedded zones; symbol
`Hirose_DM3AT-SF-PEJM5`, schematic J6, and the synced PCB footprint were updated through Copperpour
(placement and rotation preserved). The five equivalent F.Cu keepout rectangles are implemented as
board rule areas `MICROSD_KEEPOUT_1..5` at J6's placed position/rotation; DRC verifies no tracks, vias
or pours intrude. The footprint remains otherwise identical to the accepted Phase 1 footprint.

### 10.3 MEMS microphones U31/U32 (`CMM-2718AB-38308-TR`)

Project-local `piphone:MIC-SMD_CMM-2718AB-38308-TR_clean` retains the φ0.50 acoustic NPTH port and
signal/VDD pads 1–3 exactly, and replaces the single custom segmented GND arc-ring pad 4 with four
standard SMD rectangular pads all numbered `4` on the same ring radius r = 0.575 mm:
0.70 × 0.25 mm pads at (0, ±0.575) and 0.25 × 0.70 mm pads at (±0.575, 0). This preserves the
segmented ground-ring solder/EMI function and acoustic port while eliminating the custom pad shape
that the Specctra DSN exporter cannot carry. Symbol `CMM-2718AB-38308-TR`, schematic U31/U32 and the
synced PCB footprints were updated through Copperpour; unique pad numbers remain 1–4 and pad nets
remain MIC1/MIC2_OUT, GND, MICx_VDD, GND. Height, body envelope, courtyard, silkscreen and fab remain
per the accepted footprint. **Versioned Phase 5 delta.**

### 10.4 Mini-PCIe second latch H9 (`119A-LATCH-40`)

The selected ATTEND `119A-LATCH-40` dual-latch arrangement uses two latch pieces at the card far
edge (24.20 mm pitch per the ATTEND drawing). Schematic only contained H3, so mechanical 0-pin symbol
`piphone:ATTEND_119A-LATCH-40` was added as **H9** on `meshtastic.kicad_sch` through Copperpour with
the accepted footprint `piphone:ATTEND_119A-LATCH-40_mPCIe_Latch_H4.0` and inherited MPN/Manufacturer/
DigiKey/Datasheet/Description fields. H3 and H9 are placed at the RAK19713 card far-edge corners;
schematic component count is now **338** (337 electrical + 1 mechanical latch; plus 5 board-only
MNT-1 mounting holes = 343 PCB footprints). **Versioned Phase 5 addition.**

### 10.5 USB-C J1

J1 uses the accepted `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`
footprint in the final board (identical 22 pads, including the four oval-drill shield slots and the
3D model). During SES routing only, a temporary project footprint copy with round 0.6 mm shield drill
holes was used to satisfy the Specctra exporter's restriction on oval drills; the symbol/schematic
and final PCB footprint were restored to the exact accepted standard footprint afterwards through
Copperpour and verified by read-back; final board readback is
`Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`. The final design does
not reference the temporary copy. Final embedded symbol caches for J1/J6/U31/U32 were refreshed
through Copperpour from `schematics/piphone.kicad_sym`, and final ERC reports 0 errors / 9 benign
rail-alias warnings with no `lib_symbol_mismatch` finding. **Phase 5 library/symbol audit
complete at Rev 0.18.**


---

## 11. Phase 6 manufacturing-hardening additions and modified footprints (Rev 0.20)

All Phase 6 library/schematic/board changes were made through Copperpour and verified by readback,
netlist/board pad comparison, ERC and DRC. Test-point pads TP1–TP56 use KiCad standard
`TestPoint` symbols/footprints (`TestPoint:TestPoint_Pad_D1.5mm` / `D1.0mm`, bare top-side pads)
with no custom footprint geometry; they are excluded from BOM/placement and have no paste or mask
features beyond the standard pad. The new/changed custom or package-sensitive parts are recorded
below.

### 11.1 USB-C host-mode CC switch U35 — `ADG1436YRUZ`

- Reference: Analog Devices **ADG1436** data sheet Rev. B, Figure 3 **TSSOP top view**, Table 6
  pin function descriptions and **Table 7 truth table**; ADG1436YRUZ is the 16-lead TSSOP package
  (the LFCSP has an exposed pad; TSSOP does not). Pin functions read from the vendor drawing:
  **1 IN1, 2 S1A, 3 D1, 4 S1B, 5 VSS, 6 GND, 7 NC, 8 NC, 9 IN2, 10 S2A, 11 D2, 12 S2B, 13 VDD,
  14 NC, 15 NC, 16 NC**. ADG1436 truth table (Rev. B Table 7): **INx=0 → SxA off, SxB on;
  INx=1 → SxA on, SxB off** (break-before-make; TSSOP has no EN pin). With S1A/S2A wired to
  R99/R100 22 kΩ Rp and S1B/S2B unconnected, `HOST_GATE_DRV=1` (IN=1) connects Rp and 0
  disconnects it. **STUSB4500 reset-state evidence:** DS12499 Rev 8 §2.2.1 states verbatim
  “CC1 and CC2 are HiZ during reset”; the dead-battery CC1DB/CC2DB path during reset remains a
  Phase 7 bench-verification item. Board/live netlist mapping and DRC verify the U35/Q14/U2/U3
  connections against this polarity.
- Symbol `piphone:ADG1436YRUZ` in `schematics/piphone.kicad_sym`: readback 16 pins with the exact
  above numbers/names and pin types (IN1/IN2 input, S1A/D1/S1B/S2A/D2/S2B passive, VSS/GND/VDD
  power_in, pins 7/8/14–16 no_connect); body rectangle 15.24 × 22.86 mm, one unit, no alternate
  body. Symbol properties name MPN `ADG1436YRUZ`, Manufacturer `Analog Devices Inc.`, DigiKey
  `505-ADG1436YRUZ-ND`, LCSC `C579027`, Datasheet ADI URL.
- Footprint `Package_SO:TSSOP-16_4.4x5mm_P0.65mm` (standard KiCad footprint, no custom land
  pattern): readback 16 SMD pads on F.Cu/F.Mask/F.Paste, pitch 0.65 mm, pad size 1.475 × 0.40 mm,
  pin 1 top-left; board placement U35 at (8.0, 128.0) rot 0°, pad 1 (5.138, 125.725), pads 1–8
  left column, pads 9–16 right column, no exposed pad. Rendered/plotted inspection: production
  front/back renders and Fabrication drawing include U35 at the lower-left; pad/copper readback
  confirms pads 3/11 on `USB_CC1`/`USB_CC2`, pads 2/10 on `/POWER/USB_CC1_HOST`/`USB_CC2_HOST`,
  pads 1/9 on `HOST_GATE_DRV`, pad 13 `USB_VBUS`, pads 5/6 `GND`, pads 4/12 unconnected
  (intentional S1B/S2B NC). **Accepted for Rev 0.20.**

### 11.2 Haptic motor M1 — `piphone:Vybronics_VC1027B200N_contacts` (modified)

- Reference: Vybronics `VC1027B200N` drawing No. 11/11 and pin/contact geometry (outer contact
  pads at ±2.05 mm, center contact pad at 0; 3.0 mm height; 5.4 mm overall contact span).
- Footprint readback: 3 SMD pads at board placement M1 (42.0, 180.0) rot 0° on F.Cu; two outer
  pads both numbered `1` at x=39.95 and x=44.05 (1.3 × 3.0 mm, net `/CM5/HAPTIC_P`), one center pad
  `2` at (42.0,180.0) (1.8 × 3.0 mm, net `/CM5/HAPTIC_N`); pad layer set is **F.Cu + F.Mask only
  (no F.Paste)**; F.Fab circle/polygon package outline retained; no exposed pad. The duplicate
  pad-1 numbers are intentional for the two symmetric spring-contact lands. Plotted/readback
  inspection: production front/back renders show the three gold lands; Gerber F.Paste contains no
  flashes at M1; board DRC/ERC clean; M1 excluded from POS and installed manually per
  `m1-retainer-specification.md`. **Accepted for Rev 0.20.**

### 11.3 Barometer U18 — `piphone:Bosch_LGA-10_2x2_BMP581_exact` (modified)

- Reference: Bosch BMP581 data sheet LGA-10 2.0 × 2.0 mm package drawing and §8.2 land-pattern/
  vent recommendations; top view, pin 1 index top-left of the package.
- Footprint readback: 10 SMD pads with sizes 0.325 × 0.30 or 0.30 × 0.325 mm around the body
  (pad positions 1–10 as previously accepted), all F.Cu/F.Mask/F.Paste; no exposed pad; board
  placement U18 at (52.8, 3.0) rot 0°, F.Cu. Modified F.Mask central square is **1.16 × 1.16 mm
  local (±0.58 mm)** (stroke 0.01 mm; board absolute x 52.22..53.38, y 2.42..3.58; 20 µm nominal
  clearance to adjacent pad mask edges). Board copper check after revision: no filled copper pour
  inside the 2.0 × 2.0 mm body on any copper layer; only the 10 pad landings plus radial fan-out
  tracks remain, with the under-body via removed. Readback/plotted inspection: F.Mask Gerber shows
  the single central opening; production render/board readback shows U18 at the top edge; central
  vent path remains a Phase 7 enclosure item. **Accepted for Rev 0.20.**

### 11.4 Passive value change R51 (not a library change)

R51 uses the already-accepted standard `Device:R` / `Resistor_SMD:R_0402_1005Metric`; its value
changed from 10 kΩ to **1 kΩ** (`RC0402FR-071KL`, YAGEO, DigiKey `311-1.00KLRCT-ND`) to provide
strong pull-up on the hardware-gated host-enable node. BOM grouping updates automatically; no
symbol/footprint acceptance change is required.

**Phase 6 library/symbol audit complete at Rev 0.20; G6 remains pending fresh independent re-audit.**
