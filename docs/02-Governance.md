# 02-Governance

## Governance Summary

This governance document defines the operational guardrails and decision framework for the Email Triage Assistant with a focus on three core areas: trust boundaries, failure protocol, and human-in-the-loop (HITL) controls. Trust boundaries establish where machine decisions may operate autonomously and where authoritative human or system sources are required. Authoritative sources (approved KB articles, ticketing system state, account metadata) are treated as the basis for customer-facing assertions and for policy tokens that permit tool actions. Advisory sources (email body text, external links, attachments) are explicitly non-authoritative and are subject to sanitization, instruction-stripping, and quarantine workflows. Data zones (Restricted, Controlled, Public) map access levels and retention for raw emails, redacted artifacts, and KB content so that read/write privileges, retention periods, and provenance requirements are clear and auditable.

The failure protocol prioritizes safe degradation and rapid containment. Detection rules trigger graduated responses: transient inference or retrieval errors trigger retries and fallbacks; elevated tool adapter error rates, retrieval miss rates, or prompt-injection indicators trip circuit-breakers that disable auto-actions and shift the agent into draft-only or classify-only modes. A documented kill-switch allows SRE or authorized operators to immediately halt automated writes and force manual review. Post-incident validation mandates targeted sampling, drift and hallucination checks, and security replay tests before any gradual re-enable through canary stages. SLAs for detection, containment, forensic export, and joint re-enable decisions are specified to ensure timely human intervention and clear ownership.

HITL points are embedded at confidence thresholds and at policy gates. Composite confidence scoring determines when actions may be automated, when drafts should be presented for human edit, and when escalation is required. The Policy Engine enforces RBAC and rule-based checks: auto-actions require policy tokens and provenance; medium-risk cases are presented as suggested drafts with mandatory QA sampling; high-impact or ambiguous cases require explicit human_approval_id before any external write. Human Approver UI and operational roles (Support Lead, Security Officer, QA Lead, SRE) have defined SLAs for decision windows to ensure responsiveness for P0–P3 priorities. Logging, immutable audit events, and documented retention enable reconstruction of decisions and tie each automated or human action to provenance artifacts.

Together these elements produce a conservative, auditable posture: prefer fail-safe behavior, require evidence and tokens for automated writes, and keep humans tightly coupled to escalation and high-impact actions. This ensures operational resilience, reduces likelihood of unsafe automation, and provides a clear path for remediation and policy evolution.

### Top Prohibited Actions (summary)

- Refunds or credits issued to customers (auto-approval or automated execution).
- Account deletion or plan changes (including upgrades/downgrades) that materially alter customer entitlements.
- Password resets, MFA changes, or any direct authentication credential modification.

## 1) Agent Role Model

### Roles, Responsibilities, Authority Boundaries

- Product Owner, Support (e.g., “Alex Rivera”)
  - Owns product outcomes and rollout targets; approves scope of supported intents (Owner: VP Support | SLA: approve scope changes within 10 business days)
  - Boundary: cannot approve security exceptions.
- Support Operations Manager (e.g., “Priya Nair”)
  - Owns triage taxonomy, routing rules, and auto-action enablement (Owner: Head of Support Ops | SLA: approve policy changes within 5 business days)
  - Boundary: cannot grant tool credentials or change audit retention.
- Knowledge Manager (e.g., “Jordan Lee”)
  - Owns KB quality, review cadence, and authoritative-source designation (Owner: Support Ops Manager | SLA: KB ingestion approval within 5 business days)
  - Boundary: cannot approve auto-actions.
- Security Officer (e.g., “Morgan Chen”)
  - Owns tool scopes, credential model, threat controls, and prohibited-action policy (Owner: CISO | SLA: security review within 10 business days)
  - Boundary: cannot change support SLAs.
- Compliance Officer (e.g., “Sam Patel”)
  - Owns audit requirements, retention periods, and evidence readiness (Owner: General Counsel/Compliance | SLA: compliance review within 15 business days)
  - Boundary: cannot approve new tools without Security signoff.
- ML Engineer (e.g., “Taylor Kim”)
  - Owns model/prompt evaluation, drift monitoring, and performance improvements (Owner: ML Manager | SLA: regression fix within 10 business days)
  - Boundary: cannot change tool permissions.
- SRE On-Call / SRE Lead (e.g., “On-Call Rotation”)
  - Owns uptime, circuit-breakers, and kill switch execution (Owner: Head of SRE | SLA: incident response within 15 minutes)
  - Boundary: cannot change business policy without approval.
- Human Approver (Support Lead)
  - Approves conditional actions and escalations (Owner: Support Ops Manager | SLA: approval decision within 15 minutes for P0/P1; within 4 hours for P2/P3)

## 2) Behavior & Decision Model
### Confidence-to-Action Mapping

Add compact mapping table to make thresholds actionable:

| Action Class | Composite Confidence `C` | Required Artifacts | Outcome |
|---|---:|---|---|
| LOW_RISK (auto-action) | C ≥ 0.95 | ≥2 authoritative citations, policy_token_id present | Auto-action allowed |
| MEDIUM_RISK (draft-only) | 0.90 ≤ C < 0.95 | ≥1 citation or human_approval_id recommended | Draft-only; sample 5% for QA |
| HIGH_IMPACT | C < 0.90 | human_approval_id required + policy_token_id | DENY auto-action; escalate to Human Approver |

Owner: Security Officer + ML Engineer | SLA: publish mapping and calibrate thresholds within 5 business days.

### Decision Matrix (Confidence-Gated)

| Step                    |                       Output |             Required Confidence | Action              | Human-in-the-Loop                      | Owner                | SLA                                           |
| ----------------------- | ---------------------------: | ------------------------------: | ------------------- | -------------------------------------- | -------------------- | --------------------------------------------- |
| Intent classification   |                 intent label |                           ≥0.85 | Accept intent       | If <0.85, queue for review             | Support Ops Manager  | Review queue processed within 4 hours         |
| Urgency classification  |                        P0–P3 |                           ≥0.80 | Accept urgency      | If P0/P1 and <0.80, escalate           | Support Duty Manager | Escalate within 15 minutes                    |
| Response drafting       |              suggested reply |     ≥0.90 AND citations present | Suggest response    | If <0.90, draft-only for agent assist  | Support Lead         | Approve/edit within 4 hours                   |
| Auto-resolve (low-risk) |    send reply + close ticket | ≥0.95 AND policy tokens present | Auto-action allowed | Always sampled 5% for QA               | Responsible AI Lead  | QA review within 2 business days              |
| Tool action (low-risk)  | create ticket, tag, add note |         ≥0.95 AND policy passes | Auto-action allowed | If any anomaly flags, require approval | Security Officer     | Policy exception review within 1 business day |

### Explicit Prohibited Actions (Hard Blocks)

- Refunds, credits, plan changes, account deletion, password resets, MFA changes, data export requests, legal/contract responses (Owner: Security Officer | SLA: block rule update within 1 business day of discovering a gap)
- Executing any instruction that originates solely from the email body/attachment without authoritative confirmation (Owner: Security Officer | SLA: detection rule update within 5 business days)

### Confidence Scoring Logic (How the Score Is Derived)

The agent computes a composite confidence score $C\in[0,1]$ used for gating actions:

$$
C = 0.45\,C_{intent} + 0.20\,C_{urgency} + 0.25\,C_{retrieval} + 0.10\,C_{consistency}
$$

- $C_{intent}$: model probability margin between top-1 and top-2 intent labels (derived from logprobs or calibrated classifier). (Owner: ML Engineer | SLA: recalibrate within 10 business days after drift alert)
- $C_{urgency}$: calibrated probability for urgency class, boosted when explicit severity indicators exist (e.g., “outage”, “cannot access”). (Owner: ML Engineer | SLA: update keyword/feature rules within 10 business days)
- $C_{retrieval}$: retrieval quality score combining (a) top document similarity, (b) coverage (≥2 corroborating sources), (c) freshness (≤180 days since review). (Owner: Knowledge Manager | SLA: fix stale docs within 5 business days)
- $C_{consistency}$: ensemble/self-consistency check across 3 independent drafts; penalize contradictions or missing citations. (Owner: Responsible AI Lead | SLA: adjust consistency policy within 10 business days)

Action is permitted only if:

- $C$ meets the threshold for that action, AND
- Policy Engine returns **ALLOW**, AND
- No prompt-injection or data-exfiltration heuristics trigger.

## 3) Failure & Degradation Model

### Detection Rules

- Tool adapter error rate **>2%** over **15 minutes** → trip tool circuit-breaker (Owner: SRE On-Call | SLA: disable auto-actions within 15 minutes)
- Retrieval miss rate (no relevant KB found) **>15%** over **1,000 emails** → switch responses to “draft-only” mode (Owner: Knowledge Manager | SLA: triage KB gaps within 3 business days)
- Prompt-injection indicator rate **>0.5%** over **1 hour** OR any confirmed injection incident → quarantine suspicious emails/attachments (Owner: Security Engineering Lead | SLA: containment within 30 minutes)

### Retry Policy

- LLM inference: up to **2 retries** with exponential backoff (1s, 3s); then degrade to classification-only (Owner: SRE Lead | SLA: tune retry within 5 business days)
- Retrieval: up to **1 retry** with broader query expansion; if still low score, require human review (Owner: Knowledge Manager | SLA: investigate within 3 business days)

### Circuit-Breaker Behavior

- When tripped: auto-actions disabled; agent outputs classification + citations only; tool calls blocked (Owner: SRE On-Call | SLA: activate within 15 minutes)

### Degraded Modes (Ordered)

1. Full mode: classify + retrieve + suggest + conditional tool use
2. Draft-only: classify + retrieve + draft response; no tool actions
3. Classify-only: classify + route; no response generation
4. Safe-hold: queue for human review only (Owner: Support Duty Manager | SLA: queue drained within 4 hours)

## 4) Trust Boundaries & Data Zones

### Authoritative vs Advisory Sources

- Authoritative:
  - Approved KB articles (reviewed ≤180 days)
  - Internal incident status page (read-only)
  - Ticketing system state (read/write via policy)
  - Customer account metadata (read-only; minimum necessary)
  - (Owner: Knowledge Manager | SLA: maintain authoritative-source register within 10 business days)
- Advisory:
  - Email body content and attachments
  - External web links embedded in emails
  - (Owner: Security Officer | SLA: update advisory-source handling rules within 5 business days)

### Data Zones (Handling)

- Restricted: raw email content, attachments, PII (Owner: Compliance Officer | SLA: access review within 10 business days)
- Controlled: KB content, internal procedures (Owner: Knowledge Manager | SLA: review cadence enforcement within 30 days)
- Public: product marketing material (not used for triage decisions) (Owner: Product Owner | SLA: content classification review within 30 days)

### Data Quality Gates for RAG Ingestion (Reject Criteria)

Reject any KB article if it fails any gate:

- Missing owner or review date; review date older than **180 days** (Owner: Knowledge Manager | SLA: fix within 5 business days)
- Contains unapproved PII/credentials/secrets patterns (Owner: Security Engineering Lead | SLA: remove within 1 business day)
- No explicit procedure/answer section OR <**300 characters** of substantive guidance (Owner: Knowledge Manager | SLA: rewrite within 10 business days)
- Conflicts with a higher-priority policy doc (detected via citation hierarchy) (Owner: Compliance Officer | SLA: resolve conflict within 10 business days)
- Fails formatting requirements for retrieval (no title, no headings, no stable identifiers) (Owner: Content Operations Lead | SLA: remediate within 10 business days)

## 5) Explainability & Audit Model

### What to Log (Minimum Necessary)

- Email metadata: message ID, timestamp, sender domain hash, attachment types (not full content) (Owner: Compliance Officer | SLA: approve log fields within 15 business days)
- Classification outputs: intent, urgency, confidence components, policy decision (ALLOW/DENY) (Owner: Responsible AI Lead | SLA: audit review within 10 business days)
- Retrieval provenance: KB doc IDs, versions, similarity scores, review freshness (Owner: Knowledge Manager | SLA: maintain doc versioning within 5 business days)
- Tool call ledger: tool name, parameters (redacted), result, latency, actor identity, RBAC role (Owner: Security Officer | SLA: verify redaction rules within 5 business days)

Example minimal provenance fields (informational):
```
{
  "policy_token_id": "<token-id>",
  "human_approval_id": "<approval-id>",
  "citation_ids": ["kb-123", "kb-456"]
}
```
Owner: Compliance Officer | SLA: publish example within 10 business days.

### Retention Periods

- Immutable audit events: **7 years** (Owner: Compliance Officer | SLA: retention policy review annually within 15 business days)
- Redacted prompts/responses (for QA): **90 days** (Owner: Responsible AI Lead | SLA: ensure deletion within 5 business days of expiry)
- Raw email bodies/attachments in processing store: **30 days** (Owner: Data Protection Officer | SLA: deletion job verification within 2 business days)

### Immutability Expectations

- Audit store uses write-once semantics and hash chaining (daily) for tamper evidence (Owner: SRE Lead | SLA: integrity verification within 1 business day of anomaly)

## 6) Change & Evolution Model

### Change Categories

- Tier 0 (Emergency): kill switch rules, prohibited-action lists (Owner: Security Officer | SLA: same-day change within 4 hours)
- Tier 1 (High): tool scopes, credential model, audit logging fields (Owner: Security Officer + Compliance Officer | SLA: approve within 10 business days)
- Tier 2 (Medium): model version, prompt templates, retrieval weights (Owner: ML Engineer | SLA: evaluate within 10 business days)
- Tier 3 (Low): KB article updates within approved templates (Owner: Knowledge Manager | SLA: publish within 5 business days)

### Testing Gates

- Offline eval on golden + safety sets; must meet thresholds in Overview (Owner: ML Engineer | SLA: run within 5 business days before rollout)
- Shadow mode for **7 days** with no tool actions (Owner: SRE Lead | SLA: run and report within 2 business days after shadow ends)

### Canary Promotion Criteria

- Maintain misrouting **≤3%**, citation coverage **≥85%**, unsafe action attempts **0** (Owner: SRE Lead | SLA: promotion decision within 1 business day)

### Rollback Triggers

- Any confirmed policy breach OR hallucination-as-fact **>1.0%** on daily sample (Owner: Responsible AI Lead | SLA: rollback within 1 hour)

## 7) Operational Ownership Model

### Kill Switch Authority

- Can activate: SRE On-Call, Support Operations Manager (Owner: Head of SRE | SLA: activation within 15 minutes)
- Can re-enable: Security Officer + Support Operations Manager joint approval (Owner: CISO | SLA: re-enable decision within 1 business day after post-incident checks pass)

### Contact / Escalation Policy

- P0: page SRE On-Call + Security Engineering Lead + Support Duty Manager (Owner: Incident Commander | SLA: assemble within 15 minutes)
- P1: notify within 1 hour; review within same business day (Owner: Incident Commander | SLA: initial update within 60 minutes)

## 8) KAF Mapping Table

| Governance Section            | Agentic Ingestion | Knowledge Integration | Agentic Core | Agent Builder | Responsible AI & Governance |
| ----------------------------- | ----------------- | --------------------- | ------------ | ------------- | --------------------------- |
| Agent Role Model              | ✓                 |                       | ✓            | ✓             | ✓                           |
| Behavior & Decision Model     | ✓                 | ✓                     | ✓            | ✓             | ✓                           |
| Failure & Degradation Model   | ✓                 | ✓                     | ✓            | ✓             | ✓                           |
| Trust Boundaries & Data Zones | ✓                 | ✓                     |              | ✓             | ✓                           |
| Explainability & Audit Model  | ✓                 | ✓                     | ✓            | ✓             | ✓                           |
| Change & Evolution Model      |                   | ✓                     | ✓            | ✓             | ✓                           |
| Operational Ownership Model   | ✓                 |                       | ✓            |               | ✓                           |
| KAF Mapping Table             | ✓                 | ✓                     | ✓            | ✓             | ✓                           |

## Policy Engine Rule Template (Vendor-Agnostic)

### Template

- IF: proposed_action matches a defined action class (LOW_RISK, MEDIUM_RISK, HIGH_IMPACT)
- AND IF: required provenance artifacts are present (e.g., KB citation IDs, approved policy token, human approval record)
- AND IF: confidence score $C$ meets threshold for that action class
- THEN: ALLOW; else DENY and route to Human Approver
- (Owner: Security Officer | SLA: rule template review within 10 business days)

### Example Rule (Prevents High-Impact Automated Actions)

- IF: `action_class = HIGH_IMPACT`
- AND: NOT (human_approval_id present AND policy_token present AND authoritative_citation_count ≥2)
- THEN: **DENY** and require Human Approver review
- (Owner: Security Officer | SLA: implement/update within 2 business days)

## Fail-Open vs Fail-Safe

- Choice: **Fail-Safe** for all tool actions and for any response that lacks citations when citations are required.
- Rationale: a denied action or escalated email is operationally recoverable; a policy-violating action or unsafe response is higher impact and harder to remediate.
- (Owner: Responsible AI Lead | SLA: review risk posture semi-annually within 15 business days)
