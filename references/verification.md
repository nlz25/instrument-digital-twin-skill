# Verification checklist

Select checks for the requested deliverable. For each, record evidence, method, measurements or observations, conclusion, and residual risk. Track unrun checks, missing references, and inapplicable checks separately.

## Source and geometry

- **Identity and completeness.** Compare model suffix, revision, accessories, assembly tree, instance counts, and missing external references. Internal parts may differ from visible solids. Document omitted, merged, or substituted objects and reasons. Keep original file digests.
- **Geometry.** Check CAD validity, closure where required, empty geometry, unusual normals, and backfaces. Compare world bounds across source geometry, triangulated meshes, and reopened outputs. Independently verify at least one critical dimension such as mounting pitch, axis height, or mating clearance. Compare `|measured − reference|` against a justified tolerance. Document unit and coordinate conversions. Distinguish tessellation error, revision differences, and measurement uncertainty.
- **Physical match.** Check silhouettes, base, front and back, interfaces, orientation, and counts from front, side, top, and assembly views. Match photo angles for close-ups of a moving chain where present and a visible material. Inspect thin walls, seams, recesses, transparency, intersections, floating parts, and markings. Store verification screenshots separately from originals.
- **Release criteria.** Correct wrong models, conflicting scales, missing critical parts, corrupt files, and critical collisions. If unresolved, deliver only a clearly scoped diagnostic or illustration. Use independent data for external calibration.

## Runtime and replay

- Follow a key operation from the [video evidence](video.md) or manual and reset it. Check each control and response. Verify that displays and records agree after camera changes, pauses, and seeks. Flag steps without visual evidence.
- Validate the GLB with an independent reader. Run `node "$S/scripts/viewer.mjs" "$VIEW/model.glb" --modules "$DEPS/node_modules"` or an equivalent tool. Resolve errors and explain relevant warnings. Open the exact deliverable offline and inspect the console and network requests. Test narrow screens, orbit, zoom, selection, focus, isolation, and reset. The built-in viewer sets `body[data-ready="true"]` after loading. Also inspect the rendered scene. For an existing site, retest paths, caching, fullscreen, and content security policy.
- Sample the start, travel limits, approach, contact, midpoint, release, end, and backward seeks. Verify parent-child motion and limits in world coordinates. Measure critical clearances, pose continuity across contact, and repeatability when seeking to the same time. Use bounds to screen for potential intersections and exact CAD or collision geometry for critical gaps. Check the final frame and restart for jumps. Clearly label illustrative motion.
- Record file sizes, mesh and triangle counts, and test environment. For performance claims, measure initial load, interactive frame times, peak memory, and representative scenes. File size alone cannot establish frame rate. Prefer on-demand rendering, pixel ratio limits, geometry reuse, and level-of-detail switching. Retest detail and performance.
- Reopen USD with OpenUSD and check `defaultPrim`, meter scale, Z-up orientation, references, materials, hierarchy, and animation samples. Compare GLB and USD world positions and orientations at the start, midpoint, and end. Attach target-runtime test results for physics or live synchronization.

## Delivery

Keep private source records, drawings, `inventory.json`, `report.json`, `rig.json`, reconstruction scripts, tool versions, and test records. Share only authorized models, entry points, credits, and brief verification notes needed for the task. Inspect for absolute paths, original filenames, private identifiers, sensitive frames, logs, and secrets. Review embedded HTML with the same care as the model. Keep originals read-only and exclude caches, dependencies, and temporary test files.

Report the entry point, scope, key dimensional evidence and errors, verified actions, unverified capabilities, and the most valuable next measurement. Explain why any required test could not run.
