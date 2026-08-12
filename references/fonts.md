# Fonts & Embedding

Font choice is **correctness, not cosmetics.** A font without Arabic OpenType shaping tables
produces disconnected/broken letters or tofu (□). Always use a vetted Arabic font and **embed
it** in the output.

## Vetted fonts

| Use | Font | Style |
|---|---|---|
| Literary / formal / heritage | **Amiri** | Naskh, elegant, book-quality |
| Universal safe body | **Noto Naskh Arabic**, **Noto Sans Arabic** | Broad coverage, reliable shaping |
| Modern UI / slides | **Cairo**, **Tajawal**, **IBM Plex Sans Arabic** | Clean, contemporary |
| Display / headings | **Reem Kufi** | Geometric Kufi, gives a "designed" feel |

All are open-licensed (SIL OFL) and safe to embed/redistribute.

## Embedding per format

- **HTML** — `@font-face` with a self-hosted or bundled font file; never rely on system fonts
  for consistent output.
- **DOCX** — embed fonts in the document (Word: *File → Options → Save → Embed fonts*), or the
  generator's embedding option.
- **PPTX** — embed fonts in the presentation so it renders identically on any machine.
- **PDF** — embed and subset the font in the PDF; ensure the pipeline shapes Arabic (HarfBuzz
  or a browser engine) before embedding glyphs.

## Typographic settings

- **Line-height / leading:** Arabic needs more than Latin (tall letters + diacritics). Use
  generous line spacing (e.g. 1.6–1.9 for body).
- **Headings:** a display face (Reem Kufi) separates them from body and reads as designed.
- **Justification:** prefer clean ragged-left or well-spaced justify. Avoid kashida "rivers";
  only apply kashida (tatweel) where the engine supports it well.
- **Never break** inside a connected letter cluster.
