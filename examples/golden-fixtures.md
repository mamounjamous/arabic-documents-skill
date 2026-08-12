# Golden Regression Fixtures

Strings and structures that **must render correctly in all four formats** (HTML, DOCX, PPTX,
PDF). Use them to sanity-check any change to the pipeline.

## Master fixture (exercises everything)

```
الطل عام ١٩٦٠ (Al-Tal): زُرْ www.example.com — الهاتف ٠١١٢٣٤٥٦٧
```

Exercises:
- RTL base direction
- Eastern Arabic-Indic digits (`١٩٦٠`)
- Parentheses mirroring around a Latin run (`(Al-Tal)`)
- Isolated Latin brand name
- URL that stays LTR/Western (`www.example.com`)
- Em dash (`—`)
- Tashkeel on a word (`زُرْ`)
- Phone number kept Western per policy (`٠١١٢٣٤٥٦٧` shown here Eastern — flip to `01123456 7`
  under a western/phone policy)

**Pass criteria:** parentheses face the right way, the Latin brand and URL read left-to-right
in place without dragging surrounding punctuation, digits are one consistent set, letters are
connected, and copy-paste returns clean logical-order text.

## Element fixtures

### Nested list (3 levels)
```
- المستوى الأول
  - المستوى الثاني (تفصيل)
    - المستوى الثالث — www.example.com
```
Pass: every marker on the right, each level indents further **left**, the URL stays LTR,
numbering (if ordered) uses the active numeral policy at every level.

### Table (4 columns, one numeric)
| البند | الوصف | الكمية | الرمز |
|---|---|---|---|
| قماش | قطن دمشقي | ١٢ | TX-01 |
| خيط  | حرير | ٨ | TH-05 |

Pass: **البند** column sits on the far right, **الرمز** on the far left; numeric column
consistent and aligned; the Latin codes (`TX-01`) read LTR inside RTL cells.

### Date in both calendars
```
١٢ آب ٢٠٢٦ م — الموافق ٢٨ صفر ١٤٤٨ هـ
```
Pass: Levantine month name `آب` (not `أغسطس`) for a Levantine locale; both calendars present;
`م`/`هـ` markers on the correct side.

### Bracket stress
```
(بدون عزل) ⁨(Al-Tal)⁩ [الرمز: TX-01] «اقتباس»
```
Pass: all pairs mirror correctly and stay matched; the isolated Latin run does not invert its
brackets; guillemets used for the quotation.
