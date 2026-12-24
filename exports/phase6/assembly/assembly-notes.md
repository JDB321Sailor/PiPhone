# PiPhone carrier PCB — assembly, bring-up, and handling notes (Phase 6, Rev 0.20)

**Applies to:** `piphone.kicad_pcb` (Rev 0.20, saved board SHA-256
`69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`).
**Scope:** level of the carrier PCB assembly (all carrier-mounted parts, including J2 XT30 and
the mechanical latches). Installation of the CM5, SIM8260G-M2 modem, RAK19713 LoRa card, battery
pack, display, SIM, microSD, M.2 SSD, and antennas is a separate device-installation operation
documented here for orientation and illustrated in the package renders; those devices are **not**
part of the PCB assembly BOM/POS.

## 1. General assembly order (top side only)

All SMT component footprints are on the top side (**F.Cu**). There are no bottom-side fitted SMT
components. Assemble in this order unless the assembly house's process engineering approves an
equivalent sequence:

1. **Stencil / paste print** using `gerbers/piphone-F_Paste.gbr`; **do not** print paste on M1
   contact pads or any TP pad (none have paste apertures).
2. **SMT reflow** all top-side SMD parts (CM5 connectors J3/J4, M.2/mini-PCIe sockets J5/J7/J9,
   FFC/headers, ICs, passives, ESD, connectors, test-point footprints have no parts).
   - **M1 `Vybronics VC1027B200N` is NOT reflowed/soldered.** Its spring contacts must rest on
     the ENIG gold pads; install manually per `m1-retainer-specification.md` after reflow/cleaning.
3. **Through-hole / selective soldering:** J2 `AMASS XT30PW-M20.G.Y` (battery connector) and the
   through-hole retention posts of J1 USB-C and H1/H2 latches (where applicable) are soldered on
   the top side, then **trim bottom-side leads to ≤1.00 mm** maximum beyond the PCB bottom face
   (PLT-4). Record actual trim in the traveler. H3/H9 are **NPTH locating/latch fasteners with no plated pads** (mechanical locating pegs/hardware, not soldered leads); install/engage per case/card assembly.
4. **Cleaning:** flux-clean per normal SMT practice; pay particular attention to:
   - **U18 BMP581**: keep the central solder-mask opening clean and free of flux, solder balls or
     residue; do not apply conformal coating over the vent path (see `fabrication-notes.md` §4).
   - **M1 gold contact pads**: clean and free of solder/flux; do not solder.
   - **J10 FFC / J11 power header / J2 XT30**: no solder bridges; verify pin 2 of J11 remains
     present-but-NC per the approved cable architecture.
5. **Inspection:** AOI/manual inspection, especially fine-pitch J3/J4/J5/J7/J9, U2 STUSB4500,
   U8/U13 power converters, U35 ADG1436 CC switch, R99/R100, ESD arrays, and the two new test-point
   pairs TP55/TP56.
6. **STUSB4500 NVM provisioning gate** (mandatory before any >5 V-capable source is connected):
   perform `stusb4500-nvm-provisioning.md` using a 5 V-only fixture and record NVM readback.
7. **Bring-up / test-point check** (see §3), then package as a bare/assembled carrier module with
   the device installation instructions.

## 2. Critical component handling notes

### 2.1 STUSB4500 U2 and USB-C host/device role (Phase 6, corrected after second audit)

- U2 pin 6 `RESET` is **active high**. It is driven by the gated host-enable net
  `HOST_GATE_DRV`, not directly by the CM5 request label `USB_HOST_EN`.
- **Accurate role topology:** **U35 `ADG1436YRUZ`** (TSSOP-16, powered from `USB_VBUS`, local
  C160 100 nF) has D1/D2 on the connector `USB_CC1/2` bus (with U1 ESD and U2 CC/CCDB), S1A/S2A
  on the `R99/R100` **22 kΩ 1% Rp** pull-ups to `USB_VBUS`, and **S1B/S2B intentionally
  no-connect**. The **STUSB4500 U2** `CC1/CC2` and dead-battery `CC1DB/CC2DB` pins remain
  directly on the connector CC bus for sink/dead-battery/PD operation; STUSB4500 datasheet
  DS12499 Rev 8 §2.2.1 states `CC1/CC2` are Hi-Z during active-high reset. U35 thus connects or
  disconnects the Rp pull-ups; U2 reset removes the sink CC terminations while host mode is
  active.
- **Hardware host-enable interlock (second-audit correction):** raw `USB_HOST_EN` from CM5
  (TP30/J3 pin44/R12/R51 pin1) is only a request. ADG1436 truth table (Rev B Table 7):
  INx=1 → SxA on/SxB off; INx=0 → SxA off/SxB on; because S1A/S2A are Rp and S1B/S2B are NC,
  HOST_GATE_DRV=1 selects Rp. Q12/Q13 form the source-attach lockout from
  `PD_ATTACH_N`: when a source is attached (`PD_ATTACH_N` low), Q12/Q13 pull `HOST_GATE_DRV` low.
  `HOST_GATE_DRV` drives **Q4 gate (host back-to-back P-FETs), U3 EN, U35 IN1/IN2, Q14 gate
  (`USB_OTG_ID` inverter) and U2 RESET** together. R51 is **1 kΩ** from raw `USB_HOST_EN` to `HOST_GATE_DRV` against R5 10 kΩ +
  R52 100 kΩ pulldowns (≈2.97 V high). Therefore host mode (Rp on CC + host 5 V + U2 sink CC
  Hi-Z) can assert only when the CM5 requests host AND no source is already attached; a source
  already attached forces U2 sink mode active, U35 Rp off, U3/host FETs off. Do not bypass or
  rework this gate. **Limit:** a source plugged in *after* host mode is active cannot be detected
  because U2 CC is Hi-Z and only Rp is presented; firmware must deassert `USB_HOST_EN` and return
  to sink before connecting a charger/source. A compliant source seeing Rp should not assert VBUS;
  contention/backfeed with an always-on legacy 5 V source remains a Phase 7 bench test. Host
  power-up sequencing (HOST_GATE_DRV/IN/RESET from +3V3 while USB_VBUS starts at 0 V) is also a
  Phase 7 bench-verification item.
- **At `HOST_GATE_DRV=1`** (requested host, no source): U35 connects CC1/CC2 to the 22 kΩ Rp
  pull-ups to `USB_VBUS` (S1A/S2A; host/DFP 1.5 A advertisement), U3 and Q2/Q3 source host 5 V,
  and U2 is held in reset with CC Hi-Z. **At `HOST_GATE_DRV=0`:** U35 S1B/S2B are NC so Rp is
  disconnected; U2 is not reset and owns the CC bus as PD sink/dead-battery; U3 and host FETs
  are off.
- **R99/R100 are Rp pull-ups to `USB_VBUS` (22 kΩ, 1%), never pull-downs.** Do not connect
  U35 S1B/S2B to anything. Confirm U35 orientation and R99/R100/R51 values at assembly
  inspection.
- CM5 CC1/CC2 pins 94/96 are routed only to test points **TP55/TP56**
  (`/CM5/{slash}CM5{slash}CC1` and `...CC2`) and are **not** connected to the USB-C CC bus.
  They are for Phase 7 role/software diagnostics, not for driving the USB-C CC pins. TP30 is
  the raw CM5 `USB_HOST_EN` request; `HOST_GATE_DRV` can be probed at U3 pin 3 / U35 pin 1 /
  U2 pin 6 / Q4 pin 1.
- **Do not connect a USB-C PD source capable of >5 V** until NVM programming/readback is complete
  (see `stusb4500-nvm-provisioning.md`). The board-level TVS D1 is rated 12 V standoff; the
  intended PD contract is 9 V/3 A maximum. Host/device role switching, backfeed protection and
  STUSB4500 CC Hi-Z behavior still require Phase 7 bench verification; no hardware test has been
  performed.

### 2.2 TPS55288 modem supply U13 — mandatory I2C/firmware configuration

- U13 `TPS55288` is an I2C-controlled buck-boost converter for `VBAT_MODEM`. Its power-on default
  output is not the required 3.794 V modem rail; firmware must configure it before enabling the
  modem load path.
- Required boot/firmware sequence (Phase 7 software; not part of this PCB package): configure
  TPS55288 I2C output voltage/current limit for **3.794 V nominal (3.135–4.4 V VBAT_MODEM window),
  3 A class**, then enable U14 load switch and modem; verify `MODEM_PWR_EN`,
  `MODEM_FULL_CARD_POWER_OFF`, `MODEM_RESET_CTRL`, `MODEM_WOWWAN_N`/`W_DISABLE1#` states at
  TP47–TP50 and TP51–TP53. Never enable the modem from an unconfigured default rail. See
  `power-firmware-requirements.md`.

### 2.3 U18 BMP581 barometer

- Keep the central exposed solder-mask opening (1.16 × 1.16 mm, local ±0.58 mm) free of solder
  mask, flux, cleaning residues, adhesives and conformal coating; the rest of the package body
  remains solder-masked. Do not place any via, copper pour or non-fan-out trace under the
  package body beyond the pad landings/radial fan-out tracks (the saved PCB has a full-body
  all-copper-layer pour keepout x 51.78..53.82, y 1.98..4.02; zero filled copper inside the
  body on refill readback).
- The package vent must communicate with ambient air in the enclosure; the enclosure vent design
  remains a Phase 7 mechanical integration check (cannot be verified on the bare carrier).

### 2.4 M1 haptics

- Spring-contact coin motor; **never solder or reflow**. Use ENIG gold pads (specified in
  `fabrication-notes.md`) and install with the specified housing pocket/retainer per
  `m1-retainer-specification.md`.

### 2.5 Side switches SW1–SW4 (right-angle side-actuated orientation)

- SW1–SW4 are **E-Switch `TL3340AF160QG` right-angle side-actuated tactile switches** (not
  top-actuated pushbuttons). The board footprints are placed at x=115.9, y=60 (SW3 vol-up),
  71 (SW4 vol-down), 82 (SW1 lock/power), 93 (SW2 boot/recovery) at rotation **-90° (270°)** so
  the actuator/plunger faces **+X toward the right board edge** (actuator face x≈117.7, 0.3 mm
  inside board edge x=118) for the separate case's right-edge side buttons. Signal pads are at
  x=116.8 (pad 2) with GND pads/pin 1/3 at the same x; MP hold-down pads at x=114.85.
- Verify orientation before reflow/assembly: actuator barrels point right (toward the board
  edge), not upward/top-facing and not inward/left. The 2026-12-24 correction rotated the
  previous 90° placement by 180°; do not build from an older orientation. Separate case side
  button alignment, travel and actuation force are checked in the separate case project/Phase 7.

### 2.6 Display / battery / connectors

- J10 is the 22-pin 0.5 mm FFC receptacle for the official 22-to-15 standard–mini display FFC
  (bottom contacts). J11 is the right-angle 3-position power header: pin 1 = `+5V_SYS`, pin 2 =
  NC/present-but-NC, pin 3 = `GND`; preserve the official cable (do not rewire or substitute
  3.3 V).
- J2 XT30 `XT30PW-M20.G.Y` is top-side at the battery cutout edge, facing the cell; mate with the
  factory XT30U-F plug on the stock BatterySpace pack (do not reterminate the pack).

## 3. Bring-up test points and minimal-population check

The 56 top-side test points are documented in `../assembly/piphone-testpoint-map.csv`,
`../assembly/piphone-testpoint-map.png`, and `../../docs/testpoint-map.md`. Before installing the
CM5/modem/RAK/SSD cards, verify with power off:

- continuity/short checks on the battery/PD rails (`BAT_PACK_P/N`, `VSYS`, `USB_VBUS`,
  `+5V_SYS`, `+3V3`, `+1V8`, `VBAT_MODEM`, `MODEM_VIN`, `CM5_3V3`, `3V3_PERIPH`, `3V3_CODEC`,
  `MODEM_1V8`),
- CM5 control signals (`PWR_HOLD`, `PWR_BUTTON_N`, `PWR_EN`, `LATCH_G`, `HOLD_B`, `BOOT_N`,
  `USB_OTG_ID`, volume keys, UART4),
- device/status/control signals (PD ATTACH/POWER_OK/ALERT, charger/fuel/temp alerts, host enable
  and fault, modem/RAK resets and control, SD card detect, sensor interrupts, haptic/speaker/
  codec/jack/USB mux, U35/CC pins TP55/TP56).

Minimal-population bring-up (only stock battery, CM5 with microSD if Lite, and display connected;
M.2 modem/SSD and RAK card absent) is verified at the schematic/PCB connectivity level only; no
physical boot/display/functional test has been performed. Phase 7 hardware testing remains
required and unavailable as of this package. See `../../docs/phase6-manufacturing-review.md`.

## 4. Installed-device orientation and separate-case antenna handoff (not part of PCB assembly)

The installed-device renders and mechanical audit show: CM5 on J3/J4; SIM8260G-M2 modem in J7
with ANT0–ANT3 MHF4L cables (150 mm) originating at the modem card connectors, routed through the
top R3 notch, and dressed in the case recess; M.2 2230 SSD in J5; RAK19713 in J9 with LoRa
0.81 mm low-profile U.FL cable (250 mm) originating at the RAK19713 LoRa port and routed through
the left R3 notch; battery in the cutout with factory XT30U-F plug mated to J2; SIM in J8;
microSD in J6; display FFC and power cable connected and extending to the Touch Display 2
(display body not shown).

Antennas are installed by the separate case/device integration into the **non-conductive case
recess beneath the PCB** with a **≥0.1 mm insulating film or air gap** to the PCB back; see
`antenna-and-case-installation.md`. **User direction 2026-12-24:** antennas may lie over the
battery cutout region; the controlling placement requirement is to clear all **five MNT-1
mounting screw holes H4–H8**. Current handoff layout: ANT0–ANT2 vertical columns
x38–58/60–80/82–102, y87–177 (top feeds at (48,87)/(70,87)/(92,87)); AANI ANT3 horizontal top row
x0–119,y21–40 (assumed right feed (118.5,30.5)); LoRa horizontal x0–110,y59.9–80.9 (left feed
(0,70.4) at left notch). All five mounting holes clear (≥5 mm; min 6.0 mm at H8/ANT2).
Residual LoRa overlap with two J7 NPTH socket locating-peg holes is documented; provide
≥1.2 mm recess/insulation there. **PiPhone case design and fabrication (including side-button
details, recess geometry, display/antenna mounting and DIM-6 case envelope) are a separate
function/project**; this carrier package supplies interface coordinates/requirements only.
