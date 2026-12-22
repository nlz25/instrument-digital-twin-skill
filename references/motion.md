# Assembly, materials, and replay

## Establish coordinate frames and evidence

1. Agree on a station origin, base normal, and forward direction. Register parts using a base plane, axes, locating pins, or three non-collinear datums. Record each rigid transform relative to its parent. Check residuals on an independent feature and confirm the rotation determinant is +1. Align every device in the assembly frame before adding motion. Avoid nonuniform scaling to match a camera view.
2. Match each `report.json` part ID, assembly path, and solid size to physical features in photos. Record functional groups, contact surfaces, and fixed and moving sides. Isolate parts in the viewer to confirm each match. If moving parts share a mesh, return to the source assembly or split along verified boundaries.
3. Use photos to identify coated metal, anodized aluminum, steel, rubber, polymers, clear parts, and displays. Treat uniform CAD colors as provisional. Check cavities, light transmission, wall thickness, normals on both sides, and layer order. Calibrate clear plastic, frosted surfaces, and glass individually. Opacity alone is insufficient. Refine small bevels, highlights, and seams. Review close-ups under direct and oblique backlighting.
4. [Review demonstrations](video.md) first. Extract initial states, sequence, travel, angles, pauses, and tool-to-object relationships from footage, manuals, and records. Keep frame numbers, timestamps, units, coordinate references, sources, and deviations. Calibrate perspective before converting image displacement to millimeters. Use calibrated joint positions and distinguish inferred trajectories from recordings.

## Configure rigid-body replay

Copy the generated `rig.json`, retain `layout_sha256`, and edit `title`, `parts`, `joints`, and `events` in the copy. The example below shows fields to merge for a slide moving along X with an attached pointer rotating about Z. Match parts, pivots, limits, and timing to evidence before applying it to real instruments. For material changes alone, leave both arrays empty.

```json
{
  "title": "Linear stage",
  "parts": {
    "P0001": {"label": "Base", "finish": "aluminium", "color": "#A6B1BA"},
    "P0002": {"label": "Slide", "finish": "polymer", "color": "#314052"},
    "P0003": {"label": "Indicator", "finish": "enamel", "color": "#D66F23"}
  },
  "joints": [
    {
      "id": "Slide", "type": "prismatic",
      "axis": [1,0,0], "pivot_mm": [-25,0,8],
      "limits": [0,50], "keys": [[0,0],[1,50],[3,50],[4,0]],
      "parts": ["P0002"], "evidence": "illustrative"
    },
    {
      "id": "Turn", "type": "revolute", "parent": "Slide",
      "axis": [0,0,1], "pivot_mm": [-25,0,18],
      "limits": [0,360], "keys": [[0,0],[1,0],[3,360],[4,360]],
      "parts": ["P0003"], "evidence": "illustrative"
    }
  ],
  "events": [
    {"t": 0, "label": "Moving", "part": "P0002"},
    {"t": 1, "label": "Rotating", "part": "P0003"},
    {"t": 3, "label": "Returning", "part": "P0002"},
    {"t": 4, "label": "Home"}
  ]
}
```

- **Parts and finishes.** Use IDs from the current report. The rig is bound to the input digest, layout, orientation, and units. Rematch parts after a revision and never edit the fingerprint to bypass validation. Choose `satin`, `aluminium`, `steel`, `enamel`, `polymer`, `rubber`, or `glass` for `finish`. Explicit sRGB `#RRGGBB` takes priority over CAD color, then the finish default. Override `metalness`, `roughness`, and `opacity` with values from 0 to 1. Add textures, refraction, and volume absorption in a content creation tool or the target web application.
- **Joints.** Order `joints` from parent to child. The default `parent` is `Device`. Start each joint ID with an ASCII letter and use only letters, digits, and underscores. Assign each moving part to one joint. Unlisted parts stay fixed. Children inherit parent transforms. Express every unit `axis` and `pivot_mm` in the common working frame at the imported initial pose. Positive angles follow the right-hand rule.
- **Timing.** Set `limits` to the minimum and maximum relative to the initial pose. Each entry in `keys` is `[seconds, relative travel in mm or angle in degrees]`. Start at `[0,0]` and increase time strictly. Repeat a value at different times to hold position. Playback uses linear interpolation and subdivides large rotations. For acceleration profiles, use measured samples or resample an explicitly justified interpolation.
- **Evidence and events.** Set `evidence` to `drawing`, `measured`, `video`, `log`, `estimated`, or `illustrative` as appropriate. Use `source` for private provenance. Titles, part labels, events, and evidence categories appear in display files. Keep sensitive logs and private paths out of those fields. Order `events` by increasing time within the animation, optionally associating each with a part.

## Beyond a rigid-body hierarchy

- Use the project runtime or a dedicated animation tool for transfers between devices, pick-and-place, tool changes, belts, cable carriers, cables, and liquid levels. Define approach, contact, hold, release, and departure times. When changing parents, preserve world pose with `T_local = inverse(T_parent) × T_world` or bake the trajectory relative to a fixed parent. Verify initial storage, grasp surfaces, opening clearance, and support after release.
- Check timing belt closure, tooth pitch, and pulley tangency. Update cable carriers by pitch and minimum bend radius. Include anchors, slack, and obstacle clearance for cables. Label simplifications and check that static curves clear moving mechanisms.
- Map log timestamps, snapshots, and events to entities. Reconstruct state directly at any seek time, independently of prior playback. Record dropped frames, resampling, and clock drift. Separate recorded results, authorized run summaries, and interpolation. Load browser trajectories on demand.
- Physics validation requires collision proxies, inertia, friction, joint constraints, time steps, and tests in the target engine. Live synchronization also requires checks for read-only signal mapping, units, clocks, disconnections, and stale data. The bundled tools send no hardware commands.
