# Bidi, Base Direction & Isolation

## Alignment is not direction

- **Base direction** = the container's inherent reading direction (RTL for Arabic). Controls
  order, sentence-final punctuation placement, bullet side, bracket mirroring.
- **Alignment** = where the block sits (left/right edge). Cosmetic. **Not** a substitute.

A paragraph that is *right-aligned but LTR-based* is the classic failure: Arabic looks
right-aligned, but the period lands on the wrong side, bullets sit on the wrong side, and
`(١٩٦٠)` inverts. Fix the **base direction**, not the alignment.

| Format | ✗ Cosmetic | ✓ Structural |
|---|---|---|
| HTML | `text-align:right` | `dir="rtl"` on block + logical CSS properties |
| DOCX | paragraph "align right" | `<w:bidi/>` on paragraph **and** `w:rtl` on runs |
| PPTX | text box "align right" | `<a:pPr rtl="1" algn="r">` on **every** paragraph |
| PDF  | reversed strings | base-dir RTL **resolved before render** by a compliant engine |

Set direction on **every** container: paragraphs, list items, table cells, text boxes,
headers/footers. Alignment then follows automatically.

## Isolation of embedded runs

Any Latin word, brand, number, URL, email, acronym, or code span inside Arabic **must be
isolated**, or it can reorder surrounding text and split bracket pairs.

```
✗ Arabic (Al-Tal) Arabic     → risk of )Al-Tal( inversion
✓ Arabic ⁨(Al-Tal)⁩ Arabic    → FSI…PDI keeps the chunk intact & correctly mirrored
```

- Unicode: `U+2068` FIRST STRONG ISOLATE (FSI) … `U+2069` POP DIRECTIONAL ISOLATE (PDI).
- Point fixes: LRM `U+200E` / RLM `U+200F`.
- HTML: `<bdi>…</bdi>` or `unicode-bidi: isolate`.

This is the **most common residual bug** after base direction is fixed.

## Mirrored characters & the Bracket Pairing Algorithm

- `(` `)` `[` `]` `{` `}` `«` `»` are **mirrored**: same code point, glyph flips in RTL.
- Type them in **logical order** (open then close). Never pre-flip to `)…(`.
- Correct mirroring in mixed text needs the **Bracket Pairing Algorithm (BPA)**, added to the
  Unicode Bidi Algorithm in v6.3 (2013). Modern browsers, current Word/PowerPoint, and
  HarfBuzz-based engines implement it. Many PDF libraries and "reverse the string" hacks do
  **not** — which is why generated PDFs are the worst offenders for inverted brackets.

## Shaping

Arabic is cursive: every letter has up to four contextual forms (isolated/initial/medial/final)
plus mandatory ligatures (لا). This is handled by the font's OpenType tables at render time. A
font without Arabic shaping tables produces disconnected or reversed-looking letters. Never
pre-shape by reversing strings — it looks acceptable in one broken viewer and garbles on
copy-paste. Let a shaping-aware engine (browser, Office, HarfBuzz) do it.
