# Christian G. Callahan

**Data engineer and BI analyst · Founder of [CGC Labs](https://cgclabs.org/)**

I build data pipelines that your team can run and check. When a report changes, I want the person responsible for it to be able to trace the number back to the source.

In my hospital BI role, I built daily SQL loads, checked billing data and helped move clinic records into Paragon. Today I take on contract data engineering work through CGC Labs. You keep the code, the checks and the instructions for running it.

**[See the pipeline code](https://github.com/CCallahan308/ny-sparcs-healthcare-bi/blob/main/src/ingest.py)** · [Discuss a project with CGC Labs](https://cgclabs.org/hire-a-data-engineer) · [See MeasureMap](https://measuremap.cgclabs.org/)

## Selected work

These are independent projects using public data. The hospital work above was part of my employment.

### [New York hospital discharges](https://github.com/CCallahan308/ny-sparcs-healthcare-bi)

How do you compare hospital activity across 16 years when the state changes the files? I mapped the fields in New York’s 2009–2024 SPARCS releases to a common structure in Python. A dbt test checks the reporting totals against the discharge records. The hosted demo uses samples from three years.

[Compare the yearly schemas](https://github.com/CCallahan308/ny-sparcs-healthcare-bi/blob/main/docs/schema_drift.md) · [Inspect the SQL reconciliation test](https://github.com/CCallahan308/ny-sparcs-healthcare-bi/blob/main/sparcs_dbt/tests/assert_marts_reconcile_to_discharges.sql) · [Read the metric definitions](https://github.com/CCallahan308/ny-sparcs-healthcare-bi/blob/main/docs/metric_definitions.md)

### [Emergency department wait times in Scotland](https://github.com/CCallahan308/ed-operations-scotland)

Would a forecasting model beat using last month’s four-hour compliance rate? Across 30 sites, the model missed by 2.72 percentage points on average, compared with 2.87 for last month’s rate. The uncertainty interval included zero improvement, so I’d keep the simpler forecast as the benchmark.

## MeasureMap

Quality excludes planned readmissions. Finance counts only patients who return to the same hospital. Both reports say “30-day readmission rate.” Which definition did the board approve?

I built [MeasureMap](https://measuremap.cgclabs.org/) so hospital and health plan teams can look up the definition, see who owns it and check which version applied on the report date. It runs on your servers. Your reporting system still calculates the rate.

[See the example and book a 20-minute demo](https://measuremap.cgclabs.org/) · [Compare license costs](https://measuremap.cgclabs.org/pricing)

## More projects

- [Permission-aware retrieval](https://github.com/CCallahan308/permission-aware-rag) filters synthetic records before ranking them. The demo simulates access rules.
- [Multi-Hop GraphRAG](https://github.com/CCallahan308/multihop-graphrag) traces answers through 11 synthetic documents using graph and vector search.
- [Ecommerce retention](https://github.com/CCallahan308/ecommerce-retention-growth) uses only information available before each prediction cutoff.

## Professional background

- **Founder and Principal, CGC Labs** (May 2026 to present). Independent practice focused on data engineering, documented pipelines, and handoff.
- **Business Intelligence Analyst, critical access hospital** (February 2023 to May 2026). I built daily T-SQL ELT and dimensional models. For an acquired clinic's migration into Paragon, I created SQL staging and transformation. I added billing-data validation checks and automated recurring reports and regulatory submissions.
- **MBA, Eastern University** (in progress, expected 2027).
- **Bachelor of Applied Science, Business Administration, Peru State College** (2022).
- Earlier work in manufacturing and law enforcement taught me to find the useful signal in messy information and explain it to people making decisions.

## Work with me

For a project, tell me where the data lives, what you need to produce and when it’s due. [Talk to me at CGC Labs](https://cgclabs.org/hire-a-data-engineer).

I’m also open to remote data engineering roles in the United States. [Email me about a role](mailto:christian.g.callahan@gmail.com) · [Portfolio](https://www.christiangcallahan.tech/) · [LinkedIn](https://www.linkedin.com/in/christiangcallahan/)
