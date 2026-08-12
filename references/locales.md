# Locale Profiles

Arabic conventions differ by region — numeral habits, month names, and formality. Ship these
profiles and let the user choose; default to `msa-neutral` if unspecified.

| Profile | Numeral habit | Month names | Notes |
|---|---|---|---|
| **levantine** (SY, LB, JO, PS, IQ) | Eastern common in formal | كانون/شباط/آذار set | Heritage & official prose |
| **gulf** (SA, AE, KW, QA, BH, OM) | Eastern/Western both | يناير/فبراير set | Often Hijri alongside Gregorian |
| **egyptian** (EG) | Western common | يناير/فبراير set | |
| **maghrebi** (MA, DZ, TN) | Western common | Often French-influenced month names | French frequently mixed in |
| **msa-neutral** | Ask / Western default | يناير/فبراير set | Safe pan-Arab default |

## Month names — the frequent bug

Two competing sets. Using the wrong one for the region is a common, visible mistake.

| # | Levantine / Iraqi | Egyptian / Gulf / MSA-modern |
|---|---|---|
| 1 | كانون الثاني | يناير |
| 2 | شباط | فبراير |
| 3 | آذار | مارس |
| 4 | نيسان | أبريل |
| 5 | أيّار | مايو |
| 6 | حزيران | يونيو |
| 7 | تمّوز | يوليو |
| 8 | آب | أغسطس |
| 9 | أيلول | سبتمبر |
| 10 | تشرين الأول | أكتوبر |
| 11 | تشرين الثاني | نوفمبر |
| 12 | كانون الأول | ديسمبر |

## Calendars

- Support **Gregorian + Hijri**. Format month names in Arabic, numeral-policy-aware.
- Hijri month names: محرّم، صفر، ربيع الأول، ربيع الآخر، جمادى الأولى، جمادى الآخرة، رجب، شعبان،
  رمضان، شوّال، ذو القعدة، ذو الحجّة.
- For official documents, showing **both calendars** is common and often expected.
