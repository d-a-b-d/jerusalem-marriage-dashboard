# Jerusalem Marriage Register, 1905–1910: data preparation and analysis

Interactive dashboard auditing and analyzing the *Jerusalem Marriage Dataset (1905–1910)* by İbrahim Enes Nizipli̇oğlu ([Zenodo, doi:10.5281/zenodo.22693605](https://doi.org/10.5281/zenodo.22693605), CC BY 4.0). This project is independent and not affiliated with the dataset's author.

**Live demo:** https://d-a-b-d.github.io/jerusalem-marriage-dashboard/

## What this project does

The source is a 25-column CSV of 3,267 marriage contracts from Ottoman Jerusalem. This project:

- maps **73 inconsistent spellings** of community, currency and marriage type to controlled vocabularies (for example, 58 community spellings become 8 standard terms)
- repairs **222 amounts** written with decimal commas and two spreadsheet errors
- runs **12 validation checks** on every record (ID uniqueness and pattern, age and age-gap recomputation, dowry totals, plausible years and birth years)
- **flags 108 records for human review** instead of deleting them; flagged values are excluded only from the chart they would distort
- turns the cleaned data into an interactive dashboard with year and community filters, a data-quality audit, a vocabulary table, written processing rules and a searchable record browser

## Selected findings

- Median bride age at contract is 16; about 36% of brides were under 15.
- In about 81% of contracts the groom was older than the bride, with a median gap of 6 years.
- About 95% of marriages were within one community.
- The median recorded dowry for Muslim marriages is 30 lira.

These describe the surviving records, not all Jerusalem marriages.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The dashboard |
| `records.json` | Cleaned records with validation flags |
| `dq.json` | Data-quality summary and vocabulary mappings |

## Method notes

- The file is semicolon-delimited UTF-8 with a byte-order mark.
- Community names were normalized (for example, Rum → Greek Orthodox, Rum Catholic → Greek Catholic, Musevi → Jewish).
- Neighborhood names were normalized by case, diacritics, apostrophes and the suffix "mahallesi", keeping the most frequent form. This is light cleaning and does not replace a place authority list.
- Bride ages outside 5–60, age gaps outside −60 to +40 and contract years outside 1904–1910 are excluded from charts only. The originals remain in the source file.

## Limitations

- The cleaning rules and flags are my own. I did not check flagged values against the register images.
- Gregorian birth years are the dataset's Rumi year plus 584, and lira amounts use 1 lira = 100 kurush. The dataset's author notes this is not the market rate, so ages and amounts are approximate.
- A zero or blank dowry can mean a non-monetary arrangement or missing information, so it is not read as "no dowry".

## Source and license

Data: İbrahim Enes Nizipli̇oğlu, *Jerusalem Marriage Dataset (1905–1910)*, Zenodo, v1, 2026, licensed CC BY 4.0. The cleaning, analysis and dashboard code in this repository are separate work built on that dataset.
