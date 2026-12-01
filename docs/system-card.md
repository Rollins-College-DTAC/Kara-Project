# System card

Claude assembled the facts below from the code and README. Kara: add your own sentence under
Purpose and under Limits.

## Purpose

- A governed data pipeline that lands, cleans, checks and publishes law school employment outcomes, holding anything that fails a consistency check or an anomaly test for a person to review.

## Case study

- A law school applicant comparing schools on employment, estimated net tuition, admissions and bar passage.

## Data

- The product runs on real ABA Standard 509 Information Reports and Employment Summary Reports: graduating classes 2016-2025, about 196 ABA-approved schools, with tuition, grants, admissions and bar passage from the newest reports (bar edition 2026). Source: abarequireddisclosures.org, downloaded by Kara. The ABA assumes no responsibility for inaccuracies in what schools report.
- The simulated generator (30 invented schools) exists only for development, tests and demos.
- Application status, offers and deadlines on the Compare Schools page are invented samples and labeled so.
- Free-text notes are redacted before any model call and treated as data, never instructions.

## Users

- A prospective law student reading the dashboard.
- A reviewer who releases or rejects held imports.

## Limits

- The 2026 employment edition is not published, so the newest class is 2025.
- Wilmington has no employment data; Dayton and Indiana-Indianapolis are excluded for inconsistent figures.
- Penn State Law/Dickinson, Arizona Summit, Whittier and the Savannah campus have no linked history across years.
- Net tuition excludes living costs and is not what any student pays; per-credit schools are estimated at 30 credits.
- The value index is illustrative; rank is by median LSAT, not a published ranking; Reach/Target/Safe is not an admissions model.
- A class project, not admissions advice.
- Gold-set results (Haiku): injection recall 100% (pass), category accuracy 85% (bar 90%, not met), 1 invented value (bar 0, not met).

## Model vendors

- Anthropic: Haiku and Sonnet through the Messages API.
- TypeSafe / Jev: not connected; architecture and training data unpublished.
- Snowflake: not used.
- GitHub (Actions, data branch) and Streamlit Community Cloud host the pipeline and app; they do not receive model prompts.
