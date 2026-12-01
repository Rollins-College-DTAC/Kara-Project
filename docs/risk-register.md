# Risk register

Ratings chosen by Kara (2026-12-01). The mitigations listed are controls that exist in this
repository. Claude assembled this table from Kara's ratings and the code; the reasoning
sentence under each row is for Kara to write in her own words.

| Risk | Likelihood | Impact | Mitigation (controls that exist) |
|---|---|---|---|
| A vendor (Jev/TypeSafe) whose architecture and training data are unpublished | Low | Low | Jev is not connected (`WIRED = False`), so Haiku classifies and the router logs why; if connected, its output goes through the same 0.6 and 0.5 thresholds, the trigger and human release. |
| Prompt injection in free text | Medium | High | Notes are redacted before any model call and treated as data; injection probability of 0.5 or more quarantines the record and opens an incident; Haiku caught 100% of injections on the 50-record gold set, the rules fallback caught 3 of 5 planted notes; no model can publish or release. |
| A misfiring trigger (false positive or false negative) | Low | Medium | z-score above 3.0 against the last 60 published imports, minimum 5 prior imports; the whole import is held, not just the odd row; a person releases or rejects every held import; demo run: 3 fired in 80, 2 real, 1 borderline false positive (z = 3.02); real ABA run: max z = 2.1, nothing fired. |
| Leaked API keys | Medium | Medium | Keys live only in `.env`, GitHub Actions secrets and Streamlit secrets; `.env` is git-ignored; secret scanning and push protection are on; GitHub sign-in uses `gh auth login`; exposed tokens and password were revoked or changed. Still open: the old Anthropic key in `.env` is not yet rotated. |
| Runaway cost on shared Console credits | Low | Medium | Kill switch (`MODEL_CALLS_ENABLED=false`); caps of 20,000 tokens per run and 500,000 per day; tests use `cfg_overrides` so they never call the API; the real-data pipeline runs with models off. The daily-report workflow spends tokens only when its key is valid. |

### Kara's reasoning

- **Jev/TypeSafe:** I rated this risk Low for both likelihood and impact because Jev is not currently connected, so it is not actively influencing imports. Although the vendors' lack of transparency remains a limitation, the existing screening and human-release controls reduce the potential impact if a vendor is integrated.
- **Prompt injection:** I rated likelihood Medium because free-text imports can still contain attempts to manipulate model behavior, even with redaction and screening in place. I rated impact High because a successful injection could undermine the reliability of an assessment, so quarantining suspicious records and preventing automated release are important safeguards.
- **Misfiring trigger:** I rated likelihood Low because the trigger uses a defined statistical threshold and a minimum number of prior imports, which helps avoid reacting to isolated fluctuations. I rated impact Medium because a false positive may delay an import and require additional review, while the human-release process helps prevent a flagged record from being automatically acted upon.
- **Leaked keys:** I rated likelihood Medium because API credentials remain a potential vulnerability, particularly when stored across multiple development and deployment environments, and an old Anthropic key still needs to be rotated. I rated impact Medium because secret scanning, push protection, and credential revocation reduce exposure, although an unrotated key leaves some residual risk.
- **Runaway cost:** I rated likelihood Low because the application has a kill switch, token caps, and testing configurations that avoid unnecessary model calls. I rated impact Medium because unexpected usage could consume shared credits or disrupt other users' access, but the existing limits and model-disabled real-data pipeline reduce that exposure.
