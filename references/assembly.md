# Assemble STEP files and reconstruct dimensioned parts

Use `scripts/compose_step.py` to place verified STEP files in a common frame or reconstruct simple brackets, posts, plates, and mounting holes from dimensioned drawings. The derived STEP preserves distinct solids and repeated instances. Constraints, colors, native feature trees, and internal part names may be lost. Prefer an intact source assembly when available. Use native CAD or specialized tools for complex surfaces, threads, harnesses, and motion constraints.

## Write a recipe from known dimensions

Create `assembly.json` in the private working directory. Use locally verified geometry and parameters. Give each `evidence` entry a traceable drawing number, page, measurement record, or estimate ID. Classify original parts, reconstructions, and envelopes in the source log. Keep private identifiers out of public names.

This example builds a plate with two through holes and two identical posts. The dimensions are for testing the workflow.

```json
{
  "unit": "mm",
  "components": [
    {
      "id": "Support", "evidence": "Example A",
      "body": {"at_mm": [-50,-30,0], "box_mm": [100,60,8]},
      "cuts": [
        {"at_mm": [-40,0,-1], "diameter_mm": 6, "length_mm": 10},
        {"at_mm": [40,0,-1], "diameter_mm": 6, "length_mm": 10}
      ],
      "placements": [{"origin_mm": [0,0,0]}]
    },
    {
      "id": "Post", "evidence": "Example B",
      "body": {"at_mm": [0,0,0], "diameter_mm": 10, "length_mm": 15},
      "placements": [{"origin_mm": [-20,0,8]}, {"origin_mm": [20,0,8]}]
    }
  ]
}
```

- Use millimeters for coordinates and dimensions. A `box_mm` extends along local XYZ from its minimum corner at `at_mm`. A cylinder starts at its base center `at_mm` and extends along the unit vector `axis`, which defaults to +Z. Each entry in `cuts` subtracts a box or cylinder in sequence. Extend through-hole cutters slightly beyond both faces to avoid coplanar Boolean operations. Locate blind holes using measured depths.
- List instances in `placements`. The local origin in assembly coordinates is `origin_mm`. The orthogonal unit vectors `x_axis` and `z_axis` express local +X and +Z in assembly coordinates. The default rotation is identity. Compute Y as `Z × X`. To align local datum `p` to assembly point `q`, use `origin_mm = q − R p`. A 90° rotation about world +X uses `"x_axis":[1,0,0],"z_axis":[0,-1,0]`.
- For an existing STEP component, replace `body` and `cuts` with `step` and `sha256`. Keep `id`, `evidence`, and `placements`. Provide an absolute local path or a path relative to the recipe and the digest from `inventory.json`. The component uses the original STEP coordinates in millimeters, independent of previous GLB orientation settings. Use self-contained sources and inspect external recipes before running them.

## Build and verify

Set `S` to the skill directory and `WORK` to the directory containing `assembly.json`.

```bash
uv run --no-project --python 3.12 --script "$S/scripts/compose_step.py" \
  "$WORK/assembly.json" "$WORK/derived.step"
uv run --no-project --python 3.12 --script "$S/scripts/build_twin.py" \
  "$WORK/derived.step" --out "$WORK/check" --inspect-only --up Z --front=-Y
uv run --no-project --python 3.12 --script "$S/scripts/build_twin.py" \
  "$WORK/derived.step" --up Z --front=-Y --out "$WORK/assembly-check" \
  --expected-mm 100 60 23 --title "Support assembly"
```

Expect three valid solids, two distinct display meshes, and overall dimensions of 100 × 60 × 23 mm. In `check/report.json`, find the plate's two 6 mm cylindrical faces under `parts[].cylindrical_faces`. Their parallel axes start at `[-40, 0, 0]` and `[40, 0, 0]` mm, giving 80 mm between hole centers.

For real instruments, substitute independently verified dimensions. Omit `--expected-mm` and flag the missing reference when none is available.

Check hole diameters and depths separately with CAD measurements, sections, or volume checks. Overall bounds cannot verify them. Also check interfaces, mounting orientation, support, and the full motion envelope. Continue with [build and export](build.md) using `VIEW="$WORK/assembly-check"` for this example.
