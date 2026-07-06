# The Great Reshuffle: Australia at the Tipping Point of the Global Student Market

**Australia became the world's #3 destination for international students — hosting a record 580,000 by 2024. Then, for the first time, the government capped it. This project asks the analyst's question: where does Australia actually sit in the global market, how did it get there, and what does the 2025 cap put at risk?**

A real-data analysis built around a live, contested Australian policy issue — using official data from UNESCO and the Australian Department of Education.

---

## Why this project

International education is one of Australia's largest export industries. In 2024–25 the federal government, citing housing and migration pressure, imposed a **National Planning Level of 295,000 new international-student places for 2026** (effectively a cap), doubled the student visa fee to **$2,000**, and introduced a new visa-processing priority system (Ministerial Direction 115). Several South Asian source countries were also reclassified to a higher visa-risk tier in 2026.

This is a genuinely current national story. Rather than take a political side, the project does what an analyst would: establish what the real numbers say about Australia's position, and what is materially at stake.

## Key findings (all on real data)

- **Australia is the world's #3 host country** for international students (2023: 467,074), behind only the US and UK — both vastly larger. Per head of population, Australia's hosting intensity is world-leading.
- **The sector hit a record 580,000 in 2024**, the peak of a two-decade climb — the backdrop against which the cap was imposed.
- **Australia captured a fifth of the "Big Four" English-speaking market**, peaking above 21% in 2018.
- **The sector is dangerously concentrated:** the top 3 source countries (China, India, Nepal) supply ~53% of enrolments (top 5 = 58% on 2026 data) — a structural vulnerability the new visa policies sharpen.
- **The boom has broken (2025):** total headcount is down 0.5% and new commencements down 15% — but the decline is wildly uneven. Universities grew +10% to a record ~545k, while English-language (ELICOS) collapsed −35%. The sector has split in two.
- **A cap already overtaken:** 2025 commencements (202,882) fell *below* the 2026 cap (295,000) — fees and visa rules did the work the cap was meant to do.


## Visual highlights

![World map of source countries](outputs/world_map_sources.png)
*Where Australia's international students come from — the flows converge from a handful of Asian source countries.*

![Visa fee timeline](outputs/visa_fee_timeline.png)
*The visa-fee squeeze: the graduate 485 visa rose 150% in 18 months, now the world's most expensive.*

![Sector divergence](outputs/sector_divergence.png)
*The sector has split in two: universities grew 10% while English-language (ELICOS) collapsed 35%.*

## What the analysis demonstrates

Real multi-source data ingestion and reconciliation (UNESCO + Australian government); rigorous cleaning (separating regional aggregates from countries, ISO-code mapping, handling UNESCO's reporting lag by choosing 2023 as a fair ranking baseline); global ranking and market-share analysis; a concentration/risk analysis; and the analytical judgment to treat the 2025 cap as a **structural break modelled as a scenario, not a naive forecast**. It ends in recommendations a university recruitment team or policymaker could act on.

## Repository structure

```
international-student-mobility-analysis/
├── README.md
├── requirements.txt
├── notebooks/
│   └── international_student_mobility_analysis.ipynb   # the full analysis
├── data/
│   ├── unesco_inbound_raw.csv                          # UNESCO UIS indicator 26637
│   ├── aus_students_2005_2024_by_origin.csv            # Dept of Education
│   ├── aus_current_enrolments_by_origin.csv            # Dept of Education
│   └── unesco_glossary.csv
├── powerbi/
│   ├── POWERBI_BUILD_GUIDE.md                          # dashboard instructions + DAX
│   ├── fact_inbound_students.csv                       # BI-ready fact table
│   ├── dim_ranking_2023.csv
│   └── aus_source_countries.csv
└── outputs/
    └── world_map_sources.png                           # source-country flow map
```

## Data sources

- **UNESCO Institute for Statistics (UIS)** — indicator 26637, *Total inbound internationally mobile students, both sexes (number)*, 2000–2024 (February 2026 release). Licensed CC BY-SA 4.0. [databrowser.uis.unesco.org](https://databrowser.uis.unesco.org/)
- **Australian Department of Education** — international student enrolments by nationality. [education.gov.au](https://www.education.gov.au/international-education-data-and-research)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/international_student_mobility_analysis.ipynb
```

The notebook reads only the CSVs in `data/`, so it runs offline and reproducibly.

## Honest limitations

- **Reporting lag.** UNESCO's 2024 is incomplete (major destinations hadn't reported), which is *why* the global ranking uses 2023. Recent single-year figures will revise upward as more countries report.
- **Two sources, two definitions.** UNESCO counts tertiary "internationally mobile students"; the Australian departmental data counts enrolments across sectors (including VET/ELICOS). Cross-source comparisons are directional, not exact.
- **The forward view is a scenario, not a forecast.** The 2025 cap is a structural break; the trend line in the scenario section is illustrative and must not be read as a prediction.

---

## Author

**Ragul Balaji Selvaraj** — Melbourne, Australia. Operations professional transitioning into data analytics & engineering.

- Email: ragulbalajiselvaraj@gmail.com
- LinkedIn: https://www.linkedin.com/in/ragulbalajiselvaraj
- GitHub: https://github.com/ragul-selvaraj

Code released under the MIT Licence. Data under the respective providers' terms (UNESCO UIS: CC BY-SA 4.0).
