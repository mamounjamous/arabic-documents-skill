# Arabic Document Skill — Correctness Spec & Validation Checklist

**Status:** Design (no implementation yet)
**Scope:** General-purpose Arabic / bilingual (AR + EN) document generation
**Target formats:** HTML · DOCX · PPTX · PDF
**Goal:** Every artifact must feel like a *native Arabic document* — presentable to officials, teams, or customers with zero Arabic-styling worry — from the very first line.

---

## 0. The One Principle

> **Never fix Arabic layout visually. Fix it structurally.**

Almost every broken Arabic artifact fails because it sets *alignment* (`align right`) instead of *direction* (RTL base). Alignment moves the text block; **direction** governs where punctuation sits, which way brackets face, where bullets go, and how mixed text orders. Get direction right at the container level and ~80% of defects vanish on their own.

Three structural guarantees carry the whole skill:

1. **Base direction = RTL** at every container (paragraph, list, cell, text box) — never alignment-only.
2. **Isolate embedded runs** (Latin, numbers, URLs) so they can't reorder the Arabic around them.
3. **Use a bidi/shaping-compliant renderer** (Unicode Bidi Algorithm + Bracket Pairing Algorithm + OpenType shaping).

Everything below is the detailed expression of these three.

---

## 1. Terminology

| Term | Meaning |
|---|---|
| **Base direction** | The paragraph/container's inherent reading direction (RTL for Arabic). Controls order & punctuation placement. |
| **Alignment** | Purely where the block sits (left/right edge). Cosmetic. Not a substitute for direction. |
| **Bidi (UBA)** | Unicode Bidirectional Algorithm — resolves mixed LTR/RTL into visual order. |
| **BPA** | Bracket Pairing Algorithm (UBA ≥ 6.3, 2013) — keeps matched brackets in the same direction so they mirror correctly. |
| **Shaping** | Selecting each letter's contextual form (isolated/initial/medial/final) + ligatures. Done by the font's OpenType tables. |
| **Isolation** | Marking a run so surrounding text's direction can't leak into it (FSI…PDI / `<bdi>` / `unicode-bidi: isolate`). |
| **Mirrored char** | A character (e.g. `(` `)` `[` `]` `«`) whose glyph flips in RTL context. Same code point, flipped drawing. |
| **Tashkeel / Harakat** | Arabic diacritics (َ ُ ِ ّ ْ). Combining marks; essential in some contexts, noise in others. |
| **Kashida / Tatweel** | The stretchable connecting stroke (ـ) used for true Arabic justification. |

---

## 2. Correctness Rules

### 2.1 Base Direction (the root fix)

| Format | ✗ Cosmetic (broken) | ✓ Structural (correct) |
|---|---|---|
| HTML | `text-align:right` | `dir="rtl"` on block + CSS **logical** properties |
| DOCX | paragraph "align right" | `<w:bidi/>` on paragraph **and** `w:rtl` on runs |
| PPTX | text box "align right" | `<a:pPr rtl="1" algn="r">` on **every** paragraph |
| PDF | reversed strings | base-dir RTL **resolved before render** via compliant engine |

- Set direction at **every** container, not just the top: paragraphs, list items, table cells, text boxes, headers/footers.
- Alignment then follows from direction; set it explicitly only for intentional exceptions (e.g. a centered title).

### 2.2 Punctuation

- Use **Arabic punctuation glyphs**, not Latin:

  | Use | Not | Char |
  |---|---|---|
  | `،` Arabic comma | `,` | U+060C |
  | `؛` Arabic semicolon | `;` | U+061B |
  | `؟` Arabic question mark | `?` | U+061F |
  | `٫` Arabic decimal separator | `.` (in Eastern-digit numbers) | U+066B |
  | `٬` Arabic thousands separator | `,` (in Eastern-digit numbers) | U+066C |
  | `»  «` guillemets (quotes) | `" "` | U+00BB / U+00AB |

- With correct base direction, sentence-final punctuation lands at the correct (left visual) end automatically. **If punctuation still drifts, the base direction is wrong — fix that, don't hand-nudge.**
- Latin `?` / `,` inside Arabic is an instant "machine-translated" tell even when position is correct.

### 2.3 Numerals — user-selectable policy

Model as a **policy object**, applied as a *final normalization pass* (so users can flip and regenerate without editing content):

```
numeralPolicy:
  digits:      eastern | western | context-aware   # user chooses
  dates:       follow-digits | always-western       # invoices/ISO often western
  phone/url/id: always-western                       # rarely localized
```

- **Eastern** = ٠١٢٣٤٥٦٧٨٩ (Arabic-Indic) — traditional/formal.
- **Western** = 0123456789 — technical/modern.
- **Context-aware** = Eastern in prose, Western in technical/mixed runs.
- **Hard rule:** never mix sets in one document (both ٥ and 5) unless a column/field policy explicitly says so.
- Digits are **internally LTR** even inside RTL text — matters for alignment inside tables.

### 2.4 Brackets & Mirrored Characters

- **There is no separate "Arabic parenthesis."** `(` `)` `[` `]` `{ }` `«` `»` are *mirrored* characters — same code point, glyph flips in RTL.
- **Always type in logical order — opening first, closing second. Never pre-flip.**

  ```
  ✗ )الطل(     ← pre-flipped; breaks on copy-paste, double-inverts in correct renderers
  ✓ (الطل)     ← logical order; renderer mirrors correctly
  ```

- **Inverted brackets = a direction/pairing failure, not a character problem.** Two causes:
  1. Wrong base direction → mirroring never fires. → fix container direction.
  2. Brackets wrap a **Latin/number run** and resolve in different directional runs → they mirror independently. → **isolate the run** (§2.5).
- Distinct Arabic ornamental brackets exist only for special use: `﴾ ﴿` (U+FD3E/FD3F) for Quranic verse markers.
- Requires a **BPA-compliant renderer**. Naive PDF libraries lack BPA → route PDF through HTML→Chromium/WeasyPrint or a HarfBuzz-backed path.

### 2.5 Isolation of Embedded Runs

Any Latin word, brand name, number, URL, email, code, or acronym inside Arabic **must be isolated** so it can't reorder surrounding text or split bracket pairs.

```
✗ Arabic (Al-Tal) Arabic     → risk of )Al-Tal( inversion
✓ Arabic ⁨(Al-Tal)⁩ Arabic    → FSI…PDI keeps the chunk intact & correctly mirrored
```

- Unicode: `U+2068 FSI` … `U+2069 PDI` (or LRM/RLM `U+200E/200F` for point fixes).
- HTML: `<bdi>…</bdi>` or `unicode-bidi: isolate`.
- This is the **most common residual bug** after base direction is fixed.

### 2.6 Lists (bulleted & numbered)

- Marker on the **right**; text flows RTL; nesting indents **leftward**.
- HTML: `dir="rtl"` on `<ul>`/`<ol>`; use `padding-inline-start` (logical) — **never** `padding-left`.
- DOCX/PPTX: the numbering definition itself must be RTL; verify **nested levels** (common bug: level 1 correct, sub-levels revert to LTR indent).
- Numbered lists use the **numeral policy** (١، ٢، ٣ in Eastern mode). Latin "1. 2. 3." in an Eastern doc is an instant tell.

### 2.7 Tables

- **Column order reverses:** first logical column sits on the **right**, last on the left. LTR column order in an Arabic doc screams "generated."
- Set RTL on table **and** each cell — a table marked RTL with LTR cells is a half-fix.
- **Numeric columns:** digits are internally LTR; align numeric columns consistently; keep decimal/thousands separators in the correct set (§2.2).
- Mirror borders, merged-cell spans, and header alignment.

### 2.8 Fonts & Shaping

- Font choice is **correctness, not cosmetics** — a font without Arabic OpenType tables produces disconnected/broken letters (or tofu □).
- Vetted set:

  | Use | Font |
  |---|---|
  | Literary / formal / heritage | **Amiri** (Naskh) |
  | Universal safe body | **Noto Naskh Arabic**, **Noto Sans Arabic** |
  | Modern UI / slides | **Cairo**, **Tajawal**, **IBM Plex Sans Arabic** |
  | Display / headings | **Reem Kufi** |

- **Embed** fonts in DOCX/PPTX/PDF; reference/`@font-face` in HTML — never rely on system defaults for consistent output.

### 2.9 Dates, Calendar & Locale

- Support **Gregorian + Hijri**, Arabic month names, numeral-policy-aware.
- **Month names differ by locale** — a frequent bug:

  | Locale | January … |
  |---|---|
  | Levantine / Iraqi | كانون الثاني، شباط، آذار … |
  | Egyptian / Gulf / MSA-modern | يناير، فبراير، مارس … |

- Ship **locale profiles**: Levantine, Gulf, Egyptian, Maghrebi, MSA-neutral (differ in numerals habits, month names, formality).

### 2.10 Tashkeel (diacritics)

- Policy **per document type**: ON for poetry, names, certificates, anything read aloud; OFF for body prose.
- Preserve faithfully when present — combining marks are easily stripped or orphaned in processing.

### 2.11 Typographic Polish (the "feels native" layer)

- **Line-height / leading:** Arabic needs more than Latin (tall letters + diacritics). Set generous line spacing.
- **Justification:** prefer clean ragged or well-spaced justify; avoid kashida "rivers." Only apply kashida where the engine supports it well.
- **Headings** in a display face (Reem Kufi) for a *designed*, not defaulted, feel.
- **No line breaks inside a connected letter cluster.**
- Names (esp. family/proper names, e.g. جاموس) are **sacred tokens** — preserve exact spelling & tashkeel; never transform.

---

## 3. Per-Format Enforcement Matrix

| Concern | HTML | DOCX | PPTX | PDF |
|---|---|---|---|---|
| Base direction | `dir="rtl"` + logical CSS | `w:bidi` + `w:rtl` | `rtl="1"` per para | resolve pre-render |
| Alignment | follows dir | follows dir | `algn="r"` | follows dir |
| Isolation | `<bdi>` / isolate | FSI…PDI in run | FSI…PDI in run | FSI…PDI pre-render |
| Bracket mirroring | native (BPA) | native (BPA) | native (BPA) | **needs BPA engine** |
| Lists | `padding-inline-start` | RTL numbering def | RTL numbering def | via HTML |
| Tables | `dir="rtl"` on table+cells | RTL table + cells | RTL table + cells | via HTML |
| Fonts | `@font-face` | embed | embed | embed/subset |
| Shaping | browser | Word engine | PPT engine | **HarfBuzz / Chromium** |

**Backend strategy:** this skill is the *Arabic-correctness layer* on top of existing skills — `docx`, `pptx`, `pdf`, and `neo-ui-ux-skills` (for web) — not a replacement. Prefer **HTML→Chromium/WeasyPrint** for the PDF path to inherit correct bidi+shaping.

---

## 4. Validation Checklist (the linter — fails the artifact)

The skill's core promise: **a document that fails any correctness check never reaches the user.** Severity: 🔴 blocks output · 🟡 warns.

### Correctness (🔴 block)
- [ ] 🔴 Every text container has **explicit RTL base direction** (not alignment-only).
- [ ] 🔴 No **pre-flipped brackets** — every `(` `[` `{` `«` precedes its match in logical order.
- [ ] 🔴 Every **bracketed / embedded Latin-or-number run is isolated**.
- [ ] 🔴 **Consistent numeral set** per policy — no mixed ٥/5.
- [ ] 🔴 **No tofu / missing glyphs** (font covers all characters used).
- [ ] 🔴 **No broken shaping** (connected letters actually connect; not reversed-string fake-RTL).
- [ ] 🔴 **Lists:** marker on right, indent leftward, numerals in-policy, nested levels correct.
- [ ] 🔴 **Tables:** columns right→left, each cell RTL, numeric columns handled.
- [ ] 🔴 **Copy-paste integrity:** selecting output yields clean, correctly-ordered Unicode.

### Nativeness (🟡 warn)
- [ ] 🟡 Arabic punctuation glyphs used (، ؛ ؟ » «) — not Latin equivalents.
- [ ] 🟡 Correct **locale month names** (كانون الثاني vs يناير).
- [ ] 🟡 Generous **line-height**; no kashida rivers.
- [ ] 🟡 Headings in a display face.
- [ ] 🟡 Tashkeel policy matches document type.
- [ ] 🟡 Orphaned/corrupted tashkeel detected.

---

## 5. Golden Regression Fixture

One string that exercises everything — must render correctly in **all four formats**:

```
الطل عام ١٩٦٠ (Al-Tal): زُرْ www.example.com — الهاتف ٠١١٢٣٤٥٦٧
```

Exercises: RTL base · Eastern digits · parentheses mirroring · isolated Latin brand · URL (stays LTR/Western) · em-dash · tashkeel (زُرْ) · phone number (Western per policy). If this is correct everywhere, the pipeline is sound.

Add per-element fixtures: a 3-level nested list, a 4-column table with one numeric column, a heading + body pair, a date in both calendars.

---

## 6. Skill Architecture (spine)

```
User content (AR / EN / mixed)  +  options (format, locale, numeralPolicy, tashkeel, docType)
        │
        ▼
┌──────────────────────────────────────────────┐
│  ARABIC CORE  (format-free)                    │
│  1. Normalize:                                 │
│     • Arabic punctuation substitution          │
│     • numeral policy pass                       │
│     • insert isolation around LTR/number runs   │
│     • un-flip inherited pre-flipped brackets    │
│     • Arabic guillemets for quotes              │
│     • locale month names                        │
│  2. Resolve base direction per container        │
│  3. Preserve name/tashkeel tokens               │
└──────────────────────────────────────────────┘
        │
   ┌────┼────────┬──────────┬──────────┐
   ▼    ▼        ▼          ▼          ▼
 HTML  DOCX     PPTX       PDF   ← renderers (thin; direction+embed only)
   └────┴────────┴──────────┴──────────┘
        │
        ▼
┌──────────────────────────────────────────────┐
│  VALIDATOR  → runs §4 checklist                │
│  🔴 any fail → block + report; 🟡 → warn        │
└──────────────────────────────────────────────┘
        │
        ▼
   Delivered artifact (guaranteed native-correct)
```

### Proposed skill layout
```
arabic-documents/
  SKILL.md                 # triggers: "Arabic document", "مستند عربي", bilingual report/deck, RTL doc…
  references/
    bidi-rules.md          # UBA/BPA, isolation, mirroring
    punctuation.md         # glyph substitution table
    numerals.md            # policy + digit tables
    locales.md             # month names, per-region habits
    fonts.md               # vetted list + embedding notes
    per-format.md          # §3 matrix, gotchas
    validation.md          # §4 checklist as rules
  assets/fonts/            # embeddable vetted fonts
  scripts/                 # normalizer + validator (shared core)
```

---

## 7. Definition of Done

An artifact is "native-correct" when:

1. RTL base direction on every container.
2. Arabic punctuation glyphs.
3. Isolated Latin/number/URL runs.
4. Consistent, policy-correct numerals.
5. Lists: marker-right, indent-left, in-policy numbering, correct nesting.
6. Tables: columns right→left, cells RTL, numeric columns handled.
7. Brackets in logical order, mirroring correctly (BPA renderer).
8. Proper shaping, no tofu, embedded Arabic font.
9. Correct locale month names.
10. Generous leading; no kashida rivers; display headings.
11. Copy-paste yields clean Unicode.

Items 1–8, 11 = **correct** (blocks output if violated). Items 9–10 = **native feel** (the difference between "technically Arabic" and "clearly made by someone who works in Arabic").

---

## 8. Open Decisions (before build)

1. **Shaping ownership:** does the skill shape/bidi-resolve itself (hard deps: `python-bidi` + `arabic-reshaper` / HarfBuzz) — robust PDF, or lean entirely on browser/Office engines — pure orchestration, fragile PDF? *(This determines PDF robustness and dependency footprint.)*
2. **Default locale:** MSA-neutral, or ask per document?
3. **Numeral default** when user doesn't specify: Eastern, Western, or always prompt?
4. **PDF backend:** Chromium (Playwright) vs WeasyPrint vs HarfBuzz-direct.
5. **How strict is 🔴?** Hard block, or block-with-override?
```
