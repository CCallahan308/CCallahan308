# GitHub profile copy audit

Reviewed November 28, 2026. Scope: the profile [README](../README.md), with matching LinkedIn ad drafts in [linkedin-ad-drafts.md](linkedin-ad-drafts.md).

**Diagnosis B: an existing voice worth preserving.** The README leads with explicit logic, source reconciliation, and documented handoffs. The edits keep that argument and its first-person voice.

The working audience is hiring managers evaluating data engineering candidates. The primary action is to review the projects. The next action is to email about a role. Project inquiries remain a secondary path.

## Findings and applied edits

| Finding | Applied edit | Reason |
| --- | --- | --- |
| The opening described a working philosophy before showing professional evidence. | Brought daily T-SQL ELT and billing-data validation into the opening from the existing professional-background section. | Gives the reader concrete evidence early without adding an experience claim. |
| The first links said only "Portfolio" and "Email." | Changed them to "Review my projects," "Discuss a role or project," and "View my portfolio." | Names the destination or action before the reader clicks. |
| Project descriptions repeated the retrieval mechanism or led with implementation details. | Tightened Multi-Hop GraphRAG and led Permission-aware RAG with the settings a reader can change. | Makes the projects easier to assess while preserving their technical scope. |
| The hospital-experience bullet packed several responsibilities into one sentence. | Split it into sentences covering ELT and modeling, clinic migration, and validation and reporting. | Makes the experience easier to scan without changing dates or responsibilities. |
| The profile ended with links but gave little guidance for an inquiry. | Added a contact section asking for the role or the project's sources, desired output, and timeline. | Makes the next step specific without promising availability or a response time. |

The smaller edits give Ticket Intel an active description and clarify that MeasureMap documents metric definitions. The headline already states the role and scope clearly, so it stays.

## Evidence and claim boundaries

Professional responsibilities, employment dates, education, and availability come from the existing README. This was an editorial review, not an employment or credential verification.

The featured project descriptions were checked against the public [Multi-Hop GraphRAG README](https://github.com/CCallahan308/multihop-graphrag#readme) and [Permission-aware RAG README](https://github.com/CCallahan308/permission-aware-rag#readme). This establishes agreement with the project documentation; it does not establish runtime behavior.

The revised copy retains these material limits:

- Multi-Hop GraphRAG uses 11 synthetic documents, hash embeddings, and heuristic answer extraction. Its three-question benchmark does not establish general accuracy or production performance.
- Permission-aware RAG's Streamlit demo simulates access rules. Its separate FastAPI and PostgreSQL backend does not run in that demo.
- Other project limits, the distinction between employment and independent work, and the coursework labels remain intact.

Broader accuracy claims would need a representative benchmark and reproducible evaluation. Production claims would need deployment evidence. Measured time savings would need a documented baseline and comparable results. The revised copy and ads make none of those claims.

## Headline and CTA alternatives

The applied headline remains: **Data engineer building SQL and Python pipelines, data models, and reporting systems.** It names the role and the work directly.

Two narrower headline options are available for a future emphasis change:

- **Data engineer focused on source reconciliation and documented SQL pipelines.** Emphasizes validation and handoff.
- **Data engineering backed by healthcare BI experience and independent Python projects.** Makes the experience and project distinction prominent.

The applied primary CTA is **Review my projects**. **See the code and demos** would emphasize inspection. **Explore the projects** would use a less directive tone.

## Editorial review

The final pass covered clarity, voice, reader benefit, supporting evidence, specificity, emotional tone, and friction near the contact links. It also checked for formulaic contrast lines, stacked negations, unsupported superlatives, and em dashes in short copy.

The tone stays practical. The copy gives readers work to inspect and a specific next step; it does not add urgency, testimonials, or numerical outcome promises.

## Verification results

- `git diff --check` passed for the tracked changes.
- All 21 original README link targets remain present. Local document links and heading anchors resolve.
- All 18 ad fields match their displayed character counts and stay within the stated drafting targets.
- Fourteen selected dates and material qualification phrases remain present. The project-documentation check did not execute the hosted demos.
- Tests were not run because the changes are prose only.
- A separate editorial reviewer approved the changes with no material findings. That review did not independently verify credentials or runtime behavior.
