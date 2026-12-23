# PiPhone — Phase 4 Schematic Review, Export, Traceability, and Freeze

**Status:** Phase 4 work complete — design record **Rev 0.17** (2026-12-22); `requirements.md` **Rev 1.4**; schematic **frozen** pending user approval to begin PCB creation (Phase 5). **G4 technical conditions are met; final G4 approval / permission to begin Phase 5 is requested from the user.** No PCB edits, ordering, fabrication, or Phase 5 work was started.

**Evidence files (saved in project directory):**
- `evidence/phase4/phase4-netlist.net` — root hierarchy netlist generated from saved schematics through Copperpour/kicad-cli
- `evidence/phase4/phase4-bom.csv` — 337-row component BOM (Reference, Value, Footprint, MPN, Manufacturer, DigiKey, Datasheet)
- `evidence/phase4/phase4-erc.json` — root `schematics/piphone.kicad_sch` ERC result (0 errors, 9 reviewed warnings)
- `evidence/phase4/phase4-design-review.json` — schematic design-review audit summary (0 errors, 5 reviewed heuristic warnings, 5 informational test-point notes)
- `evidence/phase4/phase4-readability.json` — page-fit/overlap summary and disposition
- This review/traceability record

---

## 1. ERC and connectivity checks

- **Root ERC (`evidence/phase4/phase4-erc.json`):** **0 errors, 9 warnings**, all of rule `multiple_net_names`. Every warning is at one of the per-sheet `GND`/`GND_S`, `+3V3`/`+3V3_S`, or `+1V8`/`+1V8_S` anchor points where a compact local-label rail alias is intentionally tied to the stock power symbol at the sheet's decoupling-cap anchor. KiCad resolves the netlist to `GND`, `+3V3`, and `+1V8`; there are no electrical warnings or errors. **Disposition:** reviewed and accepted as benign rail-alias naming; no schematic connectivity change required.
- **Connectivity:** `validate_component_connections` — `valid: true`, unconnected count 0; `find_single_pin_nets` — 0; `find_shorted_nets` — 0; `find_orphan_items` — 0; `annotate_schematic` hierarchy dry-run previously confirmed 0 unannotated/duplicates (references remain unique across 337 components).
- **Connectivity/ERC changes made in Phase 4:** no errors were present to fix; the Phase 4 audit additions were decoupling/pull-up/bulk-cap improvements listed in §3.2 below.

## 2. Schematic readability checks

- `check_schematic_page_fit`: **0 findings on all eight child sheets** (`power`, `cm5`, `usb_data`, `storage`, `modem_5g`, `meshtastic`, `display`, `audio`). No content outside the drawing frame/title block.
- `check_schematic_overlaps`: field autoplace was applied through Copperpour on `power`, `cm5`, `storage`, `modem_5g`, `meshtastic`, `display`, and `audio`, reducing field collisions substantially (e.g., CM5 73→28, modem 19→9, audio 24→15; totals recorded in `evidence/phase4/phase4-readability.json`). Remaining items are readability-only:
  - text overlaps between adjacent labels/pin text on dense 2.54 mm-pitch connector/IC pins and selected small passive reference/value text;
  - one wire/body overlap per grounded/rail anchor power-symbol body on the vertical label stub at the intentional `GND_S`/`+3V3_S`/`+1V8_S` tie;
  - a few power-symbol/label text collisions on POWER sheet dense labels.
  No electrical overlaps, no shorted items, no symbol-body clashes, and no page-fit defects. **Disposition:** reviewed; benign cosmetic items only; optional final cosmetic polish can be done if desired without changing connectivity.

## 3. Netlist and BOM inspection

### 3.1 Final exported counts and checks

- **337 components**, 337 unique references; **239 non-unconnected nets**; **223 intentional no-connect pins**; **0 single-pin non-unconnected nets**; **0 missing/unresolved footprints** in the netlist (all footprint paths resolve to `schematics/piphone.pretty` or `/usr/share/kicad/footprints`); **0 missing MPN fields** after Phase 4 enrichment; **0 duplicates** across references and no unintended single-pin nets.
- **Component-class breakdown (phase 3/4 baseline + Phase 4 additions):** 337 total = 162 POWER-sheet components + 171 Phase 3 components + 4 Phase 4 standard passives (C158, C159, R97, R98). All active components carry accepted symbols/footprints and MPN/Manufacturer fields; all generic 0402/0603/0805/1210 `Device:R`/`Device:C` instances now carry the exact selected MPN and Manufacturer rather than blank fields.
- **Value normalization:** Phase 3 `0.1uF` capacitor values were normalized to `100nF` with the selected Murata `GRM155R71C104KA88J` MPN, matching POWER-sheet notation and consolidating the BOM.
- **BOM package/suffix checks:** reviewed unique Value/Footprint/MPN/Manufacturer groups against `decisions.md` §7–§11 and `symbol-pins.md`. Selected MPNs and package suffixes are consistent (including BQ29702DSER, IHLP5050CEER1R0M01/4R7M01, TPS55288RPMR, TPS22965DSGR, USB2244I-AEZG-06-TR, TLV320AIC3204IRHBT, TXS0108EPWR, TS3USB221ARSER, MCP23017-E/SS, MCP9808T-E/MS, MAX17048G+T10, SIM8266/RAK/ATTEND/Molex/Hirose/Harwin/Tensility/Same Sky/PUI/Vybronics parts as listed in the ledger). No wrong package suffix or missing footprint was found. DigiKey order numbers/datasheets are not populated for every generic passive; exact distributor part numbers, stock, and lifecycle remain subject to the required SEL-4 BOM-time recheck before any order.
- **BOM uniqueness/scope check:** 333 pre-Phase-4 components plus C158/C159/R97/R98 = 337; `evidence/phase4/phase4-bom.csv` has 337 rows with no blank Reference, Value, Footprint, MPN, or Manufacturer.

### 3.2 Phase 4 schematic changes (versioned Rev 0.17)

All changes were made through Copperpour and recorded in `changelog.md`:

1. **Requested requirements clarifications recorded in `requirements.md` Rev 1.4:** onboard RF connectors on the modem and RAK19713 cards satisfy the carrier antenna connection point; the carrier shall provide cable routing/exit clearance from the card connectors to the PCB edge in layout (MOD-5, MSH-1). No indicator LEDs are required; all indications are on the PiPhone screen and all carrier status/sensor data shall be routed to the CM5 (new CM5-8).
2. **BOM/MPN enrichment:** added MPN/Manufacturer fields to all 128 generic Phase 3 resistors/capacitors that lacked them, normalized `0.1uF`→`100nF`, and populated the BOM with Reference/Value/Footprint/MPN/Manufacturer fields.
3. **Design-review decoupling/pull-up fixes:**
   - `modem_5g.kicad_sch`: added **C158** 100 nF local decoupling on U25 `USBLC6-2SC6` VBUS (net `3V3_PERIPH` to GND), clearing the only design-review error (U25 VBUS had no local decoupling capacitor).
   - `display.kicad_sch`: added **R97** 4.7 kΩ pull-up on `DISPLAY_I2C_SDA` and **R98** 4.7 kΩ pull-up on `DISPLAY_I2C_SCL` to `CM5_3V3` (supplementing CM5 internal 1.8 kΩ pull-ups and satisfying display-bus pull-up intent).
   - `audio.kicad_sch`: added **C159** 10 µF bulk capacitor on `+1V8` to GND (clears the only power-rail warning about +1V8 having no ≥10 µF bulk capacitance; the AP2112K 1.8 V LDO and codec decoupling remain).
4. **Field autoplace readability pass:** applied through Copperpour on seven sheets; no electrical changes.

### 3.3 Design review audit dispositions (`evidence/phase4/phase4-design-review.json`)

- **Decoupling audit:** complete, **0 findings** after C158.
- **BOM health:** complete, **0 findings** (9/9 sheet instances, 337 components, all values/footprints/MPNs present).
- **Connections audit:** 5 warnings, all reviewed as heuristic/cross-sheet or reference-design dispositions:
  - J3 `DISPLAY_I2C_SDA` / `DISPLAY_I2C_SCL` pull-ups: satisfied by R97/R98 (display sheet) plus CM5 internal 1.8 kΩ pull-ups; audit is sheet-local and missed the cross-sheet resistors.
  - J4 `PCIe_nRST`: CM5 pin 109 is a driven 3.3 V output; direct connection to M.2 PERST# matches the official CM5IO reference; no external pull-up required.
  - J8 `SIM_RST`: driven by SIM8260G-M2 pin 30 through 22 Ω series R82; SIMCom V1.11 Fig. 32 uses series-only, no pull-up.
  - U26 `I2C_SDA`: `I2C_SDA` has R25 4.7 kΩ on POWER and R55 2.2 kΩ on CM5; audit is sheet-local and missed the cross-sheet pull-ups.
- **Power rails audit:** 5 informational notes only (no test points on `+1V8`, `+3V3`, `+5V_SYS`, `3V3_CODEC`, `3V3_PERIPH`); test points are not required by `requirements.md`; bench access remains available at component pads/connectors and is recorded for Phase 7. **0 errors, 0 unresolved warnings** after dispositions.

---

## 4. Requirement traceability matrix (`requirements.md` Rev 1.4)

Status legend: **S** = implemented/verified in schematic and evidence; **D5** = schematic complete, layout/mechanical verification in Phase 5; **D7** = schematic complete, operational/bench validation in Phase 7; **P** = documented process/exception, no schematic conflict.

| ID | Requirement summary | Schematic implementation / mapped evidence | Status |
|---|---|---|---|
| PLT-1 | CM5 4/8 GB eMMC and Lite variants | J3/J4 200-pin CM5 interface; CM5-3 USB reader works on both; M.2 PCIe slot; variants/Phase 7 boot | S / D7 |
| PLT-2 | Single PCB with all connection points | Full 8-sheet hierarchy; all connector/module/power interfaces wired | S |
| PLT-3 | Top-side connection points; exceptions | All components footprints top-side; EXC-5/PLT-4 later mechanical verify | S / D5 |
| PLT-4 | Through-hole leads ≤1.00 mm bottom protrusion | Selected TH/connector footprints recorded; rough-layout/Phase 5 envelope check | D5 |
| DIM-1 | Outline ≤120 × 189.5 mm | 118 × 189 mm design choice in rough-layout; PCB outline Phase 5 | D5 |
| DIM-2 | Total installed height ≤10.00 mm | Selected stacks/records rough-layout Rev 4.3; full stack Phase 5 | D5 |
| DIM-3 | Include every connector/module/cable height | Rough-layout height table; final Phase 5 stack | D5 |
| DIM-4 | Single continuous battery cutout; holes not cutaways | PWR/sheet battery connector J2; cutout/board geometry Phase 5 | D5 |
| DIM-5 | Selected pack/connector fits cutout with clearance | BatterySpace PL896474H-WR-V1 + XT30PW-M20 selected; cutout Phase 5 | D5 |
| DIM-6 | Separate battery-body ≤10 mm and display depth envelope | Pack 9.5 mm; display body 14.92 mm noted; Phase 5/7 case check | D5/D7 |
| MNT-1 | 4 corner + 1 above-cutout mounting holes | Recorded in rough-layout/requirements; physical holes Phase 5 | D5 |
| PWR-1 | Battery <15 W AND <5 A at all times | Power budget §10.4; 5 W CM5 software cap; firmware enforcement; Phase 7 measurement | S / D7 |
| PWR-2 | CM5 7 W initial / documented 5 W cap fallback | 5 W battery-mode cap documented §10.4/§11.9 | P / D7 |
| PWR-3 | Display ≤1.75 W at 70% brightness lock on battery | Documented display budget + firmware lock; display power header J11; Phase 7 | S / D7 |
| PWR-4 | Other loads share remaining battery budget; reduced budgets documented | Carrier/modem/Meshtastic/storage/audio budgets §10.4; firmware coordination | P / D7 |
| PWR-5 | Supplies deliver required voltage in all allowed states | Decoupling/rails/sequencing on POWER + Phase 3; verification Phase 7 | S / D7 |
| PWR-6 | USB-C connected 25 W excl. charging (CM5 12.5 + carrier 12.5) | Budget §10.4; STUSB4500/BQ25890/rails; firmware cap; Phase 7 | S / D7 |
| PWR-7 | Separate thermally managed charging budget | BQ25890 + TS/NTC + MCP9808; firmware thermal/input limiting; Phase 7 | S / D7 |
| PWR-8 | Thermal/power detection and limiting circuitry | BQ25890 TS/NTC/thermal, MCP9808 + ALERT, I2C telemetry; Phase 7 | S / D7 |
| BAT-1 | Stock factory pack only; no custom/retermination | BatterySpace PL896474H-WR-V1 factory XT30U-F selected §7 | P |
| BAT-2 | Correct factory plug/gender/current rating | XT30U-F mate XT30PW-M20.G.Y, 20 A connector, 18 AWG 5 A pack §7 | S / P |
| BAT-3 | Capacity ≥5000 mAh | Pack 5000 mAh §7 | P |
| BAT-4 | Pack/interface rated continuous 5 A/15 W | Pack 5 A/PCM, XT30 20 A, protection FETs; analysis §10.3.3 | S / P |
| BAT-5 | Pack ≤10 mm thick with cutout clearance | Pack 9.5 mm; cutout clearance Phase 5 | D5 |
| BAT-6 | Battery lead ≥1 inch (2 inch preferred) | Factory 3 in 18 AWG leads §7 | P |
| BAT-7 | Carrier protection independent of pack PCM | BQ29702 + 2×CSD17578Q3A + BQ25890 OVP/UV/OC/SCD/thermal; POWER sheet | S / D7 |
| BAT-8 | 3-hour heavy-use design goal via low-power/software | Low-power parts + gating + firmware sleep/LTE-only; §10.4/§11.9 | P / D7 |
| PWR-9 | Full power architecture (PD 9V/5V fallback, NVDC charger, boost, protection, latch, gated 3V3, modem VBAT) | POWER sheet: STUSB4500, BQ25890, TPS61288, BQ29702/FETs, TPS22918, AP2112, TPS55288/TPS22965, Q9–Q13 latch | S |
| PWR-10 | Latch states and backfeed prevention | SW1/Q9/Q10/Q11/D2/R41–R51 + CM5 GPIO5 PWR_HOLD; §10.3.6 / §11.2 | S |
| PWR-11 | Modem VBAT 3.135–4.4 V nom 3.8 V ≥3 A, 1.8 A peak, ≥420 µF behind GPIO switch | TPS55288 3.794 V + TPS22965 + 844 µF nominal; MODEM_PWR_EN; §10.3.5 | S |
| PWR-12 | GPIO-gated modem power-down/sleep + 5G disable/band/LTE-only mitigations | MODEM_PWR_EN GPB0, FULL_CARD_POWER_OFF, W_DISABLE1#, RESET; firmware notes §11.5/§11.9 | S / D7 |
| PWR-13 | Worst-case current/thermal/fault verification | Analysis §10.4; Phase 7 measurements (no claim of measured compliance yet) | D7 |
| PWR-14 | Fuel gauge/SoC/battery voltage + low-battery interrupt to CM5 | U6 MAX17048 0x36 I2C, ALRT→MCP23017 GPA6→INTA→CM5 GPIO22; POWER/CM5 sheets | S |
| PWR-15 | USB-C attach/negotiation + charger status/telemetry/fault to CM5 | U2 STUSB4500 0x28 + ATTACH/POWER_OK2/POWER_OK3/ALERT→GPA0–3; U4 BQ25890 0x6A + STAT/INT→GPA4/5; USB_HOST_FAULT_N→GPB6; I2C/INTA→CM5 | S |
| PWR-16 | ESD, host current limit, OV/UV/OC/SC/SD/reverse/thermal protection | TPD4E05U06 on USB-C, SMBJ12A VBUS, AP22653 ILIM, Q2/Q3 PFET isolation, Q12/Q13 lockout, BQ29702/FETs, BQ25890 TS/OVP/OCP; POWER + chassis ESD | S / D7 |
| MOD-1 | Cellular M.2/mini-PCIe slot | J7 ATTEND 123A-30B00 M.2 Key B + H2 latch; MODEM_5G | S |
| MOD-2 | 5G NR data/voice, global-first/US-second bands; LTE-only/5G disable | SIM8260G-M2 B05 exact order code §7; modem power/control + software mitigations | S / D7 |
| MOD-3 | Bidirectional PCM/I2S call audio, 1.8 V domain, MCLK explicit | SIM8260G V1.11 pins 20/22/24/28/60 ↔ TXS0108EPWR ↔ audio route muxes/codec; MCLK mux; §11.5/§11.8 | S / D7 |
| MOD-4 | SIM8260G V1.11 interface envelope | VBAT rail/caps/switch, 1.8 V I2S, USB/SIM/control pins; POWER + MODEM_5G | S |
| MOD-5 | Exact USB/USB3/PCIe/control/recovery/SIM/antenna/GNSS mapping, revision/firmware/lifecycle/stock/height | SIMCom V1.11 mapping + Techship exact B05 order code §7; pins common V1.03/V2.01; V2.01 SIM2/PCIe NC; antenna connectors onboard accepted (Rev 1.4 MOD-5); carrier cable routing to PCB edge Phase 5; final order revision/BOM recheck | S / D5 / P |
| MOD-6 | End-to-end modem audio/system behavior verification; not just reseller table | SIMCom V1.11 documentation + B05 exact listing; Phase 7 call audio/system test | D7 |
| MSH-1 | Meshtastic M.2/mini-PCIe slot, power, UART, optional muxed USB, antenna path; RAK19713 EXC-2 | J9 ATTEND 119A-40A00-R02 + H3 latch; 3V3_PERIPH/UART3/USB mux throw 2/reset; onboard RAK antenna connectors accepted (Rev 1.4); PCB-edge antenna cable routing Phase 5 | S / D5 / P |
| STO-1 | M.2 2230 Key M slot on CM5 PCIe x1 with CLKREQ/RST | J5 123A-30M00; PCIe lane 0 RX/TX/CLK/CLKREQ/RST/WAKE + power; STORAGE | S |
| STO-2 | eMMC boot + secondary M.2; Lite NVMe boot mode 0x6 | J5 wired to CM5 PCIe; firmware boot config; no hardware conflict; Phase 7 validation | S / D7 |
| STO-3 | microSD side reachable; USB mass storage on both variants via USB3-1 DP/DM 163/165; no direct SDIO | J6 microSD + U20 USB2244 on CM5 pins 163/165; SD_nCD to USB2244; direct SDIO NC; Phase 5 edge reach/Phase 7 test | S / D5 / D7 |
| STO-4 | SIM slot side reachable wired to modem SIM interface | J8 JAE SF72S006 + series/ESD + SIM1 PWR/CLK/RST/DATA/DET → J7; Phase 5 edge reach/Phase 7 | S / D5 / D7 |
| DSP-1 | Official Touch Display 2 connector carrying video and touch | J10 FH12-22S-0.5SH(55); MIPI0 D0–D3/C + CAM_GPIO/I2C SDA0/SCL0; Phase 7 test | S / D7 |
| DSP-2 | 22-to-15 FFC bottom-contact right-angle 22-pin 0.5 mm, CM5IO mapping | J10 accepted footprint + full mapping in DISPLAY/decisions §11.7 | S |
| DSP-3 | MIPI0/DISP0 mapping, MIPI1 spare, USB3-0 not used by display | J10 signals on CM5 MIPI0 pins 115–141; MIPI1 NC; USB3-0 used by modem | S |
| DSP-4 | Official 3-position cable: 5 V pin 2 red, GND pin 6 black, middle covered; no CM5 +3.3 V for 5 V | J11 3-pos: pin1 +5V_SYS, pin2 NC, pin3 GND; CM5_3V3 only FFC pin22; EXC-7 | S |
| DSP-5 | Verify actual cable pitch/housing/center/orientation/mated height; present-but-NC center | FH12/M20 footprints accepted; center present-but-NC; supplied-cable physical fit/mated height Phase 7; EXC-7 | S / D7 |
| USB-1 | USB-C port bottom middle | J1 GCT USB4105 on POWER; schematic complete; bottom-middle placement Phase 5 | S / D5 |
| USB-2 | USB 2.0 only; device, recovery, host with explicit role/select; host not recovery | U19 TS3USB221 mux, Q14 OTG_ID, Q15/R70 DSEL blanking, SW2 BOOT_N/nRPIBOOT; no USB-C SuperSpeed | S |
| USB-3 | Dedicated USB2 103/105 via GPIO mux; explicit USB_OTG_ID pin101, nRPIBOOT pin93, CC pins 94/96 | U19 to CM5 pins 103/105; pin101 Q14/USB_HOST_EN; pin93 BOOT_N; pins94/96 NC with STUSB4500 owning CC; §11.3 | S |
| USB-4 | Host-mode 5 V VBUS with current limiting/protection | U3 AP22653 + Q2/Q3 back-to-back PFETs + Q12/Q13 lockout + HOST_5V caps; POWER §10.3.1 | S |
| USB-5 | USB-C attach provides PD and battery charging | STUSB4500 PD sink + Q1 + BQ25890 NVDC + charger; NVM programming requirement §10.3.1 | S / P |
| AUD-1 | Handset, speakerphone, wired CTIA TRRS modes incl. earpiece, speaker, mics biasing, jack detect/routing | AUDIO sheet: U26 codec, U27 amp, SPK1 earpiece on TIP_SW, SPK2 speaker, U31/U32 mics, J12 TRRS, R89/R90 JACK_DETECT; §11.8 | S / D7 |
| AUD-2 | I2S audio + I2C control + required GPIO, headphone amplification/processing | TLV320AIC3204 (I2C 0x18, I2S), PAM8302, audio muxes, codec reset/SPK_EN/jack detect; §11.8 | S |
| AUD-3 | Bidirectional modem call audio on documented PCM/I2S with 1.8 V/MCLK explicit | TXS0108EPWR channels + U28/U29/U30 muxes + MCLK sources (CM5 GPCLK0/modem I2S_MCLK); exact B05 order code; Phase 7 validation | S / D7 |
| BTN-1 | Three side buttons: vol up, vol down, lock/power on pin 92; short/long press | SW1 lock/power on POWER→PWR_BUTTON_N→CM5 pin92; SW3/SW4 volume up/down →CM5 GPIO2/3; SW2 is additional recovery boot (pin93), not a side button; right-edge placement Phase 5 | S / D5 |
| HAP-1 | Haptic driver + vibrator, I2C/GPIO/PWM, over-current/ESD, mounting/retention, ≤10 mm | U33 DRV2605LDGSR + M1 Vybronics VC1027B200N, I2C 0x5A, HAPTIC_EN GPB5, HAPTIC_TRIG GPIO27, U34 USBLC6 ESD, internal OC/thermal; contact pads/height Phase 5/7 | S / D5 / D7 |
| IMU-1 | 9-axis IMU to CM5 I2C/SPI, H_INTN, straps/CAP, axes/magnetic keep-out | U16 BNO086 (0x4A), I2C host, H_INTN GPIO15, BOOTN/NRST/PS/CLKSEL straps, CAP 0.1 µF; rigid/magnetic keep-out Phase 5/7 | S / D5 / D7 |
| OPT-1 | Proximity/ALS at top edge, I2C+INT, 0.1/2.2 µF, pins2/5 GND, unobstructed apertures | U17 VCNL4040M3OE (0x60), R62 22 Ω/C90 0.1 µF, C91 2.2 µF, pins 2/5 GND, INT GPIO16; top-edge optical keep-out Phase 5/7 | S / D5 / D7 |
| BAR-1 | Barometer I2C/SPI, vent, no copper/solder mask under sensor | U18 BMP581 (0x46), CSB=VDDIO/3V3_PERIPH, SDO via R96 0 Ω to GND, INT GPIO23, decoupling; vent/keepout Phase 5/7 | S / D5 / D7 |
| CM5-1 | Dedicated USB2 103/105 GPIO mux; explicit OTG_ID/nRPIBOOT/CC handling | U19 mux + Q14/USB_HOST_EN + SW2/BOOT_N + CC1/2 NC; §11.2–11.3 | S |
| CM5-2 | USB3-0 candidate cellular modem; VBUS_EN pin111 power review | Modem USB3-0 + USB2 + RX/TX AC caps/ESD; VBUS_EN NC documented (no external USB3 port; USB2244 on 3V3_PERIPH; modem on VBAT_MODEM); §11.2/11.5/11.9 | S |
| CM5-3 | USB3-1 DP/DM 163/165 host USB microSD reader; VBUS_EN review | U20 USB2244 on pins 63/65 = module 163/165; USB3-1 SuperSpeed NC; power review §11.4/11.9 | S |
| CM5-4 | PCIe x1 CLKREQ/RST/RX/TX to M.2; nWAKE optional; PCIE_PWR_EN available | J5 pins mapped to CM5 pins 102/109/116/118/122/124/104; pin106 NC documented (3V3_PERIPH-gated) | S |
| CM5-5 | MIPI0 verified J5 mapping; MIPI1 spare | J10 mapping exact per §11.7; MIPI1 pins NC | S |
| CM5-6 | I2S codec; I2C devices; UART assignments; GPIO functions | All assignments verified in netlist: I2C 0x18/0x19/0x20/0x28/0x36/0x46/0x4A/0x5A/0x60/0x6A/0x75; UART3 RAK; UART4 modem; I2S0/mux; GPIO buttons/mux/interrupts/latch; §11.2 | S |
| CM5-7 | Direct SDIO not used for microSD | CM5 SDIO pins all NC; USB2244 architecture | S |
| CM5-8 | No carrier indicator LEDs; all carrier status/sensor data routed to CM5 for screen/software | No LEDs in BOM; status/sensor routing table §5; all data to CM5 via I2C/GPIO/USB/UART/audio | S |
| SEL-1 | Selection criteria order / stock evidence | Decisions §7–§11; DigiKey/exception evidence; Phase 4 BOM 337 rows MPN/Manufacturer/Footprint; final stock recheck SEL-4 | P |
| SEL-2 | Documentation and accepted symbols/footprints | `symbol-pins.md` Rev 0.16; 66 project symbols + standard MCP23017; no unaccepted custom parts | S |
| SEL-3 | Document reduced power budgets/implementation | Decisions §10.4/§11.9 (CM5 5 W cap, display 1.75 W/70%, carrier 0.2 W, modem average 4.5 W, etc.) | P |
| SEL-4 | BOM-time stock/MPN/package/lifecycle/footprint recheck; no order without approval | Phase 4 BOM audit performed; final distributor stock/lifecycle check remains before ordering; no parts ordered | P |
| SEL-5 | Comments/documentation only in markdown | No schematic/PCB text notes inserted; all commentary in markdown | S |

### 4.1 Approved exceptions (requirements.md §11)

| Exception | Scope / status in design |
|---|---|
| EXC-1 | Techship SIM8260G-M2 exact B05 order code `S2-10D2D-Z32KD`; DigiKey stock 0; evidence §7.1/§7.3; BOM recheck required. |
| EXC-2 | RAK19713 direct-source exception documented §7/decisions; no schematic conflict. |
| EXC-3 | BatterySpace PL896474H-WR-V1 stock factory pack selected under battery source exception; §7.1/§7.3. |
| EXC-4 | Selected stock pack governs cutout/connector (MIKROE-4475 reference only); Phase 5 cutout. |
| EXC-5 | Battery connector top-side at cutout edge/overhang; J2 XT30 footprints selected; Phase 5 placement/height. |
| EXC-6 | 10 mm stack excludes case display body and battery body; separate checks in rough-layout/Phase 5/7. |
| EXC-7 | Official 3-position display cable preserved; J11 pin1 +5V_SYS / pin2 NC / pin3 GND; no rewiring; Phase 7 physical fit. |
| EXC-8 | USB-C USB 2.0-only v1; no SuperSpeed; device/recovery/host + VBUS + PD/charge implemented; host mode not recovery. |
| EXC-9 | microSD universal USB reader on CM5 USB3-1 DP/DM 163/165; direct SDIO not used. |
| EXC-10 | No custom/reterminated battery pack; stock factory pack only. |
| EXC-11 | LCSC XT30PW-M20.G.Y used where DigiKey had no in-stock compliant horizontal connector; documented §7.3; MCP23017 and 2.2 Ω resistor are DigiKey-stocked, so no extra exception. |

### 4.2 Original build specifications §§0–6 traceability

The original `piphone build specifications.txt` was re-verified line-by-line on 2026-12-23 after
Phase 5 completion and removed after all sections were confirmed incorporated into
`requirements.md`, the schematic/PCB records, and the roadmap. Final mapping is retained in
`build-specifications-traceability.md`.

| Spec section | Mapping |
|---|---|
| §0 / 0.a | M.2/mini-PCIe cellular (J7) + Meshtastic (J9) slots; carrier PCB terminology used throughout. |
| §1 / 1.a / 1.b | CM5 4/8 GB eMMC and Lite support via J3/J4, M.2 PCIe + USB microSD; CM5 terminology. |
| §2 / 2.a | One carrier schematic and all connections; top-side footprints/Phase 5 placement. |
| §2.b / 2.b.i | 10 mm hard limit; rough-layout Rev 4.3 height record; Phase 5 full stack. |
| §2.c | Three side buttons: SW1 lock/power, SW3 volume up, SW4 volume down (SW2 extra recovery); BTN-1. |
| §3.a | Official Touch Display 2 FFC J10 with DSI + touch I2C (DSP-1..5). |
| §3.b | microSD J6 and nano-SIM J8 on side-reachable connectors; Phase 5 edge placement. |
| §3.c | Battery J2 + carrier-side protection/charging/management; requirements EXC-5/Rev 1.3 govern top-side cutout-edge connector arrangement; BAT/PWR IDs. |
| §3.d | USB-C J1 bottom-middle (Phase 5 placement); USB-1..5. |
| §3.e | One continuous battery cutout, selected stock pack envelope per EXC-4; Phase 5. |
| §3.f / 3.f.i / 3.f.ii | M.2 2230 Key M J5 on PCIe x1; eMMC/Lite boot configurations + secondary drive (STO-1/2); Phase 7 test. |
| §4.a–c | Modem SIM8260G-M2, Meshtastic RAK19713, buttons TL3340 selected and recorded. |
| §5.a | `changelog.md` maintained newest-first with summary + changes; current through Rev 0.18/0.19. |
| §5.b / 5.b.i / 5.b.iii | Selections and strict-criteria evidence in `decisions.md` §7–§11; stock/height/docs/power/size documented. |
| §5.c | `rough-layout.md` Rev 5.0 (heights, zoning, keep-outs, complete installed stack). |
| §5.d | Full schematic complete at Rev 0.17; versioned Phase 5 deltas recorded in `symbol-pins.md` §10. |
| §5.e | Carrier PCB complete at Rev 0.18 (`phase5-layout-review.md`, `phase5-mechanical-audit.md`, final PCB). |
| §5.f | Independent child-process audit remains Phase 6 (fresh-context audit with documentation only); Phase 4 internal review captured here. |
| §6 | All comments/documentation in markdown; no schematic/PCB design-file comments. |

---

## 5. Status/sensor data routing to CM5 (user clarification CM5-8, Rev 1.4)

No carrier indicator LEDs exist. Every carrier status/sensor source is routed to the CM5 as follows:

| Source / data | Path to CM5 |
|---|---|
| MAX17048 fuel gauge (0x36: voltage/SoC/charge) | I2C `I2C_SCL/SDA` → CM5 GPIO7/6; ALRT `FUEL_ALRT_N` → MCP23017 GPA6 → INTA `MCP_INT` → CM5 GPIO22 |
| BQ25890 charger (0x6A: VBUS/BAT/SYS/TS/charge telemetry, faults) | I2C `I2C_SCL/SDA` → CM5; `CHG_STAT_N`→GPA4, `CHG_INT_N`→GPA5, DSEL hardware mux; CE control GPB4 |
| STUSB4500 PD (0x28: attach/negotiated power/faults) | I2C → CM5; `PD_ATTACH_N`→GPA0, `PD_POWER_OK2_N`→GPA1, `PD_POWER_OK3_N`→GPA2, `PD_ALERT_N`→GPA3 |
| USB-C host VBUS fault | `USB_HOST_FAULT_N` → MCP23017 GPB6 input → INTA → CM5 GPIO22 |
| MCP9808 board temperature (0x19) | I2C → CM5; `TEMP_ALRT_N` → R95 → MCP23017 GPA7 → INTA → CM5 GPIO22 |
| VCNL4040 proximity/ALS (0x60) | I2C → CM5; `VCNL_INT` → CM5 GPIO16 |
| BNO086 9-axis IMU (0x4A) | I2C → CM5; `BNO_INT` → CM5 GPIO15 |
| BMP581 barometer (0x46) | I2C → CM5; `BMP_INT` → CM5 GPIO23 |
| DRV2605L haptic (0x5A) | I2C control/status → CM5; `HAPTIC_EN` from MCP23017 GPB5; `HAPTIC_TRIG` CM5 GPIO27; no indicator LED |
| SIM8260G-M2 modem status/control | USB2/USB3.1 + UART4 (via TXS0108) + I2S audio (via TXS0108/muxes) + `MODEM_WOWWAN_N` → CM5 GPIO26; `MODEM_PWR_EN`, `FULL_CARD_POWER_OFF`, `W_DISABLE1_N`, `MODEM_RESET_CTRL` from MCP23017 to modem |
| SIM card detect (SIM1_DET) | SIM8260G-M2 pin 66 (modem reports to CM5 via USB/UART; SIM socket DSW/CSW) |
| RAK19713 Meshtastic status/data | UART3 → CM5 GPIO8/9; USB via U19 throw 2 → CM5 USB2 103/105; `RAK_RESET_N` from MCP23017 GPB7 |
| microSD card detect/data | USB2244 `SD_nCD`/card data → USB mass storage on CM5 USB3-1 DP/DM 163/165 |
| Display touch/status | I2C `DISPLAY_I2C_SCL/SDA` → CM5 SCL0/SDA0 pins 80/82; DSI video |
| Audio jack/headset detect | `JACK_DETECT` (active-low) → CM5 GPIO17; codec I2C/I2S control/audio |

Hardware LED pins on CM5 (`LED_nACT`, `LED_nPWR`), Ethernet LEDs, and `USB2244 LED` are intentionally unconnected/no-connect. All user-facing indications are software-rendered on the PiPhone display.

## 6. Antenna routing clarification (Rev 1.4)

- **Cellular modem (SIM8260G-M2 in J7):** the modem card's own RF antenna connector(s) satisfy the antenna connection point; no carrier RF connector is required. Phase 5 layout must provide clearance/routing for the antenna cable(s) from the installed card's connector to the carrier PCB edge.
- **Meshtastic (RAK19713 in J9):** the RAK card's onboard dual IPEX connector(s) satisfy the antenna connection point; no carrier RF connector is required. Phase 5 layout must provide cable routing/exit clearance to the PCB edge.
- Both are recorded as layout requirements in `rough-layout.md` Rev 4.4 and `requirements.md` Rev 1.4 (MOD-5, MSH-1); schematic has no carrier RF connector part and no conflict.

## 7. Schematic freeze hashes (SHA-256)

```text
060e404401b61671fc71e7e0eee0204af4358e2c447980126c1dbe15eace5fff  schematics/piphone.kicad_sch
b29e1d125e278b112b9aa751461aaa04ab59211aacf36d84c5ad765bb3307e93  power.kicad_sch
399aef5f1559f97e101c7428f1f7d78ef8da1f0ebb4c256f723ad52d9b489e43  cm5.kicad_sch
a40fb957f438892d538d63f8943dc6a87735b65c649a5d330b2d75ca8a779ada  usb_data.kicad_sch
587608ed331927d5b39b58823e2f32d400129d1401c1be06fb5ca57bfbb3df04  storage.kicad_sch
70323bf520d9c354b7545145f42e42f4bcd50ec9d8e69ae06417fafdc6218818  modem_5g.kicad_sch
e0a8e6ec3bfbe60c7499bdd06dffddc211fb3eb1b8a7cc74bd81370f2005619f  meshtastic.kicad_sch
d2a272da681750f2849e3e53dfe80d56fad761784a53ade3189ea7e27de21caa  display.kicad_sch
843c915712785786fa99a50ec1bebaee2d74366508b1a774ad78bf5621ea5d29  audio.kicad_sch
2930c5537cda425b8a12d4c456522e6e252ef3d176421940842e92ead12c9633  schematics/piphone.kicad_sym
f864bf507fa8e8ebf3691e9397eee5e2b3f0d4acfac80cffb8478ce58c1face7  schematics/piphone.kicad_pro
643d9640902fc9079c7c3123b44bd9ec1bb795f1191924c74e2d226375374aaa  evidence/phase4/phase4-netlist.net
9cb3bd56f9a4fab2ec4c87e8952cf46649ef13fadd996dcf975d95a86d0555ef  evidence/phase4/phase4-bom.csv
7750a98efff3aa9f963508fdb2c98e501479ba6281a6424c7c5072885fe71aab  evidence/phase4/phase4-erc.json
e27741a2a301d72974ae5374ee5e18d8cd6961c55e2d1ba38da53f413e3ce907  evidence/phase4/phase4-design-review.json
580c45f88ef3184d3edc718a79ea4ae7cf28aec7d6af50282885888cc5f8a8cb  evidence/phase4/phase4-readability.json
cf26f583ce07fce532c6218a493c358af8e8f0e02534f39b6906dd2806e6f14a  requirements.md
```

**Freeze rule:** no further schematic, symbol, or footprint changes after this point without an explicit versioned change record (new design-record revision and changelog entry). Phase 5 starts only after user approval.

## 8. G4 status / approval request

- No unresolved ERC errors (0 errors; 9 benign reviewed warnings).
- Netlist/BOM correspond to the saved schematics (337 components, 0 missing MPN/footprint, 0 single-pin nets, 0 shorts, 0 orphans, all connectivity/design audits dispositioned).
- Requirements Rev 1.4 are traceable across all IDs and build-spec §§0–6; the two user clarifications are incorporated and the schematic has no conflict with them.
- Schematic is frozen at Rev 0.17 with hashes above.

**G4 — Schematic release approved:** technical review/export/freeze complete; **user approval to begin Phase 5 PCB creation is pending.** No PCB work has been started.
