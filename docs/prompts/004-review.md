A) Compliance Scorecard

- Item: Overview — Status: Pass
  - Evidence: `AI Academy Practice Agent/docs/01-Overview.md` contains problem statement, measurable targets (MTTR 30%, auto-resolve 20%, accuracy ≥92%), ReAct/Tool Use/RAG roles, governance-to-architecture mapping, golden dataset size (2,000), canary thresholds, and key metrics.
  - Fix Needed: None (minor refinements recommended in B).

- Item: Governance (eight sections) — Status: Pass
  - Evidence: `AI Academy Practice Agent/docs/02-Governance.md` includes the eight required sections, Decision Matrix, Confidence Scoring Logic, prohibited actions, policy-engine template + example, and Fail-Safe rationale.
  - Fix Needed: None (clarify threshold-to-action mapping; see B).

- Item: Security (top-5 findings + mitigations + monitoring) — Status: Pass
  - Evidence: `AI Academy Practice Agent/docs/03-Security.md` lists Indirect Prompt Injection, Data Leakage, Credential Exposure, Hallucination-as-Fact, Lateral Movement, three immediate mitigations, and monitoring rules.
  - Fix Needed: None (add explicit alert remediation SLAs for DLP failures; see B).

- Item: Architecture (ASCII diagram + data flow + HITL SLAs) — Status: Pass
  - Evidence: `AI Academy Practice Agent/docs/04-Architecture.md` contains ASCII diagram, 4-step data flow (3–5 sentences), and HITL insertion points with SLAs.
  - Fix Needed: Minor labeling clarity for policy decision flows (see B).

- Item: Runbook (kill switch, manual-review, triage checklist, post-incident validation) — Status: Pass
  - Evidence: `AI Academy Practice Agent/docs/05-Runbook.md` contains kill switch steps, manual-review mode steps, 60-minute triage checklist, and post-incident validation including drift and hallucination checks.
  - Fix Needed: Add explicit sampling method and retention for post-incident artifacts (see B).

B) Recommended Refinements (Prioritized)

- P0 — File: `AI Academy Practice Agent/docs/02-Governance.md` — Section: "Behavior & Decision Model" — Issue: Threshold-to-action mapping is implied but not consolidated as a single actionable table mapping composite confidence ranges to action classes (LOW_RISK, MEDIUM_RISK, HIGH_IMPACT). Recommended change: Add a concise table mapping numeric `C` ranges to permitted actions (e.g., C≥0.95 → LOW_RISK auto-action allowed; 0.90≤C<0.95 → draft-only; C<0.90 → human review). Owner + SLA: Security Officer (define policy table) + ML Engineer (calibrate thresholds) | SLA: publish mapping within 5 business days.

- P0 — File: `AI Academy Practice Agent/docs/03-Security.md` — Section: "Three Immediate High-Priority Mitigations (Do Now)" — Issue: DLP mitigation cites coverage targets but lacks explicit alert remediation SLAs for failed redaction events. Recommended change: Add a monitoring rule entry: "DLP redact-failure rate >0.1% in 1 hour → page Data Protection Officer and SRE; begin forensic log export within 30 minutes." Owner + SLA: Data Protection Officer | SLA: forensic export started within 30 minutes.

- P0 — File: `AI Academy Practice Agent/docs/05-Runbook.md` — Section: "Immediate Triage Checklist (First 60 Minutes)" — Issue: Sampling instruction (sample last 50 auto-suggested responses) omits sampling method and artifact retention. Recommended change: Specify stratified random sample method and retain sampled artifacts (redacted) for 90 days for QA and audit. Owner + SLA: QA Lead | SLA: sample produced and retained within 60 minutes.

- P1 — File: `AI Academy Practice Agent/docs/04-Architecture.md` — Section: "ASCII Architecture Diagram" — Issue: Policy Engine arrow labels between LLM and Policy Engine are not explicit about inputs/outputs (e.g., proposed_action, provenance, policy_decision). Recommended change: Add brief arrow labels: "proposed_action + provenance → Policy Engine" and "policy_decision → LLM/Tool Adapters". Owner + SLA: Architecture Lead | SLA: update diagram within 5 business days.

- P1 — File: `AI Academy Practice Agent/docs/01-Overview.md` — Section: "Success Criteria and Testing Approach" — Issue: Golden dataset is sized at 2,000 but lacks required class distribution or minimum per-intent counts for robust evaluation. Recommended change: Add minimal distribution requirement (e.g., min 50 examples per non-rare intent; top-10 intents stratified) and note labeling quality standard. Owner + SLA: Data Steward | SLA: publish distribution spec within 10 business days.

- P1 — File: `AI Academy Practice Agent/docs/02-Governance.md` — Section: "Explainability & Audit Model" — Issue: Retention periods are specified, but the audit event schema field list lacks a canonical field example for policy_token provenance. Recommended change: Insert one-line canonical JSON schema snippet example for `policy_token_id`, `human_approval_id`, and `citation_ids` (informational only). Owner + SLA: Compliance Officer | SLA: add example within 10 business days.

- P2 — File: `AI Academy Practice Agent/docs/03-Security.md` — Section: "Monitoring & Alerting Rules" — Issue: Alert thresholds exist but lack suggested alert severity labels and on-call routing for each. Recommended change: Add a one-line severity and primary on-call role for each rule (e.g., Injection indicator spike → Severity: P1 → SOC On-Call). Owner + SLA: Security Operations Center Lead | SLA: update within 15 business days.

- P2 — File: `AI Academy Practice Agent/docs/04-Architecture.md` — Section: "Human-in-the-Loop (HITL) Insertion Points and SLAs" — Issue: Post-change canary sampling percent (5%) is stated but lacks explicit QA acceptance criteria for re-enabling full automation. Recommended change: Add acceptance criteria (e.g., misrouting ≤1.5%, citation coverage ≥90%, tool error rate ≤1%). Owner + SLA: QA Lead | SLA: define within 10 business days.

C) Proposed Edit Set (Approval-Ready)

- File: `AI Academy Practice Agent/docs/02-Governance.md`
  - Insert after heading: "## 2) Behavior & Decision Model"
  - Replace: (inserted block)
  - With:
    "Add compact mapping table: \n\n| Action Class | Composite Confidence `C` | Required Artifacts | Outcome |\n|---|---:|---|---|\n| LOW_RISK (auto-action) | C ≥ 0.95 | ≥2 authoritative citations, policy_token_id present | Auto-action allowed |\n| MEDIUM_RISK (draft-only) | 0.90 ≤ C < 0.95 | ≥1 citation or human_approval_id recommended | Draft-only; sample 5% for QA |\n| HIGH_IMPACT | C < 0.90 | human_approval_id required + policy_token_id | DENY auto-action; escalate to Human Approver |\n\nOwner: Security Officer + ML Engineer | SLA: publish mapping and calibrate thresholds within 5 business days."

- File: `AI Academy Practice Agent/docs/03-Security.md`
  - Insert after heading: "## Monitoring & Alerting Rules (Detect Exploitation)"
  - Replace: (inserted rule)
  - With:
    "- DLP redact-failure alert: redact_failure_rate >0.1% over 60 minutes → Severity: P0 → page Data Protection Officer and SRE On-Call; begin forensic log export and hold redacted artifacts for 72 hours. Owner: Data Protection Officer | SLA: forensic export started within 30 minutes."

- File: `AI Academy Practice Agent/docs/05-Runbook.md`
  - Insert after the bullet: "Customer risk review: sample the last 50 auto-suggested responses..."
  - With:
    "Sampling method: use stratified random sampling across intent and urgency buckets (min 5 samples/intent) and store redacted artifacts in QA bucket for 90 days for post-incident analysis. Owner: QA Lead | SLA: sample prepared and stored within 60 minutes."

- File: `AI Academy Practice Agent/docs/04-Architecture.md`
  - Replace: ASCII diagram segment between LLM and Policy Engine
  - With: same ASCII but add inline labels: "LLM (ReAct) --(proposed_action + provenance)--> Policy Engine" and "Policy Engine --(policy_decision)--> LLM / Tool Adapters". Keep diagram formatting minimal and unchanged except labels. Owner: Architecture Lead | SLA: apply within 5 business days.

- File: `AI Academy Practice Agent/docs/01-Overview.md`
  - Insert into "## Success Criteria and Testing Approach" under "Evaluation Datasets" a single sentence:
  - With: "Golden dataset distribution requirement: ensure minimum 50 labeled examples per non-rare intent and stratify by product line and seasonality; top-10 intents must each have ≥200 examples. Owner: Data Steward | SLA: publish distribution spec within 10 business days."

- File: `AI Academy Practice Agent/docs/02-Governance.md`
  - Insert into "## 5) Explainability & Audit Model" after "What to Log (Minimum Necessary)" a small example block:
  - With: "Example minimal provenance fields (informational): {\n \"policy_token_id\": \"<token-id>\",\n \"human_approval_id\": \"<approval-id>\",\n \"citation_ids\": [\"kb-123\", \"kb-456\"]\n}\nOwner: Compliance Officer | SLA: publish example within 10 business days."

- File: `AI Academy Practice Agent/docs/03-Security.md`
  - Insert under "Monitoring & Alerting Rules" severity + routing one-liners for each rule (no thresholds changed). Example: "Injection indicator spike → Severity: P1 → SOC On-Call (Owner: SOC Lead | SLA: update runbook within 15 business days)."

- File: `AI Academy Practice Agent/docs/04-Architecture.md`
  - Insert into "Human-in-the-Loop (HITL) Insertion Points and SLAs" an acceptance-criteria sentence for canary:
  - With: "Canary acceptance criteria for each promotion: misrouting ≤1.5% (rolling 1,000), citation coverage ≥90% (sample), tool error rate ≤1% (15-minute window). Owner: QA Lead | SLA: define within 10 business days."

D) Approval Ask

Reply "APPROVE" to proceed with applying the above edits to the five deliverable files.
