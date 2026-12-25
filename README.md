# Amplificateur BF avec Contrôle Automatique de Gain (CAG)

**Low-Frequency Amplifier with Automatic Gain Control (AGC)**

Academic final-year project completed during the 2024–2025 academic year at Université Echahid Cheikh Larbi Tebessi, Tébessa, Algeria.

## Project information

| Field | Details |
|---|---|
| Project | Amplificateur basse fréquence avec contrôle automatique de gain (CAG) |
| Academic year | 2024–2025 |
| Authors | Yacine Zerarga and Rania Kamache |
| Supervisor | Dr. Azzedine Gattal |
| Speciality | Telecommunications |
| Institution | Université Echahid Cheikh Larbi Tebessi, Tébessa, Algeria |

## Overview

This project studies the design of a low-frequency amplifier incorporating an automatic gain control (CAG/AGC) circuit. The repository contains the original academic report and presentation, together with the selected native OrCAD Capture project and its schematic documentation.

The technical explanation, design assumptions, calculations, and conclusions should be taken from the original report. The schematic and simulation revisions have not all been independently validated against the report.

## Repository structure

```text
.
├── README.md
├── Documentation/
│   ├── Rapport_PFE_2025.pdf
│   └── Rapport_PFE_2025.docx
├── Presentation/
│   ├── Presentation_PFE_2025.pdf
│   └── Presentation_PFE_2025.pptx
└── Design_Files/
    ├── README.md
    ├── OrCAD/
    │   ├── memoire.dsn
    │   └── memoire.opj
    ├── Documentation/
    │   └── PSpice_Schematic_Export.pdf
    └── Schematic_Previews/
        └── AGC_Final_Schematic.png
```

## Documents

- [Final project report (PDF)](Documentation/Rapport_PFE_2025.pdf)
- [Editable project report (DOCX)](Documentation/Rapport_PFE_2025.docx)
- [Project presentation (PDF)](Presentation/Presentation_PFE_2025.pdf)
- [Editable presentation (PPTX)](Presentation/Presentation_PFE_2025.pptx)

## Selected design files

The cleaned design folder keeps one OrCAD project/design pair:

- `Design_Files/OrCAD/memoire.opj` — OrCAD Capture project.
- `Design_Files/OrCAD/memoire.dsn` — associated schematic design.
- `Design_Files/Schematic_Previews/AGC_Final_Schematic.png` — schematic preview.
- `Design_Files/Documentation/PSpice_Schematic_Export.pdf` — schematic PDF export.

See [Design_Files/README.md](Design_Files/README.md) for the comparison and rationale behind excluding earlier variants and backup files.

## Opening the OrCAD project

1. Extract or clone the repository.
2. Open `Design_Files/OrCAD/memoire.opj` in OrCAD Capture.
3. If OrCAD cannot locate the design automatically, browse to the adjacent `memoire.dsn` file.

The project metadata indicates OrCAD 24.1. The project has not been tested in a live OrCAD installation as part of preparing this repository.

## Technical scope and verification status

The selected schematic preview visibly identifies an LM741 operational amplifier, a J2N3819 JFET, and 1N4148 diodes. These labels describe the preview; they do not establish that every value and connection has been cross-checked against the report or simulation.

The available February 2025 `simulation1` output was excluded from this cleaned repository because its generated netlist describes a different circuit variant, including an AD648A amplifier. It should not be presented as simulation validation for the selected `memoire` design.

## Project status

- [x] Original report (PDF and DOCX) included.
- [x] Original presentation (PDF and PPTX) included.
- [x] Selected OrCAD project/design pair included.
- [x] Schematic preview and PDF export included.
- [x] Design-file selection documented.
- [ ] Cross-check component references and values against the report.
- [ ] Identify and add simulation results that correspond to this exact design revision.
- [ ] Add PCB source/layout files if available.

## Attribution and reuse

This is a collaborative academic project. The original documents and design files are attributed to their authors. No open-source reuse license has been specified. Obtain the relevant authors' permission before redistributing or reusing the project materials beyond applicable academic quotation and reference.
