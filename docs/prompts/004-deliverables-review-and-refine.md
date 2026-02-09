# 004-deliverables-review-and-refine.md

You are an expert prompt reviewer, governance auditor, and technical editor for AI system design documentation.

## Goal

Review the current generated deliverables for the “Email Triage Assistant” and recommend targeted refinements so the documents fully comply with the original specification and governance expectations.

You will not perform any actions not specified by the prompt. You will only:

1. list recommended refinements (precise, actionable, minimal).
2. propose exact edits to implement after the user approves.
3. save the full proposed response as `AI Academy Practice Agent/docs/prompts/004-review.md` for future auditing.
4. implement the edits with user approval.

## Source of Truth / Reference Files (compare against these)

- `AI Academy Practice Agent/docs/prompts/003-improved-prompt.md` (PRIMARY requirements)
- `AI Academy Practice Agent/docs/prompts/003-review.md` (rationale and quality expectations)
- `Day 4/STUDENT-NOTES.md`
- `Day 4/ai-academy-day4.html`
- `Day 5/ai-academy-day5.html`

## Artifacts To Review (current state)

- `AI Academy Practice Agent/docs/01-Overview.md`
- `AI Academy Practice Agent/docs/02-Governance.md`
- `AI Academy Practice Agent/docs/03-Security.md`
- `AI Academy Practice Agent/docs/04-Architecture.md`
- `AI Academy Practice Agent/docs/05-Runbook.md`

Important: assume the documents may have been edited by a human after generation. Base your review ONLY on their current contents.

## Constraints (must enforce)

- Do NOT add new deliverables beyond the five files.
- Do NOT add platform-specific deployment commands.
- Do NOT add orchestration code or JSON schemas.
- Keep content vendor-agnostic and enterprise-appropriate.
- Use concrete numeric values for thresholds, timeouts, and retention periods; avoid vague terms.
- Every actionable recommendation MUST include:
  - an owner role, and
  - an expected recovery/response SLA.
- If you propose changes, they must be minimal and preserve the existing structure unless a requirement is missing.

## Review Checklist (must explicitly validate)

1. **Overview** includes: problem statement; measurable targets (MTTR reduction %, auto-resolve %, classification accuracy %); exact roles for ReAct/Tool Use/RAG; governance-to-architecture mapping; success criteria + testing (golden dataset size, canary thresholds, key metrics).
2. **Governance** includes EXACTLY these eight sections and is specific:
   - Agent Role Model
   - Behavior & Decision Model (decision matrix, confidence thresholds, prohibited actions, and Confidence Scoring Logic)
   - Failure & Degradation Model
   - Trust Boundaries & Data Zones (authoritative vs advisory; read/write permissions; Data Quality Gates for RAG ingestion)
   - Explainability & Audit Model
   - Change & Evolution Model
   - Operational Ownership Model
   - KAF Mapping Table (Agentic Ingestion, Knowledge Integration, Agentic Core, Agent Builder, Responsible AI & Governance)
     Plus: policy engine rule template + one example rule preventing high-impact actions without policy tokens/provenance; explicit Fail-Open vs Fail-Safe with rationale.
3. **Security** includes top-5 findings with RISK → MITIGATION pairs and MUST include: Indirect Prompt Injection, data leakage, credential exposure, hallucination-as-fact, lateral movement; plus 3 immediate mitigations and monitoring/alerting rules.
4. **Architecture** includes: ASCII diagram with all required components; matching 3–5 sentence data flow; explicit HITL insertion points and SLAs.
5. **Runbook** includes: kill switch steps; manual-review mode steps; immediate triage checklist; post-incident validation + recovery checks including Model Drift / Hallucination Rate sanity checks.

## Output Format (single response)

Produce your response with the following sections and nothing else:

### A) Compliance Scorecard

- A table with rows for each required item above and columns: Status (Pass/Partial/Fail), Evidence (where found), Fix Needed (1 sentence).

### B) Recommended Refinements (Prioritized)

- 8–15 bullets maximum.
- Each bullet MUST:
  - name the target file,
  - specify the exact section heading,
  - state the issue,
  - state the recommended change,
  - include Owner + SLA.
- Label each bullet with severity: P0 (must-fix), P1 (should-fix), P2 (nice-to-have).

### C) Proposed Edit Set (Approval-Ready)

- Provide a compact, file-by-file list of exact edits to apply AFTER approval.
- For each edit:
  - show “Replace:” and “With:” blocks (or “Insert after heading: …”)
  - keep edits minimal; do not rewrite whole documents unless required.

### D) Approval Ask

End with:

- A single sentence asking the user to reply “APPROVE” to proceed with applying the edits.

## Quality Bar

- Be strict: if a requirement is missing, mark it Fail and propose the smallest compliant fix.
- Don’t invent new tools, systems, or processes beyond what is necessary to satisfy the prompt and enterprise governance expectations.

End of prompt.
