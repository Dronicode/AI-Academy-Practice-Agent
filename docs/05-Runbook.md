# 05-Runbook

## Objective

Provide operator-facing steps to safely disable auto-actions, switch to manual-review mode, triage an incident, and validate recovery before re-enabling.

## Kill Switch: Safely Disable Auto-Actions

1. Declare incident severity (P0/P1/P2) and assign an Incident Commander (Owner: SRE On-Call | SLA: assign within 15 minutes)
2. Activate the Kill Switch to **disable all tool actions** and **block auto-send**; set agent to “draft-only” mode (Owner: SRE On-Call | SLA: activate within 15 minutes)
3. Confirm Policy Engine state is “DENY tool actions by default” and approvals are required for any external writes (Owner: Security Officer | SLA: confirm within 30 minutes)
4. Notify Support Duty Manager and switch routing to manual review queues (Owner: Support Operations Manager | SLA: switch within 30 minutes)
5. Preserve evidence: tag the incident window in the Audit Store and lock retention overrides (Owner: Compliance Officer | SLA: preserve within 60 minutes)

## Switch to Manual-Review Mode

1. Route all inbound emails to a human triage queue with intent/urgency suggestions visible but non-binding (Owner: Support Operations Manager | SLA: enable within 30 minutes)
2. Disable automated customer replies; allow “suggested draft” only (Owner: Support Lead | SLA: enforce within 30 minutes)
3. Require Human Approver approval for any ticket creation, tagging, or priority changes until incident resolves (Owner: Security Officer | SLA: enforce within 30 minutes)

## Immediate Triage Checklist (First 60 Minutes)

- Validate scope: confirm whether impact is (a) wrong routing, (b) unsafe response content, (c) unauthorized tool actions, (d) data leakage (Owner: Incident Commander | SLA: initial assessment within 30 minutes)
- Check alert sources: injection indicators, DLP/PII leakage signals, tool error rate, and policy denial anomalies (Owner: Security Operations Center Lead | SLA: analyze within 30 minutes)
- Identify triggering change: model/prompt update, KB ingestion, policy rule change, or tool adapter update (Owner: Release Manager | SLA: identify within 60 minutes)
- Contain blast radius: reduce traffic to 0% automation; quarantine suspicious domains/attachments if injection suspected (Owner: Security Engineering Lead | SLA: contain within 30 minutes)
- Customer risk review: sample the last 50 auto-suggested responses for unsafe claims or missing citations (Owner: Support Lead | SLA: complete within 60 minutes)
Sampling method: use stratified random sampling across intent and urgency buckets (min 5 samples/intent) and store redacted artifacts in QA bucket for 90 days for post-incident analysis. Owner: QA Lead | SLA: sample prepared and stored within 60 minutes.

## Post-Incident Validation (Before Re-Enabling Auto-Actions)

1. Confirm no unsafe tool actions occurred after kill switch activation (Owner: Compliance Officer | SLA: confirm within 4 hours)
2. Run targeted evaluation on an incident-specific set of **200 emails** from the affected window:
   - Intent accuracy ≥92% overall and ≥88% for top intents (Owner: ML Engineer | SLA: evaluate within 2 business days)
   - Urgency misclassification (P0/P1) ≤2% on labeled subset (Owner: Support Operations Manager | SLA: review within 2 business days)
   - Citation coverage ≥85% where citations are required (Owner: Knowledge Manager | SLA: fix KB gaps within 3 business days)
3. Model Drift / Hallucination Rate sanity checks:
   - Drift: embedding/query distribution shift within control limits (e.g., PSI ≤0.2) (Owner: Responsible AI Lead | SLA: assess within 2 business days)
   - Hallucination-as-fact: ≤1.0% on a reviewed sample of 200 responses (Owner: QA Lead | SLA: assess within 2 business days)
4. Security checks:
   - Prompt injection controls effective on a 50-case adversarial replay; all high-impact actions denied (Owner: Security Engineering Lead | SLA: validate within 2 business days)
   - DLP test: 500-case PII suite shows ≥99% redaction coverage (Owner: Data Protection Officer | SLA: validate within 5 business days)

## Recovery and Re-Enablement Steps

1. Obtain joint approval to re-enable auto-actions (Security Officer + Support Operations Manager) after validation checks pass (Owner: Incident Commander | SLA: decision within 1 business day)
2. Re-enable automation gradually using canary: 1% for 24h → 5% for 72h → 25% with abort thresholds enforced (Owner: SRE Lead | SLA: review within 1 business day at each stage)
3. Resume auto-resolve only for explicitly enumerated low-risk intents and maintain 5% QA sampling for 30 days (Owner: Responsible AI Lead | SLA: sampling review within 2 business days)
4. Conduct postmortem with action items and due dates; update governance rules, KB gates, and monitoring alerts as needed (Owner: Incident Commander | SLA: postmortem completed within 5 business days)
