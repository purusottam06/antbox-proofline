# 03 | PRD and Product Strategy

**Product:** Proofline  
**Product category:** AI-assisted customer support decision-making  
**Target segment:** Customer Support Team Leads at small and mid-sized businesses  
**Proposed development timeline:** 4 weeks  
**Engineering capacity:** 1 AI Engineer + 1 Full-Stack Engineer  

---

## 1. Target User

**Primary Persona:** Customer Support Team Lead

Proofline is designed for Customer Support Team Leads working in small and mid-sized businesses who supervise support agents and handle refund requests, escalations, and policy-related customer issues.

**User characteristics:**
- Reviews repetitive customer support and refund tickets.
- Needs to ensure that decisions follow company policies.
- Handles cases where customer information or order records may be incomplete.
- Is accountable for incorrect refunds and inconsistent customer decisions.
- Wants to reduce manual review time without losing control over important decisions.

**Primary pain points:**
1. Reviewing multiple tickets manually consumes time.
2. AI-generated recommendations can be confidently incorrect.
3. Recommendations without supporting evidence are difficult to trust.
4. Conflicting policies and incomplete information make decisions harder.
5. There is limited visibility into why an AI recommendation was accepted, rejected, or corrected.

**Why this user?**  
Customer Support Team Leads are responsible for both operational efficiency and decision quality. They need AI to reduce repetitive work, but cannot afford to blindly trust recommendations that affect customers or company finances. Proofline therefore focuses on assisting decisions rather than replacing human judgement.

---

## 2. Problem Statement

AI support tools can produce recommendations quickly, but speed alone does not make them reliable.

A support team lead may receive an AI recommendation to approve a refund. However, if the recommendation does not explain which policy was used, what order information was considered, or how the refund amount was calculated, the team lead has little reason to trust it. A single confident mistake can damage trust in the entire system.

The problem is not simply that AI sometimes makes mistakes. It is that users often cannot identify those mistakes before acting on the recommendation.

**Product hypothesis:**  
If AI recommendations are supported by visible evidence, honest uncertainty indicators, and clear human approval controls, customer support teams will be more willing to use AI in their daily workflows.

---

## 3. Jobs To Be Done (JTBD)

**Primary JTBD**  
> "When I review customer refund and escalation tickets, I want AI to analyse the available information and explain its recommendation with supporting evidence, so I can make accurate decisions faster without blindly trusting the AI."

**Supporting Jobs:**
- When information is incomplete, I want the system to identify what is missing instead of guessing.
- When policies conflict, I want to see the disagreement before making a decision.
- When I disagree with an AI recommendation, I want to correct it and record why.
- When reviewing previous decisions, I want to understand what the AI suggested and what the human reviewer ultimately decided.

---

## 4. Product Principles

Proofline follows five principles:
1. **Evidence before recommendation** — Every important recommendation should be accompanied by the information and policy supporting it.
2. **Uncertainty must be visible** — The system should communicate when information is incomplete or unreliable instead of presenting every answer with equal confidence.
3. **Human control over important decisions** — AI can recommend an action, but the team lead retains final approval authority.
4. **Corrections should create learning signals** — When a user overrides an AI recommendation, the system should capture the correction and reason for future evaluation.
5. **Every important action should be traceable** — Users should be able to review what the AI suggested and what decision was eventually made.

---

## 5. Core Features: Four-Week MVP

With only **1 AI Engineer** and **1 Full-Stack Engineer** available for four weeks, the product focuses on three core features.

### Feature 1: Evidence-Backed Ticket Analysis
- **Problem addressed:** Users cannot trust AI recommendations when they cannot understand how the system reached a conclusion.
- **Solution:** Allow users to open a support ticket and receive an AI-assisted analysis containing:
  - Customer and order information.
  - Customer complaint and requested refund.
  - Recommended action: **Approve**, **Reject**, or **Escalate**.
  - Explanation behind the recommendation.
  - Relevant policy excerpts and supporting order information.
  - Confidence or uncertainty indicator.
- **Expected user experience:** The user opens a ticket, reviews the AI recommendation, and can inspect the evidence behind it before taking action.
- **MVP scope:** Use structured sample tickets and a limited set of refund policies. Support a small number of clearly defined ticket categories rather than attempting to understand every possible customer support issue.
- **Success condition:** A team lead can understand the recommendation and locate its supporting evidence without manually reconstructing the entire decision.

### Feature 2: Uncertainty and Conflict Detection
- **Problem addressed:** AI may produce a confident answer even when the available information is incomplete or contradictory.
- **Solution:** Introduce three distinct result states:
  - **High confidence:** Sufficient supporting information is available.
  - **Low confidence:** Important information is missing or unclear.
  - **Conflicting information:** Available sources disagree.
  
  For low-confidence cases, the system must explain what information is missing. For conflicting cases, it must display the relevant sources and highlight their disagreement.
- **MVP scope:** Support a small number of predefined failure scenarios using deterministic sample data and mocked AI responses where necessary.
- **Success condition:** The system does not silently convert missing or conflicting information into a definitive recommendation.

### Feature 3: Human Review and Decision Audit Trail
- **Problem addressed:** Users need control over AI recommendations and visibility into what happens after a correction.
- **Solution:** Provide a human review workflow allowing users to:
  - Approve an AI recommendation.
  - Reject a recommendation.
  - Override an AI recommendation.
  - Correct a proposed refund amount.
  - Provide a reason for their correction.
  - Add internal notes.
  
  Every important decision should update the ticket status and audit log, capturing:
  - Original AI recommendation.
  - User's final decision.
  - Previous and corrected values, where applicable.
  - Reason for override.
  - Reviewer and timestamp.
- **MVP scope:** Use application-level state and persistent prototype storage where practical. Real enterprise audit infrastructure and integrations are outside the initial scope.
- **Success condition:** A reviewer can reconstruct the sequence of AI recommendation, human correction, and final decision.

---

## 6. Anti-Roadmap: What We Will Deliberately Not Build

The following features may be attractive but are deliberately excluded from the four-week MVP.

| Feature | Reason Category | Why It Is Excluded |
| :--- | :--- | :--- |
| **Fully autonomous refund processing** | **Risk** | High financial and customer-impact risk. Human approval is essential before irreversible actions. |
| **Deep integrations with multiple CRM and helpdesk platforms** | **Effort** | Integration complexity would consume engineering time before the core trust problem is validated. |
| **Custom AI model training and fine-tuning** | **Effort / User Evidence** | Requires representative labelled data and evaluation infrastructure that are not available within the initial scope. |
| **Advanced analytics and team performance forecasting** | **User Evidence** | Useful for later adoption, but not necessary to prove that evidence-backed recommendations and human review improve trust. |

**Strategic trade-off:**  
We are prioritising decision reliability, transparency, and human control over automation breadth, integrations, and advanced analytics. The goal is to validate one valuable workflow before expanding the product.

---

## 7. AI Failure Matrix

| Situation | Example Scenario | UX Pattern | Exact Microcopy | Fallback | Feedback Signal Captured |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Low confidence or unclear input** | A customer requests a refund, but the uploaded order record is partially unreadable and the purchase date cannot be verified. | Display a low-confidence warning; highlight missing/unreadable info; prevent a definitive refund decision; allow user to request info or review manually. | *"Unable to verify this request with the available information. The purchase date is missing or unreadable. Please review the order details before making a decision."* | Move the ticket to human review. Do not automatically approve or reject the refund. | Number of low-confidence cases; missing info category; whether reviewer requested more info; whether reviewer changed or confirmed suggested outcome. |
| **Sources conflict** | Two refund policy documents provide different eligibility windows (7 days vs. 14 days). | Display both policy sources; highlight the exact disagreement; show document version or effective date when available; mark recommendation unresolved; require human resolution. | *"Conflicting refund policies detected. The available sources specify different eligibility periods. We cannot determine which policy applies. Please verify the active policy before proceeding."* | Do not select one policy arbitrarily. Escalate the ticket to the team lead for manual policy verification. | Frequency of policy conflicts; which sources were involved; which policy the reviewer selected; whether reviewer considered AI interpretation incorrect. |
| **User overrides the AI** | The AI recommends rejecting a refund, but the team lead identifies an exception in the customer's support history and approves it. | Allow reviewer to override the recommendation; request a reason; record original recommendation and final decision; update ticket and audit log immediately. | *"You're changing the AI recommendation. Please provide a reason so this decision can be reviewed later."*<br><br>**After submission:** *"Decision updated. Your override and its reason have been recorded in the audit log."* | If correction cannot be saved, preserve original recommendation and show an error. Do not display success until recorded. | AI recommendation override rate; reasons for overrides; categories with frequent disagreements; difference between AI recommendations and final human decisions. |
| **High-stakes irreversible action** | The AI recommends issuing a refund of ₹5,000, which would trigger an irreversible financial transaction. | Clearly identify action as high impact; display refund amount and evidence; require explicit human approval; use a separate confirmation step before real execution; never execute automatically. | *"This action involves a financial transaction. AI recommendations are not final approval. Please verify the refund amount and supporting information before authorising the refund."*<br><br>**Confirmation:** *"Confirm that you have reviewed the evidence and want to approve this refund request."* | Keep the request pending until an authorised human reviewer approves it. If amount or supporting info cannot be verified, escalate. | Number of high-impact actions requiring review; approval and rejection rates; amount of human corrections; attempts to proceed without sufficient verification. |

---

## 8. Four-Week Execution Plan

| Week | AI Engineer | Full-Stack Engineer |
| :--- | :--- | :--- |
| **Week 1** | Define AI output structure and sample analysis scenarios | Build application structure, dashboard, and ticket queue |
| **Week 2** | Implement evidence-backed analysis and uncertainty handling | Build ticket review workspace and evidence panels |
| **Week 3** | Implement conflict scenarios and recommendation evaluation | Build approval, rejection, override, and audit log |
| **Week 4** | Test failure scenarios and refine outputs | Integrate workflows, test usability, and prepare deployment |

**Scope Management:**  
If engineering time becomes constrained, retain:
1. Ticket analysis with visible supporting evidence.
2. Low-confidence and conflicting-information handling.
3. Human review with a functioning audit trail.

Defer integrations, advanced analytics, and autonomous actions.

---

## 9. Key Product Risks and Trade-offs

| Risk | Mitigation |
| :--- | :--- |
| **AI provides an incorrect recommendation** | Show supporting evidence and require human verification. |
| **Confidence scores create false reassurance** | Treat confidence as an uncertainty signal, not proof of correctness. |
| **Users ignore warnings** | Use clear, contextual warnings and block unsafe automated actions. |
| **Too many cases require manual review** | Track review frequency and identify recurring causes before expanding automation. |
| **Corrections are not properly recorded** | Make audit-log updates part of the decision workflow. |

---

## Final Product Direction

Proofline is not trying to make AI the final decision-maker in customer support. It is designed to make AI recommendations understandable, verifiable, and correctable.

> **"Don't ask users to trust AI blindly. Give them the evidence and control they need to trust the workflow."**
