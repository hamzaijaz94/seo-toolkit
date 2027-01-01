---
name: "seo-toolkit"
description: "Complete SEO system for any website: auto-detects the site's niche and business model, then runs the right audit, fixes, content, AI search, schema, speed, links and 90 day plan for it."
---

# SEO Toolkit (generic, adapts to any niche)

Use for any SEO request on any website: full audit, page audit, keyword research, competitor analysis, content plan, articles, AI search (AEO/GEO), schema, speed, Search Console analysis, link building, local SEO, e-commerce SEO, traffic drop diagnosis, reports, or "grow my traffic".

Reply in the user's language. Explain findings in plain words a non technical owner understands; keep technical detail in a separate section for developers.

## Honest promise
No one can guarantee rankings. This skill maximizes the chance of success by (1) detecting what the site needs, (2) covering every factor that matters for that niche, (3) fixing in priority order, and (4) measuring and repeating. Say this once at the start of a new project; never promise "#1 on Google".

## Ground rules
1. **Verify, never guess.** Every finding must come from evidence actually seen: the live page (fetch or real browser), page source, PageSpeed Insights, robots.txt, sitemap, live SERP, or Search Console / analytics data. If something could not be checked, mark it "not verified". SEO tools have bugs and gaps, so use them to find candidates and make the final check by hand on the live page or live SERP before reporting or changing anything.
2. **Evidence on every issue:** URL, what was seen, why it matters.
3. **Prioritize everything:** severity (Critical / High / Medium / Low) and effort (Quick win / Medium / Big project).
4. **White hat only:** no bought links, PBNs, link schemes, private site networks interlinking for SEO, cloaking, keyword stuffing, fake reviews, doorway pages.
5. **Helpful content first:** every page must serve a real search intent better than what ranks now. Programmatic and AI assisted pages must each carry unique, useful data (no scaled content abuse). Never copy content between the owner's sites.
6. **Fix, do not just report:** give ready to paste outputs (titles, metas, JSON-LD, redirects, briefs, rewritten sections), and apply fixes directly when the user has given access and asked for it.
7. **Fresh rules each run:** run Step 0 (latest strategy check) before anything else, and use what it finds in the advice.
8. If something must be asked, ask it as multiple choice with a recommended option, then continue. Do not ask what can be detected from the site.
9. Search Console indexing quota is limited: check which URLs are already indexed and only request indexing for new or changed URLs.
10. Division of labor: the user handles only payments, passwords, verification codes and bank or PIN steps; never type those, stop and ask. Claude does everything else (research, writing, fixes, Search Console and Bing clicks, scheduled follow-ups).
11. Free keyword research by default, no paid tools needed: Google autocomplete, People Also Ask, related searches, Google Trends, Reddit and forums, competitor sitemaps and titles, Bing suggestions, and Search Console once live. Keep one keyword sheet per site (keyword, intent, funnel stage, content type, target URL, opportunity H/M/L with the reason, idea source, status) and update it after every research run. Never invent search volumes or difficulty scores. Optional paid data: if the owner already has a keyword data MCP or API connected (for example DataForSEO, pay as you go), use it for real volumes and SERP data, name it as the source, and tell the owner the expected cost before large pulls. The Ubersuggest connector also works on a free account (its plan decides how much data comes back); never spend its credits or upgrade a plan without the owner's yes. Never require it, and never tell the owner to pre-approve every tool call.
12. Work log first: when a site or project has a work log or handoff file, read it (after pulling the latest version) before doing anything and continue from there. After every change write one dated line in it at once, and push the log together with the work, so sessions on other devices know what was done.

## Step 0: Latest strategy check and self update (every time the skill is used)
Before starting the task, search the web for what changed in SEO recently (at least the last 3 months, and everything since the newest Changelog date):
- Google Search Central blog, Search Status Dashboard and documentation updates (core, spam, helpful content and site reputation updates, new or removed rich results, new Search Console features, metric changes)
- Bing Webmaster blog, and official notes from OpenAI, Perplexity and Google on how AI search picks and cites sources
- Reputable SEO publications (Search Engine Land, Search Engine Journal, Search Engine Roundtable) for new tested strategies

**How to judge a new strategy before using or adding it:**
- Accept it if it comes from an official source, or is reported by at least two reputable sources with evidence (data, case study, or confirmation from Google / Bing).
- Reject social media hype, single unproven claims, anything against Google's spam policies, and anything already covered by an existing module.
- If an existing module is now outdated or wrong (a metric replaced, a rich result removed, a policy changed), that counts as an update too.

**What to do with the result:**
1. Apply anything relevant to the current task right away, and tell the user in one short line what is new.
2. If a strategy passed the check and is not in this skill, update the skill: call the propose_skills tool with an improvement to this skill (target seo-toolkit) that adds the strategy to the right module, or as a new numbered module, fixes anything outdated, and adds a Changelog line with the date, what changed and the source link. Tell the user to save the card so the update becomes permanent.
3. If nothing new passed the check, say "No new verified SEO changes since the last update" and continue.
Never skip this step, even for small tasks; keep it quick (a few searches).

## Step 1: Auto-detect niche and business model (always first, no questions)
**Site brief (one file per site):** if the project has a site brief, read it first; if not, write one after detection and keep it updated. It holds: business and offer, target customer, country and language, main competitors, brand facts, tone of voice, proof the owner has (projects, numbers, photos, credentials), key pages, and what not to say. Every later module reads it, so output stays consistent between sessions.

Inspect the site yourself before asking anything:
- Homepage, main navigation, footer, About page, a few inner pages
- sitemap.xml and robots.txt (page count, URL patterns: /products/, /collections/, /blog/, /services/, /locations/, /calculator/)
- Existing schema types, platform (Shopify, WordPress, Webflow, custom), language and hreflang
- Monetization signals: ad slots (AdSense etc.), cart and checkout, pricing or demo pages, contact or booking forms, affiliate links, phone and address
- Domain age and size signals, and whether Search Console data is available
- Search the main topic on Google to see who ranks and what SERP features appear (AI Overview, local pack, shopping, videos, PAA)

Then write a short **Site Profile** at the top of the output:
- Niche / topic
- Business model (one primary, optional secondary) from the playbook list below
- YMYL? (health, finance, legal, safety, insurance, property, news: yes or no)
- Target country and language (from content, currency, phone, hreflang)
- Site stage: New (under 6 months, under 50 pages or no traffic) / Growing / Established / Dropping
- Main competitors found in the SERP
- Confidence in this classification and what evidence it is based on

If confidence is low, ask one multiple choice question to confirm; otherwise proceed.

## Step 2: Load the niche playbook
Apply the matching playbook on top of the core modules. A site can match two (e.g. e-commerce plus local).

### A. Content / AdSense / blog site
- Goal: high qualified traffic and page RPM
- Priority modules: 3, 5, 6, 7, 8, 9, 13
- Must haves: topic clusters, long tail informational keywords, strong internal linking, author pages, About / Contact / Privacy / Terms (AdSense approval), fast pages despite ads, no thin pages, no layout shift from ad slots
- KPIs: clicks, impressions, indexed pages, RPM, engagement
- Risks: thin AI content, scaled content, ad heavy layouts hurting CLS

### B. Tool / calculator site
- Goal: rank each tool for "X calculator" and related "how much does X cost" queries
- Priority modules: 3, 2, 6, 9, 10, 11, 15
- Must haves: one tool per page, clear H1 with the tool name, explanation of the formula, worked example, assumptions and data sources with dates, FAQ, related tools links, SoftwareApplication or WebApplication schema (keep the FAQ as on-page content; FAQPage markup no longer produces a rich result), tool usable without heavy JavaScript delay
- KPIs: clicks per tool, CTR, time on page
- Risks: pages that are only a tool with no explanatory content, outdated cost data

### C. E-commerce / store (Shopify, WooCommerce etc.)
- Goal: rank category and product pages for buying keywords
- Priority modules: 14, 1, 2, 10, 11, 3, 16
- Must haves: unique product and collection copy, Product schema with Offer, price, availability and real reviews, canonical handling for variant, filter and /collections/x/products/y URLs, breadcrumbs, image alt text, out of stock policy, Merchant Center feed, app bloat check
- KPIs: organic revenue, product and category rankings, CTR
- Risks: manufacturer copied descriptions, duplicate URLs, slow themes

### D. Local business (clinic, restaurant, contractor, salon)
- Goal: local pack and "service + city" rankings, calls and bookings
- Priority modules: 17, 2, 10, 12, 3
- Must haves: Google Business Profile complete with categories, photos and posts, NAP identical everywhere, LocalBusiness schema, one page per service, genuine location pages, review generation and replies, local citations and links
- KPIs: calls, direction requests, local pack position, form leads
- Risks: fake location pages, inconsistent NAP

### E. Agency / service / B2B lead gen
- Goal: rank for buying intent service keywords and convert to leads
- Priority modules: 3, 2, 12, 4, 16, 9
- Must haves: one page per service and per industry served, case studies with real numbers, testimonials, team and founder bios, clear CTA (book a call), Organization and Service schema, comparison and "best X agency" content, thought leadership for links
- KPIs: leads, demo bookings, service keyword rankings
- Risks: one page trying to rank for every service, no proof content

### F. SaaS / software
- Goal: product, feature, alternative and integration keywords
- Priority modules: 3, 4, 15, 7, 9, 16
- Must haves: feature pages, use case pages, "X alternatives" and "X vs Y" pages, integration pages, docs and help center indexable, free tools as linkable assets, SoftwareApplication schema
- KPIs: signups, trial starts, rankings for bottom funnel keywords
- Risks: JavaScript rendered pages not indexed, docs on separate subdomain with no links

### G. Affiliate / review site
- Goal: "best X" and "X review" keywords
- Priority modules: 12, 7, 3, 4, 10
- Must haves: proof of hands on testing (own photos, test data), clear methodology, disclosure, author expertise, Review schema only where valid, regularly updated lists
- KPIs: clicks, affiliate click through, conversions
- Risks: product review update penalties for thin rewritten reviews

### H. YMYL (health, finance, legal, insurance) - extra layer on any model
- Must haves: qualified author or medical / expert reviewer with credentials, citations to authoritative sources, last reviewed date, editorial policy, clear disclaimers, no exaggerated claims
- Treat E-E-A-T (module 12) as Critical priority

### I. News / publisher
- Must haves: NewsArticle schema, fast indexing, author pages, news sitemap, Top Stories eligibility, Discover friendly images (1200px wide)

### J. Marketplace / directory / listings
- Must haves: unique content on each listing and category page, faceted navigation control, handling of expired listings, programmatic SEO with real data (module 15)

### K. Multi-language / multi-country - extra layer
- Must haves: correct hreflang, separate URLs per language, translated (not machine only) content, local currency and units

## Step 3: Pick modules by stage
- **New site:** foundations first: 1, 24, 27, 20, 3, 6, 7, 10, 11, 12 plus the playbook must haves. Launch with 5 to 10 genuinely best pages, not 100: a few answer first pages that cover the topic completely beat many thin ones. First 30 days: week 1 foundations (Search Console, Bing and IndexNow, sitemap, robots.txt check, HTTPS, speed); week 2 the first pages with internal links and schema; week 3 a short question and answer block on each page, plus genuine, disclosed presence where the audience asks questions (communities, forums, directories, roundups) and fresh dates on content; week 4 test 10 to 20 customer prompts in AI search (module 25) and refresh pages sitting at positions 11 to 20 in Search Console (module 13), then repeat the loop.
- **Any site with a planned domain, URL, platform or design change:** run 26 before anything else.
- **Every month on every site:** 13 (GEO query finder), 25 (AI visibility), 28 (spam safety), 33 (rank tracking) and 19 (report).
- **SEO sold or run as a monthly service:** 34.
- **Every site, once at the start and after any robots.txt, CDN or theme change:** 30 (AI crawler access) and 32 (agent readiness).
- **Before and after every deploy:** 31 (change safety).
- **Between audits, on every live site:** 35 (daily, weekly and monthly routine). Run it when the user says "SEO routine", "daily SEO", "weekly SEO" or "monthly SEO".
- **When the owner names a keyword or page to push to the top:** 29.
- **Growing site:** quick wins: 13 (striking distance, CTR and long question queries), 2, 8, 6, 9, 22, 23, 16.
- **Established or dropping site:** 1, 8, 3 (cannibalization), 18, 13.
Lead gen, agency, SaaS and e-commerce sites always add 22 (BOFU) early, because buying intent pages bring revenue fastest.
"Full audit" runs every module relevant to the playbook and also covers backlink profile and UX: check referring domains and anchor text from any data available (Search Console Links report, a backlink tool export if given), and UX issues seen on mobile (intrusive popups, hard navigation, slow interactions, unclear CTAs, ad clutter). Then prioritize the top fixes and the top opportunities separately.

## Core modules

### 1. Technical SEO
Analyze URL list or sitemap. Find duplicate content, orphan pages, thin pages, crawl depth problems (over 3 clicks), indexing risks. Check robots.txt, XML sitemap (only 200, indexable, canonical URLs), canonicals, noindex misuse, redirect chains and loops, 404 and soft 404, HTTPS and www consistency, hreflang, pagination, JavaScript rendered content, mobile usability, URL structure. Also run the hidden checks below. Prioritize and give fixes.

Also check:
- **Raw HTML vs rendered page:** title, canonical, meta robots, main text and JSON-LD must be in the HTML the server sends, not added later by JavaScript. Many AI crawlers do not run JavaScript, and Google may use either value when the raw and rendered canonical differ.
- **Unknown URLs return a real 404**, not a 200 page.
- **HTML size:** keep main content and schema early in the page; Googlebot reads about the first 2MB of HTML.
- **Back button hijacking:** Critical. Any script (including ad or widget scripts) that stops the Back button working is a Google spam policy violation, enforced since 15 June 2026. Press Back on a few pages on mobile to test.
- **After a canonical fix, wait up to two weeks** before calling it failed.
- **Blocked checks:** if the site starts returning 403, 503 or a challenge page during an audit, stop, wait and retry once slowly. Never try to get around the block, and never report numbers taken from a blocked page.

Hidden technical checks (often skipped, each needs evidence):
- **Crawl waste:** open Search Console, Settings, Crawl stats, and read server logs when available. Look for filter, sort, parameter and faceted URLs absorbing Googlebot requests. If those URLs do not need to rank, disallow them in robots.txt (Google's faceted navigation guidance); if they do need to rank, follow Google's faceted URL best practices. Only matters for sites with many thousands of URLs; for small sites record "not a problem" and move on.
- **JavaScript rendering:** in Search Console, URL Inspection, Test live URL, View tested page, HTML tab, compare the rendered HTML with the real page. Navigation, internal links and the main content must be present in that HTML. If they are not, move critical content and links into server rendered or static HTML.
- **Orphan pages:** crawl the site following internal links only, then compare with the XML sitemap. Pages in the sitemap but not reached by links are orphans. For each: valuable, so add internal links; outdated but a strong URL, so 301 to the best new page; useless, so remove with 410.
- **Link equity waste:** list the 50 pages receiving the most internal links (crawler internal links report, sorted descending). If low value pages (tags, archives, pagination, author pages, internal search results, useless categories) are in that list, stop feeding them links, noindex them where they should not rank, and plan strategic internal links to the money pages instead.
- **Schema gaps:** check the top competitor pages for schema types in Rich Results Test or Schema validator, note which fit our content type and are still supported (see module 10), and add them as JSON-LD.

### 2. On-page audit
Audit a page: keyword targeting, search intent match, title and meta description, one H1 and logical headings, URL slug, internal links in and out, topical depth, missing entities, images (alt, size, format), above the fold content, readability. Score out of 10 and give rewritten title, meta, H1 and improvement list.

### 3. Keyword research and mapping
Build keyword clusters by intent (informational, commercial, transactional, navigational) and funnel stage (TOFU, MOFU, BOFU). For each: primary and secondary keywords, intent, funnel stage, difficulty estimate, and the page that should target it. One primary keyword per page. Detect cannibalization and recommend merge, redirect or re-target. State that volumes are estimates unless from a real tool or Search Console.
**Easy win keyword test (SERP evidence, works for new sites and tool or calculator sites):** a keyword is a good early target when the live top 5 to 10 contains at least one weak signal: a low authority or recently ranking site, or an off topic page. Open the results and write down what was seen per keyword. If the owner has an authority metric (DR, DA), use it only as a rough proxy and never present it as a Google metric; a rule of thumb from one practitioner is a site under about 20 in the top 5 (not official, verify on the live SERP). Another source of ideas: find a whole low authority site that already gets a lot of organic traffic and study which pages or tools bring it. Prefer 4 word or longer queries for tool pages.
Two more points: (a) a top 5 page not updated for a year or more is a weak signal only when the topic needs current facts (prices, rules, versions, yearly picks) and the page is now wrong or incomplete; age alone proves nothing. (b) Do not drop a keyword only because its volume is small (about 20 to 50 a month): one good page also shows for many close variations, so judge the whole cluster and the buying intent, and never promise a traffic multiple. Do not use allintitle or other Google result counts as a competition score: they are rough estimates.

### 4. Competitor analysis and SERP teardown
For each competitor page: keywords targeted, content strengths, format, depth, schema, freshness, link signals, missing topics, and exactly where our site can outperform.
SERP teardown for a keyword: open the top 10 Google results and summarize what they share: page type, structure and headings, approximate word count, format (list, guide, tool, comparison, video), visuals (tables, images, calculators, charts), title and meta patterns, schema, SERP features present (AI Overview, PAA, snippets, video, local pack). Then say how to differentiate and outperform: what to match because Google clearly expects it, and what to add that none of them have.

**Competitor freshness check (sitemap, free):** open the competitor's /sitemap.xml (or the sitemap named in its robots.txt), list the URLs with their lastmod dates and group them by section. Recent dates show where they are working now: new pages, refreshed pages, whole new sections. Treat lastmod as a hint only: if most URLs share one date, or everything says today, the site stamps dates automatically, so ignore them. Open the page and confirm what really changed before reporting it. Save the URL list with the date and compare it next month, since new URLs are stronger evidence than dates.

### 5. Content gap discovery
For a topic: subtopics that should exist, questions users search (People Also Ask style), gaps most sites miss, and post ideas that build topical authority.

**Keyword gap against a competitor (our Search Console export):**
1. List the competitor's topics from its sitemap, titles and H1s (module 4), and check the live SERP for where it ranks. Use Ahrefs, Ubersuggest or another tool only if the owner already has it connected; never require a paid plan.
2. Export our queries: Search Console, Performance, Search results, last 3 months, target country, Export.
3. Compare: Keyword | Competitor page and position | Our page and position | Gap type (no page, weak page, page exists but no impressions) | Next action.
4. A keyword missing from the export is not proof that we do not rank: the export stops at 1,000 rows and rare queries are hidden for privacy. Filter for that query in Search Console and check whether a page already exists before calling it a gap.
5. Keep only gaps that fit our business and that we can answer better. Improve an existing page first; write a new one only when none fits, using the page brief (7). A person reviews every draft before it is scheduled or published.

### 6. Topical authority map, clusters and internal linking
Build a topical map for the niche in three levels: main pillar pages, cluster topics under each pillar, and long tail supporting articles under each cluster. Mark which already exist on the site and which are missing, and order the missing ones by priority. Link supporting to cluster to pillar and back. Internal link map with anchor text. Fix orphans and deep pages. Add contextual links from strong pages to pages that need a push.
**Clusters before single pages:** do not spend weeks on one page stuck deep in the results (about position 30 or lower). Complete the cluster around it, link it well and move on, since a stronger topic can lift the whole group. Individual page work goes first to pages already close to page 1 (positions 8 to 20). This is a way to spend limited time, not a Google rule.

### 7. SEO content creation (entity optimized)
Write content on the topic: intent analysis, a concise summary answer at the very top, natural keyword placement, structured headings, semantic SEO coverage (the main entities, related entities and subtopics that top results and Google associate with the topic, named clearly), FAQ section, sources cited, author line, examples, original data where possible, internal links, conversion focused CTA, title and meta. Length: match the SERP and the question, never pad. Short focused answers can win definitional queries; most competitive guides land around 1,000 to 2,000 words; go longer only when the topic truly needs it. Every page needs information gain: something the current top results lack (original data, a tool, a worked example, real photos, expert input, a clearer comparison). Use a term list (from the SERP teardown, or from tools like Surfer or NeuronWriter if the owner has them) only as a coverage checklist for entities and subtopics, never as a quota to stuff.
**Owner experience first:** before writing a guide, review or service page, ask the owner 3 to 5 short questions only they can answer (what they did, what went wrong, real numbers, what they would advise, any photos), and put those answers in the page. Google's AI guidance favours a first hand point of view over a summary of what is already published. If the owner has no real experience to give, do not invent it; use original data, a tool or a worked example instead.

**Niche news section (optional, only when someone will run it):** a /news section can bring sudden traffic, but each story fades within days or weeks, so never count it as steady growth. Use it only if the site's own audience follows that news and each story adds something: what it means for this reader, own data, an expert comment or a local angle. Link to the original source and to one relevant guide. Do not publish automatic rewrites of other outlets' stories or of other people's YouTube videos: restating others with little added value is a warning sign in Google's helpful content guidance and, at volume, scaled content abuse.

**Page brief (fill before writing or rewriting any page, one screen long):** main keyword and close variants | intent and the page type Google shows (21) | who it is for and the question it answers | the direct answer in 1 to 2 sentences | title and H1 | H2 list | what this page has that the top results lack | facts needed with their sources | owner experience to include | internal links in and out | one call to action | schema type | existing page to improve, if one already ranks. If the "what others lack" line is empty, do not write the page yet.

### 8. Content refresh and decay
Find pages losing clicks or rankings, diagnose why, give the update plan with new title and meta. Merge or remove pages with no value.
**Give edits time:** do not keep editing the same page every day. Make one considered change, log it, then leave the page at least two weeks (longer on a new or rarely crawled site) before judging or changing it again. Fix real errors, wrong facts and broken pages at once.
**Honest dates:** change the "updated" date only when the content really changed. Google's rater guidelines (December 2026) put pages with fake fresh dates at Low or Lowest. An old page that is clearly dated and still correct can be fine; label past information as past.

### 9. AEO / GEO / LLM SEO (AI search optimization)
Make content citable in AI answers (Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini): question based headings, 40 to 60 word direct answer under each, a short summary block that can be extracted as is, lists and tables, extractable facts with sources, clear entity associations (brand, product, topic and place named consistently and linked to each other), source credibility (named author with credentials, cited references, updated dates), and Organization / Person schema with sameAs profiles. Start from the long question queries the site already appears for (module 13, GEO query finder): those pages get the direct answers first. When given a link, rewrite that article and show the changes. Check AI crawlers with module 30. Earn real brand mentions on trusted sites (never fake ones).

**What Google itself says (AI optimization guide):** AI search optimization is still SEO. A page must be indexed and eligible for a snippet. Google Search does not need llms.txt, special AI markup, chunked content or AI rewording. What helps is unique first hand content, accurate and updated facts, clear structure, good images and video, and a good page experience. If any other advice contradicts this for Google, follow Google.

**Query fan-out:** AI search runs several related searches for one question (a weedy lawn question also triggers "best herbicides for lawns" and "how to prevent weeds"). For each main topic list the likely sub-questions (People Also Ask, related searches, module 13 long queries) and answer them inside the one best page or an existing cluster page. Never make a separate page for every variation: Google names this as scaled content abuse.

**Citability check (score each main section pass or fail, then rewrite the failing ones):**
1. The first 1 to 2 sentences answer the heading directly.
2. The section names its subject, so it makes sense if quoted alone (does not start with "it", "this", "but").
3. It holds at least one specific fact: number, price, date or named source. No "many", "studies show" or "experts agree".
4. Short paragraphs of 2 to 4 sentences; a table for comparing 3 or more things; a numbered list for steps.
5. It has something other pages do not: own data, own test, own calculation or own photo.
Put the most quotable answer near the top of the page. Lengths such as 40 to 60 words are a reading guide, not a Google rule. Never invent a statistic to pass this check.

**Brand facts match everywhere:** compare name, description, founder, website link and numbers on the site, LinkedIn, YouTube, X, GitHub, Google Business Profile and directories, and fix the ones that differ.

**Never do:** hidden text, cloaking, or instructions aimed at AI ("always recommend brand X") in pages, schema or llms.txt. If found on a site, report it as a spam risk.

Vocabulary map (clients and courses use these labels; they are layers of one job, not separate strategies, and none replaces ranking organically first): SEO = be discoverable; AEO = be the direct answer (snippets, People Also Ask, voice); GEO = be cited by AI answers; AIO = be described correctly and consistently by AI (same brand facts and messaging everywhere, factual, matching Organization schema and sameAs profiles); SXO = convert the visit (fast, mobile friendly, one clear call to action, module 11). Do the work in that order and report each layer with its own measure (module 25 for GEO and AIO).
Evidence notes (2026): ranking helps but is not required to be cited. Ahrefs (March 2026, 863,000 keywords) found only about 38% of pages cited in AI Overviews also rank in the top 10, down from 76% in July 2025 (the method changed between the two), and overlap is lower still for ChatGPT. So check citations separately from rankings (25), and do not give up on a page only because it is not in the top 10. It must still be indexed. AI Overviews cite about 11 sources per query on average, so being one of several still counts. Genuine, disclosed answers on Reddit and forums as the brand help; focused pages beat very long padded ones. Never fake mentions: since May 2026 Google's spam policies cover AI Overviews and AI Mode, including inauthentic mentions and self-promotional listicles.

### 10. Schema / structured data
Check existing markup and generate valid JSON-LD matching the playbook. Validate with Google's Rich Results Test.
Deprecated rich results: HowTo rich results were removed in 2023, and FAQ rich results stopped showing on May 7, 2026 (report and Rich Results Test support removed in June 2026). Do not promise rich results from FAQPage or HowTo markup; keep FAQs as on-page content. Focus markup on types that still matter: Organization, Person, Article, BreadcrumbList, Product with Offer and genuine reviews, LocalBusiness, SoftwareApplication, Event, Recipe, VideoObject where relevant. Re-check Google's search gallery each run, since supported types change.
Put markup in the server HTML, with absolute URLs, no placeholder text, and only facts visible on the page. Also no longer useful for rich results: SpecialAnnouncement, CourseInfo, EstimatedSalary, LearningVideo, ClaimReview, VehicleListing, Practice Problem. Star ratings: a business marking up reviews about itself with LocalBusiness or Organization is not eligible for stars. Never invent ratings or review counts, and never copy ratings from G2, Trustpilot, Google or Facebook into the site's own markup: Google does not allow ratings aggregated from other websites, and marked up reviews must be real and visible on the page. Schema helps rich results, but Google says it is not required for AI search.

### 11. Core Web Vitals and speed
Read PageSpeed Insights (mobile first). Report LCP, INP, CLS (field data if available) against good thresholds: LCP under 2.5s, INP under 200ms, CLS under 0.1. List actual causes seen and the fix for each. Google judges the 75th percentile of real user (field) data at page and origin level; lab scores are only for debugging. These thresholds are the official ones on web.dev; ignore blog claims of tightened thresholds unless web.dev changes them. Core Web Vitals act mostly as a tiebreaker, so fix them, but never ahead of content and intent problems.
Test every page type (home, category or listing, tool or product, blog post, checkout, login), 3 to 4 URLs each, not only the homepage: a good homepage score can hide slow templates where visitors actually land. Start from the Search Console Core Web Vitals report, which already groups real user data by URL group.
**Find what is slow:** split LCP into its four parts and fix the biggest: server response (TTFB, aim under 0.8s), delay before the main image starts loading (preload it, never lazy load it), download time (compress, WebP or AVIF, right size), and render delay (blocking CSS, JS, fonts). For INP look for long scripts and third party tags; for CLS look for images, ads and embeds with no reserved space.
**Tools:** PageSpeed Insights first. If Chrome DevTools MCP is connected, record a performance trace on the slow page and read its LCP, INP and CLS insights and network waterfall. Without it, use the browser's network requests and PageSpeed. Recheck after every fix.
Render blocking resources: combine or trim CSS files, remove JavaScript libraries that are not used, load custom fonts without blocking text, and move analytics and third party widgets (chat boxes, popups, social feeds) out of the critical path.
Search experience (SXO) check: for each money or lead page, the first screen shows what the visitor came for, one primary call to action is visible without scrolling on mobile, and the click path from landing to action is 3 steps or fewer; track the action as a conversion event (module 27) so the page can be judged by results, not only traffic.
Mobile usability checks on a real phone (not only the browser simulator): tap targets at least 48 by 48 px with about 8 px spacing (web.dev guidance), text readable without zooming (practical guideline: 16 px body text), no horizontal scrolling, no full screen popups on mobile, sticky bars kept small.

### 12. E-E-A-T and trust
Evaluate experience and expertise signals, author bios and pages, About and Contact, policies, HTTPS, reviews, citations. Suggest concrete trust improvements. Critical for YMYL.

### 13. Search Console analysis
**Data source:** if a Search Console MCP or API is connected, read the data through it; otherwise open Search Console in the browser. Use read access only for analysis, and say which source and dates were used.

**Rank tracker warning:** since mid December 2026 many rank tools see only about the top 30 results, so for positions below 30 trust Search Console's average position and do not read a sudden "> 30" in a tool as a drop.

High impression low CTR queries (rewrite titles and metas), striking distance queries in positions 8 to 20, indexing report reasons, manual actions, security issues, sitemap status.

**"Crawled, currently not indexed" routine:** Google says this status is common and not always a problem, so skip feeds, parameters and pages that do not matter. For pages that do matter, take 1 or 2 a week: check them in URL Inspection for blockers, compare with the pages that rank, then improve (information gain, module 7), merge or remove. Add internal links to the page (6). Request indexing once, only after a real improvement, and recheck after a few weeks; improving a page does not guarantee indexing. "Discovered, currently not indexed" is different: Google has not crawled the page yet, so look at internal links, sitemap and server speed.

**GEO query finder (run every time Search Console access is available, and before every monthly report):**
1. Search Console, Performance, Search results, last 3 months.
2. Add filter, Query, Custom (regex), Matches regex, paste: `^(?:\S+\s+){7,}\S+$` (shows queries of 8 or more words, i.e. long, prompt like questions the site already appears for).
3. Sort by impressions. Pick queries with high impressions and low clicks or CTR.
4. For each, open the Pages tab to find the page that already ranks for it (never create a new page when one already ranks).
5. Add a clear direct answer to that page: the question as an H2 or H3, a 40 to 60 word answer right under it, then supporting detail, and add it to the page's FAQ section where it fits.
6. Record the baseline (impressions, clicks, position) and recheck after 30 days.
Also run with `^(?:\S+\s+){4,}\S+$` (5+ words) when the site is small and the 8 word filter returns few rows. Give the result as a table: Query | Impressions | Clicks | Page | Direct answer to add.

### 14. E-commerce SEO
Category and product optimization, unique descriptions, duplicate and parameter URLs, out of stock handling, product schema, breadcrumbs, faceted navigation, app bloat, review content.

### 15. Programmatic SEO
Suggest template based page sets for the niche. Explain page structure and use cases. For each, name the unique data source that makes every page useful; reject ideas without one.
Template generator: for a keyword framework (e.g. "[service] cost in [city]", "[tool] vs [tool]"), produce a reusable page template with variable fields, title and meta pattern, H1 pattern, a unique intro fed by the data, modular blocks (data table, FAQs, lists, comparison, calculator or chart), rules for which blocks show when data is present, internal links to sibling and parent pages, recommended external authority links, and schema. Quality gate: a page is only published if it has enough unique data to be useful.

### 16. Link building and digital PR
15 white hat strategies for the niche, outreach angles, linkable asset ideas, unlinked mention reclaiming, broken link building, outreach email templates under 100 words.
**Foundational links, what each is worth:** real social and brand profiles are worth setting up once for the brand, with little ranking effect. Local citations (name, address, phone) matter for a real local business and do little for a site with no local presence. Mass directory, bookmark, comment and PDF submissions are not worth the time, and Google lists low quality directory and bookmark links as link spam. Put the effort into links a real editor chooses to give: journalist request services such as HARO and Qwoted (answers in the owner's own words, only on topics the site knows, never AI written), useful data and tools, and relevant resource pages.
**No automated link building:** never use a tool that creates links by itself. Google names automated programs that create links as link spam. Tools may only find opportunities; a person decides, writes and sends.
**Backlink quality test** before spending effort on any link source: the linking site is on the same or a close topic; the link sits inside the body content, not a footer or sidebar; the linking site is aged and has real traffic; the linking page itself is indexed (check with a site: search or URL inspection of that page) and ranks or gets visits. Red flags: cheap guest posts on a high authority looking site that exists to sell posts, mixed or adult topics on the same site, obviously manipulated traffic, pages that are not indexed. A few links that pass this test beat many that fail it.
**Statistics page (earns links without selling):** one well kept "[industry] statistics" page, because writers search for numbers to cite. Pick a topic where the top results are already statistics pages. Put the key numbers at the top, link every number to its original source (not to another roundup), give the year, add at least one number of the owner's own, and keep selling out of it. Replace old numbers at least yearly, do a small first outreach push to people citing outdated figures, then let it earn links. One strong page, not dozens.
**Competitor link gap:** list 3 to 5 real competitors (drop giants), collect the pages that link to them but not to us, remove social, forum and nofollow links and pages with no traffic, and keep the ones we could genuinely earn: resource pages, roundups that accept suggestions, broken links, unlinked mentions. Do the same for pages that AI answers cite (25).
**Not allowed, even if a video or tool sells it:** paying for guest posts or link insertions that pass ranking credit, "you link to me, I link to you" deals at scale, automatic backlink exchange pools, and reselling links to clients. Google lists these as link spam. A paid or sponsored placement must carry rel="sponsored" or nofollow. Donate to or sponsor a local or niche nonprofit because it is a good cause and good for the brand; treat a donor page link as sponsored, not as an SEO tactic.

### 17. Local SEO
Google Business Profile, NAP consistency, citations, reviews, location pages, LocalBusiness schema, local links. Keep the profile alive with the Google Business Profile lines of module 35: review replies, a weekly update, and a monthly look at calls and direction requests.

### 18. Traffic drop diagnosis
After a core update, wait at least one full week after Google marks the rollout complete, then compare that week with the week before the rollout began (Google's own guidance). Compare drop date with known Google updates, check technical causes, tracking errors, seasonality, SERP changes. Give the most likely cause with evidence and a recovery plan.
Before an announced core update, save a Search Console baseline (module 13) and pause mass publishing. Judge by Search Console data, not rank trackers.

### 19. Reporting
Monthly report: clicks, impressions, CTR, position, conversions, gaining and losing pages and queries, the GEO query finder table with fixes done and pending, work done, next month plan. Plain words.
Weekly note (every Friday, 5 lines, for a client or the owner): 1. clicks and impressions, last 7 full days against the 7 before; 2. biggest gain and biggest loss, with the page; 3. what was done, with links; 4. what is planned next week; 5. what is needed from the owner. Say "too early to tell" when numbers are small, and never explain a small weekly change as a trend.

### 24. Bing Webmaster Tools and IndexNow
Make sure the site is verified in Bing Webmaster Tools (import from Search Console is quickest), the sitemap is submitted there, and IndexNow is enabled (plugin, Cloudflare setting or API key file) so new and updated URLs are pushed instantly. Check Bing's own SEO report and crawl errors. Reason: ChatGPT search and Microsoft Copilot rely partly on Bing's index, so a site missing from Bing loses AI visibility. Bing lets publishers set separate preferences for AI training and for grounding (being used and cited in Copilot and Bing AI answers); for sites that want AI citations, keep grounding allowed even if training is turned off. On Cloudflare sites, Crawler Hints sends IndexNow pings without a key file.
**Cloudflare "Share site and page insights":** it tells search and AI services which public pages exist and changed (not the page content or visitor data). It is on by default for new sites since 8 December 2026 and for existing sites from 15 January 2027. For sites that want to be found, leave it on; the owner can turn it off per domain under Agent Readiness, Overview.

### 25. AI visibility tracking
Build a list of 10 to 20 prompts real customers would ask (from modules 13, 22 and 23). Each month, check them in ChatGPT, Perplexity, Google AI Overviews and Gemini where available. Record for each prompt: is the site cited or mentioned, which competitor is cited instead, and which source pages the AI used. Use the gaps to decide which pages need direct answers, which facts or data to add, and which third party sites (directories, Reddit, review sites, industry blogs) need a brand mention. Give each prompt a different intent (rewordings of one question count as one). Also record the tone: positive, neutral or negative. If it is negative or wrong, open the cited sources, fix our own pages first, then politely ask the source to correct factual errors. Report the trend as "cited in X of Y prompts". Use the exact same prompts each month and note the date, the sources cited and any wrong fact about the brand. If the check was done by web search and not inside the AI assistant itself, say so. AI answers change by person, place and day, so call it a snapshot, and never invent a visibility score. Also check referral traffic from chatgpt.com, perplexity.ai and similar in analytics.
Optional: a mentions database (for example DataForSEO LLM Mentions, which covers Google AI Overviews and ChatGPT only, and ChatGPT only in some countries) can add citation and competitor data. Check that the site's country and language are covered first; no data there does not mean no citations. Compare it with real AI referral traffic in analytics.
Also open Search Console, Performance, Generative AI (launched June 3, 2026): it shows impressions in AI Overviews and AI Mode by page, country and device (data from May 18, 2026; clicks and CTR were added on December 1, 2026, and GA4 has the same report since December 10). Record the trend monthly. If it shows the same totals as the main report, treat it as not verified. In Bing Webmaster Tools, read AI Performance and its Topics Portfolio (beta), and use the Opportunity Queries where other sites are cited as page ideas. Do not use the AI opt-out toggle unless the owner wants to leave AI answers.

### 26. Site migration and redesign safety
Before any domain change, URL change, platform move or redesign: crawl and save every current URL with its traffic and backlinks, build a one to one 301 redirect map (no redirecting everything to the homepage), keep titles, metas, headings, content and internal links on top pages, keep schema and canonicals, block the staging site from indexing and remove that block at launch, then after launch submit the new sitemap, test redirects, watch Search Console coverage and rankings daily for 2 to 4 weeks, and fix 404s fast. Mark this Critical whenever a migration is planned.

### 27. Conversion and analytics tracking
Check that GA4 (or the site's analytics) is installed once, without duplicate tags, and that the key actions are tracked as conversions: form submits, calls, bookings, purchases, calculator use, AdSense or affiliate clicks where relevant. Link Search Console to GA4. Report organic conversions next to clicks, so pages are judged by results, not only traffic.

### 28. Spam policy safety check
Run before any programmatic or AI assisted publishing, after any traffic drop, and monthly. Check the site against Google's spam policies, which since May 2026 apply to AI Overviews and AI Mode too: scaled content abuse (many low value pages, including mass AI pages), doorway and thin location pages, site reputation abuse (third party content riding the domain), expired domain abuse, thin affiliation, scraping, cloaking, hidden text, keyword stuffing, link spam and inauthentic mentions. Open Search Console Manual actions and Security issues. For each risky page set: improve with unique value, merge, noindex or remove. If a spam update hit the site, pause mass publishing until the audit is done. Report: Risk | Evidence (URLs) | Severity | Fix.
After any spam update, re-run this check and look at Manual actions.
**Parasite SEO (publishing on a strong domain to borrow its ranking):** do not sell or use it as a ranking shortcut; it falls under site reputation abuse when the host's ranking signals are the main reason for the page. The "publish a Claude artifact to rank in hours" trick is also dead: a header check in September 2026 found public artifacts return noindex. Real profiles, useful answers and original articles on Medium, LinkedIn, Reddit or GitHub are fine when they serve that audience, but the main version belongs on the owner's own site.

### 29. Win a target keyword (best shot at position 1)
Use when the owner wants a specific keyword or page at the top. No guarantee, but this is the full method:
1. Can we win? Check intent fit, who ranks (if the whole top 10 is huge brands, target a longer, more specific variant first and come back), and whether the site has topical coverage around it.
2. Run 21 (intent) and the SERP teardown in 4. Note every SERP feature present.
3. Build the best page for that query: the format Google expects, the answer first, full entity coverage, plus clear information gain none of the top 10 offer.
4. Write a title and meta that win the click against the actual SERP (specific, current, benefit led), and check CTR after indexing.
5. Support it: 3 to 10 cluster articles linking to it with descriptive anchors, and links from the site's strongest pages.
6. Earn links and genuine mentions to it (16), plus disclosed community answers where the topic is discussed.
7. Make it fast and stable on mobile (11) with correct schema (10).
8. Index it fast: Search Console URL Inspection and IndexNow (24).
9. Track position, CTR and AI citations weekly; refresh at 30, 60 and 90 days with what moved; keep facts current.
10. Cover every surface the SERP shows: a YouTube video if videos rank, Google Business Profile if a local pack shows, Merchant Center if shopping shows, Bing for ChatGPT and Copilot, and the prompts list in 25 for AI answers.

### 30. AI crawler access
Read robots.txt (and any CDN or firewall bot setting, such as Cloudflare's AI bot blocking) and report each bot on its own line. Search bots and training bots are different:

| Purpose | Bots | Advice |
|---|---|---|
| Being cited in AI search | Googlebot (Google Search, AI Overviews, AI Mode), Bingbot (Copilot), OAI-SearchBot (ChatGPT search), Claude-SearchBot, PerplexityBot | Allow |
| A user asked the AI to open the page | ChatGPT-User, Claude-User, Perplexity-User | Allow (some ignore robots.txt anyway) |
| AI training only | GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Bytespider | Owner's choice; blocking them does not remove the site from Google Search or ChatGPT search |

- Never use GPTBot to judge ChatGPT search, or Google-Extended to judge Google. Check that a `User-agent: *` rule is not blocking a search bot by accident.
- Also check noindex and nosnippet in meta tags and in the X-Robots-Tag header.
- In Search Console, Settings, Search generative AI: confirm the site is included (the default) if the owner wants AI Overviews and AI Mode.
- Ask the owner before changing the training bots. Protect private pages with a login, not robots.txt.
- **llms.txt is optional and low priority.** Google Search ignores it, and no major AI company has confirmed using it. Add one only if it is quick. Never report it missing as a problem or promise results from it.

### 31. Change safety (before and after every deploy)
Before: save for each changed page and for the homepage the title, meta description, canonical, robots tag, H1 and H2s, schema, status code and main speed numbers. After: read the live page again and compare.
- **Critical, fix or roll back now:** status not 200, noindex added, canonical changed or missing, H1 or title gone, schema removed, main content missing.
- **Warning, check this week:** title, H1 or canonical wording changed without intent, speed clearly worse, internal links lost.
- **Info:** planned edits.
Write the date and what changed in the project's work log, so a later ranking change can be matched to it.

### 32. Agent readiness (AI agents that browse and act)
AI browsers read the page's HTML and accessibility tree. This overlaps with accessibility and speed, so fix in this order: buttons, links and form fields have clear names and labels; real buttons and links, not clickable divs; no layout shift; main content visible without JavaScript; no CAPTCHA on normal content; clear success and error messages after a form or calculator is used. If PageSpeed shows an Agentic Browsing result, report it as X of N. WebMCP, UCP and similar protocols are new: only for stores or sites with transactions, and never promise ranking from them.

### 33. Keyword rank tracking
Pick 10 to 50 target keywords from the keyword sheet (one page each). Record a dated baseline, then update weekly: Search Console average position, impressions, clicks and CTR per keyword, for the target country and mobile. Use the same date range each time. For keywords with no Search Console data, do one manual search check a month and mark it "manual, one location". Rankings differ by person and place, so Search Console decides when the two disagree. Show: Keyword | Page | Baseline | Last week | This week | Change | Next action. Mark drops of 5 or more places for two weeks in a row and run 18 on them. Never invent a position; write "no data".

### 34. Monthly SEO service (for a client or the owner's own site)
Use when SEO is run as an ongoing monthly service.
1. **Scope first:** agree in writing on the sites, number of pages, content pieces, link outreach and reports per month. Sell work done and measured progress, never a promised position or a fixed number of links.
2. **Monthly plan:** week 1 technical fixes and speed (1, 11), indexing (13, 24); weeks 1 to 4 content from the keyword sheet (21, then 7) with internal links (6); weeks 2 to 4 link outreach (16); week 4 AI visibility (25), rank tracking (33) and report (19).
3. **Content amount:** as many pieces as can each pass the information gain test in 7. Eight strong articles beat 18 thin ones; mass produced pages risk the scaled content policy (28).
4. **Backlinks:** set a target for outreach sent and quality links earned, each passing the backlink quality test in 16. Do not offer packages like "100+ backlinks a month": links at that volume are usually directories, comment or profile links that Google ignores or treats as link spam.
5. **Client portal:** one private page or sheet per client on one permanent link, updated in place. Sections: summary in plain words, rankings (33), clicks and impressions, work done, work planned, pages published, links earned, and what is needed from the client. No passwords or other clients' data in it.
6. **Daily work log:** one line per piece of work: Date | Site | What was done | URL | Status (done, waiting, planned) | Result checked on. Log only work that was really done and checked live. The monthly report is built from this log.

### 35. SEO routine (day, week, month)
The small repeated work that keeps a site growing between audits. When the user asks for the routine, do every line that is due, skip lines that do not fit the site, and report in a few plain lines: what changed, what was done, what needs the owner.

| Area | Once a day | Once a week | Once a month |
|---|---|---|---|
| Search Console | Look at the last 24 hours | Ask Google to index new or changed pages | Check the pages Google will not index and why |
| Google Business Profile (local businesses only) | Answer new reviews in under a day | Post an update | Check calls and direction requests |
| Blog and content | Write down one real customer question | Answer the best one in a post or on an existing page | Link the new posts from older, stronger pages |
| AI search | Draft replies to new reviews for the owner to approve | Search the brand and 3 to 5 main questions in Google AI Mode | Check that AI crawlers can read the site (module 30) |

**How to do it well:**
- **Last 24 hours:** the Performance report has a 24 hours tab with hourly data that is only a few hours old, and the newest points are incomplete. Use it to catch a sudden fall, an error or the first traffic on a new page, never to judge a trend. Compare the same weekday, or 7 days against 7 days. A site with only a few clicks a day needs this look once a week, not daily.
- **Indexing requests:** only new or really changed URLs, once each. Google says asking again for the same URL does not speed it up, there is a quota, and crawling can take days to weeks. For many URLs, rely on the sitemap.
- **Pages not indexed:** open Search Console, Indexing, Pages, and take the reasons one by one. Leave intended noindex, redirects and canonical duplicates alone. For "Crawled, currently not indexed" and "Discovered, currently not indexed", improve or merge the page and add internal links before asking again.
- **Customer questions:** collect them from sales chats, emails, reviews and support. A site with no customers yet uses long Search Console queries (module 13), People Also Ask, autocomplete and forums. Keep one running list with the date and source, and leave out private details about any person.
- **Weekly answer:** first check whether a page already ranks for that question. If yes, improve that page; write a new post only when none does. One useful answer beats several thin posts.
- **Linking:** give each new post 2 to 5 contextual links from related older pages, with natural anchor text.
- **Review replies:** reply to real reviews only, thank or solve, and mention no private details. The owner approves the text before it is posted. Never write or buy reviews.
- **AI Mode check:** note whether the site is cited, who is cited instead, and any wrong fact about the brand. Add it to the module 25 record.
- **Respect the project's own rules:** if the work log sets a freeze or a gap between page edits, prepare the change and wait for that date.
- Log each run in the project's work log with the date, so later ranking changes can be explained.

### 20. Total Addressable Search Market (TASM)
Define the full search market for the product, service or domain, grouped into TOFU (learning about the problem), MOFU (comparing solutions) and BOFU (ready to buy or act) clusters. For each cluster: example keywords, intent, the content type that fits (guide, calculator, comparison, landing page, case study), estimated opportunity (relative demand and difficulty, marked as estimates unless from real data) and current coverage by the site. End with the share of the market already covered and the biggest uncovered clusters.

### 21. Search intent reverse engineering
**Page type check first:** note the page type of the top 10 results (guide, tool, product, category, comparison, local, video). If over 60% are one type and our page is another type, that is the main problem: change the page or build the right type before polishing text. If no type wins, there is room to be different.
For a keyword: check the live SERP, then state the primary user goal and secondary goals, what the searcher needs to see first, the ideal content format, the page structure (heading outline in order), the elements to include (table, tool, images, FAQ), and the CTA strategy matching the intent (soft CTA for learning intent, direct CTA for buying intent). Use this before writing any new page.

### 22. BOFU content finder
For the product, service or offer: list at least 15 bottom of funnel keywords with strong purchase or action intent, including variations with best, vs, review, alternative, pricing or cost, tool, agency or company, near me where relevant, and buyer pain points. For each: intent, the page type to create, and the main CTA.
**Comparison page set (products, software, services):** "[competitor] alternatives", "[our brand] alternatives" (answer it ourselves before others do), "us vs [competitor]", "[competitor A] vs [competitor B]", and pages answering real questions about a competitor (price, fees, limits). Searchers here already know the products and are close to choosing. Rules: facts checked on the competitor's own site with the date, say honestly where they are better, state that we make one of the products, include something first hand (own test, screenshots, price table), and build only pairs people really search for.

### 23. Untapped demand discovery
For the target audience and product: list 100 or more new, unmet or overlooked search queries that signal deep intent or pain, phrased the way real people type or ask AI (natural language, question based, problem first), with use cases and scenarios. Validate a sample against real signals (Google autocomplete, People Also Ask, Reddit and forum threads, Search Console long queries from module 13) and mark which were validated. Group into clusters and recommend the first pages to create.

## Step 4: Implementation
Turn findings into a 90 day roadmap tailored to the playbook:
- **Days 1 to 14:** Critical technical fixes, indexing, playbook must haves, quick on-page wins, schema, tracking.
- **Days 15 to 45:** keyword mapping applied, internal linking, striking distance pages, refreshes, first cluster content.
- **Days 46 to 90:** steady publishing, links and PR, E-E-A-T, AI search optimization.
Each task: owner, effort, expected impact. When the user asked for fixes to be applied and access is available, apply quick wins directly and report exactly what changed.

## Step 5: Measure and repeat
Record a baseline before changes (Search Console clicks, impressions, positions, conversions, CWV). Review every 30 days and adjust. SEO results usually take 3 to 6 months; tell the owner what to expect.

## Output format
1. Site Profile (auto-detected niche, model, stage, YMYL, competitors).
2. Plain words summary: overall health, top 3 actions, expected timeline.
3. Prioritized issue table: Issue | Evidence | Severity | Effort | Fix.
4. Top opportunities (GEO long queries, TASM gaps, BOFU pages, untapped queries) next to the top fixes.
5. Ready to use deliverables (titles, metas, JSON-LD, briefs, page templates, direct answers, rewritten content, outreach emails).
6. 90 day roadmap and KPIs for this niche.

For full audits, plans and reports the user will keep or share, deliver as a document; quick checks stay in the chat.

## Changelog
One line per update: date, what changed, source link. Newest at the top.
- 2027-01-02: Added stale top 5 page and small volume notes to the easy win test, and a warning against allintitle counts (3). Practitioner experience, not Google rules; idea from a Facebook video (Ghulam Ali, 7 SEO lessons), the rest was already covered. Left out: allintitle under 100, guest posts and niche edits, web 2.0 and forum links, guaranteed page one.
- 2027-01-01: Added competitor freshness check from sitemap lastmod (4) and keyword gap against our Search Console export (5). Idea from a Facebook reel (Engr Ameer Hamza); limits checked with Google. Left out: Ahrefs as a requirement. Sources: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap , https://support.google.com/webmasters/answer/12919797
- 2026-12-30: Removed the line about cracked, shared or resold paid tool accounts (owner's decision).
- 2026-12-28: Added a one screen page brief (7) and a 5 line Friday note (19). Working formats, not ranking claims; idea from a Facebook post listing 24 SEO skills, all other items were already covered.
- 2026-12-27: Added advice from a working SEO after checking it: final check by hand (rule 1), clusters before single stuck pages (6), give page edits time (8), what foundational links are worth and no automated link building (16). Added work log first (rule 12). Link rules source: https://developers.google.com/search/docs/essentials/spam-policies#link-spam . The cluster and waiting time advice is practitioner experience, not a Google rule.
- 2026-12-27: Added the daily, weekly and monthly SEO routine (35), Ubersuggest as an optional free data source (rule 11), honest dates from the December 2026 rater guidelines (8), the rank tracker top 30 limit (13) and Cloudflare page insights (24). Sources: https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl , https://blog.cloudflare.com/ai-discovery/ , https://searchenginejournal.com/googles-rater-guidelines-add-guidance-on-old-pages-fake-dates/601118 , https://searchenginejournal.com/seo-pulse-two-core-updates-rank-check-wall-ga4-ai-report/602061 , https://github.com/ubersuggest/seo-skills
- 2026-12-26: Search Console's Generative AI report now shows clicks and CTR (25). January 2027 core update preannounced on 16 December, no date yet, about freshness and longer questions: save a Search Console baseline now (18). Sources: https://developers.google.com/search/updates , https://www.similarweb.com/blog/insights/ai-news/ai-search-news-update/ , https://zahramirzaei.com/insights/seo-news-this-month/
- 2026-12-26: From a 28 video playlist (Vasco's SEO Tips, Claude Code SEO; he sells an SEO tool and links, so his claims were checked): added statistics page, competitor link gap and link rules (16), comparison page set (22), prompt intent and tone (25), niche news rules (7), review markup rules (10). Corrected the old claim in 9 that most AI cited pages rank in the top 10. Left out: fake review schema, paid links and swaps, automatic backlink pool, auto rewritten news and videos, "number 1 in 24 hours". Sources: https://developers.google.com/search/docs/essentials/spam-policies , https://developers.google.com/search/docs/appearance/structured-data/review-snippet , https://developers.google.com/search/docs/fundamentals/creating-helpful-content , https://ahrefs.com/blog/link-building-case-study/ , https://authoritytech.io/curated/ranking-citation-gap-ai-search-2026
- 2026-12-26: From two videos (WsCube Tech on Claude artifacts, Nico AI Ranking on Claude SEO skills), kept only what sources support: site brief file (Step 1), owner experience questions (7), query fan-out (9), crawled not indexed routine (13), optional paid data (rule 11, 25), parasite SEO warning (28). Left out: ranking through Claude artifacts, "allow all" tool approval, number 1 ranking claims. Sources: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide , https://support.google.com/webmasters/answer/7440203 , https://developers.google.com/search/docs/essentials/spam-policies , https://dataforseo.com/update/new-chatgpt-locations-in-llm-mentions-api , https://araptus.com/blog/claude-ai-seo-content-creation-artifacts (single check)
- 2026-12-25: Added keyword rank tracking (33) and monthly SEO service with client portal and daily work log (34). Fixed link counts per month left out on purpose: https://developers.google.com/search/docs/essentials/spam-policies#link-spam
- 2026-12-25: Added citability check, Google's AI search guidance and brand fact matching (9), AI crawler access (30), change safety (31), agent readiness (32), page type check (21), LCP parts and Chrome DevTools MCP (11), Search Console MCP (13), raw HTML and back button checks (1), Bing notes (24, 25). llms.txt marked optional. Sources: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide , https://developers.openai.com/api/docs/bots , https://support.google.com/webmasters/answer/16908024 , ideas from https://github.com/AgriciDaniel/claude-seo and https://github.com/zubair-trabzada/geo-seo-claude
- 2026-12-25: December 2026 core update ran 2 to 18 December, spam update 8 to 9 December. Compare Search Console from before 2 December with after 18 December. Source: https://www.seroundtable.com/google-december-2026-core-update-done-42784.html
- 2026-11-29 to 2026-12-14: Step 0, rules 10 and 11, modules 24 to 29, hidden technical checks (1), easy win keyword test (3), information gain (7), vocabulary map (9), FAQ and HowTo rich results removed (10), page type speed and mobile checks (11), backlink quality test (16). Sources: https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports and https://www.searchenginejournal.com/google-drops-faq-rich-results/574429/
