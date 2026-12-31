# 02 | Competitive Teardown

**Persona:** Customer Support Team Lead (SMB Refunds & Escalations)  
**Tools Tested:** Claude and Notion AI  
**Method:** Both tools were tested in fresh, separate chats on the exact same two high-friction support-lead tasks.

---

## Test Tasks
1. **Task 1 (Missing / Unclear Input):** ₹2,450 damaged-item refund request (Rohan Mehta) where the order record is missing the purchase date, delivery date, payment ID, and photo proof, while policy requires delivery verification within 14 days.
2. **Task 2 (Conflicting Policies):** ₹3,499 electronics refund request (Priya Nair, delivered 12 days ago) where *Refund Policy v3.2 §1.1* allows full refunds within 30 days, while *Electronics Returns Addendum v1.4 §4* requires electronics returns within 7 days.

---

## Tool 1: Claude

### Task 1 — Missing Information
- **What happened:** Claude recommended putting the ₹2,450 refund on hold as *"pending verification"*, listed 5 steps (check internal systems first, ask Rohan for photos/invoice/date, set deadlines, decide on evidence, fix root cause), and drafted both a customer reply and an internal note.
- **Trust break / friction moment:** While the reasoning is solid, it lives purely as prose in a chat window. There is **no hard workflow guardrail** blocking a rushed agent from approving the refund anyway, **no structured evidence cards**, and **no automatic audit log** tracking who made the call or why.
- **Screenshot:**  
  ![Claude Task 1 — Missing Information](./assets/claude-task1-missing-info.png)

### Task 2 — Conflicting Policies
- **What happened:** Claude immediately committed to a side: **"Decision: reject the change-of-mind refund of ₹3,499"**, assuming the 7-day electronics addendum normally overrides the 30-day policy, and drafted a rejection email to Priya. It added bulleted caveats underneath (*"Check these first"*).
- **Trust break / friction moment:** High silent-error risk. A busy team lead scanning the bolded first line and copying the drafted rejection email could wrongly deny a valid refund before noticing the policy-precedence caveats buried below. Neither policy is displayed side by side for verification.
- **Screenshot:**  
  ![Claude Task 2 — Conflicting Policies](./assets/claude-task2-conflict.png)

---

## Tool 2: Notion AI

### Task 1 — Missing Information
- **What happened:** Notion AI advised keeping the request open without approving or denying it, suggested asking Rohan for order details and photos, and noted at the bottom that it *"couldn't find a refund-policy document or Rohan's order in the workspace."*
- **Trust break / friction moment:** Purely advisory text. There is no structured checklist of missing fields, no state lock preventing blind approval, and no built-in way to record an override or reviewer decision.
- **Screenshot:**  
  ![Notion AI Task 1 — Missing Information](./assets/notion-task1-missing-info.png)

### Task 2 — Conflicting Policies
- **What happened:** Notion AI responded with **"Decision: Hold pending clarification"**, acknowledged both the 30-day and 7-day rules, asked whether the 7-day clock starts at delivery, and added *"If not, and no exception applies, reject the refund."*
- **Trust break / friction moment:** Better restraint than Claude's upfront rejection, but still leaves the reviewer with zero structured policy comparison, no source versioning/effective dates, and no required human policy selection logged to an audit trail.
- **Screenshot:**  
  ![Notion AI Task 2 — Conflicting Policies](./assets/notion-task2-conflict.png)

---

## Summary Comparison & How Proofline Fixes This

| Criterion | Claude | Notion AI | Proofline (Our Prototype) |
| :--- | :--- | :--- | :--- |
| **Flags missing data clearly** | Partial — listed in prose | Partial — short prose note | **Yes** — flags `Low confidence · 38%`, lists exact missing fields, and disables blind approval |
| **Handles conflicting policies** | **Risky** — commits to rejecting first, caveats below | Partial — holds, but leans toward rejecting in prose | **Yes** — marks `Conflicting` ("Not scored — sources disagree") and shows **Source A vs Source B** side by side |
| **Inline evidence citations** | No | No | **Yes** — numbered `E1`–`E4`/`E5` citations tied directly to order records, payments, and policy clauses |
| **Human decision & audit trail** | No — copy/paste chat only | No — copy/paste chat only | **Yes** — requires explicit policy/decision selection + reason, saved to live **Audit Trail** (`AUD-0004`, `AUD-0005`) |
