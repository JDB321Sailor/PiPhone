# M1 Vybronics VC1027B200N haptic motor — carrier mounting/retention provision

**Requirement:** HAP-1 requires the carrier vibrator/haptic actuator to have over-current/ESD
protection **and mechanical mounting/retention provisions**, with installed height ≤ DIM-2
(10.00 mm from carrier PCB bottom). **Part:** Vybronics `VC1027B200N` coin ERM, 10.0 mm dia ×
2.7 ±0.1 mm body (3.4 ±0.15 mm reference over spring contacts), 3 V, 80 mA max, 9,000 rpm.
**Footprint:** `piphone:Vybronics_VC1027B200N_contacts` at board (42.0, 180.0) on F.Cu.

## 1. Carrier-side provisions (already in the PCB design)

- Three top-side **ENIG gold-plated** contact pads (no solder paste, no solder, no HASL):
  outer pads tied to `HAPTIC_P` (pin 1), center pad to `HAPTIC_N` (pin 2). Pad geometry matches
  the Vybronics datasheet electric-contact area (5.4 mm overall width, 3.0 mm height, R0.5
  corners).
- The motor requires **no PCB cutout** and sits over the solid PCB top surface; no bottom-side
  protrusion. It is not in the SMT placement file (`assembly/piphone-pos.csv` excludes M1) and is
  **never reflowed**.
- Drive/protection circuitry on the carrier: U33 `DRV2605LDGSR` (3.3 V rail, I2C, EN/IN control)
  and U34 `USBLC6-2SC6` ESD clamps on `HAPTIC_P/N`, routed to CM5.

## 2. Required case/housing pocket and retainer (documented provision for phone assembly)

The motor is held against the PCB by a **non-conductive, non-magnetic retainer pocket/cover**
formed in the PiPhone case/chassis (the case is outside the carrier-PCB fabrication scope;
PiPhone case design and fabrication are a **separate function and separate project** per
2026-12-24 user direction; this provision is specified here as an interface handoff so the
separate case project has an owned, verifiable requirement):

| Feature | Specification |
|---|---|
| Pocket geometry | Cylindrical/rounded pocket centered on M1 (42.0, 180.0), inner diameter **10.4 ±0.1 mm**, with a top pressure pad/bridge over the motor center and at least 3 mm clearance around the pads to avoid pressing the PCB contacts. The case bridge/wall is case-side structure above the motor (not a carrier-BOM part); its thickness/wall height **1.5–2.0 mm** is part of the case enclosure above the motor and must be included in the DIM-6 case envelope, not the carrier top-side stack |
| Spring compression | Motor body 2.7 ±0.1 mm; uncompressed reference contact height **3.4 ±0.15 mm** above PCB top. The retainer must hold the motor so the spring contacts compress **0.50 ±0.15 mm** against the gold pads → installed motor/contact height **2.90 mm nominal above PCB top** (independent worst-case 3.20 mm; not 2.2 mm), i.e. **4.50 mm nominal from PCB bottom** (worst-case 4.80 mm). Nominal carrier stack 1.6 + 2.90 = 4.50 mm; independent worst-case tolerance stack 1.6 + 3.55 + 0.15 = **5.30 mm** (adopted worst-case DIM-2 envelope; earlier 5.15 mm design target superseded), still far below 10.00 mm |
| Retainer / attachment | Either (a) a snap/ultrasonic/heat-stake or screw-retained pocket in the case pressing a **silicone/POM pad** onto the motor lid (non-magnetic, no ferrous screw directly over the motor and no magnet near BNO086), or (b) a **die-cut 3M 468MP/VHB non-conductive retainer ring/film** bonded to the PCB around the motor with a central pressure pad; do not glue the contact pads or spring contacts. If a PCB-bonded retainer is used, its non-conductive film thickness is included in the ≤5.30 mm worst-case M1 envelope below and it must not contact the gold pads |
| Retention force | ≥**0.5 N** axial preload on the motor lid (datasheet spring contact compression target), no metal-to-metal contact, motor unable to lift or rotate under phone handling; verify in Phase 7 drop/vibration and haptic run-in |
| Height | Installed M1 carrier stack nominal 4.50 mm from PCB bottom; **worst-case tolerance envelope 5.30 mm** including film/retainer (earlier 5.15 mm target superseded), still well below 10.00 mm DIM-2. Case bridge/wall above motor is outside the carrier stack but counts in DIM-6 case envelope; well below the 10.00 mm DIM-2 hard limit |
| Material | Case/retainer must be non-conductive, non-ferrous (or with non-magnetic fasteners) and should not attract the motor or block the BNO086 magnetometer; maintain BNO086 axis/magnetic keep-out per `docs/rough-layout.md` |

## 3. Installation and inspection steps

1. Clean the three ENIG pads (IPA; flux-free); inspect for no solder, no scratches, no paste.
2. Place the motor centered on the pads with its spring-contact side down; confirm the outer
   contact springs land on the two outer pads and the center contact on the center pad (no
   polarity mark on the motor; circuit polarity is assigned by the pad net tie; either
   orientation of the symmetric contact pattern is acceptable as long as all three contacts are
   correctly seated).
3. Seat the case pocket/retainer or PCB-bonded retainer ring to achieve the specified spring
   compression; do not apply lateral force to the contacts and do not touch the motor shaft/lid
   with metal tools.
4. Inspect: motor is flat and centered, all three contacts seated, retainer secure, no contact
   with nearby components, no interference with battery cutout or J2 leads; record the actual
   installed height (caliper/Gauge) in the traveler.

## 4. Verification status

- Design-level pad finish/paste/retention specification: defined by this document and the PCB
  package (ENIG specified; M1 pads have no F.Paste; M1 excluded from placement file).
- Physical case-pocket fit, spring compression/retention force, installed height, and haptic
  functional/ESD testing are **Phase 7 hardware verification items (unavailable)**; no physical
  case or assembled phone exists in this repository.
- **Ownership/acceptance limitation:** the carrier PCB provides the gold contact pads and driver/
  protection circuitry only; it does **not** include a BOM-owned retainer part on the carrier.
  Retention is a controlled case-supplied interface specified in §2. The second and third independent audits
  noted that this external-retainer approach requires explicit user acceptance (or a future
  carrier-integrated/BOM-owned retainer); user acceptance has **not** been recorded, so HAP-1
  physical retention remains partial/open pending Phase 7 and user disposition.
