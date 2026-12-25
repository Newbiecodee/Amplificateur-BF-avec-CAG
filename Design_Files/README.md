# Design files

## Selected final design

The repository keeps the April 17, 2025 OrCAD Capture project as the primary design: `OrCAD/memoire.opj` with its associated `OrCAD/memoire.dsn`. The schematic preview is `Schematic_Previews/AGC_Final_Schematic.png`. The two-page PDF export printed from OrCAD is in `Documentation/PSpice_Schematic_Export.pdf` (its PDF metadata identifies PAGE3; it includes the detailed amplifier/CAG drawing and a second page).

## Why the other files were excluded

The source ZIP also contained several earlier OrCAD attempts (`AMPLI BF ET CAG`, `AMPLIFICATEURE BF ET CAG`, `CAG`, `CAG12`, and `SIMULATION1`), project files for those attempts, backup `.DBK` files, and an unrelated OrCAD start-screen capture named `CAG12.png`. The two early schematic preview PNGs (`AMPLI BF ET CAG.png` and `CAG.png`) show empty drawing sheets. These were not copied into the clean repository to avoid presenting drafts or empty sheets as the final design.

The separate `simulation1` PSpice output dated February 17, 2025 was also excluded from the final design package: its generated netlist describes passive test circuits and an AD648A amplifier, rather than the LM741/J2N3819 circuit shown in the final schematic. It should not be cited as validation of the final CAG circuit. The original upload remains the source archive if these historical files are needed later.

## Opening the project

Open `memoire.opj` in OrCAD Capture (the project was created with OrCAD 24.1). The original project metadata contains a saved Windows path from the author's computer; if OrCAD asks to locate the design, select the adjacent `memoire.dsn`.

No schematic revisions have been made; only filenames and repository organization have been cleaned.
