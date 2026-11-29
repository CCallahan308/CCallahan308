# LinkedIn ad copy drafts

Drafted November 28, 2026. Working assumption: LinkedIn single-image ads aimed at hiring managers evaluating data engineering candidates. These are initial copy concepts; no campaign performance data was supplied.

Advertiser identity: **Christian G. Callahan**. Destination for all six drafts: [GitHub profile](https://github.com/CCallahan308).

Primary action: review the projects, then use the profile's email link to discuss a role or project. Platform button: **Learn More**, one of LinkedIn's supported CTA options. The introductory text and headline carry the specific action.

Counts include spaces and punctuation. Drafts stay within 150 characters for introductory text and 70 for headlines. Descriptions also stay within 70 characters, following the stricter Audience Network recommendation on [LinkedIn's single-image ad specifications](https://business.linkedin.com/advertise/ads/ads-guide/single-image-ads). These are drafting targets to reduce truncation, not the platform's maximum field lengths.

## Source reconciliation

### A1

- **Introductory text (99/150):** I reconcile pipeline results to the source and document the handoff. Review my SQL and Python work.
- **Headline (36/70):** Review SQL pipelines and data checks
- **Description (55/70):** Open to remote data engineering roles and project work.
- **Grounding:** S1.

### A2

- **Introductory text (106/150):** Hiring a data engineer? See how I build SQL and Python pipelines, check results, and document the handoff.
- **Headline (36/70):** Review SQL pipelines and data checks
- **Description (55/70):** Open to remote data engineering roles and project work.
- **Grounding:** S1.

Hypothesis: among hiring managers evaluating SQL and data engineering candidates, A2's hiring question will produce a higher outbound click-through rate than A1's statement of working method.

## Healthcare BI experience

### B1

- **Introductory text (122/150):** My healthcare BI work includes daily T-SQL ELT and billing-data validation. Review my background and independent projects.
- **Headline (36/70):** Review my healthcare data experience
- **Description (66/70):** Healthcare BI experience and clearly labeled independent projects.
- **Grounding:** S1.

### B2

- **Introductory text (125/150):** Hiring for healthcare data work? I built daily T-SQL ELT and billing-data checks. See my background and independent projects.
- **Headline (36/70):** Review my healthcare data experience
- **Description (66/70):** Healthcare BI experience and clearly labeled independent projects.
- **Grounding:** S1.

Hypothesis: among healthcare data hiring managers, B2's hiring question will produce a higher outbound click-through rate than B1's experience statement.

## Inspectable retrieval demos

### C1

- **Introductory text (118/150):** Try Multi-Hop GraphRAG and Permission-aware RAG. Inspect retrieval paths and simulated access rules on synthetic data.
- **Headline (50/70):** Inspect retrieval paths and simulated access rules
- **Description (66/70):** Independent demos using synthetic data. View code and limitations.
- **Grounding:** S2 and S3.

### C2

- **Introductory text (131/150):** Which passages support an answer? Inspect Multi-Hop GraphRAG and Permission-aware RAG, both independent demos using synthetic data.
- **Headline (50/70):** Inspect retrieval paths and simulated access rules
- **Description (66/70):** Independent demos using synthetic data. View code and limitations.
- **Grounding:** S2 and S3.

Hypothesis: among hiring managers evaluating retrieval and Python work, C2's evidence question will produce a higher outbound click-through rate than C1's direct invitation.

## Grounding sources

- **S1:** [Profile opening](../README.md#christian-g-callahan), [professional background](../README.md#professional-background), and [tools by context](../README.md#tools-by-context). SQL and hospital BI claims describe professional work; Python projects are independent work. Availability is the existing profile statement.
- **S2:** [Multi-Hop GraphRAG project documentation](https://github.com/CCallahan308/multihop-graphrag#readme). The concept promotes inspecting retrieval paths in a synthetic demonstration, without claiming measured accuracy or production use.
- **S3:** [Permission-aware RAG project documentation](https://github.com/CCallahan308/permission-aware-rag#readme). Access settings are simulated in the Streamlit demo. The ads do not present it as deployed hospital security.

## Test comparison

Within each pair, change only the introductory text. Keep the headline, description, image, destination, audience, placements, and delivery settings the same. Compare outbound clicks divided by impressions. No lift magnitude is specified because no baseline was supplied.

These hypotheses are proposals to test, not performance findings. No winning concept has been established. No campaign was created or launched. Images are outside this copy draft.
