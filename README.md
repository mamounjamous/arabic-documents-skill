# Arabic Documents Skill

A [Claude](https://claude.com/claude-code) skill for generating **native-quality Arabic and
bilingual (Arabic/English) documents** in **HTML, DOCX, PPTX, and PDF** — documents that are
correctly right-to-left *from the first line*, fit to hand to officials, teams, or customers
without worrying about Arabic styling.

## The problem it solves

Most tools treat Arabic as "English, flipped." They set text **alignment** to the right and
call it done. But alignment is cosmetic — it doesn't fix the things that actually make Arabic
look broken:

- Punctuation on the wrong side of the line
- **Inverted / reversed brackets and parentheses** — `)نص(` instead of `(نص)`
- Bullet lists and tables laid out left-to-right
- Mixed Arabic-Indic and Western numerals (`٥` next to `5`)
- Disconnected or garbled Arabic letters (broken shaping)

The root cause is almost always the same: setting *alignment* instead of *base direction*.

## The principle

> **Never fix Arabic layout visually. Fix it structurally.**

Three structural guarantees carry the whole skill:

1. **Base direction = RTL** on every container (paragraph, list, cell, text box) — never
   alignment-only.
2. **Isolate embedded runs** (Latin words, numbers, URLs) so they can't reorder the Arabic
   around them or invert bracket pairs.
3. **Use a bidi/shaping-compliant renderer** (Unicode Bidi Algorithm + Bracket Pairing
   Algorithm + OpenType shaping).

Get these right and ~80% of Arabic defects disappear on their own.

## What it does

- **RTL done structurally** for HTML, DOCX, PPTX, and PDF — not faked with alignment.
- **Correct brackets** — parentheses/brackets in logical order, mirrored correctly, with
  embedded Latin runs isolated so they never invert.
- **Arabic punctuation** — `،` `؛` `؟` `»` `«` substituted for Latin equivalents.
- **Selectable numeral policy** — Eastern (٠١٢٣), Western (0123), or context-aware, applied
  consistently.
- **RTL lists & tables** — marker-right lists that indent leftward; tables whose columns read
  right-to-left with numeric columns handled correctly.
- **Locale-aware dates** — correct Arabic month names per region (كانون الثاني vs يناير),
  Gregorian + Hijri.
- **Proper fonts & shaping** — vetted Arabic fonts embedded, no tofu, no disconnected letters.
- **A validation checklist** that blocks any document failing a correctness rule.

## Installation

This is a personal Claude skill. Clone it into your skills directory:

```bash
git clone https://github.com/mamounjamous/arabic-documents-skill.git ~/.claude/skills/arabic-documents
```

Then invoke it in Claude Code (`/arabic-documents`) or just ask for an Arabic document — the
skill triggers automatically on Arabic / RTL / bilingual document requests.

## Usage

Ask naturally, for example:

- "Create an Arabic formal letter in DOCX for the municipality of Al-Tal."
- "Build a bilingual AR/EN report as PDF with Eastern numerals."
- "This Arabic slide deck has reversed brackets and left-to-right tables — fix it."

The skill gathers the format, locale, numeral policy, tashkeel setting, and document type, then
normalizes → renders with structural direction → validates before delivering.

## Repository layout

```
arabic-documents-skill/
  SKILL.md                     # the operational skill Claude reads
  references/
    bidi-and-direction.md      # UBA/BPA, base direction, isolation, mirroring
    punctuation.md             # Arabic punctuation substitution table
    numerals.md                # numeral policy and digit tables
    locales.md                 # month names, per-region conventions
    fonts.md                   # vetted fonts + embedding notes
    per-format.md              # per-format enforcement (HTML/DOCX/PPTX/PDF), lists, tables
    validation.md              # pass/fail checklist (🔴 blocks, 🟡 warns)
  examples/
    golden-fixtures.md         # regression strings that must render correctly everywhere
```

## Roadmap

- **v1 (this release)** — instruction-based skill: correctness rules, per-format enforcement,
  validation checklist. Claude reads and applies them.
- **v2** — optional scripts: an automated normalizer (punctuation/numeral/isolation/bracket
  repair) and a validator that mechanically runs the checklist. Depends on choosing a
  shaping/bidi backend (HarfBuzz vs browser/Office engines).

## Contributing

Issues and PRs welcome — especially additional locale profiles, font recommendations, and
real-world "broken Arabic" cases to add as regression fixtures.

## License

[MIT](LICENSE)
