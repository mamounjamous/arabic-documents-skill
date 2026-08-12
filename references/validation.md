# Validation Checklist

The skill's core promise: **a document that fails a correctness check never reaches the user.**
Run this before delivering any artifact.

- 🔴 = **blocks output.** Fix and re-render; do not ship.
- 🟡 = **native-feel warning.** Resolve unless the user opts out.

## Correctness (🔴 block)

- [ ] Every text container has **explicit RTL base direction** (not alignment-only).
- [ ] No **pre-flipped brackets** — every `(` `[` `{` `«` precedes its match in logical order.
- [ ] Every **bracketed / embedded Latin-or-number run is isolated** (`<bdi>` / FSI…PDI).
- [ ] **Consistent numeral set** per policy — no mixed ٥/5 (except explicit field policy).
- [ ] **No tofu / missing glyphs** — the embedded font covers every character used.
- [ ] **No broken shaping** — connected letters actually connect; not reversed-string fake-RTL.
- [ ] **Lists:** marker on right, indent leftward, numerals in-policy, nested levels correct.
- [ ] **Tables:** columns right→left, each cell RTL, numeric columns handled.
- [ ] **Copy-paste integrity:** selecting the output yields clean, correctly-ordered Unicode.
- [ ] **PDF only:** rendered through a BPA + shaping-compliant engine.

## Nativeness (🟡 warn)

- [ ] Arabic punctuation glyphs used (`،` `؛` `؟` `»` `«`) — not Latin equivalents.
- [ ] Correct **locale month names** (e.g. كانون الثاني vs يناير) for the chosen region.
- [ ] Generous **line-height**; no kashida "rivers".
- [ ] Headings in a display face.
- [ ] Tashkeel policy matches the document type; no orphaned/corrupted diacritics.
- [ ] Proper names (esp. family names) preserved exactly.

## How to test copy-paste integrity

Select the rendered Arabic, copy it, paste into a plain-text editor. Correct output pastes as
clean logical-order Unicode. If it pastes reversed or garbled, the renderer faked RTL by
reversing characters — a 🔴 failure.
