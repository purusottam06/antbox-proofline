# Proofline — AI-Assisted Customer Support Decision Copilot

> **AntBox Product Intern Take-Home Assignment** (KIIT 2028 Batch)

Proofline tackles the **Week-3 AI Trust Cliff** for SMB Customer Support Team Leads handling refund and escalation tickets. Instead of asking teams to trust AI outputs blindly, Proofline pairs every recommendation with inline policy evidence, explicit uncertainty and conflict detection, and a human-in-the-loop audit trail.

---

## Live Prototype
- **Live URL (No Login Required):** https://trust-guided-ticket-copilot.lovable.app/
- **Note:** This prototype uses realistic mocked tickets and deterministic AI outputs to demonstrate all four required trust workflows without requiring login or API keys:
  1. Day-1 onboarding reaching the first useful result in under 2 minutes
  2. High-confidence ticket analysis with inline evidence and policy citations
  3. Low-confidence and conflicting-information review & override flow
  4. Human correction and approval updating the decision audit log

---

## Repository Contents
- [`01_user_research.md`](./01_user_research.md) — Research plan, interview questions & assumptions to validate (live interviews pending; no fabricated data included)
- [`02_competitive_teardown.md`](./02_competitive_teardown.md) — Hands-on teardown of Claude and Notion AI across 2 realistic support-lead tasks with friction screenshots in `/assets`
- [`03_prd_and_strategy.md`](./03_prd_and_strategy.md) — Target persona, JTBD, 4-week sprint scope (1 AI Eng + 1 Full-Stack Eng), anti-roadmap, and 4-case AI Failure Matrix
- [`05_metrics_and_experiment.md`](./05_metrics_and_experiment.md) — North Star metric, activation/retention metrics, AI guardrails, and Shadow Mode → Assisted Review ship-or-kill rule
- [`/assets`](./assets) — Screenshots from the competitive teardown and key prototype states

*(Note: `04_usability_and_iteration.md` is a Stretch item and is omitted here to keep focus on complete Must-have deliverables.)*

---

## Core Constraints Addressed
- **Persona:** Customer Support Team Leads (refunds & escalations)
- **Engineering Limit:** 1 AI Engineer + 1 Full-Stack Engineer for one 4-week sprint
- **Design Principle:** *Don't ask users to trust AI blindly. Give them the evidence and control they need to trust the workflow.*
