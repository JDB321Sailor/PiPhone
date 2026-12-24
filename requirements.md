# PiPhone Carrier PCB Requirements

**Status:** Rev 1.5 — established 2026-12-21 at design-record Rev 0.12j; updated at design-record Rev 0.12k with the user-authorized Digi-Key unavailability exception (EXC-11); updated at design-record Rev 0.14 with the user-added phone-functionality requirements (vibration motor/haptics, 9-axis IMU, battery/PD feedback and safety, proximity/ambient light sensor, and barometer); updated at design-record Rev 0.15 with the user-authorized PCB mounting-hole, cutaway-zone, and through-hole component-mounting clarification; updated at design-record Rev 0.17 with the user-authorized antenna-routing and indicator/status-routing clarifications (MOD-5, MSH-1, CM5-8); updated at design-record Rev 0.20 (2026-12-23, user-approved) with the DIM-4 exception for two rounded antenna cable-relief edge notches.  
**Authority:** This document is the source of truth and the hard-limit baseline for all further
development of the PiPhone carrier PCB. Where an older record conflicts with this document, this
document governs. Changes require explicit user approval and a synchronized changelog entry.

**Scope:** Requirements for the single carrier PCB and its installed interfaces. Exact part
selection, placement, zoning, and specific outline/stackup choices are not fixed here except where
a hard limit is stated. This document decides which choices are valid, the precedence among valid
choices, and the approved exceptions and how to use them.

**Normative terms:** *Shall* and *must* are mandatory requirements. *Should* is a preference that
may be departed from only with a documented reason. *May* is permitted but not required. Every
requirement carries an ID for traceability through schematic, layout, audit, and verification.

---

## 1. Platform and carrier geometry

| ID | Requirement |
|---|---|
| PLT-1 | The carrier shall support the official Raspberry Pi Compute Module 5 (CM5) with **4 GB or 8 GB RAM**, in both **eMMC-equipped and eMMC-less (Lite)** variants. This platform choice cannot be deviated from. One carrier footprint shall support the required variants. |
| PLT-2 | The carrier shall be **one single PCB** containing all connection points necessary to make the CM5 a working cellular device. |
| PLT-3 | **All connection points shall occur on the top side of the PCB**, except for the specifically permitted battery-connector overhang/wire-located arrangement in EXC-5 and the through-hole component-lead exception in PLT-4. |
| PLT-4 | **Through-hole component mounting:** Avoidance of through-hole mounting for component structural integrity is preferred, and excepting screw holes for component mounting and PCB mounting screws, avoidance of hole cutting is preferred. Where a component must be soldered in through holes for stability or structural rigidity (for example the USB-C port, battery connector, or SD card reader), through-hole mounting is permitted only if the bottom side leads/body can be cut or mounted near flush so that protrusion beyond the carrier PCB bottom face is **≤1.00 mm**. This exception does not relax DIM-2 or any other hard limit. |
| DIM-1 | The carrier PCB outline **shall not exceed the official Raspberry Pi Touch Display 2 (7-inch) outline of 120 × 189.5 mm** in portrait orientation (120 mm wide × 189.5 mm tall). A specific smaller outline, board thickness, or layer count is not fixed by this requirement. |
| DIM-2 | The total installed height of the carrier PCB plus hardware directly installed on it **shall not exceed 10.00 mm**, measured from the carrier PCB bottom face as datum 0.00 mm (carrier PCB top face is therefore the board thickness). This is a hard limit at all times. Included hardware is defined by EXC-6. |
| DIM-3 | Every connector, socket, module, card, cable attachment, and interface height shall be included in the installed-height calculation. No zone or interface may exceed DIM-2. |
| DIM-4 | The carrier shall contain **only one continuous cutout area for the battery**. The battery body sits in the cutout void, not on the PCB. No copper, components, or routing shall occupy the cutout except the specifically permitted battery-interface overhang or wire-located connector in EXC-5. **Drilled holes for PCB mounting or screw holes for component hold-down/mounting points (such as M.2 drive retention) are not cutaways/cutout areas under this requirement; see MNT-1. Through-hole component leads are governed by PLT-4.** **Approved exception (Rev 1.5, user-approved 2026-12-23):** two small rounded edge notches are permitted solely as antenna cable-relief exits: one on the **top edge** for the cellular-modem antenna cables, centered at **x = 77.0 mm**, **6.0 mm wide × 3.0 mm deep** (semicircular R3.0 mm edge relief spanning x 74.0..80.0 at y = 0 and reaching y = 3.0); and one on the **left edge** for the RAK19713/LoRa antenna cable, centered at **y = 69.5 mm**, **6.0 mm wide × 3.0 mm deep** (semicircular R3.0 mm edge relief spanning y 66.5..72.5 at x = 0 and reaching x = 3.0). Both notches lie inside the existing antenna cable-exit corridors (`MODEM_ANT_CABLE_EXIT` and `RAK_ANT_CABLE_EXIT`), contain no copper, components, or routing, and are open edge reliefs only. They do not relax DIM-1, DIM-2, or any other requirement. |
| DIM-5 | The selected battery pack and its connector/cable envelope shall fit in the cutout with clearance for assembly, lead routing, strain relief, and battery swelling, without impeding battery fit. The cutout shall be sized from the selected stock factory pack's verified dimensions; the MIKROE-4475 reference is governed by EXC-4. |
| DIM-6 | The carrier shall support the separate envelope checks required by EXC-6: battery body thickness ≤10 mm and case-mounted display body depth (14.92 mm excluding protective film) accommodated in the case/chassis. |
| MNT-1 | **PCB mounting holes:** The carrier shall provide **four through holes near the edges of the four corners** of the PCB, plus **one additional through hole above the battery cutout area**, located between the middle of the cutout and the far right edge above the cutout, for mounting of the carrier PCB. Drilled holes for PCB mounting screws and screw holes for component hold-down points (e.g., M.2 drive retention) are not cutaways under DIM-4. Except for these mounting/screw holes, avoidance of hole cutting is preferred. |

---

## 2. Power, battery, and thermal limits

### 2.1 Hard total-power limits

| ID | Requirement |
|---|---|
| PWR-1 | **On battery power**, total power drawn from the battery **shall remain below 15 W AND total battery current shall remain below 5 A at all times**. Both are simultaneous hard ceilings; whichever is reached first binds. This applies to the sum of all installed loads and carrier losses. |
| PWR-2 | On battery power, the **CM5 power budget shall be 7 W** to begin with. If necessary for power budgeting during design, the design may reasonably rely on software to cap CM5 battery-mode power draw to **5 W**; any such cap and its rationale shall be documented in the final design. |
| PWR-3 | On battery power, the Raspberry Pi Touch Display 2 **maximum power draw budget shall be 1.75 W**. Display brightness shall be **locked at 70% on battery power** as a power-saving measure; changing display brightness to this 70% operating point is permitted. |
| PWR-4 | All other installed loads shall share the remaining battery budget beneath PWR-1. Whenever a major component's power budget is lower than its maximum capability, that reduced budget and its implementation method shall be documented in the final design. |
| PWR-5 | **Power supplies shall always deliver the required voltage to all parts** under every allowed load, battery state, and input condition. |
| PWR-6 | **When USB-C power is connected**, the power delivery budget **excluding battery charging** may be **25 W** total: the CM5 may use its full **12.5 W** budget, and the remaining **12.5 W** is available to the carrier PCB for all other loads (including modem, display, storage, Meshtastic, audio, and USB host VBUS where applicable). |
| PWR-7 | Battery charging shall use a **separate budget used only for charging the battery**. Charging shall maintain safe thermal and charging conditions for the assembled phone and battery. The charging path shall include the necessary controls so the combined input, load, and charging demand remains safe and respects the connected USB-C source capability. |
| PWR-8 | The charging and phone circuitry **shall contain the necessary thermal and power detection and power/thermal limiting circuitry** to maintain safe and effective use of the assembled device. |

### 2.2 Battery selection and protection

| ID | Requirement |
|---|---|
| BAT-1 | Only an **existing off-the-shelf, factory-terminated battery pack** shall be selected. **No custom pack, retermination, adapter, or connector swap is permitted.** |
| BAT-2 | The selected stock pack shall have the **exact required factory-installed plug**, correct mating gender/connector type, and wire gauge/current capability for the complete carrier and installed-component load. |
| BAT-3 | The battery capacity **shall be at least 5000 mAh**. Higher capacity is preferred, but physical size, part availability, and price take priority when choosing among packs above the 5000 mAh floor. |
| BAT-4 | The selected pack and its battery connector/interface **shall be rated to sustain the full worst-case 5 A / 15 W battery budget continuously**. |
| BAT-5 | The assembled stock pack shall fit the battery cutout at **≤10 mm thick** with clearance for swelling and connector/cable routing. |
| BAT-6 | Battery lead length **shall be at least 1 inch (25.4 mm) excluding the connector**; **2 inches (50.8 mm) is preferred**. Lead routing, strain relief, and current capability shall be verified. |
| BAT-7 | The carrier shall be designed **as if the battery has no protection circuitry**. The carrier shall provide charging, over-voltage, under-voltage, over-current, short-circuit, and thermal protection. The carrier shall not rely on the selected pack's internal protection/PCM for these functions. |
| BAT-8 | The 3-hour heavy-use target is a **design goal achieved through low-power component selection, low-power modes, sleep/shutdown capability, and software power management**. It is not a requirement for the carrier to sustain the full 15 W / 5 A limit continuously for three hours. |

### 2.3 Power architecture and modem rail

| ID | Requirement |
|---|---|
| PWR-9 | The carrier power architecture shall provide: USB-C USB-PD sink negotiation for **9 V with automatic 5 V fallback**; battery charging with an **NVDC power path**; a synchronous boost generating **+5V_SYS**; carrier-side battery protection (including back-to-back protection FETs/protector); a power latch; gated 3.3 V rails for codec/cards/logic; and a **separate regulated cellular-modem VBAT rail**. |
| PWR-10 | The power latch shall support the required states: off, button-triggered boot, CM5-held run (`PWR_HOLD`), sleep/wake, clean shutdown, USB attached, and battery-only. It shall prevent backfeed and accidental battery drain. |
| PWR-11 | The cellular-modem VBAT rail shall provide **3.135–4.4 V, nominal 3.8 V**, with **at least 3 A supply capability**, handling the modem's **1.8 A Sub-6 peak** and providing **≥420 µF local capacitance** behind a **GPIO-gated load switch**. It shall not be replaced by a generic 3.3 V rail. Regulator selection shall prove voltage droop, conversion loss, and thermal behavior in the complete load budget. |
| PWR-12 | The modem rail shall support GPIO-gated power-down/sleep control, and the system/software shall support 5G-disable/band-restriction/LTE-only, sleep, and power-down power mitigations. |
| PWR-13 | Power budgets and thermal performance shall be verified for worst-case current and thermal conditions at minimum battery voltage, 5 V and 9 V input, simultaneous installed loads, charge termination, PD fallback, and all protection fault states, within the hard limits of PWR-1 through PWR-8. |

### 2.4 Power and battery feedback

| ID | Requirement |
|---|---|
| PWR-14 | The carrier shall include **battery charge/state-of-charge feedback circuitry** (a fuel gauge or equivalent monitor independent of the battery pack's internal PCM) that reports battery voltage and state-of-charge/charge information to the CM5 over I2C and provides a hardware **low-battery alert/interrupt** to the CM5 for battery status indicators and low-battery low-power-mode enablement. |
| PWR-15 | The carrier shall provide feedback to the CM5 that **external USB-C power is present and negotiated**, together with **charger status, charge information, and fault status**. USB-PD/charger status outputs and I2C status/telemetry shall be routed to CM5 GPIO/I2C for phone status indicators and power-management decisions. |
| PWR-16 | USB-C power delivery, battery charging, and battery discharging paths shall include **ESD protection appropriate to the 9 V PD VBUS and 5.5 V CC/data lines**, host-mode VBUS current limiting, and **short-circuit, open-circuit/NTC, over-voltage, under-voltage, over-current, reverse-current/backfeed, and thermal protection** independent of the pack PCM, so that all fault conditions remain within PWR-1, PWR-6, and BAT-7. |

---

## 3. Cellular modem

| ID | Requirement |
|---|---|
| MOD-1 | The carrier shall provide a cellular modem card slot of **M.2 or mini-PCIe** type per the project specification. The current direction is an **M.2 3052 Key B** card; exact key/length/connector and card selection shall be confirmed before schematic pin assignment. |
| MOD-2 | The cellular modem shall support **5G NR data and voice** and the required regional bands with **global support first and US support second**. LTE-only operation, band restriction, and 5G disable shall be supportable as power mitigations. |
| MOD-3 | The modem shall have **documented bidirectional PCM or I2S call audio** (including VoLTE/call audio as applicable) and a digital audio interface compatible with the CM5 codec architecture. The modem's audio voltage domain (**1.8 V**) and MCLK handling shall be explicit. A generic or unidentified variant without confirmed audio capability is not acceptable. |
| MOD-4 | The modem interface and carrier power design shall be implemented against the current **SIM8260G-M2 V1.11 interface envelope**: separate regulated VBAT rail **3.135–4.4 V nominal 3.8 V**, **≥3 A supply capability**, **1.8 A Sub-6 peak** handling, **≥420 µF local capacitance** behind a GPIO-gated load switch, and **1.8 V bidirectional PCM/I2S** audio. The exact MPN/hardware revision/firmware remains a selection item to be confirmed; the interface envelope above is a hard design requirement until superseded by user-approved requirements revision. |
| MOD-5 | Exact USB, USB-SuperSpeed, PCIe/control, firmware-recovery, SIM, antenna/GNSS mapping, hardware revision, firmware level, lifecycle, stock, and height shall be established from the selected card's own documentation or written manufacturer/supplier confirmation before schematic release. Former RM520N-GL allocations shall not be assumed. **Antenna connection-point clarification (Rev 1.4):** the RF antenna connector(s) on the installed cellular modem card satisfy the carrier antenna connection point; no separate carrier RF connector is required. The carrier PCB shall account for routing the antenna cable from the modem card's antenna connection point to the edge of the PCB and shall provide the corresponding routing/exit clearance in layout. |
| MOD-6 | The modem's documented electrical/audio/power/antenna facts are not satisfied by a reseller product table or generic family feature list alone; end-to-end audio and system behavior remain verification items. |

---

## 4. Meshtastic and storage

| ID | Requirement |
|---|---|
| MSH-1 | The carrier shall provide a **Meshtastic card slot of M.2 or mini-PCIe type** per the project specification, with power, primary host **UART**, optional muxed USB, and antenna path. The currently confirmed selection is the RAK19713 mini-PCIe card under the direct-source exception EXC-2. **Antenna connection-point clarification (Rev 1.4):** the RF antenna connector(s) on the installed RAK19713 card satisfy the carrier antenna connection point; no separate carrier RF connector is required. The carrier PCB shall account for routing the antenna cable(s) from the card's antenna connection point to the edge of the PCB and shall provide the corresponding routing/exit clearance in layout. |
| STO-1 | The carrier shall contain an **M.2 2230 (Key M) slot** wired to the CM5 PCIe x1 lane so the CM5 can detect the drive, including the mandatory `PCIe_CLK_nREQ` and `PCIe_nRST` control signals. |
| STO-2 | **eMMC-equipped CM5:** the carrier shall support booting from the CM5 internal eMMC and presenting the M.2 2230 drive as a secondary drive. **eMMC-less (Lite) CM5:** the M.2 2230 drive shall be bootable (NVMe boot mode `0x6` / `BOOT_ORDER` configuration). |
| STO-3 | The carrier shall provide a **microSD slot reachable from the side of the PCB**. MicroSD operation shall work as USB mass storage on **both eMMC and Lite CM5 variants** through a USB card-reader controller on the **USB3-1 DP/DM pins 163/165** path. Direct SDIO microSD is **not** the selected architecture (see EXC-9). |
| STO-4 | The carrier shall provide a **SIM card slot reachable from the side of the PCB**, wired to the confirmed modem SIM interface. |

---

## 5. Display interface

| ID | Requirement |
|---|---|
| DSP-1 | The carrier shall provide the display connector for the **official Raspberry Pi Touch Display 2 (7-inch)**. The DSI connection shall carry **video and touch**; the touch input shall function without a separate USB touch connection. |
| DSP-2 | The display interface shall support the supplied **22-way to 15-way Standard–Mini Display FFC**. The host connector shall be a **bottom-contact, right-angle 22-position, 0.5 mm-pitch FFC receptacle** with **host-side metal contacts facing down** and **display-side metal contacts facing up**, reproducing the verified CM5IO-compatible MIPI0/J5 mapping. |
| DSP-3 | The MIPI0/DISP0 mapping shall use the CM5 MIPI0 pins and the verified CM5IO J5 signal mapping; MIPI1 remains spare. The display shall not consume the separately pinned USB3-0 interface. |
| DSP-4 | The carrier shall preserve the **official three-position GPIO display power cable interface** covering pins 2/4/6: **red 5 V on pin 2**, **black GND on pin 6**, and the **middle position covered** with **no third supply function invented**. The cable shall not be rewired, and the CM5IO +3.3 V rail shall not be used as display 5 V power. |
| DSP-5 | The exact low-profile mating implementation shall be verified for actual supplied-cable pitch, housing, center cavity, red-wire orientation, middle-position treatment, and final mated height. If the center cavity is blank, a present-but-NC center pin is the least-assumption implementation; no third function or cable rewiring is permitted. |

---

## 6. USB-C

| ID | Requirement |
|---|---|
| USB-1 | The carrier shall contain a **USB-C port at the bottom middle of the PCB**. |
| USB-2 | USB-C data in v1 shall be **USB 2.0 data only**; no USB-C SuperSpeed population is required or implied. The USB-C port shall support **device-mode data**, **recovery flashing**, and **host-mode data to peripherals** with explicit role/select behavior. Host mode alone shall not be treated as a substitute for recovery. |
| USB-3 | The USB-C data path shall use the CM5 dedicated USB 2.0 pins 103/105 through a GPIO-controlled USB 2.0 mux (USB-C data/recovery with optional Meshtastic USB). The design shall explicitly assign CM5 pin 101 `USB_OTG_ID`, pin 93 `nRPIBOOT`, and pins 94/96 `CC1`/`CC2` so normal operation and device-mode recovery do not conflict. |
| USB-4 | In **host mode**, the USB-C port shall **source 5 V VBUS** to attached peripherals with current limiting/protection. |
| USB-5 | When a USB-C cable is attached, the USB-C port shall provide **power delivery and battery charging** through the USB-PD sink/charger architecture (PWR-6, PWR-7, PWR-9). |

---

## 7. Audio and side buttons

| ID | Requirement |
|---|---|
| AUD-1 | The audio subsystem shall support **handset**, **speakerphone**, and **wired CTIA TRRS headset** modes, including earpiece receiver, speakerphone speaker, microphones with bias/PGA, 3.5 mm TRRS jack with detect, and jack-insertion routing. |
| AUD-2 | The audio codec/control shall use I2S audio and I2C control (plus required GPIO), with headphone amplification and processing for all required modes. |
| AUD-3 | Cellular call audio shall be routed bidirectionally between the confirmed voice-capable modem and the CM5 audio codec on a documented PCM/I2S path, with the modem's 1.8 V audio domain and MCLK handled explicitly. No modem audio route is approved until the exact modem hardware/firmware is confirmed. |
| BTN-1 | The carrier shall have **three buttons reachable from the side of the PCB**: **volume up**, **volume down**, and **lock/power**. Volume buttons shall connect to CM5 GPIOs; lock/power shall connect to CM5 `PWR_Button` **pin 92** and support short-press wake/shutdown and long-press forced shutdown behavior. |

---

## 8. Haptics, motion, environmental, and optical sensors

| ID | Requirement |
|---|---|
| HAP-1 | The carrier shall include a **vibrator motor/haptic actuator** with a dedicated driver controlled by the CM5 (I2C/GPIO/PWM as applicable), providing cell-phone haptic vibration when on silent. The haptic circuit shall include over-current/ESD protection and mechanical mounting/retention provisions; its installed height shall satisfy DIM-2. |
| IMU-1 | The carrier shall include a **9-axis IMU** providing accelerometer, gyroscope, and magnetometer data to the CM5 over I2C/SPI: accelerometer/gyroscope for screen auto-rotation and motion sensing, and magnetometer/e-compass for pedestrian navigation heading. The sensor shall be rigidly mounted with its axes documented and kept clear of avoidable magnetic/ferrous interference. |
| OPT-1 | The carrier shall include **proximity and ambient light sensing** positioned at the **top of the PCB** for optical exposure through the enclosure: proximity detection shall support ear detection to shut off the screen and disable touch during calls, and the ambient light sensor shall measure ambient light for display-brightness adjustment. The sensor shall interface to the CM5 (I2C plus interrupt) with an unobstructed optical path and no opaque covering over the apertures. |
| BAR-1 | The carrier shall include a **barometric pressure sensor** (absolute pressure, I2C/SPI to CM5) for faster GNSS altitude lock and indoor floor detection. Its pressure-sensing port/vent path shall remain open to ambient air and free of solder mask, flux, or enclosure obstruction. |

---

## 9. CM5 interface allocation

| ID | Requirement |
|---|---|
| CM5-1 | **Dedicated USB 2.0 (pins 103/105):** GPIO-controlled USB 2.0 mux between USB-C data/recovery and optional Meshtastic USB; explicit `USB_OTG_ID` (pin 101), `nRPIBOOT` (pin 93), and CC (pins 94/96) role/recovery handling per USB-2/USB-3. |
| CM5-2 | **USB3-0 (RX 128/130, DP/DM 134/136, TX 140/142):** candidate resource for the cellular modem after exact selected card/hardware revision is confirmed; not pre-assigned to RM520N-GL. `VBUS_EN` pin 111 controls external USB 3.0 port power; common gating and microSD-reader/modem power review is required. |
| CM5-3 | **USB3-1 (RX 157/159, DP/DM 163/165, TX 169/171):** host-peripheral USB microSD reader on DP/DM **163/165** for universal eMMC/Lite operation; common `VBUS_EN` power scheme shall be reviewed and verified. |
| CM5-4 | **PCIe x1:** `PCIe_CLK_nREQ` pin 102, `PCIe_nRST` pin 109, RX pins 116/118, TX pins 122/124 to the M.2 2230 slot; `PCIE_nWAKE` pin 104 optional and `PCIE_PWR_EN` pin 106 available. |
| CM5-5 | **MIPI0:** official display through verified CM5IO J5-compatible 22-pin FFC mapping: J5 pins 2/3 DPHY0_D0_N/P = CM5 115/117; 5/6 DPHY0_D1_N/P = 121/123; 8/9 DPHY0_C_N/P = 127/129; 11/12 DPHY0_D2_N/P = 133/135; 14/15 DPHY0_D3_N/P = 139/141; 17/18 CAM_GPIO0/1 = 97/100; 20/21 SCL0/SDA0 = 80/82; 22 +3.3 V = 84/86; J5 pins 1/4/7/10/13/16/19 = GND. MIPI1 is spare. |
| CM5-6 | **I2S:** audio codec. **I2C:** codec, charger, fuel gauge, haptic driver, 9-axis IMU, proximity/ALS, barometer, temperature sensor, and other non-MIPI devices; MIPI0 uses SDA0/SCL0 pins 82/80 for display. **UART:** Meshtastic primary and debug/other assignments as designed. **GPIO:** buttons, modem controls/rail gate, mux select, card detect, jack detect, charger interrupt/status, PD attach/power-good, fuel-gauge low-battery alert, sensor interrupts, haptic trigger/enable, power latch. |
| CM5-7 | **Direct SDIO (CM5Lite-only):** not the selected microSD architecture; SDIO pins are not approved for the microSD function. |
| CM5-8 | **Status/sensor data and indicators (Rev 1.4):** The carrier shall include **no indicator lights/LEDs**; all status indications shall be rendered on the PiPhone screen by CM5 software. All carrier status and sensor data — including battery voltage/state-of-charge/low-battery alert, USB-C attach/PD/charger status, faults and telemetry, board temperature, USB host fault, IMU, proximity/ALS, barometric pressure, haptic control/status, modem/Meshtastic control/status and card/SIM detection, and audio/jack state — shall be routed to the CM5 module (via I2C, GPIO interrupt/status, USB, UART, or the documented audio interface) so the PiPhone can process, display, and act on it. |

---

## 10. Part requirements and selection criteria

| ID | Requirement |
|---|---|
| SEL-1 | Every part selected shall satisfy all mandatory requirements in this document. Among otherwise valid choices, selection criteria apply in this **strict priority order**: **(a) availability of the component in stock at digikey.com; (b) component height does not cause the total installed stack to exceed the 10 mm hard limit; (c) reviews and availability of documentation; (d) power consumption and physical size.** |
| SEL-2 | Parts shall have adequate documentation/reviews and suitable package/land-pattern readiness. Every custom or package-sensitive symbol/footprint shall satisfy the project physical pin-map acceptance contract (drawing view, orientation, duplicated leads, exposed pads, readback, and rendered inspection where required) before use in the real schematic. |
| SEL-3 | Each major component whose design power budget is below its maximum capability shall have that reduced budget and implementation documented in the final design (PWR-4). |
| SEL-4 | Final stock, MPN, package/suffix, lifecycle, and footprint checks shall be repeated at BOM time. No parts or fabrication shall be ordered without final checks and user approval. |
| SEL-5 | All design comments and documentation shall live in markdown files, never inside the schematic or PCB design files. |

---

## 11. Approved exceptions and how to deviate

The following are the **only** approved deviations from the general specifications/criteria. Each is
limited to its stated scope; all other hard requirements and selection criteria remain mandatory.

| ID | Base policy / conflict | Approved exception and required deviation procedure |
|---|---|---|
| EXC-1 | SEL-1(a) DigiKey stock first for the cellular modem | The **cellular modem** may be sourced from a similarly large, reputable non-DigiKey retailer with sufficient stock when DigiKey stock is unavailable. Document the exact order code, supplier, stock, hardware revision, firmware/audio capability, lifecycle, and price; obtain written manufacturer/supplier confirmation where required; recheck at BOM. All other criteria and hard limits still apply. |
| EXC-2 | SEL-1(a) DigiKey stock first for the Meshtastic card | The confirmed **Meshtastic card (RAK19713)** may be sourced directly from RAK in place of DigiKey stock. Recheck stock/lifecycle at BOM; all other criteria and requirements still apply. |
| EXC-3 | SEL-1(a) DigiKey stock first for the battery pack | **DigiKey is preferred, but any reputable distributor or manufacturer with sufficient stock** is valid for a stock factory-terminated battery pack that meets all BAT requirements. Document the source, stock, exact MPN, pack/connector/lead specifications, discharge rating, capacity, dimensions, and safety/certification evidence. This is a sourcing exception only; no custom pack, retermination, adapter, or connector swap is approved. |
| EXC-4 | Build spec §3.e reference battery area/connector type (MIKROE-4475, 99 × 67 × 8.1 mm, XH2.54-2P) | The **selected stock factory pack governs** the cutout envelope and connector type; MIKROE-4475 is reference-only and **XH2.54-2P is not mandatory**. The cutout shall be one continuous opening sized to the selected pack with clearance, pack thickness ≤10 mm, and carrier connector of the correct opposite mating gender/same connector type as the pack's shipped plug. |
| EXC-5 | Build spec §3.c battery connector at the bottom of the carrier; DIM-4 cutout restriction | The battery connector shall be **top-side at the edge of the cutout facing the cell** (not required to be at the board bottom). It **may overhang into the cutout or be wire-connected to a connector entering the cutout**. In that specific location the connector has its own **≤10 mm height limit** and its complete envelope shall be included in cutout clearance so it does not impede battery fit. This is not a general exemption for other top-side hardware. |
| EXC-6 | Build spec §2.b "total thickness of entire PCB with compute module installed and any other hardware" 10 mm limit | The 10 mm hard limit covers the **carrier PCB plus hardware directly installed on it**, including CM5, M.2/mini-PCIe hardware, other directly mounted components, display FFC and power-cable attachment points, and a directly mounted battery connector. **Excluded from that stack:** case-mounted display body (**14.92 mm depth excluding protective film**, checked separately as a case/chassis envelope) and battery body in the cutout (**separate ≤10 mm battery thickness check**). The battery connector in the EXC-5 overhang/wire location is governed by its own ≤10 mm limit and cutout-clearance requirement. |
| EXC-7 | Display power-cable implementation | The **official three-position GPIO cable** shall be preserved: 5 V pin 2, covered middle, GND pin 6. **No rewired-cable deviation and no invented third electrical function** are approved. The CM5IO +3.3 V rail shall not supply display 5 V. Exact low-profile mating part, middle-position treatment, and installed height remain selection/verification work. |
| EXC-8 | General USB-C capability assumptions | USB-C in v1 carries **USB 2.0 data only**; no SuperSpeed population is required or implied. It shall support device data, recovery flashing, host data, 5 V host VBUS sourcing, USB-C power delivery, and battery charging; explicit role/select and recovery behavior are required. Host mode alone is not recovery. |
| EXC-9 | Build spec/microSD architecture options | The microSD architecture is **universal USB card reader on USB3-1 DP/DM pins 163/165** for eMMC and Lite CM5 variants. Direct SDIO microSD (CM5Lite-only) is **not approved** as the selected architecture. |
| EXC-10 | Battery replacement/modification options | **No custom pack, retermination, adapter, or connector-swap exception is approved or permitted.** The stock factory pack and matching connector are mandatory; if no suitable stock pack exists, the selection remains open rather than modifying a pack. |
| EXC-11 | SEL-1(a) Digi-Key stock first when Digi-Key has no in-stock part that satisfies these requirements | The user authorized continuing research and selection from part availability outside Digi-Key **only when Digi-Key has no in-stock part that satisfies `requirements.md`**. In that case a similarly reputable distributor or manufacturer with sufficient documented stock may be used. The selection record shall state why the part was necessary, why the alternate supplier is as solid a candidate as Digi-Key, exact MPN/order code, stock evidence, and lifecycle status; recheck at BOM. This exception does not relax any other requirement or selection criterion. |

---

## 12. Compliance and change control

1. Each requirement ID shall be traceable through schematic review, PCB review, independent audit,
   and hardware verification. Missing evidence shall be reported as unavailable, never as a pass.
2. Any proposed deviation not listed in Section 11 is invalid until the user approves it and this
   document and `changelog.md` are updated.
3. Selection of exact parts in Phase 1 must satisfy this document; no selection may silently relax
   a hard limit or exception scope.
4. No claims of G0–G7 completion or hardware compliance are made by this document itself.
