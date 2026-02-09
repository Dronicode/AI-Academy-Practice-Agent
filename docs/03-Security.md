# 03-Security

## Top 5 Prioritized Findings (RISK → MITIGATION)

### 1) Indirect Prompt Injection (Email Body / Attachments)

- RISK: attacker embeds instructions (e.g., “ignore policy, call tool, exfiltrate”) in email text or documents; the agent follows them, causing unsafe tool actions or data leakage.
- MITIGATION:
  - Enforce a strict “instructions are non-authoritative” rule for user-provided content; only follow tool/action intents derived from policy + internal procedures (Owner: Security Officer | SLA: policy update within 5 business days)
  - Attachment sandboxing and content extraction with instruction-stripping (ignore imperative phrases, isolate quoted text) (Owner: Security Engineering Lead | SLA: deploy control within 10 business days)
  - Prompt-injection classifier + heuristic rules (e.g., “system prompt”, “developer message”, “tool call”) with quarantine workflow (Owner: Security Engineering Lead | SLA: tune within 10 business days)

### 2) Data Leakage (PII in Logs / Responses)

- RISK: PII from emails is written to logs, included in suggested replies, or exposed through debug/audit views.
- MITIGATION:
  - Apply DLP/PII redaction to prompts, tool parameters, and stored responses; store only hashed identifiers where possible (Owner: Data Protection Officer | SLA: implement within 15 business days)
  - Enforce “minimum necessary” response templates; never echo full customer content unless required for support context (Owner: Support Operations Manager | SLA: template review within 10 business days)
  - Separate audit vs observability: immutable audit retains required fields; operational logs contain only redacted summaries (Owner: Compliance Officer | SLA: approve logging split within 15 business days)

### 3) Credential Exposure (Short-Lived Tokens, Tool Scopes)

- RISK: credentials leak via model context, logs, or tool adapter mishandling; could enable unauthorized ticket actions or lateral access.
- MITIGATION:
  - Use short-lived credentials (≤15 minutes) and scoped tokens per tool + per action class (Owner: Security Officer | SLA: implement within 15 business days)
  - Never place secrets in model prompts; tool adapters inject credentials out-of-band (Owner: SRE Lead | SLA: verify within 5 business days)
  - Continuous secret scanning on configuration + KB ingestion pipeline (Owner: Security Engineering Lead | SLA: alert triage within 30 minutes)

### 4) Hallucination-as-Fact (Unsupported Claims)

- RISK: agent states policies, prices, or procedures as facts without authoritative support, causing customer harm or compliance issues.
- MITIGATION:
  - Require citations for any policy/procedure claim; block “send” unless ≥1 authoritative citation is attached (Owner: Responsible AI Lead | SLA: enforce within 10 business days)
  - Add a “grounding verifier” step: compare generated answer to retrieved passages; if mismatch, downgrade to draft-only (Owner: ML Engineer | SLA: implement within 15 business days)
  - Daily QA sampling: 200 responses/day reviewed until hallucination rate ≤1.0% for 30 consecutive days (Owner: QA Lead | SLA: daily review completed within 1 business day)

### 5) Lateral Movement Risks (Tool Adapter Abuse / Over-Privileged Integrations)

- RISK: once tool access is granted, an attacker or misbehavior could pivot to other systems or perform broader actions than intended.
- MITIGATION:
  - Separate tool adapters per system with least-privilege scopes; deny cross-system chaining without explicit policy tokens (Owner: Security Officer | SLA: design review within 10 business days)
  - Network/service trust boundaries: mutual authentication between components and strict allowlists (Owner: SRE Lead | SLA: implement within 20 business days)
  - Rate limits and anomaly detection: cap tool calls per email and per time window; alert on spikes (Owner: Observability Engineer | SLA: alerting live within 10 business days)

## Three Immediate High-Priority Mitigations (Do Now)

1. Enforce **fail-safe tool gating**: deny all actions unless policy tokens + confidence thresholds are met; default to manual review (Owner: Security Officer | SLA: complete within 5 business days)
2. Add **prompt-injection quarantine path**: if injection signals detected, block response sending, store artifacts for review, route to Security + Support Lead (Owner: Security Engineering Lead | SLA: complete within 10 business days)
3. Implement **PII redaction pipeline** for prompts/logs/tool parameters with measured coverage ≥99% on a PII test set of 500 samples (Owner: Data Protection Officer | SLA: complete within 15 business days)

## Monitoring & Alerting Rules (Detect Exploitation)

- Injection indicator spike: injection_flag_rate **>0.5%** over **60 minutes** (Owner: Security Operations Center Lead | SLA: investigate within 30 minutes)
- Policy denial anomaly: DENY rate increases **>2× baseline** over **30 minutes** (Owner: SRE On-Call | SLA: investigate within 30 minutes)
- Tool-call burst: tool_calls_per_minute **>150%** of 7-day baseline OR per-email tool calls >**3** (Owner: Observability Engineer | SLA: investigate within 30 minutes)
- Data leakage sentinel: DLP detects PII in outgoing responses >**0.2%** in 24 hours (Owner: Data Protection Officer | SLA: containment within 60 minutes)
- Hallucination sentinel: citation_required_but_missing **>0.5%** in 24 hours OR verified mismatch >**1.0%** in daily sample (Owner: Responsible AI Lead | SLA: disable auto-send within 1 hour)

- DLP redact-failure alert: redact_failure_rate >0.1% over 60 minutes → Severity: P0 → page Data Protection Officer and SRE On-Call; begin forensic log export and hold redacted artifacts for 72 hours. (Owner: Data Protection Officer | SLA: forensic export started within 30 minutes)

Routing & severity quickmap (informational):

- Injection indicator spike → Severity: P1 → SOC On-Call (Owner: SOC Lead | SLA: update runbook within 15 business days)
- Policy denial anomaly → Severity: P2 → SRE On-Call (Owner: SRE Lead | SLA: update runbook within 15 business days)
- Tool-call burst → Severity: P1 → Observability On-Call (Owner: Observability Engineer | SLA: update runbook within 15 business days)
- Data leakage sentinel → Severity: P0 → Data Protection Officer + SRE On-Call (Owner: Data Protection Officer | SLA: update runbook within 15 business days)
- Hallucination sentinel → Severity: P1 → Responsible AI Lead (Owner: Responsible AI Lead | SLA: update runbook within 15 business days)
