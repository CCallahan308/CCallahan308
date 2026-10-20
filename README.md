# Christian Callahan

**Data engineer. I build the pipelines and the warehouse the reporting sits on.**

Ingestion from source systems and public files, dimensional models in DuckDB and dbt, SQL transformations under test, and reconciliation that proves the marts and the pipeline return the same numbers.

Four years as the data person inside a rural critical access hospital running Paragon. I did the BI-side data transformation on a Veradigm to Paragon EMR migration alongside Altera, ran 200+ automated reports and regulatory submissions without missing a deadline, and owned the 340B compliance data. The reporting built on top of that moved patient satisfaction 22 points, got the facility its first 75th-percentile HCAHPS ranking, and replaced a $150,000 vendor dashboard implementation.

How I work: one written definition per metric, tests on hand-calculated values, chronological splits, limitations stated in the README instead of buried, and every number reproducible from a clean clone. If someone else can't rerun the pipeline, it isn't finished.

Right now I run [CGC Labs](https://cgclabs.org), where the work splits three ways: data engineering (structuring legacy records into ML-ready training data, building the marts behind the reporting), healthcare analytics, and storefront websites for independent retailers. I take direct engagements, and I subcontract to consulting firms on data engineering and BI workstreams, white-label, with NDA/MSA/IC in place and HIPAA and PHI insured.

---

### Featured Projects

**[NY SPARCS Healthcare Operations BI](https://github.com/CCallahan308/ny-sparcs-healthcare-bi)** - A healthcare operations BI system a hospital system owns outright instead of renting per seat. Sixteen annual SPARCS public files (2009 to 2024, roughly 2.2M discharges a year) downloaded with a manifest, headers normalized across real schema drift, staged in DuckDB, cut into eight Parquet marts, and served through a six-page Streamlit app. Facility benchmarks use a case-mix adjusted cost index by indirect standardization, so a facility's own DRG mix weights its own rollup and nothing arbitrary gets introduced. Comparisons under 30 facility-DRG discharges are suppressed and counted, not dropped quietly. Annual metrics run through XmR control charts with 2020 shaded as an assignable-cause year. Payer work is labeled exposure, never margin, because the source carries no payment amounts. Demo marts are committed so a cold clone still renders every page.

**[Pit Wall Intelligence](https://github.com/CCallahan308/pit-wall-intelligence)** - FastF1 into a DuckDB and dbt warehouse: staged and marted models across 33 circuits, then a calibrated LightGBM undercut classifier, a Monte Carlo race simulator, and a pit-cost calculator on top. The modeling only works because the schema came first.

**[ED Operations Analytics](https://github.com/CCallahan308/ed-operations-scotland)** - Site-level forecasting of NHS Scotland A&E 4-hour compliance on real Public Health Scotland open data, 7,022 Type-1 site-months covering 2007 to 2026, deployed as a Streamlit dashboard. DuckDB star schema reconciled row for row against the Python pipeline, chronological split, frozen config, holdout scored exactly once. The gradient-boosted and persistence ensemble gets 2.72 pp holdout MAE against a 2.87 pp persistence baseline, but the paired-bootstrap 95% CI on that gap includes zero, so the README says that before it says anything about the win. 111 tests, CI on 3.11 and 3.12.

**[Rural Hospital Closure Risk](https://github.com/CCallahan308/rural-hospital-distress)** - My master's capstone, published as a [static executive report](https://ccallahan308.github.io/rural-hospital-distress/). One to two year closure and conversion risk for US rural hospitals, assembled from raw public CMS cost reports and nothing else: 89,912 hospital-years from 1997 to 2021 holding 133 closures, a 0.148% base rate. Forward-chaining temporal CV, isotonic calibration, SHAP, and a 10-check leakage audit across the feature pipeline. On the 2019 to 2021 holdout it hits 0.867 AUROC with 43.7x lift, and 3 of the 6 real closures land in the top 1.2% of scores. The real story is a bug: in-sample calibration collapsed scores to about zero for 11,759 of 11,760 holdout rows, and I had been blaming the resulting false negative on COVID relief funding. Fixing it restored the ranking. 156 tests.

**[Churn ROI Simulator](https://github.com/CCallahan308/churn-roi-simulator)** - 2.76M RetailRocket events sessionized and featurized into churn scores, then turned into a retention budget decision: what the model is actually worth to a VP once the base rate caps the lift you can get. [Live demo](https://saas-churn-simulator-ccallahan308.streamlit.app/)

**[A/B Test & Experimentation Analyzer](https://github.com/CCallahan308/ab-test-analyzer)** - Returns ship, hold, iterate, or kill instead of a p-value. Power against a minimum worthwhile effect set in advance, CIs, Cohen's h, and a sample-ratio-mismatch check on every result, with Holm correction on exploratory segments. On the canonical Udacity experiment (290,584 users) it returns a well-powered null, p=0.19 with better than 99% power to catch the 1pp effect that would have been worth shipping, and explains why that counts as a decision. Every figure in the README regenerates from `scripts/compute_findings.py`, and all 16 analytical choices are written down in `ASSUMPTIONS.md`. 37 tests.

---

### Also

- **[MeasureMap](https://measuremap.cgclabs.org/)** - KPI registry that installs on the hospital's own servers. One definition per measure, a named owner, the source system, the reason it's tracked, and an audit trail of every change, so finance, quality, and operations stop reporting three different readmission rates. Private repo; the site has the detail.
- **[SignalForge](https://github.com/CCallahan308/signalforge)** - Churn modeling on IBM Telco done carefully: Optuna tuning, leakage-free CV, bootstrap 95% CIs, paired t-tests, calibration. All three models land within about 0.003 AUC with overlapping CIs, which makes model choice a calibration and interpretability call rather than an accuracy race.
- **[Ticket Intel](https://github.com/CCallahan308/ticket-intel)** - Support ticket routing and summarization on Banking77 with TF-IDF and Naive Bayes on purpose: fast, interpretable, and the README says why an LLM was the wrong tool here. [Live demo](https://ticket-intel-ccallahan308.streamlit.app/)
- **[AutoModeler](https://github.com/CCallahan308/automodeler)** - Type a ticker, get a fully linked 3-statement Excel model with native formulas. FMP API ingestion, FastAPI, Python.
- **[Ecommerce Retention & Growth](https://github.com/CCallahan308/ecommerce-retention-growth)** - LTV segmentation and win-back budget sizing on KKBox data, with a synthetic generator so the pipeline runs cold.

---

### Stack

`SQL` `Python` `dbt` `DuckDB` `PostgreSQL` `pandas` `Parquet` `Prisma` `Docker` `GitHub Actions` `pytest` `FastAPI` `Streamlit` `Tableau` `Excel` `TypeScript` `Next.js` `scikit-learn` `XGBoost` `LightGBM` `Optuna` `statsmodels`

---

### Background

- **Founder and principal, CGC Labs** (2026 to present). Data engineering, structuring legacy records for ML and AI training and building the marts behind the reporting. Healthcare analytics, including audit-ready CMS, HCAHPS, and MBQIP reporting with one agreed definition per number through MeasureMap. Storefront website design for independent retailers. Direct retainers plus subcontract delivery for consulting firms.
- **BI Analyst**, four years. Owned the data function at a critical access hospital on Paragon: the BI-side data transformation on a Veradigm to Paragon EMR migration alongside Altera, 200+ automated reports and submissions with no missed deadlines, 340B compliance, and the executive, board, and clinical reporting on top of it in Tableau (physician productivity, SDOH, sepsis, readmissions).
- **MBA and M.S. Data Science**, Eastern University, expected 2027.
- Before that, manufacturing and law enforcement. Both taught me to find the signal in messy data and explain it to someone who needs a decision, not a model card.

---

[Portfolio](https://christiangcallahan.tech) · [CGC Labs](https://cgclabs.org) · [LinkedIn](https://www.linkedin.com/in/christiangcallahan/) · [Email](mailto:Christian.G.Callahan@gmail.com)
