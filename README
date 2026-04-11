# Remote hub readiness index

A data analysis project that identifies the most suitable countries for an European tech company to establish a remote engineering hub, based on a composite scoring model built from economic, educational, institutional, and linguistic indicators.

---

## Business context and business question

A Milan-based tech company is evaluating international expansion through remote engineering hubs. The strategy team needs a data-driven framework to objectively rank candidate countries across multiple dimensions.

This project answers the question: ***"Which countries offer the strongest combination of available talent, economic development, institutional stability, and english proficiency for a remote engineering hub?"***.

The analysis is scoped to countries within UTC-3 to UTC+6, ensuring a minimum of 4 hours of daily overlap with Central European Time, a baseline requirement for real-time collaboration with the Italian headquarters.

---

## Tools & technologies

| Tool | Purpose |
| :- | :- |
| Python | Data extraction via API calls, initial parsing and CSV export |
| MySQL | Data cleaning, transformation, and scoring |
| Power BI | Dashboard and visualization |

---

## Data sources

- **World Bank Indicators API** (`api.worldbank.org/v2`): Five development indicators covering GDP per capita (NY.GDP.PCAP.CD), educational attainment (SE.TER.CUAT.BA.ZS), unemployment rate (SL.UEM.TOTL.ZS), political stability (PV.EST), and rule of law (RL.EST). ILO-modeled estimates used where available to ensure cross-country comparability.

- **REST Countries API** (`restcountries.com/v3.1`): Country metadata including region classification, population, and primary timezone offset. Used for scoping and contextual display.

- **EF English Proficiency Index** (`ef.com/epi`): Country-level English proficiency scores for 123 countries. Data manually extracted from the published annual report. Note: EF EPI scores are based on self-selected online test takers and may overestimate proficiency in countries with low internet penetration.

---

## Methodology

Data from the three sources is cleaned and standardized before scoring. Each country receives a composite score derived from four dimensions: Economic development, Talent availability, Institutional quality, and English proficiency. There four indicators are built from six underlying indicators using normalization and weighted averages.

The analysis is then scoped to countries within UTC-3 to UTC+6 to ensure timezone compatibility with a Central European headquarters. Countries missing three or more indicators are excluded due to insufficient data. Countries missing one or two indicators have their missing values replaced with the regional average for that indicator.

### Indicators and score composition

The composite score is built from four dimensions, derived from six raw indicators:

| Dimension | Raw Indicators |
| :- | :- |
| Economic development | GDP per capita (NY.GDP.PCAP.CD) |
| Talent availability | Educational attainment 25+ (SE.TER.CUAT.BA.ZS) + Unemployment rate (SL.UEM.TOTL.ZS) |
| Institutional quality | Political stability (PV.EST) + Rule of law (RL.EST) |
| English proficiency | EF EPI 2025 score |

> Talent availability and Institutional quality are each derived from two sub-indicators combined with equal weighting.
>
> Equal weighting was chosen deliberately as unequal weights would require domain expertise to justify, and introducing arbitrary weights would reduce the model's credibility rather than improve it.

---

## Key Findings

\- *To be completed upon project completion.* -

---

## Limitations

- **Labor cost data not included.** Salary benchmarks vary significantly across countries and would materially affect hub viability. No clean free API source exists for this data at the required granularity.

- **EF EPI self-selection bias.** The EF English Proficiency Index is based on voluntary online test takers, skewing toward younger, more educated, and more internet-connected populations. Scores likely overestimate national proficiency in lower-income countries.

- **Static snapshot.** All indicators reflect the most recent available data point per country, which varies by indicator and country. The analysis does not capture trends or trajectories.

- **Population as indirect proxy.** Population size is included as contextual information only and is not scored. A more precise talent pool estimate would require sector-specific employment data not available through free APIs.

- **Timezone as binary filter.** Timezone alignment is treated as a pass/fail scope filter rather than a scored variable. Countries just outside the UTC-3 to UTC+6 range (e.g. Brazil) are excluded entirely rather than penalized proportionally.

---

## Status

**In progress** — *SQL cleaning and scoring phase*.
