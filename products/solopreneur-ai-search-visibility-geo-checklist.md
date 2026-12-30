# The Solopreneur's AI Search Visibility (GEO) Checklist

Your next customer no longer scrolls ten blue links. They ask ChatGPT, Perplexity, or Google's AI Overview: *"What's the best tool for X?"* and buy from whichever 2-4 sources the answer cites. This checklist turns your site into one of them, in one afternoon, without writing a single new blog post.

---

## 1. How AI answers choose their sources

| Step | What the AI does | What it means for you |
|---|---|---|
| 1. Query | Breaks the question into intent + entities | Be explicit about **who you are, what you sell, who it's for** |
| 2. Retrieval | Pulls candidate pages from its index | Your page must be crawlable and in the sitemap |
| 3. Extraction | Reads clear facts, lists, tables, Q&A | Short answer-first blocks beat clever prose |
| 4. Synthesis | Cites 2-4 (ChatGPT) to 5-10 (Perplexity) sources | One page can win a slot if it is the easiest to quote |

---

## 2. The 12-point GEO checklist

| # | Check | Why AI cares | Pass test |
|---|---|---|---|
| 1 | **FAQ section** on every money page (5-8 Qs) | FAQ matches question-style queries; ChatGPT weights FAQ content heaviest | Each Q is an H3 phrased the way customers ask it |
| 2 | **Answer-first paragraphs** | Extraction picks self-contained sentences | First 40 words answer the question with no "it depends" |
| 3 | **Question-shaped H2s** | Headings are what the model reads first | At least half your H2s are real questions |
| 4 | **FAQPage / Article JSON-LD** | Structured data reduces ambiguity | Paste into Rich Results Test, zero errors |
| 5 | **AI crawlers allowed** | Blocked bot = invisible | robots.txt permits GPTBot, ChatGPT-User, PerplexityBot, ClaudeBot, OAI-SearchBot |
| 6 | **Sitemap with real `lastmod`** | Discoverability + freshness signal | Submitted in Search Console, no 404s or redirects |
| 7 | **Fresh `dateModified`** | Stale pages lose citations | Updated quarterly; year in the title ("2027") |
| 8 | **Clear entity definition** | Models need to know who you are | One sentence bio + same name/description on every profile |
| 9 | **Numbers and specifics** | Vague claims are not quotable | Prices, timelines, counts, versions stated plainly |
| 10 | **Tables and numbered steps** | The most copy-friendly format there is | Every how-to has a table or a numbered list |
| 11 | **Comparisons vs alternatives** | "X vs Y" and "best X" are the highest-intent queries | One honest comparison page naming competitors |
| 12 | **Primary-source citations** | Perplexity rewards pages that cite their claims | Link to 2-3 authoritative sources per key claim |

---

## 3. The 30-minute fix sprint

1. **Minutes 0-5:** run `site:yourdomain.com` in your head against your top 3 pages. Which one answers a buyer question in one sentence? Start there.
2. **Minutes 5-15:** add a 5-question FAQ block to that page. Use the exact words from your discovery calls.
3. **Minutes 15-20:** add FAQPage JSON-LD and bump `dateModified`.
4. **Minutes 20-25:** open robots.txt, unblock AI crawlers, resubmit your sitemap.
5. **Minutes 25-30:** ask ChatGPT and Perplexity your own buyer question. Note whether you appear, and which 3 sites did.

---

## 4. FAQ block template (copy, then fill)

**### What is [your offer]?**
[One sentence: category + who it's for + the outcome. No adjectives.]

**### How much does [your offer] cost?**
[Real starting price or range. "Contact us" is a non-answer that models skip.]

**### How long does [outcome] take?**
[Specific timeframe, plus what the customer must do to hit it.]

**### Who is [your offer] not for?**
[One honest disqualifier. It builds trust with models and humans.]

**### What makes [your offer] different from [alternative]?**
[One factual differentiator, no superlatives.]

Rule: 40-80 words per answer. Lead with the answer, then one supporting detail.

---

## 5. Copy-paste schema + crawler lines

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "How much does [your offer] cost?",
    "acceptedAnswer": { "@type": "Answer", "text": "[Your 40-80 word answer]" }
  }]
}
```

robots.txt (append):

```
User-agent: GPTBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: OAI-SearchBot
Allow: /
```

---

## 6. Ten copy-paste AI prompts

| # | Goal | Prompt |
|---|---|---|
| 1 | Buyer questions | "List 15 questions a [buyer role] would type into ChatGPT before hiring a [category] provider." |
| 2 | FAQ writer | "Write 6 FAQ answers for [page], 40-80 words each, answer-first, using these facts: [facts]." |
| 3 | Quotable rewrite | "Rewrite this paragraph so a single sentence answers the question with a number or timeframe: [text]." |
| 4 | Entity sentence | "Write a 25-word definition of [brand]: category, audience, outcome, no hype." |
| 5 | Comparison page | "Outline an honest '[you] vs [competitor]' page: 5 criteria, a table, and when they're the better choice." |
| 6 | Schema builder | "Generate FAQPage JSON-LD for these 5 Q&As: [paste]." |
| 7 | Crawler audit | "Given this robots.txt, list any AI crawlers blocked and the exact lines to fix: [paste]." |
| 8 | Freshness pass | "Suggest 5 concrete updates that would justify a new dateModified for this page: [text]." |
| 9 | Citation check | "Here is what ChatGPT answered to '[query]'. What did the cited pages include that mine doesn't? [paste]" |
| 10 | Title refresh | "Rewrite this title to include a specific number + the current year, under 60 characters: [title]." |

---

## 7. Monthly citation tracker

Run each of your 5 buyer questions through ChatGPT, Perplexity, and Google AI Overviews on the 1st of the month.

| Query | Platform | Cited? (Y/N) | Sources cited instead | Fix to try |
|---|---|---|---|---|
| Best [category] for [audience] | ChatGPT | | | |
| [Your brand] reviews | Perplexity | | | |
| [Your offer] vs [competitor] | AI Overviews | | | |
| How much does [category] cost | ChatGPT | | | |
| Is [category] worth it | Perplexity | | | |

Track the trend, not one day's answer. Citations shift weekly.

---

## 8. Three rules that keep it honest

1. **Never fake an answer to win a slot.** If you don't serve a segment, say so — models reward clarity, and the wrong lead wastes your time.
2. **One page, one question.** A page trying to answer everything gets cited for nothing.
3. **Update beats publish.** Refreshing an existing page that already ranks is faster than launching a new one.

---

## Get the full kit

This is the free checklist. The paid **AI Search Visibility Kit** adds 30 pre-written FAQ blocks by industry, a 12-page comparison-page template, a schema library, and a 90-day citation tracker. Reply "GEO" to the email that delivered this file for the launch code.
