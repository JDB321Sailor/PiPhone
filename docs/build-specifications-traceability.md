# Original build specifications — incorporation verification

**Date:** 2026-12-23 · **Status:** Verified complete; original source text removed after mapping.
**Hard-requirements source of truth:** `requirements.md` **Rev 1.5** (current; the cleanup mapping
was verified against Rev 1.4, and Rev 1.5 adds only the user-approved 2026-12-23 DIM-4 exception
for two R3 antenna cable-relief edge notches).

The original `piphone build specifications.txt` was read line-by-line against `requirements.md`
Rev 1.4 and the project markdown records (`decisions.md`, `rough-layout.md`,
`phase4-schematic-review.md`, `phase5-layout-review.md`, `phase5-mechanical-audit.md`,
`symbol-pins.md`, and `roadmap.md`). Every section has a traceable home; no requirement from the
original text was lost. Later user-authorized clarifications and exceptions are recorded in
`requirements.md` §11 and supersede older wording where they conflict.

| Original section | Original intent | Incorporated requirement(s) / record |
|---|---|---|
| Overall goal | Use a Raspberry Pi CM5 as a drop-in processor board for a cellular phone; carrier PCB terminology | `requirements.md` scope/PLT-1..2, MOD/MSH, PWR architecture; `README.md`; `decisions.md` §7–§13 |
| §0 | Use M.2 or mini-PCIe slots for cellular and Meshtastic cards; carrier PCB name | MOD-1, MSH-1, STO-1; `decisions.md` §11.4–11.6; `symbol-pins.md` §5–§6 |
| §0.a | Carrier PCB terminology | Used throughout `requirements.md`, `decisions.md`, `rough-layout.md`, `phase5-layout-review.md`, and `README.md` |
| §1 | Official Raspberry Pi CM5, 4 GB or 8 GB, cannot deviate | PLT-1 (explicitly non-deviable), DIM-1/DIM-2, SEL-1 |
| §1.a | Support eMMC-equipped and eMMC-less CM5 variants | PLT-1, STO-2, STO-3 (USB microSD on both variants), EXC-9 |
| §1.b | Use “compute module”/CM5 terminology | Used throughout requirements and records; `phase5-mechanical-audit.md` height audit |
| §2 | One single carrier PCB with all necessary connection points | PLT-2; single board `piphone.kicad_pcb` |
| §2.a | All connection points on the top side | PLT-3 with approved PLT-4/EXC-5 exceptions; `phase5-placement-audit.json` all 338 components F.Cu; `phase5-mechanical-audit.md` §1/§3 |
| §2.b | Total installed PCB + hardware ≤10 mm hard limit | DIM-2, DIM-3, EXC-6; `phase5-mechanical-audit.md` §4; `rough-layout.md` §4/§7.3 |
| §2.b.i | Connector/interface heights counted in stack | DIM-3, EXC-6; complete installed stack table in `phase5-mechanical-audit.md` §4 |
| §2.c | Three side-reachable buttons: volume up, volume down, lock/power | BTN-1; `decisions.md` §11.7/§14; `phase5-mechanical-audit.md` §3 right-edge SW1–SW4 (extra recovery button); Phase 6 2026-12-24 corrected rot90→-90° (270°) so side actuators face right edge; separate case side buttons (case project) |
| §3.a | Official 7-inch Raspberry Pi Touch Display 2 connector; touch must function | DSP-1..5, CM5-5, EXC-7; J10 FFC + J11 display power; `decisions.md` §11.7; `phase5-mechanical-audit.md` §3 |
| §3.b | microSD and SIM slots reachable from side | STO-3, STO-4, EXC-9; `phase5-mechanical-audit.md` §3 left-rail J8/J6; `phase5-layout-review.md` §7 |
| §3.c | Bottom battery connector; full power management/control and protection as if pack unprotected | BAT-1..8, PWR-9..16, EXC-5 (approved top-side cutout-edge connector), EXC-10; `decisions.md` §10–§11.4; `phase5-mechanical-audit.md` §2–§3 |
| §3.d | USB-C port at bottom middle | USB-1..5, EXC-8; J1 at (59,185.3); `phase5-mechanical-audit.md` §3 |
| §3.e | Only one continuous battery cutout; MIKROE-4475 reference area/connector | DIM-4, DIM-5, EXC-4 (selected stock pack governs; MIKROE reference-only); `phase5-mechanical-audit.md` §1–§2; `phase5-layout-review.md` §3/§8 |
| §3.f | M.2 2230 slot detectable by CM5 | STO-1, CM5-4; J5 slot; `decisions.md` §11.6 |
| §3.f.i | Boot from CM5 eMMC when present, else bootable M.2 drive | STO-2; `decisions.md` §11.6; Phase 7 boot test tracked in `roadmap.md` |
| §3.f.ii | M.2 drive as secondary drive when booting from CM5 eMMC | STO-2; `decisions.md` §11.6; Phase 7 verification tracked |
| §4.a | Settle specific cellular modem before schematic | MOD-1..6, EXC-1/EXC-11, SEL-1; SIM8260G-M2 selection and records in `decisions.md` §7/§11.4; `symbol-pins.md` |
| §4.b | Settle specific Meshtastic module | MSH-1, EXC-2; RAK19713 selection in `decisions.md` §7/§11.6; `symbol-pins.md` |
| §4.c | Settle buttons before schematic | BTN-1, SEL-1; E-Switch TL3340AF160QG selection in `decisions.md` §7/§11.7 |
| §5.a | Maintain `changelog.md`, newest-first summary + changes | `changelog.md` maintained per this format through Rev 0.19; folder structure rule in `README.md` and `changelog.md` |
| §5.b / §5.b.i | Decide major components using criteria in strict order: DigiKey stock → height → reviews/docs → power/size | SEL-1 (a)–(d) exact strict order; decisions and selections in `decisions.md` §7–§11; exceptions in requirements §11 |
| §5.b.ii | Goal: available, height-compliant, documented, low-power/effective | SEL-1, SEL-2, SEL-3; `decisions.md` §7–§11; `phase5-mechanical-audit.md` §4 |
| §5.b.iii | Reject poor choices: high power, poor docs, overly large | SEL-1/SEL-2, PWR-1/PWR-6, DIM-2; rejected alternatives recorded in `decisions.md` §7–§11 |
| §5.c | Rough layout + height confirmation before full schematic | `rough-layout.md` (now Rev 5.0 §7 with final layout/height record); `phase5-mechanical-audit.md`; `phase4-schematic-review.md` §4.2 |
| §5.d | Full schematic design after rough layout/height confirmation | `docs/phase4-schematic-review.md`; frozen Rev 0.17 plus versioned Rev 0.18 deltas in `docs/symbol-pins.md` §10; `schematics/` hierarchy verified by final ERC/netlist |
| §5.e | Create carrier PCB after schematic complete | `phase5-layout-review.md`; root `piphone.kicad_pcb`; `phase5-mechanical-audit.md`; `evidence/phase5/` and `exports/phase5/`; `changelog.md` Rev 0.18 |
| §5.f | Independent audit with a child process having no prior context except project documentation | `docs/roadmap.md` Phase 6 items 1–5 and G6; fresh-context audit and closure recorded in `docs/phase6-manufacturing-review.md` §10; Phase 6 evidence in `exports/phase6/` and `evidence/phase6/` |
| §6 | All code-like comments/documentation belong in markdown files, never in schematic/PCB design files | SEL-5; all project documentation is in markdown files; no design comments added to KiCad source files |

**Verification result:** all original sections §§0–6 and the overall goal are represented in
`requirements.md` and/or the authoritative project records above. `requirements.md` was not
modified during the original verification/cleanup; it was later updated to Rev 1.5 with explicit
user approval for the DIM-4 two-notch exception, and the mapping above includes the Phase 6
independent-audit record. The original `piphone build specifications.txt` was deleted after the
mapping was recorded.
