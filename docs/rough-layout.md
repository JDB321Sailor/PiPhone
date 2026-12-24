# PiPhone — Rough PCB Layout & Height Verification (§5.c)

Status: **Rev 5.0 — Phase 1 complete / G1 SATISFIED at Rev 0.14; Phase 2 POWER sheet complete /
G2 SATISFIED at Rev 0.15 (2026-12-21); Phase 3 remaining sheets complete / G3 SATISFIED at
Rev 0.16 (2026-12-22); Phase 4 schematic review/export/freeze complete at Rev 0.17 (2026-12-22);
Phase 5 carrier PCB layout/mechanical/DRC complete at Rev 0.18 (2026-12-22) — G5 SATISFIED;
requirements.md Rev 1.4; final placement, MNT-1 mounting holes, cutout/battery/connector envelope,
antenna keep-outs and complete installed stack recorded in §7 and `phase5-mechanical-audit.md`.
**Historical Phase 5 snapshot: Phase 6 Rev 0.20 supersedes requirements to Rev 1.5 and the final
outline with the two user-approved R3 antenna cable-relief edge notches; see
`docs/phase6-mechanical-fit-audit.md` and `docs/phase6-manufacturing-review.md`.**
Internal card arrangement and exact cutout dimensions are finalized from vendor drawings in §3/§7.
Date: 2026-12-22 · Inputs: `requirements.md` Rev 1.4, `decisions.md` Rev 0.18, `symbol-pins.md`
Rev 0.18, and user layout direction. The original build specification was fully consolidated into
`requirements.md` and the project markdown records before removal; see
`build-specifications-traceability.md`. Per spec §6, this commentary lives in markdown, never in
the design files.

---

## 1. Board outline

- **Hard limit (user):** carrier PCB shall not exceed the 7-inch Touch Display 2 outline of
  **120 × 189.5 mm** (portrait: 120 wide × 189.5 tall). This is the hard outline limit in
  `requirements.md` DIM-1; the outline and stackup below are current design choices, not hard
  requirements.
- **Approved outline: 118 × 189 mm** (portrait rectangle) — "the rough outline does look
  right" (user). **Phase 6 Rev 0.20 supersedes the bare rectangle with the same 118 × 189 mm
  outline plus the two user-approved R3 cable-relief notches (`requirements.md` Rev 1.5 DIM-4).** The 99 mm-wide battery reference (MIKROE-4475) forces a board wider than
  typical Pixel-class phones; the display limit and battery reference outrank the style
  reference. Under `requirements.md` EXC-4, the selected stock factory pack governs the cutout
  and connector; MIKROE-4475 is reference-only.
- **10 mm datum confirmed by user at Rev 0.12b (§2.b).** The limit covers the carrier PCB and
  hardware directly installed on it, including the CM5, M.2/mini-PCIe hardware, display cable
  attachment points, and a battery connector mounted directly on the carrier. The case-mounted display
  body is excluded; its 14.92 mm depth is checked separately in the case/chassis envelope. The battery
  body sits in the cutout and is excluded from the carrier-PCB stack, but its thickness must itself be
  ≤10 mm. **EXC-5 location clarification:** the battery connector may overhang into the cutout or
  be wire-connected to a connector entering it; in that specific location the connector has its own
  ≤10 mm height limit and its full envelope must be included in the cutout clearance. See §4 and
  `decisions.md` §2.2.
- **Mounting-hole / through-hole rules (requirements.md Rev 1.3, Phase 5 implementation):**
  per MNT-1 the carrier shall provide four through holes near the edges of the four PCB corners plus
  one additional through hole above the battery cutout between the middle of the cutout and the far
  right edge above the cutout; mounting/screw holes are not cutaways under DIM-4. Per PLT-3/PLT-4,
  connection points remain top-side except the EXC-5 battery connector and through-hole component
  leads, and any through-hole structural mounting must have bottom-side leads/body cut or mounted
  near flush with protrusion **≤1.00 mm** beyond the PCB bottom face; avoiding hole cutting and
  through-hole structural mounting is preferred. Exact hole coordinates, clearances and stack are
  Phase 5 layout-freeze work.

## 2. Edge assignments (user direction, Rev 0.6)

| Edge | Features |
|---|---|
| **Top** | Display 22-pin FFC connector (DSI: video + touch) + official three-position GPIO power-cable interface (5 V / covered middle / GND); earpiece receiver near the top (acoustics: at the ear); **VCNL4040M3OE proximity/ALS at the top edge with unobstructed optical apertures** (OPT-1). |
| **Bottom** | USB-C receptacle, centered (§3.d); 3.5 mm TRRS jack in the bottom area (user); speakerphone speaker + main microphone. This strip carries **only USB-C power/data and mic/speaker wiring** across the board's lower region. (The USB-C port protection parts TPD4E05U06DQAR and SMBJ12A-13-F belong with the USB-C/PD power strip.) |
| **Left** | SIM slot + microSD slot (§3.b, side-access; user: "SIM and MicroSD slot should be on the left side"). |
| **Right** | Lock/power + volume-up/volume-down buttons (§2.c), grouped Pixel-10-style on the right side above the cutout (user). The battery cutout opening (battery access) is also on the right edge. |

## 3. Zoning — bottom to top (user direction, Rev 0.6)

Vertical stack of the board (bottom → top):

1. **Bottom strip** (USB-C + audio): carries USB-C power/data, TRRS jack, speakerphone
   speaker, main mic. Must be **large enough for structural rigidity** to survive repeated
   USB-C cable insert/remove (full-width strip, ~15–18 mm tall, mounting holes flanking the
   USB-C — final size in §5.e). Power-management components *may* also live here (user).
2. **Battery cutout** (§3.e): sits **near the bottom edge**, immediately above the bottom
   strip; **one single cutout that continues all the way to the right side of the board**
   (open at the right edge — doubles as the battery access window). ~101 × 69 mm envelope
   for the 99.0 × 67.0 × 8.1 mm MIKROE-4475 plus clearance is the reference screening area;
   final dimensions follow the **selected stock factory pack** datasheet and clearance
   (`requirements.md` EXC-4; selection recorded in `decisions.md` §7). **Selected pack:** BatterySpace
   `PL896474H-WR-V1` is 78 × 65 × **9.5 mm**, 5000 mAh, 5 A, factory XT30U-F plug; it fits
   within the ~101 × 69 mm reference screening area with clearance. MIKROE-4475/XH2.54-2P are
   reference-only. Any connector overhanging
   into this area or entering on a wire must have its complete envelope included in this clearance,
   so it does not impede the battery. The area is removed PCB — unusable for routing/components
   except for the explicitly permitted battery-interface location.
   A **left rail** (~16–18 mm) remains beside the cutout to carry the SD/SIM connectors and
   the power routing between the bottom strip and the power band.
3. **Power band** (above the battery connection point): battery connector (top face at the edge
   of the cutout facing the cell, or the user-permitted overhang/wire-located arrangement; correct
   opposite mating gender/same type as the selected stock battery's shipped plug) + charge management /
   boost / protection cluster. USB-C power and battery power converge here; **a single power flow
   runs upward into the rest of the carrier board** (user's architecture).
4. **Card area** (above the battery connection area): all four card connections —
   **CM5 socket, SIM8260G-M2 5G cellular modem (M.2 3052 Key B), M.2 drive
   (Key M 2230), Meshtastic (RAK19713 mini-PCIe)** — plus the display FFC/power header at the top
   edge and the earpiece. Internal placement is preliminary (§5.e finalizes with real part
   dimensions). The former RM520N-GL label is superseded. Exact selections: Techship
   `S2-10D2D-Z32KD` / firmware `22131B05X62M44A-M2` (B05) in ATTEND `123A-30B00` H3.0 B-key socket
   + `123A-30L1` latch; Kingston `OM3SGP4512K2-A00` 512 GB M.2 2230 NVMe in ATTEND `123A-30M00`
   H3.0 M-key socket + `123A-30L1` latch; RAK19713 in ATTEND `119A-40A00-R02` H4.0 mini-PCIe socket
   + 2 × `119A-LATCH-40`. Final card/socket seating inspection remains Phase 5.

```
Y=189 ┌──────────────────────────────────────────────────────┐
      │ [display FFC + power header — top edge]   [earpiece] │
      │ ┌────────────────────┐   ┌────────────────────┐      │
      │ │       CM5          │   │  SIM8260G-M2       │      │
      │ │    55 × 40         │   │  5G modem; 3052   │      │
      │ └────────────────────┘   └────────────────────┘      │
      │ ┌────────────────────┐   ┌────────────────────┐      │
      │ │ RAK19713 miniPCIe  │   │ M.2 Key M 2230     │      │
      │ │ (horizontal 51×30) │   │ (NVMe storage)     │      │
      │ └────────────────────┘   └────────────────────┘      │
Y≈103 ├──────────────────────────────────────────────────────┤
      │  [batt connector]  [POWER MANAGEMENT: charger /      │
      │   boost / protection — single power flow upward]    │
Y≈87  ├───────────────┬──────────────────────────────────────┤ ← cutout
      │  left rail    │                                      │   opens at
      │  (SD/SIM +    │        BATTERY CUTOUT               │   right edge
      │   power       │        ~101 × 69 mm                 │   (continues
      │   routing)    │        (selected pack 78×65 fits)   │    to the
      │               │                                      │    right side)
Y≈18  ├───────────────┴──────────────────────────────────────┤
      │ [TRRS jack]         [USB-C]           [speaker][mic] │
Y=0   └──────────────────────────────────────────────────────┘
X=0                                                     X=118
Right edge: [vol+ / vol− / power — Pixel-style group, above cutout]
Left edge:  [microSD] [SIM]
```

Zone height check (portrait, H = 189 mm): bottom strip ~18 + cutout ~69 + power band ~16 +
card area ~86 = 189 ✓. Within the card area, the left column stacks LoRa (~35) + CM5 (~46)
≈ 81 mm. The right column stacks storage (~26) + the selected **SIM8260G-M2 52 mm** card/envelope;
this remains a preliminary zoning check, not a placement approval. §5.e may rotate/rebalance zones
after the exact hardware revision and socket are confirmed.

**Scope boundary (2026-12-24 user direction):** PiPhone **case design and fabrication are a
separate function and separate project** from this carrier PCB project; rough-layout/Phase 6
material records only carrier PCB and interface handoff coordinates/keepouts.

**Added phone-function placement constraints (Rev 0.14):** the **VCNL4040M3OE** proximity/ALS goes
at the top edge near the earpiece with a clear optical window (no opaque ink/cover over the LED and
sensor apertures; OPT-1). The **BMP581** barometer requires an open vent path and **no vias/traces/
solder mask directly under the sensor** per Bosch §8.2 (BAR-1); **Phase 6 Rev 0.20 supersedes the Phase 5 1.8×1.8 mm keepout with the full-body all-layer pour keepout and central 1.16×1.16 mm mask opening in `docs/phase6-manufacturing-review.md` §3.2 and `exports/phase6/assembly/fabrication-notes.md` §4.** The **BNO086** 9-axis IMU mounts
rigidly with documented axes and magnetic/ferrous keep-out (IMU-1). The **Vybronics VC1027B200N**
coin motor is held in a chassis pocket/silicone boot pressing its spring contacts against gold-plated
top-side PCB pads; it requires **no PCB cutout** (HAP-1). The **DRV2605LDGSR** driver, **MAX17048**
fuel gauge and **TPD4E05U06DQAR**/**SMBJ12A-13-F** USB-C protection sit in the power/interface zones.

## 4. Height verification (§2.b — confirmed datum; final selected-part record)

PCB: 1.6 mm, 4-layer. The previous ≈8.3 mm CM5 estimate and the blanket PASS are withdrawn.
Official CM5 Release 5 §4.1.1 gives **4.94 mm or 7.44 mm mounted heights** for the 1.5 mm
and 4.0 mm carrier-connector options respectively. Those official mounted heights are used
below; the CM5 STEP envelope is not added to them a second time.

### 4.1 Inclusion rules (user-confirmed datum)

```text
Z datum A: carrier PCB bottom face = 0.00 mm
          carrier PCB top face    = 1.60 mm
          highest directly installed top-side hardware must be ≤ 10.00 mm

Included in the carrier-PCB budget:
  carrier PCB + CM5 + M.2/mini-PCIe hardware + other direct top-side components
  display FFC/power-cable attachment points + directly mounted battery connector

Excluded from the carrier-PCB budget:
  case-mounted official display body (14.92 mm depth: separate case/chassis check)
  battery body in the continuous cutout (separate ≤10 mm thickness check)
  EXC-5 battery connector overhanging into the cutout or wire-connected into it:
    connector itself must be ≤10 mm tall and its envelope must preserve battery fit
```

### 4.2 Final selected-part height table (vendor-drawing values; carrier PCB 1.6 mm)

Stack values below are minimum/maximum from the carrier PCB bottom (1.6 mm + component/assembly
height above PCB). “Bare socket” excludes a card; cards/modules are listed separately. All
selected directly installed items and all combined module/socket stacks are below the 10.00 mm
hard ceiling. Final all-part placement clearance and any cable/mating housing heights remain
Phase 5/7 checks.

| Selected part / interface | Exact MPN | Height above PCB (mm) | Stack from PCB bottom (mm) | Source / notes |
|---|---|---:|---:|---|
| CM5 + 2 × CM5 receptacle | Amphenol `10164227-1004A1RLF` | 7.44 assembled (official mounted height) | **9.04** | CM5 Release 5 §4.1.1; 0.96 mm margin; connector pads exact CM5IO geometry |
| M.2 Key B socket | ATTEND `123A-30B00` H3.0 | 3.0 bare socket | 4.60 bare | ATTEND drawing; 2230/3052 module listed separately |
| Cellular modem in Key B socket | Techship `S2-10D2D-Z32KD` / B05 | 2.3 card | **6.90** | Modem envelope per SIMCom V1.11/selected-card evidence |
| M.2 Key M socket | ATTEND `123A-30M00` H3.0 | 3.0 bare socket | 4.60 bare | ATTEND drawing |
| M.2 2230 NVMe SSD in Key M socket | Kingston `OM3SGP4512K2-A00` | 2.3 max card thickness | **6.90** | Kingston datasheet; replaces the earlier 2.23–2.5 mm envelope estimate |
| M.2 latch (Key B + Key M, 2 pcs) | ATTEND `123A-30L1` | 5.7 (drawing Dim.H) | 7.30 | ATTEND 123A-XXL1_B_3.1 drawing; latch envelope still below 10 mm |
| Mini-PCIe socket | ATTEND `119A-40A00-R02` H4.0 | 4.0 bare socket | 5.60 bare | ATTEND drawing |
| RAK19713 in mini-PCIe socket | RAK `RAK19713` | 4.2 card | **9.80** | RAK datasheet; 0.20 mm margin; seating verify Phase 5 |
| Mini-PCIe latches (2 pcs) | ATTEND `119A-LATCH-40` | 7.00 max latch envelope | 8.60 | ATTEND latch drawing; still below 10 mm |
| Display DSI FFC connector | Hirose `FH12-22S-0.5SH(55)` | 2.0 | 3.60 | Hirose drawing; bottom-contact, host contacts down |
| Display GPIO power header | Harwin `M20-8890345` | 2.5 header only | 4.10 header only | Harwin drawing; mated supplied-cable housing height verify Phase 7 |
| Battery connector at cutout / wire location | AMASS `XT30PW-M20.G.Y` | 8.15 own; 9.75 if directly mounted | 8.15 own / **9.75** direct | AMASS 2023V1 spec; place at EXC-5 overhang/wire location to preserve stack; include in cutout clearance |
| Battery body in cutout (excluded from carrier stack) | BatterySpace `PL896474H-WR-V1` | **9.5** thick | separate ≤10 check | BatterySpace datasheet; 78 × 65 × 9.5 mm, 5000 mAh, 5 A, factory XT30U-F |
| USB-C receptacle | GCT `USB4105-GF-A-120` | 3.31 | 4.91 | GCT drawing; top-mount horizontal, 16P USB 2.0 |
| microSD socket | Hirose `DM3AT-SF-PEJM5` | 1.68 | 3.28 | Hirose drawing; side-access, push-push + detect |
| Nano-SIM socket | JAE `SF72S006VBDR2500` | 1.25 | 2.85 | JAE drawing; side-access, push-push + detect |
| 3.5 mm TRRS jack | Tensility `54-00177` | 4.5 | 6.10 | Tensility drawing; right-angle SMT, 14 mm total length |
| Earpiece receiver | PUI `AR01232MS-SC12-WP-2-R` | 2.25 ± 0.3 working / 2.95 ± 0.3 free | 4.15 working / **4.85** free max | PUI drawing; spring contacts; final compression/chassis interface Phase 7 |
| Speakerphone speaker | Same Sky `CMS-150803-088S-X8` | 3.0 ± 0.3 | **4.90** max | Same Sky drawing; 15 × 8 × 3.0 mm |
| MEMS microphones (main + secondary) | Same Sky `CMM-2718AB-38308-TR` | 0.95 | 2.55 | Same Sky drawing; bottom-port, 0.50 mm PCB sound hole |
| Side buttons (3 pcs) | E-Switch `TL3340AF160QG` | 3.4 actuator | 5.00 | E-Switch drawing; right-angle SMT |
| Charger / NVDC power path | TI `BQ25890RTWR` | 0.8 max | 2.40 | TI WQFN-24 RTW |
| Battery protector | TI `BQ29702DSER` (replaces BQ29700DSER at Rev 0.15) | ≤0.8 | 2.40 | TI WSON-6 DSE |
| USB-PD sink | ST `STUSB4500QTR` | ~1.0 | 2.60 | ST QFN-24 EP 4×4 |
| +5V_SYS boost | TI `TPS61288LRQQR` | ≤1.0 | 2.60 | TI VQFN-HR-11 RQQ |
| Modem VBAT buck-boost | TI `TPS55288RPMR` | ≤1.0 | 2.60 | TI VQFN-HR-26 RPM |
| 3.3 V buck | TI `TPS563201DDCR` | 1.1 max | 2.70 | TI DDC SOT-23-6 thin |
| Modem VBAT load switch | TI `TPS22965DSGR` | 0.8 max | 2.40 | TI WSON-8 DSG |
| 3.3 V load switch | TI `TPS22918DBVR` | ≤1.45 | 3.05 | TI SOT-23-6 DBV |
| USB-C host VBUS switch | Diodes `AP22653W6-7` | ≤1.45 | 3.05 | Diodes SOT26 |
| 1.8 V LDO | Diodes `AP2112K-1.8TRG1` | ≤1.3 | 2.90 | Diodes SOT-25 |
| Audio codec | TI `TLV320AIC3204IRHBT` | 1.0 max | 2.60 | TI RHB VQFN-32 |
| Speaker amplifier | Diodes `PAM8302AASCR` | ≤1.1 | 2.70 | Diodes MSOP-8 |
| microSD USB reader | Microchip `USB2244I-AEZG-06-TR` | 0.90 max | 2.50 | Microchip 36-QFN 6×6 |
| Board temperature sensor | Microchip `MCP9808T-E/MS` | ≤1.1 | 2.70 | Microchip MSOP-8 |
| USB 2.0 mux | TI `TS3USB221ARSER` | ~0.6 | 2.20 | TI UQFN-10 RSE |
| Level translator | TI `TXS0108EPWR` | ≤1.2 | 2.80 | TI TSSOP-20 PW |
| USB ESD protection | ST `USBLC6-2SC6` (superseded on USB-C by TPD4E05 below; not used on POWER sheet) | ≤1.45 | 3.05 | ST SOT-23-6 |
| Dual protection MOSFET | Vishay `SI7288DP-T1-GE3` (superseded at Rev 0.15 by 2× `CSD17578Q3A` low-side protector FETs; not populated) | 1.12 max | 2.72 | Vishay PowerPAK SO-8 Dual |
| P-channel MOSFET | Vishay `SI4435DDY-T1-GE3` | ≤1.75 | 3.35 | Vishay SOIC-8 |
| N-channel NexFET | TI `CSD17578Q3A` | ≤1.0 | 2.60 | TI VSONP-8 Q3A |
| SOT-23 MOSFETs / BJT | AO `AO3400A`/`AO3401A`, onsemi `BSS84`, Diotec `MMBT3904` | ≤1.1 | 2.70 | SOT-23 |
| Signal diode | Vishay `1N4148W-E3-08` | ≤1.1 | 2.70 | SOD-123 |
| Boost/3.3 V buck inductor | Coilcraft `XAL7030-222MEC` | 3.1 max | 4.70 | Coilcraft XAL7030 drawing |
| Charger inductor (Rev 0.15) | Vishay `IHLP5050CEER1R0M01` | 3.5 max | 5.10 | Vishay IHLP-5050CE-01 drawing; same exact land pattern as 4.7 µH |
| Modem VBAT buck-boost inductor | Vishay `IHLP5050CEER4R7M01` | 3.5 max | 5.10 | Vishay IHLP-5050CE-01 drawing |
| USB2244 crystal | Epson `TSX-3225 24.0000MF15V-C0` | 0.6 max | 2.20 | Epson TSX-3225 drawing |
| NTC thermistor | Murata `NCU18XH103F60RB` | 0.8 max | 2.40 | Murata NCU18 drawing |
| 9-axis IMU | CEVA/Bosch `BNO086` | 1.18 max (nominal 1.1) | 2.78 | CEVA BNO08X datasheet Fig. 7-1 |
| Haptic driver | TI `DRV2605LDGSR` | 1.1 max | 2.70 | TI DGS0010A package drawing |
| Vibrator motor | Vybronics `VC1027B200N` | 2.7 ±0.1 body; 3.4 ±0.15 ref over spring contacts | 4.40 body max / **5.15** ref max | Vybronics drawing No. 11/11; spring compression in chassis pocket makes installed height lower; Phase 6 adopted worst-case 5.30 mm (nominal installed 4.50 mm; earlier 5.15 target superseded) |
| Battery fuel gauge | ADI/Maxim `MAX17048G+T10` | 0.8 max | 2.40 | Maxim 21-0168 T822-3 |
| Proximity + ALS sensor | Vishay `VCNL4040M3OE` | 1.15 max (1.1 ±0.05) | 2.75 | Vishay Fig. 14 package dimensions |
| I/O expander (Rev 0.16) | Microchip `MCP23017-E/SS` | 2.00 max | 3.60 | Microchip 28-lead SSOP package drawing |
| Barometer | Bosch `BMP581` | 0.80 max | 2.40 | Bosch BST-BMP581-DS004-13 |
| USB-C low-voltage ESD array | TI `TPD4E05U06DQAR` | 0.55 max | 2.15 | TI DQA0010A package drawing |
| USB-C VBUS TVS | Diodes `SMBJ12A-13-F` | 2.21 max | 3.81 | Diodes DS19002 SMB dimension C 1.96–2.21 mm |
| 2.2 µF 0603 MLCC (VCNL4040) | KEMET `C0603C225K4PACTU` | 0.87 max | 2.47 | KEMET data; 0603 passives ≤2.50 stack |
| Worst-case passive (1210 MLCC) | 100 µF/47 µF/22 µF 1210 parts | 2.8 max | 4.40 | Murata/Samsung/Taiyo Yuden/Kemet data; ≤4.4 mm stack |
| Passives by size | 1206 / 0805 / 0603 / 0402 | 1.8 / 1.35 / 0.9 / 0.55 max | 3.40 / 2.95 / 2.50 / 2.15 | Selected MLCC/resistor data; all well below 10 mm |

### 4.3 Height conclusion

All selected directly installed components and combined card/socket stacks are below the 10.00 mm
hard limit on the 1.6 mm carrier PCB. The governing taller stacks are **RAK19713 at 9.80 mm**,
**XT30 direct at 9.75 mm** (or 8.15 mm own when placed at the EXC-5 overhang/wire location), and
**CM5 at 9.04 mm**. All added phone-function parts remain well below those: tallest are SMBJ12A at
3.81 mm stack and the vibrator motor at Phase 6 worst-case 5.30 mm (nominal 4.50 mm) over its spring contacts; BNO086
2.78 mm, VCNL4040 2.75 mm, DRV2605 2.70 mm, MAX17048/BMP581 2.40 mm, TPD4E05 2.15 mm, MCP23017-E/SS
3.60 mm. The battery
body (9.5 mm thick) passes its separate ≤10 mm check and is not part of the carrier stack. The
case-mounted display body (14.92 mm depth) remains a separate case/chassis check. This is a
component-height record, not the final all-part placement/clearance PASS: the complete installed
stack, seating, connector/cable mating envelopes (including the chassis-mounted vibrator pocket
compression), optical/vent paths, and board cutout clearance are recalculated in Phase 5 from the
frozen placement, as required by DIM-2/DIM-3.

### 4.4 Phase 3 schematic block placement/keep-out constraints carried to Phase 5 (Rev 0.16)

The complete Phase 3 schematic adds the following placement requirements for the PCB layout freeze:
`MCP23017-E/SS` (U15) sits with the CM5 I2C/GPIO fanout near the CM5 connectors; `BNO086` (U16)
keeps the magnetometer clear of ferrous/magnetic parts and motor/current paths (IMU-1); `VCNL4040M3OE`
(U17) must sit at the top PCB edge with unobstructed optical apertures; `BMP581` (U18) requires an
open pressure-vent path and no copper/pours/vias under the body beyond pad landings/radial fanouts, with the Phase 6 central 1.16×1.16 mm mask opening (BAR-1; see `docs/phase6-mechanical-fit-audit.md`); the
`DRV2605LDGSR` (U33) + `Vybronics VC1027B200N` spring-contact pads require gold-plated contacts with
no PCB cutout and a chassis/housing pocket providing downward retention; the microSD and nano-SIM
sockets remain on the left edge; the three TL3340 side buttons (power on POWER sheet, volume up/down
on CM5 sheet) remain on the right edge; TRRS jack, earpiece, speaker, microphones and audio circuits
stay in the bottom/audio zone; M.2 modem/SSD and mini-PCIe RAK cards need their own card, latch and
antenna keep-out/clearance envelopes; the CM5 wireless antenna keep-out and RAK/modem RF paths remain
as previously recorded. **Rev 1.4 antenna/indicator clarifications:** the RF antenna connector(s)
on the installed SIM8260G-M2 modem card and RAK19713 card satisfy the carrier antenna connection
point; no carrier RF connector is added. Phase 5 layout shall provide cable routing and exit
clearance from each card's antenna connector to the carrier PCB edge for the antenna wire(s).
No carrier indicator LEDs are required; all indications are CM5 software-rendered on the PiPhone
screen and all carrier status/sensor signals are routed to the CM5 per `decisions.md` §11.2 and
`phase4-schematic-review.md` §5. No final placement, cutout, or stacking claim is made here; those
remain Phase 5/7 work.

## 5. Verification checklist before §5.e layout freeze

- [x] CM5 board-to-board connector selected: **Amphenol 10164227-1004A1RLF** (DigiKey 6,232 stock;
      4.0 mm stack, 9.04 mm total); exact footprint verified against official CM5IO geometry.
- [x] M.2 Key M 2230 socket + SSD selected: **ATTEND 123A-30M00** + **123A-30L1** (H3.0) and
      **Kingston OM3SGP4512K2-A00** 512 GB NVMe (DigiKey 27 stock, active; 2.3 mm max thickness);
      stack **6.90 mm**; exact socket/latch footprints verified.
- [x] Cellular card/socket selected: **SIM8260G-M2 Techship `S2-10D2D-Z32KD` / B05** + **ATTEND
      123A-30B00** + **123A-30L1** (H3.0); V1.11 power/USB/audio/antenna mapping recorded; stack
      **6.90 mm**; exact socket/latch footprints verified.
- [x] Mini-PCIe socket selected: **ATTEND 119A-40A00-R02** + 2 × **119A-LATCH-40** (H4.0,
      DigiKey stock); RAK19713 stack **9.80 mm**; exact 0.60×2.00 mm pad / latch footprints verified.
- [x] Display FFC connector: **Hirose FH12-22S-0.5SH(55)** 22-pin 0.5 mm bottom-contact ZIF,
      2.0 mm height, stack 3.60 mm; standard footprint verified.
- [x] Display GPIO power header: **Harwin M20-8890345** 3-position 2.54 mm right-angle SMT,
      2.5 mm height, stack 4.10 mm header-only; exact pad geometry verified.
- [x] **USER battery policy and selection:** stock factory pack **BatterySpace PL896474H-WR-V1**
      (5000 mAh, 5 A, 9.5 mm thick, 3 in 18 AWG, factory XT30U-F) + **AMASS XT30PW-M20.G.Y**
      (LCSC C30170175, 7,542 stock; 8.15 mm own height; EXC-3/EXC-11); exact footprint verified.
- [x] **Body heights from datasheets recorded** for all selected parts in §4.2, including
      TL3340 button (3.4 mm), Tensility TRRS (4.5 mm), USB-C (3.31 mm), microSD (1.68 mm),
      nano-SIM (1.25 mm), audio transducers, and all ICs/passives.
- [x] **Phase 1 exact parts/symbols/footprints complete:** USB2244 reader, STUSB4500 PD sink,
      MCP9808 temp sensor, USB2244 crystal, active NTC, TPS22965/AP22653 load switches, active
      discretes and passives selected; `symbol-pins.md` Rev 0.14 records acceptance; G1 satisfied.
- [x] **Added phone-function parts (Rev 0.14) complete:** Vybronics VC1027B200N vibrator +
      TI DRV2605LDGSR driver, CEVA/Bosch BNO086 9-axis IMU, ADI MAX17048G+T10 fuel gauge for
      battery/low-battery feedback, Vishay VCNL4040M3OE proximity/ALS, Bosch BMP581 barometer,
      TI TPD4E05U06DQAR USB-C ESD array + Diodes SMBJ12A-13-F VBUS TVS, and KEMET
      C0603C225K4PACTU 2.2 µF anode capacitor selected; requirements.md Rev 1.2, decisions §9,
      symbol-pins Rev 0.14; all heights in §4.2 below 10 mm.
- [x] **USER:** §2.b datum confirmed at Rev 0.12b; battery connector EXC-5 location clarified at
      Rev 0.12i; universal USB microSD architecture selected at Rev 0.12c; voice-capable modem
      selected at Rev 0.12e/g and exact B05 order code at Rev 0.12k; display power-cable
      architecture selected at Rev 0.12c.
- [ ] Final placement / cutout clearance: battery body 78 × 65 × 9.5 mm plus connector envelope
      and EXC-5 overhang accounted in the continuous right-open cutout; battery seating decision
      (flush vs recessed) and exact cutout dimensions with swelling/strain-relief clearance.
- [ ] Antenna keep-outs: exact cellular/GNSS paths from selected modem card, LoRa antenna(s), and
      RF clearance around card-edge antennas.
- [ ] Bottom-strip rigidity: mounting-hole placement flanking USB-C and final strip height
      against the 3.31 mm USB-C body and TRRS 4.5 mm jack.
- [ ] Phase 5 final all-part installed-stack table from frozen placement and actual mating
      envelopes; Phase 7 supplied display power-cable housing/mated height, earpiece compression,
      TRRS/USB-C mechanical fit, and full functional/audio tests.

## 6. Resolved / remaining items

Resolved by user (Rev 0.6): cutout near the bottom edge continuing to the right side;
approved outline 118 × 189 mm; all four card connections above the battery area; power band
above the battery connection point with a single upward power flow; buttons right-side
Pixel-style; SD/SIM left side; TRRS jack bottom area.

**Phase 0/G0 closed at Rev 0.12k, Phase 1/G1 closed at Rev 0.13 (updated Rev 0.14), Phase 2/G2
closed at Rev 0.15, Phase 3/G3 closed at Rev 0.16, and Phase 4 schematic review/export/freeze
completed at Rev 0.17 (awaiting user approval to begin Phase 5):** all selected parts,
symbols/footprints and selected-part heights are recorded in `decisions.md` §7–§12,
`symbol-pins.md` Rev 0.16, `phase4-schematic-review.md`, and §4.2 above. The stock-only battery policy, full-load support,
≥3 hours heavy-use target via low-power/software (design goal, not 15 W continuous), cutout fit
≤10 mm, sufficient battery wire length, EXC-5 connector height/clearance, optical/vent exposure of
VCNL4040/BMP581, chassis-mounted vibrator retention, and separate display/case envelopes remain
hard requirements in `requirements.md`.

Remaining for Phase 5 layout freeze: final internal card arrangement and placement; exact cutout
dimensions/clearance from selected pack + connector envelopes; power-band component placement
sizing; bottom-strip rigidity details; antenna keep-outs; complete all-part installed stack;
mechanical/DFM review. Remaining for Phase 7: supplied display power cable/mating housing height,
earpiece compression, TRRS/USB-C/speaker/mic mechanical and acoustic fit, B05 call-audio and
system functional validation.

---

## 7. Phase 5 layout freeze — Rev 5.0 (2026-12-22)

Full coordinate/height/evidence detail is in `phase5-mechanical-audit.md`; this section records the
final layout decisions against the rough-layout plan.

### 7.1 Final board/mechanical placement

- **Board:** 118 × 189 mm, 1.6 mm, 4-layer (F.Cu/In1.Cu/In2.Cu/B.Cu), single right-open battery
  cutout x 18..118, y 102..171 (100 × 69 mm). Five MNT-1 NPTH φ3.2 mm holes: H4 (5,5), H5 (113,5),
  H6 (5,184), H7 (113,184), H8 (108,94) above the cutout.
- **Battery/XT30:** BatterySpace `PL896474H-WR-V1` 78 × 65 × 9.5 mm pack body envelope placed at
  x 38..116, y 104..169 inside the cutout: 20 mm left corridor (x 18..38) for the mating XT30U-F
  plug/cables/strain relief, 2 mm right margin to the open edge, 2 mm top/bottom swelling/assembly
  clearance. AMASS `XT30PW-M20.G.Y` J2 at **(29, 95.5), rot 180°** on the top side at the cutout
  top edge, opening facing the cell/cutout; body x 22.025..35.975, y 88.5..101.8; own height
  8.15 mm, direct stack 9.75 mm ≤ 10 mm (EXC-5). No other copper/components/routing in the cutout.
- **Bottom strip:** USB-C J1 (59,185.3) bottom-centre flush to edge; TRRS J12 (22,180.5) rot90;
  speaker SPK2 (85,180.3) rot90; MEMS mics U31 (97,179.5)/U32 (104,179.5); vibrator M1 (42,180)
  top-side spring pads/no cutout; USB2244 U20 (31.8,175.5) + crystal Y1 (31.5,183.5); PD/charger
  input passives/ESD clustered around J1.
- **Left rail:** nano-SIM J8 (10,113) rot270 and microSD J6 (8.9,153) rot270; both side-accessible
  from the left edge; the central rail gap (y≈118..145) carries the reinforced USB_VBUS/bottom-to-
  top-board routing, with 1.0–1.5 mm supplemental copper added on the left rail and upper path
  (see `phase5-layout-review.md` §5).
- **Power band:** J2 + L1 (48,93), L4 (66,93), L3 (79,92), L2 (90,92), U4 (43,80.8), U13 (68,81),
  U8 (99,92), U9 (79,83.5); power flow converges above the battery cutout and upward into the card
  area. H8 at (108,94) kept clear.
- **Card area (all above battery cutout y<102):** CM5 body envelope x 4..59, y 10..50 with
  J3 (29,13)/J4 (29,47) rot0, centres 34 mm apart per CM5/CM5IO geometry; under-module component
  heights ≤ 2.5 mm. Modem J7 (77,70) rot180 + H2 (77,19) rot180, card shadow x 62..92, y 18..70.
  SSD J5 (105,48) rot180 + H1 (105,19) rot180, card shadow x 94..116, y 18..48. RAK19713 J9
  (55,69.5) rot270, card shadow x 4..55, y 54.5..84.5, **dual latches H3 (8.9,59.45) and H9
  (8.9,83.65)** rot180 (H9 added through Copperpour to complete the dual-latch mechanical support).
- **Right edge above cutout:** four right-angle side-actuated buttons at x=115.9, y=60 (SW3
  vol-up), 71 (SW4 vol-down), 82 (SW1 lock/power), 93 (SW2 boot/recovery). **Phase 6 correction
  (2026-12-24):** rotation corrected from 90° (actuator inward/left) to **-90° (270°)** so the
  side actuators face the right edge (+X); signal pads at x=116.8.
- **Top edge:** display FFC J10 (26,4.4) rot180, display power header J11 (41,2.1) rot180,
  VCNL4040 U17 (49.2,3.0), BMP581 U18 (52.8,3.0), BNO086 U16 (59.5,6.0), earpiece SPK1
  (100.5,3.3).

**Phase 6 corrections (2026-12-24):** the off-board flat-antenna layout now places ANT0–ANT2 as
vertical columns x38–58/60–80/82–102, y87–177 (top feeds), AANI ANT3 top row x0–119,y21–40,
and LoRa x0–110,y59.9–80.9 (left feed at notch). Antennas may lie over the battery cutout region
and avoid all five MNT-1 mounting holes (≥5 mm clearance; min 6 mm at H8/ANT2); residual LoRa
overlap with two J7 socket locating-peg holes is recorded in the Phase 6 documents. Case
design/fabrication is a separate project. See `docs/phase6-mechanical-fit-audit.md` §5 and
`exports/phase6/assembly/antenna-and-case-installation.md`.

### 7.2 Antenna keep-outs and CM5 wireless antenna

- **Modem antenna cable exit (MOD-5):** component-free and all-copper-layer rule-area keep-out
  `MODEM_ANT_CABLE_EXIT` x 62..92, y 0..14.5 -> top PCB edge; modem card far/antenna edge at
  y=18; onboard modem RF connectors satisfy the antenna connection point (no carrier RF connector).
- **RAK19713 antenna cable exit (MSH-1):** component-free and all-copper-layer rule-area keep-out
  `RAK_ANT_CABLE_EXIT` x 0..8, y 62..77 -> left PCB edge; RAK card far/antenna edge at x=4;
  RAK onboard IPEX connectors satisfy the antenna connection point.
- **CM5 wireless antenna:** CM5 body antenna end is the left end (x=4..); the module left-end
  region x 0..18, y 10..50 is component-free. Per CM5 datasheet §4.1.2, an all-copper-layer
  ground-plane cut-out/keepout is applied under the left-end wireless antenna region (minimum
  6.5 × 11 mm, target 8 × 15 mm; actual keep-out in `phase5-layout-review.md` §3) with no ground
  or metal under the antenna; the left-edge location faces the enclosure edge. External CM5 U.FL
  is on the module itself (no carrier connector).
- **BMP581 vent/copper (Phase 5 record; Phase 6 Rev 0.20 supersedes):** `BMP581_UNDER_SENSOR` all-copper-layer rule area x 51.9..53.7,
  y 2.1..3.9; final Phase 6 pour keepout is x 51.78..53.82, y 1.98..4.02 with central 1.16 mm mask opening under U18; no pours/vias beneath the body—only pad landings/radial fan-out tracks remain; open vent path.
- **microSD keepouts:** embedded standard-footprint keepouts converted to board rule areas
  `MICROSD_KEEPOUT_1..5` on F.Cu at J6 (same coordinates transformed by J6's 270° rotation).
- **IMU/magnetic:** BNO086 U16 at (59.5,6.0), clear of motor M1, inductors L1–L4 and high-current
  battery/power paths.

### 7.3 Complete installed-height result

Recomputed from actual placed footprints and vendor heights: governing installed stack is
**RAK19713 in mini-PCIe socket = 9.80 mm** (0.20 mm margin), then XT30 J2 **9.75 mm** (0.25 mm),
CM5 + 1004A1RLF **9.04 mm** (0.96 mm), mini-PCIe latches H3/H9 8.60 mm, M.2 latches H1/H2
7.30 mm, SSD/modem 6.83–7.10/6.90 mm, TRRS 6.10 mm, inductors 5.10/4.70 mm, buttons/M1 5.00 mm,
USB-C 4.91 mm, speakers 4.60 mm, FFC 3.60 mm, power header 4.10 mm, battery body 9.50 mm separate
≤10 mm check, case display body 14.92 mm separate case/chassis check. **All directly installed
carrier hardware ≤ 10.00 mm (DIM-2/DIM-3/EXC-6).** Under-shadow limits enforced: CM5 ≤2.5 mm,
modem/SSD ≤2.5 mm, RAK ≤3.2 mm; no shadow-height violations.

### 7.4 §5 checklist closure

- [x] Final placement / cutout clearance: exact right-open cutout 100 × 69 mm, pack x 38..116/
      y 104..169, left20 mm connector/lead corridor, 2 mm right/vertical margins; XT30 J2 at the
      cutout edge with 9.75 mm stack and full plug/cable clearance.
- [x] Antenna keep-outs: modem top exit x 62..92/y 0..14.5 and RAK left exit x 0..8/y 62..77
      copper/component keepouts; CM5 left-end antenna ground-plane cutout; BMP581 under-sensor
      copper keepout; exact card-edge antenna locations governed by the selected card drawings.
- [x] Bottom-strip rigidity: full-width 18 mm strip, corner MNT holes H6/H7, USB-C four through-hole
      shield slots + flanking bottom-strip structure.
- [x] Phase 5 final all-part installed-stack table from frozen placement and actual mating
      envelopes (see §7.3 and `phase5-mechanical-audit.md`); Phase 7 supplied display power-cable
      housing/mated height, earpiece compression, TRRS/USB-C mechanical fit, and functional tests
      remain as tracked. Remaining Phase 7 items unchanged.

**G5 status: layout/mechanical/DRC evidence recorded in `phase5-layout-review.md` and
`phase5-mechanical-audit.md`; see `decisions.md` §13 and `roadmap.md` for closure.**
