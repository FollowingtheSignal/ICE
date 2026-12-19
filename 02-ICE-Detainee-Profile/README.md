# ICE Detainee Profile: Biden vs. Trump

## Project Overview

This project examines how the composition of the U.S. Immigration and Customs Enforcement (ICE) detention population differs between the Biden and Trump administrations.

Rather than focusing solely on detention totals, the analysis explores demographic characteristics, citizenship, criminal convictions, geographic distribution, and recorded immigration case outcomes.

**Published article:** [ICE Detainee Profile — Following the Signal](https://followingthesignal.substack.com/p/ice-detainee-profile)

## Data Source

The analysis uses publicly available ICE detention records obtained by the [Deportation Data Project](https://deportationdata.org/) through Freedom of Information Act (FOIA) litigation.

- **Dataset release:** August 24, 2026
- **Reporting period:** October 1, 2022 – August 6, 2026
- **Data provider:** U.S. Immigration and Customs Enforcement (ICE)

## Observation Periods

| Metric | Biden Administration | Trump Administration |
|---|---:|---:|
| Start date | October 1, 2022 | January 20, 2025 |
| End date | January 19, 2025 | August 6, 2026 |
| Observation days | 842 | 564 |
| Unique detainees | 596,661 | 591,385 |

Despite an observation period approximately 33% shorter, the Trump-period detainee count reached 99.12% of the Biden-period total.

## Scope of Analysis

The analysis examines the following characteristics:

- Citizenship and nationality distribution
- Age distribution
- Gender distribution across age groups
- Juvenile detainees by age and gender
- Violent and nonviolent criminal convictions
- Geographic distribution of detention across U.S. states
- Recorded departures from the United States
- Immigration case statuses
- Recorded deaths among detainees

## Methodology

- Data cleaning, preprocessing, and exploratory data analysis using Python.
- Identification and removal of duplicate records where appropriate.
- Assignment of individuals to observation periods based on detention-stay start dates.
- Deduplication at the individual level within each administration, retaining the earliest qualifying detention stay.
- Calculation of percentages and time-normalized measures to facilitate comparisons across unequal observation periods.
- Classification of immigration case statuses according to recorded departure outcomes.
- Geographic data cleaning and correction of inconsistent location identifiers.
- Development of interactive charts, comparative tables, and geographic visualizations.

## Data Coverage Validation

Although the dataset contains detention start dates preceding October 1, 2022, an examination of these historical records identified 25,219 detention stays beginning before the official reporting period.

Of these:

- 25,188 ended on or after October 1, 2022.
- 31 had no recorded release date.
- None had a documented release date before October 1, 2022.

These findings indicate that earlier records represent detention stays extending into the reporting period rather than comprehensive historical coverage. Consequently, detention stays beginning before October 1, 2022, were excluded from the comparative analysis.

## Limitations

- The observation periods differ in length and do not represent complete presidential terms.
- Individuals may appear in both administrative cohorts if they began separate detention stays during both periods.
- Recorded immigration case outcomes may occur after the administration under which detention began.
- Unequal follow-up periods may affect comparisons of recorded case outcomes.
- The absence of a recorded departure does not necessarily establish continued presence in the United States.
- A recorded case status of “Died” does not necessarily establish that the death occurred in ICE custody.
- The analysis is descriptive and does not establish causal relationships between administration policies and observed differences.

## Technologies and Tools

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Datawrapper

## Author

[Following the Signal — Substack](https://followingthesignal.substack.com/)

## Data Attribution

Government data provided by U.S. Immigration and Customs Enforcement in response to Freedom of Information Act requests by the Deportation Data Project.

Data processing, statistical analysis, and visualizations were independently conducted for this project.
