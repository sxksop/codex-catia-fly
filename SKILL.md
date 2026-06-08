---
name: catia-airfoil-rib
description: Create 3D wing rib models in CATIA V5 from airfoil .dat files (Selig/Lednicer format). Use when the user wants to model a rib, wing section, or airfoil profile in CATIA from a .dat coordinate file, specifying chord length and thickness. Triggers on mentions of airfoil modeling, wing rib, .dat file to CATIA, 翼肋建模, 翼型, or catia airfoil.
---

# CATIA Airfoil Rib Creator

Create solid wing rib geometry in CATIA V5 from airfoil profile `.dat` files.

## Prerequisites

- CATIA V5 running with an open session
- Python with `pywin32` (`win32com`) installed
- An airfoil `.dat` file (Selig or Lednicer format)

## Quick Start

```bash
python scripts/create_rib.py <airfoil.dat> --chord 800 --thickness 5
```

## Parameters

| Parameter     | Default | Description                          |
|---------------|---------|--------------------------------------|
| `airfoil`     | —       | Path to `.dat` file (required)       |
| `--chord`     | 800     | Chord length in mm                   |
| `--thickness` | 5       | Rib thickness (extrusion depth) in mm|
| `--output`    | auto    | Output `.CATPart` path               |

## Workflow

1. Parse the `.dat` file — auto-detect Selig vs Lednicer format, normalize to TE→LE→TE loop.
2. Connect to running CATIA V5 via COM (`win32com.client.GetActiveObject`).
3. Create a new Part document.
4. Open a sketch on the XY plane, create 2D spline control points scaled by chord length.
5. Generate a closed spline through all points (loop closed by repeating the first point).
6. Extrude (Pad) the sketch profile by the specified thickness.
7. Save as `.CATPart`.

## Key API Methods (CATIA V5 COM)

- `Factory2D.CreatePoint(x, y)` — 2D sketch point
- `Factory2D.CreateSpline([pt1, pt2, ...])` — closed spline from point list
- `ShapeFactory.AddNewPad(sketch, depth)` — extrude sketch profile
- `sketch.OpenEdition()` / `sketch.CloseEdition()` — activate/deactivate sketch
- `Part.Update()` — rebuild model

## Examples

```bash
# Default 800mm chord, 5mm thick rib
python scripts/create_rib.py S1223.dat

# Custom chord and thickness
python scripts/create_rib.py NACA2412.dat --chord 1200 --thickness 8

# Specify output path
python scripts/create_rib.py ClarkY.dat --chord 600 --thickness 3 --output ./output/ClarkY_Rib.CATPart
```

## Troubleshooting

- **"Cannot connect to CATIA"** — Ensure CATIA V5 is running. Check `CNEXT` process.
- **"Update failed"** — The spline may self-intersect. Reduce point count near the leading/trailing edge, or check that the .dat file is well-formed.
- **"Method not found"** — CATIA V5 COM method names vary by version. The script uses `AddNewPad` and `Factory2D.CreateSpline`, available in CATIA V5 R20+.
