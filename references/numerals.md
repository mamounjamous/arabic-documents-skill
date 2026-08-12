# Numeral Policy

Numerals are a **user-selectable policy**, applied as a **final normalization pass** so a user
can flip the policy and regenerate without editing content.

```yaml
numeralPolicy:
  digits:        eastern | western | context-aware   # user chooses
  dates:         follow-digits | always-western        # invoices/ISO often want western
  phone/url/id:  always-western                         # rarely localized
```

## Digit sets

| Policy | 0-9 | Notes |
|---|---|---|
| **Eastern** (Arabic-Indic) | ٠ ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ | Traditional / formal. Common in Levantine heritage & official prose. |
| **Western** (ASCII) | 0 1 2 3 4 5 6 7 8 9 | Technical / modern contexts. |
| **Context-aware** | mixed by run | Eastern in prose, Western in technical/mixed runs & identifiers. |

Unicode: Arabic-Indic digits are U+0660–U+0669. (Extended/Persian variants U+06F0–U+06F9 exist
but are for Persian/Urdu — do not use for Arabic.)

## Hard rules

- **Never mix sets** in one document (both ٥ and 5) unless a specific column/field policy says
  so. Mixed sets are an instant "generated" tell and a 🔴 validation failure.
- **Digits are internally LTR** even inside RTL text — a number reads left-to-right within the
  Arabic flow. This matters for numeric column alignment in tables.
- **Phone numbers, URLs, emails, IDs, and codes stay Western** even in Eastern mode — that
  matches real-world Arabic convention and avoids confusion.
- Keep the **matching separators**: with Eastern digits use `٫` decimal / `٬` thousands.
