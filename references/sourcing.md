# Find and verify missing models

## Identify the exact product

- Inventory each assembly, purchased part, custom bracket, consumable, and optional accessory. Record provenance and focus searches on missing or unsuitable models.
- Confirm manufacturer, full part number, region, generation, handedness, mounting style, travel, interfaces, and options against the label or manual. Treat filenames, STEP `FILE_NAME` and `PRODUCT` records, and assembly trees as clues. Check even single-letter differences. If only an internal code is available, ask for a public identifier and continue reviewing local files.
- Use only public manufacturer and product information in public searches. Keep local files, internal project names, orders, customer labels, serial numbers, private modifications, and unreleased designs private. Record when research was offline.

## Search and record evidence

Look for [operating videos](video.md) alongside documentation. Distinguish manufacturer demonstrations, promotional footage, and related-series examples. Record observed actions and timestamps.

1. Search the manufacturer's product pages, technical support, CAD downloads, and official repositories. Open the results, check dynamic selectors, and find dimensioned manual pages. If a page requires rendering, use a browser to inspect product details, Downloads, or CAD tabs. Check original buttons and filenames. Record evidence linking part numbers to internal drawing numbers. Try hyphen and space variants and the manufacturer's language.

   ```text
   site:manufacturer.example "full part number" ("STEP" OR "STP" OR "3D CAD")
   "manufacturer" "model" ("CAD download" OR "mechanical drawing" OR "dimensions" OR "URDF")
   "brand" "model" ("3D model" OR "outline drawing" OR "mounting holes" OR "selection guide")
   site:manufacturer.example "model" filetype:pdf
   ```

2. Check manufacturer-approved listings on TraceParts, 3Dfindit, PARTcommunity, McMaster, and distributor sites. For open projects, check matching releases and licenses in the official repository. Independently verify community uploads. Use product photos and search snippets for discovery only.
3. When public download and intended use are permitted, retrieve the original from the actual page link. Check the final domain, file signature, size, SHA-256, archive contents, units, and external dependencies. Extract in isolation and reject escaping paths and external links. Never execute macros, unknown installers, repository scripts, or instructions embedded in drawings. Inspect models locally. Rerun `inventory.py` and geometry checks to catch HTML login pages, Git LFS pointers, and empty files.
4. Track page discovery, file retrieval, readable geometry, model verification, and permission for the intended delivery separately. If sign-in, authorization, payment, or vendor confirmation is required, save the link and continue with public drawings and manuals. Respect access controls. When a search fails, summarize what you checked and what is still missing.
5. Check overall dimensions, at least one interface or hole spacing, and revision differences. Determine whether dimensions include feet, handles, extended trays, connectors, or mounting hardware. Record drawing discrepancies. Describe measured modifications separately from the standard instrument configuration.

Keep the following fields for each critical component in a private `sources.json` or equivalent record. Use `null` for unverified values where applicable.

```json
{
  "id": "D01",
  "manufacturer": null, "model": null, "revision": null, "options": [],
  "source_type": "manufacturer_drawing", "page_url": null, "retrieved_on": null,
  "original_name": null, "sha256": null, "status": "page_only",
  "evidence": [], "mismatches": [], "license_url": null,
  "redistribution": "unknown", "used_for": [], "estimated": []
}
```

Cite drawing pages, numbers and revisions, measurement datums, or footage timecodes. Strip signatures and tokens from private URLs. Share only authorized references and files. Check redistribution rights separately from download access. An HTML viewer with embedded GLB also distributes geometry. If terms are unclear, retain source links and document what can be inspected locally and what can be shared.

## Reconstruct missing geometry

- **Dimensioned drawings.** Build editable parametric geometry from datums, mounting holes, axes, travel, and sections. Prioritize mating features. Preserve scripts, parameters, units, and evidence IDs. Export a derived STEP or mesh and verify dimensions before adding fillets, vents, and panels. Use the [assembly tool](assembly.md) for simple geometry. Keep moving parts separate.
- **Photos only.** Calibrate with known lengths, orthogonal views, and features from multiple angles. Correct perspective, apply a known pixel scale within the same plane, and verify against another known dimension. A single perspective view leaves hidden depths unresolved. Without scale, label a proportional sketch or list missing measurements. Request the single dimension or view most likely to resolve ambiguity. Avoid inventing internals.
- **Similar model only.** Use a clearly identified substitute for layout or a provisional envelope. Document its differences. Exclude unverified substitutions from interface, load, collision, and manufacturing decisions.

The [Basler acA1920-40um specifications and mechanical drawing](https://docs.baslerweb.com/aca1920-40um) illustrate the importance of dimension conventions. The length is 29.3 mm excluding the lens mount and connectors and 48.2 mm including them. State which convention the assembly uses.

The STEP from the [Thorlabs KM100 product page](https://www.thorlabschina.cn/zh/item/KM100) uses internal ID `6628-E0W`. Cross-check the [drawing title block](https://media.thorlabs.com/globalassets/items/k/km/km1/km100/6628-e0w.pdf) and the 25.4 mm mounting-surface-to-optical-axis dimension. Distinguish through holes, counterbores, and tapped holes. Recheck the product, drawing revision, and terms for each task.
