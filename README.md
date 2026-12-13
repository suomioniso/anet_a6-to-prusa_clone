# Anet A6 → Prusa clone – FreeCAD model

A conversion of the Anet A6 3D printer into a design based on the Prusa i3 MK3S: a new frame made of 2040 aluminium extrusions, a rod-guided Y axis, NEMA 17 motors and 3D-printed mounting parts.

<img src="img/printer.jpg" alt="The assembled printer" width="700">

## Background

This project was done fairly quickly, during my internship. At the time I was only just learning to model in FreeCAD, so many parts were simply imported from STL files and adapted rather than designed properly.

Because of that, **please treat this repository as a starting point, not as a finished build guide.** The model shows the general idea and how the parts fit together, but it still needs work: dimensions should be checked against real parts, some printed parts could be refined, and the wiring, electronics and firmware are not documented here. If you want to build something similar, expect to adjust things along the way.

Also there was something wrong with those aluminum extrusions because grooves from imported parts didn't fit properly. I recommend checking them first before printing all parts.

## Repository layout

| Path | Contents |
|---|---|
| `drukarka_diy.FCStd` | **Main model** – the complete assembly (Assembly workbench) in a single file: 29 parts, 73 joints. Opens on its own, no external files needed. |
| `czesci/` | Individual parts as separate FreeCAD files (sources of the parts used in the assembly, plus printed parts not included in it: X carriage, extruder, endstop holders, PSU cover, etc.). |
| `step/` | Parts exported to STEP / 3MF – for printing or opening in other CAD software. |
| `step/oryginaly_bear/` | Original STEP files from the [Bear Upgrade](https://github.com/gregsaun/prusa_i3_bear_upgrade) project (GPLv3) that the printed parts are based on. |

## Requirements

FreeCAD with the built-in Assembly workbench. The files were saved with FreeCAD 26.3; older versions may not open them correctly.

## Notes

- The parts in `drukarka_diy.FCStd` are copied into the file. Editing a file in `czesci/` does **not** update the assembly.
- Parts that were originally imported from STL (triangle meshes) have been replaced with proper solids taken from the original Bear Upgrade STEP files, with my modifications re-applied. Sketches that referenced mesh edges have their external geometry frozen.
- The two Anet-specific covers (`anetka_psu_holder`, `voron_psucover`) are still meshes – they could not be converted to solids automatically.
- Extrusion part names include their length in mm (`2040_370` = 2040 profile, 370 mm long).
- File and part names are in Polish (e.g. `czesci` = parts, `silnik` = motor, `krancowka` = endstop, `uchwyt` = holder, `zebatka` = pulley).

## License

The files in `step/oryginaly_bear/` are © Grégoire Saunier (BearLab) and licensed under GPLv3. Parts derived from them are shared under the same terms.
