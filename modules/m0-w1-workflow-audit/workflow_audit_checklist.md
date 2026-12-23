# AI Workflow Audit & Readiness Checklist

**Portfolio Tab:** Free Diagnostic Tools & Templates  
**Module:** Module 0 — Week 1  
**Purpose:** Score a repetitive business workflow before spending on ML, GenAI, or Agents.

---

## 1. Workflow Intake Snapshot
* **Workflow Name:** `[e.g., Weekly Vendor Invoice Triage]`
* **Owner / Team:** `[Role or Department]`
* **Current Frequency:** `[Daily / Weekly / Monthly]`
* **Current Manual Time per Run (minutes):** `[e.g., 45]`
* **Runs per Month:** `[e.g., 40]`
* **Estimated Monthly Hours Spent:** `(Minutes × Runs) / 60 = [ ] hrs/mo`

---

## 2. Readiness Scoring Rubric (Score 1–3 per Criterion)

Score each item from **1 (Not Ready)** to **3 (Ready)**:

| # | Criterion | 1 — Not Ready | 2 — Partial | 3 — Ready | Score (1–3) |
| :- | :--- | :--- | :--- | :--- | :-: |
| 1 | **Task Repeatability** | One-off or highly ad-hoc | Occasional exceptions | Same core steps every run | `[ ]` |
| 2 | **Input Consistency** | Freeform calls / verbal / messy scans | Mix of structured & unstructured | Digital text, PDF, CSV, or API | `[ ]` |
| 3 | **Clear Success Metric** | "Feels better" / subjective | Partially measurable | Binary pass/fail or exact time saved | `[ ]` |
| 4 | **Error Tolerance** | Single error causes legal/financial harm | Requires quick human spot-check | Easy to review, undo, or retry | `[ ]` |
| 5 | **Data Sensitivity & Access** | Unclassified PII/secrets, no access control | Mixed sensitivity; needs scrubbing | Non-sensitive or IAM-scoped data | `[ ]` |
| 6 | **Human Review Capacity** | No owner available to verify outputs | Spot-checks when possible | Named owner reviews edge cases | `[ ]` |

**Total Score (out of 18):** `[ ] / 18`

---

## 3. Recommended Starting Layer (Do Not Over-Engineer)

* **6–10 points:** **Do Not Automate Yet.** Standardize the inputs, document the manual SOP, and establish a pass/fail metric first.
* **11–14 points:** **Deterministic Rules / Simple Automation.** Use standard scripts, spreadsheet formulas, or basic integrations before paying for AI inference.
* **15–18 points:** **AI-Ready Candidate.** Select the *lowest-cost, highest-reliability* layer:
  * Tabular prediction / scoring / routing → **Classical ML (Tier 1)**
  * Summarization / extraction from known documents → **Grounded GenAI / RAG (Tier 2)**
  * Multi-step tool use with state & human approval → **Guarded Agent (Tier 3)**

---

## 4. Security & Hygiene Gate (Mandatory Before Build)
- [ ] Zero API keys, passwords, or client secrets stored in code or GitHub (use **Secret Manager**).
- [ ] Data access follows **least-privilege Cloud IAM** (no broad Owner/Editor keys shared with scripts).
- [ ] Clear rollback/abstention path defined when input data is missing or ambiguous.
