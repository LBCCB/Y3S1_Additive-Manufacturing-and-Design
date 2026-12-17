# Additive Manufacturing: 3D-Printed Scale Armor

Modular, pangolin-inspired 3D-printed scale armor — final project for **Additive Manufacturing and Design** at SUSTech (Year 3, Semester 1).

## Models

- **Pangolin v1 / v2** — overlapping armor scale designs with SolidWorks source, printable STL, single-module unit cell and connection-layout diagrams
- **Honeycomb** — alternative honeycomb tiling concept with module and connection files
- **Final sheets** — full-scale armor STL models and sliced 3MF file
- **References** — original scale-armor design by goldengrape (CC BY, Thingiverse) and Elven Leaf Armor reference STL

## Repository Layout

| Path | Contents |
| --- | --- |
| `hardware/models/pangolin-v1/` | Pangolin v1 plate, unit module, STLs, renders and connection layout |
| `hardware/models/pangolin-v2/` | Pangolin v2 plate, unit module, STLs, renders and connection layout |
| `hardware/models/honeycomb/` | Honeycomb pattern plate, unit module, STLs and renders |
| `hardware/final/` | Final full-size models: `scale-armor.stl`, `cloth.stl` (Git LFS) and `scale-armor-sliced.3mf` |
| `hardware/references/` | Reference designs and their original licenses |
| `docs/` | Course project brief and report template |
| `media/` | Project demo videos |

## Preview

| Pangolin v1 | Pangolin v2 | Honeycomb |
| --- | --- | --- |
| <img src="hardware/models/pangolin-v1/pangolin-v1.png" width="260"> | <img src="hardware/models/pangolin-v2/pangolin-v2.png" width="260"> | <img src="hardware/models/honeycomb/honeycomb.png" width="260"> |

## Notes

- `hardware/final/scale-armor.stl` and `hardware/final/cloth.stl` exceed GitHub's 100 MB file limit and are stored with **Git LFS**. After cloning, run `git lfs pull` to download them.
- Reference designs in `hardware/references/` retain their original licenses; see `hardware/references/armor/LICENSE.txt`.
