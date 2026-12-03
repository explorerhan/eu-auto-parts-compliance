# EU auto parts compliance — notes and data

Working notes on European vehicle type approval, REACH and product safety rules for
automotive parts, written from primary sources (EUR-Lex, UNECE, GOV.UK) rather than
from summaries.

Everything is published at **https://partscompliance.com**

---

## The dataset

Every notification in the EU Safety Gate database where the product category is
*Motor vehicles* and the country of origin is *People's Republic of China*, from 2015
to the most recent update.

| Group | Count |
|---|---|
| All notifications | 110 |
| Complete vehicles | 59 |
| Helmets | 8 |
| **Components and accessories** | **43** |

The 43 component alerts break down by the legal basis the alert itself states:

| Legal basis | Count |
|---|---|
| Regulation (EU) 2018/858 — vehicle approval | 18 |
| REACH — chemical restrictions | 13 |
| UN Regulation No. 16 — seat belts | 2 |
| No legal basis in the structured field | 10 |

**None of the 110 records cites a missing CE mark in its legal-basis field.**

### Files

- `safety-gate-china-motor-vehicles.csv` — all 110 records
- Live table, method and download: https://partscompliance.com/data/

### How it was produced

Public Opendatasoft dataset `healthref-europe-rapex-en`:

```
https://public.opendatasoft.com/api/explore/v2.1/catalog/datasets/healthref-europe-rapex-en/records
  ?where=product_category="Motor vehicles" and product_country="People's Republic of China"
  &limit=100
```

Two things that cost time:

1. The country field is `People's Republic of China`. A query for `China` returns zero
   rows.
2. Component alerts are filed under the *Motor vehicles* category. There is no separate
   parts category.

A row is counted as a component or accessory when its `product_type` does not name a
complete vehicle and does not contain "helmet". That rule is mechanical so that anyone
can reproduce the count; it includes accessories such as tow ropes and bicycle racks
because the alerts cite the vehicle framework regulation for them.

The legal basis is taken from the text of the alert. Where an authority cited a national
rule or wrote a description instead, the record shows no legal basis rather than a guess.

---

## Notes worth starting with

- [Twenty EU safety alerts. Not one for a missing CE mark.](https://partscompliance.com/posts/ce-marking-auto-parts-scope/)
  — why vehicle parts travel on type approval and CE covers what sits outside it
- [A type-approved part may not need an EU responsible person at all](https://partscompliance.com/posts/responsible-person-which-rule/)
  — the GPSR carve-out and the closed list in Regulation 2019/1020
- [The 0.1% rule is a message, not a certificate](https://partscompliance.com/posts/reach-article-33-svhc/)
  — REACH Article 33, the 45-day clock and the one-tonne test

---

## Licence

**Data** (the CSV and the table derived from it): CC0. Take it, no attribution needed.

**Text** (the articles): © Henry Han. Quote with a link; don't republish whole pieces.

---

## Corrections

Errors are documented, not quietly edited. If you find one, open an issue or email
`hello@partscompliance.com` — that address forwards to a real inbox.
