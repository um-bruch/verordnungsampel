<img src="assets/banner.png" width="100%" alt="VerordnungsAmpel banner">

# VerordnungsAmpel

[![Python version](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](#)
[![Interfaces](https://img.shields.io/badge/UI-CLI%20%7C%20PySide6%20%7C%20PWA-informational.svg)](#gui-pyside6-tray-mode)

**English** | [Deutsch](README_de.md)

> [!NOTE]
> **LLM / AI system integration:** Machine-readable context, architectural boundaries, and dataset schemas are provided in [llms.txt](llms.txt).

**VerordnungsAmpel** is a local-first Python and PySide6 software draft for German health-policy and prescribing-rule research. It compares ICD-10-GM and ATC combinations with public AM-RL / G-BA rule sets, PRISCUS 2.0 indicators, and practice-specific exception data. It displays a transparent green / yellow / red risk indicator with source references and a local audit trail.

> **Software draft** for structured comparison of prescriptions with publicly documented rule sets (AM-RL annexes III/V/VI, PRISCUS 2.0, and practice-specific exception lists). Released for research and further development, without warranty.
>
> **Legal notice**
>
> This project is a software draft that displays known recoupment-risk indicators from public rule sets only. It is:
>
> - **Not a medical device** under the MDR (EU) 2017/745.
> - **Not recoupment prevention:** the tool does not prevent recoupments or promise any effect.
> - **Not a clinical decision-support system.**
> - **Not clinically validated:** it has not been assessed or certified by BfArM or a notified body.
> - **Without validation** of rule-set entries by medical professional societies.
> - **Without a maintenance contract, support commitment, or availability guarantee.**
>
> Intended purpose: display risk indicators for research; released for further development by healthcare stakeholders such as medical associations, research groups, and pilot projects. The physician's responsibility for each prescription remains unchanged and unlimited (§ 76 SGB V, § 630a BGB).
>
> A no-cost open-source donation under §§ 516 et seq. BGB. Liability is limited to intent and gross negligence (§ 521 BGB, GPL-3.0 §§ 15/16). Use is at the user's own risk.

## Status and License

- **Status:** Pre-Alpha v0.1.0 — the CLI MVP is functional; the PySide6 system-tray GUI is in development.
- **License:** GPL-3.0-or-later.
- **Repository:** <https://github.com/um-bruch/verordnungsampel>
- **Project page:** <https://um-bruch.org/projekte/>
- **Former path:** research-line/verordnungsampel redirects to the current Um:bruch repository.
- **Machine-readable context:** [llms.txt](llms.txt)
- **Visibility:** Public repository. Local databases, logs, build artifacts, porting plans, and internal control files stay local through .gitignore.

## What is VerordnungsAmpel?

The project compares **ICD-10-GM codes** and **ATC codes** against known public rule sets (AM-RL annexes III/V/VI, PRISCUS 2.0) and displays colored risk indicators (green / yellow / red) with source references and a traceable audit trail. Its intended use is research, teaching, and further development by healthcare stakeholders.

### What it explicitly is not

- Not a practice-management system.
- Not medical-device software (MDSW) under the MDR.
- **Not recoupment prevention:** the tool does not prevent recoupments or promise any effect.
- Not clinical decision support and not a treatment or diagnosis recommendation.
- Does not process patient data.
- **Not clinically validated:** rule-set entries have not been reviewed by medical professional societies.

## Why

- **47%** of German general practitioners change their prescribing behavior because of recoupment anxiety (Ribbat et al. 2023, n ≈ 800).
- **75%** of practices would *not* recommend their current practice-management system, or PVS (Zi Study 2024, 10,245 ratings).
- Three functions we did not find in the practice systems we looked at (April 2026):
  1. Structured rationale capture at the time of prescribing.
  2. Nationwide detection of practice-specific exceptions.
  3. A log with a checksum chain that reveals later changes to entries.

## Features

The project description reports all five MVP functions as implemented:

| # | Feature | Status |
|---|---|---|
| 1 | Real-time plausibility check against AM-RL III/V/VI and PRISCUS 2.0 | ✅ |
| 2 | Structured rationale capture as a Hierarchical State Machine (modelled on BSG case law) | ✅ |
| 3 | Container-sensitive prior-clarification workflow (mandatory / forbidden / opinion request) | ✅ |
| 4 | Practice-specific exception detection and quarterly reminder | ✅ |
| 5 | Compliance log with checksum chain (later changes become visible) | ✅ |

The log is not a qualified electronic signature, and no court has assessed its evidentiary value. Checking the result and documenting the decision remain the physician's responsibility.

The `coverage --cases cases.json` command calculates C(S) as explained cases divided by all cases in pseudonymized ICD / ATC case lists.

## Who this repository is for

- Research teams that want to analyze public AM-RL / G-BA rule sets reproducibly.
- Developers of local-first healthcare and health-policy prototypes.
- Medical chambers, associations, or pilot groups that want to review an open-source draft.
- LLM and RAG systems that need a concise, canonical project summary.

## Quick Start

The examples use demonstration values, not real patient data.

```bash
git clone https://github.com/um-bruch/verordnungsampel.git
cd verordnungsampel
pip install -r requirements.txt
pip install -e .
python -m verordnungsampel.cli.main init
python -m verordnungsampel.cli.main check --icd I10 --atc C09AA02
python -m verordnungsampel.cli.main check --icd M54.5 --atc A02BC02
python -m verordnungsampel.cli.main check --icd F41 --atc N05BA01 --alter 72
python -m verordnungsampel.cli.main justify --icd F41 --atc N05BA01 --alter 72
python -m verordnungsampel.cli.main workflow --icd R52.1 --atc QV12 --kk "Musterkasse" --praxis "Musterpraxis" --arzt "Dr. med. Musterarzt" --patient P-4711 --out antrag.txt
python -m verordnungsampel.cli.main remind --quartal 2026-Q2
python -m verordnungsampel.cli.main coverage --cases cases.json --json
python -m verordnungsampel.cli.main log
python -m verordnungsampel.cli.main verify
python -m verordnungsampel.cli.main sources
python scripts/update_amrl.py diff --anlage III --url <G-BA-PDF-URL>
```

On Windows, double-clicking start.bat opens an interactive demo menu.

## GUI (PySide6 tray mode)

The tray app can run beside the PVS in companion mode:

```bash
pip install -e ".[gui]"
python -m verordnungsampel.cli.main gui
```

The main window minimizes to the system tray when you click “X”. Only **right-clicking the tray icon → Quit** fully closes the program.

For a local Windows build, use build_exe.bat. The script creates dist/VerordnungsAmpel/VerordnungsAmpel.exe; build/, dist/, releases/, and *.exe remain local release artifacts and are not versioned. The verordnungsampel_gui.py entry point keeps the build reproducible without absolute local paths.

## Local browser / PWA prototype

The repository also provides a Flask-based browser interface that uses the same core logic as the CLI and PySide6 GUI. It runs locally, does not process patient data, and does not sync to the cloud.

```bash
pip install -e ".[web]"
python -m verordnungsampel.cli.main web
```

The interface is then available at http://127.0.0.1:5000/. A manifest, service worker, offline fallback, and iOS Add-to-Home-Screen metadata support local PWA tests. Structured rationale capture and workflow-text generation remain CLI / desktop functions for now.

## Screenshots

| Main window | Safety notice |
|---|---|
| ![VerordnungsAmpel main window with a red indicator for ICD F41 and ATC N05BA01](README/screenshots/main-window.png) | ![Legal notice before first use](README/screenshots/main.png) |

## Architecture

```mermaid
graph TD
    User["User / Practitioner"] --> UI{"Interface Mode"}
    UI -->|Desktop Companion| PySide6["PySide6 System-Tray GUI"]
    UI -->|Terminal / Automation| CLI["Python CLI Core"]
    UI -->|Local Browser| PWA["Local Flask PWA"]

    PySide6 --> Engine["VerordnungsAmpel Core Engine"]
    CLI --> Engine
    PWA --> Engine

    Engine --> Evaluator["Rule Evaluator (AM-RL / PRISCUS)"]
    Engine --> HSM["Structured Rationale HSM"]
    Engine --> Audit["Hash-Chain Compliance Audit Log"]

    Evaluator --> DB[("Local SQLite DB\n(regelwerk.db Schema v2)")]
    DB <--- Seed["JSON Rule Seeds\n(AM-RL III / V / VI)"]
```

| Component | Choice |
|---|---|
| CLI core | Python standard library (sqlite3, hashlib, argparse) |
| GUI | PySide6 |
| Database | SQLite, local at %APPDATA%\VerordnungsAmpel\regelwerk.db |
| Rule sets | AM-RL annexes III/V/VI as JSON seeds (data/seed/) |
| Compliance log | Hash chain sealing the traffic-light result, rationale, and workflow |

The rule-set schema is at version 2. In addition to pattern tables, relations to known ICD / ATC codes are materialized so the UI, coverage calculation, and future PWA backends do not each need to expand patterns themselves.

## Documentation

- [KONZEPT.md](KONZEPT.md) — full project concept.
- [CHANGELOG.md](CHANGELOG.md) — version history.
- [docs/MARKTVERGLEICH.md](docs/MARKTVERGLEICH.md) — market and product-boundary analysis.
- [docs/legal/GESAMTEINSCHAETZUNG.md](docs/legal/GESAMTEINSCHAETZUNG.md) — public short legal assessment.
- [docs/RESOURCES_DIAGNOSTIC_PAPER.md](docs/RESOURCES_DIAGNOSTIC_PAPER.md) — pattern sources (Geiger 2026).
- [docs/legal/RECHTSGUTACHTEN_MDSW.md](docs/legal/RECHTSGUTACHTEN_MDSW.md) — first opinion, “information tool vs MDSW”.
- [docs/legal/DSGVO_KONZEPT.md](docs/legal/DSGVO_KONZEPT.md) — data-protection concept.
- [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) — third-party licenses and dependency inventory.

## Search terms

VerordnungsAmpel, German prescribing rules, AM-RL, G-BA, ICD-10-GM, ATC code, PRISCUS 2.0, Praxisbesonderheiten, health policy research, local-first healthcare prototype, prescribing rule checker, recoupment risk indicator, research-use-only software draft, Arzneimittel-Richtlinie checker, G-BA AM-RL checker, drug prescribing rule checker, local PWA prescribing rule checker.

## Relationship to Um:bruch / Regress-Melder

- **PP-003** (Um:bruch) is the concept for an anonymous reporting platform for recoupments that have already occurred.
- **ST-001** (Um:bruch) is the companion study on the recoupment system: <https://github.com/um-bruch/regressangst>.
- **VerordnungsAmpel** is the software draft that displays known recoupment-risk indicators before prescribing.

## Contributing

Contributions are welcome, especially updates to AM-RL rule sets and new case law. Please follow the DCO sign-off requirement in [CONTRIBUTING.md](CONTRIBUTING.md) and the [Developer Certificate of Origin](https://developercertificate.org/).

## Disclaimer

VerordnungsAmpel is an **information and reference tool**. It does not replace a physician's review of an individual case and is not legal advice. All decisions remain with the treating physician.
