# PiPhone — CM5 Cellular Phone Carrier PCB

PiPhone is an open hardware project to turn a **Raspberry Pi Compute Module 5 (CM5)** into a
complete cellular phone. The heart of the project is a single custom **carrier PCB** that
integrates the compute module, an M.2 cellular modem, a mini-PCIe Meshtastic card, an M.2 2230
NVMe drive, the official Raspberry Pi Touch Display 2 interface, USB-C power/data, battery
charging and protection, audio, side buttons, microSD/SIM, haptics, and sensors into one
pocket-sized phone platform.

The design is guided by hard requirements in [`requirements.md`](requirements.md), including a
**≤10.00 mm installed height limit**, a single right-open battery cutout, top-side connection
points, and full carrier-side battery protection. The original build specification has been
verified line-by-line and consolidated into the project documentation; see
[`docs/build-specifications-traceability.md`](docs/build-specifications-traceability.md).

![PiPhone carrier PCB — 3D top view](images/piphone-3d-top.png)

![PiPhone carrier PCB — 3D bottom view](images/piphone-3d-bottom.png)

## Current status at a glance

- **Phase 5 complete — G5 satisfied 2026-12-22 at design record Rev 0.18; repository cleanup and
  documentation at Rev 0.19 (2026-12-23)** (Phase 6 independent audit not yet started; no parts
  ordered and no fabrication performed).
- **Board:** 118 × 189 mm, 1.6 mm, four copper layers (F.Cu/In1.Cu/In2.Cu/B.Cu), 343 footprints
  (338 schematic components + 5 MNT-1 mounting holes), 462 nets, 5,696 track segments, 930 vias,
  21 zones, one continuous 100 × 69 mm battery cutout.
- **Verification:** final DRC **0 errors / 0 unconnected**; final ERC **0 errors / 9 reviewed
  benign rail-alias warnings**; governing installed stack **9.80 mm** (RAK19713) and XT30
  **9.75 mm**; battery body 9.50 mm separate.
- **Highlights:** CM5 4/8 GB eMMC/Lite support; SIM8260G-M2 cellular modem; RAK19713 Meshtastic
  card; M.2 2230 storage; official 7-inch Touch Display 2 DSI/touch + power interface; USB-C PD
  sink/charger/host power path; carrier-side battery protection; top-side XT30 at the battery
  cutout edge; reinforced high-current battery/USB/+5 V/modem copper and thermal provisions.
- **Evidence and exports:** see [`docs/phase5-layout-review.md`](docs/phase5-layout-review.md),
  [`docs/phase5-mechanical-audit.md`](docs/phase5-mechanical-audit.md),
  [`evidence/phase5/phase5-placement-audit.json`](evidence/phase5/phase5-placement-audit.json),
  and [`exports/phase5/`](exports/phase5/).

## Project folder structure

The repository is intentionally organized so that the landing page, requirements, final PCB,
source schematics, documentation, fabrication/review exports, and audit evidence are easy to
find.

```text
PiPhone/
├── README.md                         # This project landing page
├── changelog.md                      # All major milestones and revision changes (newest first)
├── requirements.md                   # Hard requirements — source of truth
├── license                           # Apache License 2.0 full text
├── piphone.kicad_pcb                 # Master final PCB design file (open directly in KiCad)
├── images/                           # Pictures used by the landing page
│   ├── piphone-3d-top.png
│   └── piphone-3d-bottom.png
├── docs/                             # Design records, reviews, roadmap, and traceability
│   ├── decisions.md
│   ├── roadmap.md
│   ├── rough-layout.md
│   ├── symbol-pins.md
│   ├── phase4-schematic-review.md
│   ├── phase5-layout-review.md
│   ├── phase5-mechanical-audit.md
│   └── build-specifications-traceability.md
├── schematics/                       # KiCad schematic project, sheets, and project libraries
│   ├── piphone.kicad_pro             # Open this for the complete KiCad project
│   ├── piphone.kicad_prl
│   ├── piphone.kicad_sch             # Root schematic; child sheets beside it
│   ├── audio.kicad_sch, cm5.kicad_sch, display.kicad_sch,
│   │   meshtastic.kicad_sch, modem_5g.kicad_sch, power.kicad_sch,
│   │   storage.kicad_sch, usb_data.kicad_sch
│   ├── piphone.kicad_pcb -> ../piphone.kicad_pcb   # Relative link to the root final PCB
│   ├── piphone.kicad_sym, piphone.pretty/          # Project symbol/footprint libraries
│   ├── fp-lib-table, sym-lib-table
│   └── .history/                     # KiCad local history metadata
├── exports/
│   └── phase5/                       # Final Phase 5 review/manufacturing outputs
│       ├── 2d/                       # Front/back SVG plots
│       ├── 3d/                       # STEP model and 3D renders
│       ├── gerbers/                  # Gerbers + PTH/NPTH Excellon drill + job file
│       └── review/                   # DRC/ERC JSON, BOM, netlist, placement CSV, copper PDF
└── evidence/
    ├── phase2/                       # Phase 2 ERC/netlist evidence
    ├── phase3/                       # Phase 3 ERC/netlist evidence
    ├── phase4/                       # Phase 4 ERC/BOM/netlist/review/readability evidence
    └── phase5/                       # Phase 5 placement audit
└── piphone-software                  # PiPhone Software from original fork by David Hunt
    ├── docs                          # Documents for software from fork by David Hunt
    └── icons                         # Icons used in software from fork by David Hunt
```

### Folder-structure rules

To keep the project orderly for new users and automated tools:

1. **Root files are limited to** `README.md`, `changelog.md`, `requirements.md`, `license`,
   `piphone.kicad_pcb` (the single master final PCB design file), and landing-page images in
   `images/`. No other loose files belong in the repository root.
2. **Documentation:** all remaining project markdown records live in `docs/`.
3. **KiCad source project:** all schematics, the project file, project libraries, and library
   tables live in `schematics/`; the root `piphone.kicad_pcb` is linked into that project.
4. **Outputs and evidence:** generated review/manufacturing files live under `exports/` by phase;
   audit data, BOMs, and netlists live under `evidence/` by phase.
5. **Changes:** every change must be recorded at the top of [`changelog.md`](changelog.md) with a
   brief summary, date/revision, and list of changes. Update the relevant docs and add a note in
   the PR when files move or a new folder is introduced.

## Where the final PCB design lives

- **Final PCB file:** [`piphone.kicad_pcb`](piphone.kicad_pcb) in the repository root. Open this
  directly in KiCad (KiCad 10 or newer recommended) to view the finished carrier PCB.
- **Complete KiCad project:** [`schematics/piphone.kicad_pro`](schematics/piphone.kicad_pro).
  This opens the full schematic hierarchy, project netclasses/rules, libraries, and PCB. The
  `schematics/piphone.kicad_pcb` relative symlink points to the root `piphone.kicad_pcb`, so both
  paths share the exact same final board file. Use the complete project when viewing or editing
  schematics, running project-rule DRC/ERC, or navigating between schematic and PCB.

> **Opening tip:** On Linux/macOS a `git clone` preserves the relative symlink automatically.
> If you download a zip that strips symlinks, or use Windows without symlink support, open the
> root `piphone.kicad_pcb` directly, or recreate the project link from the repository root:
> `ln -sf ../piphone.kicad_pcb schematics/piphone.kicad_pcb` (or copy the file if needed).
> Opening the root PCB standalone displays the final layout; open `schematics/piphone.kicad_pro`
> for the project-configured DRC/ERC and full schematic-to-PCB cross-probing.

## How to pull and use a local copy

```bash
# Clone the repository (replace with your fork/remote URL when available)
git clone <repository-url> PiPhone
cd PiPhone

# Open the complete KiCad project
#   schematics/piphone.kicad_pro
# or open the final board directly
#   piphone.kicad_pcb
```

No build step or external toolchain is required to open the design. The project uses KiCad 10+
file formats and project-local libraries under `schematics/`; standard KiCad symbol and footprint
libraries are resolved from the local KiCad installation. For review without KiCad, browse the
3D renders in [`images/`](images/), the 2D/STEP outputs in [`exports/phase5/`](exports/phase5/),
and the verification records in [`docs/`](docs/).

- **To pull updates on an existing copy:** `git pull --ff-only` (or update your fork/branch as
  usual). Re-open the KiCad project after pulling if schematic/library files changed.
- **To preserve a personal copy:** make a branch or fork, or archive the whole directory; keep
  the root and `schematics/` relative layout together so the KiCad project remains linked.
- **Do not order fabrication or parts** from a working copy without completing Phase 6 release
  checks and obtaining user approval.

## How to view the current project state

1. Look at the landing-page 3D renders above, or open [`images/`](images/) for the full-size
   top/bottom views.
2. Open [`schematics/piphone.kicad_pro`](schematics/piphone.kicad_pro) in KiCad for the full
   design, or [`piphone.kicad_pcb`](piphone.kicad_pcb) for the final PCB alone.
3. Read [`docs/roadmap.md`](docs/roadmap.md) for phase/gate status, and
   [`changelog.md`](changelog.md) for the complete revision history.
4. Review final verification and design evidence in
   [`docs/phase5-layout-review.md`](docs/phase5-layout-review.md),
   [`docs/phase5-mechanical-audit.md`](docs/phase5-mechanical-audit.md), and
   [`exports/phase5/review/`](exports/phase5/review/).

## Contributing

### Hard-requirements rule (all contributors and AI)

> **`requirements.md` is where all hard requirements for the PiPhone project live. Under no
> circumstances and for no reason whatsoever may `requirements.md` be changed or modified
> without direct approval from the user. A user approval to change or modify `requirements.md`
> permits that modification; however, the modified `requirements.md`—before and after fixing
> issues or providing conflict resolution—still remains the hard requirements for the project.**

**AI contributors and agents:** You must read `requirements.md` in full and strictly follow it
before taking any action in this repository. Do not modify `requirements.md` without explicit
direct user approval. Do not relax a hard limit, override an approved exception, or treat a
missing check/evidence item as a pass. Use the requirement IDs for traceability in any proposed
change, and record design changes in `changelog.md` and the relevant `docs/` record.

### Engineering and documentation expectations

- Keep the folder structure above intact; put new files in the appropriate existing subfolder.
- Every meaningful change gets a new entry at the top of [`changelog.md`](changelog.md) with a
  concise summary followed by the list of changes from the previous revision.
- Do not hand-edit KiCad source files as text. Make schematic/PCB/library edits through KiCad 10
  or the project's Copperpour MCP workflow, preserve UUIDs/connectivity, and re-verify by
  reopening the project and running ERC/DRC plus relevant exports.
- Include verification evidence with PCB or schematic changes: ERC/DRC result summaries, updated
  exports when applicable, and a brief note on files moved or links repaired.
- Do not add carrier indicator LEDs or deviate from `requirements.md` hard limits without user
  approval recorded in `requirements.md` and `changelog.md`.

### Issue submission guidelines

Use GitHub Issues for bugs, documentation gaps, and proposed enhancements:

1. **Search first** for an existing issue or discussion to avoid duplicates.
2. Use a **clear, specific title** (for example, `DRC: clearance warning near U9 BUCK_SW` or
   `Docs: clarify XT30 cutout clearance`).
3. Describe the **context and environment**: project revision from `changelog.md` or board
   SHA/Rev, KiCad version, OS, and the file/folder involved.
4. Provide **steps to reproduce**, **expected behavior**, and **actual behavior** (including
   exact tool/ERC/DRC messages, requirement ID if applicable, and screenshots or layer plots
   where helpful).
5. For hardware/PCB issues, include the **exact reference/designator, coordinates or file
   path**, and whether the issue is electrical, mechanical, documentation, or manufacturing
   evidence.
6. Keep attachments focused; do not include secrets or huge binary dumps. Maintainers may ask
   for the relevant export or minimal reproduction.
7. Use labels/severity when available (e.g., `bug`, `documentation`, `requirements`,
   `mechanical`, `drc`, `enhancement`, `question`). Security or safety-related concerns should
   be flagged clearly and, where appropriate, reported privately to the maintainers rather than
   disclosed publicly before triage.

### Pull request guidelines

1. **Fork and branch:** create a topic branch from the default branch with a descriptive name
   (e.g., `fix/cutout-doc-links`, `docs/phase6-traceability`). Do not commit directly to main.
2. **Keep changes focused:** one logical change per PR; avoid unrelated formatting or file moves.
   Preserve the repository folder structure unless the PR explicitly proposes and documents a
   structure change.
3. **Reference the issue:** link the related issue (`Fixes #123` or `Refs #123`) and explain the
   problem, approach, and any requirement ID affected.
4. **Requirements control:** never modify `requirements.md` in a PR without direct user approval
   attached to the change; if approved, include the approval record and synchronized
   `changelog.md` entry. The modified file remains the hard-requirements baseline.
5. **Verification:** state what you ran and include evidence—ERC/DRC results (errors, warnings,
   unconnected items), relevant exports or images, and confirmation that the KiCad project opens
   from `schematics/piphone.kicad_pro` and the root PCB link/path is intact.
6. **Documentation/changelog:** update affected `docs/` records and add a top entry in
   `changelog.md`. If files move, fix links/references and note the move.
7. **Review checklist for reviewers:** hard requirements respected; folder rules intact; KiCad
   source integrity preserved; ERC/DRC/evidence included; changelog updated; no secrets or
   generated junk committed; no fabrication/order implied without approval.
8. **Merge:** squash or rebase to keep history readable; do not merge with unresolved review
   comments or failing required checks.

## Status note

This repository currently records a completed Phase 5 design at Rev 0.18 (2026-12-22). Phase 6
independent audit and manufacturing release are still pending; no parts have been ordered and no
fabrication has been performed.

## License

This project is licensed under the **Apache License, Version 2.0**. The full license text is
located in the root directory of this repository in the [`license`](license) file. You may also
obtain a copy of the License at <https://www.apache.org/licenses/LICENSE-2.0>.
