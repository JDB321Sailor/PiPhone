# PiPhone Phase 6 sourcing and final stock/MPN check record

**Date of checks:** 2026-12-23 (post-audit corrections) · **Status:** Release-candidate sourcing
record for G6. No parts were ordered and no fabrication was submitted. This record documents the
approved-source recheck at the Phase 6 freeze; final order-time stock/MPN/package verification
remains mandatory under `requirements.md` SEL-4 and user approval before any purchase/fabrication.
Missing/unavailable evidence is explicitly marked unavailable and is not a pass.

**Scope boundary:** PiPhone case design and fabrication are a separate function/project; this
sourcing record covers the carrier PCB and its off-board installed antenna selections only.

## 1. Alternate-source and approved-deviation items (EXC-1, EXC-2, EXC-3, EXC-11)

| Item / approved source | Exact part / order code checked | Observed state on 2026-12-23 | Disposition |
|---|---|---|---|
| **Cellular modem — Techship (EXC-1)** | SIMCom **SIM8260G-M2**, Techship Art. **11865**, variant **003**, order code **`S2-10D2D-Z32KD`**, firmware **`22131B05X62M44A-M2`** (B05), global, M.2 3052 Key B, IPEX MHF-4 | Techship product page (checked 2026-12-23): variant **003 In stock**, MOQ ≥1, **$220.30**, exact firmware listed; variants 001 (`Z31LY`) and 002 (`Z3291`) were out of stock. DigiKey `3781-SIM8260G-M2-ND` historically showed 0 US stock (alternative exception remains required); recheck at BOM/order. | **EXC-1 revalidated in stock at Techship**; exact hardware revision (V1.03/V2.01)/B05 marking and written manufacturer/supplier B05 VoLTE/I2S/PCM audio confirmation remain **unavailable** at this time and are required at receipt/Phase 7. |
| **Meshtastic/LoRa card — RAK direct source (EXC-2)** | RAKwireless **RAK19713** Mini PCIe Module for LoRa (PID/SKU **516036**), RAK4630 nRF52840 + SX1262, dual IPEX connectors; RAK documentation identifies RAK4630 MHF variants as **MHF-1 (U.FL-class)** | RAKwireless store product page (checked 2026-12-23) lists RAK19713 PID 516036 with Add to Cart and single hardware SKU; authorized distributor Rokland lists **$30.97**, pickup ready; RAK store does not display a public warehouse count in the fetched page. RAK4630 accessory documentation confirms MHF1/U.FL antenna compatibility. | **EXC-2 revalidated active/orderable**; exact stock count unavailable from public page — recheck at order/BOM; recheck antenna connector population/type/revision at receipt. |
| **Battery pack — BatterySpace (EXC-3)** | BatterySpace / AA Portable Power Corp **PL896474H-WR-V1** (Product ID **11267**, option **With XT30U-F Plug**, cell PL-896474-2C), 3.7 V nominal, **5000 mAh**, **78 × 65 × 9.5 mm**, max continuous discharge **5000 mA**, 5 A PCM, **3 in / 76.2 mm 18 AWG** factory leads, factory **AMASS XT30U-F** | BatterySpace standard catalog product record remains active/orderable with **5–7 business-day lead time** and factory XT30U-F option; BatterySpace does not publish a live warehouse stock count. Related 896474-cell catalog pages confirm the cell/option family is active. | **EXC-3 sourcing remains valid**; live stock count and selected-pack safety/certification evidence are **unavailable** — obtain BatterySpace certificate/safety documentation and recheck product ID 11267/XT30U-F option at order. Do not substitute/reterminate (EXC-10). |
| **Battery mating connector — LCSC (EXC-11)** | AMASS **XT30PW-M20.G.Y**, 2-pin right-angle PCB male plug, M20 2.0 mm solder tail, 5.0 mm pitch, 20 A/600 V, 8.15 mm height, **LCSC C30170175** | LCSC product page `C30170175` checked 2026-12-23 confirms exact MPN/attributes (2-pin right-angle male, gold-plated yellow, 20 A class); LCSC page does not display live stock count in fetched text; JLCPCB/EasyGerber parts database lists **C30170175 in stock 9,699** at $0.3731 (snapshot). DigiKey has no in-stock horizontal PCB-mount XT30PW-M meeting the ≤10 mm limit. | **EXC-11 revalidated**; recheck LCSC stock at BOM/order. AMASS XT30U-F mating factory plug envelope (12.4 × 10.2 × 5.6 mm high; mated pair length 20.1 ±0.5 mm) is accounted in the cutout corridor/J2 8.15 mm vertical envelope (9.75 mm stack); physical fit/lead bend remains Phase 7. |

## 2. Phase 6 antenna selection (off-board installed items; revised after audit)

| Antenna / quantity | Exact MPN and verified specification | Compatibility / fit / height | Stock / source evidence (2026-12-23) |
|---|---|---|---|
| **5G/4G modem antennas — 3× (ANT0–ANT2)** | **TE Connectivity Linx `L000848-09`** HDP 5G/LTE Cellular FPC antenna: **90 × 20 × 0.15 mm** (FPCB + adhesive), **MHF4L-type plug**, **150 mm Ø1.13 mm** cable, adhesive tape, 617–5000 MHz, 10 W CW, 50 Ω, linear polarization. L000848-09 (150 mm cable) datasheet performance: bands 617–894/1710–2200/2305–2360/2496–2690/3300–3800/3800–4200/4400–5000 MHz; efficiency **50.0/51.5/49.0/58.5/63.6/74.1/59.3%**; average gain **-3.0/-2.92/-3.1/-2.33/-2.0/-1.31/-2.31 dBi**; VSWR max **2.9/2.8/2.8/1.9/1.9/2.3/2.0**. | Three units connect to SIM8260G-M2 **ANT0–ANT2** MHF4-class receptacles (MHF4L plug compatible; 1.7 mm max mated height on 1.13 mm cable). Body 90 × 20 × 0.15 mm is mounted as three vertical columns in the case recess (ANT0 x38..58, ANT1 x60..80, ANT2 x82..102; y87..177, top feeds) within the 120 × 189.5 mm display footprint and over the battery cutout region (permitted 2026-12-24); all five MNT-1 mounting holes clear. 150 mm cable reach: worst ~115 mm with ≥34 mm margin. Modem stack with plug: 6.90 + 1.7 = **8.60 mm ≤10.00 mm**. | DigiKey listing **343-L000848-09-ND** active (“ships today”, page checked 2026-12-23); Mouser **712-L000848-09** observed **1,998 in stock**; TE product active, manufacturer lead time 7 weeks. Recheck stock at BOM/order; full 93-row live stock/price/lifecycle check remains **unavailable**. |
| **5G/4G + GNSS combo antenna — 1× (ANT3 shared)** | **Abracon `AANI-FB-0179-4`** 5G/4G + GNSS Combo Flexible PCB Antenna: **119 × 19 × 0.2 mm**, **IPEX-4/MHF4** connector, **150 mm Ø1.13 mm** cable, adhesive; cellular **698–960 / 1710–2690 / 3300–5925 MHz** plus **GNSS L1/G1 1565–1612 MHz**; VSWR max **3.2/1.5/2.5/2.5/3.3**; peak gain **2.6/0.9/4.6/5.7/3.7 dBi**; maximum efficiency **73/30/70/71/56%**, average efficiency 56/28.5/60/56/41%; 50 Ω, 5 W, linear, ground-plane independent. | Third-audit correction: SIM8260G-M2 V1.03/V2.01 maps GNSS L1 (1565–1610 MHz) onto shared **ANT3**; a fourth L000848-09 does not specify GNSS L1. AANI-FB-0179-4 covers GNSS L1/G1 1565–1612 MHz and cellular ANT3 functions; 119 × 19 mm body fits in the horizontal top row (x0..119, y21..40) within 120 × 189.5 mm display footprint and all five MNT-1 mounting holes clear (H4/H5 ≥16 mm). MHF4 plug height/mechanical feed exit must be confirmed against drawing/receipt; 150 mm cable assumed right-end feed gives ~76 mm estimated routing (≥74 mm margin). Modem stack remains ≤8.60 mm with 1.7 mm MHF4 plug class, subject to receipt confirmation. | Abracon AANI-FB-0179-4 datasheet Rev 2025-06-26 active; Abracon product lineup listed **“In Stock Soon”**; DigiKey/Mouser public stock not established (non-stocked/lead-time path). Selected under **EXC-11** rationale (no verified in-stock DigiKey GNSS-capable combo meeting size/connector/height was found in this session); recheck stock/lead time and obtain written plug-height/feed-exit confirmation at BOM/order. |
| **LoRa antenna — 1×** | **Siretta `ECHO36B/0.25M/IPEX/S/S/26`** 868/915 MHz Embedded FPC Antenna: **110 × 21 × 0.2 mm** (without cable/connector), **Ø0.81 mm coaxial cable 250 mm**, **U.FL/I-PEX MHF-I** connector, adhesive mount, ground-plane independent (tested on 2 mm acrylic). Datasheet Rev 1.0: 863–870/902–928 MHz; average efficiency **75.51%/68.45%**; maximum VSWR **1.72/2.12**; peak gain up to **7.03/7.19 dBi**; **0.81 mm cable is required with a low-profile 2.0 mm-max U.FL/MHF1 plug (Hirose U.FL-LP(V)-040HF class)** for the RAK19713 height envelope. | Connects to RAK19713 LoRa MHF1/U.FL port (RAK4630 documentation confirms MHF1/U.FL). Body is horizontal at x 0..110, y 59.9..80.9 within the display footprint; all five MNT-1 mounting holes clear; 250 mm cable routes through the left R3 notch into the case recess to feed (0,70.4) aligned at the notch. Residual: body overlaps two J7 NPTH socket locating-peg holes (x67,87 y68.5); case recess ≥1.2 mm/insulation covers this, physical fit Phase 7. Height evidence: RAK19713 4.2 mm = 1.2 card PCB + 3.0 RAK4630 module (1.0 PCB + 2.0 shield); U.FL receptacle on module PCB top at 2.2 mm above card bottom; low-profile 2.0 mm plug top = 4.2 mm = card top, so stack remains **9.80 mm ≤10.00 mm**. A standard 2.5 mm U.FL plug would give 10.30 mm and is prohibited. The datasheet specifies Ø0.81 mm cable/U.FL but does not print the plug body height — the PO must specify low-profile 2.0 mm-max plug and incoming inspection must verify it (**open confirmation, not claimed verified**). | Siretta product page & datasheet Rev 1.0 active; **DigiKey/Mouser public stock count not exposed**; Siretta/Mouser quote or authorized distributor purchase at BOM; recheck stock/lead time. Selected under **EXC-11** rationale: DigiKey-stocked flexible LoRa antennas reviewed (Molex 211140-0100, Antenna Company AC61003/AC61004, etc.) use standard 1.13 mm/2.5 mm U.FL plugs, which would violate the RAK19713 10.00 mm stack; Echo 36B is the 0.81 mm low-profile-compatible cable part with verified 68–76% efficiency. No new requirements exception is requested beyond the approved sourcing exception process. |

**Superseded prior selections (kept for audit trail):**

- **Taoglas FXP14.24.0100B (rejected for cellular):** datasheet SPE-11-8-047-E shows 70 × 20 ×
  **0.2 mm** mechanical table (features page says 0.1 mm — internal inconsistency), 617–5925 MHz,
  efficiency **36.9%** (617–698), 46.2% (698–806), 58.1% (824–960), 51.5% (1427–1518), 70.5%
  (1710–2200), **29.5%** (2300–2690), 52.7% (3300–5000), 49.0% (5150–5925); average gain -4.33/
  -3.36/-2.36/-2.88/-1.52/-5.30/-2.79/-3.10 dB. It is below SIMCom V1.11 Table 59 recommendations
  (>50% efficiency, average gain >-3 dBi, VSWR<2) in several cellular bands and its 100 mm cable
  cannot reach the corrected four-row layout.
- **TE L000848-09 as ANT3 GNSS antenna (superseded):** its published band table covers 617–894/1710–2200/2305–2360/2496–2690/3300–3800/3800–4200/4400–5000 MHz and does not specify GNSS L1 1565–1610 MHz; retained only for ANT0–ANT2, with Abracon AANI-FB-0179-4 selected for shared ANT3.
- **Molex 211140-0100 (rejected for LoRa):** 38 × 10 × 0.1 mm, 100 mm Ø1.13 mm cable, U.FL/MHF1
  plug; Molex product drawing explicitly notes **OD1.13 RF 2.5H U.FL connector**. On the RAK19713
  stack this yields 1.6 + 4.0 + (1.2 + 1.0 + 2.5 = 4.7) = **10.30 mm >10.00 mm** (fails DIM-2).
- Prior placement of antennas directly on the PCB back/display frame with 100 mm cables and
  overlapping board holes/through-hole features is superseded by the case-recess layout and
  selected antennas documented in `exports/phase6/assembly/antenna-and-case-installation.md` and
  `docs/phase6-mechanical-fit-audit.md` §5. The earlier 2026-12-23 horizontal-row layout (x28..118
  rows + ANT3 y84.5..103.5 + LoRa y0..21) is also superseded by the 2026-12-24 layout that removes
  the unintended no-battery-cutout restriction and clears all five MNT-1 screw holes. Case
  design/fabrication remains a separate project.

## 3. BOM / package verification and remaining check status

- `exports/phase6/review/piphone-bom.csv`: **93 grouped BOM rows** (was 91 before adding U35
  `ADG1436YRUZ` as a new row and re-grouping; R99/R100 22 kΩ and C160 100 nF fall into their
  value/footprint groups), excluding the 56 bare test-point pads and DNP/board-only mounting
  holes per `export_bom`; includes **J2 XT30PW-M20.G.Y**, all carrier connectors/sockets, ICs,
  passives, mechanical latches, microSD/SIM/display/USB-C/TRRS and all other soldered/attached
  carrier parts required by the Phase 6 manufacturing scope. Columns: Reference, Value, Footprint,
  MPN, Manufacturer, DigiKey, LCSC, Datasheet, Quantity.
  - **All 93 rows have MPN, Manufacturer, Footprint, Datasheet and Quantity populated.**
    Datasheet URLs are populated for all 93 rows; DigiKey order numbers are populated for 92 of 93
    rows; the only blank DigiKey cell is **J2** (`XT30PW-M20.G.Y`), intentionally sourced through
    LCSC `C30170175` under EXC-11 (LCSC column populated). LCSC fields are populated for the parts
    where an LCSC code was verified; blank LCSC cells are not a missing-field failure (DigiKey is
    the primary source for those parts).
  - New Phase 6 parts added to BOM: **U35 ADG1436YRUZ** (Analog Devices, TSSOP-16, DigiKey
    `505-ADG1436YRUZ-ND`, LCSC `C579027`, datasheet URL populated); **R99/R100 AC0402FR-0722KL**
    22 kΩ 1% 0402 (YAGEO, YAG3458CT-ND); **C160 Murata GRM155R71C104KA88J** 100 nF 0402
    (`490-6328-1-ND`). `R51` was changed from 10 kΩ to **1 kΩ** (`RC0402FR-071KL`, DigiKey
    `311-1.00KLRCT-ND`) so the hardware-gated host-enable node still reaches ≥2.97 V with the
    R5/R52 pulldowns (R51 enters the 1 kΩ group at order). Check BOM grouping/quantity at order.
- `exports/phase6/assembly/piphone-pos.csv`: **341 fitted-component front-side placement rows**
  (342 schematic components including M1 and the four new parts, minus M1 excluded from automatic
  placement because it is a manual/chassis-pocket spring-contact part; 56 bare test-point pads and
  5 board-only holes excluded). The coordinate convention is KiCad CSV (mm, front side, negative
  Y/rot conventions per KiCad export).
- **M1 manual-install treatment:** `M1` footprint has no F.Paste — its pads are F.Cu/F.Mask only
  (no paste); ENIG finish required; M1 is excluded from position files; see
  `exports/phase6/assembly/m1-retainer-specification.md` for the required case pocket/retainer.
- Final full-BOM live distributor stock/price/lifecycle revalidation for all 93 rows is **not
  established in this session** (public web pages do not expose a consistent machine-readable stock
  field and no DigiKey API key is available). This is recorded as **unavailable evidence**; no
  order should be placed until the user/design owner performs the SEL-4 BOM-time stock/MPN/package
  recheck at the approved sources and grants release approval. No parts were ordered.
- Other approved exceptions/sourcing deviations remain as recorded in `docs/decisions.md` §7.3 and
  `requirements.md` §11 (Techship modem EXC-1, RAK19713 direct EXC-2, BatterySpace EXC-3, LCSC
  XT30PW-M20 EXC-11). Siretta Echo 36B sourcing is documented under the EXC-11 deviation rationale
  because DigiKey-stocked flexible LoRa antennas reviewed do not satisfy the height requirement;
  recheck stock/lead time and obtain written confirmation of the low-profile 0.81 mm U.FL plug
  before ordering.

## 4. Evidence explicitly unavailable / open at release

- Written confirmation of SIM8260G-M2 exact hardware revision and B05 VoLTE/I2S/PCM audio
  behavior (MOD-3/MOD-5/MOD-6/AUD-3) — unavailable; required at receipt/Phase 7.
- RAK19713 exact stock count and final connector population/revision confirmation — unavailable;
  RAK documentation identifies RAK4630 MHF1/U.FL compatibility, recheck at receipt.
- Selected battery pack safety/certification documentation and live stock count (EXC-3) —
  unavailable.
- Full 93-row live distributor stock/price/lifecycle verification (SEL-4) — unavailable.
- Siretta Echo 36B public unit stock and supplier confirmation of low-profile 2.0 mm-max plug —
  unavailable; incoming inspection gate.
- GNSS L1 antenna performance: SIMCom V1.11 Table 55/56 maps SIM8260G-M2 V1.03/V2.01 GNSS L1
  (1565–1610 MHz) onto shared ANT3; Abracon AANI-FB-0179-4 now specifies GNSS 1565–1612 MHz, but
  its stock/plug-height/feed-exit confirmation and installed GNSS/RF performance remain
  **unavailable/unverified** (Phase 7 and order-time gates).
- Antenna installed RF VSWR/efficiency/radiation/cable-loss/detuning in enclosure; Phase 7 RF
  bench tests — unavailable.
- Fabricator controlled-impedance field-solver response and high-speed tuning validation — not
  requested/unavailable; see `docs/phase6-manufacturing-review.md`.
