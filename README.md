# Christian G. Callahan

**Data engineer building SQL and Python pipelines, data models, and reporting systems.**

United States | Remote · Open to data engineering roles and project work.

I make the logic explicit, reconcile results to the source, and document the handoff. In healthcare BI, I built daily T-SQL ELT and billing-data validation checks. My independent Python projects use public or synthetic data.

[Review my projects](#selected-work) · [Discuss a role or project](mailto:christian.g.callahan@gmail.com) · [View my portfolio](https://www.christiangcallahan.tech/)

## Selected work

These are independent portfolio and academic projects using public or synthetic data.

### [Multi-Hop GraphRAG](https://github.com/CCallahan308/multihop-graphrag)

I combined graph traversal and vector search with Python, Kuzu, and LanceDB to connect evidence across documents. Compare retrieval paths and inspect the passages behind each answer in the Streamlit demo.

The demo uses 11 synthetic documents, hash embeddings, and heuristic answer extraction. Its three-question benchmark illustrates the approach; it does not establish general accuracy or production performance.

[Try the demo](https://ccallahan308-multihop-graphrag.streamlit.app/) · [Read the approach](https://github.com/CCallahan308/multihop-graphrag/blob/main/README.md)

### [Permission-aware RAG](https://github.com/CCallahan308/permission-aware-rag)

Change the tenant, role, and clearance settings to see which synthetic hospital records become eligible for retrieval. I built the demo in Python, filtering records before ranking the eligible passages with lexical cosine similarity.

The Streamlit demo simulates access rules without authentication or database row-level security. The repository includes a separate FastAPI backend with PostgreSQL row-level security, pgvector, and tenant audit chains; that backend does not run in the demo.

[Try the demo](https://ccallahan308-permission-aware-rag.streamlit.app/) · [Read the approach](https://github.com/CCallahan308/permission-aware-rag/blob/main/README.md)

## Other builds

- **[NY SPARCS Healthcare Operations BI](https://github.com/CCallahan308/ny-sparcs-healthcare-bi):** Python and DuckDB normalize annual discharge files across schema changes and build Parquet reporting marts. The app explores sample data, not statewide totals.
- **[ED Operations Analytics](https://github.com/CCallahan308/ed-operations-scotland):** Scotland's emergency-department data modeled by site and month in SQL and Python, with reconciliation checks. The forecast comparison's uncertainty interval includes zero improvement.
- **[Ecommerce Retention & Growth](https://github.com/CCallahan308/ecommerce-retention-growth):** Subscription features using data available before each prediction cutoff, with a real-data sample and a separate synthetic demo.
- **[AutoModeler](https://github.com/CCallahan308/automodeler):** Financial data to Excel models with linked formulas. Stops when a balance-sheet adjustment exceeds the configured limit.
- **[Ticket Intel](https://github.com/CCallahan308/ticket-intel):** Classifies support tickets with TF-IDF and Naive Bayes. The app uses synthetic examples; code and evaluation are in the repository.
- **[SignalForge](https://github.com/CCallahan308/signalforge):** Churn-model comparison on IBM Telco data, with calibration and evaluation choices documented. [Portfolio case study](https://www.christiangcallahan.tech/projects/signalforge).

Additional work: [Rural Hospital Closure Risk](https://github.com/CCallahan308/rural-hospital-distress) · [Pit Wall Intelligence](https://github.com/CCallahan308/pit-wall-intelligence) · [A/B Test & Experimentation Analyzer](https://github.com/CCallahan308/ab-test-analyzer)

## Current work

### [CGC Labs](https://cgclabs.org/)

My independent data engineering practice for organizations big and small, across industries. I extract data from legacy systems and files, build quality checks and documented pipelines, and hand off code and runbooks.

### [MeasureMap](https://measuremap.cgclabs.org/)

A product in progress for documenting metric definitions, named owners, written formulas, source references, and reporting links. Source references are metadata. MeasureMap does not run pipelines or calculations.

## Professional background

- **Founder and Principal, CGC Labs** (May 2026 to present). Independent practice focused on data engineering, documented pipelines, and handoff.
- **Business Intelligence Analyst, critical access hospital** (February 2023 to May 2026). I built daily T-SQL ELT and dimensional models. For an acquired clinic's migration into Paragon, I created SQL staging and transformation. I added billing-data validation checks and automated recurring reports and regulatory submissions.
- **MBA and M.S. Data Science studies, Eastern University** (in progress, expected 2027).
- **Bachelor of Applied Science, Business Administration, Peru State College** (2022).
- Earlier work in manufacturing and law enforcement taught me to find the useful signal in messy information and explain it to people making decisions.

## Tools by context

- **Professional work:** T-SQL, PL/SQL, dimensional modeling, ETL and ELT, Tableau, Power Automate, Excel, and Paragon EHR data integration.
- **Independent projects:** Python, DuckDB, dbt, pandas, Parquet, Kuzu, LanceDB, pytest, GitHub Actions, FastAPI, Streamlit, TypeScript, Next.js, scikit-learn, XGBoost, LightGBM, and Optuna.
- **Graduate coursework:** Snowflake, BigQuery, Power BI, and R. I do not present these as production experience.

## Discuss a role or project

If you're hiring, email me the role and what your team needs to build. For project work, share your data sources, desired output, and timeline.

[Email Christian](mailto:christian.g.callahan@gmail.com) · [View my portfolio](https://www.christiangcallahan.tech/)

---

[Portfolio](https://www.christiangcallahan.tech/) · [CGC Labs](https://cgclabs.org/) · [MeasureMap](https://measuremap.cgclabs.org/) · [LinkedIn](https://www.linkedin.com/in/christiangcallahan/) · [Email](mailto:christian.g.callahan@gmail.com)
