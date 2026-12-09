# IT Support Ticket Analysis & Performance Dashboard

**Author:** Paritosh Raj  
**Tools:** Microsoft Excel, Advanced Excel, Pivot Tables, Pivot Charts, XLOOKUP, TEXTBEFORE, TEXTAFTER, TRIM, IF, data cleaning and KPI analysis

## Project overview

This project analyzes **97,498 IT support tickets** handled by a team of **50 IT agents** between **1 January 2016 and 31 December 2020**. The objective is to understand ticket demand, request categories, resolution efficiency, customer satisfaction, and agent performance, then translate the findings into practical operational recommendations.

The project uses two related datasets:
- **Tickets:** 97,498 records and 10 source columns.
- **IT Agents:** 50 agent records and 6 source columns.

The two tables are connected through `Agent ID`.

## Business questions

1. How does ticket volume change over time?
2. Which request categories and issue types generate the most tickets?
3. How are tickets distributed across agents?
4. Which request categories take the longest to resolve?
5. How do priority and severity relate to resolution time?
6. How does customer satisfaction change over time?
7. Which agents may benefit from additional training?
8. How can workload allocation and IT support processes be improved?

## Dataset and privacy

The file in [`data/IT_Tickets_Analysis_Public.xlsx`](data/IT_Tickets_Analysis_Public.xlsx) is a **public-safe copy** prepared for GitHub.

To reduce exposure of personal information:
- Original ticket IDs were replaced with synthetic ticket IDs.
- Employee IDs were pseudonymized.
- Agent names were replaced with labels such as `Agent 01`.
- Agent email addresses and date-of-birth fields were excluded.

The ticket measures and category fields are retained for analysis. The original source workbook should not be uploaded to a public repository because it contains agent names, email addresses, and birth-date fields.

### Workbook sheets

| Sheet | Contents |
|---|---|
| `Tickets` | Ticket-level data |
| `IT Agents` | Anonymized agent lookup table |
| `Data Dictionary` | Field descriptions |

## Methodology

### 1. Data preparation
- Reviewed both sheets, their columns, data types, and missing values.
- Checked ticket identifiers and agent-key consistency.
- Standardized inconsistent category labels in the analysis workflow.
- Linked ticket records to agent details using `Agent ID`.
- Used Excel lookup, text, and conditional formulas where required.

### 2. Analysis
- Built Pivot Tables to summarize ticket volume by category, issue type, severity, priority, agent, year, and month.
- Compared average resolution time and satisfaction across categories and priority levels.
- Evaluated agent performance against team-level averages.
- Segmented agents into age bands in the original analysis documentation. The public dataset excludes birth-date details for privacy.

### 3. Reporting
- Used Pivot Charts and KPI summaries to communicate trends and performance.
- Developed recommendations around training, ticket assignment, workload balance, and support-process improvements.

## Key findings

| Metric | Finding |
|---|---:|
| Total tickets | 97,498 |
| IT agents | 50 |
| Period covered | 2016–2020 |
| Average daily ticket volume | 53.37 |
| Average resolution time | 4.55 days |
| Median resolution time | 4 days |
| Average satisfaction | 4.10 / 5 |

### Ticket volume by year

| Year | Tickets |
|---|---:|
| 2016 | 13,051 |
| 2017 | 14,915 |
| 2018 | 18,954 |
| 2019 | 21,490 |
| 2020 | 29,088 |

Ticket volume increased from 13,051 in 2016 to 29,088 in 2020.

### Tickets by request category

| Request category | Tickets |
|---|---:|
| System | 39,002 |
| Login Access | 29,193 |
| Software | 19,570 |
| Hardware | 9,733 |

System generated the highest ticket volume. Hardware generated the lowest volume but had the longest average resolution time.

### Average resolution time by request category

| Request category | Average resolution time |
|---|---:|
| Hardware | 7.63 days |
| System | 6.62 days |
| Software | 5.24 days |
| Login Access | 0.31 days |

### Other findings from the project analysis

- IT Request accounted for 73,220 tickets; IT Error accounted for 24,278.
- High-priority tickets were resolved faster on average, while Low-priority tickets took the longest.
- The project analysis identified **31 of 50 agents** for additional training using a comparison against overall performance benchmarks.
- The Experience age group handled the highest workload in the original analysis (35,158 tickets across 18 agents).
- The Senior age group had the highest average satisfaction (4.20) and fastest average resolution time (4.11 days) in the original analysis.

*Note: Findings about agent training and age groups are reproduced from the project's analysis report. They are not recalculated from the privacy-safe workbook, which intentionally omits personal agent details.*

## Recommendations

1. Review the Hardware and System support processes because they have the longest average resolution times.
2. Improve ticket assignment and balance workloads before making a headcount decision.
3. Provide targeted training to agents identified as below the team performance benchmarks.
4. Encourage high-performing agents to mentor colleagues.
5. Monitor ticket volume and satisfaction together to maintain service quality as demand increases.
6. Review staffing and support coverage during higher-volume periods.

## Repository structure

```text
IT-Support-Ticket-Analysis/
├── data/
│   └── IT_Tickets_Analysis_Public.xlsx
├── docs/
│   ├── analysis-findings.md
│   ├── excel-formulas.md
│   └── Project_Presentation_Sanitized.pptx
├── screenshots/
│   ├── dashboard-overview.png
│   └── README.md
├── .gitignore
└── README.md
```

## Dashboard Preview

The following image shows the Excel dashboard created for this project.

![IT Support Ticket Analysis Dashboard](screenshots/dashboard-overview.png)

## How to use

1. Download `data/IT_Tickets_Analysis_Public.xlsx`.
2. Open it in Microsoft Excel.
3. Use the `Tickets` and `IT Agents` sheets as the source tables.
4. Create Pivot Tables and Pivot Charts using the business questions and findings documented here.
5. Use `Agent ID` as the relationship key between the two sheets.

## Limitations

- The public-safe workbook is a privacy-preserving version of the supplied source data.
- It contains source ticket records and an anonymized agent lookup; it does **not** include the final Pivot Table/dashboard workbook.
- Some conclusions about agent demographics and training are documented project findings and are not independently reproducible from the anonymized workbook alone.
- The source contains spelling variants such as `Mayor`, `Unclasified`, and `Unassiged`. The analysis documentation describes standardizing these labels; the public copy preserves the source category values so the cleaning step remains visible.

## Author

**Paritosh Raj**  
B.Tech – Artificial Intelligence and Data Science  
Rajasthan Technical University, Kota
