# SEO Page Audit — House Flipping Business Plan

**Page:** [https://upmetrics.co/template/house-flipping-business-plan-example](https://upmetrics.co/template/house-flipping-business-plan-example)
**Primary keyword:** house flipping business plan
**Brand:** Upmetrics · **Geography:** United States · **Audit date:** 2026-12-26
**GSC range:** 2026-06-26 → 2026-12-23

> ⚠️ **Degraded audit — no Ahrefs data.** The Ahrefs workspace had 34 API units left this cycle (199,966 / 200,000 used; resets 2027-01-21). The user approved continuing without it. Keyword volume, KD, competitor DR/UR/refdomains and the backlink gap are **not available** in this report. Keyword performance comes from GSC; the SERP was rebuilt from US web search.

---

## 1. Executive Dashboard

| Metric | Value |
|--------|-------|
| URL | [https://upmetrics.co/template/house-flipping-business-plan-example](https://upmetrics.co/template/house-flipping-business-plan-example) |
| Primary Keyword | house flipping business plan |
| Primary KW — US Search Volume | [Ahrefs unavailable] |
| Primary KW — Current Position | 25.6 avg (GSC, 477 impr, 1 click) |
| Primary KW — Keyword Difficulty | [Ahrefs unavailable] |
| Title Tag | "House Flipping Business Plan Template & Guide [Updated] - Upmetrics" (67 chars) |
| Meta Description | "Need help writing your house-flipping business? Here are the key strategies, instructions, and a template to help you create a comprehensive plan in no time." (157 chars) |
| H1 | House Flipping Business Plan |
| Word Count (article body) | 2,718 |
| Internal Links | 114 total (≈12 in-content editorial links; rest nav/footer/template grid) |
| External Links | 8 (4 citations + 4 social) |
| Content Images | 13 (12 with alt / 1 without) |
| Schema Markup | Yes — Article, WebPage, BreadcrumbList, FAQPage, Organization, Person |
| Canonical Tag | Self-referencing ✅ |
| Page Type | Template + guide |
| Content Freshness | No visible date on page; `dateModified` 2026-08-24 in meta; published 2021-04-06 |
| Author Attribution | Not shown on page (schema lists Vinay Kevadia) |
| Downloadable Templates | 5 links (PDF, Word .doc, download gate, CTA template, sample plans hub) |

**Top 3 Problems**
1. The page sits on page 2–3 (avg position 23.6) for a cluster of 2,292 US impressions and earned **2 clicks in 6 months** (CTR 0.09%). Even queries where it reaches page 1 ("sample business plan for flipping houses", pos 8.6, 154 impr) get 0 clicks.
2. The "House flipping Industry Highlights **2024**" section cites **2022–2023 data** (Q2 2023 flip counts, a 2023 Forbes prediction). The market has changed a lot since: ATTOM Q3 2026 gross flipping ROI is 15.8%, down from 25% a year earlier.
3. The content is a generic business-plan walkthrough with no flip-specific deal maths: no 70% rule, ARV, rehab/holding-cost budget, deal pipeline or exit strategy. Ranking competitors (FlipperForce, TheClose, Kiavi, PlanPros) cover these, and Google mixes "how to start a flipping business" guides into the top 10.

**Traffic Opportunity**
> 2,292 US impressions/6 mo at avg pos 23.6. Moving the head terms ("house flipping business plan", "…template", "business plan for flipping houses", "flipping houses business plan", ~1,250 impr combined) into the top 5 would realistically bring 40–120 clicks/month, up from ~0. Volume figures need confirming in Ahrefs after the Jan 21 reset.

---

## 2. Master Action Table

SEO actions only. Content actions are in the Content Update Brief (.docx).

| # | Priority | Category | Action | Assignee | Details | Section Ref |
|---|----------|----------|--------|----------|---------|-------------|
| 1 | P1 | Meta | Rewrite title tag (67 → 58 chars, drop "[Updated]", add year) | SEO / Dev | `House Flipping Business Plan Template (2027) + Free PDF` | §5 |
| 2 | P1 | Meta | Rewrite meta description to lead with the free template + flip-specific maths | SEO / Dev | See copy block below | §5 |
| 3 | P1 | Technical | Show a visible "Last updated" date and author byline on the template page | Dev | `date_visible_on_page=false`, `author_present=false` (verified-facts). Schema already has author + dateModified — the page needs to show them too. | §8 |
| 4 | P2 | Technical | Add alt text to the competitor-analysis generator image | Dev | `competitor-analysis-generator.png` (under "Competitor analysis") → alt: `Upmetrics AI competitor analysis generator for a house flipping business plan` | §5 |
| 5 | P2 | Technical | Consolidate the two PDF copies of the template | Dev | [https://templates.upmetrics.co/wp-content/uploads/2022/07/house-flipping-business-plan-example.pdf](https://templates.upmetrics.co/wp-content/uploads/2022/07/house-flipping-business-plan-example.pdf) and [https://upmetrics.co/templates/house-flipping-business-plan-example.pdf](https://upmetrics.co/templates/house-flipping-business-plan-example.pdf) both get impressions. Keep the upmetrics.co PDF; 301 the templates. subdomain copy, or send `Link: <…>; rel="canonical"` header. Refresh the PDF content once the page update lands. | §3 |
| 6 | P2 | External Link | Replace the 403-blocked 2023 Forbes citation | Writer / Dev | [https://www.forbes.com/sites/forbesbusinesscouncil/2023/02/06/three-predictions-for-fix-and-flip-real-estate-investments-in-2023/](https://www.forbes.com/sites/forbesbusinesscouncil/2023/02/06/three-predictions-for-fix-and-flip-real-estate-investments-in-2023/) returns 403 and is an outdated "2023 predictions" piece. Remove; the replacement stat (ATTOM 2026) is in the brief. | §8 |
| 7 | P2 | Internal Link | Add an in-text contextual link from the "how to start" blog to this template | SEO Team | [https://upmetrics.co/blog/how-to-start-house-flipping-business](https://upmetrics.co/blog/how-to-start-house-flipping-business) only links here from a "Download Template" CTA. Add an editorial in-text link in the step about writing a business plan: anchor "house flipping business plan template" | §7 |
| 8 | P3 | Backlinks | Pitch the refreshed page (with 2026 ATTOM stats + 70% rule calculator table) to real-estate investing blogs / lender resource pages | Link Builder | Lenders (Kiavi, New Silver) already publish plan guides — pitch as a free template resource. No Ahrefs backlink baseline available this cycle. | §7 |
| 9 | P3 | Technical | Fix the related-templates heading in the template file | Dev | "MoreConstruction, Architecture & Engineeringbusiness plan examples" renders as an H2 with missing spaces. Fix spacing and render as a non-heading element (affects every /template/ page) | §5 |

**Title & Meta Copy (ready to copy-paste):**
```
Title Tag (NEW): House Flipping Business Plan Template (2027) + Free PDF (55 chars)
Title Tag (OLD): House Flipping Business Plan Template & Guide [Updated] - Upmetrics (67 chars)
Meta Description (NEW): Free house flipping business plan template with a sample plan, 70% rule deal maths, rehab budget, financing options and 2026 market data. Download the PDF. (156 chars)
Meta Description (OLD): Need help writing your house-flipping business? Here are the key strategies, instructions, and a template to help you create a comprehensive plan in no time. (157 chars)
```

> Note: the brand suffix "- Upmetrics" is dropped to fit 60 chars. If the site template appends it automatically, use `House Flipping Business Plan Template (2027) + PDF` (49 chars).

---

## 3. Keyword & Ranking Analysis (US)

**Top 10 Keywords** (GSC, US, by impressions)

| Keyword | Impressions | Clicks | CTR | Avg Position | Trend (6mo) |
|---------|------------|--------|-----|-------------|-------------|
| house flipping business plan | 477 | 1 | 0.21% | 25.6 | → |
| house flipping business plan template | 376 | 1 | 0.27% | 10.6 | → |
| business plan for flipping houses | 238 | 0 | 0% | 18.2 | → |
| flipping houses business plan | 165 | 0 | 0% | 18.6 | → |
| sample business plan for flipping houses | 154 | 0 | 0% | 8.6 | → |
| house flip business plan | 112 | 0 | 0% | 12.7 | → |
| house flipping business | 102 | 0 | 0% | 63.0 | → |
| real estate flipping business plan | 89 | 0 | 0% | 18.2 | → |
| home flipping business plan | 74 | 0 | 0% | 32.8 | → |
| real estate flipping business plan template | 74 | 0 | 0% | 17.1 | → |

**Trend (page level):** impressions ~460/mo in Jul–Sep → ~320/mo in Oct–Dec (**↓ ~30%**). Daily position swings between ~8 and ~55 with no sustained page-1 hold; median position improved slightly in Oct (~17) and slipped back to ~21 in Dec. Trends were tracked at page level (daily query×date split not pulled; with only 2 clicks the page-level trend tells the same story).

**Striking Distance Opportunities** (pos 4–20)

| Keyword | Impressions | Clicks | Position | Opportunity |
|---------|------------|--------|----------|-------------|
| house flipping business plan template | 376 | 1 | 10.6 | Bottom of page 1. The title already matches; fresher content + a stronger "template" promise in the title should win top 5. |
| sample business plan for flipping houses | 154 | 0 | 8.6 | On page 1 but 0 clicks. Add a visible "sample plan" section (filled example) and "sample" wording in the meta description. |
| house flip business plan | 112 | 0 | 12.7 | Variant of the head term. Benefits from the same refresh. |
| business plan for flipping houses | 238 | 0 | 18.2 | Needs deeper flip-specific content (deal maths, financing). |
| flipping houses business plan | 165 | 0 | 18.6 | Same as above. |
| real estate flipping business plan | 89 | 0 | 18.2 | Use "real estate flipping" once in the intro/H2 copy. |
| real estate flipping business plan template | 74 | 0 | 17.1 | Same as above. |
| business plan for fix and flip | 64 | 0 | 15.9 | Add "fix-and-flip" terminology (lender language). |
| house flipping template | 25 | 0 | 20.0 | Covered by the title change. |
| sample house flipping business plan pdf / house flipping business plan pdf | 31 | 0 | 8–9 | The PDF itself ranks #2–3 for these (3 clicks). Make sure the HTML page links to the PDF prominently. |

**Cannibalization Check**

| Query | Target Page Position | Competing Page URL | Competing Page Position | Recommendation |
|-------|---------------------|-------------------|------------------------|----------------|
| sample house flipping business plan pdf | 8.0 | [https://templates.upmetrics.co/wp-content/uploads/2022/07/house-flipping-business-plan-example.pdf](https://templates.upmetrics.co/wp-content/uploads/2022/07/house-flipping-business-plan-example.pdf) | 2.5 (2 clicks) | Healthy intent split (PDF intent → PDF). Keep, but consolidate the duplicate PDF (§2 #5). |
| business plan for fix and flip | 15.9 | [https://upmetrics.co/templates/house-flipping-business-plan-example.pdf](https://upmetrics.co/templates/house-flipping-business-plan-example.pdf) | 13.6 | Duplicate PDF; consolidate (§2 #5). |
| business plan for flipping houses | 18.2 | [https://upmetrics.co/blog/how-to-start-house-flipping-business](https://upmetrics.co/blog/how-to-start-house-flipping-business) | 40.4 | Mild overlap with a different intent (startup guide). Not harmful. Add a link from the blog to the template (§2 #7). |

No harmful cannibalization detected. The target page is the main ranker for every non-PDF query.

---

## 4. SERP & Intent Analysis

**What Google is rewarding**
- **Dominant intent:** Mixed — informational ("how to write / what to include") + commercial-investigation ("template / sample").
- **Content types ranking (approx. top 10):** 5 business-plan guides/templates (Home Depot, Kiavi, FlipperForce, FortuneBuilders, TheClose), 4 "how to start a house flipping business" guides (NerdWallet, FindLaw, FitSmallBusiness, ZenBusiness), 1 PDF (Upmetrics' own).
- **What this means:** Google wants a plan guide that is grounded in how flipping actually works (deal analysis, budgets, financing, team of contractors/agents/lenders). A generic "fill in the 8 sections" walkthrough isn't enough.

**Intent match/mismatch**
- **Current page type:** Template + guide
- **Match status:** ⚠️ Partial mismatch
- **Why:** The format fits (template + guide), but the depth doesn't. Winning pages explain flip economics (70% rule, ARV, rehab and holding costs, exit strategies) inside the plan sections. Two of them are written by fix-and-flip lenders (Kiavi, New Silver) and speak in lender terms.

**SERP Features**

| Feature | Present? | Who Owns It | Can We Win? | Action |
|---------|----------|-------------|-------------|--------|
| AI Overview | [UNABLE TO CONFIRM] | — | Possibly | Clear "what to include" list + concise definitions near the top |
| Featured Snippet | [UNABLE TO CONFIRM] | — | Possibly | Numbered list of plan sections directly under the "How to write" H2 |
| PAA | Likely (70% rule, startup cost, licence, profitability) | — | Yes | Answer in FAQ (FAQPage schema already present) |
| Video results | [UNABLE TO CONFIRM] | — | — | — |
| Image pack | Not observed | — | — | — |

**Featured Snippet Optimization**

| Query | Snippet Type | Current Owner | What Target Page Needs | Where to Place |
|-------|-------------|---------------|----------------------|----------------|
| what should a house flipping business plan include | List (likely) | [UNABLE TO CONFIRM] | A 40–60 word lead-in + numbered list of the 8–9 sections | Directly under "How to write a business plan for your house-flipping business?" |
| what is the 70% rule in house flipping | Paragraph | [UNABLE TO CONFIRM] | A 1-sentence definition + formula + worked example | New deal-analysis subsection inside the financial plan |

---

## 5. Technical SEO (Failures Only)

| # | Issue | Current | Fix | SEO Impact |
|---|-------|---------|-----|------------|
| 1 | Title tag too long | 67 chars; "[Updated]" carries no date signal | → See §2 Title & Meta Copy | Truncated in SERP; weak freshness signal |
| 2 | 1 content image missing alt | `competitor-analysis-generator.png` | → See §2 #4 | Accessibility + image search |
| 3 | No visible update date | `dateModified` 2026-08-24 only in schema/meta | → See §2 #3 | Freshness/trust signal for a market-data topic |
| 4 | H2 hard-codes a stale year | "House flipping Industry Highlights 2024" | Rename in the content refresh (see brief) | Signals staleness in SERP sitelinks/jump links |
| 5 | Template boilerplate H2 with missing spaces | "MoreConstruction, Architecture & Engineeringbusiness plan examples" rendered as an H2 inside the article outline | Fix spacing in the template; render as a non-heading element (or H3+) | Pollutes heading hierarchy on all template pages |

Canonical, robots, OG tags, schema (incl. FAQPage), H1 and viewport all pass.

---
## 6. Content Gaps & Competitor Depth

**6A. Content Depth Comparison**

| Page | URL | Content Type | Word Count | H2s | FAQs | Citations | Downloads |
|------|-----|-------------|-----------|-----|------|-----------|-----------|
| **OURS** | [https://upmetrics.co/template/house-flipping-business-plan-example](https://upmetrics.co/template/house-flipping-business-plan-example) | Template + guide | 2,718 | 7 | 5 | 4 (2022–23 data) | PDF + Word |
| C2 FlipperForce | [https://flipperforce.com/house-flipping-business-plan](https://flipperforce.com/house-flipping-business-plan) | Template | 3,211 | 18 | 4 | 0 external | 14-page Word/Google Docs |
| C3 TheClose | [https://theclose.com/house-flipping-business-plan/](https://theclose.com/house-flipping-business-plan/) | Guide | 2,742 | 10 | 4 | IRS + tool sites | Free download |
| C4 Kiavi | [https://www.kiavi.com/blog/house-flipping-business-plan](https://www.kiavi.com/blog/house-flipping-business-plan) | Guide (lender) | 2,138 | 7 | 0 | Own pages | None |
| C6 PlanPros | [https://planpros.ai/business-plan-examples/construction-home-services/house-flipping-business-plan-template/](https://planpros.ai/business-plan-examples/construction-home-services/house-flipping-business-plan-template/) | Template (full sample plan) | 4,521 | 10 | 0 | 0 (uncited 2019 stats) | AI generator CTA |
| C7 New Silver | [https://newsilver.com/the-lender/how-to-create-a-simple-house-flipping-business-plan/](https://newsilver.com/the-lender/how-to-create-a-simple-house-flipping-business-plan/) | Guide (lender) | 1,843 | 5 | 0 | Census, HUD | None |
| Home Depot (#1) | [https://homedepot.com/c/ah/how-to-make-a-house-flipping-business-plan/9ba683603be9fa5395fab9015312cda0](https://homedepot.com/c/ah/how-to-make-a-house-flipping-business-plan/9ba683603be9fa5395fab9015312cda0) | Guide | [SCRAPE FAILED 403] | — | — | — | — |
| FortuneBuilders (#9) | [https://www.fortunebuilders.com/house-flipping-business-plan/](https://www.fortunebuilders.com/house-flipping-business-plan/) | Guide + template | [SCRAPE FAILED 404] | — | — | — | — |

Word counts are article body only and directionally comparable. The internal page [https://upmetrics.co/blog/how-to-start-house-flipping-business](https://upmetrics.co/blog/how-to-start-house-flipping-business) (2,826 words) was also scraped for overlap. It covers entity setup, licences, insurance and financing in depth, so the template should summarise those topics and link out to it.

**6B. Competitor Heading Map**

| Topic / Section | C2 | C3 | C4 | C6 | C7 | OURS | Action |
|----------------|----|----|----|----|----|----|--------|
| Why you need a plan | ✅ | ✗ | ✗ | ✗ | ✅ | ✅ | table stakes |
| Executive summary | ✅ | ✗ | ✅ | ✅ | ✅ | ✅ | table stakes |
| Business model / flip type (cosmetic, full-gut, BRRRR) | ✅ | ✅ | ✗ | ✅ | ✗ | ✅ | go deeper |
| Local market analysis (comps, DOM, data sources) | ✗ | ✅ | ✅ | ✅ | ✅ | ✅ | go deeper |
| Competitor analysis | ✅ | ✗ | ✗ | ✅ | ✗ | ✅ | table stakes |
| Deal analysis — 70% rule, ARV, comps | ✅ | ✅ | ✅ | ✗ | ✅ | ✗ | **GAP** |
| Per-flip budget — rehab, holding/carrying, selling costs | ✅ | ✅ | ✅ | ✅ | ✅ | ✗ | **GAP** |
| Financing strategy (hard money, private, HELOC, partners) | ✅ | ✅ | ✅ | ✅ | ✅ | ✗ (FAQ only) | **GAP** |
| Lead generation / acquisition pipeline | ✅ | ✅ | ✗ | ✗ | ✅ | ✗ | **GAP** |
| Team of professionals (GC, agent, lender, attorney) | ✅ | ✅ | ✅ | ✅ | ✗ | ✅ (generic) | go deeper |
| Rehab scope of work, timeline, project management | ✅ | ✅ | ✅ | ✅ | ✗ | ✅ (generic ops) | go deeper |
| Resale marketing & sales channels | ✅ | ✅ | ✗ | ✅ | ✅ | ✅ | go deeper |
| Exit strategy (sell / rent / wholesale, contingency) | ✅ | ✅ | ✅ | ✗ | ✗ | ✗ | **GAP** |
| Financial projections (revenue formula, 3–5 yr table) | ✅ | ✗ | ✅ | ✅ | ✅ | ✅ | go deeper |
| Legal entity / LLC setup | ✅ | ✅ | ✅ | ✗ | ✅ | ✗ | **GAP** (brief + link to blog) |
| Risks, contingency & common mistakes | ✗ | ✅ | ✅ | ✗ | ✗ | ✗ | GAP (medium) |
| Startup capital needed | ✅ | ✅ | ✗ | ✅ | ✗ | ✗ | GAP (FAQ) |
| Filled sample plan / worked example | ✗ | ✗ | ✗ | ✅ | ✗ | ✅ (screenshots) | go deeper |
| Current industry statistics | ✗ | ✗ | ✗ | ✅ (2019, uncited) | ✗ | ✅ (2022–23) | **UNIQUE EDGE once refreshed to 2026** |
| Editable template download (Word/Docs/PDF) | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | table stakes |
| AI plan generator / software | ✗ | ✗ | ✗ | ✅ | ✗ | ✅ | ✅ + Upmetrics |
| FAQ block | ✅ | ✅ | ✗ | ✗ | ✗ | ✅ | table stakes |

**6C. Topic Gap Detail**

| # | Missing Topic | Covered By | Evidence Source | Priority | Recommended Action |
|---|--------------|------------|----------------|----------|-------------------|
| 1 | Deal analysis: 70% rule, ARV from 5–7 comps | C2, C3, C4, C7 | Competitor JSONs + likely PAA | High | New H4 inside the financial plan with formula + worked example |
| 2 | Per-flip budget (purchase, rehab, holding, selling, contingency) | C2, C3, C4, C6, C7 | Competitor JSONs | High | Cost-stack table in the financial plan |
| 3 | Financing strategy | C2, C3, C4, C6, C7 | Competitor JSONs; GSC "fix and flip" queries | High | New H3 step "Outline your financing strategy" |
| 4 | Exit strategy | C2, C3, C4 | Competitor JSONs | High | New H3 covering resale, rental (BRRRR) and wholesale fallback |
| 5 | Lead generation / acquisition pipeline | C2, C3, C7 | Competitor JSONs | Medium | Rebuild the marketing step around "Deal sourcing" + "Selling the property" |
| 6 | Legal entity & insurance | C2, C3, C4, C7 + own blog | Competitor JSONs | Medium | 2–3 sentences in business overview + link to the startup blog |
| 7 | Risks & contingency | C3, C4 | Competitor JSONs | Medium | Short H4 in the operational plan |
| 8 | Sample plan snapshot | C6 | GSC: "sample business plan for flipping houses" pos 8.6, 154 impr, 0 clicks | Medium | New H2 with a filled mini-example (company + one deal) |
| 9 | 2026 industry data | No competitor has current data | ATTOM Q1–Q3 2026 | High | Rewrite the stats section → unique edge |

---

## 7. Links & Backlinks

**7A. Internal Link Issues**

All ~12 in-content editorial internal links resolve (executive summary, operations plan, financial section, business plan components, how to write a business plan, PDF/Word downloads, related templates). No issues found.

**7B. Internal Links to ADD**

| Anchor Text | Target URL | Where to Place | Why | Source |
|------------|-----------|----------------|-----|--------|
| how to start a house flipping business | [https://upmetrics.co/blog/how-to-start-house-flipping-business](https://upmetrics.co/blog/how-to-start-house-flipping-business) | Intro, after the "Have a keen eye for distressed properties…" hook | Sends readers who are still at the idea stage to the startup guide, and separates the two pages' intents | GSC (step1b-cannibalization) + verified 200 |
| home remodeling business plan | [https://upmetrics.co/template/home-improvement-business-plan](https://upmetrics.co/template/home-improvement-business-plan) | "Describe your house-flipping services" — renovation scope | Adjacent template for flippers who also do renovation contracting | Target page internal links + verified 200 |

**7C. Pages That Should Link TO This Page**

| Source Page URL | Where to Add | Suggested Sentence (anchor text) | Source |
|----------------|-------------|----------------------------------|--------|
| [https://upmetrics.co/blog/how-to-start-house-flipping-business](https://upmetrics.co/blog/how-to-start-house-flipping-business) | The step about writing a business plan | "Use our free **house flipping business plan template** to map out your deal criteria, budget and financing." | GSC + verified 200 |
| [https://upmetrics.co/template/real-estate-development-business-plan](https://upmetrics.co/template/real-estate-development-business-plan) | Related-templates block / intro | "Buying and renovating single homes instead? See the **house flipping business plan**." | Target page internal links + verified 200 |

**7D. External Link Issues**

| # | Anchor Text | Target URL | Issue | Fix |
|---|------------|-----------|-------|-----|
| 1 | Forbes | [https://www.forbes.com/sites/forbesbusinesscouncil/2023/02/06/three-predictions-for-fix-and-flip-real-estate-investments-in-2023/](https://www.forbes.com/sites/forbesbusinesscouncil/2023/02/06/three-predictions-for-fix-and-flip-real-estate-investments-in-2023/) | Returns 403; 2023 "predictions" piece, now outdated | Remove (§2 #6) |
| 2 | 84,350 | [https://www.statista.com/statistics/816746/number-of-single-family-homes-and-condos-flipped-usa/](https://www.statista.com/statistics/816746/number-of-single-family-homes-and-condos-flipped-usa/) | Resolves, but the stat quoted is Q2 2023 and Statista is paywalled | Replace with the ATTOM primary source (see brief) |

No links to competitor domains found. All citations already carry `nofollow`.

**7E. Backlink Gap**

| Metric | Target Page | Avg Top 5 Competitors |
|--------|------------|----------------------|
| Referring Domains | [Ahrefs unavailable] | [Ahrefs unavailable] |
| Total Backlinks | [Ahrefs unavailable] | [Ahrefs unavailable] |
| URL Rating | [Ahrefs unavailable] | [Ahrefs unavailable] |
| Domain Rating | [Ahrefs unavailable] | [Ahrefs unavailable] |

- Backlink data couldn't be pulled this cycle. Re-run Call 4 (`site-explorer-backlinks-stats`, mode=exact, ~50 units) after the 2027-01-21 reset.
- Two ranking competitors (Kiavi, New Silver) are fix-and-flip lenders. Lender "resources" pages and real-estate-investor communities are the natural outreach targets for a free template.

---

## 8. E-E-A-T & Citations

**E-E-A-T Signal Comparison** (gaps only)

| Signal | Target Page | Best Competitor | Gap? |
|--------|------------|----------------|------|
| Author name on page | Not shown (schema only: Vinay Kevadia) | FlipperForce / TheClose show a named author | ✅ Gap → §2 #3 |
| Visible updated date | Not shown | Competitors show 2025–2026 dates | ✅ Gap → §2 #3 |
| Current-year data | 2022–2023 stats | 2025–2026 figures in top results | ✅ Gap → brief |

**Citation Audit** (issues only)

| Citation | URL Status | Source Quality | Issue |
|----------|-----------|---------------|-------|
| Forbes Business Council 2023 | 403 | Contributor opinion | Outdated prediction; inaccessible |
| Statista (84,350 flips) | 200 | Secondary, paywalled | Q2 2023 data — 3+ years old |
| Motley Fool (10%–100% returns) | 200 | Secondary | Vague range; replace with ATTOM ROI |
| New Silver survey (Texas & Florida) | 200 | Lender survey (a ranking competitor) | Linking a SERP competitor. Swap for ATTOM state/metro data |

**Unsourced Claims**

| Unsourced Claim (exact quote) | Location | Recommended Source URL |
|------------------------------|----------|----------------------|
| "They generated an average gross profit of 22.5% compared to the first quarter of 2023." | House flipping Industry Highlights 2024 | [https://www.attomdata.com/news/market-trends/flipping/q3-2026-home-flipping-report/](https://www.attomdata.com/news/market-trends/flipping/q3-2026-home-flipping-report/) (replace with the Q3 2026 figure) |

→ New citations for the refreshed stats section are in the Content Update Brief.

---

## 9. Appendix

**Ahrefs API Consumption Log**

| # | Call | Endpoint | Units |
|---|------|----------|-------|
| 0 | Subscription check | `subscription-info-limits-and-usage` | 0 |
| 1 | Organic Keywords | `site-explorer-organic-keywords` | Not run (insufficient units) |
| 2 | SERP Overview | `serp-overview` | Not run (replaced by WebSearch) |
| 3 | Keyword Overview | `keywords-explorer-overview` | Not run |
| 4 | Backlinks Stats | `site-explorer-backlinks-stats` | Not run |
| | **Total** | | **0** |

**Data sources used:** Python scraper (target + 6 competitors), GSC (queries, daily trend, query×page cannibalization), WebSearch (SERP composition, 2026 ATTOM data, 70% rule).
**Competitor scrape failures:** FortuneBuilders (404 — URL in index no longer resolves), Home Depot (403).
