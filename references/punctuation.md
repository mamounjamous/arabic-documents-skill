# Arabic Punctuation

Substitute Arabic punctuation glyphs for Latin equivalents. Latin `?` or `,` inside Arabic
reads as machine-translated even when its position is correct.

| Use (Arabic) | Not (Latin) | Code point | Name |
|---|---|---|---|
| `،` | `,` | U+060C | Arabic comma |
| `؛` | `;` | U+061B | Arabic semicolon |
| `؟` | `?` | U+061F | Arabic question mark |
| `»  «` | `" "` | U+00BB / U+00AB | Guillemets (quotation) |
| `٫` | `.` | U+066B | Arabic decimal separator (with Eastern digits) |
| `٬` | `,` | U+066C | Arabic thousands separator (with Eastern digits) |
| `﴾ ﴿` | — | U+FD3E / U+FD3F | Ornate brackets (Quranic verse markers only) |

## Placement

With correct **base direction**, sentence-final punctuation sits at the correct (left visual)
end automatically. If punctuation still drifts, the base direction is wrong — fix that, do not
hand-nudge individual marks.

## Quotation marks

- Primary: guillemets `»…«` (opening `»`, closing `«` in logical order; they mirror in RTL).
- Do not use Latin straight quotes `"…"` or curly `"…"` in Arabic body text.

## Dashes & ellipsis

- Em dash `—` (U+2014) for parenthetical breaks; keep as-is (it is not mirrored).
- Ellipsis `…` (U+2026) rather than three periods.
