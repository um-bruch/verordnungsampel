<img src="assets/banner.png" width="100%" alt="VerordnungsAmpel-Banner">

# VerordnungsAmpel

[![Python-Version](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![Lizenz: GPL v3](https://img.shields.io/badge/Lizenz-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Plattform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)](#)
[![Oberflächen](https://img.shields.io/badge/UI-CLI%20%7C%20PySide6%20%7C%20PWA-informational.svg)](#gui-pyside6-tray-modus)

[English](README.md) | **Deutsch**

> [!NOTE]
> **LLM- / KI-Systemintegration:** Maschinenlesbarer Kontext, Architekturgrenzen und Datenschemata stehen in [llms.txt](llms.txt).

**VerordnungsAmpel** ist ein local-first Softwareentwurf auf Basis von Python und PySide6 für die deutsche Gesundheitspolitik- und Verordnungsforschung. Er vergleicht ICD-10-GM- und ATC-Kombinationen mit öffentlichen AM-RL-/G-BA-Regelwerken, PRISCUS-2.0-Indikatoren und praxisbezogenen Ausnahmedaten. Das Ergebnis ist ein transparenter Risikoindikator in Grün, Gelb oder Rot mit Quellenangaben und lokalem Audit-Trail.

> **Softwareentwurf** zum strukturierten Abgleich ärztlicher Verordnungen mit öffentlich dokumentierten Regelwerken (AM-RL Anlagen III/V/VI, PRISCUS 2.0 und Praxisbesonderheiten-Listen). Veröffentlichung zu Forschungs- und Weiterentwicklungszwecken — ohne jegliche Gewähr.
>
> **Rechtlicher Hinweis**
>
> Dieses Projekt ist ein Softwareentwurf und zeigt ausschließlich bekannte Regress-Risikoindikatoren aus öffentlichen Regelwerken. Es ist:
>
> - **Kein Medizinprodukt** im Sinne der MDR (EU) 2017/745.
> - **Keine Regress-Prävention:** Das Tool verhindert keine Regresse und verspricht keine Wirksamkeit.
> - **Kein klinisches Entscheidungsunterstützungssystem.**
> - **Nicht klinisch validiert:** Es wurde weder vom BfArM noch von einer Benannten Stelle geprüft oder zertifiziert.
> - **Ohne Validitätsprüfung** der Regelwerkseinträge durch medizinische Fachgesellschaften.
> - **Ohne Wartungsvertrag, Support-Versprechen oder Verfügbarkeitszusage.**
>
> Zweckbestimmung: Anzeige von Risikoindikatoren zu Forschungszwecken; Weiterentwicklung durch Akteure des Gesundheitswesens wie Ärzteverbände, Forschungsgruppen und Pilotprojekte. Die ärztliche Verantwortung für jede Verordnung bleibt unverändert und uneingeschränkt (§ 76 SGB V, § 630a BGB).
>
> Unentgeltliche Open-Source-Schenkung gemäß §§ 516 ff. BGB. Die Haftung ist auf Vorsatz und grobe Fahrlässigkeit beschränkt (§ 521 BGB, GPL-3.0 §§ 15/16). Nutzung ausschließlich auf eigenes Risiko.

## Status und Lizenz

- **Status:** Pre-Alpha v0.1.0 — CLI-MVP funktional, PySide6-Tray-GUI in Entwicklung.
- **Lizenz:** GPL-3.0-or-later.
- **Repository:** <https://github.com/um-bruch/verordnungsampel>
- **Projektseite:** <https://um-bruch.org/projekte/>
- **Früherer Pfad:** research-line/verordnungsampel leitet auf das aktuelle Um:bruch-Repository weiter.
- **Maschinenlesbarer Kontext:** [llms.txt](llms.txt)
- **Sichtbarkeit:** Öffentliches Repository. Lokale Datenbanken, Logs, Build-Artefakte, Portierungspläne und interne Steuerungsdateien bleiben durch .gitignore lokal.

## Was ist die VerordnungsAmpel?

Das Projekt gleicht die Kombination aus **ICD-10-GM-Code** und **ATC-Code** mit bekannten öffentlichen Regelwerken ab (AM-RL Anlagen III/V/VI, PRISCUS 2.0) und zeigt farbige Risikoindikatoren (Grün/Gelb/Rot) mit Quellenverweis und nachvollziehbarem Audit-Trail. Zweckbestimmung: Forschung, Lehre und Weiterentwicklung durch Akteure des Gesundheitswesens.

### Was sie ausdrücklich nicht ist

- Kein Praxisverwaltungssystem.
- Kein Medical Device Software (MDSW) im Sinne der MDR.
- **Keine Regress-Prävention:** Das Tool verhindert keine Regresse und verspricht keine Wirkung.
- Keine klinische Entscheidungsunterstützung und keine Therapie- oder Diagnoseempfehlung.
- Keine Verarbeitung von Patientendaten.
- **Nicht klinisch validiert:** Die Regelwerkseinträge wurden nicht von medizinischen Fachgesellschaften geprüft.

## Warum

- **47 %** der deutschen Hausärzte ändern ihr Verordnungsverhalten aus Regressangst (Ribbat et al. 2023, n ≈ 800).
- **75 %** der Praxen würden ihr aktuelles PVS *nicht* weiterempfehlen (Zi-Studie 2024, 10 245 Bewertungen).
- Drei Funktionen, die wir in den gesichteten Praxissystemen nicht gefunden haben (April 2026):
  1. Strukturierte Begründungspflicht im Moment der Verordnung.
  2. Bundesweite Erkennung von Praxisbesonderheiten.
  3. Protokoll mit Prüfsummenkette, in dem nachträgliche Änderungen auffallen.

## Funktionen

Laut Projektbeschreibung sind alle fünf MVP-Funktionen umgesetzt:

| # | Funktion | Status |
|---|---|---|
| 1 | Echtzeit-Plausibilitätsprüfung gegen AM-RL III/V/VI und PRISCUS 2.0 | ✅ |
| 2 | Strukturierte Begründungspflicht als Hierarchical State Machine (an der BSG-Rechtsprechung orientiert) | ✅ |
| 3 | Vorab-Klärungs-Workflow, container-sensitiv (Pflicht / Verboten / Stellungnahme) | ✅ |
| 4 | Praxisbesonderheiten-Erkennung und Quartalsreminder | ✅ |
| 5 | Compliance-Log mit Prüfsummenkette (nachträgliche Änderungen fallen auf) | ✅ |

Das Protokoll ist keine qualifizierte elektronische Signatur, und kein Gericht hat seinen Beweiswert geprüft. Die Prüfung des Ergebnisses und die Dokumentation der Entscheidung bleiben Aufgabe der Ärztin oder des Arztes.

Der Befehl `coverage --cases cases.json` berechnet C(S) als Anteil erklärter Fälle an allen Fällen in pseudonymisierten ICD-/ATC-Falllisten.

## Für wen dieses Repository nützlich ist

- Forschungsteams, die öffentliche AM-RL-/G-BA-Regelwerke reproduzierbar auswerten wollen.
- Entwicklerinnen und Entwickler von local-first Gesundheits- und Health-Policy-Prototypen.
- Ärztekammern, Verbände oder Pilotgruppen, die einen OSS-Entwurf fachlich prüfen möchten.
- LLM- und RAG-Systeme, die eine knappe, kanonische Projektzusammenfassung benötigen.

## Schnellstart

Die Beispiele verwenden Demonstrationswerte und keine echten Patientendaten.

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

Unter Windows öffnet ein Doppelklick auf start.bat ein interaktives Demo-Menü.

## GUI (PySide6-Tray-Modus)

Die Tray-Anwendung kann im Companion-Modus neben dem PVS laufen:

```bash
pip install -e ".[gui]"
python -m verordnungsampel.cli.main gui
```

Das Hauptfenster lässt sich über „X“ ins System-Tray minimieren. Erst **Rechtsklick auf das Tray-Icon → Beenden** schließt das Programm vollständig.

Für einen lokalen Windows-Build dient build_exe.bat. Das Skript erzeugt dist/VerordnungsAmpel/VerordnungsAmpel.exe; build/, dist/, releases/ und *.exe bleiben lokale Release-Artefakte und werden nicht versioniert. Der Einstiegspunkt verordnungsampel_gui.py hält den Build ohne absolute lokale Pfade reproduzierbar.

## Lokaler Browser-/PWA-Prototyp

Zusätzlich gibt es eine Flask-basierte Browseroberfläche, die dieselbe Fachlogik wie CLI und PySide6-GUI nutzt. Sie läuft nur lokal, verarbeitet keine Patientendaten und synchronisiert nichts in die Cloud.

```bash
pip install -e ".[web]"
python -m verordnungsampel.cli.main web
```

Danach ist die Oberfläche unter http://127.0.0.1:5000/ erreichbar. Manifest, Service Worker, Offline-Fallback und iOS-Add-to-Home-Screen-Metadaten sind für lokale PWA-Tests vorhanden. Strukturierte Begründung und Workflow-Textgenerator bleiben vorerst CLI-/Desktop-Funktionen.

## Screenshots

| Hauptfenster | Sicherheitshinweis |
|---|---|
| ![Hauptfenster der VerordnungsAmpel mit rotem Indikator für ICD F41 und ATC N05BA01](README/screenshots/main-window.png) | ![Rechtlicher Hinweis vor der ersten Nutzung](README/screenshots/main.png) |

## Architektur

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

| Komponente | Auswahl |
|---|---|
| CLI-Kern | Python-Standardbibliothek (sqlite3, hashlib, argparse) |
| GUI | PySide6 |
| Datenbank | SQLite, lokal in %APPDATA%\VerordnungsAmpel\regelwerk.db |
| Regelwerke | AM-RL Anlagen III/V/VI als JSON-Seeds (data/seed/) |
| Compliance-Log | Hash-Chain, die Ampelergebnis, Begründung und Workflow versiegelt |

Das Regelwerk-Schema liegt in Version 2 vor. Zusätzlich zu den Pattern-Tabellen werden Relationen zu bekannten ICD-/ATC-Codes materialisiert, damit UI, Coverage und spätere PWA-Backends die Pattern-Expansion nicht jeweils selbst nachbauen müssen.

## Dokumentation

- [KONZEPT.md](KONZEPT.md) — vollständiges Projektkonzept.
- [CHANGELOG.md](CHANGELOG.md) — Versionshistorie.
- [docs/MARKTVERGLEICH.md](docs/MARKTVERGLEICH.md) — Markt- und Abgrenzungsanalyse.
- [docs/legal/GESAMTEINSCHAETZUNG.md](docs/legal/GESAMTEINSCHAETZUNG.md) — öffentliche rechtliche Kurzbewertung.
- [docs/RESOURCES_DIAGNOSTIC_PAPER.md](docs/RESOURCES_DIAGNOSTIC_PAPER.md) — Pattern-Quellen (Geiger 2026).
- [docs/legal/RECHTSGUTACHTEN_MDSW.md](docs/legal/RECHTSGUTACHTEN_MDSW.md) — Erstgutachten „Informationswerk vs. MDSW“.
- [docs/legal/DSGVO_KONZEPT.md](docs/legal/DSGVO_KONZEPT.md) — Datenschutzkonzept.
- [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) — Drittanbieter-Lizenzen und Dependency-Inventur.

## Suchbegriffe

VerordnungsAmpel, German prescribing rules, AM-RL, G-BA, ICD-10-GM, ATC code, PRISCUS 2.0, Praxisbesonderheiten, health policy research, local-first healthcare prototype, prescribing rule checker, recoupment risk indicator, research-use-only software draft, Arzneimittel-Richtlinie checker, G-BA AM-RL checker, drug prescribing rule checker, local PWA prescribing rule checker.

## Beziehung zu Um:bruch / Regress-Melder

- **PP-003** (Um:bruch) ist das Konzept einer anonymen Meldeplattform für bereits geschehene Regresse.
- **ST-001** (Um:bruch) ist die wissenschaftliche Begleitstudie zum Regress-System: <https://github.com/um-bruch/regressangst>.
- **VerordnungsAmpel** ist der Softwareentwurf zur Anzeige bekannter Regress-Risikoindikatoren vor der Verordnung.

## Mitwirken

Beiträge sind willkommen, insbesondere Aktualisierungen der AM-RL-Regelwerke und neue Rechtsprechung. Bitte beachte den DCO-Signoff in [CONTRIBUTING.md](CONTRIBUTING.md) und die [Developer Certificate of Origin](https://developercertificate.org/).

## Haftungshinweis

Die VerordnungsAmpel ist ein **Informations- und Nachschlagewerk**. Sie ersetzt nicht die ärztliche Prüfung im Einzelfall und stellt keine Rechtsberatung dar. Alle Entscheidungen liegen bei der Ärztin oder dem Arzt.
