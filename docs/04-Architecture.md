# 04-Architecture

## ASCII Architecture Diagram

```
                +-------------------+
Inbound Emails  |       Ingest      |
--------------->| (Mail Gateway/API)|
                +---------+---------+
                          |
                          v
                +-------------------+
                |   Preprocessor    |
                | parse, normalize, |
                |  PII detect,      |
                |  injection detect |
                +----+---------+----+
                     |         |
                     |         |  (all events)
                     |         v
                     |   +-------------------+
                     |   |    Audit Store    |
                     |   | immutable ledger  |
                     |   +-------------------+
                     |
                     v
        +-----------------------+           +-------------------+
        | Retrieval Orchestrator|---------->|     Vector DB     |
        | (RAG Query Builder)   |<----------| (KB Embeddings)   |
        +-----------+-----------+           +-------------------+
                    |
                    v
           +-------------------+
           |     Retrieval      |
           | top-k KB passages  |
           +---------+---------+
                     |
                     v
           +-------------------+
           |   LLM (ReAct)     |
           | classify, draft,  |
           | propose actions   |
           +----+---------+----+
                |         | --(proposed_action + provenance)-->
                |         v
                |   +-------------------+
                |   |   Policy Engine   |
                |   | RBAC + rules +    |
                |   | confidence gates  |
                |   +----+---------+----+
                |        |         |
                |        | (policy_decision -> LLM / Tool Adapters)
                |        |         v
                |        |   +-------------------+
                |        |   | Human Approver UI |
                |        |   | approve/deny      |
                |        |   +-------------------+
                |        |
                v        v
         +-----------------------+
         |     Tool Adapters     |
         | ticketing, comments,  |
         | tagging, routing      |
         +-----------+-----------+
                     |
                     v
            +-------------------+
            | External Systems   |
            | Ticketing/CRM/etc  |
            +-------------------+
```

## Data Flow (3–5 Sentences)

1. The Ingest component receives emails and forwards content to the Preprocessor, which normalizes the message, detects PII, and flags prompt-injection signals. (Owner: SRE Lead | SLA: processing latency p95 ≤30 seconds within 20 business days)
2. The Retrieval Orchestrator builds a query and fetches top-K KB passages from the Vector DB, returning provenance (doc IDs/versions) to the LLM. (Owner: Knowledge Manager | SLA: KB retrieval freshness ≤180 days enforced within 5 business days)
3. The LLM (ReAct) produces intent/urgency labels, a cited draft response, and a proposed next action; the Policy Engine then allows/denies actions based on RBAC, rules, and confidence thresholds. (Owner: Security Officer | SLA: policy decision latency p95 ≤2 seconds within 15 business days)
4. If approval is required, the Human Approver UI collects a decision; otherwise, allowed tool calls go through Tool Adapters to external systems, and all artifacts are written to the immutable Audit Store. (Owner: Compliance Officer | SLA: audit write success ≥99.99% monthly within 30 business days)

## Human-in-the-Loop (HITL) Insertion Points and SLAs

- Low confidence classification: if intent confidence <0.85 or urgency confidence <0.80 → manual review queue (Owner: Support Lead | SLA: decision within 4 hours)
- High severity uncertainty: if predicted P0/P1 with urgency confidence <0.80 → immediate escalation (Owner: Support Duty Manager | SLA: acknowledge within 15 minutes)
- Any tool action with anomaly flags (injection suspected, unusual sender, new domain) → require approval (Owner: Security Engineering Lead | SLA: approve/deny within 30 minutes)
- Any customer-facing “send” when required citations are missing → require approval and/or rewrite (Owner: Support Lead | SLA: approve/edit within 4 hours)
- Post-change canary: sample **5%** of auto-resolve outcomes for human QA until thresholds stable for 30 days (Owner: QA Lead | SLA: QA completed within 2 business days)
Canary acceptance criteria for each promotion: misrouting ≤1.5% (rolling 1,000), citation coverage ≥90% (sample), tool error rate ≤1% (15-minute window). Owner: QA Lead | SLA: define within 10 business days.
