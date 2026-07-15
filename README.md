# Voice Agent QA & Coaching Pipeline

An n8n pipeline that evaluates contact-centre calls automatically — classification, coaching, and compliance — with confidence gating and auto-fail logic instead of blind LLM trust.

## Problem
Manual QA on contact-centre calls doesn't scale: a human reviewer can sample maybe 1–2% of calls, so most agent behavior — including compliance breaches like PII exposure — goes unreviewed until a customer complains or an audit catches it after the fact.

## Bet
If call transcripts are run through a gated LLM evaluation pipeline instead of a single unguarded classification pass, the system will produce a **usable, trustworthy signal on 100% of calls** — flagging real compliance risk and coaching needs — without drowning the team in false positives from low-confidence guesses.

## Success Criteria
- Every call gets classified, scored across 6 coaching dimensions, and compliance-checked — with zero manual triage.
- Low-confidence classifications (< 0.7) are routed to a rejection queue instead of silently passed through as ground truth.
- Any call with PII exposure or a HIGH-severity compliance flag is auto-failed and Slack-alerted immediately — no dependency on a human noticing.

## Evaluation
- **Confidence Gate:** classifier output below 0.7 confidence, or tagged `UNTAGGED`, is rejected and routed for manual review rather than scored — this is the threshold that kills a bad classification before it becomes a bad decision.
- **Auto-fail rule:** `auto_fail = true` only if `pii_exposed = true` OR a HIGH-severity flag exists — a hard rule, not a model's discretion, because compliance can't be probabilistic.
- **Structured output enforcement:** every prompt forces strict JSON typing (floats as floats, booleans as booleans) because silent type-coercion bugs are a common way "working" pipelines quietly break downstream automations.
- Threshold that kills the bet: if confidence-gate rejections exceed ~15–20% of volume in practice, the classifier prompt itself needs rework rather than just tightening the gate.

## Architecture
Webhook (call transcript)
→ Normalize Input
→ Call Classifier (Gemini 2.5 Flash)
→ Confidence Gate ──(low confidence)──→ Rejection Handler
│ (passes gate)
├─→ QA Evaluator (6-dimension coaching score)
└─→ Compliance Checker (auto-fail logic)
→ Normalize Output → Outcome Router
├─→ Slack Alert: Auto-Fail
├─→ Slack Alert: Coaching Needed
└─→ Log to Google Sheets

## Status
Built and tested against sample transcripts in n8n. Not deployed against live call-centre traffic — this is a working design I can walk through end to end, not a production system with real call volume behind it yet.
