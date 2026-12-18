# Voice Agent QA & Coaching Pipeline

An n8n pipeline that evaluates contact-centre calls automatically — classification, coaching, and compliance — with confidence gating and auto-fail logic instead of blind LLM trust.

## Problem
Manual QA on contact-centre calls doesn't scale: a human reviewer can sample maybe 1–2% of calls, so most agent behavior — including compliance breaches like PII exposure — goes unreviewed until a customer complains or an audit catches it after the fact.

## Bet
If call transcripts are run through a gated LLM evaluation pipeline instead of a single unguarded classification pass, the system will produce a **usable, trustworthy signal on 100% of calls** — flagging real compliance risk and coaching needs — without drowning the team in false positives from low-confidence guesses.

## Success Criteria
- Every call gets classified, scored across 6 coaching dimensions, and compliance-checked — with human review for rejected or uncertain results.
- Low-confidence classifications (< 0.7) are routed to a rejection queue instead of silently passed through as ground truth.
- Any call with model-detected PII exposure or a HIGH-severity compliance flag is auto-failed and Slack-alerted immediately — no dependency on a human noticing.

## Evaluation
- **Confidence Gate:** classifier output below 0.7 confidence, or tagged `UNTAGGED`, is rejected and routed for manual review rather than scored — this is the threshold that kills a bad classification before it becomes a bad decision.
- **Auto-fail rule:** `auto_fail = true` only if `pii_exposed = true` OR a HIGH-severity flag exists — a hard rule, not a model's discretion, because compliance can't be probabilistic.
- **Structured output enforcement:** prompts request JSON, and Validate Decision checks the types and ranges used for auto-fail routing. This does not guarantee that the model detected every issue.
- Threshold that kills the bet: if confidence-gate rejections exceed ~15–20% of volume in practice, the classifier prompt itself needs rework rather than just tightening the gate.

## Architecture
Authenticated webhook → Validate Input → Normalize Input → Call Classifier
→ Confidence Gate → QA Evaluator → Compliance Checker → Validate Decision
→ Normalize Output → Outcome Router → Slack (when needed) → Google Sheets → Response
Low-confidence results → Rejection Handler → Response

## Status
Built and tested against sample transcripts in n8n. Not deployed against live call-centre traffic — this is a working design I can walk through end to end, not a production system with real call volume behind it yet.


## Import and configure
Import workflow.json into n8n. Keep it inactive until configured and tested.
- Assign Gemini credentials to all three model nodes.
- Configure Header Auth credentials on the webhook, and send that header from your caller. This is a deliberate deployment requirement; unauthenticated callers will no longer be accepted.
- Replace Slack webhook placeholders and the Google Sheet ID. Configure Sheets credentials and matching column headings.
- QA and compliance run sequentially so normalization only executes after both results exist.
- Validate Decision computes auto-fail from validated PII/severity fields. Model detection itself remains probabilistic and requires human oversight.
- Set an ingress request-size limit, rate limit and n8n error workflow before deployment. Configure execution-data retention and redact sensitive evidence before sending real customer data to Gemini, Slack or Sheets.

Test the manual trigger with synthetic data, then the authenticated webhook with pass, coaching, high-severity, PII, and low-confidence cases. Confirm one response, one log entry, and the correct alert. Invalid model outputs fail for manual investigation; configure an error workflow to notify an operator. External service failures may prevent a successful webhook response; implement caller retries with deduplication before production use.

## License
No open-source license has been selected; contact the owner for reuse permission.

Run `node test-workflow.cjs` for decision-rule and graph-reference checks. These do not replace importing and testing in n8n.
