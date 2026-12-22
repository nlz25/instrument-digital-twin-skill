# Build and export

Run these commands from any working directory. Set `S` to the absolute skill directory, `WORK` to a separate working directory, and `INPUT` to the selected file's absolute path. The scripts require fresh output paths. Build revisions in new directories and verify them before delivering to the requested location. Isolate dependencies. Set `export PYTHONDONTWRITEBYTECODE=1` to avoid Python caches in the skill directory.

## Choose a workflow

| Input | Workflow |
| --- | --- |
| STEP, STP, IGES, IGS | Use the Open CASCADE scripts below to read assembly instances and solids at original scale. Keep the original drawings as the precision reference. |
| SLDASM, SLDPRT, CATProduct, native assemblies, Parasolid | Collect matching revisions of parts and references. Use a compatible local CAD importer to save a hierarchical STEP AP242 or AP214 copy. Verify instance count, holes, and configuration. If import fails, request a neutral format and continue with readable components. |
| STL, OBJ, PLY, OFF | Verify units and axes against known dimensions. The scripts read geometry only and skip OBJ material libraries. Use the original project or Blender to preserve UVs, textures, skeletons, or complex materials when exporting GLB. |
| GLB, glTF, FBX, Blender, USD | Inspect or package a usable GLB directly. For other formats, use native tools for textures, instances, animation, and units. Make the asset self-contained and read it back. Avoid repeated triangulation. |
| URDF, MJCF, USD robots | Preserve kinematic chains, link origins, joint limits, collision shapes, and inertia. Check asset paths and mesh scale. Import in the native environment or target simulator. Prefer recorded joint definitions over guesses from CAD. |
| No suitable model | [Verify dimensions](sourcing.md), then [reconstruct parts](assembly.md) parametrically or build clearly labeled envelopes. Follow the workflow for the resulting format. |

## CAD or mesh to GLB

`inventory.py` uses the Python 3.9+ standard library to identify files, duplicate models, and naming issues. Its STEP `product_sample` contains at most 12 PRODUCT identifiers and names from the first 4 MiB. It is a partial sample. The script leaves archives and CAD solids unparsed.

`build_twin.py`, `compose_step.py`, and `export_usd.py` declare dependencies inline. Use uv or an isolated Python installation with matching packages. A first install requires package access. For offline work, use available tools or `uv --offline` and keep all source material local.

For identity, mounting, or source geometry checks, run a read-only inspection. It produces a private `report.json`. For STEP/IGES it skips tessellation and records each solid's bounds, validity, and analytic cylindrical faces.

```bash
uv run --no-project --python 3.12 --script "$S/scripts/build_twin.py" \
  "$INPUT" --out "$WORK/check" --inspect-only --up Z --front=-Y
```

`parts[].cylindrical_faces` lists diameter, axis direction, trimmed parameter ranges, and corresponding axis endpoints. Merge coaxial patches of equal diameter before checking spacing. For parallel axes, compute the distance as `|(p₂ − p₁) × unit_axis|`. Cylinders can represent shafts, holes, fillets, or partial arcs. The parameter interval may differ from the effective hole depth. Check through holes, internal threads, and counterbores against sections and drawings. Spline approximations may be absent. Mesh inspection covers geometry only and requires units.

This example assumes source +Z is up and −Y faces forward. Adapt it to the instrument. If orientation is uncertain, omit the flags for an initial diagnostic build and review the recorded default axes.

```bash
mkdir -p "$WORK"
uv run --no-project --python 3.12 --script "$S/scripts/build_twin.py" \
  "$INPUT" --out "$WORK/base" --title "Instrument" --up Z --front=-Y
```

- **Identity and orientation.** `--model "part number"` checks text in filenames and STEP headers only. Use `--title` for a public label. Choose perpendicular signed axes for `--up` and `--front`. Use an equals sign for negative values. Front is the outward panel normal. For tilted coordinates, record and apply a rigid registration without mirroring. The right-handed working frame uses millimeters, +X right, +Y back, +Z up, and the original origin. GLB uses right-handed Y-up meters with coordinates `(x,z,-y)/1000`.
- **Scale.** For meshes supply `--unit mm`, `cm`, `m`, or `in`. CAD files declare their units. With independent evidence, pass `--expected-mm WIDTH DEPTH HEIGHT --tolerance-mm VALUE` in working XYZ order. Reorder specification dimensions as necessary. The threshold measures verification differences and has no implied manufacturing tolerance.
- **Tessellation.** Start with `--chord-mm 0.10` and `--angle-rad 0.22`. Refine curved surfaces or interfaces locally as needed. For slow previews, check triangle counts, repeated instances, and draw calls. Split by assembly and simplify by viewing distance. Preserve openings, contact contours, and moving parts. Use CAD for precision measurements.
- **Inspection.** Review `review`, `invalid_breps`, `parts`, `bounds_mm`, and `display_bounds_mm` in the private `base/report.json`. Invalid solids leave diagnostics and trigger a nonzero exit. Check for missing external references, shells, wire geometry, face colors, and hierarchy. Display meshes split at leaf components. The report retains assembly paths. Original constraints and per-face styles may be lost.
- **Adjustments.** `base/rig.json` carries the layout fingerprint. After confirming orientation, [edit a copy](motion.md) and rebuild with `--rig "$WORK/edited.json" --out "$WORK/final"`. Keep the same input, orientation, and units. Use `base` directly if no overrides are needed.

## Offline HTML viewer

Use Node.js 22 or a compatible runtime. Point `--modules` to compatible dependencies or install the tested versions in a temporary directory as shown. Set `VIEW` to your completed build directory. For the [example assembly](assembly.md), replace `base` with `assembly-check`.

```bash
DEPS="$(mktemp -d)"
npm install --prefix "$DEPS" --ignore-scripts --no-save --package-lock=false \
  --no-fund --no-audit three@0.180.0 esbuild@0.28.2 gltf-validator@2.0.0-dev.3.10
VIEW="$WORK/base"
node "$S/scripts/viewer.mjs" "$VIEW/model.glb" "$VIEW/index.html" \
  --modules "$DEPS/node_modules"
```

Omit the HTML path to validate the GLB alone. Set `--title` to override the page title. The tool validates the GLB and embeds compressed data, Three.js, and licenses in one file for offline use. The viewer requires WebGL 2 and DecompressionStream. It provides camera presets, part selection, focus, isolation, and on-demand rendering. Playback controls appear for animated assets.

Decode and consolidate external files, Draco, Meshopt, or KTX2 dependencies with appropriate tools first, then recheck the asset. Review third-party GLB names, images, and extras before delivery because the page includes them. For large workstations, favor the host site's loader and partition assets. Load trajectories in chunks.

## OpenUSD export

```bash
uv run --no-project --python 3.11 --script "$S/scripts/export_usd.py" \
  "$VIEW/model.glb" "$VIEW/model.usdc"
```

The exporter accepts GLBs built by this skill whose digest matches the adjacent `report.json`. It produces a visual asset in meters with Z up, basic materials, and sampled rigid transforms. Use a compatible authoring tool for third-party GLBs. For platforms such as Isaac Sim, check the installed version's documentation and importer. Validate collisions, mass, inertia, joints, drives, and contacts separately. Avoid driving a single object with both time samples and a physics solver. Document any missing target-runtime testing.
