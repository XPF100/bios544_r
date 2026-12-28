# Data sources

## `data/sg_advisories.csv`

Recommendations ("What … can do" sections) from six U.S. Surgeon General's Advisories,
one row per recommendation. Text collected on 2026-12-28 from the full-text editions
on NCBI Bookshelf. These are works of the U.S. federal government and are in the
public domain.

| Advisory | Year | NCBI Bookshelf |
|---|---|---|
| Protecting Youth Mental Health | 2021 | NBK575984 |
| Confronting Health Misinformation | 2021 | NBK572169 |
| Social Media and Youth Mental Health | 2023 | NBK594761 |
| Parents Under Pressure | 2024 | NBK606667 |
| Alcohol and Cancer Risk | 2025 | NBK614465 |
| Harms of Screen Use | 2026 | NBK623294 |

Columns: `rec_id` (row number), `advisory`, `year`, `audience` (the section heading,
e.g. "Parents and Caregivers"; the Alcohol advisory has no audience sections, so it is
"All audiences"), `text` (the recommendation, footnote markers removed).

## `data/covid_testing.csv`

`medicaldata::covid_testing`, saved as CSV so the in-browser lessons can read it.
