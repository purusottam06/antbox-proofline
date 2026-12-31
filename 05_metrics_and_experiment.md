# 05 | Metrics and Experiment Design

**Product:** Proofline (AI-Assisted Customer Support Decision Copilot)  
**Target Segment:** Customer Support Team Leads at SMBs  
**Goal:** Measure whether evidence-backed recommendations, uncertainty states, and human-in-the-loop audit trails overcome the Week-3 AI Trust Cliff.

---

## 1. Core Metrics Framework

| Metric Category | Metric Name | Definition | Target / Success Signal |
| :--- | :--- | :--- | :--- |
| **North Star** | **Evidence-Verified Resolution Rate** | % of weekly refund/escalation tickets resolved via Proofline where the lead views the cited evidence and completes an approved or overridden decision without re-opening the ticket within 7 days. | **≥ 65%** of eligible tickets by Week 4 |
| **Activation** | **Time to First Verified Decision (TTFV)** | Median time from initial workspace setup to completing the first evidence-backed ticket decision (approve, reject, or override). | **< 2 minutes** on Day 1 (baseline: manual policy lookup + ticket review) |
| **Retention** | **Week-4 Team Lead Active Retention** | % of onboarded support team leads who still actively process ≥ 10 tickets/week in Proofline during Week 4. | **≥ 55%** (directly targeting the 68% Week-3 churn cliff) |
| **AI Guardrail 1** | **Silent Error Rate** | % of AI-recommended approvals/rejections that were accepted by a reviewer and later reversed, escalated, or flagged as a policy/financial error within 14 days. | **< 2%** across all approved tickets |
| **AI Guardrail 2** | **Override Rate (by Confidence State)** | % of AI recommendations overridden by the team lead, segmented by High Confidence vs. Low Confidence / Conflicting states. | **< 12%** on High-Confidence cases; monitored (not penalized) on Low-Confidence/Conflict cases |

---

## 2. Why These Guardrails Matter
* **Silent Error Rate** catches the exact trust-killer from exit feedback: *one confident mistake that slips past review*.
* **Override Rate (segmented)** prevents rewarding "blind acceptance." High overrides on *Low Confidence* tickets mean uncertainty detection is working; high overrides on *High Confidence* tickets indicate broken calibration or stale policy citations.

---

## 3. Ship-or-Kill Rule: Shadow Mode → Assisted Review

Before Proofline moves from **Shadow Mode** (AI generates recommendations silently in the background without showing them to reviewers) to **Assisted Review** (AI recommendations and inline citations are shown live to Support Team Leads for approval/override), it must pass the following gate:

* **Metric:** **Silent Error Rate** (primary safety gate) + **High-Confidence Agreement Rate** (secondary usefulness gate)
* **Threshold:**
  * **Ship** if, on High-Confidence recommendations, the **agreement rate with final human decisions is ≥ 88%** **AND** the **potential financial error rate on missed/wrong refund amounts is < 2%**.
  * **Kill / Hold** if the agreement rate falls below **80%** OR if **≥ 1 high-stakes irreversible error** (e.g., wrong refund amount > ₹1,000) is detected on a High-Confidence recommendation.
* **Time Window:** **14 days** (or **200 real refund/escalation tickets**, whichever comes first) in Shadow Mode.

### Decision Matrix
| Outcome at Day 14 | Action |
| :--- | :--- |
| Agreement ≥ 88% & Financial Error < 2% | **Ship** to Assisted Review with human approval required for all irreversible actions. |
| Agreement 80%–87% or Financial Error 2%–4% | **Hold** in Shadow Mode for 1 additional week; audit top override reasons and tighten confidence thresholds. |
| Agreement < 80% or ≥ 1 High-Stakes High-Confidence Error | **Kill** rollout of automated recommendations; fall back to evidence-surfacing only until root causes are fixed. |
