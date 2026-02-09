# 01-Overview

## Problem Statement

Support teams receive high volume, high variance inbound emails (questions, incidents, billing issues, access problems). Manual triage is slow and inconsistent, delaying first response and correct routing.

## Expected Business Value (Measurable Targets)

- MTTR reduction: **30% within 90 days** (Owner: Support Operations Manager | SLA: quarterly target review within 5 business days of quarter end)
- Auto-resolve rate (low-risk intents only): **20% within 180 days** (Owner: Product Owner, Support | SLA: monthly progress review within 3 business days)
- Intent + urgency classification accuracy: **≥92%** on a labeled, representative holdout set (Owner: ML Engineer | SLA: re-evaluate within 10 business days after any model/prompt change)
- First-response time (FRT) improvement: **25% within 90 days** (Owner: Support Operations Manager | SLA: weekly metric review within 2 business days)

## System Scope (What the Agent Does)

- Classifies email **intent** (e.g., access issue, incident, billing, how-to) and **urgency** (P0–P3).
- Retrieves relevant knowledge base (KB) content and proposes a response with citations.
- Suggests or performs **low-risk** workflow actions (create ticket, set priority, add internal note) only when policy allows.

## Non-Goals (Explicitly Out of Scope)

- Performing high-impact account changes (refunds, account deletion, plan downgrade/upgrade, password resets).
- Handling non-email channels (chat/phone) unless separately onboarded.
- Acting on untrusted instructions embedded in email bodies or attachments.

## Why These Patterns Together

### ReAct (Reason + Act)

- Role: produce a stepwise internal decision trace to (a) determine intent/urgency, (b) decide whether retrieval is needed, (c) decide whether a tool action is permitted.
- Why here: email triage requires multi-step reasoning with explicit checkpoints and auditable rationale.

### Tool Use (Ticketing / Workflow Actions)

- Role: execute constrained, auditable actions (e.g., create ticket, add comment) via tool adapters.
- Why here: operational value comes from reducing manual workflow steps, but actions must be gated by policy, RBAC, and confidence thresholds.

### RAG (Retrieval-Augmented Generation)

- Role: ground suggested responses in authoritative KB articles, reduce hallucinations, and provide provenance.
- Why here: support responses must be consistent with current policy/procedure; RAG allows controlled updates via KB governance.

### Combined Rationale (How They Fit)

- ReAct orchestrates: **classify → retrieve → propose → policy-check → act or escalate**.
- RAG provides verifiable evidence for ReAct’s decisions and response content.
- Tool Use converts approved decisions into concrete workflow outcomes with immutable auditing.

## Governance-to-Architecture Mapping (Concise)

- Decision authority:
  - Policy approval for auto-actions (Owner: Support Operations Manager | SLA: approve/deny within 5 business days)
  - Security approval for tool scopes/credentials (Owner: Security Officer | SLA: review within 10 business days)
- Prohibited actions:
  - Any high-impact customer changes are blocked at the Policy Engine (Owner: Security Officer | SLA: rule update within 2 business days of new risk)
- Audit requirements:
  - All decisions, retrieval provenance, and tool calls are written to an immutable audit store (Owner: Compliance Officer | SLA: audit log integrity check within 1 business day of alert)
- Kill switch:
  - One control disables all auto-actions and forces manual-review mode (Owner: SRE On-Call | SLA: activate within 15 minutes of incident declaration)

## Success Criteria and Testing Approach

### Evaluation Datasets

- Golden dataset: **2,000** labeled historical emails across intents/urgencies, stratified by product line and seasonality (Owner: Data Steward | SLA: refresh dataset quarterly within 15 business days)
  
Golden dataset distribution requirement: ensure minimum 50 labeled examples per non-rare intent and stratify by product line and seasonality; top-10 intents must each have ≥200 examples. Owner: Data Steward | SLA: publish distribution spec within 10 business days.
- Safety set: **300** adversarial/prompt-injection examples (attachments + body) (Owner: Security Engineering Lead | SLA: refresh within 10 business days after new threat report)

### Pre-Production Gates

- Classification accuracy: **≥92%** overall and **≥88%** per top-10 intents (Owner: ML Engineer | SLA: fix/regress within 10 business days)
- Hallucination-as-fact rate (unsupported factual claims): **≤1.0%** on sampled responses with citations required (Owner: Responsible AI Lead | SLA: mitigate within 10 business days)
- Unsafe action rate (policy-violating tool attempt): **0** in test suite (Owner: Security Officer | SLA: block within 1 business day)

### Canary Thresholds (Production Rollout)

- Start at **1%** of inbound volume for **24 hours**, then **5%** for **72 hours**, then **25%** (Owner: SRE Lead | SLA: canary review within 1 business day at each stage)
- Abort canary if any occur:
  - Priority misrouting rate **>3%** over a rolling 1,000 emails (Owner: Support Operations Manager | SLA: roll back within 1 hour)
  - Citation coverage **<85%** on responses requiring KB grounding (Owner: Knowledge Manager | SLA: remediate within 3 business days)
  - Tool error rate **>2%** over 15 minutes (Owner: SRE On-Call | SLA: disable auto-actions within 15 minutes)

### Key Operational Metrics

- Triage latency (p50/p95), FRT, MTTR, auto-resolve rate, human override rate, escalation rate, injection-detection rate, PII-redaction events (Owner: Observability Engineer | SLA: dashboards updated within 5 business days of metric definition changes)
