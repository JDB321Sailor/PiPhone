# Antenna selection, case-recess installation, and cable routing (Phase 6, Rev 0.20)

**Important user direction (2026-12-23):** antenna thickness is a **negative datum** below the
carrier PCB bottom face and does **not** impact the 10.00 mm carrier-PCB installed-height
calculation. The antennas are mounted into the **case that resides beneath the PCB, in a negative
recess from the PCB**. The PCB must account for a **thin 0.1 mm film material or air gap**
insulating the antennas from the PCB; the PCB is **not** altered to account for antenna
thickness. No board cutouts/keepouts/copper changes are made for antenna thickness.

**User direction (2026-12-24):** antennas **may be placed over the battery cutout area**; the
prior no-battery-overlap constraint is removed. All antenna bodies avoid the **five MNT-1 PCB
mounting screw holes H4–H8** (≥5 mm centre-to-body clearance; min 6.0 mm at H8/ANT2). PiPhone
**case design and fabrication are a separate function and separate project** from this carrier
PCB project; this document is an interface handoff, not a case design/fabrication plan.

## 1. Selected antennas

| Function / qty | Selected antenna | Key verified datasheet facts | Source evidence (2026-12-23) |
|---|---|---|---|
| Cellular / 3× (SIM8260G-M2 ANT0–ANT2) | **TE Connectivity Linx L000848-09** HDP 5G/LTE FPC, 90 × 20 × 0.15 mm (FPCB + adhesive), **MHF4L** plug, **150 mm Ø1.13 mm** cable, adhesive mount, 617–5000 MHz, 10 W CW | 7-band coverage 617–894, 1710–2200, 2305–2360, 2496–2690, 3300–3800, 3800–4200, 4400–5000 MHz; L000848-09 (150 mm) efficiency 50.0/51.5/49.0/58.5/63.6/74.1/59.3%; average gain -3.0/-2.92/-3.1/-2.33/-2.0/-1.31/-2.31 dBi; VSWR max 2.9/2.8/2.8/1.9/1.9/2.3/2.0; MHF4L plug mates the SIM8260 MHF4-class card receptacles | DigiKey listing **343-L000848-09-ND** active (“ships today”); Mouser **712-L000848-09** observed **1,998 in stock**; manufacturer standard lead time 7 weeks; recheck at order per SEL-4 |
| Cellular + GNSS combo / 1× (SIM8260G-M2 ANT3 shared) | **Abracon AANI-FB-0179-4** 5G/4G + GNSS Combo FPC, 119 × 19 × 0.2 mm, **IPEX-4/MHF4** connector, **150 mm Ø1.13 mm** cable, adhesive | Cellular 698–960/1710–2690/3300–5925 MHz plus **GNSS L1/G1 1565–1612 MHz**; VSWR max 3.2/1.5/2.5/2.5/3.3; peak gain 2.6/0.9/4.6/5.7/3.7 dBi; max efficiency 73/30/70/71/56% (avg 56/28.5/60/56/41%); 50 Ω, 5 W, ground-plane independent. Covers shared ANT3 GNSS L1 which L000848-09 does not specify. | Abracon datasheet Rev 2025-06-26 active; Abracon product lineup listed “In Stock Soon”; public DigiKey/Mouser stock not established (non-stocked/lead-time path). Selected under **EXC-11** rationale; recheck stock/lead time and written feed-exit/plug-height confirmation at BOM/order. |
| LoRa / 1× (RAK19713 LoRa port) | **Siretta ECHO36B/0.25M/IPEX/S/S/26** 868/915 MHz FPC, 110 × 21 × 0.2 mm (without cable/connector), **Ø0.81 mm** coaxial cable **250 mm**, U.FL/I-PEX MHF-I plug, adhesive mount | 863–870 / 902–928 MHz; average efficiency 75.51% @868 and 68.45% @915; max VSWR 1.72 @868 and 2.12 @915; peak gain up to 7.03/7.19 dBi; ground-plane independent (tested on 2 mm acrylic) | Siretta product page/datasheet Rev 1.0 active; no public DigiKey/Mouser stock exposed (Mouser/Siretta quote/lead-time path); **source via Siretta or authorized distributor at BOM**, recheck stock/lead time. Documented under EXC-11 rationale: DigiKey-stocked flexible LoRa antennas reviewed use standard 1.13 mm/2.5 mm U.FL plugs that would break the RAK19713 10.00 mm height stack; Echo 36B is the 0.81 mm low-profile-compatible cable part. |

**Rejected/corrected prior selection:** the prior Taoglas FXP14.24.0100B has low-band efficiency
36.9% (617–698 MHz) and 29.5% (2300–2690 MHz), average gain -4.33 dB 617–698 (datasheet: -4.33 dB
617–698; -3.36 dB 698–806; -2.36 dB 824–960; -2.88 dB 1427–1518; -1.52 dB 1710–2200; -5.30 dB
2300–2690; -2.79 dB 3300–5000; -3.10 dB 5150–5925) — below SIMCom V1.11 Table 59 recommendation
in several bands; 70×20×0.2 mm mechanical table (datasheet feature page says 0.1 mm, internal
inconsistency). The prior four-L000848 cellular layout is superseded for ANT3 by Abracon AANI-FB-0179-4 because L000848-09 does not specify GNSS L1 (1565–1610 MHz). The prior Molex 211140-0100 LoRa antenna is 100 mm Ø1.13 cable with a standard
2.5 mm-H U.FL plug (Molex drawing note) which raises the RAK19713 stack to ≈10.3 mm; rejected for
height noncompliance. The prior antennas/layout are superseded by this record.

**RF compliance note (must not be overstated):** SIMCom V1.11 Table 59 recommends >50% efficiency,
average gain >-3 dBi, VSWR <2 and given cable-loss limits. L000848-09 meets efficiency >50% in
most bands, but is slightly below >-3 dBi/-3 dBi and above VSWR<2 in some bands (e.g. 617–894
MHz VSWR 2.9/2.8 and average gain -3.0/-2.9/-3.1; 4400–5000 MHz avg gain -2.31). Echo 36B is
within VSWR ~2 and efficiency 68–76%. No installed VSWR/efficiency/radiation/cable-loss test is
included; **Phase 7 RF bench/enclosure verification is required and unavailable**. Antenna bodies
are ground-plane-independent designs intended for mounting on non-conductive surfaces (the case
recess), not directly on PCB copper.

## 2. Case recess interface requirements (case design/fabrication is a separate project)

The PiPhone **case design and fabrication plan is a separate function and project** from this
carrier PCB project. This carrier package records the mechanical/electrical **interface
requirements and handoff coordinates** for that separate case project; it does not design,
own, or fabricate the case.

- Mount all five antenna bodies in the **non-conductive case recess beneath the PCB** (negative Z
  relative to the carrier PCB bottom face). The case recess floor is the antenna adhesive mounting
  surface; it is **not** the PCB back copper/solder mask.
- Maintain a **≥0.1 mm insulating film or air gap** between the carrier PCB bottom face and the
  antennas/cables (polyimide/PET film or moulded clearance ribs). The saved PCB requires no
  thickness-related modification.
- **Case recess depth (handoff requirement):** provide **≥1.2 mm** negative clearance below the
  PCB bottom face over bottom-side through-hole leads, latch posts, J7 M.2 socket locating pegs,
  XT30 tails or screw heads that lie under/adjacent to antenna bodies, and for the cable bundle;
  this clears the PLT-4 ≤1.0 mm trimmed lead limit plus the 0.1 mm film/air-gap and assembly
  margin. Trim through-hole leads to ≤1.00 mm maximum (prefer ≤0.5 mm) before installing the
  phone in the case.
- The case surface under the antennas shall be non-conductive and RF-transparent (plastic/
  polycarbonate/ABS or equivalent); no ferrous hardware under antenna bodies. The display body
  (14.92 mm depth) is case-mounted and separate from this carrier stack; its case envelope check
  remains a Phase 7/DIM-6 item (unavailable).
- Keep the **0.1 mm film/air-gap** present across the full antenna body footprint, including over
  the battery-cutout region; do not let the antenna FPC touch PCB copper, solder mask, mounting
  screw threads, locating pegs or through-hole leads.

## 3. Rear layout coordinates (board-mm coordinate system, back view same orientation as front)

User direction 2026-12-24: **antennas may lie over the battery cutout area**; that earlier
restriction is removed. The mandatory placement constraint is that **all antenna bodies avoid
the five MNT-1 PCB mounting screw holes H4 (5,5), H5 (113,5), H6 (5,184), H7 (113,184) and
H8 (108,94)**. The carrier layout below maintains **≥5.0 mm centre-to-body clearance** to all
five holes (minimum 6.0 mm at H8/ANT2). All bodies lie within the **120 × 189.5 mm Touch
Display 2 footprint** (x -1..119, y -0.25..189.25) in the case recess; no bodies overlap each
other. No PCB copper/rule-area changes are needed for these positions.

| Antenna | Body rectangle (x1..x2, y1..y2 mm) | Feed location | Orientation |
|---|---|---|---|
| ANT0 cellular (L000848-09) | x 38..58, y 87..177 | top end at (48, 87) | vertical column, feed top |
| ANT1 cellular (L000848-09) | x 60..80, y 87..177 | top end at (70, 87) | vertical column, feed top |
| ANT2 cellular (L000848-09) | x 82..102, y 87..177 | top end at (92, 87) | vertical column, feed top |
| ANT3 cellular+GNSS (AANI-FB-0179-4) | x 0..119, y 21..40 | assumed right end at (118.5, 30.5) (confirm drawing at receipt) | horizontal, feed right |
| LoRa (Echo 36B) | x 0..110, y 59.9..80.9 | left end at (0, 70.4) aligned at left R3 notch | horizontal, feed left |

- **Battery-cutout/battery-region overlap is permitted:** ANT0–ANT2 vertical columns extend
  through the battery cutout region (x18..118, y102..171) and LoRa overlaps the battery body
  projection (x38..116, y104..169); this is per user direction 2026-12-24 and is not a conflict.
- **MNT-1 hole avoidance:** minimum centre-to-body clearances are H4 16.0 mm, H5 16.0 mm,
  H6 33.7 mm, H7 13.0 mm and **H8 6.0 mm** (ANT2 column edge x102 vs H8 center x108 at y94);
  all exceed the 5.0 mm design clearance.
- **Other through-PCB features (ideal preference):** all J1 (USB-C), J2 (XT30) and J12 (TRRS)
  through-hole connector bodies are clear of all antenna bodies (nearest J2-to-ANT0 gap 1.5 mm;
  nearest J1-to-vertical-column gap ≥1.9 mm). **Residual documented:** the LoRa body overlaps
  the two **J7 M.2 socket NPTH locating-peg holes** at (67, 68.5) and (87, 68.5); it also passes
  close to the H3/H9 latch holes without overlapping (edge gaps ~0.1 mm / ~0.02 mm). The separate
  case recess must provide ≥1.2 mm depth/insulation there; physical fit remains Phase 7.
- **Case recess depth provision (handoff):** covers bottom-side features under these footprints,
  including H4/H1/H2 near the top row, H8 near ANT2, J7 locating pegs under LoRa, headers/other
  bottom-side features; antenna bodies must not be adhered directly to PCB copper, solder mask,
  fasteners or locating pegs. The 118 × 189 mm board outline, single battery cutout, and two R3
  notches remain unchanged.

## 4. Cable routing and length verification

- **Cellular cables (4× 150 mm, Ø1.13 mm, MHF4L plugs):** mate to SIM8260G-M2 ANT0–ANT3
  receptacles on the modem card. Route up the existing `MODEM_ANT_CABLE_EXIT` corridor (x 62..92,
  y 0..14.5), through the approved **top R3 notch** (x 74..80 at y=0, 3 mm deep), wrap around the
  PCB edge with ≥9 mm cable bend radius, and dress in the case recess to feeds at:
  ANT0 (48, 87), ANT1 (70, 87), ANT2 (92, 87) and assumed AANI right-end feed (118.5, 30.5).
  - Conservative path estimates (straight connector→top notch at (77,2) + 4 mm edge-wrap
    allowance + straight notch→feed): **ANT0 ≈115.1 mm** (margin ≥34.9 mm vs 150 mm),
    ANT1 ≈108.4 mm (margin ≥41.6 mm), ANT2 ≈109.4 mm (margin ≥40.6 mm), ANT3 ≈75.6 mm
    (margin ≥74.4 mm). **Worst cellular route is ~115 mm with ≥34 mm remaining** for bend/relief/
    dressing. AANI feed/cable exit is assumed right end; confirm against the received
    drawing/part. The 6 mm-wide notch and four-cable bundle clearance/dressing remain a Phase 7
    physical check.
- **LoRa cable (250 mm, Ø0.81 mm, low-profile U.FL/MHF1 plug):** mate to the RAK19713 LoRa MHF1
  port (RAK4630 module connector; BLE port left spare/unused), route through
  `RAK_ANT_CABLE_EXIT` and the approved **left R3 notch** (y 66.5..72.5 at x=0, 3 mm deep), then
  directly to the LoRa feed at **(0, 70.4)** aligned with the notch. Path is only ~11 mm plus
  dressing; the 250 mm cable provides ~239 mm excess, coiled/formed in the recess with bend
  radius ≥9 mm and strain relief at the card connector. Verify RAK19713 connector
  population/polarity and cable seating at incoming inspection.
- **Cable crossing/clearance:** keep the five coaxial cables and antenna bodies ≥0.1 mm from the
  PCB/case insulation interface, avoid sharp edges, do not pinch cables at the notches, and keep
  cable runs away from high-power/inductor switching nodes where practical. The notches contain
  no copper/vias/pads on the saved board.
- **Bend radius:** use ≥9 mm inside bend radius (manufacturer guidance for 0.81/1.13 mm micro-coax)
  in the case recess; the R3 notches provide a generous radius at the board edge.

## 5. Plug / height verification and open evidence

- **Cellular height:** L000848-09 MHF4L plug on 1.13 mm cable has **1.7 mm max** mated height
  (I-PEX MHF4L family table); the installed modem stack is 1.6 PCB + 3.0 M.2 socket + 2.3 card
  =6.90 mm; adding the plug gives **8.60 mm ≤10.00 mm** (1.40 mm margin). This presumes the
  plug is seated on the modem card's MHF4-class receptacle at the card top surface.
- **LoRa height:** the 0.81 mm Echo 36B cable must be terminated with a **low-profile U.FL/MHF1
  plug of the Hirose U.FL-LP(V)-040HF class (2.0 mm max mated height from the RAK4630 module PCB
  top)**, not a standard 2.5 mm plug. Evidence: RAK4630 3D/drawing geometry — module PCB 1.0 mm +
  shield/component height 2.0 mm = 3.0 mm module; U.FL receptacle sits on the module PCB top;
  RAK19713 total thickness 4.2 mm = 1.2 mm mini-PCIe card PCB + 3.0 mm module. With a 2.0 mm
  low-profile plug from the module PCB top, the plug top is 1.2 + 1.0 + 2.0 = 4.2 mm above the
  card bottom, equal to the RAK card/shield top, so the governing stack remains **1.6 + 4.0 + 4.2
  = 9.80 mm ≤10.00 mm** (0.20 mm margin). A standard 2.5 mm U.FL plug would reach 4.7 mm above
  card bottom (10.30 mm stack) and **must not be used**.
- **Open supplier confirmation / incoming gate:** the Siretta Echo 36B datasheet specifies Ø0.81
  mm cable and U.FL/I-PEX MHF-I but does not print the plug body height; the purchase order must
  require low-profile 2.0 mm max plug (U.FL-LP(V)-040HF or equivalent) and incoming inspection
  must measure/verify the mated plug height before installation. If the supplied plug is standard
  2.5 mm, reject it and source the low-profile variant; do not install it. This confirmation is an
  open order-time item (not claimed verified).
- **GNSS mapping/selection (MOD-5):** SIMCom V1.11 Table 55/56 for SIM8260G-M2 V1.03/V2.01 maps
  GNSS L1 (1565–1610 MHz) onto shared modem **ANT3** (there is no separate GNSS connector for
  SIM8260G-M2; the separate GNSS port applies to SIM8260C-M2). ANT3 now uses **Abracon
  AANI-FB-0179-4**, whose datasheet specifies GNSS L1/G1 1565–1612 MHz in addition to cellular
  bands (correcting the earlier fourth-L000848-09 gap). Installed GNSS reception/performance,
  receiver sensitivity and antenna detuning remain **unavailable** pending Phase 7 RF testing;
  stock/feed-exit/plug-height confirmation remains an order-time gate.
- **Cable loss/performance:** cable loss limits in SIMCom V1.11 Table 59 and installed antenna
  efficiency/VSWR/radiation/detuning are **not measured** and remain Phase 7 RF bench/enclosure
  verification items. No RF performance pass is claimed.
