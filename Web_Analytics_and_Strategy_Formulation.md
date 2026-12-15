# Web Analytics & Strategic Formulation — Exam Study Pack (3 Parts)

**PGPDMMC | Semester III**

This pack follows the same three-part structure as the supplied exam-pack examples. The combined notes below preserve the available syllabus-aligned study edition and its source labels.

## Source labels and accuracy
- Preserve the original `[Class]`, `[Class example]`, `[Course guide]`, `[AI Study Support]`, `[Synthesis]`, `[Gap]`, `[Verify]` and `[Source unclear]` labels wherever present.
- Do not treat AI study support or syllabus-only explanations as professor-taught material.
- Where source material is incomplete, ambiguous or unavailable, retain the gap rather than inventing class content.

---

# PART 1 — COMBINED MASTER NOTES

# Web Analytics & Strategic Formulation — Exam Study Pack (3 Parts)

Structure follows the official course guide (Units 1-8). Sources: `Web_Analytics_and_Strategy_Formulation.md` and `Web_Analytics_and_Strategy_Formulation_New_Material_Oct_2026.md`. Not available: the 109-page slide deck, lecture PDFs, the user's images, older note versions. Labels: **[Class]**, **[Class example]** (classroom threshold, not a universal benchmark), **[Verify]** (platform behaviour that changes), **[Source unclear]**, **[Gap]**.

**Subject move:** Master-note Lecture 9 (Google Ads campaign types, Performance Max, Keyword Planner, ad groups, match types, negative keywords, GDN CTR benchmark) belongs to **Digital Media Planning & Buying** and is *not* repeated here (see that edition, Unit 7). Measuring results of those campaigns stays here. The master note also lists "Google Products/Platforms Discussed" (Ads, AdSense, GDN, AdMob, DV360, Business Profile, Merchant Center); these are kept here only as a one-line list in 1.4 and cross-referenced to Media Planning.

---

## Unit 1 — Web Analytics

### 1.1 What is analytics? [Class]
"Analytics = story with data": story backed by data, make projections, use intelligence to make decisions with reason. **Web analytics** is the systematic measurement and analysis of website/app behaviour to understand journeys and improve decisions.
- **Data types:** web and app = **first-party data**; Google/Meta Ads = **second-party data** (as stated in class). [Possible discrepancy: second-party data is usually defined as another organisation's first-party data shared directly; check with the professor.] Meta's **Pixel** (like Google's tag) tracks a user's journey for ad platforms.

### 1.2 Tools by purpose
- **Google Analytics 4 (GA4):** on-site/app behaviour: users, sessions, time spent, pages, events, acquisition, engagement, conversions/leads/sales.
- **Google Search Console:** search performance: keywords/queries, impressions, clicks, CTR, average position, indexing context. It can be linked to GA4 to view both datasets together.
- **SEO audit tools:** **SEOptimer** (site SEO audit), Ubersuggest, AnswerThePublic, Ahrefs diagnose issues but do not replace analytics.
- **Similarweb**, **TasteWP**, **Google Tag Manager (GTM)**, **Google Analytics Debugger** (see 1.5, 1.6).
Class activity: choose a popular website, run a SEOptimer report, identify ten insights and recommend actions (team size 3-4 per class instruction, if still current).

### 1.3 SEO analytics [Class]
- **Ubersuggest:** search volume represents demand; long-tail keywords suit FAQs and blogs. With demand and low supply, for a keyword important to the client, keyword difficulty is low. Plan SEO from demand, supply and keyword importance. **AnswerThePublic:** keyword research; results by frequency; usable for AI prompts.
- **Ahrefs and backlinks:** checks backlinks, helps outreach and competitor differentiation. Prefer sites with better **Domain Authority**; a free Domain Authority Checker exists.
- **Rank Math, Yoast, All in One SEO** (three popular WordPress plugins). Rank Math steps: search Rank Math SEO, connect the account, activate. It edits the **snippet** (title, description, permalink). The **permalink** is the page URL and should contain the search keyword; the keyword should also appear in the first 10% of the content. Add internal links (own domain) and external links; links are **follow** by default unless marked `nofollow`. Make titles friendly with words such as top, best, browse words, positive keywords, best sources.
- **Core Web Vitals** (user experience): **LCP** (loading speed of the largest visible element), **INP** (responsiveness after an interaction), **CLS** (layout stability). Note: INP replaced FID as the responsiveness metric in March 2024 (master-note fact-check, [Verify]); the AI lecture notes still list FID.
- **Website performance:** page weight affects load speed (e.g. 10 images × 100 KB vs 160 images × 10 KB). **JavaScript** is the interactivity "brain"; **CSS** handles look and layout.
- **Google vs SEO analytics** (guide question): Search Console covers search visibility before the click; GA4 covers behaviour after arrival. [Synthesis from the tool descriptions above; the professor's exact framing was not available.]
- **AI brand visibility** (see Unit 7).

### 1.4 Google products named in class [Class]
Google Ads (paid advertising), AdSense (publisher monetisation), GDN (display inventory), AdMob (mobile app ads), DV360 (programmatic display/video), Google Business Profile (local presence), Merchant Center (shopping ads), Search Console (SEO data). Buying and campaign details: see Media Planning.

### 1.5 How GA4 collects data [Class]
GA4 drops a **cookie** on landing. Flow: user lands → GA4 → cookie → data tracked → sent to GA4 servers → processed → report. Captured: time, location, device, page, product, duration. The master note lists name, gender and email/login as possible cookie data but notes they only appear if the site itself collects and passes them to GA4. [Verify privacy/compliance]
**Reasons data may not be collected:** cookie consent rejected; incognito/private mode; site not loading correctly (blocks the tracking code); cache issues.
**Implementation:** the GA4 code must be on every page you want measured. **GTM** is a dashboard to manage multiple tags. **GA Debugger** is a browser extension verifying the code fires. 
**WordPress setup (three techniques):** (a) plugin; (b) GTM; (c) direct Google tag placed immediately after the opening `<head>`. Shared header file → edit once; independent landing page → add the tag separately. **TasteWP** creates temporary WordPress test sites (create a site, open the WordPress admin, install plugins, test). Flow: create/access site → add plugin or tracking method → connect GA4 → set up events → test and analyse. Direct tag flow: GA4 web data stream → Google tag → site `<head>` → data collection.

---

## Unit 2 — Use cases and examples

Guide use cases: customer acquisition analysis, personalised marketing, content customisation, subscription retention, loyalty programme, checkout improvement, customer journey mapping and analysis, CLV optimisation, cross-selling and upselling. Class coverage is by example rather than listed use cases:
- **Acquisition:** User Acquisition report (by user) vs Traffic Acquisition (by session); the professor noted **sessions matter more for reporting**.
- **Checkout/purchase journey:** e-commerce events (Unit 3.4); class exercise questions below.
- **Retention and lifetime value:** day-7 retention, continuous users, 120-day order value; **average 120-day value = total spend ÷ users** (example: 100 users spent ₹32,000 → ₹320).
- **Subscription retention, loyalty, personalisation, cross-/upselling, content customisation:** [Gap: no class notes in this subject; lifecycle strategy sits in E-Commerce]. Cross-reference the E-Commerce edition for lifecycle strategy.
- **Pepperfry WhatsApp-offer UTM example** (new material): see 3.3.

### 2.1 GA4 practice exercises [Class]
Demo data: Google Merchandise Store. Exercise sets as given in the notes:
- *User Acquisition (1-31 August):* best source/medium by engaged sessions and average engagement time; by returning users; by event count; by add to carts; strongest purchase potential excluding Direct/(none) and Google/organic; compare with the previous period for gain/loss in purchase share.
- *Cohorts:* highest day, weak days of the week, highest week for new users, third-highest revenue source/medium.
- *Non-Google campaigns:* highest engaged sessions, third-highest add-to-carts, which to increase budget for.
- *Monetization:* sort by items viewed; products with many add-to-carts but poor sales and why; Google Marine Layer 1998 Pullover; why the Google Recycled Canvas Tote has more add-to-carts than items viewed; top male-revenue product; show that 18-24 year olds intend to buy but do not purchase.
- *Purchase journey:* mobile vs desktop add-to-cart skew; why Chrome outperforms other browsers.
- *Retention:* why day-7 average time spent is usually better than day 1; which of Direct/Organic/Paid has the highest 120-day order value.
The notes record partial answers for an earlier exercise (for example 6 August, Sat and Sun, 23-29 August, referral; non-Google campaigns: organic, referral/ref-analytics.appspot.com), but the question sheet is incomplete, so the answers are not reproduced as a key. [Source unclear] Descriptive data does not prove causation.

---

## Unit 3 — Web analytics metrics

### 3.1 Sessions and engagement [Class]
- **User/visitor:** a person; **session:** a 30-minute tracking window (repeat visits within 30 minutes = same session; after 30 = new). The default timeout is 30 minutes, adjustable up to 7 h 55 min. [Verify current GA4 settings] GA4 cannot see what a user does after leaving.
- **Engaged session** (any ONE, OR logic): stays 10+ seconds; completes a key event/conversion; views 2+ pages/screens. [Verify against current GA4 documentation]
- **Bounce rate:** leaves without meaningful action; the industry focus has shifted to engagement. A single user can have multiple sessions: always state the denominator.
- **Events:** any trackable action (page load, scroll, video watched, search, form submission). **Default** events are automatic; **custom** events are marketer-defined. Key question: which actions are valuable to the business? **Conversion** (renamed **Key event** in 2024, [Verify]) = business-valuable action.
- **Enhanced measurement:** auto-collects scrolls, site search, outbound clicks, video engagement, file downloads, form interactions, once **enabled at the web data stream** (not just by creating a property). Scroll insight: if users reach the bottom, add useful content there; if not, improve the top. Outbound clicks are tracked up to the exit, not on the third-party site. Form drop-off (Name → Email → DOB → drop) may signal friction (too many fields, sensitive info, UX, trust). Carousels, logins, pop-ups, social embeds and third-party links often need custom event setup.
- **Event conditions** taught: URL-based, click-based (examples, not the only GA4 event categories; GA4 also has automatic, enhanced, recommended and custom events).

### 3.2 Channels, sources, landing and exit pages [Class]
Journey: **Source → Landing page → Website journey → Exit page.** **Channel** = broad group (Direct, Organic Search, Paid Search, Social, Referral, Other, **Unassigned**); **source** = specific origin (e.g. Facebook). **Landing page** = first page of a session (any page, not only the home page); **exit page** = last page before leaving (closing the browser, a third-party link, inactivity).
- **Unassigned** appears when GA4 cannot identify the source; e.g. WhatsApp link clicks may show as Direct or Unassigned depending on the system. Unassigned has grown as tracking evolved; older systems dumped more into Direct. Direct and Unassigned are not interchangeable.
- **Referral:** traffic from a link on another site. **Direct:** typed URL or bookmark, but the user may have found the site elsewhere first. **Search vs Direct:** a brand-name Google search and click = **Organic Search**, not Direct.
- **Paid search** = Google Search text ads; **display** = banner ads.
- Two websites' analytics do not automatically reconcile: ask for screenshots when a blogger says "I sent you X visitors."
- Unexpected international traffic (e.g. 20-25% outside India for an India-only business) can signal spam/bot traffic.

### 3.3 Metrics discussed and class benchmarks [Class example]
- Visit duration: example 2.5 minutes; **"more than 2 minutes is good"**. Pages per visit: example about 6; **"more than 3 is healthy"** (varies by site type). These are classroom thresholds.
- NMIMS site example: about 50% desktop and 49% mobile (unusual); education sites skew desktop because of forms and high-value transactions; first-time visitors lean mobile, repeat visitors lean desktop; channel split about Direct 41% and Organic Search 44%.
- Improve duration: comparison tools, interactive elements, videos, mobile formatting, internal navigation prompts. Increase pages per visit: related/recommended products, simple forms (2-3 fields), short snippets and bullets, clickable elements that are really clickable, more pathways.
- Landing page sessions and bounce: classroom examples use sorting by sessions and a **60% bounce / 600 session** investigation threshold, not a universal benchmark.
- The guide's list (abandoned cart rate, AOV, revenue per visitor, cart conversion rate, product views, product conversion rate, sales by category/source, coupon usage, return rate, CLV, page views, unique visitors, average session duration, pages per session, new vs returning, device, geography, browser/OS, CTR, exit rate, user flow) is only partly in the notes. Taught: sessions, engagement time, engaged sessions per user, bounce, new vs returning, device, geography, landing page, exit, key events, purchases, add-to-cart, 120-day value. [Gap for the rest]

### 3.4 E-commerce events [Class]
Discovery/browsing: `view_item_list`, `select_item`, `view_item`. Cart: `add_to_cart`, `remove_from_cart`, `view_cart`. Checkout/purchase: `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`, `refund`. **Promotion** = marketing banners (e.g. home page). **Transaction analysis** uses item ID and transaction ID. For WordPress/WooCommerce use plugins or GTM. Purchase journey: discovery → product → cart → checkout → purchase.

### 3.5 Annotations, comparisons, filters
**Annotations** add notes to reports (traffic spikes/dips, campaign launches, product launches). **Comparison** evaluates data subsets side by side; **filters** narrow data. Reports can be customised and shared.

### 3.6 GA4 Explore, dimensions and metrics [Class]
**Property** = the asset tracked. **Dimensions** describe categories (usually rows: country, age, device category, landing page, language); **metrics** are numbers (columns: purchases, add-to-carts, sessions, engagement, revenue, bounce rate).
**Class exercise:** open Explore → simple exploration → add Country as a dimension → add Purchases and Add to carts → Country in rows, metrics in values → review → add a second dimension or segment only after the base report works → try visualisations. Comparisons: All users vs Direct traffic; Mobile vs All users; Country × Device category for the highest purchase count; Landing page + sessions + bounce rate sorted by sessions. Start with one dimension and one metric; answer a clear question; **path exploration** shows navigation sequences and points where users leave. Practice checklist: report with two dimensions and two metrics; add a segment and compare; find the top country/device combo by purchases; find high-session landing pages and inspect bounce; change the visualisation and explain which view shows the pattern best. Describe what a report shows and what action is worth testing; do not claim causation.

### 3.7 Audiences vs segments [Class]
- **Audiences:** user groups defined using dimensions and/or events, configured for an ongoing use case such as remarketing, including when used with Google Ads where integrations, consent and policy allow. Examples: age 18-24 (dimension); viewed a particular product or tattoo page (event); the combination.
- **Segments:** ad-hoc groups used in Explore to analyse historical data; act like filters; creating one does not create a remarketing audience.
- Use segments to investigate what has happened; audiences for future activation. The 30-day lookback mentioned in class depends on configuration; do not assume every audience backfills. [Verify in account]
- Audience analysis example (Lecture on SEO): an audience view of non-purchasers, adding age, and an unknown/25-34 group; the US and a Chinese-speaking market contributing to purchases. The example is fragmentary. [Source unclear]

### 3.8 Real-time and acquisition reports [Class]
GA4 tracks **properties you own** (not third-party social platforms). **UTM parameters** (on links) ≠ **GA4 tracking code** (on-site behaviour). **Real-time** shows the last 30 minutes (useful to verify a new campaign or tag). Reports: Real-time Overview, Geography, Events, Event Count (noisy; filter), Key Events, User Acquisition, Traffic Acquisition (by session), User Acquisition Cohort (purchase value trends over 120 days), Lead Acquisition, Non-Google Campaigns (UTM-based). Concepts: acquisition (where users came from), **Cross-Network** (a Google Ads feature spanning channels), new vs returning users by date range, date comparison (Previous Period preferred; Previous Period matching day of week), average engagement time per user, engaged sessions per active user.

---

## Unit 4 — Web analytics tools

### 4.1 Google Analytics [Class]
Covered throughout Units 1 and 3, including GTM, Debugger, annotations, Explore and the demo account.

### 4.2 Similarweb [Class]
Website traffic and market data (similarweb.com), used without logging in; path in class: Products → Free Tools → Top Websites, then category + geography (India, all categories). [Verify: menu names may have changed] Website (desktop + mobile web) and app data are separate: Amazon/Flipkart traffic via apps is not in website rankings, so say which you analyse. India's top sites noted: Google, YouTube, Instagram, WhatsApp, ChatGPT, Amazon, Wikipedia. Use: understanding where audiences spend time to build media plans. The paid version adds audience segments, city-level data and demographics. Homework: India trending websites, top Android apps, top iOS apps.

### 4.3 Other tools
Adobe Analytics, Mixpanel, Kissmetrics, Woopra, Webtrends and Piwik from the guide: [Gap, no class notes]. Tools mentioned for tracking and customer/audience analysis in a SEO lecture: AppsFlyer, Branch, Amplitude, CleverTap, Instagram, WhatsApp/Mailchimp (no detail).

---

## Unit 5 — Web analytics strategy
[Gap] No class notes define an analytics strategy, the difference between data strategy and analytics strategy, or why it matters. What exists is the practice framework used for client reporting: **don't just report numbers; explain what they mean** (why a brand is or isn't mentioned, which prompts, which sites, what sentiment, where the opportunities are). Overall mental model from class: **Traffic → Behaviour → Engagement → Conversion → Attribution → Insight → Optimisation.**

## Unit 6 — How to create an analytics strategy
[Gap] No dedicated class notes. Related practice: campaign tracking flow **Campaign → UTM → Website → Analytics → Analysis**; the class campaign-KPI funnel (awareness, findability, reputation, conversion, advocacy, with owned-asset metrics) described in the new material; and the planning questions in 2.1. The campaign KPI definitions themselves are taught in Media Planning (Unit 3), with the analytics measurement view cross-referenced here.

### 6.1 UTM tracking [Class]
UTM parameters label links so reports classify traffic: `utm_source` (platform: Facebook, Google, Email), `utm_medium` (traffic type: social, cpc, email), `utm_campaign` (e.g. diwali), `utm_content` (creative variants, e.g. creative_a vs creative_b); `utm_term` optional. Rules: **case-sensitive** (Facebook ≠ facebook), pick one convention; **no spaces** (use diwali-sale or diwali_sale); **one `?`**, further parameters joined with `&`; avoid sensitive personal data in URLs; test tagged URLs before launch; **do not tag internal navigation** (it overwrites the acquisition source). Examples: `https://example.com/?utm_source=facebook&utm_medium=social&utm_campaign=diwali` and `https://example.com/product?id=123&utm_source=facebook&utm_medium=social`. Value: tells you exact source, medium, campaign and creative variant. The Pepperfry WhatsApp-offer example was in the slides, which were not available. [Source unclear]

---

## Unit 7 — AI and ML in web analytics

### 7.1 AI/ML in analytics [Class, from the new-material brief; the source transcript was not available]
AI/ML helps find patterns in large datasets and supports reporting and prediction: **anomaly/noise detection**, conversational queries in analytics, turning visual reports into text summaries, forecasting purchase probability/sales, flagging risks or traffic drops, **personalised customer experiences**, and UX tools such as **Contentsquare** for observing clicks/mouse behaviour and friction. The transcript's product naming/history claim should be verified before repeating it. [Verify] AI/ML outputs need validation and do not establish causality. This material comes from a mixed transcript that follows the affiliate activity; it is assigned here, not to Affiliate Marketing.

### 7.2 AI brand visibility analysis [Class]
New area: how a brand appears in AI-generated answers: **Brand Overview** (presence and competitive visibility), **Prompt Tracking** (the exact prompt that led to a mention, revealing content opportunities), **Citation Analysis** (which sites the AI cited: AI answer → citation → source website; useful for SEO, digital PR and backlink opportunities), **Sentiment Analysis** (positive/negative/neutral; ties to ORM, online reputation management).
- **Brand visibility = brand mentions ÷ total relevant category mentions × 100** (example: 47 of 100 category searches = 47%).
- **Core** = your category (e.g. yoga pants for an activewear brand); **Core average** = average visibility across brands in the category (a benchmark). **Brand mention share** = how often your brand name is mentioned compared with competitors.
Class activity: identify 4-5 client-relevant findings from these tabs.

---

## Unit 8 — Customer journey analytics and attribution

### 8.1 Attribution [Class]
**Attribution** = deciding which channel gets credit for a conversion. The model changes reported credit, not the actual journey. Example journey: Instagram → Google → Email → Purchase.
| Model | Credit |
|---|---|
| Data-driven | ML-based, weighted by conversion-path data (class example: 0.7 Direct, 0.2 Search, 0.1 WhatsApp) |
| First click | 100% to the first channel (Instagram) |
| Last click | 100% to the last channel (Email) |
| Linear | Equal (⅓ each) |
| Position-based | 40% first + 40% last + 20% shared by the middle (Instagram 40, Google 20, Email 40) |
| Time decay | More credit nearer the conversion (Email > Google > Instagram) |
| Ads Preferred | 100% to the last Google Ads touchpoint if any; if none, the last channel gets full credit |
**Exceptions as taught:** with last click, if Direct is last it does *not* get 100%; the second-last source does. The slide note reads "Direct can never get 100% attribution." [Possible discrepancy / Verify: depends on the analytics system, reporting identity, channel rules and available touchpoints; do not teach it as a universal rule.]
**Master-note fact-check [Verify]:** Google deprecated first click, linear, time decay and position-based as selectable models in Google Ads/GA4 in 2023, leaving last click and data-driven (plus ads-preferred last click). The models remain valid theory.

### 8.2 Journey topics
Customer journey mapping, personalised marketing, subscription retention, loyalty, lifetime value and cross/upselling are named in the slides; keep them in analytics when the emphasis is measurement, with E-Commerce holding lifecycle strategy and Media Planning holding paid-media execution. Journey optimisation as a topic: [Gap].

---

## Syllabus coverage map
| Guide unit | Coverage | Section |
|---|---|---|
| 1 Web analytics, tools, SEO analytics | Covered | Unit 1 |
| 2 Use cases | Partial | Unit 2 |
| 3 Metrics | Partial | Unit 3 |
| 4 Tools | Google Analytics and Similarweb covered; Adobe, Mixpanel, Kissmetrics, Woopra, Webtrends, Piwik missing | Unit 4 |
| 5 Analytics strategy | Missing | Unit 5 |
| 6 Creating a strategy | Missing (UTM and tracking only) | Unit 6 |
| 7 AI/ML | Partial (handoff-based) | Unit 7 |
| 8 Journey and attribution | Covered for attribution | Unit 8 |

---

# PART 2 — PROFESSOR / CLASS PRIORITY TOPICS

**How to use this section:** Priorities below are a revision map derived from the available course-unit structure and notes. They are not a professor-issued prediction or guarantee of exam questions. Study class examples, formulas, activities and labelled discrepancies alongside each unit.

## Unit-wise revision priorities

1. Unit 1 — Web Analytics
2. Unit 2 — Use cases and examples
3. Unit 3 — Web analytics metrics
4. Unit 4 — Web analytics tools
5. Unit 5 — Web analytics strategy
6. Unit 6 — How to create an analytics strategy
7. Unit 7 — AI and ML in web analytics
8. Unit 8 — Customer journey analytics and attribution

## High-priority preparation approach
- Learn definitions and distinctions exactly as labelled in the master notes.
- Revise every professor/class framework, case, activity, formula and worked example.
- Practise applying concepts to a short business or campaign scenario.
- Review all `[Gap]`, `[Source unclear]` and `[Verify]` labels; do not memorise uncertain material as settled fact.
- Keep AI Study Support separate from professor/class content in written answers.

---

# PART 3 — 20 PRACTICE QUESTIONS

**Attempt these without looking at the notes.** Questions cover definitions, short notes, longer explanations and application. They are practice questions, not predictions of the actual paper.

1. Define web analytics and explain the class framing “analytics = story with data”.
2. Differentiate Google Analytics 4 and Google Search Console.
3. Explain SEO analytics and how keyword demand, competition and relevance inform decisions.
4. Describe the role of SEOptimer, Ubersuggest, AnswerThePublic and Ahrefs in the class notes.
5. Explain Core Web Vitals: LCP, INP and CLS.
6. Describe how website performance, JavaScript and CSS relate to user experience as taught.
7. Explain cookies and the basic GA4 data-collection flow recorded in class, noting source caveats.
8. Differentiate source, channel, landing page and exit page.
9. Explain key website metrics: users, sessions, page views, bounce/engagement, session duration and conversion rate.
10. Discuss e-commerce metrics such as abandoned cart rate, AOV, RPV and cart conversion rate.
11. Explain the use cases of customer acquisition analysis and customer journey mapping.
12. Discuss personalization, content customization and subscription retention as analytics use cases.
13. Explain the difference between data strategy and analytics strategy, noting where the class notes have gaps.
14. Describe how to create an analytics strategy using business objectives, questions, KPIs and measurement.
15. Explain UTM parameters: source, medium, campaign, content and term.
16. Why should internal navigation not be tagged with campaign UTMs?
17. Explain GA4 audiences, segments and Explore as covered in the October update.
18. Discuss attribution and how it helps interpret campaign contribution.
19. A campaign generates traffic but few conversions. Explain how you would use analytics to investigate the journey.
20. Create a measurement strategy for an e-commerce website, linking objectives, events, KPIs, UTMs, attribution and optimisation.

<script src="assets/top-button.js"></script>