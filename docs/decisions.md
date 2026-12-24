# PiPhone — Major Component Decisions (§5.b)

Status: **Rev 0.14 — Phase 1 complete including user-added phone functionality; G1 satisfied; Phase 0 selections retained; requirements Rev 1.2.**
User-confirmed selections and geometry from Revs 0.5/0.6 remain in force except where this revision
identifies a conflict requiring a new decision. Date: 2026-12-21 · Project: `schematics/piphone.kicad_pro`
(KiCad 10.0).

Earlier confirmation summary: RAK19713, E-Switch buttons, codec selection, USB 2.0 mux concept,
118 × 189 mm outline, right-edge battery cutout, and side-edge assignments were confirmed. The earlier
RM520N-GL selection is **superseded** by the user's 2026-12-21 choice to **change to a voice-capable
modem**, which superseded the Rev 0.12c disposition to keep GL and validate PCM. At Rev 0.12g the user
selected **SIM8260G-M2** as the technical lead for 5G data and voice, prioritizing global support and
then US support, and approved a reputable non-DigiKey source with sufficient stock. The proposed exact
order code is Techship `S2-10D2D-Z32KD` with firmware `22131B05X62M44A-M2`. This is the selected
design direction, not a claim that supplier hardware-revision/firmware verification or system-level
height validation is complete. Final analog audio topology and the end-to-end cellular call-audio path
remain unapproved.

At Rev 0.12i the user selected **existing stock factory packs only** and expressly rejected a custom
pack or connector swap. The Rev 0.12h conditional connector-exception path is therefore superseded;
no battery connector exception is approved. The selected pack must have the exact required factory plug,
wire gauge, current capability, cutout fit at ≤10 mm thick, at least **three hours of heavy use**, and
adequate wire size/length. Wire length is **2 inches preferred and absolutely not less than 1 inch
excluding the connector**. No individual battery or connector is approved by this policy alone.

For the battery connector specifically, the user also clarified that it may overhang the carrier into
the cutout, or be connected by wire to a connector entering the cutout. In that location it is not treated
as directly installed PCB hardware for the carrier-PCB stack; the connector itself must still be **≤10 mm
tall**, and its complete envelope must be included in the cutout clearance so it does not impede the
selected battery. This is a battery-interface location clarification, not a general exemption for other
top-side hardware.

At Rev 0.12j the user approved **`requirements.md` Rev 1.0 as the source of truth and hard-limit
baseline** for all further carrier-PCB development. All entries that were unclear or conflicted across
the markdown records were clarified by the user before inclusion. Key clarified requirements: on
battery, **total battery power <15 W AND total battery current <5 A** (both hard ceilings); CM5 **7 W**
initial battery budget with a documented **5 W** software-cap fallback permitted only if needed for
power budgeting; display **1.75 W max** at **70% brightness locked on battery**; power supplies must
always deliver required voltage; major-component budgets below maximum capability must be documented.
With **USB-C power connected (excluding charging): 25 W total** — CM5 **12.5 W**, carrier PCB remaining
**12.5 W** — plus a **separate thermally managed battery-charging budget** and required thermal/power
detection and limiting circuitry. Battery capacity **≥5000 mAh floor**, pack/interface rated to sustain
**5 A/15 W worst-case output continuously**, selected stock factory pack governs cutout and connector
(MIKROE-4475/XH2.54-2P reference-only), DigiKey preferred but any reputable stocked source allowed,
no custom/retermination/adapter/connector swap, and the 3-hour heavy-use target is achieved via
low-power/software modes rather than 3 h at full 15 W. USB-C supports device/recovery/host data and
sources 5 V host VBUS plus power delivery/charging when attached. Hard outline limit is only the
120 × 189.5 mm display outline; 118 × 189 mm and 1.6 mm four-layer are design choices. Modem
requirements are criteria-based (M.2/mini-PCIe, 5G data+voice, documented bidirectional PCM/I2S,
global-first/US-second) plus the locked current SIM8260G-M2 V1.11 power/audio interface envelope;
exact MPN/hardware revision/B05 was the G0 selection confirmation item at Rev 0.12j, closed at
Rev 0.12k (§7).

At Rev 0.12k the remaining Phase 0/G0 selections and evidence were completed and **G0 is satisfied**.
The exact modem order code/firmware and stock, battery pack/interface, display mating interface,
module sockets/CM5 connectors, and selected-system height checks are recorded in §7 below.
`requirements.md` Rev 1.1 adds the user-authorized Digi-Key unavailability exception EXC-11 used
for the battery mating connector. Residual implementation and hardware verification items are
assigned to Phases 1–7 and are not unresolved G0 design-input blockers.

Decision criteria (spec §5.b.i, in strict priority order; restated with exceptions in `requirements.md`):

| # | Criterion |
|---|-----------|
| a | Availability of the component in stock at digikey.com |
| b | Component height does not push the total installed stack above 10 mm (hard limit, §2.b) |
| c | Reviews and availability of documentation |
| d | Power consumption and physical size |

Per §6, all design commentary lives in markdown files, never in the schematic or PCB files.

---

## 1. Fixed platform decisions

### 1.1 Compute module — Raspberry Pi Compute Module 5 (mandatory)

- One carrier footprint supports CM5 4 GB/8 GB RAM and eMMC/Lite variants, satisfying the
  eMMC-agnostic requirement. Official evidence also lists other RAM/eMMC options; they are not
  required by this project.
- Module outline: 55 × 40 mm. The feature list gives 4.7 mm; §4.1.1 gives a 4.6 mm bare-module
  depth, 1.24 mm ±10% module PCB, and mounted heights of **4.94 mm or 7.44 mm** depending on the
  carrier connector stack.
- Official carrier connector choices (CM5 datasheet Release 5, build 17/12/2026, §4.1.1):
  - `10164227-1001A1RLF`: 1.5 mm stack, no clearance underneath CM5.
  - `10164227-1004A1RLF`: 4.0 mm stack, 2.5 mm clearance underneath CM5.
- DigiKey search evidence on 2026-12-20: `10164227-1001A1RLF` showed 0 on hand; `10164227-1004A1RLF`
  showed 1,132. Thus the 4.0 mm connector is the stock-priority candidate; its **9.04 mm** PCB-bottom
  zone leaves only **0.96 mm** for all other directly installed hardware, so it is not yet a system
  pass. Exact footprint and drawing verification remain Phase 1.
- Official pin facts (CM5 datasheet Release 5, §4.2 and Appendix B):
  - `PWR_Button`: **pin 92**; short press wakes/shuts down, long press forces shutdown.
  - Dedicated USB 2.0: `USB_N` **pin 103**, `USB_P` **pin 105**. `USB_OTG_ID` is **pin 101**
    (internally pulled up; grounded = host with the correct OS driver), and `nRPIBOOT` is
    **pin 93** (low forces USB recovery boot). `CC1`/`CC2` are pins **94/96**. The final USB-C
    role and recovery configuration must therefore be designed explicitly; recovery is not
    obtained by simply selecting host mode.
  - USB3-0: RX pins 128/130, USB 2.0 DP/DM pins 134/136, TX pins 140/142.
  - USB3-1: RX pins 157/159, USB 2.0 DP/DM pins 163/165, TX pins 169/171.
  - `VBUS_EN` pin 111 enables external power switching for the USB 3.0 ports.
  - PCIe: `PCIe_CLK_nREQ` pin 102, `PCIe_nRST` pin 109, RX pins 116/118, TX pins 122/124;
    `PCIE_nWAKE` pin 104 is optional; `PCIE_PWR_EN` pin 106 is available.
  - MIPI0 pins 115–141 are **separate physical pins interleaved with** USB3-0 pins; the pin table
    assigns MIPI0_D*/C* and USB3-0-* to different numbers. **Using MIPI0 for the display does not
    consume USB3-0.** The old CM4 CAM0/DSI0 names in Appendix B must not be used to infer a
    MIPI0/USB conflict on CM5. USB3-1 is likewise separately pinned from MIPI1.
- SDIO is explicitly **CM5Lite-only** (CM5 datasheet §2.7 and pin table). SD cards require a power
  switch controlled by `SD_PWR_ON` pin 75. Non-Lite modules do not expose the documented SDIO
  function; coexistence cannot be assumed.
- Current official Raspberry Pi bootloader documentation lists **boot mode `0x6` / `NVME` for CM4,
  CM5, Pi 5, and 500+**. `BOOT_ORDER` must include mode 6 for NVMe boot. Hardware verification remains
  a Phase 7 test; this is not a claim that a CM5Lite has already booted from the proposed slot.

### 1.2 Battery reference — MIKROE-4475 / MLP806696 (§3.e)

**Rev 0.12j clarification (governs over the historical research below; see `requirements.md`):**
- The **selected stock factory pack governs** the cutout envelope and connector type. MIKROE-4475 is
  **reference-only** and **XH2.54-2P is not mandatory**. The carrier connector must be the correct
  opposite mating gender/same connector type as the selected pack's shipped plug.
- The selected pack must be a **stock factory-terminated pack only** (no custom pack, retermination,
  adapter, or connector swap), **≥5000 mAh**, rated to sustain the **full 5 A / 15 W worst-case output
  continuously**, fit the cutout at **≤10 mm thick** with clearance, and have **≥1 inch wire excluding
  connector** (2 inches preferred). Higher capacity is preferred, but physical size, availability, and
  price take priority above the 5000 mAh floor.
- **DigiKey is preferred, but any reputable distributor/manufacturer with sufficient stock is valid**
  for the battery under the approved sourcing exception; document stock, exact MPN, plug/lead,
  discharge, capacity, dimensions, and safety/certification evidence.
- Battery longevity toward the 3-hour heavy-use target is achieved through low-power component
  selection, low-power modes, sleep/shutdown capability, and software—not by requiring 15 W continuous
  for 3 hours. The pack/interface must still be rated for continuous 5 A/15 W worst-case output.
- Earlier TinyCircuits 1 Ah candidates below are historical/research-only and do not meet the
  5000 mAh/reduced-current gates; no battery or connector is accepted.

- DigiKey `1471-MIKROE-4475-ND`; search evidence on 2026-12-20 showed **20 in stock**. Recheck at BOM.
- Manufacturer specification **MLP806696 6000mAh 3.7V, Ver A/0, 2018-05-12** gives assembled maximum
  dimensions **99.0 × 67.0 × 8.1 mm** and plug **XH2.54-2P** (assembly table, p. 6).
- The same manufacturer specification includes a PCM/protection board and its BOM (pp. 9–10). The
  project requirement is to design **as if the battery has no protection**, so the carrier must provide
  charging, over/under-voltage, over-current, short-circuit, and thermal protection and must not rely on
  the reference battery's PCM.
- The reference defines the cutout envelope and XH2.54-2P plug type, but does not specify a carrier
  header height. Under the confirmed §2.b datum, the battery body in the cutout is excluded from the
  carrier stack, the user requires its thickness to be ≤10 mm, and the battery connector is included.
  The reference body's **8.1 mm** thickness meets that separate thickness criterion numerically. A
  **generic screening assumption only:** an approximately 9.8 mm vertical XH mating header with a
  1.6 mm carrier gives approximately **11.4 mm** from PCB bottom and would fail; the reference vertical
  XH interface is therefore not viable under this stack.
- **Approved battery/interface deviation (Rev 0.12c):** the user permits a different low-profile
  battery whose shipped plug matches the carrier connector. Battery availability and the correct
  opposite mating gender/same connector type are mandatory selection criteria. No specific replacement
  cell, SH, PicoBlade, or other MPN is approved yet; exact battery/connector selection and cutout fit
  remain Phase 0/1 work.
- **Battery connector location (Rev 0.12c):** the §3.c bottom-location language is removed. The
  connector is **top-side**, at the edge of the cutout facing the battery, with placement adjustable
  for carrier design, part fit, accommodation of the cell, and ergonomics. It must mate with the
  correct opposite gender and same connector type as the selected battery's shipped plug.
- **Replacement battery candidates for Phase 1 (not approved):** TinyCircuits **ASR00008** is a
  3.7 V, 1.1 Ah pack with a **JST SHR-02V-S-B** shipped plug and listed **SM02B-SRSS-TB(LF)(SN)**
  mating part; DigiKey showed it in stock. Its DigiKey summary is 40.5 × 41.5 × 6.1 mm, while the
  current manufacturer drawing gives a **43 × 42 × 6.5 mm maximum envelope**. **ASR00012** is a
  3.7 V, 1.0 Ah pack with the same SH plug family; DigiKey/legacy data says **50.8 × 33.5 × 5.9 mm**,
  but current manufacturer data gives a **43 × 32 × 8.5 mm maximum envelope**—see the conflict below.
  Both packs include PCM; the carrier must still be designed and protected **as if the cell were
  unprotected**. Capacity, current capability, exact revision and swelling clearance remain open.
- **SH header candidates (not approved):** JST **BM02B-SRSS-TB** is a 1.0 mm, 1 A top-entry SH
  header. DigiKey search showed **35,137 in stock** and bare insulation height **4.25 mm**. The JST
  **SH/SHR crimp-plug assembly drawing** gives a **(6.3) mm reference mated height**, so the corrected
  preliminary carrier-bottom calculation is **1.6 + 6.3 = 7.9 mm**, subject to lead orientation,
  footprint and cutout verification. The previously listed **4.9 mm** value belongs to an SR/IDC
  assembly and must **not** be used for the SHR crimp plug. JST **SM02B-SRSS-TB** side-entry has a
  **2.95 mm** assembled height (preliminary **4.55 mm** with the carrier), but the US DigiKey result
  showed **out of stock**; do not substitute stock from another region without approval. The shipped
  **SHR-02V-S-B** plug is the required mating gender/type for these SH-header candidates; contacts
  are sold separately if a custom lead is needed.
- No specific replacement cell or header is accepted until capacity, current rating, availability,
  footprint, lead routing and cutout fit are verified in Phase 1.
- **Rev 0.12e interface/current research:** TinyCircuits identifies `SHR-02V-S-B` as the shipped
  female-socket plug and `SM02B-SRSS-TB(LF)(SN)` as its side-entry male-header mate; crimp contacts
  are separate. `BM02B-SRSS-TB` is the opposite top-entry male header. US DigiKey observations were
  97 ASR00008 (`1832-1044-ND`), 156 ASR00012 (`1832-1053-ND`), 33,150 SH housings, 35,137 BM headers,
  but **0 SM headers** (3,000 expected 2027-02-24). Recheck at BOM.
- ASR00008's current TinyCircuits page gives **40 ±3 × 40 ±2 × 6 ±0.5 mm** (drawing-envelope maximum
  43 × 42 × 6.5 mm), not just the narrower DigiKey summary. ASR00012 has a documentation conflict:
  DigiKey/legacy data says **50.8 × 33.5 × 5.9 mm**, while the current TinyCircuits page/Detailed Rev.1
  and MSDS describe **40 ±3 × 30 ±2 × 8 ±0.5 mm** (maximum 43 × 32 × 8.5 mm). ASR00012 therefore
  cannot be mechanically approved without manufacturer clarification and measurement of the supplied
  revision, leads, PCM, and swelling clearance.
- Both TinyCircuits packs specify only **1.1 A / 1.0 A maximum charge/discharge**, and the 2-position
  SH interface is rated **1 A per contact**. The former RM520N-GL peak alone would ideally require
  approximately **4.4 A from a 3.0 V battery** at 3.3 V output before losses and other loads; that old
  modem is no longer selected, but its example demonstrates why a 1 A interface cannot be assumed
  adequate. The replacement modem's peak and the complete battery-only CM5/modem/charge load profile
  are now mandatory selection inputs. **Neither SH-linked pack/header is approved or current-capability
  verified.** A higher-current matching-plug battery/interface or an explicit reviewed architecture
  decision remains necessary if the verified load exceeds the interface rating.

#### Rev 0.12h battery selection policy and connector research — superseded by Rev 0.12i stock-only rule

- **USER POLICY:** use a suitable battery connector that supports the full amperage required by the carrier
  and all installed components. First seek a manufacturer that already ships the needed connector installed
  on the battery. If none does, a connector-swap exception must be explicitly approved before retermination;
  it is **not approved yet**. The connector exception is the only exception permitted for the battery.
- **Non-negotiable selection gates:** the assembled battery must fit the required cutaway zone with thickness
  ≤10 mm; the cell/pack and interface must support the complete carrier/installed-component load; and the
  battery rating must provide at least **three hours of heavy use**. The installed wire size and length must
  support an approved connector swap. Use **at least 2 inches (50.8 mm) of wire where possible; under no
  circumstances accept less than 1 inch (25.4 mm) excluding the connector**. Lead routing, strain relief,
  swelling clearance, certifications, availability, and the final current/thermal budget remain verification
  items. The earlier “matching shipped plug” path therefore remains preferred, not a substitute for these gates.
- **Connector candidate, not an accepted system:** Molex **Pico-Lock 2.00 mm**, right-angle SMT header
  **205338-0002**, mates with receptacle housing **2053410202** and the applicable **205342** crimp terminal.
  The terminal **2053425028** covers AWG 20–22. Molex’s family data gives a **2.60 mm mated height**, hence a
  preliminary **1.6 + 2.60 = 4.20 mm** stack from carrier PCB bottom. For a two-circuit interface, the
  reference derating table lists **6.5 A with AWG 20** and **5.0 A with AWG 22**; these are connector ratings,
  not proof that a battery, lead, PCB, or complete load is adequate. Exact header stock, footprint, pin 1,
  orientation, mating direction, and retained-part acceptance remain Phase 1 work.
- The factory-pack search must identify the exact shipped housing/gender, terminals, wire gauge/length,
  cell configuration, continuous and pulse discharge ratings, assembled dimensions, certifications, and stock.
  No pack has been found that closes all Rev 0.12h gates. If a suitable factory-plug pack cannot be found,
  request the separate connector-swap exception rather than silently reterminating a cell.
- Research exclusions remain: JST XH has only a 3 A/AWG 22 rating and is unproven for the complete load; the
  modem alone at an illustrative 90% conversion efficiency requires about **2.53 A from a 3.0 V battery**,
  leaving only 0.47 A for other loads. JST VH provides higher current but its **10.5 mm** header height plus
  the 1.6 mm carrier gives **12.1 mm**, failing the direct-mounted-hardware limit. The Pulse 6000 mAh pack
  with a B2P-VH plug is **130 × 43 × 8.5 mm**, too long for the reference cutout and was shown sold out.
  The thin LP4690114 XHP-2 candidate is **90 × 115 × 4.6 mm**, does not fit the approximately 99 × 67 mm
  reference envelope in either orientation, and lists only 3.0 A maximum discharge.

#### Rev 0.12i stock-only battery research and load screen

- **USER DECISION:** only an existing off-the-shelf factory-terminated pack may be selected. A custom
  pack, retermination, adapter, or connector-swap exception is not approved. The pack must have the exact
  required plug and wire gauge, support the complete load and at least three hours of heavy use, fit the
  cutout at ≤10 mm thick, and be available in stock. The battery connector may overhang into the cutout or
  be wire-connected into it, subject to the connector's own ≤10 mm height limit and a cutout envelope that
  preserves battery fit.
- **Factory-plug candidate rejected:** Akyga `LP906090` (Ropla `AKY0900`) is a 3.7 V, 6000 mAh pack with
  a factory `Molex 2053410203` three-position, 2.00 mm Pico-Lock receptacle and 150 mm leads. Its
  manufacturer approval sheet gives a maximum assembled envelope of **92.5 × 61 × 9.5 mm**, red/black
  power leads and yellow NTC lead all **AWG 26 UL1007**, and maximum discharge **1C = 6 A**. Ropla showed
  **0 pcs in stock** when checked. Molex's 2.00 mm derating table gives only **3.5 A per contact for a
  three-circuit AWG 26 interface with all circuits powered**. Thus the exact housing match does not make
  this pack suitable: its wire/connector current capability and stock fail the current search gates.
- **Preliminary simultaneous load screen, not a final budget:** the official CM5 datasheet Appendix B.3
  says to accommodate **5 V up to 2.5 A** (12.5 W); SIM8260G-M2 V1.11 gives **1.8 A at typical 3.8 V**
  (6.84 W). At a 3.0 V battery and an illustrative 90% conversion efficiency, those two alone require
  `(12.5 + 6.84) / (3.0 × 0.90) = 7.16 A`, before the display, storage, Meshtastic, audio, protection,
  charging and other carrier loads. The final budget must establish whether simultaneous maxima are required
  and include every installed load; no final current pass is claimed.
- The 2.00 mm Pico-Lock is not an adequate connector for that preliminary case: its ratings are **6.5 A**
  for two circuits/AWG 20 and **5.5 A** for three circuits/AWG 20, with lower ratings at larger AWG numbers.
  The 3.00 mm Pico-Lock family offers **10 A** for two circuits/AWG 16, **9 A** for three circuits/AWG 16,
  **8 A** for three circuits/AWG 18 and **7 A** for three circuits/AWG 20, with **3.80 mm mated height**.
  It remains only a connector candidate because the user requires a stock factory pack; no such pack has
  been accepted.
- JST VH top-entry headers are **10.5 mm** above the PCB and fail even the connector's own 10 mm limit if
  relocated into the cutout. VH side-entry headers (`B2PS-VH`/`S2P-VH`) are documented at **8.5 mm** above
  the PCB: their direct-carrier stack would be **10.1 mm** and fail that datum, but a connector specifically
  relocated into the cutout/on a wire may be evaluated against its own **≤10 mm** limit. Exact mating,
  wire gauge/current, stock pack and cutout clearance remain open; neither option is approved.

### 1.3 Display — official Raspberry Pi Touch Display 2, 7-inch (§3.a)

- Official product brief `RP-008387-DS`: **120.24 × 189.32 mm**, depth **14.92 mm excluding protective
  film**. The online documentation rounds these to 120 × 189.5 mm and 15 mm. The approved 118 × 189 mm
  PCB outline fits both outline statements.
- Under the user-confirmed §2.b datum, the display is case-mounted and its body is excluded from the
  carrier-PCB height calculation. The display FFC and power-cable attachment points directly installed
  on the carrier are included; the 14.92 mm body depth remains a separate case/chassis envelope check.
- The DSI connector carries **video and touch**; no separate USB touch connection is required. CM5
  compute-module setup requires the appropriate overlay, including `,dsi0` when MIPI0/DISP0 is used.
- The supplied cable is **22-way to 15-way Standard–Mini Display FFC** for Pi 5/CM5-class hosts.
- Official CM connection instructions require **host-side metal contacts facing down** and
  **display-side metal contacts facing up**. The CM5IO-compatible host connector is a bottom-contact,
  right-angle 22-position, 0.5 mm-pitch FFC receptacle; CM5IO uses `FH12-22S-0.5SH` (2 mm connector
  height). Exact suffix/stock and footprint verification remain Phase 1.
- The supplied power cable has an **official three-position GPIO mating interface** covering pins
  2/4/6: red 5 V on pin 2, black GND on pin 6, with the middle position covered but no third supply
  wire specified in the official instructions. At Rev 0.12c the user selected to **preserve this
  three-position cable**; no rewired-cable deviation is approved. Treat it as **5 V / covered-middle /
  GND**, not as an invented third electrical function. Exact low-profile mating part, middle-position
  treatment and installed height remain Phase 1 work. The CM5IO J5 +3.3 V rail is not the display’s
  5 V supply.
- **Rev 0.12e mating-interface research:** Raspberry Pi documentation does not identify the GPIO-end
  plug's manufacturer/family/MPN. Owner evidence describes a single-row 2.54 mm Dupont-style female
  crimp interface with an inaccessible middle contact, but that is not an exact manufacturer
  identification. Conditional candidate only: Harwin **M20-8890345**, DigiKey **952-3232-ND**, an
  unshrouded/non-polarized three-position right-angle SMT male header, 2.54 mm pitch, **2.50 mm**
  height above PCB, 3 A/contact; DigiKey showed **4,003 in stock** and Active. Header-only stack is
  **1.6 + 2.5 = 4.10 mm**. The tape/reel `M20-8890345R` packaging variant is a different MPN and must
  not be silently substituted. Actual supplied-cable pitch, housing, center cavity, red-wire
  orientation, mating, and final mated Z-height must be verified before approval. If the middle cavity
  is blank, a present-but-NC center pin is the least-assumption implementation; no third function or
  cable rewiring is approved.

---

## 2. Geometry and §2.b height datum

### 2.1 Confirmed geometry (Rev 0.5 / Rev 0.6)

- **Top face:** all components and connectors, including the battery connector (single-sided assembly).
  At Rev 0.12c the user removed the §3.c bottom-location language: the battery connector is top-side,
  at the edge of the cutout facing the cell, with placement adjustable for fit and ergonomics. The
  carrier connector must have the correct opposite mating gender and same type as the selected
  battery's shipped plug.
- **Edges:** buttons, microSD, and SIM remain side-accessible.
- **Outline:** approved **118 × 189 mm**, within the display outline.
- **Battery cutout:** one continuous opening at the right edge near the bottom. The cell sits in the
  void, not on the PCB; the battery connector is on the top face adjacent to the cutout.
- **Bottom strip:** bottom-center USB-C plus audio hardware and structural mounting provisions.
- **Right edge:** lock/power and volume up/down above the cutout; battery opening also on this edge.
- **Left edge:** SIM and microSD. **Top edge:** display FFC/power and earpiece.
- All four card connections remain above the battery area; power flows upward from the bottom strip
  through the power band.

### 2.2 Height datum — CONFIRMED by user; exact stack-up remains open

The user confirmed the §2.b interpretation at Rev 0.12b:

- The limit covers the **carrier PCB plus hardware directly installed on that PCB**. This includes
  the CM5, M.2/mini-PCIe cards and sockets, other directly mounted components, the display FFC and
  power-cable attachment points, and the battery connector.
- The **case-mounted display body is excluded** from the carrier-PCB height calculation. Its
  14.92 mm depth is a separate case/chassis envelope check; the ribbon-cable attachment point on
  the carrier is included.
- The **battery body sits in the continuous cutout and is excluded** from the carrier-PCB stack.
  The user also requires the battery thickness itself to remain ≤10 mm. A battery connector directly
  mounted on the carrier is included in the 10 mm calculation. At Rev 0.12i the user separately permits
  that battery connector to overhang into the cutout or be wire-connected to a connector entering it;
  in that specific location the connector has its own **≤10 mm** height limit and must be included in
  the cutout clearance.

For the preliminary budget, use **carrier PCB bottom = 0 mm**, carrier PCB top = 1.6 mm, and the
highest directly installed top-side point ≤10 mm. The reference table immediately below is the
Rev 0.12b screening (MIKROE-4475 reference battery); selected Phase 0 values are in §7 and the
Rev 3.11 `rough-layout.md` tables. The official mounted CM5 heights give:

| Carrier-PCB-bottom stack; battery body/display body excluded | 1.5 mm CM5 stack | 4.0 mm CM5 stack | Result |
|---|---:|---:|---|
| Carrier PCB bottom → highest direct top-side hardware | **6.54 mm** | **9.04 mm** | Both CM5 zones are ≤10 mm; this is not a system pass |
| Carrier PCB top → highest direct top-side hardware (informational) | **4.94 mm** | **7.44 mm** | Does not include the 1.6 mm carrier thickness |
| Battery body thickness in the cutout (separate criterion) | **8.1 mm maximum** | **8.1 mm maximum** | Meets the ≤10 mm thickness criterion; cutout/chassis seating remains open |
| Case-mounted display depth (separate envelope) | **14.92 mm excluding film** | **14.92 mm excluding film** | Excluded from carrier stack; case/chassis must accommodate it |

A generic approximately 9.8 mm vertical XH mating header would give **1.6 + 9.8 = 11.4 mm** under
the confirmed carrier-PCB-bottom datum and would fail. This is a screening assumption, not an
official battery specification; the actual battery connector/cable and display power interface
remain TBD. No system-level height PASS is recorded until every exact part, attachment point, and
seating dimension is verified.

---

## 3. Component selections and integration evidence

### 3.1 Cellular modem — SIM8260G-M2 selected; G0 closed at Rev 0.12k (§7)

- **USER DECISIONS at Revs 0.12e/0.12g (2026-12-21): change to a voice-capable modem, then select
  the technical lead with global-first/US-second support.** These expressly supersede the Rev 0.12c
  disposition to keep RM520N-GL and validate its ttyUSB PCM candidate. RM520N-GL must not be wired as
  the current selection. The user selected **SIM8260G-M2** for 5G data and voice and approved a
  reputable alternate source when DigiKey stock is unavailable. The proposed exact order code is
  Techship `S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2`; supplier confirmation of its hardware
  revision and B05 call-audio firmware remained a pre-Rev 0.12k G0 blocker; G0 closure/evidence is
  recorded in §7, with B05-specific call-audio hardware validation remaining Phase 7.
- The former Quectel evidence is retained only as historical comparison: RM520N-GL was M.2 Key B
  3052 with USB backhaul and a documented **3.0 A continuous / 4.0 A peak** requirement. Quectel
  RM520N Series Specification V1.7 distinguished GL optional VoLTE from EU/GP digital audio/VoLTE,
  with digital audio marked under development; forum evidence also described GL as data-only. The
  ttyUSB note was a test procedure, not supported PiPhone end-to-end call audio. None of those GL
  pin, antenna, power, or sourcing statements is a current replacement-modem allocation.
- The replacement must be an exact **M.2 or mini-PCIe 5G** card with documented **bidirectional
  PCM or I2S call audio**, suitable regional bands, verified lifecycle/supply, and a complete power
  and height budget. Apply §5.b.i in order: DigiKey stock, ≤10 mm installed height, documentation/
  reviews, then power/size. **Exception approved only for this modem at Rev 0.12g:** a similarly large,
  reputable non-DigiKey retailer may be used when it has sufficient stock of the selected modem.
  Exact USB/recovery pins, audio pins and voltage domains, antenna mapping, peak current, hardware
  revision, and firmware level must be established from the selected card's own documentation or
  written manufacturer/supplier confirmation. A reseller product table or a generic family feature
  list alone is not end-to-end validation.
- **Previous RM520N-GL USB3-0 and ANT0–ANT3 allocations are withdrawn.** Reassign them only after
  the exact replacement order code and hardware revision are confirmed. MIPI0 remains independent of
  USB3-0 for the official display.

#### Rev 0.12f candidate matrix; Rev 0.12g user sourcing/region disposition

Rev 0.12f left the target region unspecified. At Rev 0.12g the user specified **global support first,
then US support**, and approved the alternate-source exception described above. Stock observations
below are historical unless updated in the Rev 0.12g selection note. Stock and lifecycle must still be
rechecked for the exact order code at purchase and BOM.

| Exact candidate | Technical evidence | Sourcing / lifecycle evidence | Disposition at Rev 0.12g |
|---|---|---|---|
| **SIM8202G-M2** | [Hardware guide V1.09](https://www.mt-system.ru/upload/iblock/134/s7y3k0t5fudd6tn27aokv0qd04cxeocm.pdf): M.2 **3042 B-key**, 30 × 42 × 2.3 mm; USB2 **7/9**, USB3 **29/31/35/37**; bidirectional I2S/PCM **20/22/24/28**, MCLK **60**, **1.8 V** domain; VoLTE AMR-WB. V1.00 specifies 2.7 A peak, V1.09 specifies 1.6 A peak; both recommend at least a 3 A supply. | [DigiKey `3781-SIM8202G-M2-ND`](https://www.digikey.com/en/products/detail/simcom-wireless-solutions-limited/SIM8202G-M2/15841441) was Active with **216 US in stock**; aliases include `S2-109HN` and `S2-109HN-Z30VW`. [Techship's EOL record](https://techship.com/downloads/eol-announcement-for-simcom-sim8202g-m2/) lists `Z30A4`, `Z30F3`, `Z30K1`, and `Z30NM` variants as discontinued. The stocked order code has not been reconciled. Newer catalogs identify **R2** with VoLTE/PCM, but do not prove the DigiKey card is R2. | **Historical stock-led candidate; not selected at Rev 0.12g.** Its exact lifecycle, hardware/audio revision, firmware, bands and peak current remain unresolved. |
| **SIM8260G-M2** | [Hardware guide V1.11](https://mt-system.ru/upload/iblock/25d/lbvfddme6m3uiax78jrf23l01rwjby7x/SIM826XX_SIM8X80_M2-Series-Hardware-Design_V1.11.pdf) covers V1.03 and V2.01: M.2 **3052 B-key**, 52 × 30 × 2.3 mm; bidirectional I2S/PCM **20/22/24/28**, MCLK **60**, **1.8 V** domain; VoLTE AMR-WB. VBAT **3.135–4.4 V**, typical 3.8 V; **1.8 A Sub-6 peak**, at least 3 A supply and ≥420 µF local capacitance. | [DigiKey `3781-SIM8260G-M2-ND`](https://www.digikey.com/en/products/detail/simcom-wireless-hk-limited/SIM8260G-M2/28716804) was Active but **0 US in stock** at the earlier check. [Techship art. 11865, variant 003](https://techship.com/product/simcom-sim8260g-m2-5g-sub6?variant=003) lists exact global `S2-10D2D-Z32KD` / `22131B05X62M44A-M2` **in stock, MOQ ≥1**, with firmware-update service. | **USER-SELECTED technical lead at Rev 0.12g under the alternate-source exception.** Techship's exact B05 order code is the proposed build part; supplier confirmation of hardware revision, B05 call audio/VoLTE and lifecycle remains required. |
| **FM160-EAU-01-00** | [Exact-MPN datasheet mirror](https://www1.futureelectronics.com/doc/Fibocom/FM160-EAU-01-00-FIB.pdf): 30 × 52 × 2.3 mm, I2S, VoLTE/VoNR/audio. Fibocom family documentation lists optional VoLTE/VoNR and I2S. | No verified DigiKey listing/stock. The EAU hardware guide requires login; exact voice firmware, bidirectional pin mapping, EAU peak current and lifecycle remain unverified. | **Technical alternate only.** Requires sourcing deviation and additional manufacturer evidence. |
| **SIM8262E-M2** | [Hardware guide V1.11](https://mt-system.ru/upload/iblock/25d/lbvfddme6m3uiax78jrf23l01rwjby7x/SIM826XX_SIM8X80_M2-Series-Hardware-Design_V1.11.pdf) explicitly states that **two hardware versions exist; only one supports digital audio**. The no-audio version remaps pins 28/24/22. | Distributor order codes do not establish which version is audio-capable. | **Do not approve a generic SIM8262E-M2 or an unidentified variant.** |

**Rev 0.12g proposed exact selection — SIM8260G-M2, Techship `S2-10D2D-Z32KD`:**

- Techship art. 11865 variant 003 identifies the order code and firmware `22131B05X62M44A-M2`, region
  **Global**, M.2 3052 Key B, **in stock**, purchasing quantity **≥1**, and firmware-update service.
  This meets the user's alternate-source direction at the observed stock level; available quantity,
  price and firmware must be rechecked before purchase. No part was ordered.
- The [SIMCom product page](https://en.simcom.com/product/SIM8260G-M2.html) documents 5G SA/NSA and
  LTE bands including US n2/n5/n12/n13/n14/n25/n26/n66/n71 families and broad global coverage, plus
  CE/UKCA/FCC/IC/RCM and other certifications. Carrier-specific VoLTE provisioning and band support
  remain hardware-validation items, not a promise of operation on every carrier.
- V1.11 explicitly documents digital audio for the family, including VoLTE AMR-WB, echo cancellation
  and noise suppression. Its standard I2S/PCM mapping is clock **20**, RX **22**, TX **24**, WS **28**,
  with MCLK **60**, in the **1.8 V** domain; the AT manual includes voice-call control commands. These
  are family/hardware and command-manual facts, **not B05 release notes or an end-to-end audio test**.
- The stocked order code does not publicly establish whether the card is hardware **V1.03 or V2.01**.
  V2.01 adds an M.2 (U)SIM2 interface and a different RF architecture, so the supplier must confirm
  the exact hardware revision and that B05 supports the required bidirectional PCM/I2S call audio
  before schematic pin assignment. A custom four-wire/no-MCLK or WL_TX_EN configuration must not be
  assumed.
- Disposition (historical; superseded by Rev 0.12k §7 closure): **user-selected technical direction,
  not a G0 pass at Rev 0.12g.** §7 records the exact Techship order code/B05 selection in stock,
  V1.11 documentation covering both V1.03/V2.01 hardware revisions, common carrier interface design,
  height, power/USB/antenna mapping; B05-specific call-audio hardware validation remains Phase 7.
  The 1.8 A Sub-6 peak and ≥3 A supply requirement remain design inputs.

Additional exclusions/research dispositions: FM350-GL lists no voice/audio and I2S “NA”; FM150-AE
exact listed variants are EOL/discontinued; SIM8202E-M2 has a manufacturer EOL notice dated
2025-09-28; identified RM500Q-AE variants have official EOL evidence; SIM8300G-M2/SIM8380G-M2 have
audio documentation but no verified DigiKey stock. These are not current selections.

For either leading 2.3 mm card, the conservative local height estimates remain **6.0 mm** with a
2.1 mm socket or **6.9 mm** with a 3.0 mm socket from carrier-PCB bottom; exact socket/card seating
and the complete stack remain unverified. The SIM8260G's 1.8 A peak at 3.8 V alone implies about
**2.28 A ideal battery current at 3.0 V** before conversion losses and other loads, so the approximately
1 A TinyCircuits SH interface is not adequate for that modem peak. No final modem interface or battery
interface is frozen by this research.

Low-profile socket candidates (not finally accepted): ATTEND `123A-21B00` (B key, 2.1 mm) or
`123A-30B00` (B key, 3.0 mm; DigiKey search showed 1,341). The replacement's exact key, card length,
footprint, stock, and seating determine whether either is suitable; these are Phase 1 items.

### 3.2 Meshtastic module — RAK19713 mini-PCIe — CONFIRMED sourcing deviation

- RAK4630/nRF52840 + SX1262 card, on-card Meshtastic firmware; primary host link UART, optional USB.
- Direct RAK sourcing deviation remains accepted; recheck at BOM.
- A conservative height screen using the lowest identified ATTEND mini-PCIe socket class (4.0 mm),
  4.2 mm card, and 1.6 mm PCB gives **9.8 mm** from PCB bottom. This is only 0.2 mm margin and is a
  conservative sum, not a final installed-height measurement. Exact socket/card seating and drawing
  verification are mandatory in Phase 1; do not claim robust compliance from the old ≈7.8 mm estimate.

### 3.3 Side buttons — E-Switch `TL3340AF160QG` ×3 — CONFIRMED

- Volume up/down → CM5 GPIO in Phase 3. Lock/power → `PWR_Button` **pin 92**.
- Exact switch footprint and side-actuation height remain library/mechanical checks.

### 3.4 Storage and microSD — M.2 NVMe confirmed; microSD architecture needs decision

- M.2 Key M 2230 on the CM5 PCIe x1 lane, including `PCIe_CLK_nREQ` and `PCIe_nRST`.
  - eMMC module: boot from eMMC and present NVMe as secondary storage.
  - CM5Lite: configure `BOOT_ORDER` with NVMe mode 6 and boot from the M.2 drive.
- ATTEND `123A-21M00` (M key, 2.1 mm) and `123A-30M00` (M key, 3.0 mm; search showed 1,188) are
  candidates, not accepted parts. Final 2230 fit, stock, and footprint are Phase 1. Researched
  M.2 2230 drives are approximately **2.23–2.5 mm thick**; the old ~1.5 mm SSD height assumption
  is withdrawn, and the exact drive remains unselected.
- **MicroSD architecture — USER SELECTED at Rev 0.12c:** use a USB card-reader controller on
  **USB3-1 DP/DM pins 163/165** so microSD can work as USB mass storage on both eMMC and Lite variants.
  Direct SDIO remains documented as CM5Lite-only and is **not** the selected architecture.
  **Design assumption to verify:** USB3-1 is used as a host peripheral port and its VBUS is controlled
  through `VBUS_EN` pin 111; the dedicated USB 2.0 pins 103/105 remain available for CM5 recovery
  flashing. Pin 111 is a common USB 3.0-port enable, so independent reader/modem power gating is not
  established and requires Phase 2 review. This adds a controller and requires exact part, driver,
  footprint and height selection. NVMe remains the required Lite boot device; microSD boot is not
  required by the specification.
- **Controller candidate only:** Genesys GL823 is documented as a USB 2.0 SD/MMC reader controller
  with SSOP-24 and QFN-24 variants. Exact suffix, supply variant, DigiKey stock, footprint, installed
  height and Linux support remain unselected; no GL823 part is approved by this record.

### 3.5 Battery, charging and power management — architecture selected; mechanical/power verification open

User-selected architecture (Rev 0.9):

- Bottom-center USB-C → **STMicroelectronics STUSB4500QTR** 9 V USB-PD sink with 5 V fallback (selected in §8 under SEL-1(a), superseding the earlier HUSB238 proposal) → TI **BQ25890** charger and
  NVDC path → protected battery system → TI **TPS61288L** boost to `+5V_SYS` → gated 3.3 V rails for
  codec/cards/logic. The selected SIM8260G-M2 additionally requires a separate regulated **VBAT rail**
  of 3.135–4.4 V (nominal 3.8 V) with at least 3 A supply capability; its exact regulator is Phase 2 work.
- Carrier-side back-to-back protection FETs/protector IC and power latch remain required. Exact
  protector, buck, load-switch, passives, and final power-latch implementation are Phase 1/2 work.
- BQ25890 is **RTW 24-pin WQFN, 4 × 4 mm, 0.5 mm pitch, 0.8 mm maximum height** per TI SLUSC86D
  generic package view. The old 0.4 mm text was wrong. Copperpour readback reports 39 footprint
  pad objects but 25 unique pad numbers (24 leads, two EP copper objects at one physical location,
  nine thermal vias, and four paste-only apertures);
  see `symbol-pins.md`. No footprint change was made by the documentation correction.
- TPS61288 **RQQ-11 footprint remains blocked** and the part must not be placed in the real schematic
  until authored and verified in Phase 1.
- The boost/charger/modem simultaneous current and thermal budget is **not approved yet**. The old
  RM520N-GL 4 A peak is historical evidence only. SIM8260G-M2 V1.11 gives a 1.8 A Sub-6 peak and
  ≥3 A supply recommendation. Phase 0/2 must confirm the exact card and prove worst-case operation
  at minimum battery voltage, 5 V/9 V input, charging, and modem peaks. The battery interface's
  current capability is also a selection gate.
- **Rev 0.12j hard power/thermal limits (`requirements.md` §2):** on battery, total battery power
  **<15 W AND total battery current <5 A** at all times (both simultaneous hard ceilings); CM5
  **7 W** initial battery budget, with a documented **5 W** software-cap fallback permitted only if
  absolutely needed for power budgeting; Raspberry Pi Touch Display 2 **≤1.75 W** with brightness
  **locked at 70% on battery**. Power supplies shall always deliver required voltage, and any major
  component budget below maximum capability shall be documented in the final design. With **USB-C
  power connected (excluding battery charging): 25 W total** — CM5 full **12.5 W** budget plus
  **12.5 W** for all remaining carrier loads. Battery charging has a **separate budget used only for
  charging**, maintaining safe thermal/charging conditions for assembled device and battery; charging
  and phone circuitry require thermal/power detection and power/thermal limiting circuitry. The
  selected battery pack/interface must be rated for continuous **5 A/15 W** worst-case output and
  **≥5000 mAh**. The 3-hour heavy-use target is via low-power design and software modes, not 15 W
  continuous for 3 h.

### 3.6 CM5 interface allocation — corrected pin-exact plan

| CM5 resource | Allocation |
|---|---|
| Dedicated USB 2.0 pins 103/105 | GPIO-controlled USB 2.0 mux: USB-C data/recovery with optional RAK USB. **User selected host/device + recovery at Rev 0.12c; Rev 0.12j confirmed host mode sources 5 V VBUS with protection and USB-C also provides power delivery/battery charging when attached:** design must explicitly assign pin 101 `USB_OTG_ID`, pin 93 `nRPIBOOT`, and pins 94/96 CC so normal operation and device-mode recovery do not conflict; host mode alone is not recovery. |
| USB3-0 pins 128/130, 134/136, 140/142 | **Candidate resource for the selected SIM8260G-M2; exact SuperSpeed/USB 2.0/recovery allocation remains open until the order code and hardware revision are confirmed.** The former RM520N-GL assignment is withdrawn. `VBUS_EN` pin 111 controls external port power; common-power gating and the microSD reader must be reviewed. Separate MIPI0 pins remain available for the display. |
| USB3-1 pins 157/159, 163/165, 169/171 | **User-selected host-peripheral USB microSD-reader path** on DP/DM pins 163/165 for universal eMMC/Lite operation; exact controller selection and verification of the common `VBUS_EN` pin 111 power scheme remain Phase 1/2 work. |
| PCIe x1 | M.2 Key M 2230 NVMe with mandatory clock-request/reset controls. |
| MIPI0 | Official display through CM5IO J5-compatible 22-pin FFC; independent of USB3-0. |
| MIPI1 | Spare. |
| SDIO (4-bit microSD, CM5Lite only) | `SD_CLK` 57; `SD_DAT3` 61; `SD_CMD` 62; `SD_DAT0` 63; `SD_DAT1` 67; `SD_DAT2` 69; `SD_PWR_ON` 75, plus grounds and SD power switch. DAT4–DAT7 (64/68/70/72) and pin 71 GND are not card data; pin 73 is `SD_VDD_OVERRIDE`. Direct SDIO microSD is **not the selected architecture** (requirements.md EXC-9); universal USB card-reader operation on USB3-1 DP/DM 163/165 is required. |
| I2S | TLV320AIC3204 codec. Cellular call-audio routing remains unresolved (item 13). |
| UART | RAK19713 primary; debug/other UARTs as assigned in Phase 3. |
| I2C | Codec, charger, and other non-MIPI devices; MIPI0 uses SDA0/SCL0 pins 82/80 for the display. |
| GPIO | Buttons, modem controls/rail gate, mux select, card detect, jack detect, charger INT, power latch. |

### 3.7 Display FFC mapping and orientation — CM5IO netlist evidence

Official CM5IO Rev 2 saved schematic/netlist export was analyzed read-only. For the proposed MIPI0/J5
mapping, reproduce:

| CM5IO J5 pin | Signal | CM5 pin(s) |
|---:|---|---|
| 1, 4, 7, 10, 13, 16, 19 | GND | Ground |
| 2 / 3 | DPHY0_D0_N / D0_P | 115 / 117 |
| 5 / 6 | DPHY0_D1_N / D1_P | 121 / 123 |
| 8 / 9 | DPHY0_C_N / C_P | 127 / 129 |
| 11 / 12 | DPHY0_D2_N / D2_P | 133 / 135 |
| 14 / 15 | DPHY0_D3_N / D3_P | 139 / 141 |
| 17 / 18 | CAM_GPIO0 / CAM_GPIO1 | 97 / 100 |
| 20 / 21 | SCL0 / SDA0 | 80 / 82 |
| 22 | +3.3 V | 84 and 86 |

Use MIPI0/DISP0 and `dtoverlay=vc4-kms-dsi-ili9881-7inch,dsi0`. Host FFC contacts face down; display
FFC contacts face up. Separate display 5 V/GND power must preserve the user-selected official
three-position cable/interface described in §1.3; its exact low-profile carrier mating implementation
remains open.

### 3.8 Audio subsystem — codec selected; final topology and cellular call path open

- TLV320AIC3204 remains the selected codec: I2S/I2C, headphone amp, microphone inputs/bias, and
  processing for handset, speakerphone, and wired CTIA TRRS headset modes.
- TPA2016D2 or a simpler mono amplifier topology, earpiece, speaker, microphones, and TRRS jack remain
  exact-part/topology tasks for Phases 1 and 3. Do not treat the codec selection as a completed audio
  design.
- The user has selected a **voice-capable modem change**, superseding retention of RM520N-GL. The
  exact replacement must provide a documented bidirectional PCM/I2S path compatible with the CM5
  codec architecture. No modem audio route is approved until that MPN and its firmware/hardware
  variant are verified. See §3.1 and open item 13.

---

## 4. Preliminary Z-height budget — NOT A COMPLIANCE PASS

All values below use a 1.6 mm PCB unless stated otherwise. Socket + card values are conservative
sums; final installed heights must come from vendor drawings and actual seating.

| Zone / interface | Preliminary stack from carrier PCB bottom | Status |
|---|---:|---|
| CM5, 1.5 mm connector | 1.6 + 4.94 = **6.54 mm** | Passes this zone only |
| CM5, 4.0 mm connector | 1.6 + 7.44 = **9.04 mm** | Passes this zone only; 0.96 mm margin |
| M.2 Key B, 2.1 mm socket + 2.3 mm card | 1.6 + 2.1 + 2.3 = **6.0 mm** | Candidate only |
| M.2 Key B, 3.0 mm socket + 2.3 mm card | 1.6 + 3.0 + 2.3 = **6.9 mm** | Candidate only |
| mini-PCIe, 4.0 mm socket + 4.2 mm card | 1.6 + 4.0 + 4.2 = **9.8 mm** | Only 0.2 mm margin; exact drawing required |
| M.2 Key M, 2.1 mm socket + 2.23–2.5 mm SSD | 1.6 + 2.1 + 2.23…2.5 = **5.93…6.20 mm** | Candidate only; exact drive and seating open |
| Display FFC, 2.0 mm connector | 1.6 + 2.0 = **3.6 mm** | Direct attachment included; cable routing and exact power interface open |
| Generic vertical XH mating header (screening assumption) | 1.6 + ≈9.8 = **≈11.4 mm** | **Fails the direct-mounted datum**; no battery connector exception is approved |
| Molex Pico-Lock 3.00 mm, 2-circuit AWG 16 | 1.6 + 3.80 = **5.40 mm** direct-mounted candidate | Connector only; stock factory pack, exact plug/wire/current and cutout clearance open |
| JST VH side-entry `B2PS-VH`/`S2P-VH` | 1.6 + 8.5 = **10.10 mm** direct-mounted; **8.5 mm** own height if relocated into cutout/on wire | Direct stack fails; cutout/wire location is a candidate only, with exact mating, current and fit verification open |
| JST VH top-entry | 1.6 + 10.5 = **12.10 mm** direct-mounted; connector itself exceeds 10 mm if relocated | **Fails both height paths** |
| Harwin M20-8890345 display-power header (conditional) | 1.6 + 2.5 = **4.10 mm**, header only | Candidate only; actual official cable mating/center position/final mated height open |
| Battery body, top flush with carrier top | Reference: 1.6 − 8.1 = **−6.5 mm** | Reference meets separate thickness criterion; ASR00008/ASR00012 exact envelopes need verification, and current capability is a separate blocker |

See `rough-layout.md` §4 for the physical stack-up drawing and confirmed-datum calculations. G0 was
closed at Rev 0.12k with the selected-interface stack in §7; G1 must not be declared complete from
the old ≈8.3 mm CM5 estimate (superseded by Revs 0.12–0.12e).

---

## 5. Open-item register — owner and closure phase

“Resolved” below means documentation-level resolution only; hardware tests remain where noted.
**Rev 0.12k G0 closure:** §7 records the Phase 0 part selections and closes the G0 design-input
blockers; rows below are retained as the historical open-item register, with remaining work
assigned to later phases as implementation/verification rather than new G0 blockers.

| # | Status (updated at Rev 0.12k; earlier text is historical) | Owner / next action / phase |
|---:|---|---|
| 1 | **G0 CLOSED at Rev 0.12k (§7):** selected SIM8260G-M2; SIMCom V1.11 defines ANT0–ANT3 for both V1.03/V2.01; former GL mapping is historical only. Exact antenna/GNSS/carrier routing design remains Phase 2/3 | Design + RF: assign antenna/GNSS connectors, cable routes and keep-outs from the selected SIM8260G-M2 V1.11 mapping; Phases 2–3, hardware test Phase 7 |
| 2 | **G0 CLOSED at Rev 0.12k:** exact modem/order code selected; V1.11 gives 1.8 A Sub-6 peak, ≥3 A supply and ≥420 µF; battery/interface selected for 5 A/15 W. Modem-rail regulator design and current/thermal proof remain Phase 2 | Power: size the dedicated modem VBAT rail/load switch and prove peak droop, losses and thermal behavior in Phase 2 |
| 3 | **Docs resolved:** NVMe boot mode 6 for CM5 | Firmware: BOOT_ORDER/config; hardware test Phase 7 |
| 4 | **USER DECISION COMPLETE at Rev 0.12c:** USB card reader on USB3-1 for universal eMMC/Lite microSD; direct SDIO not selected | Design/library: exact reader, driver, footprint and height in Phase 1; common-VBUS review in Phase 2 |
| 5 | **SELECTED at Rev 0.12k (§7):** ATTEND M.2 Key B `123A-30B00` + `123A-30L1`, M.2 Key M `123A-30M00` + `123A-30L1`, mini-PCIe `119A-40A00-R02` + `119A-LATCH-40`; all DigiKey stock | Library: verify exact footprints/drawings, key/length seating and latches in Phase 1; complete stack check Phase 5 |
| 6 | **SELECTED at Rev 0.12k (§7):** 2 × Amphenol `10164227-1004A1RLF` (DigiKey stock, 4.0 mm stack; 1001A1 1.5 mm out of stock) | Datum confirmed at Rev 0.12b; library verifies exact footprints in Phase 1; complete height budget Phase 5 |
| 7 | **G0 CLOSED at Rev 0.12k (§7):** BatterySpace `PL896474H-WR-V1` (5000 mAh, 5 A max discharge/5 A PCM, 78×65×9.5 mm, 3 in 18 AWG, factory XT30U-F; active catalog option with 5–7 business-day lead time, no published stock count) + AMASS `XT30PW-M20.G.Y` (LCSC stock; 20 A max/600 V, 8.15 mm height). No custom pack/retermination/adapter/connector swap | Phase 1 library/cutout; Phase 5 clearance/swelling; Phase 7 tests. Recheck stock/lead time at BOM; carrier-side protection mandatory |
| 8 | **SELECTED at Rev 0.12k (§7):** display FFC `FH12-22S-0.5SH(55)` + power header `M20-8890345`; official three-position cable architecture preserved (5 V / covered middle / GND) | Phase 1 library/footprints; Phase 7 physical cable housing/pitch/mated-height verification |
| 9 | **Resolved by Rev 0.9; Phase 1 selection updated Rev 0.13:** BQ25890 + TPS61288L + TPS55288 + STUSB4500QTR (supersedes HUSB238 per §8) architecture | Power: detailed design and budget; Phase 2 |
| 10 | **Open:** earpiece, jack, amplifier, transducers, final analog topology | Design + library: exact parts and three-mode routing; Phases 1/3 |
| 11 | **Resolved:** `PWR_Button` is CM5 pin 92 | Design: wire lock/power button in Phase 3 |
| 12 | **USER DECISION COMPLETE at Rev 0.12c/0.12j:** host/device USB-C with recovery, host-mode 5 V VBUS sourcing, plus power delivery/battery charging when attached; pin assignment and mux behavior remain design work | Design + firmware: assign pins 93/94/96/101, mux/role and protected VBUS/charging behavior; route and verify in Phases 3–4 |
| 13 | **G0 CLOSED at Rev 0.12k (`decisions.md` §7):** exact Techship **`S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2` (B05)** selected, in stock MOQ ≥1, lifecycle `end_of_life=false`; SIMCom V1.11 documents PCM/I2S 1.8 V/VoLTE/power/antenna for both hardware V1.03/V2.01; design uses common pins (V2.01-only SIM2 pins NC); height 6.90 mm | Remaining work: Phase 1 footprint/seating library acceptance; Phase 2/3 power/USB/audio implementation; Phase 7 B05 call-audio hardware validation (not G0 blocker) |
| 14 | **G0 CLOSED at Rev 0.12k (§7):** former RM520N mapping withdrawn. SIM8260G-M2 V1.11 documents USB2 7/9 and USB3 29/31/35/37 and the common V1.03/V2.01 interface; final carrier USB/SS/recovery allocation may be finalized in schematic design | Design: assign carrier USB 2.0/SuperSpeed/firmware recovery mapping in Phases 2–3, verifying against the selected module documentation |
| 15 | **Geometry and §2.b datum resolved by Rev 0.12b; Phase 0 selections closed at Rev 0.12k; layout freeze remains Phase 5** | Design: update full layout/stack in §5.e from selected parts; close items 7 and 16 before layout freeze |
| 16 | **G0 selections closed at Rev 0.12k (§7):** selected pack/connector/display parts and major stacks ≤10 mm; full all-part stack, cutout clearance and separate case/chassis envelopes remain Phase 5 | Design verifies full installed stack ≤10 mm, battery fit ≤10 mm with swelling/lead routing, display/case envelope in Phase 5; hardware tests Phase 7 |

---

## 6. Criteria compliance summary

| Component / area | (a) Stock | (b) ≤10 mm | (c) Documentation | (d) Power/size | Result |
|---|---|---|---|---|---|
| Voice-capable replacement modem | **SIM8260G-M2 selected at Rev 0.12k; Techship exact `S2-10D2D-Z32KD`/B05 in stock; EXC-1 approved** | Selected M.2 3052 + 123A-30B00 socket stack **6.90 mm** (card/socket seating Phase 1/5) | V1.11 documents bidirectional PCM/I2S/VoLTE, USB, power, antenna for V1.03/V2.01; design common to both | 1.8 A Sub-6 peak, ≥3 A supply, ≥420 µF; battery selected for 5 A/15 W | **G0 SATISFIED Rev 0.12k; Phase 7 call-audio test remains** |
| SIM8202G-M2 candidate | 216 US, Active at earlier check; exact order-code lifecycle conflict | 6.0/6.9 mm candidate zone only | PCM/I2S and VoLTE documented; exact audio/hardware revision unresolved | 1.6/2.7 A peak conflict; battery interface open | Not selected |
| SIM8260G-M2 selected | **Techship exact global B05 order code in stock, MOQ ≥1; DigiKey 0 stock; EXC-1 approved** | **6.90 mm** with selected 123A-30B00 H3.0 socket + 2.3 mm card | **Global/US bands; V1.11 documents PCM/I2S/VoLTE for both V1.03/V2.01; B05 call-audio test Phase 7** | **1.8 A Sub-6 peak, ≥3 A supply, ≥420 µF** | **Selected technical lead; G0 satisfied** |
| FM160-EAU-01-00 candidate | No verified DigiKey listing/stock | 6.0/6.9 mm candidate zone only | Exact voice firmware and bidirectional pin evidence incomplete | EAU peak/lifecycle open | Technical alternate only |
| RAK19713 | Direct-source deviation accepted | Selected `119A-40A00-R02` + RAK19713 stack **9.8 mm**; exact seating required | Pass | Pass | Confirmed; exact seating/mechanical verification Phase 1/5 |
| TL3340AF160QG buttons | Previously verified | Exact height check open | Pass | Pass | Confirmed |
| TLV320AIC3204 audio codec | Previously verified | Exact parts open | Pass | Pass | Codec confirmed; audio system incomplete |
| MIKROE-4475 reference / battery selected | **Rev 0.12k: BatterySpace `PL896474H-WR-V1` (ID #11267, factory XT30U-F) selected; 5000 mAh, 5 A max discharge/PCM, 9.5 mm, 3 in 18 AWG; EXC-3 source; LCSC `XT30PW-M20.G.Y` mating connector EXC-11.** Akyga/Fullwat/no-connector packs rejected | **Pack 9.5 mm ≤10 mm; connector 8.15 mm own or 9.75 mm direct; fits reference cutout envelope; cutout clearance Phase 5** | Manufacturer/supplier specs documented; recheck stock/lead time and test data at order/BOM | **5 A/15 W worst-case continuous rating; on-battery <15 W/<5 A hard caps; carrier-side protection mandatory** | **Selected for G0; Phase 1 library/cutout and Phase 7 tests remain** |
| CM5 carrier connectors | **Rev 0.12k selected 10164227-1004A1RLF, DigiKey 6,232 stock; 1001A1 0 stock** | **9.04 mm with official 4.0 mm stack; selected major stack verified** | Official CM5 Release 5 documented | n/a | Selected G0; footprint/seating Phase 1/5 |
| M.2 sockets / mini-PCIe | **Rev 0.12k selected ATTEND 123A-30B00/123A-30M00/119A-40A00-R02 + latches, all DigiKey stock** | **Modem 6.90 mm; SSD 6.83–7.10 mm; mini-PCIe RAK19713 9.80 mm (0.20 mm margin)** | Drawings/specs obtained | n/a | G0 selected; footprint/seating Phase 1/5 |

---

## 7. Phase 0 exact part selections, evidence, and G0 closure — Rev 0.12k (2026-12-21)

**G0 status: SATISFIED (Phase 0 complete).** The selections below satisfy `requirements.md` Rev 1.1
for the Phase 0 design inputs. Stock/price observations are dated 2026-12-21 and must be rechecked
at BOM/order. Exact library symbol/footprint creation, full BOM/placement, and hardware tests remain
Phases 1–7; they are implementation and verification work, not unresolved G0 design-input blockers.

### 7.1 Selected Phase 0 parts

| Function | Selected exact part / ordering code | Source and observed availability | Key compliance evidence |
|---|---|---|---|
| CM5 carrier connectors (2 per board) | Amphenol ICC **10164227-1004A1RLF** | DigiKey **609-10164227-1004A1RLFTR-ND** / `...CT-ND`; **6,232 in stock**; official Raspberry Pi CM5 datasheet Release 5 lists this exact 4.0 mm stack option. 1001A1 (1.5 mm) showed 0 stock earlier; 1004A1 provides 2.5 mm under-module clearance. | 100-pos BergStak 0.4 mm receptacle, 4.0 mm mated stack; CM5 official mounted height 7.44 mm -> carrier-bottom stack **1.6 + 7.44 = 9.04 mm ≤10 mm**; supports all required 4 GB/8 GB eMMC/Lite variants (`PLT-1`, `DIM-2`). |
| Cellular modem module | SIMCom **SIM8260G-M2**, exact order code **S2-10D2D-Z32KD**, firmware **22131B05X62M44A-M2** (B05), M.2 3052 Key B, global | Techship **art. 11865, variant 003**; **in stock**, MOQ ≥1, $220.30; page lifecycle `end_of_life=false`; exact firmware/order code listed. DigiKey `3781-SIM8260G-M2-ND` showed **0 US stock** (earlier checks also 0; restock estimated 2027). 524WiFi also lists the same variant in stock as secondary corroboration. Approved alternate-source exception **EXC-1**. | SIMCom V1.11 hardware design guide covers both hardware V1.03 and V2.01: both use M.2 3052 Key B; same required VBAT 3.135–4.4 V (typ 3.8 V), peak **1.8 A**, supply ≥3 A, ≥420 µF, USB2 7/9, USB3 29/31/35/37, I2S/PCM 1.8 V pins 20/22/24/28/60, I2C 38/68, ANT0–ANT3 definitions, and **VoLTE AMR-WB / digital audio**. V2.01-only SIM2 interface pins 40/42/44/46/48 will be left NC; custom SPI/WL_TX_EN modes are not used. Thus the carrier design is compatible with either shipped hardware revision; exact B05-specific release notes are not publicly published, so end-to-end call audio remains a mandatory Phase 7 hardware test (`MOD-1`–`MOD-6`, `AUD-3`). |
| Cellular M.2 Key B socket + latch | ATTEND **123A-30B00** + **123A-30L1** | DigiKey **4827-123A-30B00TR-ND** / `...CT-ND`; **1,300 in stock**; latch **4827-123A-30L1CT-ND**, **860 in stock**. | 67-position M.2 B-key, 0.5 mm pitch, **3.0 mm height**, supports 3052 card; stack with 2.3 mm card **1.6 + 3.0 + 2.3 = 6.90 mm ≤10 mm** (`MOD-1`, `DIM-2`). |
| M.2 Key M 2230 socket + latch | ATTEND **123A-30M00** + **123A-30L1** | DigiKey **4827-123A-30M00TR-ND** / `...CT-ND`; **790 in stock**; latch same as above. | 67-position M.2 M-key, 0.5 mm pitch, **3.0 mm height**; accepts 2230 drive; with 2.23–2.5 mm SSD stack **6.83–7.10 mm ≤10 mm**. Exact 2230 drive remains Phase 1/BOM selection; slot/envelope satisfies `STO-1`, `STO-2`, `DIM-2`. |
| mini-PCIe socket + latch | ATTEND **119A-40A00-R02** + **119A-LATCH-40** (H4.0 mini-PCIe latch) | DigiKey **4827-119A-40A00-R02CT-ND** / `...TR-ND`; **1,058 in stock**; latch **4827-119A-LATCH-40CT-ND**, **3,028 in stock** (alternate `119A-40LATCH` also in stock, 446, not selected). | 52-position mini-PCIe, 0.8 mm pitch, **4.0 mm height**; `119A-LATCH-40` drawing is titled Mini PCI Express Latch H:4.0 and gives the recommended PCB layout for `119A-XXA00-RXX` sockets; RAK19713 is 51 × 30 × **4.2 mm** per RAK datasheet -> stack **1.6 + 4.0 + 4.2 = 9.80 mm ≤10 mm** (0.20 mm margin). Mechanical seating/keep-out verification remains Phase 1/5 (`MSH-1`, `DIM-2`). |
| Display DSI FFC connector | Hirose **FH12-22S-0.5SH(55)** | DigiKey **HFJ122TR-ND** / `...CT-ND`; **17,612 in stock**; active replacement for obsolete non-(55) suffix. | 22-pos, 0.5 mm pitch, bottom-contact right-angle ZIF, **2.0 mm height**; supports official 22-way to 15-way Standard–Mini FFC; host contacts face down/display contacts face up; stack **1.6 + 2.0 = 3.6 mm** (`DSP-1`–`DSP-3`, `DIM-2`). |
| Display GPIO power header | Harwin **M20-8890345** | DigiKey **952-3232-ND**; **4,003 in stock**; active. | 3-position, 2.54 mm pitch, right-angle SMT unshrouded male header, **2.5 mm height**, 3 A/contact; matches owner/forum-confirmed Dupont-style 3-position power cable; pins 2/4/6 = red 5 V / present-but-NC middle / black GND. Header-only stack **1.6 + 2.5 = 4.1 mm**; final supplied-cable physical fit/mated-height check remains Phase 7 (`DSP-4`, `DSP-5`, `EXC-7`). |
| Battery pack | BatterySpace / AA Portable Power Corp **PL896474H-WR-V1** (Product ID 11267, option "With XT30U-F Plug", cell PL-896474-2C) | BatterySpace active standard catalog factory-terminated option with quantity order; price from $50.54, **5–7 business-day lead time** (active/orderable, not marked out of stock; no explicit warehouse stock count is published); order/BOM stock recheck required. Approved battery source category **EXC-3** (DigiKey preferred, any reputable stocked distributor/manufacturer). | 3.7 V nominal, **5000 mAh**, **78 × 65 × 9.5 mm**, max continuous discharge **5000 mA**, 5 A protection PCB, **3 in (76.2 mm) 18 AWG silicone wire** with factory **AMASS XT30U-F** plug; fits reference cutout area with clearance and is **≤10 mm thick**; 3 in wire exceeds the 2 in preferred target; factory plug supports full load with mating XT30; carrier protection still mandatory and pack PCM not relied on (`BAT-1`–`BAT-7`, `EXC-4`–`EXC-6`, `EXC-10`). Replaces rejected Akyga LP906090 (AWG26/3.5 A/0 stock), Fullwat LP906090-CI (3 A max), and no-connector packs. |
| Battery mating connector | AMASS **XT30PW-M20.G.Y** (2-pin right-angle PCB male plug, M20 = 2.0 mm solder tail, yellow shell) | **LCSC C30170175**, **7,542 in stock** observed on the LCSC product page 2026-12-21 (Octopart cache showed 7,812; Worldway 24,643). DigiKey has no in-stock horizontal PCB-mount XT30PW-M; DigiKey Marketplace carries vertical XT30UPB-M30 (~13.7 mm high, fails ≤10 mm own height) and wire-ended XT30 pair (not PCB-mount / mated pair ~10.2 mm >10 mm). Approved under **EXC-11**; supplier deviation report below. | Exact AMASS XT30PW-M20 product specification (2023V1): 2-pin right-angle PCB connector, 5.0 mm pitch, **20 A max (Δ≤85 K), 600 V DC**, **8.15 mm height above PCB**, mates battery's factory XT30U-F; at cutout edge/overhang location own height **8.15 mm ≤10 mm**; if directly mounted, stack **1.6 + 8.15 = 9.75 mm ≤10 mm**. Full envelope/clearance to be included in battery cutout clearance (`BAT-2`, `BAT-4`, `EXC-5`, `DIM-2`, `DIM-4`). |

### 7.2 Selected-system stack verification (major interfaces)

| Interface | Calculation from carrier PCB bottom | Result |
|---|---:|---|
| CM5 with 10164227-1004A1RLF | 1.6 + 7.44 = **9.04 mm** | Passes 10 mm (0.96 mm margin); 1004A1 selected over out-of-stock 1.5 mm 1001A1 |
| SIM8260G-M2 in 123A-30B00 | 1.6 + 3.0 + 2.3 = **6.90 mm** | Passes |
| RAK19713 in 119A-40A00-R02 | 1.6 + 4.0 + 4.2 = **9.80 mm** | Passes (0.20 mm margin); exact seating verify Phase 1/5 |
| M.2 2230 SSD in 123A-30M00 | 1.6 + 3.0 + 2.23…2.5 = **6.83…7.10 mm** | Passes; exact drive not yet selected |
| Display FFC FH12-22S-0.5SH(55) | 1.6 + 2.0 = **3.60 mm** | Passes |
| Display power header M20-8890345 | 1.6 + 2.5 = **4.10 mm** (header only) | Passes; final mating housing height verify Phase 7 |
| Battery connector XT30PW-M20 at cutout/wire location | Own height **8.15 mm**; direct 1.6 + 8.15 = **9.75 mm** | Passes ≤10 mm own limit / direct stack; use overhang/wire location per EXC-5 to preserve stack margin |
| Battery body in cutout | **9.5 mm** thick | Passes separate ≤10 mm thickness check; body excluded from carrier stack per EXC-6 |

The selected major interfaces pass the hard 10 mm datum. The complete installed stack including every
remaining connector, socket, button, and audio part must still be recalculated in Phase 5 from final
vendor drawings; no blanket system PASS is claimed before that calculation.

### 7.3 Digi-Key supplier deviation report

1. **Techship — cellular modem (EXC-1 already approved in `requirements.md`).** Digi-Key had **0 US
   stock** of SIM8260G-M2 (`3781-SIM8260G-M2-ND`; checked multiple DigiKey regional pages, all 0 with
   2027 restock estimates), so the exact required modem could not be selected from DigiKey stock.
   Techship is a large specialist IoT/cellular-module distributor with the exact order code
   `S2-10D2D-Z32KD` / B05 firmware variant 003 listed **in stock**, MOQ ≥1, lifecycle `end_of_life=false`,
   and manufacturer technical/firmware documentation. It is a solid comparable source for this
   specialized module (with 524WiFi listing the same variant in stock as corroboration); recheck
   exact order code, hardware revision marking, firmware and stock at BOM/order.
2. **BatterySpace (AA Portable Power Corp) — stock factory battery pack (EXC-3 already approved in
   `requirements.md`).** Digi-Key battery-pack research found no in-stock pack satisfying all hard
   gates simultaneously: Jauch `LP906090JH+PCM+2 WIRES 70MM` has 6000 mAh/6 A/9.9 mm but **bare wire
   leads with no factory plug**; MIKROE-4475 has XH2.54-2P but only 3 A connector/PCM 3–4 A; SparkFun
   PRT-13856 is 6000 mAh but 1.2 A/20 mm thick; Adafruit 5035 is 10 Ah/18.7 mm; Dantona 18650 packs
   are ~17.8 mm thick; GlobTek 5 Ah is 24 mm thick; TinyCircuits/Fullwat/Akyga options fail
   capacity/current/connector/stock gates. Why the supplier is as solid as DigiKey: BatterySpace
   (dba AA Portable Power Corp) is an established US battery-pack manufacturer/distributor since
   1995, with a 30,000 sq ft Richmond, CA warehouse, battery assembly lines, and in-house UN38.3
   testing/certification; the selected `PL896474H-WR-V1` is a standard catalog factory-terminated
   variant (not a user retermination or custom pack), with full pack/connector/lead specs, 5 A rating,
   9.5 mm thickness, 3 in 18 AWG wire and factory XT30U-F plug; supplier states 5–7 business-day lead
   time and product is active/orderable (not marked out of stock). Recheck stock/lead time and pack
   documentation at order/BOM.
3. **LCSC — battery mating connector AMASS XT30PW-M20.G.Y (new EXC-11 approved in `requirements.md`
   Rev 1.1).** Digi-Key has **no in-stock horizontal PCB-mount XT30PW-M** that satisfies the height
   limit: DigiKey Marketplace only showed vertical `DFT-XT30UPB-M30.G.Y` (~13.7 mm high, exceeds the
   connector own ≤10 mm limit even in the cutout/wire location) and wire-ended XT30 pair (not
   PCB-mount; mated pair ~10.2 mm >10 mm). The horizontal M20 variant is necessary to mate the stock
   pack's factory XT30U-F plug while staying within the 10 mm stack: the exact AMASS XT30PW-M20
   specification (2023V1) gives **8.15 mm height above PCB**, 2-pin right-angle male with 2.0 mm
   solder tail, 5.0 mm pitch, **20 A max**, 600 V DC. LCSC is a major electronic-components
   distributor with **7,542 units in stock** observed on its product page (Octopart cache 7,812;
   Worldway 24,643), manufacturer part traceability and the AMASS datasheet; its
   catalog/stock/documentation depth makes it a solid comparable alternate source for this commodity
   connector. If a suitable in-stock DigiKey alternative is later found at BOM recheck, it takes
   priority under SEL-1(a).

### 7.4 G0 requirements closure summary

- **Requirements baseline:** `requirements.md` Rev 1.1 (Rev 1.0 clarified through Rev 0.12j; EXC-11
  added with user authorization this revision).
- **Height datum:** confirmed; selected major-interface stacks verified in §7.2, all selected
  directly mounted/own-height items ≤10 mm; final all-part stack recalculation remains Phase 5.
- **Modem:** exact `S2-10D2D-Z32KD` B05 variant in stock at Techship; SIMCom V1.11 documents the
  required power, USB, PCM/I2S 1.8 V, VoLTE AMR-WB and ANT0–ANT3 interfaces for both V1.03/V2.01
  hardware revisions; carrier design is common to both by leaving V2.01-only SIM2 mode pins NC.
  Exact hardware marking/B05 call-audio behavior remain order/BOM and Phase 7 hardware checks.
- **Battery/interface:** stock factory pack selected (BatterySpace `PL896474H-WR-V1` active catalog
  factory-terminated option, 5000 mAh, 5 A, 9.5 mm, 3 in 18 AWG, factory XT30U-F; 5–7 business-day
  lead time, no published stock quantity, recheck at BOM) with LCSC-stocked horizontal
  XT30PW-M20 connector; source exceptions and deviation report documented above.
- **Display mating:** official 22-to-15 FFC host connector `FH12-22S-0.5SH(55)` and 3-position
  power header `M20-8890345` selected; three-position 5 V/covered-middle/GND cable preserved;
  final cable housing/mated-height check remains Phase 7.
- **Sockets/connectors:** CM5 connectors, cellular M.2 Key B, M.2 Key M 2230, and mini-PCIe socket
  plus latches selected with stock evidence and heights verified against the 10 mm limit.
- **Phase 0 exit:** all G0 design-input blockers are closed; G0 is **SATISFIED**. Proceed to Phase 1
  library/part readiness.

---

## 8. Phase 1 exact selections, library acceptance, and G1 closure — Rev 0.13 (2026-12-21)

### 8.1 Selection updates and supersessions made in Phase 1

All selections below satisfy `requirements.md` Rev 1.2 §10 and use only its approved exceptions.
Where a previously proposed part was found out of stock or not carried at DigiKey, it was replaced
under SEL-1(a) with an in-stock equivalent; the rejected part is recorded rather than silently
retained.

| Function | Final exact MPN | Package / footprint | Stock / lifecycle evidence (2026-12-21 DigiKey unless noted) | Change from earlier working list / notes |
|---|---|---|---|---|
| USB-PD sink | **STMicroelectronics STUSB4500QTR** | QFN-24 EP 4×4, 0.5 mm pitch, EP 2.7×2.7; `Package_DFN_QFN:QFN-24-1EP_4x4mm_P0.5mm_EP2.7x2.7mm` | **36,042 in stock**, active; `497-18060-2-ND` | Replaces HUSB238/`HUSB238_002DD` under SEL-1(a): HUSB238 production IC was not stocked at DigiKey (eval board only). Standard symbol/footprint verified. |
| Stereo audio codec | **TI TLV320AIC3204IRHBT** | VQFN-32 RHB 5×5, EP 3.45×3.45; `Texas_RHB0032E_VQFN-32-1EP_5x5mm_P0.5mm_EP3.45x3.45mm` | **182 in stock** on main listing / **986 in stock** on alternate DigiKey Marketplace listing; active production; `296-32391-2-ND`; Rochester also 225 | Same silicon/package as `TLV320AIC3204IRHBR` (suffix T = 250-reel); `IRHBR` showed **0 DigiKey stock**, May-2027 restock. Codec pin map/footprint unchanged. |
| microSD USB reader | **Microchip USB2244I-AEZG-06-TR** | 36-QFN 6×6, 0.5 mm pitch, EP 4.10×4.10; custom `piphone:QFN-36-1EP_6x6mm_P0.5mm_EP4.1x4.1mm_USB2244_exact` | **17,755 in stock**, active; `USB2244I-AEZG-06-TR-ND`; LCSC C2674043 | Replaces GL823K-HCY04 (not stocked at DigiKey; LCSC-only). USB2244 is stocked at DigiKey, so no EXC-11 needed. Uses internal default configuration (no EEPROM) and internal SD card-power FET (datasheet §7.2.4 default **200 mA**, 100 mA also programmable; corrected at Rev 0.16 — the earlier 100 mA note was a misread). Needs 24 MHz crystal, 12.0 kΩ 1% RBIAS, VDD33/VDD18/VDD18PLL decoupling. |
| Modem VBAT load switch | **TI TPS22965DSGR** | WSON-8 DSG 2×2, EP 0.9×1.6; custom `piphone:WSON-8_DSG_TPS22965_exact` | **17,415 in stock**, active; `296-39362-2-ND`; LCSC C122837 | Replaces TPS22975DSGR (**0 DigiKey stock**); 5.7 V, 6 A, 16 mΩ, active-high enable. Exact TI DSG land pattern adopted (standard library pads were not the TI 0.50×0.25 pattern). |
| USB-C host VBUS switch | **Diodes AP22653W6-7** | SOT-26 Type A1; custom `piphone:SOT-26_AP22653_exact` | **110,859 in stock**, active; `31-AP22653W6-7CT-ND`; LCSC C2158037 | Replaces TPS2553DBVR (**0 DigiKey stock**); 3.0–5.5 V, 2.1 A, adjustable 125 mA–2.665 A current limit, active-high EN, active-low FAULT, reverse-current blocking. Exact Diodes suggested pad layout adopted. |
| Board temperature sensor | **Microchip MCP9808T-E/MS** | MSOP-8 3×3, 0.65 mm; `Package_SO:MSOP-8_3x3mm_P0.65mm` | **6,421 in stock** (T&R/cut-tape listing; alternate tube `MCP9808-E/MS` 18,731), active; `MCP9808T-E/MSCT-ND`; LCSC C129490 | Replaces TMP102AIDRLR (**0 DigiKey stock**); ±0.5 °C, 12-bit I2C, 2.7–5.5 V, ALERT output. Pin map verified Table 3-1. |
| P-channel MOSFET (small signal) | **onsemi BSS84** | SOT-23 | **130,267 in stock**, active; `BSS84TR-ND` | Replaces Nexperia `BSS84,215` and Diodes `BSS84-7-F` (both **0 DigiKey stock**). Same 1 G/2 S/3 D pinout. |
| Small-signal diode | **Vishay 1N4148W-E3-08** | SOD-123 | **56,137 in stock**, active; `1N4148W-E3-08CT-ND` | Replaces Diodes `1N4148W-7-F` (**0 DigiKey stock**); 75 V/150 mA, 4 ns. |
| Crystal (USB2244) | **Epson TSX-3225 24.0000MF15V-C0** | 4-SMD 3.2×2.5×0.6; `Crystal:Crystal_SMD_SeikoEpson_TSX3225-4Pin_3.2x2.5mm` | **14,006 in stock**, active; `SER4209CT-ND` | 24 MHz, ±10 ppm, 18 pF CL, 40 Ω; satisfies USB2244 ±350 ppm requirement. Load caps selected 30 pF C0G each (formula 2·(18 − 3 pF stray) ≈ 30 pF) and 1 MΩ parallel resistor; final board-parasitic trim in layout. |
| NTC thermistor | **Murata NCU18XH103F60RB** | 0603; `Resistor_SMD:R_0603_1608Metric` | **413,881 in stock**, active; `490-16279-2-ND` | 10 kΩ ±1%, B25/85 = **3434 K**, matching BQ25890’s recommended 103AT-2 (B25/85 3435 K) within 1 K; max 5 V, 0.8 mm height. Final TS divider/thresholds calibrated in Phase 2. |
| Modem VBAT buck-boost inductor | **Vishay IHLP5050CEER4R7M01** | 5050 CE-01; custom `piphone:IHLP-5050CE-01_4R7_exact` | **262 in stock**, active; `541-1021-2-ND` | 4.7 µH, 10 A/24 A sat, 15 mΩ max, 3.5 mm max height. Exact Vishay ≥0.68 µH pad layout (3.0×3.3 pads, 14.605 outer span, 8.605 inner gap). |
| 100 nF 0402 | **Murata GRM155R71C104KA88J** | 0402 X7R 16 V; `Capacitor_SMD:C_0402_1005Metric` | **5,431,956 in stock**, active; `490-6328-1-ND` | Active replacement for `GRM155R71C104KA88D` (out of stock) and `GRM155R71C104JA88D` (NRND). |
| 1 µF 0402 | **KEMET C0402C105K4PAC7411** | 0402 X5R 16 V; `Capacitor_SMD:C_0402_1005Metric` | **121,144 in stock**, active; `399-C0402C105K4PAC7411TR-ND` | Replaces older GRM155 1 µF candidates with ambiguous stock; 16 V rating adequate for local 3.3/1.8 V and bias rails, use 25 V-rated or 0603 parts only where explicitly required. |
| 47 nF 0402 | **Murata GRM155R71E473KA88D** | 0402 X7R 25 V | **97,387 in stock**, active; `490-3254-2-ND` (observed active in current listing) | Replaces `GRM155R71C473KA01D` (0 stock). |
| 10 nF 0402 | **Murata GRM155R71C103KA01D** | 0402 X7R 16 V | **3,206,647 in stock**, active; `490-1313-1-ND` | Selected active 16 V part (rather than `E103`). |
| 1 nF 0402 | **Murata GRM1555C1H102JA01D** | 0402 C0G 50 V | **2,916,166 in stock**, active; `490-3244-1-ND` | Standard active part. |
| 100 pF 0402 | **Murata GRM1555C1H101GA01D** | 0402 C0G 50 V ±2% | **751,917 in stock**, active | Replaces GRM1555C1H101JA01D, whose DigiKey product page showed out of stock/backorder; tighter ±2% C0G tolerance is acceptable for decoupling/filter use. |
| 10 pF 0402 | **Murata GRM1555C1H100JA01D** | 0402 C0G 50 V | **472,338 in stock**, active; `490-5921-1-ND` | Standard active part. |
| 30 pF 0402 | **KEMET C0402C300J5GACTU** | 0402 C0G 50 V | **14,092 in stock**, active; `399-C0402C300J5GACTUTR-ND` | Crystal load capacitor (alternate Murata GRM1555C1H300JA01D was NRND). |
| 4.7 µF 0603 | **KEMET C0603C475K8PACTU** | 0603 X5R 10 V | **90,721 in stock**, active; `399-C0603C475K8PACTUCT-ND` | Active replacement for obsolete `GRM188R61A475KE15D`. |
| 10 µF 0805 | **Murata GRM21BR61E106KA73L** | 0805 X5R 25 V | **2,257,190 in stock**, active; `490-5523-1-ND` | Standard active part. |
| 22 µF 1210 | **KEMET C1210C226K3PACTU** | 1210 X7R 25 V | **31,033 in stock**, active; `399-C1210C226K3PACTUTR-ND` | Active 25 V replacement for obsolete/out-of-stock 22 µF 1206/1210 Murata parts. |
| 47 µF 1210 | **Samsung CL32A476KOJNNNE** | 1210 X5R 16 V | **62,494 in stock**, active; `1276-3376-1-ND` | Active replacement for `GRM32ER61C476KE15L` (0 stock/NRND). |
| 100 µF 1210 | **Taiyo Yuden MSASL32MAB5107MPNA01** | 1210 X5R 10 V | **5,768 in stock**, active; `587-MSASL32MAB5107MPNA01CT-ND` | Active replacement for `GRM32ER60J107ME20L` (0 stock/NRND); used for bulk rail/local modem-rail capacitance as sized in Phase 2. |
| 4.7 kΩ 0402 | **Yageo RC0402FR-7W4K7L** | 0402 1% 1/8 W | **30,041 in stock**, active; `13-RC0402FR-7W4K7LCT-ND` | Replaces `RC0402FR-074K7L` listing shown out of stock/backorder. Other values selected from Yageo `RC0402FR-07` 1% 0402 series: 100 Ω (`RC0402FR-07100RL`), 1 kΩ (`RC0402FR-071KL`), 2.2 kΩ (`RC0402FR-072K2L`), 10 kΩ (`RC0402FR-0710KL`, 8,326,677 stock active), 12 kΩ (`RC0402FR-0712KL`, USB2244 RBIAS), 20 kΩ (`RC0402FR-0720KL`), 33 kΩ (`RC0402FR-0733KL`), 49.9 kΩ (`RC0402FR-0749K9L`), 100 kΩ (`RC0402FR-07100KL`), 1 MΩ (`RC0402FR-071ML`), and 0 Ω (`RC0402JR-070RL`). BOM-time stock recheck per SEL-4. |

Other Phase 1 decisions retained from Phase 0 without change: **USB-C** GCT `USB4105-GF-A-120`
(DigiKey 81,575 active, 3.31 mm); **microSD socket** Hirose `DM3AT-SF-PEJM5` (56,292 active,
1.68 mm); **nano-SIM** JAE `SF72S006VBDR2500` (8,169 active, 1.25 mm); **USB mux** TI
`TS3USB221ARSER` (2,588+ active); **ESD** ST `USBLC6-2SC6` (125,711 active); **charger** TI
`BQ25890RTWR` (211 active, 0.8 mm); **protector** TI `BQ29700DSER` (5,701 active); **protection
FET** Vishay `SI7288DP-T1-GE3` (91,744 active); **boost** TI `TPS61288LRQQR` (45,301 active);
**3.3 V buck** TI `TPS563201DDCR` (10,485 active); **modem VBAT buck-boost** TI
`TPS55288RPMR` (19,233 active); **1.8 V LDO** Diodes `AP2112K-1.8TRG1` (91,973 active);
**3.3 V load switch** TI `TPS22918DBVR` (18,054 active); **amp** Diodes `PAM8302AASCR`
(61,663 active); **microphones** 2 × Same Sky `CMM-2718AB-38308-TR` (1,395 active, 0.95 mm);
**earpiece** PUI `AR01232MS-SC12-WP-2-R` (276 active, 2.25 mm working / 2.95 mm free);
**speaker** Same Sky `CMS-150803-088S-X8` (725 active, 3.0 ± 0.3 mm); **TRRS** Tensility
`54-00177` (18,236 active, 4.5 mm); **buttons** 3 × E-Switch `TL3340AF160QG` (141,508 active,
3.4 mm actuator); **display FFC** Hirose `FH12-22S-0.5SH(55)` (17,612 active, 2.0 mm);
**display power header** Harwin `M20-8890345` (4,003 active, 2.5 mm); **inductors** 3 ×
Coilcraft `XAL7030-222MEC` (Marketplace 375 active, 3.1 mm) for charger/boost/3.3 V buck plus
1 × Vishay `IHLP5050CEER4R7M01` above; **power discretes** Alpha & Omega `AO3400A` (65,110
active), `AO3401A` (448,295 active), Vishay `SI4435DDY-T1-GE3` (36,544 active), TI
`CSD17578Q3A` (769 active); and Phase 0 selections in §7 (CM5 connectors, modem, sockets/latches,
SSD, FFC, Harwin, battery pack/XT30).

### 8.2 Library and footprint acceptance summary

All 56 project symbols were read back after the Phase 1 edits. Accepted symbols have matching
footprint pad sets, no comma/space pin numbers, and no missing footprint libraries. Full evidence
is in `symbol-pins.md`. Key Phase 1 corrections and new footprints:

- **New exact custom footprints:** `QFN-36-1EP_6x6mm_P0.5mm_EP4.1x4.1mm_USB2244_exact` (Microchip
  36QFN-4106 land pattern, 0.28×0.90 pads, EP 4.10×4.10, 5×5 thermal vias); `SOT-26_AP22653_exact`
  (Diodes SOT26 Type A1 suggested pad layout); `WSON-8_DSG_TPS22965_exact` (TI DSG0008A
  0.50×0.25 pads, EP 0.90×1.60); `IHLP-5050CE-01_4R7_exact` (Vishay ≥0.68 µH land pattern).
- **Corrected custom footprints:** CMM-2718AB-38308-TR (pad row moved to y=+1.415, segmented
  φ0.90/φ1.40 ground ring with 0.16 mm gaps, true body/courtyard); CMS-150803-088S-X8
  (pads at x=+3.09, y=±6.95; body 8×15, courtyard corrected); PUI AR01232 (body 12×6/courtyard
  corrected); Tensility 54-00177 (body 12×6.3 plus barrel, courtyard including barrel); ATTEND
  119A-40A00-R02 (signal pad width 0.70 → **0.60 mm**, matching PCIe Mini CEM Detail D);
  SI7288DP, TPS55288RPMR, TPS61288LRQQR, CSD17578Q3A, TPS563201DDCR, and CM5 connector geometry
  as recorded in `symbol-pins.md`.
- **New project symbols/copies:** `USB2244I-AEZG-06-TR`, `MCP9808T-E_MS`,
  `TSX-3225_24.0000MF15V-C0`; renamed/updated `TLV320AIC3204IRHBT`, `TPS22965DSGR`,
  `AP22653W6-7`; obsolete `TMP102AIDRLR` and `GL823K-HCY04` project symbols deleted.
- **Standard library footprints verified:** USB-C `USB4105`, DM3AT microSD, SF72 nano-SIM,
  FH12 FFC, STUSB4500 QFN-24 EP2.7, BQ25890 RTW, BQ29700 WSON-6, AP2112 SOT-23-5,
  TPS22918 SOT-23-6, TS3USB221 UQFN-10, TXS0108 TSSOP-20, TLV320AIC3204 RHB-32, PAM8302 MSOP-8,
  USBLC6 SOT-23-6, AO3400A/AO3401A/BSS84/MMBT3904 SOT-23, SI4435 SOIC-8, 1N4148W SOD-123,
  XAL7030 inductor, Epson TSX-3225 crystal, and standard 0402/0603/0805/1206/1210 passive
  footprints.
- **All selected part heights recorded** in `rough-layout.md` Rev 4.0; tallest directly mounted
  items remain controlled by CM5 9.04 mm, RAK19713 9.80 mm, and XT30 at the EXC-5 cutout
  location 8.15 mm own/9.75 mm direct. The all-part system stack remains a Phase 5 final check.

### 8.3 Supplier/deviation status after Phase 1

No new EXC-11 deviation is needed: every newly selected active/control/audio/passive part above
is in stock at DigiKey (including DigiKey Marketplace listings for `TLV320AIC3204IRHBT` and
`XAL7030-222MEC`; Marketplace/Rochester alternate listings are recorded above). Existing approved
exceptions still apply to the Techship modem (EXC-1), RAK19713 (EXC-2), BatterySpace pack
(EXC-3), and LCSC AMASS XT30PW-M20 connector (EXC-11). Recheck all stock, lifecycle, exact
suffix/package and Marketplace status at BOM time per SEL-4. Do not order or fabricate without
final checks and user approval.

### 8.4 G1 closure

Phase 1 exit-gate evidence:

1. **Exact parts selected** for all functions in `roadmap.md` Phase 1 item 1 and item 3, with
   active/in-stock DigiKey evidence or an approved exception; all out-of-stock earlier candidates
   replaced and documented.
2. **TPS61288 RQQ-11 footprint authored and verified**; no schematic placement has occurred yet.
3. **All intended parts have verified symbols/footprints:** custom symbols/footprints accepted in
   `symbol-pins.md`; standard parts verified by readback; project library consistency audit passed
   on 2026-12-21 (56 symbols, no missing footprint libraries, no pin/footprint number mismatches).
4. **Heights recorded** for every selected part/interface in `rough-layout.md` Rev 4.0; all are
   below the 10 mm hard limit on a 1.6 mm carrier PCB, with the full all-part stack deferred to
   Phase 5 as required.
5. **No unaccepted custom part is placed**; schematic sheets remain empty/unplaced skeletons for
   Phase 2 onward.

**G1 — Library acceptance complete: SATISFIED 2026-12-21 at Rev 0.13.** Proceed to Phase 2
(POWER schematic), subject to BOM-time stock rechecks and user approval before ordering/fabrication.

---

## 9. User-added phone-functionality requirements and Phase 1 closure — Rev 0.14 (2026-12-21)

### 9.1 Requirements incorporated (`requirements.md` Rev 1.2)

The user added five forgotten requirements for a full-featured phone. They are now normative in
`requirements.md` Rev 1.2 and synchronized with this record and `changelog.md` Rev 0.14:

- **HAP-1 — vibrator motor/haptics:** carrier vibrator motor/haptic actuator with dedicated CM5-controlled
  driver for silent-mode/haptic vibration, including over-current/ESD protection and mounting/retention.
- **IMU-1 — 9-axis IMU:** accelerometer + gyroscope + magnetometer to CM5; auto-rotation/motion and
  e-compass/pedestrian-navigation heading; rigid mounting and magnetic/ferrous keep-out.
- **PWR-14 — battery charge feedback:** fuel gauge/charge monitor independent of pack PCM reporting
  voltage/state-of-charge/charge information over I2C and a hardware low-battery alert/interrupt to the
  CM5 for battery status indicators and low-battery low-power-mode enablement.
- **PWR-15 — external power and charge feedback:** hardware/software feedback that USB-C external power
  is present/negotiated, plus charger status, charge information and faults to CM5 GPIO/I2C for status
  indicators and power management.
- **PWR-16 — power-path ESD and protection:** USB-C PD ESD protection appropriate for 9 V PD VBUS and
  5.5 V CC/data, host VBUS current limiting, and short-circuit, open-circuit/NTC, OV/UV/OC,
  reverse-current/backfeed and thermal protection independent of the pack PCM.
- **OPT-1 — proximity and ambient light sensor:** proximity and ALS positioned at the top of the PCB
  for enclosure exposure; near/ear detection disables screen/touch during calls, ALS adjusts display
  brightness; I2C + interrupt, unobstructed optical apertures.
- **BAR-1 — barometer:** absolute pressure sensor to CM5 (I2C/SPI) for faster GNSS altitude lock and
  indoor floor detection, with an open pressure-vent path.

Requirements sections after the new §8 were renumbered: CM5 interface allocation is §9, part
requirements/selection criteria is §10, approved exceptions is §11, and compliance/change control is
§12. All references in the project records were updated to match.

### 9.2 New Phase 1 exact part selections (SEL-1/SEL-2)

All newly selected parts are active and in stock at DigiKey (non-Marketplace listings unless noted),
are below the 10 mm height limit, and use only the existing approved exceptions none of which were
needed for these parts. No new EXC-11 deviation was required. Observed 2026-12-21; BOM-time recheck
required per SEL-4.

| Function | Final exact MPN | Package / footprint | Stock / lifecycle evidence (2026-12-21 DigiKey) | Notes / rejected alternatives |
|---|---|---|---|---|
| Vibrator motor | **Vybronics VC1027B200N** | 10.0 mm dia × 2.7 ±0.1 mm body (3.4 ±0.15 mm ref over spring contacts); spring-contact coin ERM; `piphone:Vybronics_VC1027B200N_contacts` | **2,901 in stock**, active; `1670-VC1027B200N-ND` | 3 V, 80 mA max, 9,000 rpm, 1.1 Grms; no PCB cutout required; requires gold-plated PCB contact pads and a housing pocket/retainer applying downward force (not soldered). Rejected SMD VZ43FM1B8230001L (15,108 stock, 3.4 mm, 0.60 Grms) because vendor recommends a PCB slot below the rotating counterweight and weaker haptic force; rejected pressure-contact LRA VG1040003D (4.0 mm, needs manual resonance setup/pogo contacts). |
| Haptic driver | **TI DRV2605LDGSR** | 10-VSSOP DGS0010A, 3.0×3.0×1.1 mm max; `piphone:Texas_DGS0010A_VSSOP-10_DRV2605_exact` | **12,090 in stock**, active; `296-40032-1-ND` | 2–5.5 V, I2C, ERM/LRA closed/open-loop, internal waveform library, EN + IN/TRIG; powered from 3.3 V rail; local 1 µF on VDD and REG required; drives VC1027B200N directly across OUT+/OUT−. |
| 9-axis IMU | **CEVA/Bosch BNO086** | 28-TFLGA 5.2×3.8×1.1 mm (max 1.18 mm); `piphone:Bosch_LGA-28_3.8x5.2_BNO086_exact` | **5,650 in stock**, active; `1888-BNO086CT-ND` | SiP integrates 3-axis accel + gyro + magnetometer + ARM Cortex-M0+ SH-2 fusion (quaternion/rotation vector, Android-compatible). I2C selected (PS1/PS0 low, SA0 strap, H_INTN to GPIO); internal oscillator with CLKSEL0 high; 3.3 V VDD/VDDIO, 100 nF CAP decoupling, 10 kΩ BOOTN pull-up, I2C/ENV pull-ups. Rejected LSM9DS1TR (obsolete), BNO055 (Not For New Designs), ICM-20948 (EOL, LTB Apr-2026/LTS Oct-2026); BNO085 is active but older/higher idle power and BNO086 is its drop-in successor. |
| Battery fuel gauge / charge feedback | **Analog Devices MAX17048G+T10** | 8-TDFN-EP T822+3, 2.0×2.0×0.8 mm max; `piphone:Maxim_TDFN-8_T822-3_MAX17048_exact` | **21,637 in stock**, active; `MAX17048G+T10CT-ND` | 3 µA 1-cell Li-ion ModelGauge fuel gauge; 7-bit I2C address 0x36; programmable active-low open-drain ALRT (pin 5) for low-battery/voltage alerts to CM5 GPIO; VDD/CELL to cell positive, CTG/QSTRT to GND, 0.1 µF decoupling; independent of pack PCM. Uses ModelGauge voltage-based SoC (no coulomb sense resistor); charge current/voltage telemetry also available from BQ25890 ADC/registers. |
| Proximity + ambient light sensor | **Vishay VCNL4040M3OE** | 8-SMD 2.0×4.0×1.1 mm nominal (1.15 max); `piphone:Vishay_VCNL4040M3OE_exact` | **69,953 in stock**, active; `VCNL4040M3OECT-ND` | Combined 0–200 mm IR proximity + 16-bit ALS (0.0125–6553 lx), I2C address 0x60, active-low open-drain INT, 2.5–3.6 V; datasheet Fig. 18 application circuit uses 22 Ω series resistor + 0.1 µF at pin 3 VDD, 2.2 µF anode reservoir on pin 4, 2.2 kΩ I2C pull-ups, 8.2 kΩ INT pull-up, and ties cathode sensor/LED pins 2 and 5 externally to GND. Place at top PCB edge near earpiece with unobstructed optical apertures. |
| Barometer | **Bosch BMP581** | 10-WFLGA 2.0×2.0×0.8 mm max; `piphone:Bosch_LGA-10_2x2_BMP581_exact` | **231,515 in stock**, active; `828-BMP581CT-ND` | 24-bit absolute pressure 30–125 kPa, ±0.05 kPa, I2C/SPI/I3C, 1.71–3.6 V; I2C selected with CSB tied to VDDIO, SDO tied to GND (address 0x46), SDI/SDA on I2C; Phase 6 final condition: no vias/traces/copper pours under body beyond pad landings/radial fanouts, central 1.16 × 1.16 mm mask opening, open vent (see §14); open vent to ambient remains Phase 7. Rejected BMP390 (0 stock), LPS22HH (0 stock), BMP384 (139 stock, lower stock), LPS25HB (18,816 active but larger/older). |
| USB-C low-voltage ESD protection | **TI TPD4E05U06DQAR** | 10-USON DQA0010A, 1.0×2.5×0.55 mm max; `piphone:Texas_DQA0010A_USON-10_TPD4E05_exact` | **200,999 in stock**, active; `296-35765-1-ND` | 4-channel 5.5 V standoff, 0.42–0.5 pF ESD array; D1+/D1− protect D+/D− (A6/B6, A7/B7), D2+/D2− protect CC1/CC2 (A5/B5), GND pins 3/8. Supersedes USBLC6-2SC6 on the USB-C port because USBLC6's VBUS pin is only rated to 5.25 V and cannot be tied to 9 V PD VBUS; SBU1/SBU2 remain NC for USB 2.0-only v1. |
| USB-C VBUS TVS | **Diodes Incorporated SMBJ12A-13-F** | SMB (DO-214AA); `Diode_SMD:D_SMB` | **105,997 in stock**, active; `SMBJ12A-FDICT-ND` | 12 V reverse standoff (>9 V PD VBUS), 13.3 V breakdown, 19.9 V clamp, 600 W; unidirectional, cathode to raw USB-C VBUS and anode to GND; protects connector VBUS before STUSB4500/BQ25890. |
| 2.2 µF 0603 capacitor (VCNL4040 anode reservoir) | **KEMET C0603C225K4PACTU** | 0603 X5R 16 V, 0.87 mm max; `Capacitor_SMD:C_0603_1608Metric` | **642,301 in stock**, active (alternate listing count 527,095); `399-C0603C225K4PACTUCT-ND` | Added to the existing passive selection for the VCNL4040 IRED anode reservoir per datasheet Fig. 18 application circuit. |
| 22 Ω 0402 resistor (VCNL4040 VDD RC filter) | **Yageo RC0402FR-0722RL** | 0402 1% 1/16 W; `Resistor_SMD:R_0402_1005Metric` | **4,452,650 in stock**, active; `311-22.0LRCT-ND` | Series resistor from VDD to VCNL4040 pin 3 with 0.1 µF at pin 3 per datasheet Fig. 18; pin 4 Anode ties directly to VDD with 2.2 µF reservoir. |
| 8.2 kΩ 0402 resistor (VCNL4040 INT pull-up) | **Yageo RC0402FR-078K2L** | 0402 1% 1/16 W; `Resistor_SMD:R_0402_1005Metric` | **144,541 in stock**, active; `311-8.20KLRCT-ND` | Datasheet Fig. 18 recommended INT pull-up. All other new decoupling/pull-up values are covered by existing selected 0402/0603 parts (100 nF, 1 µF, 2.2 kΩ, 4.7 kΩ, 10 kΩ, 12 kΩ). |

**Existing selected parts retained for the new power feedback/safety requirements (no new power IC
required):**

- **USB-PD feedback:** STUSB4500QTR `ATTACH` (pin 11, active-low open-drain) and `POWER_OK3`
  (pin 14, active-low open-drain) plus `ALERT` (pin 19) and I2C (7-bit address 0x28–0x2B) indicate
  source attach/negotiated contract/faults; route to CM5 GPIO/I2C with 3.3 V pull-ups.
- **Charger feedback:** BQ25890 `STAT` (pin 4, active-low open-drain charge/fault status), `INT`
  (pin 7, active-low interrupt pulse) and I2C (7-bit address 0x6A) with integrated 7-bit ADC for
  charge current and VBUS/BAT/SYS/TS voltages provide charge information/fault feedback; route
  STAT/INT to CM5 GPIO and I2C to CM5.
- **Battery protection/discharge:** BQ29700DSER + back-to-back SI7288DP-T1-GE3 provide carrier-side
  over-charge, over-discharge, over-current and short-circuit protection for charging/discharging
  independent of pack PCM; BQ25890 adds input reverse-blocking, input OVP/OCP/ILIM, BATOVP, BATFET
  over-current/short protection, TS/NTC thermal monitoring, thermal regulation/shutdown and safety
  timer; AP22653W6-7 provides host-mode VBUS current limit/fault/reverse-current protection; existing
  NCU18XH103F60RB NTC satisfies thermal sensing. Phase 2 must implement and verify open/short/NTC
  fault detection and all protection thresholds in the POWER sheet.
- **PD ESD:** the existing USBLC6-2SC6 selection is superseded on the USB-C port by the 5.5 V
  4-channel TPD4E05U06DQAR (D+/D−/CC1/CC2) plus SMBJ12A-13-F on the 9 V-capable VBUS. The legacy
  USBLC6-2SC6 symbol/footprint remains in the library but must not be used on the USB-C port.

**Strict SEL-1 criteria check for the added parts:** (a) all new parts are in stock on DigiKey
listings (main warehouse, counts above); no EXC-11 needed; (b) every added part's stack is ≤5.15 mm,
well below the 10 mm limit; (c) vendor datasheets/package outline/land-pattern drawings were read
and custom footprints physically accepted; (d) among otherwise valid options, BNO086 over BNO085,
BMP581 over larger/older LPS25HB, and VC1027B200N over PCB-slot SMD motor/4 mm LRA were chosen for
lower idle power/size or mechanical compatibility. All stock/lifecycle/package facts are rechecked
at BOM per SEL-4.

### 9.3 Feedback signal allocation for Phase 2/3 implementation

The following signals/telemetry shall be routed to the CM5 in the schematic (exact CM5 GPIO/I2C bus
assignment finalized in Phase 2/3, with required pull-ups and ESD as above):

| Signal / information | Source device and pin | Destination / use |
|---|---|---|
| USB-PD source attach (active low) | STUSB4500 `ATTACH` pin 11 | CM5 GPIO; external-source present feedback/status indicator |
| USB-PD contract power-good (active low) | STUSB4500 `POWER_OK3` pin 14 (and `POWER_OK2` pin 20 if needed) | CM5 GPIO; negotiated 9 V/5 V contract feedback |
| USB-PD fault/interrupt (active low) | STUSB4500 `ALERT` pin 19 + I2C | CM5 interrupt/I2C; PD fault/status telemetry |
| Charger status (active low) | BQ25890 `STAT` pin 4 | CM5 GPIO; charging/charge-complete/fault indicator |
| Charger interrupt (active low) | BQ25890 `INT` pin 7 | CM5 GPIO; fault/status interrupt |
| Battery voltage, SoC, low-battery alert | MAX17048 I2C (0x36) + `ALRT` pin 5 | CM5 I2C + GPIO interrupt; battery UI indicator and low-power-mode trigger |
| Charge current/voltages/TS status | BQ25890 I2C ADC/registers | CM5 I2C; charge information and thermal/power management |
| Proximity/ALS data + interrupt | VCNL4040 I2C (0x60) + `INT` pin 6 | CM5 I2C + GPIO interrupt; ear detection/touch disable and brightness control |
| 9-axis motion/orientation | BNO086 I2C (0x4A/0x4B, SA0 strap) + `H_INTN` pin 14 | CM5 I2C + GPIO interrupt; auto-rotation and e-compass heading |
| Barometric pressure | BMP581 I2C (0x46) + optional `INT` pin 7 | CM5 I2C (+ GPIO interrupt); GNSS altitude/floor detection |
| Haptic control/trigger | DRV2605L I2C + `EN` pin 5 + `IN/TRIG` pin 4 | CM5 I2C + GPIO; silent-mode/haptic effects |

### 9.4 Library acceptance, physical pin maps, and heights (Rev 0.14)

- **New project symbols (8):** `DRV2605LDGSR`, `TPD4E05U06DQAR`, `SMBJ12A-13-F`,
  `MAX17048G_T10`, `VCNL4040M3OE`, `BMP581`, `BNO086`, and `Vybronics_VC1027B200N`. The earlier
  56-symbol library becomes **64 symbols** (61 with Footprint properties, all resolving and
  pad-set matched; 3 pre-existing unreferenced legacy symbols have no footprint property). All
  copied/created symbols were read back and checked for pin-number uniqueness and footprint
  pad-set agreement.
- **New exact footprints (7):** `Texas_DGS0010A_VSSOP-10_DRV2605_exact`,
  `Vybronics_VC1027B200N_contacts`, `Bosch_LGA-28_3.8x5.2_BNO086_exact`,
  `Maxim_TDFN-8_T822-3_MAX17048_exact`, `Vishay_VCNL4040M3OE_exact`,
  `Bosch_LGA-10_2x2_BMP581_exact`, `Texas_DQA0010A_USON-10_TPD4E05_exact`.
- **Physical pin-map acceptance:** detailed drawing-view/orientation/pad-map evidence is recorded in
  `symbol-pins.md` Rev 0.14; every new part was read back with Copperpour and its footprint geometry
  plotted from the saved footprint and compared with the vendor package/land-pattern drawing.
- **Heights (`rough-layout.md` Rev 4.1):** BNO086 max 1.18 mm (stack 2.78 mm), DRV2605LDGSR max
  1.1 mm (2.70 mm), MAX17048 max 0.8 mm (2.40 mm), VCNL4040 max 1.15 mm (2.75 mm), BMP581 max 0.8 mm
  (2.40 mm), TPD4E05U06DQAR max 0.55 mm (2.15 mm), SMBJ12A-13-F max 2.21 mm (3.81 mm), Vybronics
  VC1027B200N body 2.7 ±0.1 mm / 3.4 ±0.15 mm reference over spring contacts (2.8 mm body max;
  3.55 mm reference max; 5.15 mm conservative stack), C0603C225K4PACTU 0.87 mm max (2.47 mm). All
  remain below the 10 mm hard limit; governing tall stacks are unchanged (RAK19713 9.80 mm, XT30
  direct 9.75 mm, CM5 9.04 mm).

### 9.5 G1 reclosure (Rev 0.14)

Phase 1 exit-gate evidence remains satisfied after the user-added requirements:

1. The five user-added requirement areas (seven IDs: HAP-1, IMU-1, OPT-1, BAR-1 and
   PWR-14/PWR-15/PWR-16) are normative in `requirements.md` Rev 1.2 (§2.4, §8) and traced to exact
   selected parts in §9.2; all new parts have active DigiKey stock evidence (observed 2026-12-21;
   recheck at BOM/time per SEL-4).
2. Eight new project symbols and seven new exact footprints were authored/accepted through
   Copperpour; full physical pin-map acceptance is recorded in `symbol-pins.md` Rev 0.14.
3. All selected-part heights, including all new parts, are recorded in `rough-layout.md` Rev 4.1 and
   remain below the 10 mm limit.
4. No schematic placement or PCB modification has occurred; no unaccepted part is placed; no new
   Exception was needed. Phase 1 gate remains **GO — G1 satisfied** as updated in `roadmap.md`.

**G1 — Library acceptance complete: SATISFIED 2026-12-21 at Rev 0.14 (supplemental to Rev 0.13).**
Proceed to Phase 2 (POWER schematic), subject to BOM-time stock/package rechecks and user approval
before ordering/fabrication.

---

## 10. Phase 2 POWER sheet implementation, analysis, and G2 closure — Rev 0.15 (2026-12-21)

### 10.1 Requirements clarification synchronized (`requirements.md` Rev 1.3)

The user-authorized PCB mounting-hole, cutaway and through-hole clarification is now normative in
`requirements.md` Rev 1.3 and synchronized with `changelog.md` Rev 0.15:

- **DIM-4:** exactly one continuous battery cutout remains required. Drilled PCB mounting holes and
  screw holes for component hold-downs (e.g., M.2 retention) are **not** cutaways; through-hole
  component leads are governed by PLT-4.
- **PLT-3/PLT-4:** connection points remain on the top side except the EXC-5 battery connector and
  through-hole component leads. Through-hole structural mounting (e.g., USB-C, battery connector,
  SD reader) is permitted only if bottom-side leads/body are cut or mounted near flush so protrusion
  beyond the PCB bottom face is **≤1.00 mm**; avoiding through-hole structural mounting is preferred.
  Except for mounting/screw holes, avoiding hole cutting is preferred.
- **MNT-1:** four through holes near the four PCB corners plus one additional through hole above the
  battery cutout, between the middle of the cutout and the far right edge above the cutout. These
  are mounting holes, not cutaways; they will be placed in the Phase 5 PCB layout.

### 10.2 Phase 2 POWER-sheet design and exact part changes

`power.kicad_sch` is now a complete A0 schematic built entirely through Copperpour:
**162 populated components, 91 nets**, plus 7 `PWR_FLAG` symbols and 158 placed power symbols.
Component breakdown: 14 ICs, 13 MOSFETs/BJTs, 73 capacitors, 52 resistors, 4 inductors, 2 connectors,
2 diodes, 1 switch and 1 thermistor.

Key design/part decisions and supersessions (all parts are DigiKey-active/in-stock or already
approved in Phase 0/1; no new exception was needed):

| Function | Phase 2 implementation | Evidence / notes |
|---|---|---|
| USB-C inlet / ESD | GCT `USB4105-GF-A-120` (J1); `SMBJ12A-13-F` (D1) cathode on `USB_VBUS`; `TPD4E05U06DQAR` (U1) on D+/D− (ch 1) and CC1/CC2 (ch 2); 10 µF 25 V + 1 µF decoupling | Phase 1 parts; `USB_DP/DN` and `USB_CC1/2` exported globally; SBU1/2 NC |
| USB-C PD sink | `STUSB4500QTR` (U2): VDD=VBUS, VSYS=GND, CC1DB/CC2DB tied to CC1/CC2, VREG_1V2/2V7 = 1 µF each, RESET 10 kΩ pulldown, ADDR0/1=GND (0x28), `VBUS_VS_DISCH` via 1 kΩ, `DISCH` via 1 kΩ to `CHG_VBUS`; ATTACH/POWER_OK2/POWER_OK3/ALERT 10 kΩ pull-ups to +3V3 | **Mandatory NVM provisioning (see §10.3.1):** factory defaults include 15 V/20 V PDOs; must program 5 V/3 A + 9 V/3 A with PDO3 unused before any >5 V-capable source |
| USB-PD VBUS switch | `SI4435DDY-T1-GE3` Q1 between `USB_VBUS` (S) and `CHG_VBUS` (D); 100 kΩ gate-source pull-up R1; 100 Ω series gate R2 to `VBUS_EN_SNK` | Reverse-blocks charger→port; 9 V-rated; 30 V Vds |
| Host-mode VBUS | `AP22653W6-7` U3 from `+5V_SYS`; `ILIM=10 kΩ` R10; 100 µF+22 µF+0.1 µF on `HOST_5V`; **back-to-back `SI4435DDY-T1-GE3` Q2/Q3** between `HOST_5V` and `USB_VBUS`; Q4 `AO3400A` gate driver; **hardware lockout Q12 `AO3401A` / Q13 `AO3400A` / R50-R52** driven by `PD_ATTACH_N` | AP22653 OUT abs max is 6 V; back-to-back P-FETs isolate it from 9 V PD VBUS. ILIM 10 kΩ gives 2.67 A typ (2.43 A min, 2.89 A max). Lockout inhibits host VBUS whenever STUSB4500 detects a source (ATTACH low) |
| Charger / NVDC | `BQ25890RTWR` U4; `IHLP5050CEER1R0M01` 1 µH 24 A/3.5 mΩ L1; 1 µF `CHG_VBUS`, 2×10 µF PMID, 47 nF BTST-SW, 10 µF 25 V REGN C12 (effective-capacitance margin over 4.7 µF), 22 µF+10 µF SYS, 10 µF BAT; `ILIM=110 Ω` R14; TS divider 5.23 kΩ R15 / 30.1 kΩ R16 + `NCU18XH103F60RB` TH1; CE 100 kΩ pulldown R17; DSEL/STAT/INT 10 kΩ pull-ups R18-R20 | `IHLP5050CEER1R0M01` stock **879**, active, DigiKey `541-1017-1-ND` (cut tape); charge voltage firmware cap **≤4.30 V** (default 4.208 V) below BQ29702 4.35 V OVP |
| Battery protector | **SUPERSEDES** `BQ29700DSER` + `SI7288DP-T1-GE3` with **`BQ29702DSER` U5** (OVP 4.35 V, UVP 2.8 V, OCC −155 mV, OCD 160 mV ±15 mV, SCD 0.3 V) and **2× `CSD17578Q3A` Q5/Q6** (9.4 mΩ max each @ 4.5 V) back-to-back low-side; 330 Ω R22 + 0.1 µF C16 BAT filter; 2.2 kΩ R21 V− sense; XT30 J2 | **Critical:** old 100 mV OCD / ~44 mΩ SI7288 combination would trip near 2.3 A at 25 °C, violating 5 A battery requirement. BQ29702 new project symbol, WSON-6 pinout/footprint verified. DigiKey stock **1,411**, active (`296-39945-2-ND` family); CSD17578Q3A stock **769**, active |
| Fuel gauge | `MAX17048G+T10` U6 on cell+ (`BAT_PACK_P`) with system GND, CTG/QSTRT GND, 0.1 µF C17, I2C 0x36, `ALRT` 10 kΩ pull-up R23 to CM5 | Independent of pack PCM; PWR-14 |
| Board temperature | `MCP9808T-E_MS` U7, +3V3/0.1 µF C18, I2C, `ALERT` 10 kΩ pull-up R24; **A0 strapped high (A2=A1=GND, A0=+3V3) → 0x19** | Avoids fixed codec address 0x18; thermal feedback for PWR-8/PWR-15 |
| +5V_SYS boost | `TPS61288LRQQR` U8; `XAL7030-222MEC` L2; 10 µF+0.1 µF input; 2.2 µF VCC; 0.1 µF BST; 4×22 µF + 100 µF output; FB 49.9 kΩ R27 / 6.8 kΩ R28; COMP 12 kΩ R29 + 10 nF C28 series + 10 pF C29; EN=`PWR_EN` | Vout = 0.6×(1+49.9/6.8) = **5.003 V**; XAL7030 2.2 µH 18 A Isat/10 A Irms, 15 mΩ max |
| +3V3 buck | `TPS563201DDCR` U9; `XAL7030-222MEC` L3; 2×10 µF+0.1 µF input; 0.1 µF BST; 2×22 µF+10 µF output; FB 33 kΩ R30 / 10 kΩ R31; EN pulled to +5V_SYS via 10 kΩ R32 | Vout = 0.768×(1+33/10) = **3.302 V**; ripple/peak I at 3 A = 0.88 A p-p / 3.44 A peak |
| Gated rails | U10/U11 `TPS22918DBVR` 3.3 V load switches (ON=`PWR_EN`, CT 1 nF, QOD=VOUT, 1 µF in, 10 µF+0.1 µF out) → `3V3_PERIPH`, `3V3_CODEC`; `AP2112K-1.8TRG1` U12 from `3V3_PERIPH` → `+1V8` (1 µF in/out, EN=VIN) | Gate codec/peripherals; +1V8 supply for 1.8 V domain |
| Modem VBAT | `TPS55288RPMR` U13; `IHLP5050CEER4R7M01` 4.7 µH L4; `CSD17578Q3A` Q7/Q8 buck leg; 4×10 µF input; 10 µF 25 V VCC C51 (effective-capacitance margin over 4.7 µF); 0.1 µF BOOT1/2; FSW 49.9 kΩ R33 (400 kHz); DITH 10 nF C59; MODE 24.9 kΩ R34 (internal VCC/0x75/PFM); ILIM 49.9 kΩ R35 (~6.6 A avg); CDC 100 kΩ R36; COMP 4.7 kΩ R37 + 10 nF C60 + 100 pF C61; FB 100 kΩ R38 / 28.7 kΩ R39; ISP/ISN=VOUT | Vout = 0.846×(1+100/28.7) = **3.794 V** nominal (3.753–3.834 V over 0.837–0.855 V ref); requires I2C configuration before OE (see §10.3.5) |
| Modem load switch/caps | `TPS22965DSGR` U14 (VIN=`MODEM_VIN`, VBIAS=+5V_SYS, ON=`MODEM_PWR_EN` with 100 kΩ pulldown R40, CT 1 nF C62) → `VBAT_MODEM`; 8×100 µF + 2×22 µF + 0.1 µF local (C63-C73 = **844 µF nominal**) | ≥420 µF requirement met nominally (>~560 µF estimated effective after DC bias; verify in Phase 7); 6 A switch, 16 mΩ, 1.8 A peak drop ~29 mV |
| Power latch/button | Q9 `BSS84` VSYS→`PWR_EN`; R41 100 kΩ gate pull-up, R42 100 kΩ PWR_EN pulldown; SW1 `TL3340AF160QG` on `BTN_SW` with R43 100 kΩ pull-up and R44 10 kΩ to `LATCH_G`; Q10 `MMBT3904` holds latch from `PWR_HOLD` (R46 10 kΩ base, R47 100 kΩ pulldown); R48/R49 100 kΩ USB_VBUS divider → Q11 `AO3400A`; D2 `1N4148W` + R45 10 kΩ to `PWR_BUTTON_N` | Off/button-boot/held/shutdown/USB-attached/battery-only states implemented; D2 blocks VSYS backfeed into +3V3 |

New/changed passives not previously in the Phase 1 resistor/passive table:
`330 Ω RC0402FR-07330RL` R22 (DigiKey **2,239,004** stock active), `5.23 kΩ RC0402FR-075K23L`
R15 (**16,654** stock active), `30.1 kΩ AC0402FR-0730K1L` R16 (**15,880** stock active; RC version
0 stock), `110 Ω RC0402FR-07110RL` R14 (**46,359** stock active), `6.8 kΩ AC0402FR-076K8L` R28
(**101,768** stock active), `28.7 kΩ AC0402FR-0728K7L` R39 (**55,704** stock active), `24.9 kΩ RC0402FR-0724K9L` R34
(**1,370,361** stock active; recommended datasheet MODE value). Existing
selected values used: 100 kΩ, 10 kΩ, 4.7 kΩ, 1 kΩ, 2.2 kΩ, 49.9 kΩ, 33 kΩ, 12 kΩ, 100 Ω;
100 nF, 1 nF, 10 nF, 47 nF, 10 pF, 100 pF, 1 µF, 2.2 µF, 10 µF, 22 µF, 100 µF (the selected
4.7 µF 0603 part is not populated on this sheet after REGN/VCC moved to 10 µF 25 V). All stock
and lifecycle checks observed 2026-12-21 (DigiKey); recheck at BOM time per SEL-4 before ordering.

Library changes (recorded in `symbol-pins.md` Rev 0.15): two new project symbols
(`BQ29702DSER`, `IHLP5050CEER1R0M01`) bring `schematics/piphone.kicad_sym` to **66 symbols**; duplicate
`power_out` pin types changed to `passive` on `TPS55288RPMR` pin 26 and `TPS22965DSGR` pin 8
(pin numbers/geometry unchanged; remaining pin 11/pin 7 retain `power_out`) to clear two ERC
`pin_to_pin` errors, then placed symbols were refreshed from the library.

### 10.3 Circuit design review

#### 10.3.1 USB-C / PD / host VBUS
- **ESD/protection:** `TPD4E05U06DQAR` clamps USB D+/D− and CC1/CC2 (5.5 V standoff); `SMBJ12A-13-F`
  clamps raw VBUS (12 V standoff >9 V). `USB_VBUS` feeds STUSB4500 VDD and the Q1 PD switch.
- **PD sink negotiation:** STUSB4500 is configured for dead-battery operation by tying CC1DB/CC2DB to
  CC1/CC2; VDD from raw VBUS allows source attach while the system is off; VBUS_EN_SNK (open-drain
  active low) pulls Q1's gate low through 100 Ω against the 100 kΩ source-gate pull-up. When no
  source is attached, Q1 is off and its body diode blocks USB_VBUS→CHG_VBUS; when on, Q1 passes
  negotiated VBUS to BQ25890. `VBUS_VS_DISCH` (1 kΩ to VBUS) and `DISCH` (1 kΩ to CHG_VBUS) limit
  discharge currents per datasheet.
- **Critical provisioning requirement — STUSB4500 NVM defaults:** the STUSB4500 ships with
  SNK_PDO_NUMB=3 and PDO1 5 V/1.5 A, PDO2 **15 V/1.5 A**, PDO3 **20 V/1.0 A** (highest priority).
  With default NVM it will request 15 V/20 V from a capable source, exceeding the 9 V design and the
  12 V TVS / 16 V capacitor ratings. **Before any source capable of >5 V is connected, the NVM must
  be programmed to: PDO1 = 5 V / 3.0 A; PDO2 = 9.0 V / 3.0 A; SNK_PDO_NUMB = 2 (PDO3 unused);
  POWER_ONLY_ABOVE_5V = 0 (5 V fallback enabled); POWER_OK configuration retained so POWER_OK2
  indicates the 9 V contract (POWER_OK3 unused).** Provisioning can be done once through I2C 0x28
  from the CM5 or a production fixture using a **5 V-only** source or battery-powered boot; firmware
  must also validate/reapply the PDO registers at every boot and never connect a >5 V source to an
  unprovisioned board. This is a mandatory manufacturing/firmware step and Phase 7 verification
  item; it does not relax PWR-9/USB-5. The schematic intentionally uses the 9 V-rated TVS/parts
  selected in Phase 1; no 15/20 V operation is allowed.
- **5 V fallback / dead battery:** with the programmed PDOs, a source offering only 5 V matches PDO1
  and VBUS_EN_SNK enables Q1 at 5 V; `POWER_OK2` stays high-Z (5 V), `ATTACH` low. A source offering
  9 V selects PDO2; `POWER_OK2` asserts low. This provides PWR-15 hardware attach/negotiation
  feedback; I2C telemetry from STUSB4500 and BQ25890 provides status/fault details.
- **Host VBUS sourcing and reverse protection:** AP22653W6-7 switches `+5V_SYS` to `HOST_5V` with
  adjustable current limit (`R_ILIM=10 kΩ`: 2.43 A min, 2.67 A typ, 2.89 A max, per datasheet fit
  equations), active-high EN `USB_HOST_EN`, open-drain `/FAULT` (`USB_HOST_FAULT_N`, 10 kΩ pull-up)
  and reverse-current blocking. Because AP22653's OUT absolute maximum is 6.0 V while `USB_VBUS` can
  be 9 V in sink mode, **back-to-back P-FETs Q2/Q3** (common sources `HOST_MID`, drains at `HOST_5V`
  and `USB_VBUS`, gates `HOST_G`, 100 kΩ gate-source pull-up R13) isolate `HOST_5V`/AP22653 from a
  9 V source in either direction; Q4 `AO3400A` pulls `HOST_G` low when `USB_HOST_EN` is high.
  A hardware lockout using Q12 (`AO3401A` P-MOS high-side inverter from `PD_ATTACH_N`), Q13
  (`AO3400A`) and R50-R52 forces Q4's gate (`HOST_GATE_DRV`) low whenever STUSB4500 reports a source
  attach, preventing host-mode contention/backfeed even if CM5 software asserts `USB_HOST_EN`
  incorrectly. Host switching is verified for 5 V peripheral power up to the ~2.4 A guaranteed limit;
  host VBUS must be included in the PWR-6 12.5 W carrier budget.
- **Residual USB-C role limitation (Phase 3/4/7; superseded by Phase 6 §14 hardware CC role switch with hardware source-attach interlock — see §14):** STUSB4500 is a sink-only controller and keeps
  its Rd terminations on CC1/CC2; the carrier therefore does not present DFP Rp pull-ups for direct
  USB-C peripheral host operation. Host mode is intended for USB-C-to-USB-A adapters/peripherals
  (which work with the GPIO-switched VBUS) and legacy USB 2.0 data; direct USB-C peripheral host
  attach and CM5 CC pins 94/96 (to be assigned/isolated in Phase 3, not tied directly in parallel
  with STUSB4500) remain explicit Phase 3/4/7 verification items. This limitation is recorded rather
  than silently claiming full USB-C DFP operation.

#### 10.3.2 Charger — BQ25890
- **Power path:** raw `USB_VBUS` → Q1 → `CHG_VBUS` → BQ25890 VBUS (pin 1, 1 µF C8) → internal
  RBFET/HSFET/LSFET buck → SW (pins 19/20) → L1 1 µH → SYS (pins 15/16)=`VSYS` with 22 µF+10 µF;
  BAT (pins 13/14) → `BAT_PACK_P` with 10 µF C15; PMID 2×10 µF C9/C10; BTST-SW 47 nF C11; REGN
  10 µF 25 V C12 (chosen over a 4.7 µF 10 V 0603 part to retain >4.7 µF effective capacitance
  after DC-bias derating at ~6 V). BAT connects to the raw cell positive, while the carrier's
  low-side protector switches the cell negative return. L1 ripple at 9 V→3.8 V, 1.5 MHz is ~1.5 A p-p; 24 A/3.5 mΩ inductor has
  large margin and low DCR loss.
- **Input current limit:** `R_ILIM=110 Ω` gives `IINMAX = KILIM/RILIM` = **3.23 A typ**
  (2.91 A min, 3.55 A max; KILIM 320/355/390 AΩ). Firmware should set the I2C `IINLIM` register to
  match the negotiated source (3.0 A for 9 V/3 A; 3.0 A or lower for 5 V/3 A) and set VINDPM for the
  contract; the ILIM pin hardware-clamps the upper bound. At 9 V/3 A the 27 W source supports the
  25 W system ceiling plus only limited charging; BQ25890 NVDC/input-current regulation reduces
  charging first when system demand rises.
- **Charge voltage vs protection:** BQ25890 default VREG = **4.208 V**; register range extends to
  4.608 V. Firmware must cap VREG **≤4.30 V** so the BQ29702 4.35 V OVP (4.34 V min) does not trip
  and the cell stays within Li-ion limits. BQ25890's own BATOVP is 104% of VREG.
- **TS/NTC network:** REGN→5.23 kΩ R15→TS; TS→30.1 kΩ R16 ∥ NCU18XH103F60RB 10 kΩ B3434K NTC→GND.
  Calculated VTS/VREGN: 0 °C **73.75%** (BQ25890 T1 cold threshold 73.25%), 10 °C **68.59%**
  (T2 68.25%), 25 °C **58.94%**, 45 °C **44.39%** (T3 44.75% JEITA), 60 °C **34.16%**
  (T5 34.375% hot suspend). Open NTC gives 85.2% (above BCOLD 77% → charge suspended); shorted NTC
  gives 0% (below hot threshold → suspended). This implements independent thermal qualification
  (PWR-7/PWR-16) and complements the MCP9808 board temperature sensor.
- **Control/telemetry:** `CE` (`CHG_CE_N`) pulled low through 100 kΩ R17 to enable charging by
  default, CM5 can pull high to disable; `STAT` (`CHG_STAT_N`), `INT` (`CHG_INT_N`) and `DSEL`
  (`CHG_DSEL`) open-drain pulled up to +3V3; D+/D− connected to `USB_DP/USB_DN` for BC1.2/charger
  detection; OTG tied low (charger boost mode unused), QON NC (internal pull-up; no ship-mode
  button function required), EP/power ground to GND. I2C address 0x6A; ADC registers supply
  VBUS/BAT/SYS/TS and charge-current telemetry for PWR-15/PWR-16.
- **Startup/dead-battery and D+/D− considerations (Phase 3/4/7 carry-forward):** BQ25890 default
  charge current is 2.048 A and default VREG 4.208 V, while its reset `IINLIM` is 500 mA until
  D+/D− source detection or CM5 I2C configuration raises it (hardware ILIM clamps at 3.23 A typ).
  A PD-only source with non-BC1.2 D+/D− could therefore limit initial input to 500 mA until CM5
  boots and writes `IINLIM` (3.0 A at 9 V/3 A); dead-battery cold-boot from such a source, and the
  sharing of `USB_DP/USB_DN` with BQ25890 detection while CM5/USB mux are active, must be verified in
  Phase 3/4/7 (firmware can disable `AUTO_DPDM` and set limits over I2C once booted; add an
  isolation/precharge strategy if cold-boot at 500 mA proves insufficient). This does not affect
  the 9 V/3 A charging capability after configuration.

#### 10.3.3 Battery protection — BQ29702 + 2× CSD17578Q3A
- **Topology:** `BAT_PACK_P` (XT30 pin 1) is raw cell positive; `BAT_PACK_N` (XT30 pin 2) is raw cell
  negative, tied to BQ29702 VSS (pin 4). Protection N-FETs are low-side: Q5 (charge FET) source
  pins 1-3 at system `GND`, drain 5-9 at `PROT_MID`, gate at `COUT`; Q6 (discharge FET) source
  pins 1-3 at `BAT_PACK_N`, drain 5-9 at `PROT_MID`, gate at `DOUT`. Body diodes oppose, so either
  FET can block the corresponding direction. BQ29702 BAT (pin 5) senses cell+ through 330 Ω R22
  with 0.1 µF C16 to VSS; V− (pin 6) senses system GND/PACK− through 2.2 kΩ R21 for overcurrent/
  short-circuit detection across the FETs. U5 pin 1 NC is explicitly no-connect.
- **Thresholds and 5 A suitability (BQ29702):**
  - OVP **4.35 V ±10 mV**, delay 1 s, release hysteresis 100 mV; firmware charge-voltage cap
    ≤4.30 V keeps ≥40 mV margin to minimum OVP (4.34 V) at default 4.208 V (≥130 mV).
  - UVP **2.8 V ±50 mV**, delay 96 ms; protects over-discharge; release hysteresis 100 mV.
  - OCC **−155 mV ±15 mV**, delay 8 ms; with 2×CSD17578 18.8 mΩ max (25 °C) trips at ~7.4 A min /
    ~8.2 A typ (charge direction); charge budget ≤3 A stays far below; protects charge overcurrent.
  - OCD **160 mV ±15 mV**, delay 16 ms; 145 mV min / 18.8 mΩ = **7.71 A min at 25 °C** (8.51 A typ),
    comfortably above 5 A. With a conservative hot Rds(on) multiplier ≤1.5× (28.2 mΩ total), the
    minimum threshold still trips at ≥5.14 A at 125 °C; typical FET temperature rise at 5 A is low
    (see §10.4), and Phase 5 layout/Phase 7 must verify hot trip margin. Old BQ29700/SI7288
    (100 mV/44 mΩ) would trip near 2.3 A and was rejected.
  - SCD **0.3 V ±0.1 V**, delay 250 µs; 200 mV min / 18.8 mΩ ≈ 10.6 A at 25 °C; FETs rated 54 A
    pulsed/30 V; protects hard shorts before the battery/connector is damaged.
- **Loss/thermal:** at 5 A, typical 16.4 mΩ total gives ~0.41 W; max 18.8 mΩ gives ~0.47 W at
  25 °C (0.24 W per FET), hot ~0.66 W (0.33 W per FET) in 3.3×3.3 mm VSON with copper; acceptable
  with Phase 5 copper/thermal verification. Protection IC quiescent current ~4 µA; independent of
  pack PCM per BAT-7.

#### 10.3.4 Boost, 3.3 V, 1.8 V and gated rails
- **+5V_SYS boost (TPS61288):** FB divider 49.9 kΩ/6.8 kΩ gives **5.003 V** (R28 6.8 kΩ <15 kΩ,
  so optional feed-forward C6 is not required). At 3.0 V input, 5 V/3 A output estimate: inductor
  DC current ~5.44 A at 92% efficiency, ripple ~1.09 A p-p, peak ~5.98 A; XAL7030-222MEC
  (18 A Isat, 10 A Irms/20 °C rise, 15 mΩ max) and TPS61288 15 A peak switch limit have margin.
  Output 4×22 µF+100 µF 25 V/10 V 1210 capacitors; COMP 12 kΩ + 10 nF series + 10 pF to GND
  (conservative crossover for effective ~100 µF output; verify loop in Phase 7). EN is `PWR_EN`;
  internal pulldown keeps off when latch is off. At 15 W output from 3.0 V, estimated loss ~1.1 W
  (inductor DCR ~0.4 W + IC/switch ~0.6-0.7 W); VQFN-HR thermal pad/vias required in Phase 5.
- **+3V3 buck (TPS563201):** 33 kΩ/10 kΩ gives **3.302 V** (internal VFB 0.768 V). At 3 A load the
  ripple is 0.88 A p-p, peak 3.44 A; XAL7030-222MEC has ample saturation/thermal margin. Input
  2×10 µF+0.1 µF, output 2×22 µF+10 µF (54 µF nominal, within the datasheet 20–68 µF table),
  100 nF BST, EN pulled to +5V_SYS through 10 kΩ. Estimated efficiency ~90-92%, dissipation
  ~0.3-0.5 W at 3 A. +3V3 powers the two load switches, logic/sensors and the 1.8 V LDO.
- **Load switches (TPS22918DBVR ×2):** input +3V3 with 1 µF, output 10 µF+0.1 µF each, CT 1 nF
  (~2.5 ms rise limiting inrush), QOD tied to VOUT (fast rail discharge on shutdown), ON driven by
  `PWR_EN` (VSYS 3.0-4.35 V is within the 5.5 V ON/VIN ratings). `3V3_PERIPH` and `3V3_CODEC` are
  2 A-rated switches; actual loads are budgeted below.
- **+1V8 LDO (AP2112K-1.8):** input `3V3_PERIPH`, EN tied VIN, 1 µF input/output; dropout 1.5 V.
  Thermal budget limited to **≤150 mA continuous** (0.225 W worst-case LDO dissipation) despite
  600 mA rating; audio codec 1.8 V/sensor loads are below this allocation (verify total in Phase 3).
- **Rail gating/state:** `PWR_EN` low turns off TPS61288, TPS55288 (EN/UVLO), TPS22918s and hence
  +5V_SYS/+3V3/+1V8; TPS563201 has no independent EN control, so +3V3 exists only while +5V_SYS is
  up. `3V3_PERIPH`/`3V3_CODEC` are off in the off state; modem `VBAT_MODEM` is doubly gated by
  TPS55288 OE (default 0) and TPS22965 `MODEM_PWR_EN` (100 kΩ pulldown).

#### 10.3.5 Modem VBAT — TPS55288 + TPS22965
- **Topology:** VSYS → Q7/Q8 `CSD17578Q3A` buck leg → L4 4.7 µH → SW2/VOUT internal boost leg →
  `MODEM_VIN` (4×22 µF + 100 µF) → TPS22965 → `VBAT_MODEM` (8×100 µF + 2×22 µF + 0.1 µF).
  `ISP/ISN` tied to VOUT disables output current-sense limit; average inductor current limit set by
  R35 49.9 kΩ = `330000/49900` ≈ **6.6 A** (formula from datasheet), peak limit internal. At
  VIN=3.0 V, VOUT=3.794 V, IOUT=3 A and 90% efficiency, inductor DC current ≈4.22 A, ripple
  ≈0.33 A p-p, peak ≈4.38 A; IHLP5050CEER4R7M01 (10 A rated, 24 A sat, 15 mΩ max) and CSD17578
  FETs (30 V, 8.2 mΩ typ/9.4 mΩ max @4.5 V) have margin. VCC decoupling C51 is 10 µF 25 V 0805
  (chosen over 4.7 µF 10 V 0603 for DC-bias margin at 5.2 V). Estimated 3 A loss ~1.26 W (split IC,
  FETs, inductor); 1.8 A peak loss ~0.6 W.
- **Output voltage and required firmware configuration:** FB divider 100 kΩ/28.7 kΩ with external
  reference 0.846 V gives **3.794 V** nominal (3.753-3.834 V over reference min/max), within required
  3.135-4.4 V and near nominal 3.8 V. TPS55288 default `VOUT_FS` uses internal feedback and `OE=0`
  (output disabled); MODE resistor 24.9 kΩ (recommended Table 7-2 value) selects internal VCC,
  I2C address 0x75 and PFM. **Before enabling OE, firmware must write REF=0x02C6 (0.846 V) and
  VOUT_FS FB=1 (0x80), then set OE=1**; enabling OE with internal defaults would produce 5.0 V from
  the default 282 mV reference/internal 0.0564 ratio — still below TPS22965's 5.7 V maximum and
  isolated from the modem because MODEM_PWR_EN defaults low, but not an allowed modem rail voltage.
  Firmware must verify the rail is ~3.8 V before asserting `MODEM_PWR_EN`; on shutdown deassert
  `MODEM_PWR_EN` first (TPS22965 output pulldown discharges VBAT_MODEM) before clearing TPS55288 OE
  to avoid body-diode discharge of the 844 µF bank into `MODEM_VIN`. Configuration and hardware
  strap address/TPS55288 MODE are also recorded in Phase 3 firmware notes.
- **Load switch and local capacitance:** TPS22965DSGR is a 5.7 V, 6 A, 16 mΩ load switch with VBIAS
  from +5V_SYS (required ≥VIN and 2.5-5.7 V), ON active high from CM5 `MODEM_PWR_EN` (3.3 V, 100 kΩ
  pulldown), CT 1 nF limiting inrush into 844 µF. 8×100 µF 1210 10 V + 2×22 µF 25 V + 0.1 µF give
  **844 µF nominal** behind the switch (requirement ≥420 µF); accounting for DC-bias derating at
  3.8 V, effective capacitance is estimated >560 µF (verify Phase 7). TPS22965 body diode conducts
  VOUT→VIN if output capacitance exceeds input when supply drops, hence the shutdown sequence above;
  input bank 4×22 µF+100 µF = 188 µF limits VIN droop during turn-on (~3.2 mC inrush → ~17 mV
  droop).

#### 10.3.6 Power latch and button
Verified states (PWR-10):

| State | Q9 gate / `PWR_EN` | Behavior |
|---|---|---|
| Off (battery only, button released, no USB) | R41 pulls `LATCH_G` to VSYS; Q9 off; R42 pulls `PWR_EN` low | All converters/load switches off; BQ25890 BATFET + fuel gauge/protection quiescent only; no backfeed |
| Button boot | SW1 pulls `BTN_SW` to GND; R41 100 kΩ / R44 10 kΩ divider brings `LATCH_G` to ~0.09·VSYS (~0.38 V at 4.35 V); Q9 on | `PWR_EN` rises to VSYS; TPS61288/TPS55288 EN high, TPS22918s on; +5V_SYS/+3V3 rise; CM5 boots |
| CM5-held run | CM5 drives `PWR_HOLD` high → Q10 `MMBT3904` saturates, holding `LATCH_G` low via R46/R47 | Stays on after button release |
| Clean shutdown | CM5 releases `PWR_HOLD`; Q10 off; if no button and no USB, R41 turns Q9 off | `PWR_EN` falls; all rails off; TPS55288/load switch default off |
| Sleep/wake | CM5 keeps `PWR_HOLD` high; button press pulls `PWR_BUTTON_N` low through D2/R45 | Wake/GPIO interrupt to CM5 pin 92; modem can be independently gated by `MODEM_PWR_EN` |
| USB attached | `USB_VBUS` (5-9 V) → R48/R49 100 kΩ divider (`USB_DET`) drives Q11 `AO3400A` on, pulling `LATCH_G` low | Auto-boots and holds latch while USB power present; Q11 Vgs ≤4.5 V at 9 V; divider draws ~45 µA |
| Battery-only | VSYS from BQ25890 SYS/BATFET; latch works from VSYS; no USB divider current | Battery quiescent dominated by BQ25890/fuel gauge/protection; `PWR_EN` hard low when off |

`PWR_BUTTON_N` diode D2 (anode sense node, cathode `BTN_SW`) prevents VSYS backfeed into +3V3 when
the latch/button node is high and the system is off; R45 10 kΩ pulls the sense node to +3V3 when
on. Q10 base pulldown R47 and Q9 gate pull-up R41 prevent unintended turn-on from
leakage; `PWR_EN` pulldown R42 keeps TPS61288/TPS55288/TPS22918 disabled when Q9 is off. PWR-12
mitigations (5G disable/band restriction/LTE-only/sleep/power-down) are firmware items.

#### 10.3.7 Fuel gauge, temperature sensor and I2C map
- `MAX17048G+T10` (0x36) is powered from `BAT_PACK_P`/system GND with 0.1 µF; ModelGauge voltage-based
  SoC plus voltage telemetry; `ALRT` open-drain pulled up 10 kΩ and routed as `FUEL_ALRT_N` for
  hardware low-battery interrupt (PWR-14).
- `MCP9808T-E_MS` board temperature sensor at **0x19** (A0=+3V3, A1=A2=GND) with `ALERT`
  `TEMP_ALRT_N`; +3V3/0.1 µF. Address chosen to avoid the fixed TLV320AIC3204 codec address 0x18.
- I2C bus on POWER sheet: `I2C_SCL`/`I2C_SDA` with 4.7 kΩ pull-ups R25/R26 to +3V3; STUSB4500
  0x28, BQ25890 0x6A, MAX17048 0x36, MCP9808 0x19, TPS55288 0x75. The 4.7 kΩ pull-ups are
  the single bus pull-up set for these devices (plus per-sheet devices as verified in Phase 3).

### 10.4 Current and thermal budget analysis (analytical; Phase 7 bench verification pending)

**Hard limits restated:** on battery **total battery power <15.0 W AND total battery current <5.0 A**
simultaneously; at 3.0 V minimum battery these coincide (15 W = 5 A). With USB-C connected, total
system load excluding charging is capped at **25 W** (CM5 12.5 W + carrier 12.5 W); charging has a
separate thermally managed budget; 5 V fallback source capability must be respected. The following
is the design/software allocation; firmware must enforce it (PWR-4/PWR-12/PWR-13).

**Battery-mode budget (Vbat 3.0-4.2 V):**

| Load / allowance | Budget | Implementation / note |
|---|---:|---|
| CM5 | **5.0 W software cap on battery** (initial 7 W budget not compatible with worst-case simultaneous loads + losses at <15 W; 5 W cap explicitly allowed by PWR-2) | CM5 firmware power/thermal governor; otherwise 7 W allowed only if other loads reduce |
| Display | **1.75 W max**, brightness locked 70% on battery | PWR-3, firmware/display control |
| Carrier logic/sensors/peripherals | **0.2 W** in worst-case peak budget; keep peripheral rails gated/low-power | 3.3 V/1.8 V loads; 3V3_CODEC/PERIPH can be gated/slept |
| Modem VBAT | Hardware rail capable **3 A/11.4 W** and 1.8 A Sub-6 peak per PWR-11; battery-mode **average budget 4.5 W (1.18 A)**; 1.8 A peak only in non-simultaneous burst states | 844 µF local bulk; firmware 5G-disable/LTE-only/band restriction/sleep/power-down (PWR-12); see peak analysis below |
| Conversion/protection losses | ~0.8-1.1 W at 3.0 V worst-case | 5 V boost ~0.5-0.6 W, modem rail ~0.5-0.6 W, 3.3 V buck ~0.1 W, Q5/Q6 + BQ25890 BATFET path ~0.5-0.9 W at high current |

**Battery-mode worst-case peak check at 3.0 V:** loads CM5 5.0 + display 1.75 + carrier 0.2 +
modem 1.8 A×3.8 V = 13.79 W; with ~93% conversion efficiency (~1.0 W loss) plus ~0.7-1.0 W
protection/BATFET path loss, total battery draw is ~15.5-15.8 W (~5.2 A at 3.0 V), **above the hard
limit**. Therefore the full simultaneous state (5 W CM5 + 1.75 W display + full 1.8 A Sub-6 modem
peak) is **not an allowed battery state**. Permitted battery states use 5G-disabled/LTE-only/band
restriction (PWR-12), gated peripherals, and burst/thermal management so the combined draw stays
below 15 W/5 A; at 3.7 V, the same 13.79 W loads plus ~1.6 W losses is ~15.4 W and remains above
15 W if exact maxima coincide, hence firmware coordination (e.g., CM5 throttle below 5 W or modem
TX reduction during rare peaks) is mandatory until Phase 7 measurements quantify actual LTE/modem
peak behavior. The hardware rail still meets the PWR-11 3 A capability and 1.8 A Sub-6 peak
requirement; the restriction is a system power-budget/software operating rule, not a hardware
shortfall. **This is a Phase 7 mandatory measurement/verification item: battery current/power
must be measured across modem TX bursts, CM5 load, display 70%, and charging states; if
LTE-only peak cannot be constrained by modem firmware, add hardware current limiting/sensing or
reduce operating budgets before release.** No claim of measured compliance is made.

**USB-C connected budget (excluding charging):**

| Source / condition | Budget / analysis |
|---|---|
| 9 V / 3 A PD source (27 W input) | STUSB4500 programmed PDO2 9 V/3 A; BQ25890 input current limit set to 3.0 A (ILIM hardware max 3.23 A typ/3.55 A max); system budget ceiling 25 W = CM5 12.5 W + carrier 12.5 W. Allowance for charging is whatever input power remains after system load and losses; charger reduces/tapers charge as system demand rises. |
| Carrier 12.5 W allocation | Display 1.75 W; modem 3.8 V average allocation ~5.7 W (1.5 A) with 1.8 A/6.84 W short peaks; SSD/store ~2.0 W; Meshtastic ~0.5 W; audio ~0.5 W; sensors/logic ~0.5 W; USB host VBUS shares remaining budget/time (max 2.4 A guaranteed by AP22653, up to ~12 W if other carrier loads idle). Worst simultaneous non-host carrier sum ~11.3 W ≤12.5 W. Software caps total carrier + CM5 to ≤25 W and host VBUS to the remaining budget. |
| 5 V / 3 A fallback (15 W input) | BQ25890 input limit 3.0 A/3.23 A typ and VINDPM protect the source; source supplies up to ~13-14 W after losses to system+charging; charging tapers first; software reduces nonessential loads/charging if system demand exceeds 5 V source capability. PWR-6 25 W is not achievable from a 15 W fallback source; PWR-7/firmware respects source capability. |
| BQ25890 SYS/SW current | Recommended SW output current max **5 A**. At SYS 4.2 V that is ~21 W continuous; at 4.0 V ~20 W. The 25 W ceiling is therefore not a continuous 5 A-SW operating point at low SYS voltage. Continuous system allocation must stay within 5 A SW (≤~20 W) or use BQ25890 BATFET battery supplement for short peaks only (BATFET rating 6 A continuous/9 A peak); battery supplement while charging is not a steady-state mode. Documented reduced continuous budget satisfies PWR-4 and keeps PWR-6 as the hard upper ceiling; Phase 7 must verify worst-case system loads. |
| Host VBUS on battery | AP22653 max 2.89 A/5 V =14.4 W (guaranteed 2.43 A/12.2 W) could alone consume most of the 15 W battery budget; host VBUS must be off or tightly limited/accounted in firmware whenever on battery, and only enabled with compatible peripheral load. Hardware current limit bounds fault current; software enforces PWR-1. |

**Protection and thermal summary:**
- Q5/Q6 at 5 A: 0.41 W typ / 0.47 W max at 25 °C, ~0.66 W hot, 0.21-0.33 W per 3.3×3.3 VSON —
  requires wide copper pours and thermal vias in Phase 5.
- BQ25890 at 9 V input / ~2-3 A charging or high system load: estimated 1.0-1.5 W package
  dissipation (WQFN-24 4×4 with thermal pad/vias); internal thermal regulation 120 °C and shutdown
  160 °C; TS/NTC and MCP9808 provide system thermal management.
- TPS61288 boost at 15 W output from 3.0 V: ~1.0-1.2 W total loss (IC + XAL7030 DCR ~0.4 W);
  VQFN-HR thermal pad + vias required; VCC 2.2 µF and BST 0.1 µF per datasheet.
- TPS55288 modem rail at 3.8 V/3 A from 3.0 V: ~1.26 W total loss (IC + 2 CSD17578 + IHLP DCR);
  at 1.8 A peak ~0.6 W; thermal relief and copper area must be verified in Phase 5/7.
- TPS563201 3.3 V buck: ~0.3-0.5 W at 3 A; AP2112 1.8 V LDO: ≤0.225 W at 150 mA budget.
- TPS22965 16 mΩ at 1.8 A = ~52 mW; SI4435 PD Q1 and host Q2/Q3 losses ~0.2-0.4 W at 2.4-3 A
  (SOIC-8 packages); AP22653 internal switch limits host current.
- NTC/board thermal thresholds computed in §10.3.2; BQ25890 JEITA/hot/cold suspend plus MCP9808
  board alert implement PWR-8/PWR-16; final thermal soak/IR measurements are Phase 7.

### 10.5 Schematic verification evidence and G2 closure

- **Schematic file:** `/home/jbame/Projects/kicad/piphone/power.kicad_sch`, A0 landscape, title
  block `PiPhone Carrier - POWER` / Rev 0.15 / 2026-12-21, saved via Copperpour. No design comments
  in schematic (markdown only, SEL-5).
- **Connectivity:** `validate_component_connections` = **0 unconnected**; `find_orphan_items` =
  **0 orphans**; `find_single_pin_nets` = only `PWR_HOLD` (1 pin on R46) — intentional global-label
  stub to be connected to CM5 pin 92 in Phase 3; `check_schematic_page_fit` = no out-of-frame
  findings.
- **ERC (root `schematics/piphone.kicad_sch`, includes POWER sheet):** **0 errors, 1 warning**, the warning
  being `isolated_pin_label` for the intentional `PWR_HOLD` cross-sheet global label (CM5 sheet not
  yet populated; Phase 3 completion). Evidence saved to `evidence/phase2/phase2-power-erc.json` (tool JSON, root
  run 2026-12-21). ERC `pin_to_pin` errors for duplicate VOUT pins were resolved by library pin-type
  edit + symbol refresh, not by relaxing project ERC rules.
- **Netlist:** `/home/jbame/Projects/kicad/piphone/evidence/phase2/phase2-power-netlist.net` generated from the
  project root with the populated POWER sheet; per-component pin/net mapping was read back via
  `export_netlist_summary` and checked against the intended pin map: 162 populated components,
  91 nets, 0 mismatches (12 NC pins flagged no-connect; all PWR_FLAGs tied to GND, +3V3, USB_VBUS,
  CHG_VBUS, BAT_PACK_P, BAT_PACK_N, PROT_BAT as intended).
- **Render/readability:** PDF/SVG render inspected; component blocks are organized by function
  on the A0 sheet. `check_schematic_overlaps` reports 40 minor text-only overlaps (labels on
  adjacent 2.54 mm-pitch IC pins, two GND labels, and dense passive value/label text); no
  electrical overlap, no unconnected items. These readability-only overlaps are recorded for
  Phase 4 cleanup, not ERC errors. Autoplace fields reduced field self-overlaps from 72 to 0
  (remaining field/pin overlaps limited to the dense TPS55288 label cluster).
- **G2 gate:** charger, protection, boost, rails and latch pass the analytical design review
  above; ERC errors resolved; current/thermal analysis and netlist evidence saved. **G2 — Power
  architecture approved: SATISFIED 2026-12-21 at Rev 0.15**, with the mandatory STUSB4500 NVM
  provisioning and firmware configuration items (§10.3.1/§10.3.5), dead-battery cold-boot/D+/D−
  input-limit behavior (§10.3.2), Phase 3 CM5/CC connections (`PWR_HOLD`, `USB_CC1/2`,
  `PWR_BUTTON_N`), host-mode CC/Rp limitation (§10.3.1), and Phase 7 bench/thermal/current
  measurements explicitly carried forward. No PCB edits, part orders, fabrication, or Phase 3 work
  were done.

---

## 11. Phase 3 remaining-sheet implementation, design review, and G3 closure — Rev 0.16 (2026-12-22)

### 11.1 Scope, completion summary, and evidence

Phase 3 is complete: all seven remaining sheets — `cm5`, `usb_data`, `storage`, `modem_5g`,
`meshtastic`, `display`, and `audio` — were populated and wired entirely through Copperpour
MCP tools. Design-record revision is **Rev 0.16**; `requirements.md` remains **Rev 1.3** (no
requirement changed or was waived). Each Phase 3 sheet has a title block (`PiPhone Carrier -
<SHEET>`, date 2026-12-22, Rev 0.16) and an A0/A1 page matching its content (CM5, MODEM_5G and
AUDIO on A0; USB_DATA, STORAGE, MESHTASTIC and DISPLAY on A1). All design commentary remains in
markdown (SEL-5); no comments/text boxes were placed in KiCad design files.

- **Phase 3 additions:** 171 components (total project **333** components = 162 POWER + 171 Phase
  3): 84 capacitors, 44 resistors, 20 ICs/sensors/transducers, 10 connectors, 3 MOSFETs, 3
  switches, 3 latches, 2 speakers, 1 motor and 1 crystal. No component lacks a footprint.
- **Netlist:** exported `evidence/phase3/phase3-full-netlist.net` (from root `schematics/piphone.kicad_sch`): **239
  non-unconnected nets**, **223 intentional no-connect pins**, **0 single-pin non-unconnected
  nets**, **0 shorted nets**, **0 unconnected pins** (`validate_component_connections` valid), **0
  orphans**. All global-label nets have at least two pins across the hierarchy; the root has no
  hierarchical sheet pins (all cross-sheet signals use matching global labels, as on POWER).
- **ERC (root hierarchy):** `evidence/phase3/phase3-full-erc.json` — **0 errors, 9 warnings**. All 9 warnings are
  benign `multiple_net_names` warnings at the per-sheet `GND_S`/`GND`, `+3V3_S`/`+3V3` and
  `+1V8_S`/`+1V8` anchor points: the local-label net used for compact ground/rail fanout is tied to
  the stock power symbol at the sheet's decoupling-cap anchor; KiCad resolves the netlist to
  `GND`, `+3V3` and `+1V8` exactly as intended. No electrical warning remains (the Phase 2
  `PWR_HOLD` isolated-label warning is resolved by the CM5 GPIO5 connection).
- **Renders/page/overlaps:** all seven sheets rendered and inspected; `check_schematic_page_fit`
  reports **0 out-of-frame findings** on every sheet. `check_schematic_overlaps` reports only
  minor text/field overlaps on dense 2.54 mm-pitch pins and small passive reference/value text;
  no electrical overlaps and no overlapping symbols. These readability-only items are recorded for
  Phase 4 cleanup.
- **Library:** no new custom symbol/footprint; `schematics/piphone.kicad_sym` remains 66 symbols. Two
  electrical pin-type edits on `CM5_Connector_A` (pin 78 `GPIO_VREF` → `power_in`, pin 86
  `CM5_3.3V` → `passive`; pin 84 remains `power_out`) resolve ERC conflicts with no physical pin
  change; J3 was refreshed from the library; recorded in `symbol-pins.md` §9.1. New selected
  standard parts: `MCP23017-E/SS` (DigiKey 5,508 active) and 2.2 Ω `RC0402JR-072R2L` (DigiKey
  48,716 active), both recorded in `symbol-pins.md` §9.2–9.3 and `rough-layout.md` Rev 4.3.

### 11.2 CM5 sheet (`cm5.kicad_sch`) — connector mapping, GPIO allocation, and sensors/haptics

**Module interface.** J3 = `CM5_Connector_A` (module pins 1–100), J4 = `CM5_Connector_B` (module
pins 101–200). All ground pins are tied to GND; all six 5 V input pins (77/79/81/83/85/87) to
`+5V_SYS` with local 2×22 µF + 4×0.1 µF decoupling. `CM5_3V3` is the module 3.3 V output net
(pins 84/86) with 4.7 µF + 0.1 µF decoupling; it supplies `GPIO_VREF` (pin 78), the RTC `VBAT`
input (pin 76, no coin cell — time is not maintained when the carrier is off; documented as a
design choice), the display FFC +3.3 V (DISPLAY pin 22), and the small button/OTG pull-ups. The
CM5 3.3 V output budget must remain within 600 mA (300 mA per pin) including the display FFC
3.3 V load; this is a Phase 7 measurement/software note. `CM5_1.8V` pins 88/90 are intentionally
unconnected (carrier has its own `+1V8` LDO). `EEPROM_nWP` (pin 20) is left floating so the CM5
EEPROM remains writable; `PMIC_Enable` (pin 99) is left to its internal pull-up; `WL_nDisable`,
`BT_nDisable`, Ethernet, Fan, SDIO (direct SDIO not used), HDMI, MIPI1, USB3-1 SuperSpeed and
LED pins are intentionally no-connect flagged. All no-connects are explicitly marked.

**GPIO allocation (CM5 GPIO_VREF = CM5_3V3):**

| Function | CM5 pin / GPIO | Net / destination |
|---|---|---|
| I2C3 SDA / SCL | pin 30 GPIO6 / pin 37 GPIO7 | `I2C_SDA` / `I2C_SCL` (4.7 kΩ POWER pull-ups + 2.2 kΩ CM5-sheet pull-ups -> ~1.5 kΩ effective) |
| Meshtastic UART3 TX/RX | pin 39 GPIO8 / pin 40 GPIO9 | `RAK_UART_RX` (to RAK RX pin 31) / `RAK_UART_TX` (from RAK TX pin 33) |
| Modem UART4 TX/RX | pin 31 GPIO12 / pin 28 GPIO13 | `CM5_UART4_TX` / `CM5_UART4_RX` via TXS0108EPWR |
| I2S0 SCLK/WS/SDI/SDO | pins 49 GPIO18 / 26 GPIO19 / 27 GPIO20 / 25 GPIO21 | `CM5_I2S0_SCLK/WS/SDI/SDO` to audio muxes; codec is I2S slave |
| Codec MCLK | pin 54 GPIO4 (GPCLK0) | `AUDIO_MCLK_CM5` to MCLK mux throw 1 |
| Power latch hold | pin 34 GPIO5 | `PWR_HOLD` → Q10/R46 on POWER; firmware must assert early after boot |
| Host VBUS enable + OTG role | pin 44 GPIO10 | `USB_HOST_EN` raw request → POWER AP22653/Q12/Q13 lockout; hardware-gated `HOST_GATE_DRV` drives Q4/U3/U35/U2/Q14 (`USB_OTG_ID` inverter) — see §14 |
| USB mux select | pin 38 GPIO11 | `USB_MUX_SEL`, 100 kΩ pulldown default selects USB-C |
| Audio route select | pin 55 GPIO14 | `AUDIO_ROUTE_SEL`, 100 kΩ pulldown default selects CM5 I2S/MCLK |
| Sensor/haptic interrupts | pins 51 GPIO15, 29 GPIO16, 47 GPIO23 | `BNO_INT`, `VCNL_INT`, `BMP_INT` (10 kΩ pull-ups) |
| I/O expander interrupt | pin 46 GPIO22 | `MCP_INT` (`MCP23017` INTA, 10 kΩ pull-up) |
| Audio control | pins 45 GPIO24, 41 GPIO25, 50 GPIO17 | `CODEC_RESET_N`, `SPK_EN`, `JACK_DETECT` |
| Modem wake | pin 24 GPIO26 | `MODEM_WOWWAN_N` (3.3 V side of TXS0108 channel 6) |
| Haptic trigger | pin 48 GPIO27 | `HAPTIC_TRIG` → DRV2605 IN/TRIG (R94 100 kΩ pulldown) |
| Volume buttons | pin 58 GPIO2 / pin 56 GPIO3 | `VOL_UP_N` / `VOL_DOWN_N` (10 kΩ pull-ups + 0.1 µF debounce) |
| Power button | pin 92 `PWR_Button` | `PWR_BUTTON_N` from POWER D2/R45; short press wake/shutdown, long press forced shutdown |
| Recovery boot | pin 93 `nRPIBOOT` | `BOOT_N` with 10 kΩ pull-up and dedicated SW2 TL3340 recovery button to GND; hold during power-up for USB boot |
| USB OTG ID | pin 101 `USB_OTG_ID` | Q14 AO3400A open-drain inverter from `HOST_GATE_DRV` (Phase 6 §14; originally raw `USB_HOST_EN`) + 10 kΩ pull-up to `CM5_3V3`; gated host-mode high asserts ID low |
| USB-C CC1/CC2 | pins 94/96 | Explicitly no-connect: STUSB4500QTR exclusively controls `USB_CC1/2` and its Rd terminations; parallel CM5 CC termination would corrupt PD negotiation |
| Spare/ID pins | pins 35/36 ID_SC/ID_SD | No-connect (avoid HAT EEPROM boot probing); GPIO0/1 unused |

`PWR_HOLD` is a CM5 output driving Q10 via POWER-sheet R46; it is assigned to GPIO5, not pin 92
(pin 92 `PWR_Button` is an input and receives `PWR_BUTTON_N`). The Phase 2 note that called out
pin 92 as the eventual CM5 connection is satisfied by the pin-92 `PWR_BUTTON_N` connection and the
separate GPIO5 hold output.

**I/O expander U15 `MCP23017-E/SS` (0x20).** Added because all 28 CM5 GPIOs are allocated or
reserved. GPA0–GPA7 are inputs: `PD_ATTACH_N`, `PD_POWER_OK2_N`, `PD_POWER_OK3_N`, `PD_ALERT_N`,
`CHG_STAT_N`, `CHG_INT_N`, `FUEL_ALRT_N`, `TEMP_ALRT_N`; GPB0–GPB7: `MODEM_PWR_EN`,
`MODEM_FULL_CARD_POWER_OFF`, `MODEM_W_DISABLE1_N`, `MODEM_RESET_CTRL`, `CHG_CE_N`, `HAPTIC_EN`,
`USB_HOST_FAULT_N` (input), `RAK_RESET_N` (output). INTA is the only interrupt line used
(`MCP_INT`); INTB is no-connect. Slow status/control lines are polled/interrupt-driven over I2C;
`TEMP_ALRT_N` reaches GPA7 through R95 100 Ω (ERC pin-type separation). A0/A1/A2 grounded; VDD
`3V3_PERIPH` with 1 µF + 0.1 µF; reset 10 kΩ + 0.1 µF.

**Added phone-function blocks (HAP-1, IMU-1, OPT-1, BAR-1):**
- **Haptics:** U33 `DRV2605LDGSR` on `3V3_PERIPH` with 1 µF on VDD and REG, I2C address 0x5A,
  `HAPTIC_EN` from GPB5 (100 kΩ pulldown), `HAPTIC_TRIG` from GPIO27 (R94 100 kΩ pulldown),
  OUT+/OUT− to `Vybronics VC1027B200N` M1 pads; U34 `USBLC6-2SC6` clamps HAPTIC_P/N to
  `3V3_PERIPH`/GND for ESD/output protection (DRV2605 also has built-in short-circuit/thermal
  protection). Gold-plated motor contact pads and chassis pocket/retention remain Phase 5/7.
- **IMU:** U16 `BNO086` on `3V3_PERIPH`, I2C address **0x4A** (SA0=GND), PS1/PS0=GND (I2C),
  CLKSEL0=`3V3_PERIPH`, CLKSEL1 and XIN32/XOUT32 NC (internal oscillator), BOOTN 10 kΩ pull-up,
  NRST 10 kΩ pull-up + 0.1 µF RC (auto reset), CAP 0.1 µF, H_CSN tied high, H_INTN to GPIO15 with
  10 kΩ pull-up, ENV_SCL/ENV_SDA pulled up 2.2 kΩ to `3V3_PERIPH` (no external environmental
  sensor attached). All NC pins flagged. Magnetic/ferrous keep-out remains Phase 5.
- **Proximity/ALS:** U17 `VCNL4040M3OE` at top-edge zone, I2C 0x60, VDD through R62 22 Ω +
  C90 0.1 µF, ANODE on `3V3_PERIPH` with C91 2.2 µF, cathodes pins 2/5 and pin 1 grounded, INT to
  GPIO16 with R63 8.2 kΩ pull-up to `3V3_PERIPH`. Unobstructed optical aperture remains Phase 5.
- **Barometer:** U18 `BMP581` on `3V3_PERIPH` (0.1 µF + 1 µF), CSB=`3V3_PERIPH` (I2C), SDO
  strapped low via R96 0 Ω (`BMP_SDO`) for address **0x46**, INT to GPIO23 with R64 10 kΩ
  pull-up. Vent and no-copper/solder-mask-under-sensor rules remain Phase 5.
- **Buttons:** SW2 recovery (internal/accessible), SW3 volume-up, SW4 volume-down use
  `E-Switch TL3340AF160QG` with pins 1/3 common to GND and pin 2 to the signal; SW1 power/lock
  remains on POWER sheet. Right-edge physical placement is Phase 5.

### 11.3 USB_DATA sheet (`usb_data.kicad_sch`) — role, recovery, mux, charger sharing

U19 `TS3USB221ARSER` routes CM5 dedicated USB 2.0 pins 103/105 (common D−/D+ from `CM5_USB_DM/DP`)
to either the USB-C connector (`USB_DN/DP`, throw 1) or RAK19713 USB (`RAK_USB_DN/DP`, throw 2).
Truth table: S=low (USB_MUX_SEL=0, 100 kΩ pulldown default) selects throw 1 (USB-C); S=high
selects throw 2 (RAK). OE# is active-low; R70 10 kΩ pulls `USB_MUX_OE` high to disable the mux
unless Q15 pulls it low. Q15 AO3400A with gate on `CHG_DSEL` forms an inverter: when BQ25890
asserts DSEL low during its D+/D− BC1.2 detection, Q15 is off, R70 holds OE# high, and the mux
disconnects CM5/RAK from the connector so charger detection has exclusive use of `USB_DP/DN`; when
DSEL returns high (normal USB), Q15 turns on and the mux is enabled. This resolves the Phase 2
dead-battery/D+/D− sharing caveat at hardware level for normal sources (MaxCharge HVDCP keeps DSEL
low; it is unused in this USB-C PD design and AUTO_DPDM should be disabled by firmware once booted).

**Role/recovery:** Phase 6 §14 supersedes this historical paragraph: raw `USB_HOST_EN` is only a request; the
hardware source-attach lockout produces `HOST_GATE_DRV`, which drives the POWER-sheet host VBUS
switch/lockout and Q14 on the CM5 sheet to pull `USB_OTG_ID` low in gated host mode; deasserted, a
10 kΩ pull-up holds OTG_ID high (device). Host mode also requires software driver selection and
remains constrained by STUSB4500 sink-only CC/Rd hardware for sink mode, with U35 Rp role switch
for host mode; Phase 7 verification remains required (see §14). Recovery flashing uses CM5 pin 93 `nRPIBOOT` held low at power-up by SW2 (`BOOT_N`) and
USB-C data via mux throw 1; host mode is not a recovery substitute. CM5 CC1/CC2 pins 94/96 are
explicitly no-connect; STUSB4500 owns CC and PD. USB-C ESD (TPD4E05U06DQAR) and VBUS TVS
(SMBJ12A-13-F) remain on the POWER sheet at the connector; no duplicate ESD is placed here. Host
5 V VBUS sourcing/current limiting and back-to-back P-FET isolation remain in POWER (§10.3.1).
U19 is powered from `+3V3`; decoupling C98 0.1 µF.

### 11.4 STORAGE sheet (`storage.kicad_sch`) — M.2 NVMe and universal USB microSD

**M.2 Key M 2230 (J5 `ATTEND_123A-30M00`, H1 `123A-30L1`):** 3.3 V pins 2/4/12/14/16/18/70/72/74
on `3V3_PERIPH` with local 22 µF + 0.1 µF; GND pins 1/3/9/15/21/27/33/39/45/51/57/71/73/75 and MP
to GND; pin 1/75 ground and pin 69 PEDET/38 DEVSLP/40-44 SMBus/10 LED/56-58 MFG/68 SUSCLK and all
higher-lane pins no-connect. PCIe lane 0 matches the official CM5IO M.2 mapping: socket pin 41
PERp0 → `PCIE_RX_P` (CM5 pin 116/B16), 43 PERn0 → `PCIE_RX_N` (CM5 118/B18), 47 PETp0 →
`PCIE_TX_P` (CM5 122/B22), 49 PETn0 → `PCIE_TX_N` (CM5 124/B24), 52 CLKREQ# →
`PCIE_CLKREQ_N` (CM5 102/B2), 50 PERST# → `PCIE_RST_N` (CM5 109/B9), 54 PEWAKE# →
`PCIE_WAKE_N` (CM5 104/B4), 53 REFCLKn → `PCIE_CLK_N` (CM5 112/B12), 55 REFCLKp → `PCIE_CLK_P`
(CM5 110/B10). No external AC-coupling capacitors are added on the carrier: CM5 TX already
includes its coupling capacitors and M.2 NVMe cards include coupling capacitors on their transmit
pairs, matching the CM5IO reference and CM5 datasheet guidance. Single-lane usage with the
2 A-rated `3V3_PERIPH` rail is documented; `PCIE_PWR_EN` (CM5 pin 106) is intentionally NC and
power is gated by `3V3_PERIPH` (PWR_EN). eMMC boot + secondary NVMe and Lite NVMe boot mode 0x6
are firmware/Phase 7 items (STO-2).

**Universal microSD USB reader (U20 `USB2244I-AEZG-06-TR`, J6 `Hirose DM3AT-SF-PEJM5`):** USB
data pins 2/3 connect to CM5 USB3-1 DP/DM pins 163/165 (`SD_USB_DP/DM`) — direct SDIO is not used
(EXC-9); USB3-1 SuperSpeed pins are NC. Power: VDD33 pins 6/14/22 and VDDA33 pin 36 on
`3V3_PERIPH` with local 0.1 µF per pin + 1 µF; VDD18 pin 13 and VDD18PLL pin 34 each 1 µF; RESET_N
pin 18 10 kΩ pull-up + 0.1 µF; TEST pin 28 and SD_WP pin 30 grounded; SD_D0–D3 to microSD
DAT0–DAT3; SD_CLK/CMD to CLK/CMD; SD_D4–D7 and RXD/SDA, TXD/SCK, LED no-connect (internal default
configuration, no EEPROM). **Correction to §8.1 note:** USB2244 datasheet §7.2.4 states the
internal card-power FET default is **200 mA** (100 mA is also programmable), not 100 mA; CRD_PWR
pin 21 supplies microSD VDD pin 4 with 1 µF + 0.1 µF. The switch's card detect (DET_B pin 9) goes
to `SD_CD_N` (U20 pin 26, 10 kΩ pull-up to `3V3_PERIPH`); DET_A pin 10, VSS pin 6 and SH are
grounded. Y1 24 MHz `TSX-3225` with 30 pF load caps and 1 MΩ parallel resistor across XTAL1/XTAL2
(pins 33/32); RBIAS pin 35 12.0 kΩ 1% to GND. eMMC/Lite behavior is identical from the host view
(USB mass storage on both CM5 variants); card-detect is consumed by USB2244 (no CM5 GPIO required).

### 11.5 MODEM_5G sheet (`modem_5g.kicad_sch`) — SIM8260G-M2, SIM, audio/UART translation, power/control

**Socket J7 `ATTEND_123A-30B00` + H2 `123A-30L1`:** SIM8260G-M2 V1.11 interface envelope implemented
on pins common to V1.03/V2.01. VBAT pins 2/4/70/72/74 on `VBAT_MODEM` (POWER-sheet 844 µF bank +
local 1 µF + 0.1 µF); GND pins 3/5/11/27/33/39/45/51/57/71/73 + MP to GND. Control pins:
`FULL_CARD_POWER_OFF#` pin 6 ← `MODEM_FULL_CARD_POWER_OFF` (driven by U15 GPB1; internal pulldown
keeps module off until firmware drives high); `W_DISABLE1#` pin 8 ← `MODEM_W_DISABLE1_N` (U15 GPB2
with R84 100 kΩ pulldown default low/flight mode; firmware drives high to enable radio);
`RESET#` pin 67 ← Q16 AO3400A open-drain drain with internal module 1.8 V pull-up (no capacitor on
RESET#), gate `MODEM_RESET_CTRL` from U15 GPB3 with R79 100 kΩ pulldown so reset is released by
default; low pulse 280–600 ms required by firmware. `CONFIG_0/1/2` pins 21/69/75 tied to GND;
`CONFIG_3` pin 1 NC. `WoWWAN#` pin 23 (open-drain, 100 kΩ R78 pull-up to `MODEM_1V8`) is level
translated and routed to `MODEM_WOWWAN_N` (CM5 GPIO26). USB2 pins 7/9 (`MODEM_USB_DP/DM`) go to
CM5 USB3-0 DP/DM pins 134/136 with U25 `USBLC6-2SC6` ESD. USB3.1 SuperSpeed: modem TX pins 29/31
(`MODEM_SS_TX_M/P`) pass through 0.1 µF AC-coupling capacitors C114/C115 to CM5 USB3-0 RX pins
128/130 (`CM5_USB3_RX_N/P`); CM5 TX pins 140/142 (`CM5_USB3_TX_N/P`, already AC-coupled on CM5)
connect directly to modem RX pins 35/37; U24 `TPD4E05U06DQAR` protects all four SuperSpeed lines.
All unused PCIe pins 41/43/47/49/50/52/53/54/55, SIM2-only pins 40/42/44/46/48, I2C pins 38/68,
LED1# pin 10, TDD_SYNC_PPS pin 26, DPR pin 25, antenna-control pins 56/58/59/61/63 and other
unused pins are explicitly no-connect flagged. No carrier RF connector is added: the SIM8260G-M2
card's own RF connectors/antenna paths are used; RF keep-out/cable routing is Phase 5. Firmware
power sequence: apply VBAT (MODEM_PWR_EN), verify TPS55288 ~3.8 V, wait ≥100 ms, drive
FULL_CARD_POWER_OFF# high, wait ~13 s for USB; for orderly off drive FULL_CARD_POWER_OFF# low,
wait ≥12 s before turning off the VBAT load switch; RESET# only open-drain 1.8 V, ≥280 ms low.
Module is not hot-swap safe.

**SIM interface J8 `JAE SF72S006VBDR2500`:** SIM1_PWR pin 36 → `SIM_VCC` with C116 0.1 µF + C117
100 pF (close to 220 nF/33 pF reference); SIM1_DATA/CLK/RESET/DET through 22 Ω/22 Ω/22 Ω/100 Ω
series resistors R80–R83 to socket C7/C3/C2/DSW; U23 `TPD4E05U06DQAR` protects DATA/CLK/RST/DET;
socket CSW and SH to GND, C5 GND, C6 VPP/SWP no-connect. Detection: internal 100 kΩ module pull-up
on SIM1_DET, socket switch closes DSW–CSW to GND when card mated (SIM1_DET low = inserted).

**1.8 V audio/UART interface U21 `TXS0108EPWR`:** VCCA `MODEM_1V8` derived from module `VIO_1V8`
pin 65 through R76 2.2 Ω; 0.1 µF + 1 nF on `MODEM_1V8` (total ≤1 µF per SIMCom); U22
`USBLC6-2SC6` clamps the `MODEM_1V8` rail and the MCLK/CLK 1.8 V clock lines (I/O1/I/O2) as the
recommended ESD/TVS protection. VCCB `3V3_CODEC`; OE pin 10 RC-delayed by R77 100 kΩ to
`MODEM_1V8` and C122 0.1 µF to GND, so outputs stay high-Z until module VIO_1V8 is stable.
Channels: A1/B1 I2S_CLK, A2/B2 I2S_RX (modem input), A3/B3 I2S_TX, A4/B4 I2S_WS, A5/B5 I2S_MCLK,
A6/B6 WoWWAN#, A7/B7 UART_RX (CM5 TX → modem RX), A8/B8 UART_TX (modem TX → CM5 RX). Translated
nets: `MODEM_I2S_*_3V3`, `MODEM_WOWWAN_N`, `CM5_UART4_TX/RX` (CM5 GPIO12/13). `MODEM_I2S_MCLK` is
a module output (12.288 MHz default) selected as codec MCLK in modem-audio mode; CM5 GPCLK0 is
selected in CM5-audio mode.

### 11.6 MESHTASTIC sheet (`meshtastic.kicad_sch`) — RAK19713 mini-PCIe card

J9 `ATTEND_119A-40A00-R02` + H3 `119A-LATCH-40` (one latch; mini-PCIe mechanical arrangement per
accepted footprint) carries RAK19713. Power pins 2/24/39/41/52 on `3V3_PERIPH` with C124 22 µF +
C125 0.1 µF; GND pins 4/9/15/18/21/26/27/29/34/35/37/40/43/50 + MP to GND. Signal mapping:
pin 22 PERST#/RESET = `RAK_RESET_N` with R85 10 kΩ pull-up to `3V3_PERIPH` and U15 GPB7 control;
pin 31 UART2_RX = `RAK_UART_RX` (from CM5 UART3 TX GPIO8); pin 33 UART2_TX = `RAK_UART_TX` (to
CM5 UART3 RX GPIO9); pin 36 USB_D− = `RAK_USB_DN` and pin 38 USB_D+ = `RAK_USB_DP` to USB mux
throw 2. Optional IO/I2C pins 13/19/23/25/30/32 and all remaining unused pins are no-connect
flagged. Antenna paths are the RAK19713 card's onboard dual IPEX connectors; no carrier RF
connector is added; antenna routing/keep-out and card mechanical envelope remain Phase 5. Average
power allocation remains ~0.5 W (RAK4630 TX ~140 mA at 22 dBm), within the carrier budget; BOM
stock/lifecycle for RAK19713 remains EXC-2 and is rechecked at BOM.

### 11.7 DISPLAY sheet (`display.kicad_sch`) — official Touch Display 2 FFC and 3-position power

J10 `Hirose FH12-22S-0.5SH(55)` bottom-contact 22-pin FFC wiring matches the verified CM5IO J5
mapping: pins 1/4/7/10/13/16/19 and MP shield to GND; pairs DPHY0_D0_N/P = pins 2/3 → CM5 115/117
(B15/B17); D1_N/P = 5/6 → CM5 121/123 (B21/B23); C_N/P = 8/9 → CM5 127/129 (B27/B29); D2_N/P =
11/12 → CM5 133/135 (B33/B35); D3_N/P = 14/15 → CM5 139/141 (B39/B41); CAM_GPIO0/1 = 17/18 →
CM5 97/100; SCL0/SDA0 = 20/21 → CM5 80/82; pin 22 +3.3 V → `CM5_3V3` (CM5 pins 84/86), **not**
used for display 5 V. J11 `Harwin M20-8890345` 3-position 2.54 mm power header reproduces the
official three-position cable: pin 1 = `+5V_SYS` (official cable pin 2 red 5 V), pin 2 =
present-but-NC (covered middle position, no invented function), pin 3 = GND (official cable pin 6
black GND); C126 10 µF + C127 0.1 µF local on `+5V_SYS`, C128 0.1 µF on `CM5_3V3`. Bottom
contact orientation is fixed in the accepted footprint; mating height/cable housing remain Phase
5/7 DSP-5 checks. Touch/video continuity is Phase 7.

### 11.8 AUDIO sheet (`audio.kicad_sch`) — codec, muxed CM5/modem I2S, handset/speaker/headset

**Codec U26 `TLV320AIC3204IRHBT`:** I2C address fixed 0x18 (`SPI_SELECT` pin 12 = GND); SCL/SDA
pins 9/10 on `I2C_SCL/SDA`; IOVDD pin 6 and LDOIN/HPVDD pin 26 on `3V3_CODEC` (1 µF + 0.1 µF
each); AVDD pin 24 and DVDD pin 29 on `+1V8` (1 µF + 0.1 µF each); LDO_SELECT pin 30 = GND
(external 1.8 V); REF pin 18 = 10 µF C139 to GND; MICBIAS pin 19 has no direct capacitor (per
datasheet) and feeds the headset mic bias resistor; RESET# pin 31 = `CODEC_RESET_N` with R86
10 kΩ pull-up to `3V3_CODEC` and C140 0.1 µF; GPIO/MFP5 pin 32, MISO pin 11 and SCLK pin 8
no-connect; LOR pin 23 no-connect. Outputs: HPL/HPR pins 25/27 and LOL pin 22 route as below.

**Audio route muxes U28/U29/U30 `TS3USB221ARSER` on `3V3_CODEC`:** OE# grounded (always on), all
S pins driven by `AUDIO_ROUTE_SEL` (CM5 GPIO14, R87 100 kΩ pulldown default 0 = CM5):
- U28 (BCLK/WCLK): common D+/D− = `AUDIO_BCLK/WCLK` (codec pins 2/3); throw 1 = CM5
  `CM5_I2S0_SCLK/WS`; throw 2 = translated modem `MODEM_I2S_CLK_3V3/WS_3V3`.
- U29 (DIN/DOUT): common D+ = `AUDIO_DIN` (codec pin 4), throw 1 = `CM5_I2S0_SDO`, throw 2 =
  `MODEM_I2S_TX_3V3`; common D− = `AUDIO_DOUT` (codec pin 5), throw 1 = `CM5_I2S0_SDI`, throw 2 =
  `MODEM_I2S_RX_3V3`.
- U30 (MCLK): common D+ = `AUDIO_MCLK` (codec pin 1), throw 1 = `AUDIO_MCLK_CM5` (CM5 GPIO4
  GPCLK0), throw 2 = `MODEM_I2S_MCLK_3V3`; unused D− channel pins 2/4/7 no-connect.
CM5 mode selects throw 1 (CM5 is I2S master, codec slave); modem call mode selects throw 2
(modem is I2S master, codec slave, MCLK from modem pin 60). Each mux has 0.1 µF decoupling.
Final B05 modem call-audio behavior remains Phase 7 (AUD-3).

**Modes and transducer wiring:**
- **Handset (earpiece):** HPL → C148 47 µF → TRRS TIP (J12 pin 4); earpiece SPK1
  `PUI AR01232MS-SC12-WP-2-R` pin 1 (+) connects to J12 `TIP_SW` pin 5 (normally closed to TIP),
  pin 2 (−) to GND. When no plug is inserted, TIP_SW connects earpiece + to HPL through C148; when
  a headset is inserted, TIP_SW opens and the earpiece is disconnected. J12 pin 2 (RING2) = GND.
- **Headset (CTIA TRRS):** TIP = left (HPL via C148), RING1 = right (HPR via C149 47 µF), RING2 =
  GND, SLEEVE = mic. SLEEVE (J12 pin 1) is biased from codec MICBIAS pin 19 through R91 2.2 kΩ
  (`HEADSET_MIC`) and AC-coupled by C150 0.1 µF to codec IN3_L pin 20; IN3_R pin 21 is
  AC-grounded through C151 0.1 µF. **Jack detect:** J12 `RING1_SW` pin 6 (normally closed to
  RING1) is pulled down to GND by R90 1 MΩ and RING1 audio is pulled up to `3V3_CODEC` by R89
  100 kΩ. Unplugged (switch closed) gives ~3.0 V high on `JACK_DETECT` (CM5 GPIO17); plugged
  (switch open) gives 0 V low. Firmware polls the active-low `JACK_DETECT` (and can route/mute
  accordingly; AUD-1).
- **Speakerphone:** codec LOL pin 22 → C146 0.1 µF → U27 PAM8302 IN+ pin 3; IN− pin 4 → C147
  0.1 µF → GND. U27 `PAM8302AASCR` VDD pin 6 = `3V3_CODEC` with 1 µF + 10 µF decoupling (C144/
  C145); SD# pin 1 = `SPK_EN` (CM5 GPIO25) with R88 100 kΩ pulldown (amplifier off by default;
  high = enabled); VO+ pin 5 / VO− pin 8 drive SPK2 `CMS-150803-088S-X8` (pins 2/1).
- **Internal microphones:** U31/U32 `CMM-2718AB-38308-TR` biased from `+1V8` through 100 Ω
  (R92/R93) with 0.1 µF local decoupling (C152/C155); outputs AC-coupled by 0.1 µF (C153/C156)
  to codec IN1_L (pin 13) and IN2_L (pin 15); unused sides IN1_R/IN2_R AC-grounded through
  C154/C157 0.1 µF. Headset mic uses IN3_L/R; codec input PGA/gain settings are firmware items.

### 11.9 Required firmware/bring-up and Phase 4/5/7 carry-forward notes

1. **PWR_HOLD:** CM5 firmware/bootloader must drive GPIO5 (`PWR_HOLD`) high early after reset so
   the POWER-sheet latch holds after the power button is released; the user must hold the button
   until firmware asserts hold or use USB-attached boot. `PWR_BUTTON_N` on pin 92 provides
   short/long-press events.
2. **I/O expander:** U15 `MCP23017-E/SS` resets with all I/O high-Z. POWER-sheet defaults keep
   `MODEM_PWR_EN`, `MODEM_FULL_CARD_POWER_OFF`, `HAPTIC_EN`, `MODEM_RESET_CTRL` off; `CHG_CE_N`
   pulled low by R17 enables charging; `RAK_RESET_N` held high by R85; `MODEM_W_DISABLE1_N` held
   low by R84 (flight mode) until firmware configures GPB2 high. Firmware must configure Port A
   inputs and GPB outputs and clear/enable INTA.
3. **Modem sequencing:** as §11.5; TPS55288 I2C configuration before `MODEM_PWR_EN`; verify VBAT
   ~3.8 V; wait ≥100 ms after VBAT before FULL_CARD_POWER_OFF# high; wait ≥12 s after shutdown
   before removing VBAT; RESET# ≥280 ms low; no hot swap. W_DISABLE1# high enables radio; low is
   flight mode. `CONFIG_0/1/2` grounded selects WWAN USB3.1 interface.
4. **Modem audio / CM5 audio:** AUDIO_ROUTE_SEL=0 selects CM5 I2S0 master + CM5 GPCLK0 MCLK;
   AUDIO_ROUTE_SEL=1 selects modem I2S master + modem I2S_MCLK. Do not switch while active without
   muting/resetting codec. Final B05 VoLTE/audio validation remains Phase 7.
5. **USB (historical; Phase 6 §14 supersedes):** USB_MUX_SEL=0 selects USB-C (default), 1 selects
   RAK19713 USB. Raw `USB_HOST_EN` requests host mode; hardware-gated `HOST_GATE_DRV` asserts host
   VBUS, U3/U35/Q4 and pulls OTG_ID low via Q14. STUSB4500 sink mode remains, with U35 Rp role
   switch for host; Phase 7 verification remains required (see §14). Recovery: hold SW2 while applying
   power/USB. Charger `CHG_DSEL` hardware mux blanking is transparent; firmware should disable
   BQ25890 AUTO_DPDM once booted and use I2C IINLIM configuration per §10.
6. **Storage:** USB2244 CRD_PWR internal FET default 200 mA; microSD enumerates as USB mass
   storage on both CM5 variants. M.2 NVMe on PCIe x1; CM5 `PCIE_PWR_EN` NC, power gated by
   `3V3_PERIPH`. Lite NVMe boot mode 0x6 and eMMC-secondary behavior are firmware/Phase 7.
7. **Audio/button/sensor firmware:** codec I2C 0x18 init, input PGA/mic bias/MICBIAS mode, HPL/HPR
   and LOL routing, speaker amp `SPK_EN`, `JACK_DETECT` active-low, `HAPTIC_EN`/`HAPTIC_TRIG`,
   BNO086 0x4A, VCNL4040 0x60, BMP581 0x46, MCP23017 0x20; CM5_3V3 output budget check (display
   FFC 3.3 V load). Charge/PD/fuel-gauge/temperature status available via MCP23017 INTA
   (`MCP_INT`) and I2C; `FUEL_ALRT_N`/`TEMP_ALRT_N` no longer direct CM5 GPIOs.
8. **Mechanical/keep-out items for Phase 5:** MCP23017/sensor/haptic placement constraints
   (`rough-layout.md` §4.4), SIM/microSD left edge, buttons right edge, audio bottom strip, M.2/
   mini-PCIe card/latch/antenna keep-outs, CM5 antenna keep-out, display FFC cable/mating envelope,
   vibrator chassis pocket, barometer vent/no-copper-under-sensor, VCNL optical apertures; no PCB
   edits were made in Phase 3.
9. **Phase 4 cleanup:** minor text/field overlaps recorded by `check_schematic_overlaps`; consider
   replacing per-sheet `GND_S`/`+3V3_S`/`+1V8_S` local-label aliases with direct power symbols if
   a zero-warning ERC is desired (current 9 warnings are electrical-benign `multiple_net_names`
   only); add manufacturing MPN/Manufacturer fields to Phase 3 generic passives if not done during
   Phase 4 BOM enrichment; run full requirements-matrix trace.

### 11.10 Phase 3 verification evidence and G3 closure

Evidence saved in the project directory:
- `evidence/phase3/phase3-full-netlist.net` — root hierarchy netlist generated through Copperpour/kicad-cli from
  the saved project (333 components, 239 non-unconnected nets, 223 no-connect pins, 0 single-pin
  non-unconnected nets, 0 missing footprints).
- `evidence/phase3/phase3-full-erc.json` — root `schematics/piphone.kicad_sch` ERC: **0 errors, 9 benign multiple-net-name
  warnings** (described in §11.1).
- Root connectivity checks: `validate_component_connections` `valid: true`,
  `unconnected_count: 0`; `find_orphan_items` 0; `find_shorted_nets` 0;
  `find_single_pin_nets` 0; `annotate_schematic` dry-run on hierarchy: 0 unannotated/duplicates;
  `check_schematic_page_fit` 0 findings on all seven sheets; all seven sheets rendered and
  inspected.
- `symbol-pins.md` Rev 0.16 §9, `rough-layout.md` Rev 4.3, `roadmap.md` Rev 0.16 at-a-glance
  updated.

**G3 — Full schematic complete: SATISFIED 2026-12-22 at Rev 0.16.** Every child sheet is populated
and wired; all required nets have a complete path (0 single-pin non-unconnected nets, 0 shorts, 0
orphans, 0 ERC errors); all intentional no-connects are explicitly flagged (223 pins); and all
cross-sheet connections use matching global labels (no hierarchy sheet pins, root hierarchy
verified). Phase 4 (review/export/freeze) is the next gate; no PCB edits, ordering, fabrication,
or Phase 4 work was started.

---

## 12. Phase 4 schematic review, export, traceability, and freeze — Rev 0.17 (2026-12-22)

### 12.1 User clarifications incorporated (`requirements.md` Rev 1.4)

The user authorized two clarifications during Phase 4, now normative in `requirements.md` Rev 1.4
and synchronized in `changelog.md` Rev 0.17 and `roadmap.md` Rev 0.17:

- **Antenna connection point (MOD-5 / MSH-1):** the RF antenna connector(s) on the installed
  cellular modem card (SIM8260G-M2) and the RAK19713 Meshtastic card satisfy the carrier antenna
  connection point. No separate carrier RF connector is required. The carrier PCB must account for
  routing the antenna cable(s) from each card's antenna connector to the edge of the carrier PCB
  and provide the corresponding routing/exit clearance in Phase 5 layout.
- **No indicator lights; all status/sensor data to CM5 (new CM5-8):** the carrier shall include no
  indicator lights/LEDs. All indications are rendered on the PiPhone screen by CM5 software.
  All carrier status and sensor data must be routed to the CM5 so the PiPhone can process,
  display, and act on it, including battery voltage/SoC/low-battery alert, charger/PD attach/
  negotiation/fault/telemetry, board temperature, USB host fault, IMU, proximity/ALS, barometer,
  haptic control/status, modem/Meshtastic status/control/card detection, and audio/jack state.
  Schematic verification confirms all of these are routed via I2C, GPIO interrupts/status, USB,
  UART, or audio buses to CM5; CM5 LED/Ethernet-LED pins and USB2244 LED are intentionally NC and
  no LED part exists in the BOM. The detailed routing table is in `phase4-schematic-review.md` §5
  and `decisions.md` §11.2/§11.8.

No schematic conflict was found with either clarification; no layout was created (antenna cable
routing/exit clearance is a Phase 5 layout requirement recorded in `rough-layout.md` Rev 4.4).

### 12.2 Phase 4 schematic/BOM changes (versioned Rev 0.17)

All changes were made via Copperpour and independently read back:

1. **BOM/MPN completion:** populated exact selected MPN and Manufacturer fields on all 128 generic
   Phase 3 resistors/capacitors that lacked them, normalized Phase 3 `0.1uF` capacitor values to
   `100nF` (`GRM155R71C104KA88J`, Murata) to match POWER-sheet notation, and exported the complete
   reference-level BOM with `Reference,Value,Footprint,MPN,Manufacturer,DigiKey,Datasheet`.
   `check_bom_health` (9/9 sheet instances, 337 components) = **0 findings**; all 337 components
   have non-empty Reference, Value, Footprint, MPN and Manufacturer, and all footprint files
   resolve. Distributor order numbers/datasheets are not populated for every passive; SEL-4
   BOM-time stock/lifecycle/MPN rechecks remain required before ordering.
2. **Design-review decoupling/pull-up/bulk-cap fixes:**
   - `modem_5g.kicad_sch`: added **C158** 100 nF on U25 `USBLC6-2SC6` VBUS (`3V3_PERIPH` to GND),
     clearing the only audit error (U25 local decoupling).
   - `display.kicad_sch`: added **R97** 4.7 kΩ (`DISPLAY_I2C_SDA`→`CM5_3V3`) and **R98** 4.7 kΩ
     (`DISPLAY_I2C_SCL`→`CM5_3V3`) display-bus pull-ups, supplementing CM5 internal 1.8 kΩ
     pull-ups.
   - `audio.kicad_sch`: added **C159** 10 µF bulk on `+1V8` to GND, clearing the no-bulk-cap
     power-rail warning.
   - These four standard passives use existing accepted symbols/footprints/MPNs; project symbol
     library remains 66 symbols and no new custom footprint was introduced.
3. **Readability pass:** field autoplace applied via Copperpour on seven sheets reduced field/pin
   overlaps (CM5 73→28, modem 19→9, audio 24→15, etc.; see `evidence/phase4/phase4-readability.json`). Page-fit
   remains 0 findings on all eight sheets; remaining overlaps are benign dense-pin text and
   anchor power-symbol/wire cosmetic items reviewed in `phase4-schematic-review.md` §2.

### 12.3 Final verification evidence and warning dispositions

- **Netlist:** `evidence/phase4/phase4-netlist.net` from root hierarchy — **337 components** (337 unique refs),
  **239 non-unconnected nets**, **223 intentional no-connect pins**, **0 single-pin
  non-unconnected nets**, **0 missing MPN**, **0 unresolved/missing footprints**.
- **ERC:** `evidence/phase4/phase4-erc.json` — **0 errors, 9 warnings**, all `multiple_net_names` at intentional
  per-sheet `GND`/`GND_S`, `+3V3`/`+3V3_S`, `+1V8`/`+1V8_S` anchor ties. Every warning reviewed
  and dispositioned as benign (netlist resolves to `GND`, `+3V3`, `+1V8`); **no unresolved ERC
  errors**.
- **Design review:** `evidence/phase4/phase4-design-review.json` — **0 errors, 0 decoupling findings, 0 BOM health
  findings**; 5 heuristic connection warnings dispositioned (DISPLAY I2C pull-ups satisfied by
  R97/R98 + CM5 internal pull-ups; PCIe_nRST driven by CM5 per CM5IO; SIM_RST driven by modem per
  SIMCom Fig. 32; U26 I2C_SDA pulled up by R25/R55 elsewhere); 5 informational no-test-point notes
  accepted (not required by requirements; Phase 7 bench access via pads). Schematic-only review
  verdict is therefore "warnings reviewed, no unresolved errors".
- **Connectivity:** `validate_component_connections` valid/0 unconnected; `find_single_pin_nets` 0;
  `find_shorted_nets` 0; `find_orphan_items` 0; 0 page-fit findings on all sheets.
- **Requirements traceability:** complete matrix for requirements.md Rev 1.4 IDs and build
  specifications §§0–6 is in `phase4-schematic-review.md` §4; all IDs are mapped to schematic
  implementation/evidence or to explicitly deferred Phase 5 (layout/mechanical) / Phase 7
  (bench/operational) validation. No unresolved requirements conflict was found.
- **Freeze:** SHA-256 hashes of all schematic sheets, `schematics/piphone.kicad_sym`, `schematics/piphone.kicad_pro`,
  evidence files and requirements.md are recorded in `phase4-schematic-review.md` §7. Schematic is
  frozen at Rev 0.17; any subsequent change requires a new versioned record.

### 12.4 G4 status

**G4 technical conditions met:** no unresolved ERC errors; netlist/BOM correspond to saved
schematics; requirements traceable; schematic frozen and versioned. Phase 4 step 4 requires user
approval to begin PCB creation: **G4 approval / permission to start Phase 5 is pending the user's
response at Rev 0.17.** No PCB edits, ordering, fabrication, or Phase 5 work was started.

---

## 13. Phase 5 carrier PCB layout, mechanical, routing, and DRC — Rev 0.18 (2026-12-22)

### 13.1 Scope and source files

Phase 5 implemented the complete carrier PCB in `piphone.kicad_pcb` from the frozen Rev 0.17
schematic hierarchy (337 electrical components). The board is 118 × 189 mm, 1.6 mm, four copper
layers (F.Cu/In1.Cu/In2.Cu/B.Cu) with 0.035 mm copper, prepreg 0.2 mm / core 1.04 mm / prepreg
0.2 mm FR4 (εr 4.5, tanδ 0.02). Edge.Cuts is one closed polygon with the single continuous
right-open battery cutout x 18..118, y 102..171 (100 × 69 mm). Five MNT-1 NPTH φ3.2 mm mounting
holes are H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184), and H8 (108,94) above the cutout. All
KiCad edits were made through Copperpour MCP; final mechanical details are in
`phase5-mechanical-audit.md` and `rough-layout.md` Rev 5.0.

### 13.2 Versioned Phase 5 schematic/library deltas

Electrical connectivity and requirements Rev 1.4 did not change. The following layout-driven,
explicitly versioned deltas were required and recorded in `symbol-pins.md` §10:

1. **Closed-outline `fp_poly` compatibility (U5/U19/U28/U29/U30):** KiCad 10.0.9 debug builds
   asserted on standard WSON-6 and Texas UQFN-10 footprints whose pin-1 polygon repeated the first
   point at the end. Project-local clean copies
   (`piphone:WSON-6_1.5x1.5mm_P0.5mm_clean`, `piphone:Texas_UQFN-10_1.5x2mm_P0.5mm_clean`) preserve
   identical pads/graphics/courtyard/3D model with a valid three-unique-vertex closed polygon.
2. **Specctra compatibility (J6 microSD, U31/U32 MEMS mics):** J6 uses a project-local copy
   identical except embedded footprint keepout zones removed and recreated as board rule areas
   `MICROSD_KEEPOUT_1..5`. U31/U32 use a project-local MEMS mic copy retaining pads 1–3 and the
   φ0.50 acoustic port, with the custom segmented GND pad 4 arc-ring replaced by four standard
   SMD rect pads numbered 4 on the same r=0.575 mm ring.
3. **Mechanical latch H9:** the selected `119A-LATCH-40` dual-latch arrangement requires two
   pieces; H9 was added on `meshtastic.kicad_sch` with the existing 0-pin symbol/footprint and
   inherited fields (schematic now 338 components = 337 electrical + 1 mechanical; board has 343
   footprints including 5 board-only MNT holes).
4. **J1 USB-C:** the exact accepted standard footprint
   `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` with oval-drill
   shield slots is in the final board and was read back after restoration through Copperpour;
   a temporary round-drill copy was used only during DSN/SES routing. Final schematic symbol
   caches for J1/J6/U31/U32 were refreshed from the project library and ERC reports no
   `lib_symbol_mismatch` finding.

### 13.3 Placement, zoning, battery, and height decisions

- **Battery:** selected BatterySpace `PL896474H-WR-V1` 78 × 65 × 9.5 mm body envelope at
  x 38..116, y 104..169 inside the 100 × 69 mm cutout; 20 mm left corridor (x 18..38) carries the
  mating XT30U-F plug, cable bend, and strain relief; 2 mm right/top/bottom clearances; pack
  thickness 9.5 mm ≤ 10 mm separate check. AMASS `XT30PW-M20.G.Y` J2 at (29,95.5) rot180 on the
  top side at the cutout top edge facing the cell; body x 22.025..35.975, y 88.5..101.8; own
  height 8.15 mm, 9.75 mm direct stack, EXC-5 plug corridor included in cutout clearance.
- **Zoning:** bottom strip USB-C J1 (59,185.3), TRRS J12 (22,180.5), speaker SPK2 (85,180.3),
  mics U31/U32, vibrator M1 (42,180), U20/Y1 and USB-PD/charger input cluster; left rail SIM J8
  (10,113) and microSD J6 (8.9,153) rot270; power band J2 + L1–L4/U4/U8/U9/U13; card area all
  above cutout with CM5 body x 4..59/y 10..50 (J3 (29,13)/J4 (29,47) rot0), modem J7 (77,70)/H2
  (77,19), SSD J5 (105,48)/H1 (105,19), RAK J9 (55,69.5)/H3 (8.9,59.45)/H9 (8.9,83.65); right
  edge buttons SW3/SW4/SW1/SW2 at x=115.9, y=60/71/82/93; top edge J10 (26,4.4), J11 (41,2.1),
  U17 (49.2,3.0), U18 (52.8,3.0), U16 (59.5,6.0), SPK1 (100.5,3.3).
- **Heights / shadows:** under-module limits ≤2.5 mm (CM5), ≤2.5 mm (modem/SSD), ≤3.2 mm (RAK)
  enforced in placement; governing installed stack RAK19713 **9.80 mm** (0.20 mm margin), CM5
  **9.04 mm**, XT30 **9.75 mm**, M.2/PCIe latches 7.30/8.60 mm, all passives/connectors below
  these. Complete installed-stack evidence is in `phase5-mechanical-audit.md`.
- **Antenna/keeps:** all-copper-layer rule areas `MODEM_ANT_CABLE_EXIT` x 62..92/y 0..14.5 and
  `RAK_ANT_CABLE_EXIT` x 0..8/y 62..77 route cables from card connectors to top/left PCB edges;
  `BMP581_UNDER_SENSOR` prevents copper under U18; CM5 left-end wireless-antenna ground cutout
  plus component-free left end x 0..18/y 10..50; no carrier RF connectors and no carrier LEDs.

### 13.4 Design rules and power/high-speed implementation

Board minima (final readback): clearance 0.09 mm, trace 0.09 mm, via 0.45 mm/drill 0.20 mm,
annular 0.10 mm, hole clearance 0.07 mm (footprint-internal NPTH/pad minima), hole-to-hole
0.25 mm, copper-to-edge 0.20 mm; justified by verified JLCPCB 4-layer 1 oz capability
(0.09/0.09 mm trace/space, 0.2 mm drill/0.45 mm via, ≥0.20 mm copper-to-edge; source links in
`phase5-layout-review.md` §2 and confirm at order placement). Netclasses (final readback):
Default 0.15/0.09; Ground 0.50/0.12; Diff_USB90 0.20/0.09; Diff_PCIe85 0.23/0.09;
Diff_DSI100 0.15/0.09; Power_3A 1.00/0.13; Power_3V3 0.60/0.12; Power_5A 1.20/0.13 (via
diameter/drill as listed in `phase5-layout-review.md` §2.1). High-current battery, protection
return, USB-C VBUS, +5V_SYS, VSYS, modem and switching rails were reinforced with widened
parallel routes (1.0–2.0 mm; 2.7 mm combined battery return/PROT_MID; 3.2 mm +5V_SYS) and
same-net copper pours (91.5 mm² on CHG_PMID, 15.1 mm² BAT_PACK_P corridors), plus GND/thermal
vias; first-order IPC-2221/resistance calculations and dispositions are in
`phase5-layout-review.md` §5. Final DRC is 0 errors / 0 unconnected with non-electrical
silkscreen/stub warnings dispositioned in §6; Gerber/drill/BOM/netlist/placement/2D/STEP/3D
review exports are recorded in §7. Controlled-impedance targets and fabricator field-solver
confirmation plus residual thermal/ripple bench checks are tracked for Phase 6/7.

### 13.5 G5 status

**G5 — layout/mechanical/DRC approval:** final routing/zone/DRC evidence, warning dispositions,
IPC-2221 first-order calculations, and export verification are recorded in
`phase5-layout-review.md` and `phase5-mechanical-audit.md`; **G5 SATISFIED at Rev 0.18
(2026-12-22)**. No ordering, fabrication, Phase 6 independent audit, or Phase 7 hardware testing
was started; residual Phase 6/7 items are explicitly listed in `phase5-layout-review.md` §6–§8.

## 14. Phase 6 manufacturing hardening, antenna notches, test points, USB-C role switch, and antennas — Rev 0.20 (2026-12-23 post-audit/second/third re-audit corrections; 2026-12-24 user antenna/switch/render/scope corrections)

Phase 6 added manufacturing hardening and bring-up provisions without changing the electrical
requirements baseline except the user-approved DIM-4 exception for two antenna cable-relief edge
notches (`requirements.md` Rev 1.5). After the initial independent audit returned REJECTED with
critical C1–C4 and major M1–M10 findings, the design owner applied the design/file corrections
below through Copperpour and regenerated the checks/package. A second fresh independent read-only
re-audit of that corrected package also returned REJECTED; its residual C3/M2/SEL-2/DIM/MOD-5
findings were then corrected as recorded below. Subsequent audits/corrections led to the
2026-12-23 snapshot (superseded); on 2026-12-24 the user directed antenna/switch/render/scope
corrections and the current saved board SHA-256 is
`69378b487b6cfe0deeeb993fa6f1f8f5ca701cc3e6a2d552f02dc944c04a29de`. A fresh independent re-audit is required before G6 acceptance; external sourcing, fabricator impedance, M6 skew and Phase 7 evidence remain unavailable.

**2026-12-24 user direction (antenna placement, switch orientation, renders, case scope):**
- **Antennas may lie over the battery cutout area.** The prior "no antenna over battery cutout /
  battery body" restriction was not intended and is removed. Mandatory placement constraint: all
  antenna bodies must avoid the **five MNT-1 mounting screw holes H4–H8**; achieved with ≥5.0 mm
  centre-to-body clearance (min 6.0 mm at H8/ANT2). Current layout (case recess, board-mm):
  ANT0 vertical x38..58,y87..177 top feed (48,87); ANT1 x60..80,y87..177 top feed (70,87);
  ANT2 x82..102,y87..177 top feed (92,87); ANT3 AANI-FB-0179-4 horizontal x0..119,y21..40 right
  feed assumed (118.5,30.5); LoRa horizontal x0..110,y59.9..80.9 left feed (0,70.4) aligned at
  left R3 notch. All within 120 × 189.5 display footprint; ANT0–ANT2 and LoRa overlap the battery
  cutout/battery body projection (permitted); residual LoRa overlap with two J7 NPTH socket
  locating-peg holes documented (case recess ≥1.2 mm/insulation; physical fit Phase 7); all
  J1/J2/J12 through-hole connector bodies clear. Worst cellular cable route now ~115.1 mm with
  ≥34.9 mm margin (ANT0); ANT3 ~75.6 mm; LoRa ~11 mm with ~239 mm excess. The earlier 2026-12-23
  horizontal-row layout (x28..118 rows, ANT3 y84.5..103.5, LoRa y0..21, no-battery-overlap) is
  superseded.
- **Switch orientation correction:** E-Switch `TL3340AF160QG` is a right-angle side-actuated
  switch; SW1–SW4 had been left at rotation 90° with actuators facing -X/inward (and renders
  showed top-facing buttons). Rotated through Copperpour to **-90° (270°)** at x=115.9,
  y=60/71/82/93 so the side actuators/plungers face **+X/right board edge** (front face
  x≈117.7, 0.3 mm inside edge x=118) for the separate case side buttons. Signal pad 2 at
  x=116.8; four F.Cu signal stubs extended; GND zones refilled; DRC 0 errors/0 unconnected/418
  warnings. Renders updated to show sideways switches.
- **Renders corrected:** `installed-back.png` now shows four cellular antenna cables routed from
  the front side through the top R3 notch to the antenna feeds; `antennas-flat-beside-board.png`
  now shows each cable originating at the actual modem ANT0–ANT3 MHF4 connector / RAK19713 LoRa
  U.FL connector on the assembled carrier before passing through the notch to the antenna, not
  originating at the notch. All five production/installed/antenna renders regenerated.
- **Case scope separated:** the **PiPhone case design and fabrication plan is a separate function
  and separate project** from this carrier PCB project. This package records only antenna/cable/
  keepout interface coordinates and requirements for handoff; it does not design or fabricate
  the case. Case recess ≥1.2 mm depth, ≥0.1 mm film/air gap, non-conductive RF-transparent case
  surface and side-button interface remain requirements of that separate project; DIM-6/case
  physical checks remain Phase 7/external.

- **Outline notches (DIM-4 Rev 1.5 exception):** top-edge R3 semicircular notch centered
  (77.0, 0.0), 6.0 mm mouth x 74.0..80.0, 3.0 mm deep; left-edge R3 semicircular notch centered
  (0.0, 69.5), 6.0 mm mouth y 66.5..72.5, 3.0 mm deep. Both are inside the existing
  `MODEM_ANT_CABLE_EXIT` and `RAK_ANT_CABLE_EXIT` all-copper keep-out corridors, with zero
  tracks/vias/pads in the notch regions; outline remains 118 × 189 mm.
- **Bring-up test points (56):** 56 top-side exposed SMD pads (TP1–TP56; TestPoint_Pad_D1.5mm/
  D1.0mm) added as schematic symbols on the relevant sheets and PCB footprints, connected to the
  required battery/PD rails, CM5 operation signals, device status/output/control nets, and the
  isolated CM5 CC1/CC2 diagnostics TP55/TP56. Test-point symbols/footprints are excluded from BOM
  and placement files as bare PCB pads and have no paste apertures. All 56 pads are assigned to
  target nets and connected (final DRC 0 errors/0 unconnected). See `docs/testpoint-map.md`,
  `exports/phase6/assembly/piphone-testpoint-map.*` and `evidence/phase6/phase6-fit-audit.json`.
- **USB-C host-mode CC role switch (C3; user selected “Implement hardware CC role switch”):**
  Added **U35 `ADG1436YRUZ`** dual SPDT analog switch (TSSOP-16, powered from `USB_VBUS`, local
  C160 100 nF decouple), **R99/R100 22 kΩ 1%** Rp pull-ups to `USB_VBUS` (YAGEO
  `AC0402FR-0722KL`, DigiKey `YAG3458CT-ND`; C160 Murata `GRM155R71C104KA88J`, `490-6328-1-ND`).
  Accurate topology: U35 D1/D2 are the connector `USB_CC1/2` bus, S1A/S2A connect R99/R100 Rp to
  `USB_VBUS` (host DFP 1.5 A advertisement), and S1B/S2B are intentionally **no-connect**. The
  STUSB4500 **U2** `CC1/CC2` + dead-battery `CC1DB/CC2DB` remain directly on the connector CC bus
  for sink/dead-battery/PD; STUSB4500 datasheet DS12499 Rev 8 §2.2.1 states CC1/CC2 are Hi-Z
  during active-high reset (dead-battery CC1DB/CC2DB path during reset requires Phase 7 bench verification). CM5 CC1/CC2 pins 94/96 are isolated from the USB-C CC bus and brought
  to **TP55/TP56** (`/CM5/{slash}CM5{slash}CC1` and `...CC2`) for diagnostics.
  **Second-audit hardware-interlock correction:** raw `USB_HOST_EN` from CM5 (TP30/J3.44/R12/R51
  pin 1) is only a request. Q12/Q13 form the source-attach lockout from `PD_ATTACH_N`; when a source is
  attached (`PD_ATTACH_N` low), Q12/Q13 pull **`HOST_GATE_DRV`** low. `HOST_GATE_DRV` drives Q4
  gate (host back-to-back P-FETs), U3 EN, U35 IN1/IN2, **Q14 gate (`USB_OTG_ID` inverter)** and U2
  `RESET` together; R51 was changed from 10 kΩ to **1 kΩ** (`RC0402FR-071KL`) to give ≈2.97 V high
  against R5 10 kΩ + R52 100 kΩ pulldowns. HOST_GATE_DRV is now a global schematic net matched
  board-wide (10 pads, 59 segments, 8 vias; raw `USB_HOST_EN` remains only J3 pin44/R12/R51.1/
  TP30). ADG1436 Rev B truth table: INx=0 → SxA off/SxB on, INx=1 → SxA on/SxB off; with
  S1A/S2A=Rp and S1B/S2B=NC, HOST_GATE_DRV=1 selects Rp. STUSB4500 DS12499 Rev 8 §2.2.1 states
  “CC1 and CC2 are HiZ during reset”; CC1DB/CC2DB path during reset requires Phase 7 bench check.
  **Limitation:** hardware lockout detects a source attached before host mode; it cannot detect a
  source plugged in after host mode is active because U2 CC is HiZ and only Rp is presented.
  Firmware must deassert `USB_HOST_EN` and return to sink before connecting a charger/source; a
  compliant source seeing Rp should not assert VBUS, but backfeed/contention with an always-on
  legacy 5 V source requires Phase 7 bench verification. The former PD_RESET/USB_HOST_EN bridge
  was replaced by this gated routing (F.Cu/B.Cu/In1.Cu/In2.Cu, DRC 0 errors/0 unconnected). Host/device
  role, CC Hi-Z, power-up sequencing and backfeed protection still require Phase 7 bench
  verification; no hardware pass is claimed.
- **STUSB4500 NVM provisioning gate (C4):** `exports/phase6/assembly/stusb4500-nvm-provisioning.md`
  defines the mandatory controlled 5 V-only fixture, target PDO1 5 V/3 A + PDO2 9 V/3 A + PDO3
  unused/disabled, NVM write/readback, traveler label/gate, and failure handling so no board is
  ever connected to a >5 V-capable PD source before provisioning. This is a manufacturing
  procedure/requirement (no physical board verified yet; no fabrication ordered).
- **BMP581 under-sensor correction (M2):** removed the under-body GND via (52.864,2.221) and all
  interior 3V3/SCL routing under U18; signals fan out radially; changed the U18 footprint
  `piphone:Bosch_LGA-10_2x2_BMP581_exact` F.Mask opening to a **1.16 × 1.16 mm central square
  (local ±0.58 mm, 20 µm clearance to U18 pad inner edges)**; board updated from library. The
  rest of the package body remains solder-masked. **Second-audit correction:** enlarged the
  all-copper-layer `BMP581_UNDER_SENSOR_POUR` rule area to the full body envelope x51.78..53.82,
  y1.98..4.02 and refilled zones; filled-polygon readback shows zero copper pour inside the
  2.0 × 2.0 mm body on all four copper layers—only pad landings and radial fan-out tracks remain.
  Two GND stitching vias at (31.867,68.808) and (30.669,73.196) restore F.Cu GND islands separated
  by the new host-gating route; enclosure vent path remains Phase 7.
- **M1 haptics correction (M1):** removed F.Paste from the three spring-contact pads in
  `piphone:Vybronics_VC1027B200N_contacts`, updated board footprint; ENIG finish configured in
  stackup and Gerber job file; M1 excluded from automatic position file (manual/chassis-pocket
  install; still in BOM as supplied part); `exports/phase6/assembly/m1-retainer-specification.md`
  specifies the non-conductive case pocket/retainer (10.4 mm ID, 0.50 ±0.15 mm spring compression,
  ≥0.5 N preload, non-magnetic/no solder). Arithmetic reconciled: uncompressed contact reference
  3.4 ±0.15 mm above PCB → 1.6 + 3.4 = 5.00 mm nominal carrier stack; compression 0.50 ±0.15 mm →
  nominal installed motor/contact height 2.90 mm above PCB / 4.50 mm from PCB bottom (independent
  worst-case 3.20 mm above PCB / 4.80 mm from PCB bottom). Case pocket bridge is case-side hardware
  above the motor (not part of carrier PCB stack; must be included in DIM-6 case envelope); if a
  PCB-bonded film retainer is used its ≤0.15 mm thickness plus tolerance gives **5.30 mm worst-case
  envelope** (adopted; earlier 5.15 mm target superseded), still far below 10.00 mm DIM-2. The
  carrier PCB has no BOM-owned retainer; user acceptance of the external case-retainer interface
  is not recorded, so HAP-1 physical retention remains partial/open Phase 7.
- **Antenna selection and case-recess layout (C2/M9):** superseded the initial Taoglas
  FXP14.24.0100B (low-band efficiency 36.9%/2300–2690 MHz 29.5%, avg gain below SIMCom V1.11
  Table 59, 0.2 mm mechanical table vs 0.1 mm feature inconsistency, 100 mm cable insufficient for
  revised layout) and Molex 211140-0100 (standard 2.5 mm 1.13 mm-cable U.FL plug → 10.30 mm stack
  >10.00 mm). Selected:
  - **3× TE Connectivity Linx `L000848-09`** HDP 5G/LTE FPC (ANT0–ANT2), 90 × 20 × 0.15 mm,
    MHF4L plug, 150 mm Ø1.13 mm cable, 617–5000 MHz; efficiency 50.0–74.1%, avg gain -3.0 to
    -1.31 dBi, VSWR max 1.9–2.9 (DigiKey active listing; Mouser observed 1,998 in stock).
  - **1× Abracon `AANI-FB-0179-4`** 5G/4G + GNSS combo FPC (ANT3 shared cellular/GNSS),
    119 × 19 × 0.2 mm, MHF4/IPEX-4 plug, 150 mm Ø1.13 mm cable; cellular
    698–960/1710–2690/3300–5925 MHz, GNSS L1/G1 1565–1612 MHz; VSWR max 3.2/1.5/2.5/2.5/3.3; peak
    gain 2.6/0.9/4.6/5.7/3.7 dBi; max efficiency 73/30/70/71/56%; average 56/28.5/60/56/41%;
    50Ω/5 W. Abracon listing showed in-stock-soon; public distributor stock not established;
    selected under EXC-11 with mandatory order-time stock/plug confirmation.
  - **1× Siretta `ECHO36B/0.25M/IPEX/S/S/26`** FPC, 110 × 21 × 0.2 mm, Ø0.81 mm 250 mm cable,
    U.FL/MHF1 low-profile 2.0 mm-max class plug required, 863–870/902–928 MHz, average efficiency
    75.51%/68.45%, max VSWR 1.72/2.12, peak gain up to 7.03/7.19 dBi (Siretta direct/authorized
    source under EXC-11 rationale; public stock unavailable; incoming inspection must verify
    low-profile plug).
  **Direct user direction (2026-12-23, placement updated 2026-12-24):** antenna thickness is a
  negative datum below the carrier PCB bottom face and does not impact the 10.00 mm carrier
  stack; antennas are mounted in the **non-conductive case recess beneath the PCB**; the PCB must
  account for a thin **0.1 mm film material or air gap** insulating antennas from the PCB; the
  PCB is **not** altered for antenna thickness. Current 2026-12-24 layout within 120 × 189.5 mm
  display footprint: ANT0 x38..58,y87..177 top feed (48,87); ANT1 x60..80,y87..177 top feed
  (70,87); ANT2 x82..102,y87..177 top feed (92,87); ANT3 AANI-FB-0179-4 x0..119,y21..40 right
  feed assumed (118.5,30.5); LoRa Echo 36B x0..110,y59.9..80.9 left feed (0,70.4); antennas may
  lie over battery cutout/battery body (permitted), all five MNT-1 holes clear (min 6.0 mm at
  H8/ANT2), residual LoRa overlap with J7 locating-peg holes documented. Case recess depth
  ≥1.2 mm over bottom-side leads/locating pegs/screws. Cable reach: worst cellular route (ANT0)
  ~115.1 mm, ≥34.9 mm margin; ANT3 ~75.6 mm; LoRa ~11 mm with ~239 mm excess; bend radius
  ≥9 mm; bundle/notch clearance Phase 7. **GNSS mapping:** SIMCom V1.11 Table
  55/56 maps SIM8260G-M2 V1.03/V2.01 GNSS L1 (1565–1610 MHz) onto shared ANT3 (no separate GNSS
  connector); ANT3 now uses GNSS-capable AANI-FB-0179-4 covering 1565–1612 MHz. Installed GNSS/RF
  performance and Abracon stock/plug confirmation remain unavailable/Phase 7.
  Height derivation: RAK19713 4.2 mm =1.2 card PCB +3.0 RAK4630 (1.0 PCB+2.0 shield); low-profile
  2.0 mm U.FL plug on module PCB top gives 1.2+1.0+2.0=4.2 mm = card top, preserving 9.80 mm
  governing stack; standard 2.5 mm plug would be 10.30 mm and is prohibited. Modem MHF4L plug
  1.7 mm max → 8.60 mm stack. No installed RF/VSWR/efficiency/plug-height verification is
  claimed; Phase 7 RF and incoming plug-height confirmation remain unavailable/open.
- **Mechanical fit:** device envelopes CM5/modem/SSD/RAK/battery/XT30 all inside board/cutout with
  zero overlaps; under-device check by actual footprint courtyard-bbox overlap passes (CM5 70
  footprints max 2.00 ≤2.50; modem 45, 1.45 ≤2.50; SSD 1, 0.00 ≤2.50; RAK 59, 2.80 ≤3.20);
  governing installed stack RAK19713 9.80 mm including low-profile U.FL plug; XT30 9.75 including factory XT30U-F mating plug envelope (12.4 × 10.2 × 5.6 mm high, mated pair length 20.1 ±0.5 mm, within J2 8.15 mm vertical envelope/left cutout corridor; physical fit Phase 7 unavailable); CM5
  9.04; modem 8.60 including MHF4L plug; display headers 3.60/4.10 with conservative housing
  bounds (DSP-5 exact unavailable); M1 worst-case 5.30 (nominal 4.50); battery 9.50 separate; display 14.92 separate case
  check (DIM-6 unavailable); antennas in negative case recess. Evidence:
  `docs/phase6-mechanical-fit-audit.md`, `evidence/phase6/phase6-fit-audit.json`.
- **Manufacturing package / manufacturing hardening (M5):** added F.Paste/B.Paste Gerbers
  (B.Paste empty; no paste M1/TP), ENIG finish and impedance-controlled metadata in Gerber job,
  `assembly/fabrication-notes.md` + `piphone-fabrication-drawing.pdf/.png`, `assembly-notes.md`,
  `stusb4500-nvm-provisioning.md`, `power-firmware-requirements.md`,
  `m1-retainer-specification.md`, `antenna-and-case-installation.md`. BOM now **93 grouped rows**
  (all have MPN/Manufacturer/Footprint/Datasheet/Quantity; 92/93 DigiKey, only J2 LCSC under
  EXC-11; new U35/R99/R100/C160 included); POS **341 fitted rows** (M1 manual excluded); test map
  **56 TPs**; R51 in 1 kΩ BOM group; saved board **403 footprints, 470 named nets, 5,840 track
  segments, 942 vias, 21 zones**, title-block revision 0.20 on board/all schematic sheets; DRC
  0 errors/0 unconnected/418 warnings (413 board +5 board-only parity); ERC 0 errors/9 benign;
  34/56 inclusive card-shadow TP count (25 strictly interior). Rewrote `docs/phase6-manufacturing-review.md`, mechanical/sourcing/README/
  roadmap/changelog; expanded SOURCE/MANIFEST hash scope.
- **High-speed/controlled impedance (M6) remaining limitation:** saved board declares
  impedance-controlled stackup/ENIG; target impedances (USB/SS 90 Ω, PCIe 85 Ω, DSI 100 Ω) in
  fabrication notes, but fabricator field-solver confirmation is not in package and measured
  saved-board skews remain (`PCIE_CLK_N/P` 89.58/75.80 mm; `CM5_USB3_RX_N/P` 34.12/41.25 mm;
  `CM5_USB3_TX_N/P` 62.41/64.53 mm; branch-containing USB/SD totals; DSI D0 41.51/44.77 mm).
  No signal-integrity compliance pass is claimed; pre-production/Phase 7 action. The second audit
kept M6 open; routing was not reworked in this correction pass.
- **Unavailable evidence:** full 93-row live stock/price/lifecycle check (SEL-4); battery pack
  safety/certification evidence; SIM8260G-M2 exact hardware revision/B05 written audio
  confirmation and call-audio test; RAK exact stock/revision/connector confirmation; Siretta
  public stock/low-profile plug written confirmation; Abracon AANI-FB-0179-4 stock/plug confirmation;
  installed GNSS/RF performance;
  fabricator field-solver/controlled-impedance
  confirmation; PLT-4 through-hole lead trim measurement; DSP-5 supplied-cable fit/mated height;
  DIM-6 case/display envelope; all Phase 7 hardware tests (boot/display/call/cellular data/LoRa,
  power/thermal/PD/host-mode, RF, mechanical mating, sensors/audio/haptics). SEL-2 acceptance records for U35/M1/U18 are in `docs/symbol-pins.md` §11 (including ADG1436
  truth table/polarity and STUSB4500 reset quote); HAP-1 case retainer acceptance remains
  external/Phase 7; M6 skew/impedance remains open; title-block revision 0.20 set on all sheets/board
  and Gerber job; minor D101→D1, stale NVM/firmware net refs, ODB++ populate note/H3-H9 note and
  rough-layout pointer corrected. No parts ordered, no fabrication performed; G6 not
  claimed complete pending fresh independent re-audit and user release approval.
