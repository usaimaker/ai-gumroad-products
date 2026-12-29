# Solopreneur AI Sales Pipeline & CRM Blueprint

A one-tab CRM you can build in Google Sheets or Excel in 15 minutes, plus 10 copy-paste AI prompts to clean deals, write next steps, and rescue stalled opportunities. No monthly software bill.

## 1. Six Stages (one row = one deal)

| Stage | Entry rule (observable fact) | Win prob. | Time limit | Next action |
|---|---|---|---|---|
| New | Inquiry received, not qualified | 10% | 1 day | Reply within 1 business hour |
| Qualified | Need, budget range, timeline confirmed | 25% | 3 days | Book a 20-min call |
| Proposal | Written proposal or quote sent | 50% | 5 days | Book a walkthrough call |
| Negotiation | Price, scope, or terms discussed | 75% | 7 days | Send revised terms + decision date |
| Won | Signature, deposit, or written confirmation | 100% | - | Hand off + ask for review |
| Lost | Explicit no, or 3 unanswered follow-ups | 0% | - | Log reason, set recontact date |

Tie probability to stage, never to mood. After 20 closed deals, replace defaults with your real stage conversion rates.

## 2. Exact Columns (Deals tab, row 1 = header)

| Col | Header | Fill rule | Example |
|---|---|---|---|
| A | Contact | Person name | Maria L. |
| B | Company | Account | Bright Dental |
| C | Source | Referral / LinkedIn / form / DM | Referral |
| D | Stage | Dropdown from table 1 | Proposal |
| E | Value | Full contract value, one currency | 4500 |
| F | Probability | Auto from stage | 0.5 |
| G | Weighted | =E2*F2 | 2250 |
| H | Last Contact | Date | 2026-12-26 |
| I | Next Action | One verb + deliverable | Send revised 2-page scope |
| J | Due Date | Hard date, never blank | 2026-12-31 |
| K | Stage Since | Date entered this stage | 2026-12-24 |
| L | Flag | =IF(OR(D2="Won",D2="Lost"),"Closed",IF(J2<TODAY(),"OVERDUE",IF(TODAY()-K2>14,"STALE","OK"))) | OK |
| M | Lost Reason | Dropdown: price / timing / fit / competitor / no reply | - |

Freeze row 1. Add dropdowns on C, D, M. Conditional formatting: OVERDUE red, STALE amber, Won green.

## 3. Four Dashboard Formulas

| Metric | Formula | Use |
|---|---|---|
| Weighted forecast | =SUMPRODUCT(E2:E100,F2:F100) | Realistic revenue, not wishful thinking |
| Open pipeline | =SUMIFS(E2:E100,D2:D100,"<>Won",D2:D100,"<>Lost") | Total live value |
| Deals in a stage | =COUNTIF(D2:D100,"Proposal") | Spot bottlenecks |
| Win rate | =COUNTIF(D2:D100,"Won")/(COUNTIF(D2:D100,"Won")+COUNTIF(D2:D100,"Lost")) | Closed deals only |

## 4. 15-Minute Monday Review

| Min | Action | Rule |
|---|---|---|
| 0-3 | Sort by Flag, work OVERDUE first | Send the promised action today or close the deal |
| 3-7 | Check Next Action + Due Date on every open row | Blank = dead; add a dated step or mark Lost |
| 7-11 | Compare weighted forecast to monthly target | Gap over 25%? Start 3 new qualified conversations |
| 11-15 | Rank by Value x Probability | Block calendar time for the top 3 only |

## 5. 10 Copy-Paste AI Prompts

Paste the relevant deal row or email thread inside the brackets.

| # | Job | Prompt |
|---|---|---|
| 1 | Classify stage | "From this thread [paste], pick one stage: New, Qualified, Proposal, Negotiation, Won, Lost. Quote the exact line that proves it." |
| 2 | Write next action | "Offer: [offer], stage: [stage], last message: [paste]. Write one concrete next action under 12 words with a due date 2 business days out." |
| 3 | Rescue stale deal | "Write a 4-line re-engagement email to [contact], silent 18 days after [proposal]. No guilt, no discount, one clear question, subject under 40 chars." |
| 4 | Proposal follow-up | "Draft a 5-line follow-up 3 days after sending [proposal]. Restate the outcome they want, ask one decision question, offer two call slots." |
| 5 | Qualification gaps | "Against [thread], check need, budget, timeline, decision-maker. Output the missing fields as 4 short call questions." |
| 6 | Code lost reason | "From [last 3 messages], pick one lost reason: price, timing, fit, competitor, no reply. Give one line of evidence." |
| 7 | Forecast sanity check | "Open deals: [paste 5 rows of stage, value, probability]. Flag the 2 most likely to slip and why in one sentence each." |
| 8 | Monday briefing | "Turn these 6 pipeline rows [paste] into 5 bullets: overdue, stale, highest-leverage, revenue at risk, single priority." |
| 9 | Referral ask | "Write a 3-line post-delivery message asking [contact] for one referral tied to [outcome], with zero pressure." |
| 10 | Clean deal notes | "Rewrite these 12 deal notes [paste] as 8-word next actions starting with a verb. Mark any that should close Lost." |

## 6. Three Rules That Keep It Alive

1. No next action, no due date, no deal.
2. Update the sheet the day you send a proposal or get a reply, not on Friday.
3. Close Lost deals instead of deleting them. Lost reasons are your cheapest market research.

## Get the Full Pack

Want a ready-to-import CSV header row, a one-page stage rule card, and 20 more AI prompts? Grab the companion template at [your-link] and put every deal to work this week.
