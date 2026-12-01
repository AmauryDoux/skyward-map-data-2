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
