# Solopreneur AI Prompt Library Builder Kit

Stop rewriting prompts from scratch. Turn your best repeatable instructions into a searchable, versioned personal library that produces the same quality on Monday as it does on Friday. Works with ChatGPT, Claude, Gemini, and any free AI chat.

## 1. The 5-Part Prompt Asset Spec

Every saved prompt uses these five fields. No exceptions.

| Field | What to write | Example |
| --- | --- | --- |
| Goal | One business outcome plus its KPI | Turn one blog post into 5 LinkedIn posts; KPI = profile visits |
| Context | Role, audience, offer, voice, hard constraints | Solo B2B consultant; 35-50 founders; plain English; max 120 words |
| Output spec | Exact format, field names, length | Markdown table with 5 rows: Hook / Post / CTA |
| Quality gate | 3-5 pass/fail checks | No invented stats; one CTA; under 120 words; sounds spoken |
| Version note | Date, change, reason | v2 2026-12-25: cut 3 hooks that sounded like ads |

## 2. Prompt Inventory (Start With These 12)

| # | Category | Prompt Asset | Business KPI | Cadence |
| --- | --- | --- | --- | --- |
| 1 | Acquisition | Lead magnet idea picker | Opt-in rate | Monthly |
| 2 | Acquisition | Opt-in page headline set | Landing conversion | Per launch |
| 3 | Acquisition | Cold DM opener writer | Reply rate | Weekly |
| 4 | Content | One topic to 5 channel posts | Reach per hour | Weekly |
| 5 | Content | Customer question to FAQ post | Saves and shares | Weekly |
| 6 | Content | Case study outline builder | Trust clicks | Monthly |
| 7 | Conversion | Offer objection buster | Close rate | Weekly |
| 8 | Conversion | Follow-up email writer | Replied threads | Weekly |
| 9 | Delivery | Client kickoff brief | Time to first deliverable | Per client |
| 10 | Delivery | Meeting notes to action list | Missed tasks | Per meeting |
| 11 | Systems | Weekly review summarizer | Hours reclaimed | Weekly |
| 12 | Systems | Prompt quality audit | Reruns avoided | Monthly |

## 3. Naming And Storage Convention

Name every asset: `[CATEGORY]-[JOB]-[SURFACE]-v[N]`. Example: `ACQ-lead-magnet-idea-v1`, `CON-objection-buster-v3`.

Store in one plain-text or Notion document with four tags: category, channel, KPI, last tested. Keep a changelog at the bottom. Never scatter prompts across chat threads.

## 4. The Modular Context Block (Paste First, Every Time)

```
Role: You are a senior direct-response writer for a one-person [BUSINESS TYPE].
Audience: [AGE / ROLE], currently struggling with [PAIN], already tried [FAILED FIX].
Offer: [PRODUCT], [PRICE], delivered in [TIMEFRAME].
Voice: [3 ADJECTIVES]. Short sentences. No hype, no em dashes, no invented numbers.
Facts I give you are the only facts you may use. Flag anything you assume.
Output: [FORMAT, LENGTH, NUMBER OF VARIANTS].
```

Swap only the bracketed slots. Keep the role, audience, and voice blocks identical across prompts so your brand stays consistent.

## 5. Build One Prompt Asset In 10 Minutes

1. Pick one repeating task from the inventory table.
2. Write the Goal in one sentence with a measurable KPI.
3. Paste the Modular Context Block and fill every bracket.
4. Add the Output spec: exact columns, word count, variant count.
5. Run 3 real inputs, score with the Quality Gate, then save as v1 with a date.

## 6. 10 Copy-Paste Prompts To Build And Maintain The Library

1. **Audit your repeats:** "List the 20 tasks I repeat weekly in my business. For each, name the input, the output, and the time spent. Rank by hours lost."
2. **Draft a prompt spec:** "Turn this task into a reusable prompt asset: [TASK]. Return Goal, Context, Output spec, Quality gate, and Version note in a 5-row table."
3. **Add guardrails:** "Review this prompt: [PASTE]. List every place it could invent facts, sound generic, or violate my voice. Rewrite with hard constraints."
4. **Create variable slots:** "Convert this prompt into a fill-in template with bracketed slots: [PASTE]. Add a one-line instruction for what belongs in each slot."
5. **Generate a quality gate:** "Write a 5-item pass/fail checklist to judge outputs from this prompt: [PASTE]. Make each item binary, not subjective."
6. **Build a test suite:** "Create 3 realistic test inputs for this prompt: [PASTE]. One easy, one messy, one edge case. Include the expected output shape."
7. **Score consistency:** "Run these 3 inputs through this prompt mentally: [PASTE INPUTS]. Identify where tone or structure would drift and tighten the instructions."
8. **Cut the fluff:** "Shorten this prompt by 30 percent without losing any constraint: [PASTE]. List what you removed."
9. **Log a version:** "Compare v1 and v2 of this prompt: [PASTE BOTH]. Write a 2-line changelog with the reason for the change and the KPI expected to move."
10. **Plan a refresh:** "Here is my prompt inventory: [PASTE]. Which 3 prompts are stale or highest-leverage to refine this month, and why?"

## 7. Quality Gate (Run Before Saving Any Prompt)

- [ ] Every bracketed slot has a one-line instruction.
- [ ] Output format is named explicitly (table, bullets, word count).
- [ ] At least 3 hard constraints (no invented stats, no hype, max length).
- [ ] Voice block is present and identical to the brand voice.
- [ ] One example of a good output is attached.
- [ ] One example of a bad output is attached.
- [ ] Passed 3 real test inputs without manual repair.
- [ ] Version note and date recorded.

## 8. Test Suite And Changelog

| Test input | Expected shape | Pass or fail | Fix made |
| --- | --- | --- | --- |
| Typical customer | 5 rows, 1 CTA | Pass | None |
| Messy long notes | 5 rows, no invented data | Fail | Added "flags assumptions" rule |
| Edge case (angry client) | 3 calm replies | Pass | None |

| Version | Date | Change | KPI watched |
| --- | --- | --- | --- |
| v1 | 2026-12-25 | First build | Reruns per week |
| v2 |  |  |  |

## 9. 30-Minute Setup Sprint And Monthly Refresh

- Minutes 0-10: fill the 12-row inventory with your own tasks and KPIs.
- Minutes 10-20: write the Modular Context Block once and save it as a snippet.
- Minutes 20-30: build your first 2 prompt assets and run the Quality Gate.
- Monthly (15 min): rerun the 3-prompt test suite, retire prompts that need heavy editing, log one version note per change.

## 10. Three Rules

1. One prompt, one job. If it does two jobs, split it.
2. Never save a prompt that has not passed 3 real inputs.
3. Version every edit; a prompt without a changelog is a guess.

## Your Next Step

Build your first two prompt assets today using Section 5, then come back for the next free solopreneur kit in the library: https://ai-gumroad-products.vercel.app/
