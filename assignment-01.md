# Air Quality and Public Health in Greater London (2013–2024) — Preliminary Project Proposal (Ideation)

**Course:** CISC7204 Data Science and Data Visualization (2026-1 001K), University of Macau  
**Assignment:** Assignment 01 (Part II — Preliminary Project Proposal: Ideation)  
**Authors:** Katherine Ao Kit I (`MC660004`, `mc66000@um.edu.mo`) & Tom Ho Man Hou (`MC661647`)  
**Date:** 20 September 2026  
**Project Status:** **Completed Ideation Proposal** — *Subsequently revised and fully implemented as an end-to-end empirical pipeline in [Assignment 02 (`cisc7204-assignment-02`)](https://github.com/mc66000/cisc7204-assignment-02)*

## 1. Research Question & Problem Statement

> **"To what extent do fluctuations in ambient air pollutant concentrations correlate with the rate of respiratory-related hospital admissions across Greater London boroughs between 2013 and 2024?"**

- **Region:** Greater London, United Kingdom (32 London Boroughs + City of London administrative geography)
- **Domain Category:** Environmental Health / Public Health & Urban Air Quality
- **Motivation:** Over the 2013–2024 decade, Greater London introduced progressive clean-air interventions (Euro VI standards, the 2017 T-Charge, and the 2019–2023 Ultra Low Emission Zone expansions). This proposal designs a reproducible longitudinal borough-level panel study to evaluate whether declining ambient particulate matter ($\text{PM}_{2.5}$) and nitrogen dioxide ($\text{NO}_2$) correspond to lower emergency respiratory hospital admission rates once demographic age structure, urban density, and pandemic-era healthcare disruptions are accounted for.

## 2. Planned Dataset Sources & Usage Permissions

All proposed datasets are official United Kingdom public-sector open records governed by the **[UK Open Government Licence v3.0 (OGL v3.0)](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)**, permitting free copying, adaptation, and redistribution with source attribution, and containing zero personally identifiable patient data:

| Dataset / Portal | Official Provider | Planned Metrics & Granularity | Access Link & Licence |
|---|---|---|---|
| **DEFRA UK-AIR / AURN & PCM** | UK Department for Environment, Food & Rural Affairs | Annual local-authority population-weighted $\text{PM}_{2.5}$ & 1 km gridded $\text{NO}_2$, $\text{PM}_{10}$, $\text{PM}_{2.5}$ | [uk-air.defra.gov.uk/data](https://uk-air.defra.gov.uk/data/) (OGL v3.0) |
| **London Atmospheric Emissions Inventory (LAEI)** | Greater London Authority (London Datastore) | Borough GIS boundaries, demographic density & urban air quality modelling | [data.london.gov.uk/air-quality](https://data.london.gov.uk/air-quality) (OGL v3.0) |
| **OHID Respiratory Disease Profile (Inhale)** | Office for Health Improvement & Disparities (NHS / GOV.UK) | Directly age-standardised emergency hospital admission rates for respiratory conditions | [fingertips.phe.org.uk/profile/inhale/data](https://fingertips.phe.org.uk/profile/inhale/data) · [REST API](https://fingertips.phe.org.uk/api#/Areas) (OGL v3.0) |

![Feasibility Verification of Official UK Open Data Sources](images/assgn01_data_sources_verification.png)

## 3. Proposed Methods, Tools & Six-Stage Pipeline

Because open borough-level hospital admissions and population-weighted air pollution records are published consistently on an **annual** resolution, this proposal deliberately scopes the analytical design to an annual panel across Greater London boroughs (2013–2024) rather than claiming unavailable weekly clinical microdata.

- **Core Tools Planned:** Python (`pandas`, `numpy`), statistical modelling (`scipy`, `statsmodels`), geospatial & analytical visualization (`matplotlib`, `seaborn`), Jupyter Notebooks (`.ipynb`), and Git/GitHub version control under PEP-8 and [UK Government Data Manual](https://www.gov.uk/guidance/government-data-standards-manual) provenance standards.

![Assignment 01 Six-Stage Pipeline & Dual-Panel Design Architecture](images/assgn01_pipeline_architecture.png)

| Stage | Planned Task | Planned Deliverable |
|---|---|---|
| **Stage 1: Data Acquisition** | Download air quality series from DEFRA / London Datastore and respiratory admission indicators from OHID Fingertips API; cross-reference epidemiology literature. | Raw data directory with source URL & access-date documentation |
| **Stage 2: Cleaning & Preprocessing** | Standardise annual period labels, harmonise ONS borough codes (`E09`), audit missing sensor readings, and merge exposure with health records. | Cleaned master panel (`london_air_health.csv`) |
| **Stage 3: Exploratory Data Analysis** | Compute descriptive statistics, cross-borough distributions, and year-on-year pollutant and admission trends. | Annotated EDA Jupyter Notebook |
| **Stage 4: Statistical Analysis** | Run Pearson/Spearman correlations, lagged regressions, and confounder-adjusted panel models with a 2020–2021 COVID-19 regime indicator and exclusion sensitivity test. | Statistical modelling notebook |
| **Stage 5: Visualization** | Construct a coordinated dual-panel spatial choropleth + annotated longitudinal time-series dashboard. | Publication-quality figures |
| **Stage 6: Final Synthesis** | Compile documented code, written academic report, and presentation slide deck. | Reproducible project archive & report |

## 4. Key Design Decisions & Limitations Identified During Ideation

1. **Temporal Granularity Alignment:** Open NHS/OHID borough-level emergency respiratory admissions are released as annual rates rather than daily/weekly counts; aligning the panel to annual borough-year observations ensures full public reproducibility without restricted data access.
2. **Ecological Fallacy & Confounding:** Borough-level correlations cannot establish individual-level clinical causality. Age-standardised rates, urban population density controls, and explicit sensitivity checks excluding the **2020–2021 COVID-19 hospital avoidance shock** are built directly into the study design.

## 5. Repository Structure & How to Inspect

Because Assignment 01 was an **ideation and research-design milestone** (prior to code execution in Assignment 02), this repository archives the original Word submission alongside an in-browser PDF edition and design diagrams:

```text
cisc7204-assignment-01/
├── README.md                                                        # Structured proposal overview & links
├── index.md                                                         # GitHub Pages showcase entry
├── _config.yml                                                      # GitHub Pages configuration
├── images/
│   ├── assgn01_pipeline_architecture.png                            # 6-stage pipeline & visual architecture
│   └── assgn01_data_sources_verification.png                        # Official UK OGL v3.0 portal verification
└── proposal/
    ├── CISC7204-Assgn01-MC660004-PreliminaryProjectProposal.pdf     # Browser-viewable PDF edition
    └── CISC7204-Assgn01-MC660004-PreliminaryProjectProposal.docx    # Original submitted Word document
```

- **Read the Proposal Directly:** Open [`proposal/CISC7204-Assgn01-MC660004-PreliminaryProjectProposal.pdf`](proposal/CISC7204-Assgn01-MC660004-PreliminaryProjectProposal.pdf) or download the `.docx` source.
- **Inspect the Executed Code, Cleaned Dataset & Interactive Dash App (Assignment 02):** Visit **[https://github.com/mc66000/cisc7204-assignment-02](https://github.com/mc66000/cisc7204-assignment-02)**.
- **Back to Main Portfolio Website:** **[https://mc66000.github.io/data-science-portfolio/](https://mc66000.github.io/data-science-portfolio/)**.


[← Back to Main Data Science Portfolio](index.md)
