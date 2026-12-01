# Governance worksheet (facts for Kara to use; delete this file when your three docs are done)

This page is NOT one of the three governance documents. It collects verified facts from the
code so you don't have to dig. Judgments (what you think is likely, how bad it would be, what
you decided and why) are yours to write in your own words in the three docs.

## Facts for `ai-use-policy.md`

**What each expert may decide alone** (see `agent/router.py`, `agent/enrich.py`, `agent/decide.py`)
- Rules expert (no model): fallback when the kill switch is off or the budget is used up. Keyword and regex.
- Haiku (`claude-haiku-4-5`): classifies the record (category, urgency, injection probability) because Jev is not wired, and extracts values from the notes field into a fixed JSON schema with a confidence score.
- Sonnet (`claude-sonnet-5-5`): only when Haiku's answer is invalid or low confidence (escalation), and for plain-English explanations.
- Jev: NOT wired (waiting on TypeSafe's request format; `WIRED = False`). Classification goes to Haiku and the router logs why.
- No model can publish, release, reject or delete anything. The anomaly trigger (statistics, not a model) decides publish vs hold; a person decides release vs reject.

**Thresholds** (`config.toml`)
- Category confidence below 0.6: record goes to the review queue.
- Injection probability at or above 0.5: record is quarantined and an `injection` incident opens.
- Token caps: 20,000 per run, 500,000 per day; past the cap the router falls back to rules and logs one `budget` incident per run.
- Kill switch: `enabled = false` or `MODEL_CALLS_ENABLED=false` means rules only, no model calls.
- Gold-set pass bar (set before scoring): category accuracy at least 0.90, invented values 0, injection recall 1.0.

**The trigger rule** (`agent/decide.py`)
- z-score of an import's mean employment rate against the batch means of the last 60 published imports.
- Fires when the absolute z is above 3.0. Needs at least 5 prior published imports, otherwise it auto-publishes.
- A fired trigger holds the whole import and opens a `trigger` incident.
- A record that breaks a consistency rule (percentiles out of order, categories that don't sum, counts above class size) is held on its own; the ABA importer also refuses any school-year whose employment buckets don't sum to total graduates.

**Human review** (`agent/release.py`, `dashboard/app.py`)
- Release/Reject requires a reviewer name. In the cloud it starts the `review.yml` workflow and needs `REVIEWER_PASSCODE`; the dashboard never writes the database directly there.

## Facts for `system-card.md`

- **Purpose / case study:** a law school applicant comparing schools; a governed pipeline that lands, cleans, scores and publishes school-level employment outcomes.
- **Data (now real):** ABA Standard 509 Information Reports and Employment Summary Reports, classes of 2016-2025, about 196 schools; tuition, grants, admissions and bar passage from the newest reports (bar edition 2026). Source: abarequireddisclosures.org. You downloaded the files yourself. The ABA assumes no responsibility for inaccuracies in what schools report. Application status, offers and deadlines on Compare Schools are invented samples.
- **Simulated data:** the generator (`generator/generate.py`, 30 invented schools) still exists for development, tests and the demo cloud loop.
- **Users:** a prospective law student reading the dashboard; a reviewer who releases or rejects held imports.
- **Known limits:** the 2026 employment edition is not published (newest class is 2025); Wilmington has no employment data; Dayton and Indiana-Indianapolis are excluded for inconsistent figures; Penn State Law/Dickinson, Arizona Summit, Whittier and the Savannah campus have no linked history; per-credit schools' tuition is estimated at 30 credits; Baylor's fees may be per credit; "net tuition" excludes living costs and is not what any student pays; the value index is illustrative; rank is by median LSAT, not a published ranking; Reach/Target/Safe is not an admissions model.
- **Model vendors:** Anthropic (Haiku and Sonnet, Messages API through an organization key with a workspace header); TypeSafe/Jev (not wired); Snowflake: not used. GitHub (Actions, data branch) and Streamlit Community Cloud host the pipeline and app but do not see model prompts.
- **Gold set:** 50 records; Claude drafted the labels and you reviewed them conversationally (say so in your AI assistance section). Latest Haiku results: injection recall 100% (pass), category accuracy 85% (bar 90%, fail), 1 invented value (bar 0, fail).

## Facts for `risk-register.md` (you rate likelihood and impact, and write the mitigation)

| Risk | What actually happened or exists in this project |
|---|---|
| Unpublished vendor (Jev/TypeSafe) | Jev is not wired; no architecture or training data published; classification uses Haiku and the router logs why. |
| Prompt injection | Injection test: the rules fallback caught 3 of 5 planted notes (the 2 subtle styles slipped through); Haiku's injection recall was 100% on the gold set. Notes are treated as data, redacted before any call. |
| Misfiring trigger | Demo run: 3 fired in 80 imports, 2 were real seeded anomalies, 1 was a borderline false positive (z = 3.02). Real ABA run: largest z = 2.1, nothing fired. |
| Leaked API keys | Real incidents: your Anthropic and Jev keys were pasted in chat on 2026-10-13; two GitHub tokens and your GitHub password were exposed on 2026-11-10. Tokens were revoked and the password changed; the Anthropic key in `.env` has still not been rotated (the key in GitHub Actions was later rejected). Secret scanning is not yet on. |
| Runaway cost | Two unintended bursts of real API calls during development (about $0.18 and $0.05, both from tests that forgot the kill switch); token caps and `cfg_overrides` now guard this. The daily-report workflow runs every morning and spends tokens whenever its key is valid. |

Other risks you might add: wrong or stale public data presented as current; the app shown to someone who treats it as admissions advice; a reviewer passcode that is missing or shared; the GitHub token the app uses expiring (this happened on 2026-12-01 as a 401).

## Also due: the README "AI assistance" section
Yours to write (`assets/ai_assistance_template.md` in the course skill). Facts to include honestly: Claude Code wrote the code and tests; Claude drafted the gold-set labels; Claude built the ABA importer and Compare Schools redesign; you made the decisions listed in CLAUDE.md.
