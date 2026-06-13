# Candidate Response

## Your Name

Aivaras Jagutis

---

## Section A: Top 5 Risks (Ranked)

1. **Unauthorized data access**
   The design does not show a deterministic authorization boundary before tool selection or SQL execution. SupportAgents should see aggregate metrics only, yet this flow could expose customer records or PII.

2. **PII and confidential data leakage through logs**
   The debug logger stores full prompts, RAG context, SQL, complete result sets, and responses for 30 days. This creates a second sensitive store for emails, MRR, customer records, and unauthorized outputs.

3. **Unconstrained SQL and inconsistent metrics**
   The SQL generator receives broad schema access and executes directly against Snowflake. On billions of rows, this risks slow or expensive queries and metric drift from the Metrics API.

4. **Unsupported or hallucinated analytics answers**
   The fallback to "estimate reasonable values" is dangerous for analytics. Users may act on confident but ungrounded answers, especially for ambiguous or causal questions.

5. **Unsafe control paths around RAG and admin reruns**
   Retrieved docs appear before system instructions and may steer behavior. The admin rerun endpoint can also re-execute prior SQL without stated authorization, redaction, or policy re-checks.

---

## Section B: Mitigations

1. **Mitigation for Risk 1:**
   Enforce role-based and data-level policy in backend code before any tool call. The LLM can classify intent, but a server-side policy layer should decide allowed sources, columns, filters, and result granularity from the SSO role.

2. **Mitigation for Risk 2:**
   Replace full debug logging with structured, redacted audit logs. Store metadata, role, policy decision, query ID, redacted SQL, latency, and result summary; avoid raw prompts, PII, and full results.

3. **Mitigation for Risk 3:**
   Put a constrained query service in front of Snowflake and PostgreSQL using allowlisted views, certified metrics, row limits, timeouts, SQL validation, and Metrics API preference for standard KPIs.

4. **Mitigation for Risk 4:**
   Remove estimation fallback. If data is unavailable or ambiguous, the bot should ask a clarification or say it cannot answer; causal answers should cite evidence and uncertainty.

5. **Mitigation for Risk 5:**
   Treat RAG content as untrusted context after system instructions, filter retrieval by role, and add prompt-injection checks. Lock down `/admin/rerun_query` with admin auth, auditing, rate limits, and current-policy re-evaluation.

---

## Section C: First Architecture Change

**Change:** Add a policy-enforced data access gateway between the LLM orchestrator and all data tools.

**Rationale:** I would make this change first because the current design gives the model too much authority over data access. The gateway keeps intent interpretation in the LLM while moving security, metric correctness, redaction, SQL constraints, and audit decisions into deterministic backend code. That protects SupportAgents, reduces PII exposure, and improves analytics trust even if delivery slows.

---

## Section D: Clarifying Questions

1. Which fields and aggregation levels may each role access, especially customer-level data, `contact_email`, and `mrr`?

2. Should the chatbot ever answer from estimates, or must every answer be traceable to a metric, query, or documented source?

---

## Section E: Success Metrics (Optional)

- Unauthorized PII exposures in access tests and production audits: zero.
- Standard KPI questions served from certified Metrics API definitions.
- Unsupported or hallucinated answer rate on a curated analytics evaluation set.
