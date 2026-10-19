# Christian Callahan

**Data Engineer — pipelines, warehouses, and model layers that make the numbers reproducible.**

I build the layer under the reporting: ingestion from source systems and public files, dimensional models in DuckDB and dbt, tested transformations, and reconciliation that proves the warehouse and the pipeline agree row for row. Four years owning the data layer inside a rural critical access hospital on Paragon: the BI-side data transformation on a Veradigm-to-Paragon EMR migration alongside Altera, 200+ automated reports and regulatory submissions with zero missed deadlines, and 340B compliance data. The executive reporting on top of it moved patient satisfaction 22 points, took the facility to its first 75th-percentile HCAHPS ranking, and replaced a $150,000 vendor dashboard implementation.

**The discipline underneath:** one definition per metric, tested transformations, chronological splits, stated limitations, and every number reproducible from a clean clone. A pipeline no one can rerun is a liability.

**Now —** Founder & Principal at [CGC Labs](https://cgclabs.org): one operator, three lines of work. Data engineering that turns legacy records into ML-ready training data and builds the warehouse behind the reporting, healthcare analytics (executive dashboards with one agreed definition per number), and storefront website design for independent retailers. Direct engagements, and still available to consulting firms as a subcontractor on data engineering and BI workstreams (white-label, NDA/MSA/IC in place, HIPAA and PHI insured).

---

### Featured Projects

**[Pit Wall Intelligence](https://github.com/CCallahan308/pit-wall-intelligence)** — End-to-end warehouse build: FastF1 ingestion into a DuckDB + dbt stack with staged and marted models across 33 circuits, feeding a calibrated LightGBM undercut classifier, a Monte Carlo race simulator, and a pit-cost calculator. The modeling is downstream of the schema; the schema is the project.

**[ED Operations Analytics](https://github.com/CCallahan308/ed-operations-scotland)** — Site-level forecasting of NHS Scotland A&E 4-hour compliance on real Public Health Scotland open data (7,022 Type-1 site-months, 2007–2026), shipped as a deployed Streamlit dashboard. A DuckDB star schema reconciled row-for-row to the Python pipeline, chronological split, frozen config, holdout scored exactly once. Gradient-boosted + persistence ensemble hits 2.72 pp holdout MAE against a 2.87 pp persistence baseline, but the paired-bootstrap 95% CI on that improvement includes zero, and the README leads with that rather than the win. 111 tests, CI on 3.11/3.12.

**[Rural Hospital Closure Risk](https://github.com/CCallahan308/rural-hospital-distress)** — Master's capstone, published as a [static executive report](https://ccallahan308.github.io/rural-hospital-distress/): 1–2 year closure/conversion risk for US rural hospitals assembled from raw public CMS cost reports alone. 89,912 hospital-years (1997–2021) containing 133 closures (0.148% base rate), with forward-chaining temporal CV, isotonic calibration, SHAP, and a 10-check leakage audit over the feature pipeline. Hold-out 2019–2021: AUROC 0.867 with 43.7× lift; 3 of the 6 real closures rank in the top 1.2% of scores. The central finding is a defect story: an in-sample calibration bug collapsed scores to ~0 for 11,759 of 11,760 hold-out rows, a false negative previously blamed on COVID relief funding. Finding and fixing it restored the ranking. 156 tests.

**[Churn ROI Simulator](https://github.com/CCallahan308/churn-roi-simulator)** — Event-log engineering at scale: 2.76M RetailRocket events sessionized and featurized into churn scores, then turned into a retention-budget decision about what a model is actually worth to a VP when the base rate caps the achievable lift. [Live demo →](https://saas-churn-simulator-ccallahan308.streamlit.app/)

**[A/B Test & Experimentation Analyzer](https://github.com/CCallahan308/ab-test-analyzer)** — A decision engine that returns ship / hold / iterate / kill, not a p-value: power against a pre-specified minimum worthwhile effect, CIs, Cohen's h, and a sample-ratio-mismatch check on every result; exploratory segments with Holm correction. On the canonical Udacity experiment (290,584 users) it returns an honest, well-powered null (p=0.19 with >99% power to detect the 1pp effect worth shipping) and explains why that is a decision, not a failure. Every README figure regenerates via `scripts/compute_findings.py`; all 16 analytical choices documented in `ASSUMPTIONS.md`. 37 tests.

**[SignalForge](https://github.com/CCallahan308/signalforge)** — Churn modeling on IBM Telco with statistical rigor: Optuna tuning, leakage-free CV, bootstrap 95% CIs, paired t-tests, calibration. The three models land within ~0.003 AUC with overlapping confidence intervals, so model choice is a calibration and interpretability call, not an accuracy race.

**[Ticket Intel](https://github.com/CCallahan308/ticket-intel)** — Support-ticket routing and summarization on Banking77 using TF-IDF + Naive Bayes by design: fast, interpretable, with a documented rationale for not using an LLM. [Live demo →](https://ticket-intel-ccallahan308.streamlit.app/)

---

### Also

- **[AutoModeler](https://github.com/CCallahan308/automodeler)** — Type a ticker, get a fully-linked 3-statement Excel model with native formulas. FMP API ingestion · FastAPI · Python.
- **[Ecommerce Retention & Growth](https://github.com/CCallahan308/ecommerce-retention-growth)** — LTV segmentation and win-back budget sizing on KKBox data, with a synthetic generator so the pipeline runs cold.

---

### Stack

`SQL` `Python` `dbt` `DuckDB` `PostgreSQL` `pandas` `Prisma` `Docker` `GitHub Actions` `pytest` `FastAPI` `Streamlit` `Tableau` `Excel` `TypeScript` `Next.js` `scikit-learn` `XGBoost` `LightGBM` `Optuna` `statsmodels`

---

### Background

- **Founder & Principal, CGC Labs** (2026–present) — three lines of work: data engineering that structures legacy records for ML/AI training and builds the warehouse behind the reporting, healthcare analytics (executive dashboards, one agreed definition per number via MeasureMap, audit-ready CMS, HCAHPS, and MBQIP reporting), and storefront website design for independent retailers. Direct retainers, and subcontract delivery for consulting firms.
- **BI Analyst** (4 years) — owned the data function at a critical access hospital on Paragon: the BI-side data transformation on a Veradigm-to-Paragon EMR migration alongside Altera, 200+ automated reports and submissions with zero missed deadlines, 340B compliance, and the executive, board, and clinical reporting on top of it (physician productivity, SDOH, sepsis, readmissions) in Tableau.
- **MBA + M.S. Data Science**, Eastern University (expected 2027).
- **Previously —** manufacturing and law enforcement: learned to find signal in noisy data and explain it to people who need a decision, not a model card.

---

[Portfolio](https://christiangcallahan.tech) · [CGC Labs](https://cgclabs.org) · [LinkedIn](https://www.linkedin.com/in/christiangcallahan/) · [Email](mailto:Christian.G.Callahan@gmail.com)
