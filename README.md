# Skyward Dispatch map data, part 2 (Europe, Africa, Asia, Oceania)

Road tiles the game's 2D map loads at street and regional zoom (SD-741).

| Folder | What | Shown from zoom | Tile | Cell |
|---|---|---|---|---|
| `g/` | Motorway, trunk, primary and secondary roads worldwide, about 10 m simplification | 250 px per degree | 4 x 4 map units | 1 unit |
| `f/` | Every road class from motorway to residential within 6 km (small), 12 km (mid-size) or 25 km (major) of each game airport, about 1.7 m simplification, 0.85 m grid | 600 | 2 x 2 units | 0.25 units |

Map units: X = longitude x cos 33°, Y = -latitude, 1 unit = 1 degree of latitude. File format: the game's f=2 cell
format (a u32 header length, a JSON header, then zigzag-delta varints per cell and layer). Layers `r<class>` with
class 0 motorway to 7 living street, `b` suffix = bridge part, `t` suffix = tunnel part. Ramps are in their class.
`index.json` (in skyward-map-data, part 1: the Americas) lists every tile, which site holds it, and the data version.

Source: Overture Maps 2026-11-18.0 transportation segments. Licence: ODbL 1.0, see LICENSE.

## Buildings (SD-743)

| Folder | What |
|---|---|
| `b/` | Real buildings within 5 km of every game airport, for the 3D flight view: one bundle per 1 x 1 degree cell, split in 0.05 degree tiles. Each building is the oriented box around its real footprint (position, width, length, angle) with its height from Overture (height, else floors x 3.2 m; 0 = unknown, 79% of them). Format as the game's own `tools/bld_build.py`. The index `b/b.json` (on part 1) lists each cell's bundle and which site holds it; the bundles fill parts 1 and 2. |

Source: Overture Maps 2026-11-18.0 buildings (OpenStreetMap contributors, Microsoft and Google footprints). Licence: ODbL 1.0, see LICENSE.
