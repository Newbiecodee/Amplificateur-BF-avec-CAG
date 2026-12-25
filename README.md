# Amplificateur BF avec Contrôle Automatique de Gain (CAG)

**Low-Frequency Amplifier with Automatic Gain Control (AGC)**

Academic final-year project completed in 2025 at Université Echahid Cheikh Larbi Tebessi, Tébessa, Algeria.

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

This project concerns the design and study of a low-frequency amplifier with automatic gain control (CAG/AGC). The available academic report, presentation, OrCAD Capture designs, and PSpice simulation artifacts are included in this repository.

The intended control principle is to adjust amplifier gain automatically in response to changes in signal amplitude. Consult the original report for the project's full theoretical explanation and design discussion.

## Repository contents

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
    ├── Schematic_Previews/
    │   └── CAG_Schematic_from_MEMOIRE.png
    └── Original_OrCAD_Archive/
        ├── *.DSN
        ├── *.OPJ
        ├── *.PNG
        ├── *.DBK
        ├── *.DID
        └── simulation1-PSpiceFiles/
            └── SCHEMATIC1/
                ├── SCHEMATIC1.net
                └── simulation1/
                    ├── simulation1.cir
                    ├── simulation1.dat
                    └── simulation outputs
```

### Documentation

- [Final project report (PDF)](Documentation/Rapport_PFE_2025.pdf)
- [Editable report (DOCX)](Documentation/Rapport_PFE_2025.docx)
- [Project presentation (PDF)](Presentation/Presentation_PFE_2025.pdf)
- [Editable presentation (PPTX)](Presentation/Presentation_PFE_2025.pptx)

### Schematic preview

![OrCAD schematic preview](Design_Files/Schematic_Previews/CAG_Schematic_from_MEMOIRE.png)

The preview is taken from `MEMOIRE.png` in the supplied OrCAD archive. The original image and native design files are retained in `Design_Files/Original_OrCAD_Archive/`.

## OrCAD and PSpice files

The supplied archive contains multiple OrCAD Capture project/design variants, including:

- `MEMOIRE.DSN` and `memoire.opj`
- `CAG.DSN` and `CAG.opj`
- `CAG12.DSN` and `cag12.opj`
- `AMPLI BF ET CAG.DSN` and its project file
- `AMPLIFICATEURE BF ET CAG.DSN` and its project file
- `SIMULATION1.DSN` and `simulation1.opj`

The original directory structure of the second supplied ZIP is preserved under `Design_Files/Original_OrCAD_Archive/`. Keep the `.OPJ`, `.DSN`, and related simulation folders together when opening a project.

**Opening the project:** use OrCAD Capture (the source project metadata identifies OrCAD 24.1) and open a relevant `.OPJ` file from the extracted archive. The files have not been tested in a live OrCAD installation in this repository preparation process.

## Important technical note: source variants

The recovered `MEMOIRE.png` schematic preview visibly labels an LM741 operational amplifier, a J2N3819 JFET, and 1N4148 diodes. Other project/report material may use different component references or values. These variants have not been reconciled. Do not treat one schematic image as proof that every project revision or the final report uses identical components.

The repository therefore preserves the source files and identifies their provenance rather than silently modifying or merging different revisions.

## Simulation files

The supplied archive includes a generated PSpice netlist (`SCHEMATIC1.net`), circuit file (`simulation1.cir`), binary data (`simulation1.dat`), and output/log files. The `.CIR` file identifies itself as automatically generated and warns that later simulations may overwrite it.

The included `simulation1` artifacts should not yet be described as the validated final CAG simulation. Their netlist and output should be checked against the intended final schematic before presenting results as final project measurements.

## Current status

- [x] Final report (PDF and DOCX) added.
- [x] Project presentation (PDF and PPTX) added.
- [x] Original OrCAD Capture project/design files added.
- [x] Schematic preview added.
- [x] Available PSpice netlist, circuit, data, and output files added.
- [ ] Confirm which `.OPJ` / `.DSN` revision is the final design.
- [ ] Open and verify the native project in OrCAD Capture / PSpice.
- [ ] Reconcile component references and values between report, presentation, and schematic.
- [ ] Confirm which simulation results correspond to the final design.
- [ ] Add PCB source/layout files if they exist.

## Reproducibility and provenance

The project files are preserved as supplied. No missing schematics, simulation results, component models, or PCB files have been fabricated. Original file names and directory relationships are retained in the archive folder.

## License

No reuse license has been specified. The academic report, presentation, and design files remain attributed to their original authors. Obtain permission before redistributing or reusing the work beyond applicable academic quotation and reference.


## Design-file selection

The primary design is the April 17, 2025 `memoire` OrCAD project. Earlier duplicate/empty-sheet attempts and the February `simulation1` experiment were excluded from the clean design folder after comparison. See [Design_Files/README.md](Design_Files/README.md) for the selection rationale and limitations. The original uploaded archive should be retained separately as a historical backup.
