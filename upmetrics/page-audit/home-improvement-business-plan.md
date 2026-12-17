# SEO Page Audit — Home Improvement / Remodeling Business Plan

**Page:** [https://upmetrics.co/template/home-improvement-business-plan](https://upmetrics.co/template/home-improvement-business-plan)
**Requested primary keyword:** residential remodeling business plan
**Recommended primary keyword (after research):** home remodeling business plan, co-primary **home improvement business plan** (see §3A)
**Audit date:** 2026-12-17 · **GSC window:** 2026-06-17 → 2026-12-14 (US) · **Brand:** Upmetrics

---

## 1. Executive Dashboard

### Page Snapshot

| Metric | Value |
|--------|-------|
| URL | [https://upmetrics.co/template/home-improvement-business-plan](https://upmetrics.co/template/home-improvement-business-plan) |
| Primary Keyword | home remodeling business plan (requested: "residential remodeling business plan", which has no measurable volume) |
| Primary KW — US Search Volume | 150/mo for "home remodeling business plan" + 150/mo for "remodeling business plan" (Ahrefs). Co-primary "home improvement business plan": 80/mo. "residential remodeling business plan": not tracked (≈0) |
| Primary KW — Current Position | home remodeling business plan: 20.4 · remodeling business plan: 22.0 · home improvement business plan: **5.9 (4.7 in the last 90 days)** (GSC, US) |
| Primary KW — Keyword Difficulty | KD 0 for remodeling business plan and home improvement business plan (Ahrefs) |
| Title Tag | "Home Improvement Business Plan [Free Template - 2026]" (53 chars) |
| Meta Description | "Discover the key elements to include in your home improvement business plan. Our guide offers practical advice, templates, and examples to help you write your own." (163 chars) |
| H1 | Home Improvement Business Plan |
| Word Count (article body only) | 2,343 |
| Internal Links (in-content vs. nav/footer) | 2 in-content editorial links (market analysis, appendix) + template/CTA links · 101 total incl. nav/footer |
| External Links | 1 in-content citation (Zippia) + 4 social profile links |
| Content Images (with alt / without alt) | 1 / 0 — the only image is a CTA graphic with alt "CTA Blue" |
| Schema Markup | Yes: Article, WebPage, ImageObject, BreadcrumbList, WebSite, Organization, Person, HowTo, FAQPage |
| Canonical Tag | Self-referencing ✅ |
| Page Type | Template (sample business plan + how-to-write guide) |
| Content Freshness | No visible date on page · dateModified in meta: 2026-09-30 |
| Author Attribution | None visible (verified-facts: author_present = false) |
| Downloadable Templates/Freebies | Yes: Download Template, Home Improvement Business Plan PDF and Word (3 template links) |

### Top 3 Problems
1. **The page doesn't speak "remodeling".** The two biggest keywords in this cluster, "remodeling business plan" and "home remodeling business plan" (150/mo each, KD 0), sit at positions 20–22 and are **declining**: "remodeling business plan" fell from 102 to 44 impressions between the first and second half of the window. The words "remodeling" and "renovation" are absent from the title, H1 and every H2/H3.
2. **The content is a generic 9-section business-plan outline with no remodeling-specific substance.** There is no pricing/markup guidance, startup cost table, licensing/insurance/bonding, project types, lead generation or job-costing content. These are exactly what ranking competitors and the PAA ("How profitable is a remodeling business?", "What is the 30% rule in remodeling?", "What are the four types of remodeling?") reward. → §6
3. **Weak trust and freshness signals in a SERP where Google is citing fresh 2026 guides in the AI Overview.** There is no author and no visible date. The only stat is a Zippia link for a figure Harvard JCHS has since replaced, and the page has 0 live referring domains. → §7, §8

### Traffic Opportunity
> The cluster ("home improvement" + "remodeling" + "home remodeling" + "renovation" variants) is ≈470 US searches/mo at KD 0, with SERP competitors holding 0–3 referring domains. The page earned **1 click in 6 months** despite ranking ~5 for its head term. Moving the remodeling terms from ~21 into the top 5 and fixing the title/meta CTR could realistically yield **40–90 clicks/mo**. The page is also an AI Overview citation candidate for "remodeling business plan".

---

## 2. Master Action Table

SEO actions only. All content changes (new sections, rewrites, fixes) are in the **Content Update Brief (.docx)**.

| # | Priority | Category | Action | Assignee | Details | Section Ref |
|---|----------|----------|--------|----------|---------|-------------|
| 1 | P1 | Meta | Rewrite title tag to add "Remodeling" (59 chars) | Dev / SEO | Copy-paste: `Home Improvement & Remodeling Business Plan Template [2026]` | §3A, §5 |
| 2 | P1 | Meta | Rewrite meta description (159 chars) | Dev / SEO | Copy-paste: `Plan your home improvement or remodeling business with a free 2026 template: services, pricing and markup, startup costs, licensing, marketing, and financials.` | §5 |
| 3 | P1 | Technical | Show a visible "Last updated" date and a named author byline with a short bio | Dev | Page already outputs `Person` schema and dateModified (2026-09-30) but neither is visible. Render both in the template header so on-page and schema agree | §8 |
| 4 | P1 | Keyword | Do **not** change the URL slug | SEO | `/template/home-improvement-business-plan` ranks 4.7 (last 90 days) for its head term, with Google sitelinks to #executive-summary, #business-overview and #operations-plan. Target remodeling terms via title, H1 and body instead | §3A |
| 5 | P2 | Technical | Remove `rel="nofollow"` from the in-content internal PDF link | Dev | Anchor "download our home improvement business plan pdf" → `/templates/home-improvement-business-plan.pdf` is nofollow; the same PDF is followed elsewhere on the page | §7A |
| 6 | P2 | Technical | Fix the related-examples H2 rendering | Dev | H2 renders as "MoreConstruction, Architecture & Engineeringbusiness plan examples" (missing spaces). Template-level bug, likely on all sample-plan pages | §5 |
| 7 | P2 | Technical | Replace the HowTo schema with an accurate FAQPage plus Article `dateModified`/`author` | Dev | Google no longer shows HowTo rich results. Keep FAQPage and sync it with the new FAQ set in the brief | §5 |
| 8 | P2 | Internal Link | Add 3 contextual links **to** this page from sibling trade templates | SEO Team | Anchor "home improvement and remodeling business plan" from general contractor, handyman and construction company templates (see §7C) | §7C |
| 9 | P2 | Image | Replace the decorative CTA alt "CTA Blue" with an empty alt, and add 1–2 real content images (sample plan page preview, startup cost table graphic) | Design / Dev | The remodeling SERP has an image pack; the target page has no content images | §4, §5 |
| 10 | P3 | Backlinks | Earn 3–5 referring domains via remodeling-industry resources | Link Builder | Competitors hold 0–3 RDs, so a handful of links is enough. Pitch the updated startup cost table to remodeling/trade publications and associations (NARI chapters, ProRemodeler contributor columns) | §7E |

**Title & Meta Copy (ready to copy-paste):**
```
Title Tag (NEW): Home Improvement & Remodeling Business Plan Template [2026] (59 chars)
Title Tag (OLD): Home Improvement Business Plan [Free Template - 2026] (53 chars)
Meta Description (NEW): Plan your home improvement or remodeling business with a free 2026 template: services, pricing and markup, startup costs, licensing, marketing, and financials. (159 chars)
Meta Description (OLD): Discover the key elements to include in your home improvement business plan. Our guide offers practical advice, templates, and examples to help you write your own. (163 chars)
```

---

## 3. Keyword & Ranking Analysis (US)

### 3A. Primary keyword decision: "residential remodeling business plan" vs "home improvement business plan"

| Keyword | US Vol (Ahrefs) | KD | GSC Impr (6mo) | GSC Pos | 90-day trend |
|---------|----------------|----|----------------|---------|--------------|
| residential remodeling business plan | **not tracked (≈0)** | — | **0** (no Upmetrics page gets impressions) | — | — |
| remodeling business plan | 150 | 0 | 146 | 22.0 | ↓ impr 102 → 44 |
| home remodeling business plan | 150 | — | 100 | 20.4 | ↓ impr 65 → 35 |
| home improvement business plan | 80 (TP 100) | 0 | 628 | 5.9 | ↑ impr 106 → 522, pos → 4.7 |
| home remodeling business plan pdf | 30 | 0 | 144 | 6.6 | → |
| home renovation business plan | 40 | — | 39 | 21.2 | — |
| remodeling company business plan | 40 | — | 6 | 11.3 | — |

**Verdict:**
- **Don't make "residential remodeling business plan" the primary.** It has no measurable search demand. It's the title of LivePlan's sample plan, which is why it shows up in research, but searchers don't type it. Use it once in the body as a semantic variant.
- **Don't drop "home improvement business plan".** It's the only term where the page already ranks top 5, it's rising fast, and it matches the URL slug and the PDF filename.
- **Add "remodeling" as the main growth target.** "home remodeling business plan" contains "remodeling business plan", so one exact phrase covers ~300 searches/mo at KD 0. The two SERPs share results (Kitchen Tune-Up, the same YouTube video, the remodeling PAAs appear in both), so Google treats them as one topic and one page can rank for both.
- **Result:** title/H1 = "Home Improvement & Remodeling Business Plan". Primary body phrase is "home remodeling business plan". Supporting terms: remodeling business plan, home renovation business plan, remodeling company business plan, renovation business plan.

### 3B. Top 10 Keywords (GSC, US, by impressions)

| Keyword | Impressions | Clicks | CTR | Avg Position | Trend (6mo) |
|---------|------------|--------|-----|-------------|-------------|
| home improvement business plan | 628 | 0 | 0% | 5.9 | ↑ (106 → 522 impr; pos 4.7) |
| home builder business plan | 153 | 0 | 0% | 60.4 | → (off-topic, owned by other templates) |
| remodeling business plan | 146 | 1 | 0.7% | 22.0 | ↓ (102 → 44 impr) |
| home remodeling business plan pdf | 144 | 0 | 0% | 6.6 | → (67 → 77 impr, pos 7.8) |
| home remodeling business plan | 100 | 0 | 0% | 20.4 | ↓ (65 → 35 impr) |
| home improvement businesses | 94 | 0 | 0% | 23.1 | ↑ (new in last 90 days) |
| home renovation business plan examples | 77 | 0 | 0% | 11.3 | n/a |
| home renovations business plan template | 74 | 0 | 0% | 11.7 | n/a |
| marketing plan for remodeling company | 62 | 0 | 0% | 77.3 | n/a |
| home based business plan sample | 42 | 0 | 0% | 57.2 | n/a (off-topic) |

*Trend method: first 90 days vs last 90 days of the window, not monthly buckets.* Ahrefs organic keywords returned **0 rows** for this URL (all terms are below Ahrefs' tracking threshold), so GSC is the ranking source of truth.

**CTR problem:** 628 impressions at position ~5–6 for the head term produced **0 clicks**. Expected CTR at position 5 is ~5% (≈30 clicks). Google shows jump-link sitelinks for this page, so the snippet itself (title "[Free Template - 2026]" plus a generic "Discover the key elements..." description) is not earning the click. → §2 #1–2.

### 3C. Striking Distance (positions 4–20)

| Keyword | Impressions | Clicks | Position | Opportunity |
|---------|------------|--------|----------|-------------|
| home improvement business plan | 628 | 0 | 5.9 | CTR fix (title/meta) + freshness → top 3 |
| home remodeling business plan pdf | 144 | 0 | 6.6 | Mention "free PDF" near the top; name the PDF "home remodeling business plan" in anchor text |
| home renovation business plan examples | 77 | 0 | 11.3 | Add a worked example / sample plan snapshot section |
| home renovations business plan template | 74 | 0 | 11.7 | Use "renovation" in an H2 and a download anchor |
| remodeling company business plan | 6 | 0 | 11.3 | Covered by the remodeling rewrite |
| home improvement business description example | 6 | 0 | 7.7 | Business Overview section: add a sample company description |
| home improvement plan | 5 | 0 | 16.0 | — |
| remodeling business plan / home remodeling business plan | 146 / 100 | 1 / 0 | 20–22 | **Main prize:** just outside the window, declining. Needs the remodeling rewrite |

### 3D. Cannibalization Check

| Query | Target Page Position | Competing Page URL | Competing Page Position | Recommendation |
|-------|---------------------|-------------------|------------------------|----------------|
| home improvement business plan | 5.9 | [https://upmetrics.co/template/handyman-business-plan](https://upmetrics.co/template/handyman-business-plan) | 72.8 | No action; distinct intent |
| home improvement business plan | 5.9 | [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) | 73.5 | No action; link to target (§7C) |
| home remodeling business plan pdf | 6.6 | [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) | 53.8 | No action |
| remodeling business plan | 22.0 | [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) | 63.3 | Add a contextual link from GC template → target with anchor "remodeling business plan" |
| home builder business plan | 60.4 | [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) / [https://upmetrics.co/template/construction-company-business-plan](https://upmetrics.co/template/construction-company-business-plan) | 61.1 / 88.8 | Not this page's term. Don't target "home builder" here |

**No harmful cannibalization detected.** The target page is the only Upmetrics URL in the top 20 for every cluster query. The template PDF ([https://upmetrics.co/templates/home-improvement-business-plan.pdf](https://upmetrics.co/templates/home-improvement-business-plan.pdf)) ranking 1–10 for "pdf" variants is complementary.

---

## 4. SERP & Intent Analysis

**What Google is rewarding:**
- **"remodeling business plan" (primary growth target):** Commercial-investigational. An AI Overview sits on top, then LivePlan's sample plan, a Reddit thread, TaskTag's 2026 guide, a Business-in-a-Box template, an image pack, Nextdoor and Projul how-to guides, and Nhance's 5-step guide.
- **Content types ranking (remodeling):** 4 template/sample plans, 4 guides, 1 Reddit thread, plus AI Overview and image pack.
- **"home improvement business plan":** Mixed/fractured. Business-ideas listicle at #1, two "how to start a remodeling business" guides, 3 YouTube videos, SBDCNet hub, Facebook answers, Kitchen Tune-Up's remodeling business plan. Google fills this SERP with *remodeling* content, which confirms the topic merge in §3A.
- **What this means:** Google wants a **template plus a practical, remodeling-specific how-to**, and the plan alone isn't enough. Winners mix the plan sections with startup costs, pricing, licensing and lead generation. Authority is low across the board (DR 25–79, 0–3 RDs per URL), so content depth and freshness decide rankings.

**Intent match/mismatch:**
- **Current page type:** Template + how-to-write guide
- **Match status:** ⚠️ Partial mismatch
- **Why:** The format matches (template + section walkthrough), but the substance is a generic business-plan outline with "home improvement" substituted in. Competitors that outrank it (TaskTag DR 25, Nhance DR 25) win on remodeling-specific detail: job costing, markup, licensing, crews/subcontractors, lead sources.

**SERP Features:**

| Feature | Present? | Who Owns It | Can We Win? | Action |
|---------|----------|-------------|-------------|--------|
| AI Overview | ✅ ("remodeling business plan") | Cites LivePlan, Reddit, Nhance, Nextdoor, OGScapital, Business-in-a-Box, TaskTag, Projul | Yes. Cited sources are low-DR guides | Add concise, quotable definition + startup cost / markup answers (brief GROUP 4) |
| Featured Snippet | Not detected | — | [UNABLE TO CONFIRM — manual check recommended] | Use a 40–50-word definition under the H1 |
| PAA | ✅ both SERPs | — | Yes | Answer "30% rule", "how profitable", "four types of remodeling", "how do I start" (brief FAQ) |
| Video results | ✅ (3 YouTube) | Third-party channels | Partial | Optional: embed an Upmetrics YouTube walkthrough if one exists |
| Image pack | ✅ ("remodeling business plan") | LivePlan, Business-in-a-Box, Growthink, **Upmetrics general-contractor template** | Yes | Add real content images to the target (see §2 #9) |

**Featured Snippet Optimization:** No confirmed snippet. AI Overview is the equivalent target. Place a 2-sentence definition of a home remodeling business plan directly under the H1.

---

## 5. Technical SEO (Failures Only)

| # | Issue | Current | Fix | SEO Impact |
|---|-------|---------|-----|------------|
| 1 | Meta description too long | 163 chars | → See §2 Title & Meta Copy | Truncated in SERP; generic copy, 0 clicks from 628 impr |
| 2 | Title lacks the growth keyword family | "Home Improvement Business Plan [Free Template - 2026]" | → See §2 Title & Meta Copy | Remodeling queries stuck at pos 20+ |
| 3 | Schema/content mismatch: `Person` schema but no visible author; no visible date | verified-facts: author_present = false, date_visible_on_page = false | Render author byline + "Last updated" (§2 #3) | E-E-A-T, AI Overview eligibility |
| 4 | HowTo schema still output | HowTo block present | Remove; keep FAQPage (§2 #7) | Clean structured data (no rich result value) |
| 5 | Non-descriptive image alt | Only content image alt = "CTA Blue" | Decorative → `alt=""`; add real content images with descriptive alt (§2 #9) | Image pack visibility |
| 6 | Broken H2 text | "MoreConstruction, Architecture & Engineeringbusiness plan examples" | Fix template spacing (§2 #6) | Heading quality / accessibility |
| 7 | Nofollow on internal link | In-content PDF link has `rel="nofollow"` | Remove (§2 #5) | Wasted internal equity |

All other checks passed (single H1, canonical self-referencing, robots index/follow, OG + Twitter tags present, mobile viewport, clean URL).

---

## 6. Content Gaps & Competitor Depth

### 6A. Content Depth Comparison

| Page | URL | Content Type | Word Count | H2s | H3s | Images/Tables | FAQs | Citations | Downloads |
|------|-----|-------------|-----------|-----|-----|---------------|------|-----------|-----------|
| **OURS** | [https://upmetrics.co/template/home-improvement-business-plan](https://upmetrics.co/template/home-improvement-business-plan) | Template + guide | 2,343 | 4 | 14 | 1 (CTA graphic) | 5 | 1 | PDF + Word |
| C1 LivePlan (pos 2) | [https://www.liveplan.com/sample-business-plans/construction-architecture-and-engineering/residential-remodeling-business-plan](https://www.liveplan.com/sample-business-plans/construction-architecture-and-engineering/residential-remodeling-business-plan) | Full sample plan | 5,871 | 4 | 12 | 38 | 0 | 9 | Gated PDF |
| C2 TaskTag (pos 4) | [https://blog.tasktag.com/home-remodeling-business-plan-template](https://blog.tasktag.com/home-remodeling-business-plan-template) | Guide (2026) | ~850* | 11 | 3 | 1 | 0 | 0 | — |
| C3 Business-in-a-Box (pos 6) | [https://www.business-in-a-box.com/template/renovation-contractor-business-plan-D12039/](https://www.business-in-a-box.com/template/renovation-contractor-business-plan-D12039/) | Template landing | 252 | 2 | 0 | 0 | 1 | 0 | Word template |
| C4 Nhance (pos 10) | [https://www.nhancefranchise.com/blog/remodeling-business-plan-a-five-step-guide/](https://www.nhancefranchise.com/blog/remodeling-business-plan-a-five-step-guide/) | 5-step guide | ~850* | 8 | 1 | 3 | 0 | 2 | — |
| C5 Kitchen Tune-Up (pos 8, HI SERP) | [https://franchise.kitchentuneup.com/blog/remodeling-business-plan/](https://franchise.kitchentuneup.com/blog/remodeling-business-plan/) | Guide | 610 | 4 | 0 | 1 | 0 | 2 | — |
| C6 OGScapital (AI Overview) | [https://ogscapital.com/article/remodeling-business-plan-template/](https://ogscapital.com/article/remodeling-business-plan-template/) | Full sample plan | 3,297 | 8 | 24 | 27 | 0 | 1 | PDF |
| C7 GrowthTeams (image pack) | [https://growthteams.com/home-remodeling-business-plan-guide/](https://growthteams.com/home-remodeling-business-plan-guide/) | Guide | 1,904 | 5 | 16 | 0 | 0 | 6 | — |

*Word count methodology: article-body extraction only. \*WebFetch estimate (scraper blocked). Directionally comparable.*

**Read:** We're not short on length. The guides that outrank us (TaskTag, Nhance) are ~850 words, so the gap is remodeling specificity, not word count.

### 6B. Competitor Heading Map

| Topic / Section | C1 | C2 | C3 | C4 | C5 | C6 | C7 | OURS | Action |
|----------------|----|----|----|----|----|----|----|------|--------|
| Why a remodeling business needs a plan | ✗ | ✅ | ✅ | ✗ | ✅ | ✗ | ✅ | ✅ (FAQ only) | ✅ go deeper |
| Executive summary | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | ✅ | ✅ | ✅ table stakes |
| Company description / overview | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | ✅ | ✅ | ✅ table stakes |
| Niche / types of remodeling (kitchen, bath, additions, whole-home) | ✅ | ✗ | ✗ | ✅ | ✗ | ✅ | ✅ | ✗ | **✗ GAP** (+ PAA "four types of remodeling") |
| Market analysis with sourced remodeling market data | ✅ | ✅ | ✗ | ✅ | ✅ | ✅ | ✅ | ✅ (stale 2021 stat) | ✅ go deeper |
| Services | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | ✅ | ✅ | ✅ table stakes |
| **Pricing: markup vs margin, labor burden, estimating** | ✗ | ✅ | ✗ | ✗ | ✅ | ✅ | ✅ | ✗ | **✗ GAP** (+ PAA "30% rule", "how profitable") |
| **Startup costs & funding table** | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | ✗ | ✗ | **✗ GAP + Upmetrics** (Startup Cost Calculator) |
| **Licensing, insurance, bonding, permits** | ✅ | ✅ | ✅ | ✗ | ✗ | ✅ | ✅ | ✗ | **✗ GAP** |
| Operations: crews, subcontractors, suppliers, job costing, scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | ✗ | ✅ | ✅ (generic) | ✅ go deeper |
| Marketing: GBP, reviews, Houzz/Angi, referrals, portfolio | ✅ | ✅ | ✗ | ✅ | ✗ | ✅ | ✅ | ✅ (generic channel list) | ✅ go deeper |
| Management / personnel plan with roles | ✅ | ✗ | ✗ | ✗ | ✗ | ✅ | ✗ | ✅ | ✅ table stakes |
| Financial plan with remodeling benchmarks (gross margin, break-even, draws/receivables) | ✅ | ✅ | ✅ | ✅ | ✗ | ✅ | ✗ | ✅ (generic) | ✅ go deeper (+ Upmetrics forecasting) |
| Risk mitigation (scope creep, payment disputes, seasonality) | ✗ | ✅ | ✅ | ✗ | ✅ | ✗ | ✗ | ✗ | **✗ GAP** |
| Milestones / growth roadmap | ✅ | ✅ | ✗ | ✅ | ✗ | ✗ | ✅ | ✗ | **✗ GAP** |
| Worked sample with real numbers | ✅ | ✗ | ✗ | ✗ | ✗ | ✅ | ✗ | ✗ (template only) | ✗ GAP + Upmetrics (sample snapshot table) |
| Traditional vs lean plan | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✅ | ✗ | Low, skip |
| Appendix (licenses, insurance certs, portfolio photos) | ✅ | ✗ | ✗ | ✗ | ✗ | ✗ | ✅ | ✅ | ✅ go deeper |
| Franchise as alternative | ✗ | ✗ | ✗ | ✅ | ✅ | ✗ | ✗ | ✗ | Skip (franchise lead-gen, off-brand) |
| AI-assisted plan writing (Upmetrics AI) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✅ | ✅ UNIQUE EDGE |
| Editable PDF + Word download | ✗ (gated) | ✗ | ✅ | ✗ | ✗ | ✅ | ✗ | ✅ | ✅ table stakes |

UGC: the Reddit thread in the SERP ([https://www.reddit.com/r/smallbusiness/comments/xky98l/starting_a_small_home_remodeling_business/](https://www.reddit.com/r/smallbusiness/comments/xky98l/starting_a_small_home_remodeling_business/)) blocks automated fetching. **No UGC data.**

### 6C. Topic Gap Detail

| # | Missing Topic | Covered By | Evidence Source | Priority | Recommended Action |
|---|--------------|------------|----------------|----------|-------------------|
| 1 | Pricing & profitability: markup vs margin, the "30% rule", typical gross margins | C2, C5, C6, C7 | Competitors + 2 PAAs | High | New H2 in the brief |
| 2 | Licensing, insurance & bonding | C1, C2, C3, C6, C7 | 5 competitors | High | New H3 inside Business Overview / Operations |
| 3 | Startup costs table | C1, C2, C6 | 3 competitors | High | New H2 with a cost table + link to Startup Cost Calculator |
| 4 | Types of remodeling / choosing a niche | C1, C4, C6, C7 | 4 competitors + PAA | High | New H3 in Products & Services |
| 5 | Remodeling-specific marketing channels | C1, C2, C4, C6, C7 | Competitors + outdated-channel finding | High | Rewrite Sales & Marketing |
| 6 | Financial benchmarks (gross margin 40–50%, draws, 30–45 day receivables, break-even) | C1, C2, C3, C6 | 4 competitors | High | Rewrite Financial Plan |
| 7 | Risk mitigation | C2, C3, C5 | 3 competitors | Medium | New H3 in Operations |
| 8 | Milestones / growth roadmap | C1, C2, C4, C7 | 4 competitors | Medium | New H3 in Executive Summary or after Financial Plan |
| 9 | Worked sample snapshot (fictional company, filled-in numbers) | C1, C6 | Top-ranked sample plans | Medium | Add a sample plan "at a glance" table |
| 10 | Fresh, sourced market data | C2, C5, C6 | 2021 stat on our page | High | Replace with Harvard JCHS LIRA figure |

---

## 7. Links & Backlinks

### 7A. Internal Link Issues

| # | Anchor Text | Target URL | Issue |
|---|------------|-----------|-------|
| 1 | download our home improvement business plan pdf | [https://upmetrics.co/templates/home-improvement-business-plan.pdf](https://upmetrics.co/templates/home-improvement-business-plan.pdf) | `rel="nofollow"` on an internal link (→ §2 #5) |
| 2 | (whole article) | — | Only 2 editorial in-content links ([https://upmetrics.co/blog/market-analysis-in-business-plan](https://upmetrics.co/blog/market-analysis-in-business-plan), [https://upmetrics.co/blog/business-plan-appendix](https://upmetrics.co/blog/business-plan-appendix)) across 9 sections |

### 7B. Internal Links to ADD

| Anchor Text | Target URL | Where to Place | Why | Source |
|------------|-----------|----------------|-----|--------|
| startup cost calculator | [https://upmetrics.co/features/calculate-startup-costs](https://upmetrics.co/features/calculate-startup-costs) | New Startup Costs section | Product tie-in for gap #3 | Scraper (existing site link) |
| service business plan | [https://upmetrics.co/blog/business-plan-for-service-business](https://upmetrics.co/blog/business-plan-for-service-business) | Intro / Business Overview | Remodeling is a service business | WordPress MCP |
| forecast revenue | [https://upmetrics.co/blog/how-to-forecast-revenue](https://upmetrics.co/blog/how-to-forecast-revenue) | Financial Plan | Supports job-based revenue forecast | WordPress MCP |
| business plan assumptions | [https://upmetrics.co/blog/business-plan-assumptions](https://upmetrics.co/blog/business-plan-assumptions) | Financial Plan | Close rate, average job size, crew capacity | WordPress MCP |
| cash flow statement | [https://upmetrics.co/blog/how-to-read-cash-flow-statement](https://upmetrics.co/blog/how-to-read-cash-flow-statement) | Financial Plan (draw schedules) | Cash flow is the remodeler pain point | WordPress MCP |
| buyer persona | [https://upmetrics.co/blog/buyer-persona](https://upmetrics.co/blog/buyer-persona) | Market Analysis (target homeowner) | Deepens target-customer section | WordPress MCP |
| sales strategies for small businesses | [https://upmetrics.co/blog/sales-strategies-for-small-business](https://upmetrics.co/blog/sales-strategies-for-small-business) | Sales & Marketing | Supports sales process | WordPress MCP |
| general contractor business plan | [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) | Related templates / niche section | Sibling trade template | GSC |
| handyman business plan | [https://upmetrics.co/template/handyman-business-plan](https://upmetrics.co/template/handyman-business-plan) | Niche section ("smaller jobs") | Sibling trade template | GSC |

### 7C. Pages That Should Link TO This Page

| Source Page URL | Where to Add | Suggested Sentence (anchor text) | Source |
|----------------|--------------|----------------------------------|--------|
| [https://upmetrics.co/template/general-contractor-business-plan](https://upmetrics.co/template/general-contractor-business-plan) | Services / market section | "If you focus on kitchens, baths and additions, start with our **home remodeling business plan** template." | GSC |
| [https://upmetrics.co/template/handyman-business-plan](https://upmetrics.co/template/handyman-business-plan) | Growth / services section | "Moving into larger renovation jobs? See the **home improvement and remodeling business plan**." | GSC |
| [https://upmetrics.co/template/construction-company-business-plan](https://upmetrics.co/template/construction-company-business-plan) | Related plans | "**remodeling business plan**" | GSC |
| [https://upmetrics.co/blog/business-plan-for-service-business](https://upmetrics.co/blog/business-plan-for-service-business) | Examples of service businesses | "**home remodeling business plan**" | WordPress MCP |

### 7D. External Link Issues

| # | Anchor Text | Target URL | Issue | Fix |
|---|------------|-----------|-------|-----|
| 1 | 537.9 billion dollars | Zippia home-improvement statistics (text-fragment URL) | Third-party aggregator; figure dated 2021 | Replace with Harvard JCHS LIRA (new citation → Update Brief) |

No competitor domains are linked.

### 7E. Backlink Gap

| Metric | Target Page | Avg of Top Remodeling-SERP Competitors |
|--------|------------|----------------------|
| Referring Domains (live) | **0** (1 all-time) | ~1.4 (LivePlan 2, Nextdoor 3, BIAB 1, Projul 1, TaskTag 0) |
| Total Backlinks (live) | 0 | n/a (not pulled; budget) |
| URL Rating | n/a | 0–4 |
| Domain Rating | Upmetrics (not pulled) | 25–91 |

- Only 1–3 referring domains are needed to match the page-level link profile of every competitor on page 1.
- Liveplan.com and Nextdoor lead on domain authority, not page links. TaskTag and Nhance rank at DR 25 with 0 RDs, which shows the content is beatable.
- Recommendation: pitch the updated remodeling startup-cost table to trade publications and local NARI chapters (→ §2 #10).

---

## 8. E-E-A-T & Citations

| Signal | Target Page | Best Competitor | Gap? |
|--------|------------|----------------|------|
| Author name | None | TaskTag (Olivia Reyes), GrowthTeams (Doug Howard) | ⚠️ Yes |
| Author bio / credentials | None | None have a strong bio | ⚠️ Yes (easy win) |
| Visible publish/updated date | None (meta only: 2026-09-30) | TaskTag 2026-03-26; GrowthTeams updated 2025-11-04 | ⚠️ Yes |
| Cited sources | 1 (Zippia) | LivePlan 9, GrowthTeams 6 (SBA, SCORE) | ⚠️ Yes |
| Industry specifics / expert input | None | TaskTag benchmarks, LivePlan sample remodeler | ⚠️ Yes. Add a remodeler quote or reviewer if available |

**Citation Audit**

| Citation | URL Status | Source Quality | Issue |
|----------|-----------|---------------|-------|
| Zippia "537.9 billion dollars" | Live (not re-verified) | Medium (aggregator) | 2021 data, and the phrasing reads "huge in 2021". Replace with primary-source JCHS data |

**Unsourced Claims:** none with numbers. The one data claim is the Zippia stat above. Hardcoded "$14/month" pricing in the executive-summary promo block should be checked against [https://upmetrics.co/pricing](https://upmetrics.co/pricing).

→ New citations (JCHS LIRA, SBA, licensing guidance) are specified per section in the Update Brief.

---

## 9. Appendix — Ahrefs API Consumption Log

| # | Call | Endpoint | Units |
|---|------|----------|-------|
| 0 | Subscription check | `subscription-info-limits-and-usage` | 0 |
| 1 | Organic Keywords (0 rows) | `site-explorer-organic-keywords` | 50 |
| 2a | SERP Overview — "home improvement business plan" | `serp-overview` | 154 |
| 2b | SERP Overview — "remodeling business plan" (extra call for the user's keyword question) | `serp-overview` | 341 |
| 3 | Keyword Overview — 8 keywords batched | `keywords-explorer-overview` | 231 |
| 4 | Backlinks Stats | `site-explorer-backlinks-stats` | 50 |
| | **Total** | | **826** |

*One extra SERP call and a batched keyword overview, beyond the standard 4-call budget. Both were needed to answer the residential-remodeling vs home-improvement keyword question.*
