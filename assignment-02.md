# Air Quality and Public Health: Urban Air Pollution & Respiratory Hospital Admissions in Greater London (2013–2024)

**Course:** CISC7204 Data Science and Data Visualisation (2026-1 001K), University of Macau  
**Assignment:** Assignment 02 — Revised Project Proposal & Completed Pair Project (Class K — Pair 14)  
**Authors:** Katherine Ao Kit I (`MC660004`, `mc66000@um.edu.mo`) & Tom Ho Man Hou (`MC661647`)  
**Project Status:** **Completed** (`v1.0.0` · `audit-verified-v1.0` · 6 Executed Notebooks · 12 High-DPI Figures · Plotly Dash App · 18/18 `pytest` Checks Passing)  
**Main Portfolio Website:** [https://mc66000.github.io/data-science-portfolio/](https://mc66000.github.io/data-science-portfolio/)

## 1. Research Question & Evolution from Revised Proposal

> **"To what extent do fluctuations in ambient air pollutant concentrations ($\text{PM}_{2.5}$, $\text{NO}_2$, $\text{PM}_{10}$) correlate with the rate of respiratory-related emergency hospital admissions across Greater London boroughs between 2013 and 2024?"**

This repository houses **both** our **Revised Project Proposal** ([`docs/proposal/CISC7204-Assgn02-Pair14-RevisedProjectProposal.pdf`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/docs/proposal/CISC7204-Assgn02-Pair14-RevisedProjectProposal.pdf)) and the **completed end-to-end empirical pipeline, interactive Plotly Dash decision tool, 22-page Final Report, and Slide Deck**:

| Milestone Artifact | Location in Repository | Summary |
|---|---|---|
| **Revised Project Proposal (PDF & DOCX)** | [`docs/proposal/`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/docs/proposal/) | Refines the [Assignment 01 Proposal](https://github.com/mc66000/cisc7204-assignment-01) around annual ONS borough-level harmonisation and COVID-19 sensitivity controls |
| **Cleaned Master Panel (`london_air_health.csv`)** | [`data/processed/london_air_health.csv`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/data/processed/london_air_health.csv) | 396 authority-years (`33 LAs × 12 yrs`); **384 balanced analytic borough-years** (`N = 32` boroughs, excluding suppressed City of London clinical cells without zero-imputation) |
| **Executed Jupyter Notebooks (`01`–`06`)** | [`notebooks/`](https://github.com/mc66000/cisc7204-assignment-02/tree/main/notebooks) | Six reproducible narratives from SHA-256 ingestion and GIS EDA to panel regressions, distributed lags, and COVID-19 sensitivity |
| **Interactive Plotly Dash System** | [`dashboard/app.py`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/dashboard/app.py) | Live multi-filter borough map, trajectories, regression explorer, and dynamic plain-language captions |
| **Final Pair Report (22 pp.) & Slide Deck** | [`docs/cisc7204-Class_K-Pair_14-FinalReport.pdf`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/docs/cisc7204-Class_K-Pair_14-FinalReport.pdf) · [`FinalPPT.pptx`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/docs/cisc7204-Class_K-Pair_14-FinalPPT.pptx) | Full methodology, diagnostics, visual critique, and [`DEMO_WALKTHROUGH_SCRIPT.md`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/docs/DEMO_WALKTHROUGH_SCRIPT.md) |

## 2. Dataset Sources & Usage Permissions

All **68 upstream official files (393.23 MB)** are publicly licensed under the **[UK Open Government Licence v3.0 (OGL v3.0)](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)**, verified via SHA-256 digests in [`data/checksums.sha256`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/data/checksums.sha256) and [`data/raw_manifest.json`](https://github.com/mc66000/cisc7204-assignment-02/blob/main/data/raw_manifest.json), with zero personal or restricted health records:

- **[DEFRA UK-AIR Pollution Climate Mapping (PCM)](https://uk-air.defra.gov.uk/data/pcm-data)** *(OGL v3.0)*: 12 local-authority population-weighted $\text{PM}_{2.5}$ CSVs + 36 gridded 1 km $\times$ 1 km $\text{NO}_2$, $\text{PM}_{10}$, and $\text{PM}_{2.5}$ surfaces (`1,577` Greater London cells in `EPSG:27700`).
- **[OHID Fingertips Public Health Profiles API (`Inhale`)](https://fingertips.phe.org.uk/profile/inhale/data)** *(OGL v3.0)*: Age-standardised emergency hospital admissions for adult COPD aged 35+ (`IID 92302`), childhood asthma `<19` (`IID 90810`), early-childhood LRTI `0–4` (`IID 94195`), all-age respiratory mortality (`IID 93963`), NHS 5-ICB all-ages respiratory admissions (`IID 93575`), IMD 2019 deprivation, smoking prevalence, and fuel poverty.
- **[Imperial College ERG London Air Quality Network (LAQN)](https://api.erg.ic.ac.uk/AirQuality/Information/MonitoringSites/GroupName=London/Json)** *(Open data)*: Ground-truth annual monitoring across `163` London roadside and urban background sensor stations.
- **[Greater London Authority (London Datastore)](https://data.london.gov.uk/dataset/statistical-gis-boundary-files-for-london-20od9)** *(OGL v3.0)*: Borough vector GIS polygons (`EPSG:27700` / `WGS84`) and mid-year population density denominators.

## 3. Methods & Tools Used

- **Languages & Libraries:** Python 3, `pandas`, `numpy`, `pyarrow`, `geopandas` / `shapely`, `scipy`, `statsmodels` (borough-clustered OLS, Two-Way Fixed Effects, Clustered Poisson GLM, distributed lags `t, t-1, t-2`), `scikit-learn` (PCA & $k$-means borough risk typology), `matplotlib`, `seaborn`, `plotly`, `dash`, and `pytest` (`18/18` automated verification tests).
- **Three Administrative Data Governance Audits:**
  1. *Clinical Tier Stratification:* Models E09 borough cohorts (`COPD 35+`, `Asthma <19`, `LRTI 0–4`) separately from 5-ICB all-ages respiratory admissions (`IID 93575`) rather than fabricating an invalid borough sum.
  2. *Zero-Imputation Ban:* Retains suppressed City of London (`E09000001`) hospital cells as `NaN`, yielding a balanced panel of `N = 32` boroughs (`384` borough-years).
  3. *Codebook Crosswalk Verification:* Harmonises 2013–2020 DEFRA UWE codes (`326`–`358`) to ONS `E09` codes, matching OHID PHOF `IID 93867` within `0.00005 µg/m³`.

## 4. Key Findings & Visualizations

1. **37%–39% Pollution Decline, Yet a Persistent WHO Gap:** Across the 32 analytic boroughs, population-weighted $\text{PM}_{2.5}$ dropped **36.9%** from **14.11 µg/m³** (`2013`) to **8.91 µg/m³** (`2024`; trough **8.30 µg/m³** in `2023`), and 1 km grid-mean $\text{NO}_2$ dropped **39.3%** from **29.00** to **17.59 µg/m³**. Every London borough met the UK 10 µg/m³ target by 2023–2024, yet **0 of 33 authorities** met the **[WHO 2021 Air Quality Guideline](https://www.who.int/publications/i/item/9789240034228)** of **5.0 µg/m³**.
2. **Robust Confounder-Adjusted COPD & Asthma Gradients (`Model M2`):** Controlling for IMD 2019 deprivation, adult smoking prevalence, log population density, Inner London status, and the 2020–2021 pandemic regime, each **+1 µg/m³** increase in $\text{PM}_{2.5}$ is associated with **+18.15 adult COPD emergency admissions per 100,000** ($p < 0.0001$, Clustered Poisson $\text{IRR} = 1.0331$) and **+7.74 paediatric asthma admissions per 100,000** ($p = 0.002$). Excluding 2020–2021 strengthens the adjusted COPD slope to **+19.26 per 100,000** ($p < 0.0001$).
3. **Local $\text{NO}_2$ Survives Strict Borough Fixed Effects (`Model M3`):** Within-borough fixed effects yield a significant slope of **+8.97 COPD admissions per 100,000 per +1 µg/m³ $\text{NO}_2$** ($\text{SE} = 2.72, p = 0.0010, R^2 = 0.874$), whereas regional $\text{PM}_{2.5}$ attenuates under borough FE ($+3.95, p = 0.305$) because secondary aerosols move largely in lockstep across South-East England.

![Dual Choropleth & Longitudinal Trajectories (2013–2024)](images/assgn02_01_dual_choropleth_timeseries.png)

![Progressive Econometric Panel Regressions & Confounder Controls](images/assgn02_07_panel_regression_forest.png)

![Interactive Plotly Dash Decision System Overview](images/assgn02_12_dashboard_overview.png)

## 5. Limitations

- **Ecological Observational Design:** Borough-year aggregate associations measure population-level environmental burden and cannot establish individual clinical causality or personal indoor exposure.
- **2020–2021 Pandemic Healthcare Shock:** Emergency respiratory admissions fell `49%–84%` during 2020 lockdowns due to hospital avoidance and viral suppression, inflating naive unadjusted correlations; only pandemic-controlled (`M2`/`M3`) or COVID-excluded specifications should inform policy.
- **Regional Collinearity in Two-Way Fixed Effects:** Adding simultaneous borough and year dummies absorbs ~96% of regional $\text{PM}_{2.5}$ variance across London's compact geography, requiring multi-city panels or daily clinical microdata to isolate short-term particulate spikes under Two-Way FE.

## 6. Instructions for Running the Analysis

Because the cleaned analytical datasets (`data/processed/london_air_health.csv`, ~2.1 MB total) are bundled directly in this repository, **all regressions, figures, tests, and the interactive dashboard run out of the box with zero external downloads**:

```bash
# 1. Install Python dependencies
python -m pip install -r requirements.txt

# 2. Regenerate all empirical summary tables, JSON metrics, and 12 high-DPI figures (~22s)
python run_all.py --stage pipeline

# 3. Run the 18 automated pytest verification & checksum contract checks
python -m pytest tests -q

# 4. Launch the interactive Plotly Dash explorer at http://127.0.0.1:8050
python dashboard/app.py
```

*(Optional)* To re-download all 68 raw upstream UK OGL v3.0 files (393.23 MB) from DEFRA, OHID, LAQN, and London Datastore and verify their SHA-256 checksums from scratch, run `python run_all.py --stage data`.

## 7. Repository Layout

```text
cisc7204-assignment-02/
├── README.md                        # Project overview, findings, limitations & reproduction guide
├── requirements.txt                 # Python dependencies
├── run_all.py                       # Cross-platform pipeline orchestrator (smoke|data|pipeline|dashboard)
├── images/                          # Key readable visualizations highlighted in README & Portfolio
├── figures/                         # All 12 analytical PNG figures + provenance JSON sidecars
├── notebooks/                       # 01–06 executed Jupyter Notebooks + build_notebooks.py
├── src/                             # Modular Python package (pair14) & stage scripts (00–06)
├── dashboard/                       # Interactive Plotly Dash web application
├── data/                            # Cleaned london_air_health.csv, sample fixtures & checksums.sha256
├── outputs/                         # Verified CSV regression tables & JSON metrics
├── tests/                           # 18 automated pytest data-contract & metric-pinning checks
└── docs/
    ├── proposal/                    # Revised Project Proposal (.pdf & .docx)
    ├── cisc7204-Class_K-Pair_14-FinalReport.pdf
    ├── cisc7204-Class_K-Pair_14-FinalPPT.pptx
    └── DEMO_WALKTHROUGH_SCRIPT.md
```


[← Back to Main Data Science Portfolio](index.md)
