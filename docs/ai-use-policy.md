# AI use policy

Claude assembled the facts below from the code (`config.toml`, `agent/router.py`,
`agent/enrich.py`, `agent/decide.py`). Kara: add your own sentence on why you chose each rule.

## What each expert may decide alone

- Rules expert (no model): fallback when the kill switch is off or a token cap is hit.
- Haiku (`claude-haiku-4-5`): classifies a record (category, urgency, injection probability) and extracts values from the notes field into a fixed JSON schema with a confidence score.
- Sonnet (`claude-sonnet-5-5`): only when Haiku's answer is invalid or low confidence, and for plain-English explanations.
- Jev: not connected; Haiku classifies instead and the router logs why.
- No model can publish, release, reject or delete anything.

## Jev confidence threshold

- Jev is not connected, so there is no Jev threshold in force today.
- The classifier in use (Haiku) is held to: category confidence below 0.6 sends the record to the review queue; injection probability of 0.5 or more quarantines it and opens an incident.
- If Jev is connected later, the same two thresholds apply to it.

## The trigger rule and its threshold

- z-score of an import's mean employment rate against the batch means of the last 60 published imports.
- Fires when the absolute z is above 3.0; needs at least 5 prior published imports, otherwise it auto-publishes.
- A fired trigger holds the whole import and opens a `trigger` incident.
- Separately, a record that breaks a consistency rule is held on its own: percentiles out of order, employment categories that do not sum, or counts above the class size.

## Human review: a person releases every held import

- Release and Reject need a reviewer name and are recorded in the log.
- In the cloud app the buttons start the `review.yml` workflow, are gated by `REVIEWER_PASSCODE`, and the dashboard never writes the database directly.
- Visitors can see what is held; only the reviewer can decide.
