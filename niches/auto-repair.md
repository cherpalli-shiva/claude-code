# Niche Pack — Auto Repair & Independent Dealerships

**Target:**
- ✅ **Independent auto repair shops** (general repair, brakes, tyres, transmission, collision/body shops): 3–25 staff
- ✅ **Independent used-car dealers** (20–150 cars on the lot)
- ⚠️ **Franchise dealerships** (Ford, Toyota, etc.): skip for now. Corporate IT, DMS lock-in (CDK, Reynolds) and long sales cycles.

## The pain
**Repair shops:**
- "Service advisors are on the phone all day explaining repairs."
- "Customers decline work and we never follow up."
- "We don't send service reminders consistently."
- "Bad reviews sit there unanswered."

**Used-car dealers:**
- "Leads from AutoTrader/Cars.com/Facebook go cold before we reply."
- "Writing listings for every car takes forever."
- "Salespeople don't follow up after the test drive."

## Their tools (ask on the call)
| Type | Common tools | AI hook |
|---|---|---|
| Shop management | Tekmetric, Shopmonkey, Mitchell 1, Shop-Ware, AutoLeap | Repair orders, declined work, service due (integrations vary: check Zapier/API; fallback is report export or email notifications) |
| Dealer CRM / DMS | DealerCenter, Frazer, DealerSocket, VinSolutions | Lead notifications (usually via email, which is easy to parse) |
| Lead sources | AutoTrader, Cars.com, CarGurus, Facebook Marketplace | Lead email → AI reply draft |
| Reviews | Google, Yelp, DealerRater | Reply drafts |

## Repair shop: 5 workflows
| # | Workflow | Role | Revenue angle |
|---|---|---|---|
| 1 | **Repair explainer:** tech notes → plain-English customer text/email ("Your brake pads are at 2mm, here's why it matters") | Service advisor | Higher approval on recommended work |
| 2 | **Declined-work follow-up** at 30/60/90 days, personalised | Service advisor | Recovers declined repairs (often the biggest hidden revenue in a shop) |
| 3 | **Service reminders** (oil change, inspection, seasonal tyre swap) from customer list | Front desk | Repeat visits |
| 4 | **Review requests + reply drafts** | Owner / front desk | Local ranking and trust |
| 5 | **Phone/FAQ script assistant:** answers "how much for…", "how long will…" using the shop's price list | Service advisor | Fewer interruptions, consistent answers |

## Used-car dealer: 5 workflows
| # | Workflow | Role | Revenue angle |
|---|---|---|---|
| 1 | **Instant lead reply** from AutoTrader/Cars.com/Facebook email → personalised draft + 2 test-drive slots | Sales | Speed to lead is often what decides who gets the sale |
| 2 | **Listing writer:** VIN/specs + photos → listing description for each platform | Lot manager | Hours saved per batch of cars |
| 3 | **Post-test-drive follow-up** sequence | Sales | More closes |
| 4 | **Facebook Marketplace posts** for new inventory | Sales / marketing | Free leads |
| 5 | **Review replies + monthly "past buyer" check-in** (service, trade-in, referrals) | Owner | Repeat and referral business |

## 3 demos to build first
**Repair shop Loom:**
1. Messy tech notes ("FL pads 2mm, rotors scored, rec replace both front, cust declined") → friendly customer text explaining it
2. Declined-work 60-day follow-up drafted from that repair order
3. 1★ review reply

**Dealer Loom:**
1. Paste a Cars.com lead email → reply with 2 test-drive times
2. Paste specs of a 2019 Camry → listing for AutoTrader + Facebook Marketplace
3. Show a Zapier flow: lead email arrives → draft created → SMS alert to salesperson

## Discovery questions
**Repair shop:**
- "Roughly how much recommended work gets declined each month?"
- "Do you follow up declined work? Who does it?"
- "Average repair order value?" ← **ROI**

**Dealer:**
- "How many leads a week? How fast do you reply now, honestly?"
- "How long does it take to list a new car?"
- "Average gross per car?" ← **ROI**

**ROI lines:**
- Shop: "If follow-ups recover just **3 declined jobs a month** at $[avg RO], that's $[X]/month."
- Dealer: "If faster replies sell **1 extra car a month** at $[gross], that's $[X]/month."

## Objections
| They say | You say |
|---|---|
| "My shop software already sends reminders." | "Good, I'll use what's there. Most shops don't follow up *declined* work, and that's where I start." |
| "Customers want to talk to a person." | "They still do. AI drafts the text, your advisor sends it. It just saves them 20 minutes of typing." |
| "I'm not paying for another subscription." | "It's a one-time setup on tools you mostly already have. Running costs are usually $50–100 a month." |
| "Too busy." | "I need 1 hour from you in week 1 and 1 hour of training in week 2. I handle the rest." |

## Outreach
**Best channels:** phone and walk-in (shop owners are often in the shop, not their inbox), then cold email. For dealers, Facebook and LinkedIn also work.
**Prospect list:**
- Shops: Google Maps "auto repair near [city]", ASE/AAA-approved shop directories
- Dealers: CarGurus/AutoTrader dealer pages, Google Maps "used car dealer [city]"

**Personalisation hook:**
- Shop: unanswered reviews, or a review mentioning "didn't explain the repair"
- Dealer: **secret-shop them.** Submit an enquiry on one of their cars and time the reply. "I enquired about your [car] on Tuesday and got a reply 26 hours later" is a very strong opener. Only do this honestly as a real enquiry, and tell them it was you.

**Cold email (shop):**
> **Subject:** declined work at [Shop]
>
> Hi [Name], quick question: when a customer declines recommended work, does anyone follow up 30 or 60 days later?
>
> I set up AI for independent shops that drafts those follow-ups, explains repairs in plain English for your advisors, and replies to reviews. Your team approves everything.
>
> 3-min demo: [Loom]
>
> Worth 15 minutes?

**Cold email (dealer):**
> **Subject:** your [Car] listing
>
> Hi [Name], I enquired about your [Car] on [day] and heard back [X hours] later. Most buyers have contacted 3 other dealers by then.
>
> I set up AI that drafts a reply to every AutoTrader/Cars.com/Facebook lead within minutes and writes your listings. Your salespeople just hit send.
>
> 3-min demo: [Loom]. Open to a quick call?

**Timing:** Shops are quiet 2–4pm on weekdays. Avoid Monday mornings and Saturdays. Dealers are quiet on weekday mornings.

## Pricing note
- Repair shops: lead with Starter ($1,500): repair explainer + declined-work follow-up + training
- Dealers: Growth ($3,500) is realistic because one extra car sold covers it
