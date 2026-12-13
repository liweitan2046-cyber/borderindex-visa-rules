---
license: cc-by-4.0
language:
  - en
pretty_name: Border Index — Visa Rule Matrix
tags:
  - visa
  - travel
  - immigration
  - government-data
  - question-answering
  - retrieval
task_categories:
  - question-answering
  - text-retrieval
size_categories:
  - n<1K
configs:
  - config_name: default
    data_files:
      - split: train
        path: visa-rules.jsonl
---

# Border Index — visa rule matrix

Visa and entry rules for **twelve passports across thirty-seven destinations**, one row
per passport × destination pair. Each row carries the verdict, the maximum stay,
the official page it rests on, the sentence that page states, and the date that
sentence was last read.

- **Version:** 1.2.0
- **Rows:** 444
- **Built:** 2026-12-13
- **Source site:** https://borderindex.com
- **Full rule index (text):** https://borderindex.com/llms-full.txt

## What makes this different from a list of nationalities

Most visa datasets record only "visa-free" or "visa required". This one keeps
three things those lists drop:

1. **The quote.** `quote` is the sentence on the official page that the verdict
   rests on, and `official_source` links to it. A reader can check any row in one
   click instead of trusting the table. **Not every row has one**: where the
   official page states a framework rather than a nationality (most Schengen
   states publish a "check your situation" wizard), `quote` is empty and
   `evidence` / `evidence_text` say what the verdict actually rests on. Rows with
   `evidence: explicit` are the ones with a sentence naming the nationality.
2. **The check date.** `checked_at` is when that page was actually read. Visa
   rules change without announcement; a verdict without a date is unfalsifiable.
3. **The three states.** A missing value is missing — `stay_days: null` means the
   publishing authority states no length, not that the stay is unlimited.
   `verdict: not_named` means the official list does not include that passport.
   It is an **absence finding, not a visa-free finding**, and no stay, fee or
   application step is inferred from it.

## Verdict distribution

| verdict | rows | meaning |
|---|---|---|
| `visa_free` | 248 | Visa-free |
| `eta` | 60 | Electronic travel authority required |
| `visa_required` | 55 | Visa required |
| `visa_on_arrival` | 34 | Visa on arrival |
| `e_visa` | 30 | eVisa required |
| `citizen` | 10 | Citizen — no visa needed to return |
| `not_named` | 4 | Not named on the official list (absence finding, not visa-free) |
| `evisitor` | 3 | eVisitor required |

## Fields

| field | type | description |
|---|---|---|
| `nationality_slug` | string | Passport nationality slug used in page URLs |
| `passport_code` | string | ISO 3166-1 alpha-2 code of the passport |
| `nationality_en` | string | Reader-facing nationality label |
| `destination_slug` | string | Destination slug used in page URLs |
| `destination_en` | string | Destination name in English |
| `destination_zh` | string | Destination name in Chinese |
| `verdict` | string | Machine verdict: visa_free | e_visa | visa_on_arrival | eta | visa_required | evisitor | citizen | not_named |
| `verdict_text` | string | The verdict in words, including the absence wording for not_named |
| `permission_type_en` | string | Permission name as the source states it |
| `permission_type_zh` | string | Permission name in Chinese |
| `stay_days` | integer | Maximum stay in days as recorded; null when the source states no length |
| `fee` | string | Fee as stated by the source; empty when not recorded |
| `appointment_required` | boolean | Whether an appointment is needed; null means the source did not say |
| `materials_upload_required` | boolean | Whether documents are uploaded during application; null means unstated |
| `authorization_required` | boolean | false only where a normally required authorisation is waived; null otherwise |
| `policy_window_from` | date | Start of a time-limited policy window, YYYY-MM-DD |
| `policy_window_to` | date | End of a time-limited policy window, YYYY-MM-DD |
| `official_source` | string | URL of the official page the verdict rests on |
| `quote` | string | Verbatim sentence from that page; empty where the page states a framework instead |
| `quote_verified` | boolean | Whether the quote was matched against the live page |
| `evidence` | string | explicit | law_basis | absence | general_rule; empty when not recorded |
| `evidence_text` | string | What that evidence type means |
| `is_citizen_return` | boolean | True when the passport is going to its own country; not a travel right |
| `source_tier` | string | official | secondary (another government's advice) |
| `page_updated` | string | Date the source page says it was updated |
| `checked_at` | date | Date this record was last read, YYYY-MM-DD |
| `note_en` | string | Reviewer note explaining the reading |
| `page_url` | string | Canonical page for this row on borderindex.com |

## Files

- `visa-rules.jsonl` — one JSON object per line. Primary format.
- `visa-rules.csv` — the same rows for spreadsheet use. Empty strings stand for
  missing values; `true`/`false`/empty stand for the three boolean states.
- `datapackage.json` — Frictionless descriptor with the schema.

## How it is produced

The site build reads each destination's official page, records the sentence, and
a verification step matches that sentence against the live page before the row is
published (`quote_verified`). A rule whose quote no longer matches is not silently
edited: the change is written to a public change log with its date and both
sources — https://borderindex.com/visa-changes/

## Known limits

- **37 destinations, 12 passports.** This is a matrix of the passports the site
  covers (US, UK, CA, AU, IN, CN, DE, FR, JP, KR, MX, ES), not a complete global list.
- **119 rows carry no verbatim quote.** The official page states the framework, not
  the nationality — Schengen states are the main case. These rows are still dated
  and sourced, but they are not evidence of a sentence naming that passport; use
  `evidence` to separate them before drawing conclusions about coverage.
- **12 rows are citizens returning home** (`is_citizen_return: true`). A passport
  going to its own country says nothing about how foreign passports are treated
  there. Do not count these as visa-free travel rights.
- **English, Chinese and Spanish pages share one rule.** The dataset is the English record;
  the Chinese and Spanish pages render the same verdicts.
- **`fee` is a string.** Currencies and phrasings differ by source, so it is not
  normalised to a number.
- **No application outcomes.** The dataset records what the rule says, not approval
  rates, processing times in practice, or refusal reasons.
- **Secondary sources are marked.** Where a destination's own site could not be
  read, `source_tier: secondary` means the quote comes from another government's
  travel advice, not from the destination.

## Licence

- **Compilation, derived fields and reviewer notes:** CC BY 4.0 — reuse with
  attribution to Border Index (https://borderindex.com).
- **Quoted sentences:** remain with the publishing authority named in
  `official_source`. They are included as evidence for the verdict; check that
  authority's terms before republishing the quotes at scale.
- **No warranty.** Rules change without notice. Verify against the official source
  before you rely on a row for travel.

## Citation

```
Border Index (2026). Border Index Visa Rule Matrix (v1.2.0). Zenodo.
https://doi.org/10.5281/zenodo.24912345
https://borderindex.com/dataset/
```
