# Data Professional Survey Breakdown — Power BI Dashboard

<p>
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black">
  <img alt="Excel" src="https://img.shields.io/badge/Source-Excel-217346?logo=microsoftexcel&logoColor=white">
  <img alt="Respondents" src="https://img.shields.io/badge/Responses-630-2f6fed">
</p>

An interactive **Power BI dashboard** built from a survey of **630 data professionals** (collected June 10–26, 2022). It explores who responded, how pay varies by job title, which programming languages they prefer, how hard it was to break into data, and how satisfied they are with their salary and work-life balance.

![Data Professional Survey Breakdown dashboard](Data%20Professional%20Survey%20Breakdown/Project.png)

---

## Dashboard at a Glance

The report is a single 16:9 page with eight visuals built on implicit aggregations over one table:

| Visual | Type | Field(s) | What it shows |
|---|---|---|---|
| Count of Survey Takers | Card | Count of `Unique ID` | **630** responses |
| Average Age of Survey Takers | Card | Average of `Q10 – Current Age` | **29.9** years |
| Country of survey Takers | Treemap | `Q11 – Country` | United States 261, Other 224, India 73, United Kingdom 40, Canada 32 |
| Average Salary by Job Title | Bar chart | `Q1 – Role` × Avg `Average Salary` | Pay ranking across seven role groups |
| Favorite Programming Language | Stacked column chart | `Q5 – Language` × `Q1 – Role` × Count of respondents | Language preference overall and within each role |
| Difficulty to Break into Data | Donut chart | `Q7 – Difficulty` | How hard respondents found entering the field |
| Satisfaction with work life balance | Gauge | Avg of `Q6 – Work/Life Balance` (scale 0–10) | **5.74 / 10** |
| Satisfaction with Salary | Gauge | Avg of `Q6 – Salary` (scale 0–10) | **4.27 / 10** |

---

## Key Findings

### Pay by role
`Average Salary` is the midpoint of each respondent's salary bracket, so these are bracket-midpoint averages, not exact salaries.

| Job title | Respondents | Avg salary (USD) |
|---|---:|---:|
| Data Scientist | 25 | **93.8k** |
| Data Engineer | 38 | 65.1k |
| Data Architect | 3 | 63.7k |
| Other | 88 | 60.5k |
| Data Analyst | 381 | 55.3k |
| Database Developer | 5 | 33.2k |
| Student / Looking / None | 90 | 26.6k |

- **Data Scientists** report the highest average pay; the Data Architect figure rests on only 3 responses and should not be generalized.
- **Data Analysts make up 60% of the survey** (381 of 630), so overall averages are dominated by that role.

### Favorite programming language
- **Python** is the favorite of **420 of 630 respondents (66.7%)**, followed by R (101, 16.0%), Other (95, 15.1%), C/C++ (7), JavaScript (6) and Java (1).
- Python leads in every role group, including Data Analysts (255 Python vs 61 R) and Data Engineers (29 Python vs 2 R).

### Breaking into data
| Response | Respondents | Share |
|---|---:|---:|
| Neither easy nor difficult | 269 | 42.7% |
| Difficult | 156 | 24.8% |
| Easy | 134 | 21.3% |
| Very Difficult | 44 | 7.0% |
| Very Easy | 27 | 4.3% |

- **Nearly one in three respondents (31.7%)** found entering data work difficult or very difficult, compared with about one in four who found it easy or very easy.
- 372 respondents (59%) switched careers into data.

### Satisfaction (0–10 scale)
| Dimension | Average | Responses |
|---|---:|---:|
| Coworkers | 5.86 | 619 |
| Work/life balance | **5.74** | 620 |
| Learning new things | 5.61 | 625 |
| Management | 5.33 | 618 |
| Upward mobility | 4.76 | 617 |
| Salary | **4.27** | 623 |

- **Pay is the lowest-rated dimension** of all six, while work-life balance scores **1.47 points higher** on the two gauges shown in the dashboard.
- When asked what matters most in a new job, respondents chose **better salary (297)**, remote work (127), good work/life balance (117) and good culture (54), with the rest writing in their own answers.

> These findings describe this survey dataset only and should not be treated as representative of the entire data industry.

---

## Data & Preparation

The raw survey workbook was cleaned in Excel and then loaded into Power BI Desktop.

| File | Rows × Columns | Description |
|---|---|---|
| `Power BI - Final Project.xlsx` | 630 × 28 | Raw survey responses, one sheet (`Data Professional Survey`). Emails are anonymized as `anonymous`. |
| `Project Data Processed.xlsx` | 630 × 22 | Model-ready table: 7 metadata columns removed, `Average Salary` added. |
| `Data_Professional_Survey_Breakdown.pbix` | — | Power BI Desktop report (one page, one data table, eight visuals). |

**What changed between raw and processed**

- **Removed (7):** `Time Taken`, `Browser`, `OS`, `City`, `Country`, `Referrer`, `Time Spent` — session/device metadata not used by the dashboard.
- **Added (1):** `Average Salary` — numeric midpoint of the salary bracket in `Q3 – Current Yearly Salary (in USD)`:

| Salary bracket | Midpoint used (USD) |
|---|---:|
| 0–40k | 20,000 |
| 41k–65k | 53,000 |
| 66k–85k | 75,500 |
| 86k–105k | 95,500 |
| 106k–125k | 115,500 |
| 125k–150k | 137,500 |
| 150k–225k | 187,500 |
| 225k+ | 225,000 |

- **Kept:** all question columns Q1–Q13 (age is stored numerically; the six happiness dimensions are 0–10 integers).

---

## Repository Structure

```text
Power-BI/
└── Data Professional Survey Breakdown/
    ├── Data_Professional_Survey_Breakdown.pbix   # Power BI report
    ├── Power BI - Final Project.xlsx             # Raw survey data (630 × 28)
    ├── Project Data Processed.xlsx               # Cleaned data used by the report (630 × 22)
    └── Project.png                               # Dashboard screenshot
```

---

## How to Use

1. Open `Data Professional Survey Breakdown/Data_Professional_Survey_Breakdown.pbix` in **Power BI Desktop** (free) to explore the interactive report.
2. Or preview the static dashboard in [`Project.png`](Data%20Professional%20Survey%20Breakdown/Project.png).
3. The two Excel files let you audit the raw-to-processed transformation independently of Power BI.

The `.pbix` report stores its own copy of the processed table, so it can be opened without the Excel files.

---

## Tools

- **Microsoft Power BI Desktop** — report design, implicit aggregations, cards, treemap, bar/column/donut charts and gauges
- **Microsoft Excel** — data cleanup and `Average Salary` derivation
- **Power BI theme** — built-in Fluent 2 theme

---

## Limitations & Possible Next Steps

- **Salary is approximated:** bracket midpoints understate the open-ended `225k+` group and flatten differences within each bracket. A next iteration could show bracket distributions alongside averages.
- **Small groups:** Data Architect (3) and Database Developer (5) averages are unstable; consider combining them into "Other" or showing counts on the chart.
- **Implicit aggregations only:** the report defines no DAX measures. Explicit measures (e.g. `Avg Salary = AVERAGE(...)`, response counts, `% of respondents`) would make the model easier to audit and extend.
- **Untapped questions:** Q9 (gender), Q12 (education) and Q13 (ethnicity) are loaded but not visualized; Q2 (career switchers) and Q8 (job priorities) are only summarized in this README.
- **Model hygiene:** the model relies on auto date/time tables for a single-table import. Turning off auto date/time and renaming verbose columns (e.g. `Q1 – Which Title Best Fits your Current Role?.1`) would make the field list cleaner.
- **Survey date:** the data is from June 2022 and reflects self-selected respondents; treat it as a snapshot, not a current market benchmark.

---

## Author

**Ayman Gamal** — Data Analyst
- GitHub: [@aymangamal74](https://github.com/aymangamal74)
- LinkedIn: [aymangmal](https://www.linkedin.com/in/aymangmal/)
- Portfolio: [aymangamal74.github.io/ayman-gamal-portfolio](https://aymangamal74.github.io/ayman-gamal-portfolio/)
