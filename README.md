# E3D BigBox design files

The design files of the E3D BigBox 3D printer, as published on Thingiverse by Bigbox3DP, the BigBox account.
E3D made the BigBox with LittleBox. It was funded on Kickstarter in 2015.

This is a copy kept by the Printer Museum. The files are unchanged; the zip files are unpacked and the folders renamed.

**The printer:** <https://printermuseum.xyz/e3d/bigbox/>
**Origin:** <https://www.thingiverse.com/thing:1521722> (saved 2026-12-26)

## What is here

| Folder | What it holds |
| --- | --- |
| `panels-dxf/` | Laser cutting drawings of the frame, bed and other flat parts (from `DXF.zip`) |
| `panels-pdf/` | The same sheets as PDF (from `PDF.zip`) |
| `panels-jpg/` | The same sheets as pictures (from `JPG.zip`) |
| `step/` | STEP files of the printed parts: Pro v1.1, Dual v1.0, Hybrid v1.1, transit brackets, frame nut trap (from `STEP.zip`) |
| `stl/` | STL files of the printed parts (from `STL.zip`) |
| `source/` | 123D Design files (`.123dx`) and an Adobe Illustrator file (`.ai`) |
| `parts-list/` | E3D's bill of materials, `bom.ods` (from `bom.zip`) |
| `sd-card/` | What came on the SD card: a test model and test G-code (from `SD_Card.zip`) |
| `photos/` | The two pictures on the Thingiverse page |
| `thingiverse/` | The description and license notes that came with the download |

The STEP and 123D files hold the printed parts, not an assembly of the whole printer.

## Versions

The file names give three versions of the design: **Pro v1.1**, **Dual v1.0** and **Hybrid v1.1**.

E3D's build manual lists the printers sold as Pro and Dual (version 1.0, from the Kickstarter) and Pro Hybrid Titan and Dual Hybrid Titan (version 1.1).

## License

[Creative Commons Attribution-ShareAlike 4.0](LICENSE) (CC BY-SA 4.0).

- `thingiverse/license-from-files.txt`, one of the uploaded files: "E3D BigBox v1.1", CC BY-SA 4.0.
- The Thingiverse page and `thingiverse/LICENSE.txt`: Creative Commons Attribution Share Alike, with no version.

Credit: E3D and LittleBox, published by Bigbox3DP on Thingiverse.

The test model `sd-card/3DBenchy.stl` is [#3DBenchy](https://www.3dbenchy.com/license/) by Creative Tools, now under CC0 1.0. The `3DBenchy.gcode` files are sliced from it.

## Not here

- Firmware: [printermuseum/Marlin-3](https://github.com/printermuseum/Marlin-3), a fork of BigBox3D/Marlin (GPL 3). Branches `Pro`, `Dual`, `Hybrid-Pro` and `Hybrid-Dual`.
- Build manual: [e3d-big-box-manual-rebuild](https://github.com/printermuseum/e3d-big-box-manual-rebuild), rebuilt from the Internet Archive by Jeremy Ottesen.
- Changes made by owners are other people's work with their own licenses.

`MANIFEST.tsv` lists every file with its SHA-256 and size. Something missing or wrong? [Open an issue](https://github.com/printermuseum/archives/issues).
