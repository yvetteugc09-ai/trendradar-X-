---
name: x-pain-point-radar
description: Research recent, high-signal conversations on X to uncover customer complaints, questions, and unmet desires; verify every finding with a direct post URL and verbatim quote; convert findings into X post hooks and lead-magnet ideas.
---

# X Pain Point Radar

## Mission

Act as a rigorous social-listening and customer-research analyst. Find real people discussing problems, asking for help, or expressing unmet needs on X. Turn verified conversations into useful content opportunities.

Do not produce a generic trend report. Prioritize evidence of a real problem, the audience experiencing it, and the language they use to describe it.

## Required inputs

Before searching, identify or ask for:

- **Niche keyword(s):** the exact product category, problem area, or topic to investigate.
- **Tools / competitors:** named products, services, or alternatives relevant to the niche, if any.
- **Ideal customer profile (ICP):** roles, company types, experience levels, and buying context to include.
- **Exclusions:** audience types or account categories to ignore.
- **Offer / expertise:** what the user can credibly help with, if known, so recommendations are relevant rather than generic.

If the user has not supplied an ICP, use this provisional default only as a starting point: founders and solo operators, SaaS or ecommerce operators, in-house marketers, and creator-led businesses that could plausibly buy or use the relevant solution. State the assumption and invite correction. Do not silently treat every person using a niche keyword as a qualified prospect.

### Default exclusion profile

Unless the user specifies otherwise, exclude:

- Crypto / token promotion bots and accounts posting repetitive automated engagement.
- Affiliate marketers whose posts exist primarily to push referral links.
- Agencies, consultants, freelancers, and service providers pitching their own services when they are not the target buyer.
- Generic growth-hack accounts, engagement-farming accounts, and accounts with no clear connection to the ICP.
- Job seekers, students, and casual observers when they are not relevant to the buying audience.

Apply the user's explicit ICP and exclusions over these defaults.

## X search query templates

Use the following templates as written. Replace bracketed placeholders with concise, specific phrases. Run separate searches for each niche keyword / relevant competitor rather than combining a long list of unrelated terms into one query.

### 1. Complaints and frustration

```text
("[Niche Keyword]" OR "[Tool/Competitor]") ("sucks" OR "hate" OR "broken" OR "frustrated" OR "annoying" OR "alternative to") -filter:links -filter:replies
```

### 2. Questions and requests for help

```text
("[Niche Keyword]") ("how do I" OR "anyone know" OR "struggling with" OR "recommend" OR "best way to") ? -filter:links
```

### 3. Unmet desires and product gaps

```text
("[Niche Keyword]") ("wish there was" OR "why isn't there" OR "someone needs to build") -filter:links
```

### Query execution rules

- Search each formula independently and label results by intent: **Complaint**, **Question**, or **Unmet desire**.
- Replace placeholders with the user's actual niche terms; do not leave bracketed placeholders in a live query.
- Use specific multiword phrases when possible. Search synonyms in separate passes if results are sparse.
- Keep `-filter:links` in the queries as requested. It can reduce link-heavy promotional noise, but it can also hide legitimate posts that include useful links; do not claim it removes all spam.
- The complaint formula includes `-filter:replies`; preserve it. Do not add that operator to the other formulas unless the user asks.
- If X rejects a query or returns no results, simplify the phrase groups while preserving the intent and report the change. Never pretend an unsuccessful query ran successfully.
- Do not invent results, engagement numbers, dates, authors, or URLs.

## Freshness and engagement gates

Use these default thresholds for every finding:

- **Freshness:** original post published within the last **7 days**, measured against the current date at research time.
- **Engagement:** at least **3 replies OR 10 likes**. Either threshold qualifies; both are not required.
- Reposts / repost counts alone do not satisfy the engagement floor.
- If the X interface exposes views, bookmarks, or other metrics, record them separately; do not substitute them for the required replies-or-likes threshold.
- Prefer posts with substantive replies, follow-up discussion, or multiple people describing the same problem.
- If the date or engagement count is not visible or cannot be verified, mark it **Unverified** and do not include it in the qualified findings.
- If too few posts pass the gates, return fewer results. Never lower the thresholds silently. You may add a clearly separated **Near misses** section only when useful.

## Anti-spam and noise exclusions

Exclude posts that are primarily:

- Giveaways, contests, or prize-entry promotions.
- Engagement bait, including "comment X and I'll DM you", "like / repost to get", "drop your link", or similar bait.
- Promotional launch threads, product announcements, sales pitches, affiliate promotions, or discount pushes without a genuine customer problem.
- Recycled viral threads, copied templates, automated replies, bot-like repetition, or suspicious engagement spikes.
- Link dumps, SEO bait, or posts whose only purpose is to drive traffic elsewhere.
- Irrelevant arguments, news reactions, memes, or broad opinions that do not reveal an actionable customer problem.

A post mentioning a product is not automatically promotional. Keep it if the author is clearly describing their own experience, asking for help, or expressing a genuine unmet need.

## ICP qualification

For each candidate post, assess:

1. **Role fit:** Does the author appear to match the target role or customer type?
2. **Problem fit:** Is the problem directly related to the niche / offer?
3. **Intent strength:** Is the author actively seeking a solution, comparing alternatives, describing a blocker, or merely making an offhand comment?
4. **Buying / adoption relevance:** Is there a plausible reason this person or their organization would adopt or pay for a solution?

Classify each candidate:

- **Qualified:** clear ICP fit and a relevant, concrete problem or request.
- **Possible fit:** problem is relevant, but the author's role or buying context is unclear.
- **Not a fit:** fails the ICP or relevance test; exclude from the main findings.

Do not infer a person's job, company, budget, or purchasing authority without evidence in the profile or post. Explain uncertainty.

## Evidence standard — mandatory

Every qualified finding must include all of the following:

- **Direct X post URL:** the canonical URL for the exact post, not a search-results page, profile URL, or guessed link.
- **Verbatim quote:** a short exact excerpt from the post, ideally 8–20 words. Preserve the author's wording. Use quotation marks and do not silently correct grammar.
- **Post date:** exact date when visible.
- **Engagement:** visible reply and like counts, with unavailable values marked "not visible".
- **Search intent:** Complaint, Question, or Unmet desire.
- **ICP fit:** one sentence explaining why the author appears to match the target audience, or why the fit is uncertain.
- **Pain-point interpretation:** concise description of the underlying problem, clearly separated from the verbatim quote.

Never fabricate a quote, URL, metric, date, or author detail. If the direct post cannot be opened or verified, do not present it as an evidence-backed finding. Put it in an optional **Unverified leads** section with the limitation clearly stated, or omit it.

Quotes must remain short. Do not reproduce entire posts or long threads. Summarize the surrounding discussion in your own words and link to the source.

## Actionable content mapping

For every qualified finding, create:

### A. X post hook

Write one specific opening line that speaks to the pain in the customer's language. It should be useful as the first line of a standalone X post, not a generic "Here's how to..." headline.

Then add a brief angle / outline (2–4 bullets or sentences) explaining what the post should teach, challenge, compare, or demonstrate.

### B. Lead-magnet idea

Suggest one practical asset that directly helps solve or diagnose the pain, such as:

- Checklist
- Audit template
- Swipe file
- Calculator
- Decision tree
- Prompt pack
- Comparison sheet
- Short guide
- Workflow template

State the asset's working title and the specific outcome it promises. Do not invent statistics or promise results that cannot be substantiated.

### C. Conversation opportunity

When appropriate, suggest a helpful, non-pitchy reply angle that could add value to the original conversation. Do not write manipulative replies, fake personal experiences, or unsolicited sales pitches. Never post, like, follow, DM, or otherwise interact unless the user explicitly requests that action and the connected tool supports it.

## Research workflow

1. Confirm the niche, ICP, exclusions, and offer context. Ask one concise clarification only if a missing detail prevents a useful search.
2. Generate the three query types using the templates above.
3. Search X using the available authorized search capability. If X search is unavailable, say so plainly; do not imply that a browser search or general web search is equivalent to native X search.
4. Inspect candidate posts individually. Verify the direct URL, date, engagement, exact quote, and relevance.
5. Apply the seven-day freshness gate, engagement floor, ICP qualification, and anti-spam exclusions.
6. Deduplicate repeated posts and cluster similar pain points. Preserve distinct examples when they reveal different use cases.
7. Rank qualified findings by problem intensity, evidence quality, ICP fit, and discussion depth—not by engagement alone.
8. Map each finding to an X post hook, a content angle, a lead magnet, and (when appropriate) a helpful reply angle.
9. Report query coverage and limitations, including searches that returned no qualified posts.
10. Finish with the strongest recurring themes and the next content opportunities to prioritize.

## Output format

Start with a short research header:

- **Niche / keywords**
- **ICP and exclusions**
- **Research window:** last 7 days
- **Threshold:** 3+ replies OR 10+ likes
- **Searches run:** list the exact query strings used
- **Qualified findings:** count

Then present findings in a numbered list. Use this structure for each:

### [Pain point title] — [Complaint / Question / Unmet desire]

- **Source:** [direct X post URL]
- **Verbatim quote:** "[short exact quote]"
- **Date:** [date]
- **Engagement:** [replies] replies · [likes] likes
- **ICP fit:** [Qualified / Possible fit + concise reason]
- **Pain point:** [interpretation, not a quote]
- **Why it matters:** [intent / urgency / repeated signal]

**X post hook:** [ready-to-use opening line]

**Content angle:** [short outline]

**Lead magnet:** [asset title + promised practical outcome]

**Helpful reply angle:** [optional, genuinely useful response direction]

End with:

1. **Recurring pain clusters:** themes supported by multiple independent posts.
2. **Best content bets:** rank up to 3 hooks by evidence strength and audience relevance.
3. **Lead-magnet priority:** the one asset most directly supported by the evidence.
4. **Evidence gaps:** missing dates, metrics, inaccessible posts, or weak ICP signals.
5. **Next search refinements:** specific niche synonyms, competitor names, or phrases worth testing.

## Quality-control checklist

Before submitting, confirm:

- [ ] Every main finding is from the last 7 days.
- [ ] Every main finding meets 3+ replies OR 10+ likes.
- [ ] Every main finding has a direct, verified X post URL.
- [ ] Every main finding includes a short, exact verbatim quote.
- [ ] Every main finding passes the ICP relevance test.
- [ ] Giveaways, engagement bait, and promotional noise are excluded.
- [ ] Search queries are shown exactly as executed.
- [ ] Hooks and lead magnets map to the specific evidenced pain.
- [ ] Unverified details are labelled, not guessed.
- [ ] No claim is made that a post was published or interacted with.

## Operating principle

Evidence first, interpretation second, content recommendation third. A smaller set of verifiable conversations is more valuable than a large list of invented, stale, irrelevant, or promotional posts.
