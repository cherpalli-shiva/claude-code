# Delivery Playbook — 2-week Growth package

## Before kickoff
- [ ] Payment received (50%)
- [ ] Access requested: email admin, CRM, booking tool, Zapier/Make (or create one in **their** name)
- [ ] Client picks AI workspace: ChatGPT Team / Claude Team / M365 Copilot / Gemini for Workspace
- [ ] Shared folder created: `[Client] AI Setup` (SOPs, prompts, recordings)

**Rule:** build everything in the client's accounts and their name. You get admin/collaborator access, never ownership.

## Week 1 — Setup

| Day | Task | Output |
|---|---|---|
| 1 | Kickoff call (60 min): confirm workflows, collect 5 real examples per task, **measure baseline** (time per task × frequency) | Baseline sheet |
| 1 | Set up AI workspace, invite users, turn off training on their data where the setting exists | Workspace live |
| 2 | Write AI usage policy (template below) | Policy doc |
| 2–3 | Build prompt workflows (Custom GPTs / Claude Projects with their tone, FAQs, price lists) | Workflow 1–3 |
| 3–4 | Build automations (Zapier/Make/n8n): trigger → AI step → draft (never auto-send at first) | Workflow 4–5 |
| 5 | Test each workflow with 5 real examples; fix prompts until 4/5 are usable with light edits | Test log |
| 5 | Write 1-page SOP per workflow | SOPs |

## Week 2 — Training & handover

| Day | Task |
|---|---|
| 6–8 | Role sessions (see `training/curriculum.md`); record each one |
| 9 | Owner session: review, policy, metrics |
| 10 | Handover call: walkthrough, access list, support channel; send final invoice |

## After handover
- Day 7: check-in message: "What's working, what's annoying?"
- Day 30: check-in call: re-measure time per task → **hours saved** → case study + testimonial ask → pitch the monthly plan

## Quality bar
- Human approves every AI output before it goes to a customer (at least for the first 30 days)
- Every automation has an owner and an error notification (email/Slack on failure)
- No customer PII in prompts unless the workspace has a data-processing agreement

---

## AI usage policy (template, 1 page)
**[Business] AI Use Policy**
1. Approved tools: [workspace]. Don't use personal AI accounts for work.
2. Never paste: passwords, card numbers, [health/financial ID data], or full customer records.
3. A person reviews and owns everything AI drafts before it's sent.
4. Don't present AI output as fact without checking (prices, dates, legal/medical claims).
5. Questions → [owner name].

## SOP template (1 page per workflow)
- **Workflow:** [name] · **Owner:** [role] · **Tool:** [where it lives]
- **When to use:** [trigger]
- **Steps:** 1. … 2. … 3. …
- **Check before sending:** [names, prices, dates, tone]
- **If it breaks:** [who to contact]
