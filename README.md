# Peptide Container Label Specs & 1:1 Box Dielines (SVG / PDF / JSON)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25578518.svg)](https://doi.org/10.5281/zenodo.25578518)

Open-source packaging reference datasets and 1:1 millimeter-scale vector box dielines maintained by **[Yili Peptide](https://yilipeptide.com/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_brand)** for research-use peptide brand owners, packaging engineers, and graphic designers.

All files in this repository are free to download, adapt, and import into **Adobe Illustrator, Figma, CorelDRAW, Inkscape, or CAD tools**.

> **Engineering Notice:** Container outer diameters, crimp-cap heights, and pump collars vary by 0.5–3 mm across glass and molding factories. Always measure your actual physical vials, spray bottles, or injection pen housings before sending artwork to print or die-cut tooling.

---

## 1. Container & Flat Label Size Reference (`specs/peptide-container-label-specs.json`)

Machine-readable JSON dataset: [`specs/peptide-container-label-specs.json`](./specs/peptide-container-label-specs.json)

Need an interactive millimeter/inch SVG label blank generator with live bleed and safe-zone overlays? Use the free web tool:
**[Interactive Peptide Vial, Pen & Nasal Spray Label Size Chart & SVG Generator](https://yilipeptide.com/resources/peptide-vial-label-size-chart/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_label_tool)**

| Container | Ref OD × Height (mm) | Flat Label Trim (mm) | Flat Label Trim (in) | Bleed | Reference Stock Carton (mm) |
| --- | --- | --- | --- | --- | --- |
| 2 mL Compact Glass Vial | Ø 16 × 35 | 38 × 16 | 1.50 × 0.63 | 2 mm | Custom / foam tray |
| 3 mL Lyophilized Peptide Vial | Ø 16 × 38 | 40 × 20 | 1.57 × 0.79 | 2 mm | 41 × 21 × 66 (single) · 58 × 20 × 58 (dual) |
| 5 mL Mid-Size Glass Vial | Ø 22 × 40 | 50 × 20 | 1.97 × 0.79 | 2 mm | Custom / foam tray |
| 10 mL Peptide / Diluent Vial | Ø 22 × 50 | 50 × 30 | 1.97 × 1.18 | 2 mm | 45 × 27 × 75 |
| 20 mL Large Research Vial | Ø 30 × 58 | 75 × 32 | 2.95 × 1.26 | 2 mm | Custom / foam tray |
| 10 mL Metered Nasal Spray Bottle | Ø 22 × 94 | 65 × 28 | 2.56 × 1.10 | 2 mm | 45 × 25 × 120 (ref) · 49.5 × 28 × 132 (tall Ø 25×105) |
| 3 mL Single-Chamber Injection Pen | Ø 16–17 × 160–171 | 42 × 52 | 1.65 × 2.05 | 2 mm | Custom pen carton / PET blister / EVA rigid box |
| 4 mL Dual-Chamber Injection Pen | Ø 18 × 175 | 46 × 55 | 1.81 × 2.17 | 2 mm | Custom dual-chamber pen box / EVA tray |

---

## 2. Downloadable 1:1 Vector Box Dielines (`dielines/`)

All SVG templates use **1:1 millimeter coordinates** (vial & stock nasal spray SVGs use `Red solid = Cut`, `Green dashed = Crease`; the tall 49.5 × 28 × 132 mm factory CAD SVG/PDF uses `Black = Cut`, `Red = Crease`).

| Template | Finished Size | Box Structure | Container Fit | Files |
| --- | --- | --- | --- | --- |
| 3 mL Single-Vial Box | `41 × 21 × 66 mm` | Reverse tuck-end carton | Single 3 mL glass vial (Ø 16 × 38 mm ref) + tray | [SVG](./dielines/yili-3ml-single-vial-box-41x21x66mm.svg) · [Preview](./previews/vial-3ml-single-dieline-preview.webp) |
| 10 mL Single-Vial Box | `45 × 27 × 75 mm` | Reverse tuck-end carton | Single 10 mL vial / BAC water vial (Ø 22 × 50 mm ref) | [SVG](./dielines/yili-10ml-single-vial-box-45x27x75mm.svg) · [Preview](./previews/vial-10ml-single-dieline-preview.webp) |
| 3 mL Dual-Vial Box | `58 × 20 × 58 mm` | Reverse tuck-end carton | Two 3 mL vials side-by-side (peptide + diluent kit) | [SVG](./dielines/yili-3ml-dual-vial-box-58x20x58mm.svg) · [Preview](./previews/vial-3ml-dual-dieline-preview.webp) |
| 10 mL Stock Nasal Spray Box + Insert | `45 × 25 × 120 mm` | Reverse tuck-end + folded white insert | Stock 10 mL metered spray bottle (Ø 22 × 94 mm ref) | [Ref SVG](./dielines/yili-10ml-nasal-spray-box-45x25x120mm-ref.svg) · [Preview](./previews/nasal-spray-10ml-stock-ref-dieline-preview.webp) |
| 10 mL Tall Nasal Spray Box + Insert | `49.5 × 28 × 132 mm` | Reverse tuck-end + folded white insert | Tall 10 mL spray bottle (Ø 25 × 105 mm factory CAD) | [1:1 SVG](./dielines/yili-10ml-nasal-spray-49.5x28x132mm-box-and-insert.svg) · [1:1 PDF](./dielines/yili-10ml-nasal-spray-49.5x28x132mm-box-and-insert.pdf) · [Preview](./previews/nasal-spray-10ml-factory-dieline-preview.webp) |

### Visual Previews

| 3 mL Single Vial (`41 × 21 × 66 mm`) | 10 mL Single Vial (`45 × 27 × 75 mm`) | 3 mL Dual Vial (`58 × 20 × 58 mm`) |
| :---: | :---: | :---: |
| ![3 mL Single-Vial Box Dieline](./previews/vial-3ml-single-dieline-preview.webp) | ![10 mL Single-Vial Box Dieline](./previews/vial-10ml-single-dieline-preview.webp) | ![3 mL Dual-Vial Box Dieline](./previews/vial-3ml-dual-dieline-preview.webp) |

---

## 3. 3D-Printed Cold-Storage Hard-Shell Case Reference (`specs/3d-printed-case-cavity-specs.json`)

For resellers and laboratories comparing paperboard folding cartons against rigid cold-chain storage cases, [`specs/3d-printed-case-cavity-specs.json`](./specs/3d-printed-case-cavity-specs.json) summarizes reference container footprints and polymer trade-offs (**PETG** for 2–8 °C refrigerated and −20 °C freezer handling vs. **PLA+** for ambient display kits) across 2–20 mL vials, 3 mL single-chamber pens, and 4 mL dual-chamber pens.

Related technical guides on `yilipeptide.com`:

- **Folding Cartons, Rigid Boxes & CMYK Labels (MOQ 20/spec):** [Custom Peptide Packaging & Print Guide](https://yilipeptide.com/custom-peptide-packaging/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_custom_packaging)
- **Rigid 3D-Printed Vial & Pen Protective Cases ($0 Mold Fee, MOQ 20):** [Custom 3D-Printed Peptide Storage Cases](https://yilipeptide.com/3d-printed-peptide-storage-cases/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_3d_cases)
- **Dual-Chamber 4 mL Cartridges & Empty Pen Housings:** [Dual-Chamber Peptide Pens & Cartridges Guide](https://yilipeptide.com/dual-chamber-peptide-pens/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_dual_chamber)
- **Verified B2B Packaging & Fulfillment Case Studies:** [Real NDA-Redacted Orders & Print Proofs](https://yilipeptide.com/case-studies/?utm_source=github&utm_medium=owned_editorial&utm_campaign=yili_packaging_specs_202612&utm_content=readme_case_studies)
- **YouTube Walkthrough — 3 mL Vial Label 40×20 mm & Dielines:** [Watch Short #2 (34s)](https://youtube.com/shorts/funt5SASzPs)
- **YouTube Walkthrough — Carton vs EVA Rigid Box vs 3D PETG Case:** [Watch Short #3 (36s)](https://youtube.com/shorts/K5dbJoTZpOU)
- **Companion Engineering Repository:** [Single-Chamber & Dual-Chamber Injection Pen Cartridge Specs](https://github.com/yilipeptide/injection-pen-cartridge-specs) (3 mL vs. 4 mL hardware dimensions, 60U dial math, ISO 11608-2 needle compatibility & 6 pen-box insert layouts)

---

## 4. Print-Ready Artwork Checklist

1. **Color & Resolution:** Export final files in **CMYK** at **300 DPI** with all fonts converted to outlines (critical for small 5–6 pt SKU codes and batch fields on 3 mL vials).
2. **Bleed & Safe Zone:** Extend background artwork **2–3 mm** past outer red cut lines; keep logos, barcodes, and text at least **2 mm** inside green fold/crease lines.
3. **Vial Viewing Strip:** Leave a **5–10 mm** vertical unwrapped window on 3 mL lyophilized vials so laboratories can inspect the dry cake and reconstituted clarity without peeling the label.
4. **Physical Tolerance Check:** Always confirm actual glass vial shoulder height, crimp cap diameter, and pen clip clearance against physical samples prior to mass print runs.

---

## License

Released under the [MIT License](./LICENSE). Free for commercial and non-commercial packaging design workflows with attribution to **Yili Peptide (`yilipeptide.com`)**.
