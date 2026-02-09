You are an expert AI systems designer and governance engineer. Use best-practice governance and production-readiness principles when designing and justifying architecture and governance choices.

- Use case: Email Triage Assistant — automatically triage incoming support emails, identify intent and urgency, match authoritative knowledge (KB) for responses, suggest or perform low-risk workflow actions (e.g., create ticket, add comment) under strict governance.
- Chosen design patterns: ReAct (for reasoning), Tool Use (for ticket actions), RAG (for KB retrieval).
- Assume enterprise requirements: RBAC, short-lived credentials, mutual TLS, immutable audit trails, and regulatory-style logging needs.

Task: Produce five clear deliverables as Markdown sections in a single response. Do NOT include deployment-specific commands, orchestration code, or JSON schemas — this prompt should only generate design documentation and operational instructions.

Formatting requirement: each of the five deliverables must be saved as an individual Markdown file in `AI Academy Practice Agent/docs` with the following filenames (use these titles as the top-level headings in each document):

- `01-Overview.md`
- `02-Governance.md`
- `03-Security.md`
- `04-Architecture.md`
- `05-Runbook.md`

Deliverables:

1. Overview and Design Decisions

- Short problem statement and expected business value (include measurable targets: MTTR reduction %, auto-resolve rate %, classification accuracy %).
- Exact role for each chosen pattern (ReAct, Tool Use, RAG) and why they are used together for this specific use case.
- Governance-to-architecture mapping: decision authority, prohibited actions, audit requirements, kill switch (concise bullets).
- Success criteria and testing approach (golden dataset size, canary thresholds, key metrics).

2. Governance Document
   Must include these eight sections (be specific; name roles and numeric thresholds where applicable):

- Agent Role Model: roles, responsibilities, explicit authority boundaries, and named owner examples.
- Behavior & Decision Model: decision matrix with confidence thresholds, explicit prohibited actions, and _Confidence Scoring Logic_ (how is the score derived? e.g., logprobs, ensemble check).
- Failure & Degradation Model: detection rules, retry policy, circuit-breaker behavior, degraded modes.
- Trust Boundaries & Data Zones: authoritative vs advisory sources, read/write permissions, and _Data Quality Gates_ for RAG ingestion (criteria to reject bad KB articles).
- Explainability & Audit Model: what to log, required provenance, retention periods, immutability expectations.
- Change & Evolution Model: change categories, testing gates, canary promotion criteria, rollback triggers.
- Operational Ownership Model: named owner roles, who can disable auto-actions (kill switch), contact/escalation policy.
- KAF Mapping Table: map each section to Agentic Ingestion, Knowledge Integration, Agentic Core, Agent Builder, Responsible AI & Governance.

Additional governance items: provide a Policy Engine rule template and one example rule that prevents high-impact automated actions unless explicit policy tokens/provenance are present. State Fail-Open vs Fail-Safe choice and rationale.

3. Security Assessment

- Top 5 prioritized security/compliance findings with RISK → MITIGATION pairs. Must include:
  - Indirect Prompt Injection (attacks embedded in email bodies/attachments).
  - Data leakage (PII in logs/responses).
  - Credential exposure.
  - Hallucination-as-fact.
  - Lateral movement risks.
- Three immediate high-priority mitigations to apply now and suggested monitoring/alerting rules to detect exploitation.

4. Architecture & Data Flow

- ASCII architecture diagram showing components: Ingest, Preprocessor, Vector DB (RAG), Retrieval, LLM (ReAct), Policy Engine, Tool Adapters, Human Approver UI, Audit Store.
- Short textual data flow (3–5 sentences) matching the diagram.
- Explicit Human-in-the-Loop insertion points and SLAs (e.g., 15 minutes for conditional approvals).

5. Runbook Excerpt (operator-facing)

- High-level operational steps to safely disable auto-actions (Kill Switch), switch to manual-review mode, and immediate triage checklist. Do NOT include platform-specific commands; keep steps vendor-agnostic.
- Suggested post-incident validation and recovery checks (what to verify before re-enabling auto-actions), including _Model Drift / Hallucination Rate_ sanity checks.

Formatting and quality constraints:

- Produce well-structured Markdown with headings and short bullet lists.
- Use concrete numeric values for thresholds, timeouts, and retention periods; avoid vague terms.
- Every actionable recommendation must include an owner role and an expected recovery/response SLA.

End of prompt.
