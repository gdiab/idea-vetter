---
name: idea-vetter
description: |
  Vet app, product, or startup ideas with structured competitive research,
  tech feasibility analysis, unit economics, legal risk, and market signal.
  Delivers an honest Go/Caution/Pass verdict.

  USE THIS SKILL FOR:
  - "vet this app idea"
  - "is this a good product idea"
  - "analyze this startup concept"
  - "should we build this"
  - "research if anyone is doing X"
  - "is there a market for X"
  - "how feasible is building X"
  - friend/colleague shared an app idea and wants honest feedback

  NOT FOR:
  - Analyzing an existing established business (use competitive-analysis)
  - Market sizing for investment (use market-research)
  - SEO or content strategy
version: 1.0.0
metadata:
  openclaw:
    emoji: "🔍"
    requires:
      bins: []
    os: ["linux", "darwin", "win32"]
---

# Idea Vetter

Structured framework for vetting app, product, and startup ideas. Designed
to cut through hype and deliver honest, research-backed assessments.

## Philosophy

Most idea feedback is either "great idea!" sycophancy or uninformed gut
reaction. This skill replaces both with structured research across six
dimensions, then synthesizes an honest verdict.

**Core principle: Be honest, not encouraging.** A $0 verdict that saves
someone 6 months of wasted effort is more valuable than cheerful validation
that leads to a failed product.

---

## How to Use

When the user shares an idea (or a ChatGPT/Claude conversation about one),
follow the research framework below. You can run this yourself or spawn a
sub-agent with these instructions for deeper parallel research.

### Quick Mode (< 2 min, inline)
For casual "is this worth exploring?" questions — run a fast pass through
Sections 1-3 only, skip deep dives, give a preliminary verdict.

### Full Mode (sub-agent, 3-5 min)
For serious vetting — spawn a sub-agent with the full research task below.
Use when the user says "research this" or "do a deep dive" or the idea has
real potential worth investigating properly.

---

## Research Framework

### Section 1: Direct Competitor Search
**Goal:** Find anyone doing exactly this thing.

Search patterns (run all):
1. `"[core concept]" app OR product OR startup 2024 2025 2026`
2. `"[core concept]" site:producthunt.com`
3. `"[core concept]" site:ycombinator.com`
4. Check **App Store** and **Play Store** — search the concept keywords
   - Use: `https://apps.apple.com/search?term=[keywords]`
   - Use: web search `site:play.google.com "[concept keywords]"`
5. `"[exact product description]" launch OR beta OR waitlist`

**Output:** List of direct competitors with name, URL, what they do,
and how close they are to the proposed idea.

### Section 2: Adjacent & Partial Competitors
**Goal:** Find companies doing pieces of this or solving the same problem differently.

Search patterns:
1. `[problem being solved] alternatives OR tools OR apps`
2. `[target audience] + [pain point] solution`
3. Check G2, Capterra, or AlternativeTo for the category

**Output:** Map of the competitive landscape — who does what, gaps nobody fills.

### Section 3: Tech Feasibility
**Goal:** Can this actually be built? What's hard?

Research:
1. Identify the 3-5 core technical components
2. For each: search `[component] API OR SDK OR open source 2025 2026`
3. Rate each component: ✅ Solved / ⚠️ Possible but hard / ❌ Not yet feasible
4. Identify the **single hardest technical challenge** — this is usually the real risk

**Output:** Tech stack assessment with per-component feasibility ratings.

### Section 4: Unit Economics
**Goal:** Will this make money or burn it?

Research:
1. Estimate cost per unit/transaction/generation using real API pricing
2. Compare to proposed or comparable pricing
3. Calculate gross margin
4. Identify if margins improve or degrade at scale
5. Check: would a user actually pay this much for this value?

**Red flags:**
- Cost per unit > sale price (negative margin)
- Margin < 30% (unsustainable for most startups)
- "We'll make it up on volume" with no path to lower costs
- Comparable free alternatives exist

**Output:** Cost breakdown, margin analysis, pricing reality check.

### Section 5: Legal & Regulatory Risk
**Goal:** Are there legal landmines?

Check for:
1. Industry-specific regulations (healthcare, finance, children, etc.)
2. Data privacy requirements (HIPAA, GDPR, CCPA, COPPA)
3. IP / deepfake / content moderation laws if AI-generated content
4. Platform policies (App Store, Play Store review guidelines)
5. Licensing requirements

**Output:** Risk summary with severity ratings.

### Section 6: Market Signal
**Goal:** Do real people actually want this?

Search patterns:
1. Search **Reddit** for the pain point: `site:reddit.com "[pain point]" OR "[desired solution]"`
   - Or use the reddit-research skill if available
2. Search **Hacker News** for discussions: use hackernews skill or `site:news.ycombinator.com "[concept]"`
3. Search **Twitter/X** for complaints or wishlists about the problem
4. Google Trends for the problem/solution keywords
5. Check if anyone is asking for this in forums, communities, or app review complaints

**Output:** Evidence of demand (or lack thereof) with links/quotes.

---

## Synthesis & Verdict

After completing the research sections, synthesize into:

### 1. One-Paragraph Summary
What the idea is, who it's for, and the core value proposition in plain language.

### 2. Scorecard

| Dimension | Rating | Notes |
|-----------|--------|-------|
| Competition | 🟢🟡🔴 | How crowded is the space? |
| Tech Feasibility | 🟢🟡🔴 | Can it be built today? |
| Unit Economics | 🟢🟡🔴 | Will it make money? |
| Legal Risk | 🟢🟡🔴 | Any regulatory landmines? |
| Market Demand | 🟢🟡🔴 | Do people actually want this? |
| Timing | 🟢🟡🔴 | Is the market ready now? |

### 3. Verdict: GO / CAUTION / PASS

- **GO** — Strong across most dimensions. Worth building an MVP.
- **CAUTION** — Interesting but significant risks. Proceed with specific mitigations.
- **PASS** — Fundamental blockers (bad economics, saturated market, tech not ready).

### 4. If CAUTION or GO: Recommended MVP
- What's the smallest thing you could build to test this?
- Estimated timeline for a scrappy MVP
- What to validate first before going deeper

### 5. Honest Take
A few sentences of unfiltered opinion. What ChatGPT/Claude would say
vs. what a brutally honest advisor would say. Call out any hype that
was in the original pitch.

---

## Sub-Agent Task Template

When spawning a sub-agent for Full Mode, use this as the task prompt
(fill in the bracketed sections):

```
Research and vet this product/app idea:

[PASTE THE IDEA DESCRIPTION HERE]

Follow the idea-vetter research framework:
1. Direct competitor search (including App Store and Product Hunt)
2. Adjacent/partial competitors
3. Tech feasibility (rate each component ✅/⚠️/❌)
4. Unit economics (real API costs, margin analysis)
5. Legal/regulatory risk
6. Market signal (Reddit, HN, Twitter, forums)

Then synthesize:
- One-paragraph summary
- Scorecard (Competition, Tech, Economics, Legal, Demand, Timing)
- Verdict: GO / CAUTION / PASS
- If GO/CAUTION: recommended MVP approach with realistic timeline
- Honest take (cut through any hype in the original pitch)

Use web_search, web_fetch, and any available research skills (hackernews, reddit-research).
Be thorough but concise. Be honest — if it's already been done, say so.
If the tech isn't ready, say that too. No sycophancy.
```

---

## Output Formatting

- Use the scorecard table format for the verdict
- Bold the final verdict (GO/CAUTION/PASS)
- Keep the report under 2000 words — dense and actionable, not exhaustive
- If sending via messaging (Telegram/WhatsApp): use bold and bullets, no markdown tables
- Include source URLs for key claims

---

## Anti-Patterns to Watch For

These are red flags in the original idea pitch that deserve extra scrutiny:

1. **"Nobody is doing this"** — Almost never true. Search harder.
2. **"3-6 week MVP"** for a multi-API orchestration pipeline — Probably 3-6 months.
3. **"$3 per unit cost"** without doing the actual API math — Do the math.
4. **"Very high viral potential"** — Viral requires the output to be *good enough to share*.
5. **"Just orchestrate APIs"** — Integration is always harder than it sounds.
6. **AI-generated cost estimates** — ChatGPT consistently underestimates API costs. Always verify.
7. **Revenue projections without churn** — Subscription businesses live and die on retention.
