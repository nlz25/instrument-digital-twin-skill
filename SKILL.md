---
name: instrument-digital-twin
description: Build, update, and verify 3D digital twins of instruments and automated workstations from CAD, STEP files, meshes, drawings, real footage, or model numbers. Use for manufacturer CAD and dimension searches, assembly alignment, material checks, joint motion, log replay, offline GLB viewers, and OpenUSD export. When models are missing, look up public drawings and check revisions. Use demonstrations and manuals to reconstruct operating sequences, panel interactions, and mechanical motion.
---

# Instrument Digital Twin

Start with evidence from the physical instrument. Produce a small, viewable, measurable result early, then refine it for the intended use. Keep a drawing search, audit, or single-part update within the requested scope.

## 1. Define the deliverable and gather evidence

- Identify the manufacturer, full model, revision, accessories, mounting orientation, interfaces, and target environment from the request, workspace, nameplate, and existing project. Check the project's coordinates, asset interfaces, entry points, and tests. Preserve originals and existing edits. Work on derivatives in a separate directory.
- Set `S` to the absolute directory containing this file, `SRC` to the authorized source file or folder, and `WORK` to a separate output directory. Run `mkdir -p "$WORK"` and `python3 "$S/scripts/inventory.py" "$SRC" --out "$WORK/inventory.json"`. Add `--model "full model number"` when known. Review errors and duplicate groups, external assembly references, archives, and linked textures. If you only have a model number, start with a drawing search.
- **Available models.** Prefer the assembly and parts that match the actual instrument. Cross-check internal names, the assembly tree, dimensioned drawings, and photos. Use photos to identify modifications, colors, and motion. Record conflicts and check the affected features.
- **Missing or mismatched parts.** Follow the [sourcing guide](references/sourcing.md). For a publicly identifiable product, search online for manufacturer CAD by exact model, then dimensioned drawings, manuals, and trusted public libraries. Honor offline requests. Keep private drawings, customer identifiers, serial numbers, photos, and internal paths out of searches and external services. If no suitable model is available, build parametric replacements from known dimensions and label each reconstruction and estimate. Ask only for details that resolve a blocking ambiguity, grouping questions together.
- **Operating evidence.** For a full twin, interaction, or replay, follow the [video guide](references/video.md) even with complete CAD. When online research is permitted, search for manufacturer demonstrations and hands-on recordings of the same model alongside the documentation. Watch relevant segments, record timecodes, and check the model and firmware against the manual. Use the [local frame sampler](scripts/sample_video.py) to check private footage at actual timestamps. If playback is unavailable, identify the material you could read and any unverified steps.
- Preserve original instrument photos. Display authorized originals directly and annotate separate copies. Never substitute generated devices, illustrations, warped photos, or video overlays for 3D geometry.

## 2. Build a verifiable baseline

Choose the appropriate [build and export workflow](references/build.md) for the native project, STEP/IGES, mesh, GLB, or robot description. For separate STEP files or dimensioned drawings, first create a traceable [derived assembly](references/assembly.md). Build the requested files and read them back.

1. For a drawing or interface check, generate a private report with `build_twin.py --inspect-only`. Measure the assembly bounds and record units, front, datum plane, origin, and mounting transform. Check all three dimensions and at least one critical interface against independent evidence. List any checks that lack a reference.
2. Preserve components and instances initially. Check for missing and duplicated parts, negative scales, reversed normals, floating parts, and intersections. Separate moving parts from fixed ones. Maintain precise CAD, display meshes, collision proxies, and working frames separately.
3. Match materials, seams, fasteners, holes, rails, cables, and markings to the instrument. Prioritize visible areas, mating surfaces, measurements, and moving features. Omit unsupported branding and speculative internal mechanisms.
4. For a full presentation with no specified platform, deliver an offline interactive HTML viewer, GLB, and brief verification notes. Integrate with an existing site's build system when applicable. Export USD or integrate a physics engine on request. Require an explicit request for heavy offline rendering, external distribution, deployment, or connections to hardware.

## 3. Reconstruct behavior from evidence

Use the [motion guide](references/motion.md) to configure parts, joints, transforms, events, and timing. Start with supplied footage, controller records, and device documentation. Check initial pose, grasp, contact, release, and final state. For panel-based instruments, connect input, confirmation, state changes, display feedback, and reset into a usable sequence. If behavioral evidence is missing, describe the result as static geometry. Clearly mark illustrative motion and document estimates.

Distinguish static models, kinematic replay, validated physics, and live synchronization. Claim only the level implemented and verified. For telemetry, control, or physics, separately test clocks, joints, collisions, state consistency, and the target runtime. Default to offline or read-only access.

## 4. Verify and deliver

Run the [verification checklist](references/verification.md). At minimum check geometry, dimensions, provenance, output readback, and key views. For motion, test the start, middle, end, random seeks, reset, and contact frames. Fix errors in the source model, assembly transforms, or motion configuration and retest.

Provide an entry point, reproducible files, drawings and sources, verifiable video timecodes, checks passed, estimates, and remaining limitations. Reply in the user's language and follow the target project's language for public demos. Keep private working records separate from the shareable package.
