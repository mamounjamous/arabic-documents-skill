# Per-Format Enforcement

This skill is the **Arabic-correctness layer** on top of existing document tooling — it does
not replace DOCX/PPTX/PDF/HTML generators, it drives them correctly. Prefer **HTML→Chromium or
WeasyPrint for the PDF path** to inherit correct bidi + shaping.

## Enforcement matrix

| Concern | HTML | DOCX | PPTX | PDF |
|---|---|---|---|---|
| Base direction | `dir="rtl"` + logical CSS | `w:bidi` + `w:rtl` | `rtl="1"` per paragraph | resolve pre-render |
| Alignment | follows dir | follows dir | `algn="r"` | follows dir |
| Isolation | `<bdi>` / `unicode-bidi:isolate` | FSI…PDI in run | FSI…PDI in run | FSI…PDI pre-render |
| Bracket mirroring | native (BPA) | native (BPA) | native (BPA) | **needs BPA engine** |
| Lists | `padding-inline-start` | RTL numbering def | RTL numbering def | via HTML |
| Tables | `dir="rtl"` on table + cells | RTL table + cells | RTL table + cells | via HTML |
| Fonts | `@font-face` | embed | embed | embed + subset |
| Shaping | browser | Word engine | PPT engine | **HarfBuzz / Chromium** |

## Worst → best for Arabic (know the traps)

- **PDF — hardest.** Text must be shaped and bidi-resolved *before* glyphs hit the page. Naive
  libraries (basic ReportLab, jsPDF, old wkhtmltopdf) render disconnected, reversed letters and
  inverted brackets. Use a BPA + shaping-aware path (HTML→Chromium/WeasyPrint, or HarfBuzz).
- **PPTX — subtle.** Setting a text box to "align right" is not enough; each paragraph needs
  `rtl="1"`. Otherwise Arabic looks right-aligned but punctuation/embedded-Latin drift. Mirror
  slide layouts (title/content flow from the right).
- **DOCX — good support, easy to half-fix.** Needs `w:rtl` on runs *and* `w:bidi` on paragraphs
  *and* section-level bidi. Renders fine in the author's Word, breaks on a colleague's machine
  if run properties are missing.
- **HTML — easiest.** `dir="rtl"`, `lang="ar"`, CSS **logical** properties. Defer full web
  layout to a dedicated web skill if available; this skill handles the document-content layer.

## Lists

- Marker on the **right**; text flows RTL; nesting indents **leftward**.
- HTML: `dir="rtl"` on `<ul>`/`<ol>`; use `padding-inline-start` — **never** `padding-left`.
- DOCX/PPTX: the numbering definition itself must be RTL; verify **nested levels** (common bug:
  level 1 correct, sub-levels revert to LTR indent).
- Numbered lists use the **numeral policy** (١، ٢، ٣ in Eastern mode). Latin "1. 2. 3." in an
  Eastern doc is an instant tell.

## Tables

- **Column order reverses:** the first logical column sits on the **right**, last on the left.
  LTR column order in an Arabic doc reads as generated.
- Set RTL on the table **and** each cell — a table marked RTL with LTR cells is a half-fix.
- **Numeric columns:** digits are internally LTR; align numeric columns consistently and keep
  decimal/thousands separators in the correct set.
- Mirror borders, merged-cell spans, and header alignment.
