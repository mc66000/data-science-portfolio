# Katherine Ao Kit I — Data Science Portfolio

**M.Sc. in Data Science (Data Strategy and Compliance)** · Institute of Collaborative Innovation, University of Macau  
**Student ID:** `MC660004` · **Email:** `mc66000@um.edu.mo` · **GitHub:** [github.com/mc66000](https://github.com/mc66000)

Welcome to my Data Science Portfolio! Quick navigation across my CISC7204 repositories and live project showcases:

- **Featured Semester Project:** [US Domestic Flight Delay Drivers (2015–2024)](#featured-semester-project-us-domestic-flight-delay-drivers-20152024) · [Project Repository (`data-science-project`)](https://github.com/mc66000/data-science-project) · [4:07 Technical Demo Video](https://uofmacau-my.sharepoint.com/:v:/g/personal/mc66000_um_edu_mo/IQAX7qR6Oa5lQI991ksQLLnzAezXCSe4xIfKXFlOHAnQf5k?e=VHdZ1d)
- **Assignment 02 (Completed Project + Revised Proposal):** [Greater London Air Pollution & Respiratory Health (2013–2024)](#project-2-assignment-02--urban-air-pollution--respiratory-hospital-admissions-in-greater-london-20132024) · [Detailed Showcase Page](assignment-02.md) · [Project Repository (`cisc7204-assignment-02`)](https://github.com/mc66000/cisc7204-assignment-02)
- **Assignment 01 (Preliminary Ideation Proposal):** [Research Design & Open Data Feasibility Study](#project-3-assignment-01--preliminary-project-proposal-ideation) · [Detailed Showcase Page](assignment-01.md) · [Proposal Repository (`cisc7204-assignment-01`)](https://github.com/mc66000/cisc7204-assignment-01)

## About Me

I am a Master of Science candidate in Data Science (Data Strategy and Compliance) at the University of Macau. My work focuses on turning complex, messy public-sector administrative records into transparent, hash-verified analytical pipelines and honest visual stories. Rather than overclaiming black-box predictions, I emphasize data governance, confounder control, reproducible testing (`pytest`), and interactive decision tools (`Plotly Dash`) that communicate both empirical signals and methodological limits clearly to non-specialist audiences.

## Technical Skills

- **Programming & Data Engineering:** Python (`pandas`, `numpy`, `pyarrow`), streaming Parquet pipelines, SHA-256 data provenance auditing, SQL, and automated `pytest` validation suites
- **Statistical & Econometric Modelling:** Clustered OLS, Two-Way & Borough Fixed Effects, Clustered Poisson GLM, Quantile Regression (`statsmodels`), Gradient Boosting & Subsample-Validated Clustering (`scikit-learn`)
- **Geospatial & Visual Analytics:** `Matplotlib`, `Seaborn`, `GeoPandas` (`EPSG:27700` / `WGS84` choropleths), `Plotly`, interactive `Dash` web applications, and visual quality auditing under Alberto Cairo's five criteria
- **Reproducible Research & Governance:** Jupyter Notebooks, Git/GitHub & GitHub Pages, Open Government Licence (`OGL v3.0`) & federal public-domain compliance, and data-contract verification

## Featured Semester Project: US Domestic Flight Delay Drivers (2015–2024)

### Research Question

 Across **61,689,698 completed U.S. domestic flights** reported to the [U.S. Bureau of Transportation Statistics](https://www.transtats.bts.gov/OT_Delay/OT_DelayCause1.asp) from 2015 to 2024: (1) where do attributed `15+` minute delay minutes come from and how stable is the mix; (2) how much arrival delay coincides with tight `<25`-minute UTC aircraft turnarounds; (3) do `195` U.S. airports form reproducible archetypes; and (4) how well can severe (`60+` minute) delays be ranked *before* takeoff?

### Approach

Serving as **Presentation Lead & Project Coordinator** (Class K — Team 01), I co-delivered a seven-stage, seed-pinned (`20261105`) Python pipeline streaming 120 monthly BTS archives (`6.2 GB`) via `PyArrow`, enforcing strict cancellation/diversion exclusions and `15+` minute cause-sum reconciliation (`11.45M` delayed flights), joining hash-pinned [OurAirports](https://davidmegginson.github.io/ourairports-data/airports.csv) and [IANA timezone](https://github.com/mborsetti/airportsdata) tables, validating results with **91 `pytest` checks**, and shipping an interactive 400,000-flight `Plotly Dash` application.

### Visualizations

![Figure 12 — Modelled 60+ Minute Delay Risk by Scheduled Departure Hour](images/semproj_12_hour_response.png)

*Figure 12 (my signature visual, audited under Cairo's 5 criteria): On the July–December 2024 holdout (`n = 22,998`), plotting the `6.8%` base-rate reference rule prevents the rise from `3.0%` (morning) to `9.9%` (`19:00` evening bank) from exaggerating individual flight predictability.*

![Figure 01 — Reported Delay Cause Waffle (73.3% Internal vs 26.7% System)](images/semproj_01_cause_waffle.png)

### Key Findings

- **Airline-Internal Causes Dominate Consistently:** **73.3%** of attributed delay minutes are airline-internal (**38.8%** late-arriving aircraft + **34.5%** carrier operations) vs. **26.7%** system causes (NAS, weather, security), holding within `69.7%–77.4%` in every year except 2020.
- **Extreme Tail Concentration Misleads Single Averages:** Although the median U.S. flight lands **6.0 minutes early**, **1% of flights carry 25.0% of all positive delay minutes** (`Gini = 0.8757`), pulling the mean to `+13.3` minutes.
- **Turnaround Cascade & Airport Archetypes:** **29.15%** of positive delay on `256` sampled UTC tails coincides with `<25`-minute turnarounds, and `k = 4` airport archetypes replicate across subsamples at **mean ARI = 0.7562** (`silhouette = 0.23`).
- **Honest Pre-Departure Risk Ranking Ceiling:** Gradient boosting achieves **ROC AUC = 0.6901** and **Average Precision = 0.1487** (vs. `0.0677` base rate)—useful for comparing schedule banks (`9.9%` at `19:00` vs. `3.0%` early morning), not forecasting individual flights.

### Limitation

BTS cause codes are carrier-reported only when `arr_delay >= 15` minutes (descriptive, not causal), gate-to-gate timestamps are incomplete across unrecorded legs, and omitting live hourly NOAA station weather caps pre-departure severe-delay discrimination at `AUC = 0.6901` (failing calibration during the 2020 pandemic shock).

### Project Repository, Demo Film & Status

- **Project Repository:** [View Code, 7 Executed Notebooks & README (`github.com/mc66000/data-science-project`)](https://github.com/mc66000/data-science-project)
- **Short Technical Demo Video (4:07, 1080p):** [Watch Narrated Walkthrough](https://uofmacau-my.sharepoint.com/:v:/g/personal/mc66000_um_edu_mo/IQAX7qR6Oa5lQI991ksQLLnzAezXCSe4xIfKXFlOHAnQf5k?e=VHdZ1d) · [6.2 GB Read-Only Data Panel & SHA-256 Hashes](https://uofmacau-my.sharepoint.com/:f:/g/personal/mc66000_um_edu_mo/IgBIcA-xuvZVQ63QAVI_3-GFAaGm3rQJV-vjEstaRm7Fpsw?e=3EPSpu)
- **Status:** **Completed**

## Project 2 (Assignment 02): Urban Air Pollution & Respiratory Hospital Admissions in Greater London (2013–2024)

### Research Question

To what extent do longitudinal fluctuations in ambient $\text{PM}_{2.5}$, $\text{NO}_2$, and $\text{PM}_{10}$ correlate with age-standardised emergency respiratory hospital admission rates across **32 Greater London boroughs (`384` borough-years, 2013–2024)** after controlling for socioeconomic deprivation, smoking, urban density, and the 2020–2021 COVID-19 shock?

### Approach & Visualization

Building upon our revised proposal, Pair 14 engineered a reproducible Python pipeline ingesting **68 official UK OGL v3.0 files (`393.23 MB`)** across [DEFRA UK-AIR](https://uk-air.defra.gov.uk/data/pcm-data), [OHID Fingertips](https://fingertips.phe.org.uk/profile/inhale/data), [Imperial LAQN](https://api.erg.ic.ac.uk/AirQuality/Information/MonitoringSites/GroupName=London/Json) (`163` sensor stations), and the [London Datastore](https://data.london.gov.uk/dataset/statistical-gis-boundary-files-for-london-20od9), backed by `18` `pytest` checks and a live `Plotly Dash` explorer.

![Greater London Dual Choropleth & Pollutant/Hospitalisation Trajectories (2013–2024)](images/assgn02_01_dual_choropleth_timeseries.png)

### Key Findings & Limitation

- **Findings:** Borough population-weighted $\text{PM}_{2.5}$ fell **36.9%** (`14.11 → 8.91 µg/m³`) and grid $\text{NO}_2$ fell **39.3%** (`29.00 → 17.59 µg/m³`), yet **0 of 33 authorities** met the [WHO 2021 5.0 µg/m³ guideline](https://www.who.int/publications/i/item/9789240034228). Adjusted panel regressions (`Model M2`) estimate **+18.15 adult COPD emergency admissions per 100,000 per +1 µg/m³ $\text{PM}_{2.5}$** ($p < 0.0001$; **+19.26** excluding 2020–2021), while local $\text{NO}_2$ retains a significant within-borough fixed-effects slope of **+8.97 per 100,000** ($p = 0.0010$).
- **Limitation:** Ecological borough-year rates cannot establish individual clinical causality, and regional $\text{PM}_{2.5}$ co-movement across London attenuates precision under simultaneous Two-Way Fixed Effects.
- **Links & Status:** [Detailed Assignment 02 Showcase](assignment-02.md) · [View Code, Revised Proposal & Dash App (`github.com/mc66000/cisc7204-assignment-02`)](https://github.com/mc66000/cisc7204-assignment-02) · **Status:** **Completed**

## Project 3 (Assignment 01): Preliminary Project Proposal — Ideation

### Research Question & Ideation Scope

Formulated our initial environmental epidemiology research question on Greater London air pollution and respiratory hospitalisations (2013–2024), verifying UK Open Government Licence (`OGL v3.0`) data availability across DEFRA, GLA LAEI, and OHID APIs, scoping the study honestly to annual borough-level data, and designing a six-stage Python pipeline and dual-panel spatial-temporal visualization architecture.

![Assignment 01 Six-Stage Pipeline & Dual-Panel Design Architecture](images/assgn01_pipeline_architecture.png)

- **Limitation:** Ideation-stage proposal prior to data ingestion; empirically tested and refined (including City of London suppression handling and NHS ICB vs. borough stratification) in Assignment 02.
- **Links & Status:** [Detailed Assignment 01 Showcase](assignment-01.md) · [View Proposal PDF/DOCX & Repository (`github.com/mc66000/cisc7204-assignment-01`)](https://github.com/mc66000/cisc7204-assignment-01) · **Status:** **Completed Proposal (Executed in Assignment 02)**

## Peer Feedback & Documented Improvement

In accordance with the CISC7204 Portfolio Verification Checklist, peer review was conducted to test whether another student could immediately identify each project's purpose, main empirical finding, and core limitation:

- **Reviewer Feedback (Class K Peer / Teammate Review):** *"In early drafts of the flight-delay showcase and Figure 12, showing the hourly risk curve rising from 3.0% in the morning to 9.9% at 19:00 without a visible base-rate reference line risked making a weak model (AUC 0.690) look like an individual flight predictor; similarly, readers needed clearer distinction between the Assignment 01 ideation proposal and the completed Assignment 02 empirical code."*
- **Implemented Improvement:** Added the explicit dashed `6.8%` holdout base-rate reference rule, sample scope (`n = 22,998`), and plain-language non-causal caption directly onto Figure 12 (`images/semproj_12_hour_response.png`) and the portfolio summary, and added explicit status badges and cross-repository evolution tables linking Assignment 01 to Assignment 02.
- **Corresponding Git Commit:** Recorded in this repository's commit history (`Improve chart interpretation captions and clarify project limitations based on peer feedback`).
