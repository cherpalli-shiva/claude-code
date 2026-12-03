# Workflow Library

Reusable building blocks. Customise the `[brackets]` with the client's tone, services, and examples.

## Type 1 — Prompt workflows (Custom GPT / Claude Project)
Set up once with the client's context: services, price list, tone examples, FAQs.

### Lead reply drafter
```
You draft first replies to new enquiries for [Business], a [niche] in [city].
Tone: [friendly, short, no jargon]. Sign off as [Name].
Always: thank them, answer their question using the FAQ below, propose 2 time slots or a booking link [link], ask one qualifying question.
Never: quote prices not in the price list, promise dates.
If info is missing, write [CHECK: ...] instead of guessing.

FAQ: [paste]
Price list: [paste]

Enquiry:
"""{paste enquiry}"""
```

### Review responder
```
Write a reply to this Google review for [Business]. Under 60 words.
5★: thank them by name, mention the specific thing they liked, invite back.
1–3★: apologise without admitting liability, take it offline: "[phone/email]". No excuses.
Review: """{paste}"""
```

### Quote / estimate drafter
```
Turn these job notes into a customer-ready quote email for [Business].
Format: short intro, line items (description, qty, price from the price list), total, validity [14 days], next step.
Flag anything not in the price list as [PRICE NEEDED].
Notes: """{paste}"""
```

### Meeting notes → actions
```
From this transcript, give: 1) 3-line summary 2) decisions 3) action items as "Owner — task — due date" 4) follow-up email draft to the client.
Transcript: """{paste}"""
```

### Voice note → social post + newsletter
```
Turn this voice note transcript into: 1 Google Business post (≤150 words), 1 Instagram caption with 3 hashtags, 1 newsletter paragraph. Voice: [tone]. Local: [city].
"""{paste}"""
```

## Type 2 — Automations (Zapier / Make / n8n)
Start every automation as **"create a draft"**, not "send". Switch to auto-send only after 2 weeks of clean drafts and owner sign-off.

| Automation | Trigger | AI step | Output |
|---|---|---|---|
| Instant lead reply | New form / portal email / Facebook lead | Lead reply drafter | Gmail/Outlook draft + Slack/WhatsApp alert |
| Quote follow-up | Quote status "sent" for 3 days (CRM) | Personalised nudge | Draft email or SMS task |
| Review request | Job marked complete | Personalised request | SMS/email with review link |
| Review response | New Google review (via Zapier/Make) | Review responder | Draft for approval |
| Missed call follow-up | Missed call (RingCentral/Aircall/OpenPhone) | Short SMS | Sent SMS + CRM note |
| Inbox triage | New email to shared inbox | Classify: lead / support / invoice / spam + urgency | Label + draft reply |
| Weekly owner report | Every Monday 7am | Summarise CRM/sheet export | Email to owner |

### Cost guide for clients
- Zapier/Make: ~$20–70/month at small-business volume
- AI workspace: ~$25–30/user/month
- API calls inside automations: usually a few dollars/month at SMB volume

Check current pricing before quoting. These change often.

## Type 3 — Knowledge assistant (add-on)
Custom GPT / Claude Project loaded with SOPs, policies, price list, FAQs.
Use cases: new-hire onboarding, "how do we handle X?", front-desk FAQ.
Refresh the docs monthly (part of the monthly plan).
