# Web Analytics & Strategy Formulation

### **Credits:** 3

## Lecture 1
**Date:** 18 August 2026

## 1. Analytics
### Analytics = Story With Data
- Story with data / backed by data
- Make projections
- Use intelligence to make decisions with reason

## 2. Data
- Web & App → First-party data
- Google/Meta Ads → Second-party data
- **Note:** Meta's "Pixel" (analogous to Google's tag) tracks a user's journey for ad platforms.

## 3. Google Analytics & Search Console
**Google Analytics (GA4)** — website/user behaviour: Users, Sessions, Time spent, Pages consumed, Leads/Sales.

**Google Search Console** — search performance: Keywords, Impressions, Clicks, CTR, Average position.

**Combining data:** Search Console can be linked to GA4 to view both data sets together.

## 4. SEO Auditing
**SEOptimer** — a website SEO auditing tool.

## 5. Core Web Vitals
Core Web Vitals measure **user experience**:
- **LCP (Largest Contentful Paint):** loading speed of the largest visible element.
- **INP (Interaction to Next Paint):** responsiveness after a user interaction.
- **CLS (Cumulative Layout Shift):** visual/layout stability while loading.

*(Fact-check: INP officially replaced "FID" as the responsiveness metric in March 2024 — your notes already use the current metric, correctly.)*

## 6. Website Performance
Page weight affects load speed — e.g., 10 images × 100 KB vs. 160 images × 10 KB. Content structure/size directly impacts performance.

## 7. JavaScript & CSS
- **JavaScript:** the "brain" of a website — interactivity/decision-making.
- **CSS (Cascading Style Sheets):** website aesthetics — font, colour, buttons, layout.

## 8. Cookies & Google Analytics
GA4 drops a cookie on landing to track a user.

**Cookie data captured:** Time, Location, Device, Page, Product, Duration, Name, Gender, Email/login info.   

*(Note: name/gender/email are only captured if the site itself collects and passes this data to GA4 — GA4's own cookie doesn't inherently know PII like this. Worth keeping in mind for privacy/compliance context.)*

**Basic flow:**
User lands → GA4 → Cookie → Data tracked → Data sent → GA4 servers → Processed → Report

## 9. Reasons Data May Not Be Collected
1. Rejected cookie consent
2. Incognito/private mode
3. Website not loading correctly (blocks tracking code)
4. Cache-related tracking issues

## 10. What Does GA4 Track?
**Source examples:** Direct, Organic, Ads, Backlinks, Social Media, Pinterest, Email
(Unidentifiable sources can inflate "Direct" traffic.)

**Channel (default groupings):** Direct, Organic, Ads, Referral

**Landing Page:** first page a user enters (often homepage, but can be any page via ad/link).

**Exit Page:** last page before leaving — via closing browser, third-party link, or inactivity.

## 11. GA4 Session
Default session timeout: **30 minutes** (adjustable up to 7 hrs 55 min). GA4 has no visibility into what a user does after leaving the site.

## 12. GA4 Implementation
GA4 code must be placed on every page of the site.
**Google Tag Manager (GTM):** dashboard to manage/deploy multiple tags across a site.

## 13. Google Analytics Debugger
Browser extension to verify analytics code is present and firing correctly.

### Quick Revision

| Term | Meaning |
|---|---|
| Analytics | Story backed by data |
| Search Console | Keywords, impressions, clicks, CTR, avg. position |
| GA4 | Users, sessions, time, pages, leads/sales |
| LCP | Largest Contentful Paint |
| INP | Interaction to Next Paint |
| CLS | Cumulative Layout Shift |
| GTM | Manage multiple tags |
| GA Debugger | Verify tracking implementation |

## Lecture 2
**Date:** 25 August 2026

## 1. Analytics Across Different Websites
Two websites' analytics don't automatically reconcile. If a creator/blogger claims "I sent you X visitors," don't assume it matches your own analytics — **ask for screenshots/evidence and compare.**

## 2. Website Journey Terminology
- **Landing Page:** first page a user reaches
- **Source:** where the user came from
- **Exit Page:** last page before leaving

**Simple journey:** Source → Landing Page → Website Journey → Exit Page

## 3. Channels vs Sources
- **Channel = broad category** (e.g. Social, Referral, Direct, Organic Search/SEO, Paid Search/Ads)
- **Source = specific origin** (e.g. Channel: Social → Source: Facebook, or a specific Facebook post)

## 4. Similarweb
Used for website traffic/market data: **similarweb.com** — explored **without logging in**.  
Navigation: Products → Free Tools → Top Websites → select Category + Geography (class used **India, all categories**).  

*(Note: free-tool navigation paths can shift with UI updates — verify menu names still match if revisiting.)*

## 5. Website Data vs App Data
Website data (desktop + mobile web) and app data are **separate** in Similarweb. E.g., Amazon/Flipkart get major traffic via apps, but Similarweb's website rankings only reflect web traffic — always clarify which you're analysing.

## 6. Similarweb — Top Websites
India's top sites discussed: Google, YouTube, Instagram, WhatsApp, ChatGPT, Amazon, Wikipedia.
**Use case:** understanding where audiences spend time helps build broad media plans.

## 7. Similarweb — Paid Data
Free version = limited view. Paid version adds detailed audience segments, city-level data, demographics — useful for large campaigns.

## 8. Homework
Explore for India: Trending Websites, Top Android Apps, Top iOS Apps.

## 9. User vs Session
- **User/Visitor:** a person visiting the site
- **Session:** a **30-minute tracking window** — repeat visits within 30 min = same session; after 30 min = new session. (User stays the same; session count can rise.)

## 10. Why the Session Concept Matters
Prevents inflation from repeated refreshing/re-visits — the 30-min window groups short-term repeat activity together.

## 11. Bounce Rate vs Engaged Sessions
- **Bounce rate:** user leaves without meaningful action (traditionally negative).
- **Engaged session:** user does something meaningful.
- Industry has shifted focus from bounce rate → engagement.

## 12. What Makes a Session "Engaged"?
Any **one** of the following qualifies (GA4 uses OR, not AND):
1. Stays 10+ seconds
2. Completes a valuable event/conversion
3. Views 2+ pages

*(Fact-check: GA4's official definition matches this — 10+ seconds, a key event, OR 2+ pageviews/screenviews — confirmed via Google's documentation.)*

## 13. Events
An **event** = any trackable website action (page load, scroll, video watched, search, form submission).
- **Default events:** tracked automatically (page load, scroll)
- **Custom events:** marketer-defined, business-specific (video watched, form filled)

Key question: *"What user actions are valuable to my client/business?"*

## 14. Conversion
A business-valuable action (e.g., an education site's enquiry form submission).

*(Note: GA4 renamed "conversions" to "Key Events" in 2024 — both terms are used interchangeably in practice/older material, so this doesn't conflict with your notes.)*

## 15. Channels in GA4
Direct, Organic Search, Paid Search, Social, Referral, Other/default, **Unassigned**.

## 16. Unassigned Traffic
Occurs when GA4 can't identify a source (info not passed to analytics).  

**Example:** WhatsApp link clicks may not pass referral data → shows as Direct or Unassigned depending on the system.  
Unassigned has become more common as tracking has evolved; older systems dumped more unidentified traffic into Direct.

## 17. Referral Traffic
Traffic from a link on another website. **Third-party site → link → your site.**

## 18. Paid Search vs Display Ads
- **Paid Search:** Google Search text ads
- **Display:** banner ads
Both paid, different environments.

## 19. Direct Traffic
Occurs via typed URL or bookmark — but doesn't always mean the user "memorised" it. A user may have first discovered the site via email/ads/WhatsApp, saved the URL, and returned directly later.

## 20. Search vs Direct
Searching a brand name on Google and clicking the result = **Organic Search**, not Direct — even if the user already knew the brand. Only a manually typed URL counts as Direct.

## 21. Website Analysis — NMIMS Example
Visits split: ~50% Desktop, ~49% Mobile — notable since most sites skew mobile-heavy.

## 22. Why Education Sites Skew Desktop
Complex forms, applications, and high-value/important transactions → users prefer desktop for these tasks.

## 23. First-Time vs Repeat Users
- First-time visitors: more likely mobile.
- Repeat visitors: higher desktop share (e.g. jewellery, real estate, lifestyle sites).
Journey: First visit (mobile discovery) → Repeat visit (more considered) → Desktop more likely.

## 24. Visit Duration
Example discussed: ~2.5 minutes. **Benchmark: >2 minutes = good.**

## 25. Pages per Visit
Example: ~6 pages/visit. **Benchmark: >3 pages = healthy** (varies by site type — a blog needs fewer pages than an e-commerce site).

## 26. Improving Visit Duration
Comparison tools, interactive elements/animations, videos, better mobile formatting (less text, bullet points), and internal navigation prompts.

## 27. Increasing Pages per Visit
"Related/recommended products" widgets; keep forms simple (2–3 fields for a basic enquiry).

## 28. Content Structure
Use short snippets, bullet points, clear sections, "read more" links to ease consumption.

## 29. Clickable Elements & Navigation
Avoid banners that *look* clickable but aren't — always give users a real path forward (buttons, links).

## 30. Website Engagement
More pathways (nav links, related content, videos, banners) → longer stay, more pages, deeper engagement.

## 31. Geographic Traffic
Unexpected high international traffic (e.g. 20–25% from outside India for an India-only business) can signal **spam/bot traffic** — investigate rather than assume it's genuine.

## 32. Channel Split — NMIMS Example
~Direct 41%, Organic Search 44%. Interesting because even an established brand's "Direct-seeming" traffic (brand-name Google searches) counts as Organic Search, not Direct.

### Quick Revision
- **Journey:** Source → Landing Page → Website Journey → Exit Page
- **Channel** = broad group; **Source** = specific origin
- **Session** = 30-min window
- **Bounce** = no meaningful action; **Engaged** = meaningful action (10s+ / conversion / 2+ pages)   
**Visit duration:** >2 min good | **Pages/visit:** >3 healthy
- Similarweb: always separate website vs app data

## Lecture 3
**Date:** 1 September 2026

## 33. AI Brand Visibility
New area: analysing how a brand appears in AI-generated answers — Brand Visibility, Prompt Tracking, Citation Analysis, Sentiment Analysis.

**Brand Visibility formula:**
`Brand Mentions ÷ Total Relevant Category Mentions × 100`
Example: 47 mentions / 100 category searches = **47%**

## 34. My Brand Visibility
Same concept applied to your own brand specifically — "out of all relevant category searches, how often was my brand mentioned?"

## 35. Core Average
- **Core = your category** (e.g., yoga pants/leggings for an activewear brand)
- **Core Average** = average visibility level across brands within that category — a benchmark to compare against.

## 36. Brand Mention Share
How often your *specific brand name* is mentioned in AI answers — compared against competitors.

## 37–38. AI Visibility Tabs
Tabs explored: Brand Overview, Prompt Tracking, Citation Analysis, Sentiment Analysis. Activity: identify 4–5 client-relevant findings from these.

**Brand Overview:** general presence/visibility snapshot, incl. competitive visibility.

## 39. Prompt Tracking
Identifies the **exact prompt/question** that led to a brand being mentioned — reveals content opportunities.

## 40–41. Citation Analysis
Identifies **which websites AI cited as sources** (AI Answer → Citation → Source Website). Useful for spotting SEO/digital PR/backlink opportunities beyond your own site.

## 42. Sentiment Analysis
Classifies brand mentions as Positive/Negative/Neutral — ties into **ORM (Online Reputation Management)**.

## 43. Client Analysis Framework
Don't just report numbers — explain what they *mean* for the client (why mentioned/not mentioned, which prompts, which sites, what sentiment, where the opportunities are).

## 44–46. UTM Tracking
Tracks traffic at a granular level via URL parameters:
- `utm_source` — platform (Facebook, Google, Email)
- `utm_medium` — traffic type (Social, CPC, Email)
- `utm_campaign` — campaign name (e.g. `diwali`)
- `utm_content` — distinguishes creative variants (e.g. `creative_a` vs `creative_b`)

## 47. UTM Naming Rules
- **Case-sensitive** — `Facebook` ≠ `facebook` ≠ `FACEBOOK`. Pick one convention, stay consistent.
- **No spaces** — use `diwali-sale` or `diwali_sale`.

## 48. UTM URL Rule
Only **one `?`** per URL; additional parameters joined with `&`.

- https://example.com/?utm_source=facebook&utm_medium=social&utm_campaign=diwali

- https://example.com/product?id=123&utm_source=facebook&utm_medium=social


## 49. Why UTM Matters
Goes beyond "traffic came from Facebook" → tells you exact source, medium, campaign, and creative variant.
Flow: Campaign → UTM → Website → Analytics → Analysis

## 50–57. Enhanced Measurement (GA4 auto-tracking)
Page view, Scroll (bottom-of-page), Click/outbound links, Video engagement (start/progress/completion), File downloads, Form interactions (start/submit/field drop-off).

- **Scroll tracking:** if users reach the bottom, add more useful content there; if not, improve the top section.
- **Outbound clicks:** you can track the click leaving your site, but **not** what happens after, on the third-party site.
- **Form drop-off example:** Name → Email → DOB → drop-off may signal friction (too many fields, sensitive info, confusing UX, trust issues).

## 58. Special Tracking Setup Needed For
Carousels/horizontal scroll, logins, pop-ups, social embeds, third-party links — these often need custom event setup beyond default tracking.

## 59–68. Attribution
**Attribution** = deciding which channel gets credit for a conversion.
Example journey: Instagram → Google → Email → Purchase

| Model | Credit Given |
|---|---|
| Data-Driven | ML-based, weighted by actual conversion-path data |
| First Click | 100% to first channel (Instagram) |
| Last Click | 100% to last channel (Email) |
| Linear | Equal credit to all (⅓ each here) |
| Position-Based | **40% first + 40% last + 20% split among middle** channels (Instagram 40%, Google 20%, Email 40%) |
| Time Decay | More credit to channels closer to conversion (Email > Google > Instagram) |
| Ads Preferred | 100% to the last **Google Ads** touchpoint (if any) |

> ⚠️ **Important update (verified):** Google officially **deprecated First Click, Linear, Time Decay, and Position-Based** as selectable attribution models in Google Ads and GA4 in 2023 — only **Last Click** and **Data-Driven** remain selectable today (existing conversions using the old models were auto-migrated to Data-Driven).  

"Ads-preferred last click" also still exists. These models are still worth knowing conceptually (and may appear in exams/theory), but note they're no longer live options in the actual GA4/Google Ads interface.

### Quick Revision
- **Brand Visibility:** Mentions ÷ Category Mentions × 100
- **Citation Analysis:** which site did AI cite as a source
- **UTM:** Source → Medium → Campaign → Content; one `?`, `&` for the rest; case-sensitive, no spaces
- **Attribution:**   
First Click 100%→first | Last Click 100%→last | Linear equal | Position-Based 40/40/20 | Time Decay favours recency | Data-Driven ML-based | Ads Preferred 100%→last Google Ads touch

**Overall mental model:**  
Traffic → Behaviour → Engagement → Conversion → Attribution → Insight → Optimisation
AI visibility: Prompt → AI Answer → Brand Mention → Citation → Sentiment → Opportunity
Campaign tracking: Source → Medium → Campaign → Content → Analytics

## Lecture 4
**Date:** 8 September 2026

### Attribution — Exceptions
- **Last Click exception:** If **Direct** is the last channel, it does *not* get 100% credit — the **second-last source** gets it instead.  

Reasoning: a Direct visit may just reflect the user recalling/bookmarking a URL first seen via another channel. *(This matches the old "Last Non-Direct Click" logic Google Analytics historically used by default.)*

- **Ads Preferred exception:** If there's no Google Ads touchpoint in the path, the last channel gets full credit.

- **Data-Driven example from class:** 0.7 Direct, 0.2 Search, 0.1 WhatsApp (illustrates ML-weighted, not rule-based, credit).

## GA4 Demo Account — Key Points
- GA4 tracks **properties you own** (websites/apps) — not third-party platforms like social media.
- A tracked website/app = a **"property."**
- **UTM parameters** (added to URLs) ≠ **GA4 tracking code** (tracks on-site behaviour after arrival) — different mechanisms working together.
- **Real-time data:** shows the last 30 minutes — useful for verifying a fresh campaign/tracking setup is working.

### GA4 Reports Covered

| Report | Purpose |
|---|---|
| Real-time Overview | Current site activity |
| Geography | Where active users are from |
| Events | Page views, scrolls, add-to-cart, purchases |
| Event Count | All recorded events (can be noisy — filter to what matters) |
| Key Events | Marked important events for reporting |
| User Acquisition | Acquisition by user |
| Traffic Acquisition | Acquisition by session — **professor noted sessions are more important for reporting** |
| User Acquisition Cohort | Purchase value trends over 120 days |
| Lead Acquisition | Lead-specific reporting |
| Non-Google Campaigns | Campaign report from UTM parameters |

## Google Products/Platforms Discussed
- **Google Ads** — paid advertising
- **Google AdSense** — publisher ad monetisation
- **GDN (Google Display Network)** — display ad inventory across partner sites
- **Google AdMob** — mobile app advertising
- **DV360** — programmatic display/video ad platform
- **Google Business Profile** — local business presence
- **Merchant Center** — shopping ads
- **Search Console** — SEO data/inputs

## GA4 Concepts Practised
- **Acquisition:** where did the user come from?
- **Cross-Network:** a Google Ads feature spanning multiple channels in one campaign/report view.
- **New vs Returning Users:** analysed by date range.
- **Date Comparison:** "Previous Period" (generally preferred by the professor) vs. "Previous Period — Match Day of Week."
- **Avg. Engagement Time per User** / **Engaged Sessions per Active User.**

## GA4 Exercise — Google Merchandise Store Demo
**A. Acquisition/Source-Medium:** 
1) Newsletter Feb 2025/Email 
2) Direct + Google Organic 
3) Referral 
4) A: Google/CPC  
B: Direct + Google Organic + Referral  

**B. Date/Performance:** 
1) 6 August 
2) Sat & Sun 
3) 23–29 August 
4) Referral  

**C. Non-Google Campaigns:** 
1) Organic 
2) Referral / ref-analytics.appspot.com

### Quick Revision
- **Last Click exception:** Direct as last touch → credit goes to the second-last source instead
- **UTM:** Source + Medium + Campaign via URL
- **GA4 Property:** any website/app you track
- **Real-Time:** last 30 minutes of activity
- **Sessions > Users** for acquisition reporting (per professor)
- **Non-Google Campaign report:** UTM-based, non-Google-Ads traffic

## Lecture 5

**Date:** 15 September 2026

## 1. Annotations in GA4

**Annotations** let you add notes directly to GA4 reports to record events, explain changes in data, or highlight important observations.

**Common uses:**

| Use case | Example |
|---|---|
| Traffic changes | Spikes or dips in traffic |
| Marketing | Campaign launches |
| Product | Product launches |
| General | Other important performance changes |

## 2. Engagement & Events Reports

GA4 reports can be customized to analyse specific parts of the data.

| Feature | What it does |
|---|---|
| **Comparison** | Evaluate different subsets of data side by side |
| **Filters** | Narrow the data shown in a report |

Reports can also be customized and **shared** with others.

## 3. Site Simulator Tool — TasteWP

**TasteWP** is a tool for creating **temporary WordPress test sites**.

**Used for:**
- Experimenting with WordPress
- Testing themes and plugins
- Working with the WordPress backend without affecting a live website

**Steps discussed:**
1. Create a temporary WordPress site
2. Access the **WordPress Admin/Backend**
3. Install or manage **Plugins**
4. Edit and test the site

## 4. Enhanced Measurement

**Enhanced Measurement** automatically collects certain website interactions once it's **enabled for a web data stream**.

**Examples:**
- Scrolls
- Site search
- Outbound clicks

These events can be viewed in GA4 reports.

> ⚠️ **Important:** Enhanced Measurement isn't activated just by creating a GA4 property — it must be enabled/configured at the **web data stream** level.

## 5. Setting Up Events

GA4 events measure specific interactions or occurrences on a website or app.

**Examples:** Page views · Clicks · Searches · Purchases

**Event conditions discussed:**

| Condition type | Example |
|---|---|
| **URL-based** | Trigger an event when a specific page/URL is viewed |
| **Click-based** | Track a specific click interaction |

> ℹ️ These are examples of event *conditions*, not the only two GA4 event types overall. GA4 also has automatically collected, enhanced measurement, recommended, and custom events.

## 6. Integrating WordPress with GA4 — 3 Techniques

| # | Technique | How it works |
|---|---|---|
| a | **Plugins** | A WordPress plugin connects the site to Google Analytics |
| b | **Google Tag Manager** | Acts as the tag-management layer between the site and tracking tools |
| c | **Direct Tracking Code** | The Google tag is added directly to the site's HTML, immediately after the opening `<head>` tag |

**Placement rules:**
- **Shared header file** across pages → edit that one file to place the tag on all pages using it
- **Independent landing page** (not using the shared header) → add the tag to that page separately

> 💡 **Key idea:** The Google tag needs to be present on every page you want Google Analytics to measure.

## 7. Pages & Landing Pages

### Page
An individual webpage a visitor views on a website. (For apps, the equivalent is generally a **screen**.)

### Landing Page
The **first page** a visitor lands on when arriving at a website.

- GA4's **Landing page** dimension = the page associated with the **first page view in a session**
- Can be the homepage, a product page, a blog post, a sign-up page — any page where the visitor first arrives

## 8. Analysing Events & Purchases

**Key question:** Which user actions, pages, or journeys are associated with more purchases?

To answer this, track relevant events and analyse their relationship with **purchases/key events**:
- Which pages receive the most engagement?
- Which clicks lead to important actions?
- Which landing pages are associated with better outcomes?
- Which user journeys lead to purchases?

*The exact answer depends on the website's data and the events being tracked.*

## 9. Basic GA4 + WordPress Setup Flow

```
→ Create/Access WordPress Site 
→ Add Plugin or Tracking Method 
→ Connect GA4 → Set Up Tracking/Events 
→ Test & Analyse Data
```

**Direct Google tag implementation:**
```
→ GA4 Web Data Stream 
→ Google Tag 
→ Website <head> 
→ Data Collection
```

## Quick Revision — Lecture 5

| Concept | Summary |
|---|---|
| **Annotations** | Add notes/context to explain important changes in GA4 data |
| **Comparison** | Compare subsets of data side by side |
| **Filters** | Narrow the data shown in reports |
| **TasteWP** | Temporary WordPress testing/sandbox tool |
| **Enhanced Measurement** | Auto-collects selected interactions (Scrolls, Site Search, Outbound Clicks) once enabled |
| **Events** | Measure specific user interactions/occurrences |
| **Event conditions** | URL-based · Click-based |
| **GA4 + WordPress** | Plugins · Google Tag Manager · Direct Google tag |
| **Direct tag placement** | Immediately after the opening `<head>` tag |
| **Shared header** | Edit once → tag applies to all pages using it |
| **Independent landing page** | Add tag separately |
| **Landing Page** | First page a visitor lands on in a session |

**Core idea:** Track meaningful user actions, analyse the data, and identify which interactions and journeys contribute to important outcomes such as purchases.

## Lecture 6

**Date:** 22 September 2026

## 1. Properties & Dimensions

- The asset being tracked is called a **property**.
- In reports, the first column is generally the **dimension**.
- Other columns show **metrics**.
- Additional dimensions can be added to analyse the report.

### Examples of Dimensions

- Country
- Language
- Age

## 2. Landing Page Report

The **Landing Page** report can be analysed using different dimensions and filters.

## 3. E-Commerce Tracking

The lecture discussed e-commerce tracking and the use of events to understand the customer journey on an e-commerce website.

For WordPress/WooCommerce, the lecture discussed plugins and Google Tag Manager for analytics integration and tracking.

## 4. E-Commerce Events

### Discovery & Browsing

- **view_item_list**
- **select_item**
- **view_item**

### Cart Actions

- **add_to_cart**
- **remove_from_cart**
- **view_cart**

### Checkout & Purchase

- **begin_checkout**
- **add_shipping_info**
- **add_payment_info**
- **purchase**
- **refund**

## 5. Promotion

**Promotion** was discussed in the context of marketing banners on a website, such as banners displayed on the home page.

## 6. Transaction

Transaction analysis includes:

- Item ID
- Transaction ID

## 7. Retention & User Lifetime Value

The lecture discussed **retention** and **user lifetime value**.

### 120-Day Value Example

If 100 users spent a total of ₹32,000:

**Average 120-day value = ₹32,000 ÷ 100 = ₹320**

## 8. E-Commerce Monetization Examples

Examples discussed included:

- Google Marine Layer 1998
- Google Recycled Canvas Tote
- Google 1998 Pickleball Set

They were used to compare items viewed, add to carts, purchases, revenue, audience segments and retention.

## 9. Purchase Journey

The lecture discussed analysing the **purchase journey** from product discovery through cart and checkout to purchase.

## 10. Retention Analysis

The lecture discussed:

- Day 7 retention
- Continuous users
- 120-day order value
- Comparing Direct, Organic and Paid channels

# Google Analytics 4 Exercise

### Date Range

**1st August – 31st August**

### Acquisition → User Acquisition

1. Which was the **best-performing source/medium combination** on the basis of **Engaged Sessions** and **Average Engagement Time**?

2. Which was the **best-performing source/medium combination** based on **Returning Users**?

3. Which was the **best-performing source/medium combination** based on **Event Count**?

4. Which was the **best-performing source/medium combination** based on the **Add to Carts** event?

5. Exclude **Direct / (none)** and **Google / organic** from consideration. Identify the source/medium combination that shows the strongest potential for driving purchases.

6. Compare the **1st August–31st August** data with the previous period:
   - Which source/medium combination has **lost share of purchases**?
   - Which source/medium combination has **gained/increased its share of purchases**?

## User Acquisition — Cohorts

1. Looking at the **Day** view of the graph, on which day did the website acquire the **highest number of users**?

2. Looking at the **Day** view, identify some days of the week that do not perform as well as the others.

3. Change the graph to **Week**. Which week recorded the **highest number of users**?

4. Which source/medium combination generated the **third highest amount of revenue**?

## Non-Google Campaigns

1. Which non-Google campaign generated the **highest number of engaged sessions**?

2. Which non-Google campaign generated the **third highest number of add-to-carts**?

3. Which non-Google campaign would you recommend increasing the budget for?

## Monetization — Ecommerce Purchases

**Sort by Items Viewed**

1. Which product had a great number of add to carts, but poor sales? Why do you think this happened?

2. What’s your opinion on the **Google Marine Layer 1998 Pullover** performance?

3. Why do you think **Google Recycled Canvas Tote** has more add to carts than items viewed?

4. Which product purchased by men contributed to maximum revenue?

5. Prove that **18–24 year olds have a great intention to purchase**, but do not ultimately land up purchasing.

## Purchase Journey

1. Visit the website product page from **mobile and desktop** and share why the add-to-cart ratio is so skewed towards Desktop.

2. Why is **Chrome** outperforming other browsers?

## Retention

1. Why is **Day 7 average time spent** most times better than **Day 1**?

2. Out of **Direct, Organic and Paid**, which channel had the highest **120-day order value**?

## Quick Revision

**Property:** The asset being tracked.
**Dimension:** A descriptive attribute used to organise/report data.
**Metric:** A numerical measurement in a report.
**E-commerce journey:** Discovery → Product → Cart → Checkout → Purchase.
**Key e-commerce events:** view_item_list → select_item → view_item → add_to_cart → begin_checkout → purchase.
**Transaction:** Includes identifiers such as item ID and transaction ID.
**Retention:** Analysis of continued user activity/value over time.
**120-day value:** Value generated by users over a 120-day period.

# Web Analytics & Strategy Formulation

**Credits:** 3

---

## Lecture 7
**Date:** 29 September 2026

## 1. SEO & Ubersuggest

### Ubersuggest

- In Ubersuggest, **search volume** represents the demand.
- Ubersuggest has **long-tail keywords**, which can be useful for:
  - FAQs
  - Blogs

### Demand, Supply & Keyword Difficulty

- If there is demand and low supply, and the keyword is important for the client, the **keyword difficulty score is low**.
- Work according to SEO based on the demand, supply and importance of the keyword.

### AnswerThePublic

- AnswerThePublic is also a platform that helps with keyword research.
- It can also be used for **AI prompts** and generates results according to **frequency**.

## 2. Ahrefs & Backlinks

- Ahrefs helps to check **backlinks**.
- It can help with outreach to clients through backlinks.
- It can also help differentiate competitors.

### Backlink Approach

- When looking for backlinks, prefer websites that have **better Domain Authority**.

## 3. Rank Math & SEO Plugins

For SEO, **TasteWP** can help to add a plugin and search for Rank Math or another plugin.

### Popular Plugins

Three popular plugins mentioned:

1. Rank Math
2. Yoast
3. All in One SEO

### Rank Math — Steps

1. Search for **Rank Math SEO**.
2. Connect the account.
3. Activate it.

## 4. Rank Math / SEO Settings

- Rank Math can be used to edit snippets for:
  - Title
  - Description
  - Permalink
- The **permalink** is the page URL and should include the keyword used in the search.
- After getting the required elements, the keyword should appear in the **first 10% of the content** because it is important for the user.
- Additional sections can be used to:
  - Add an image
  - Add a URL for a post
  - Copy the page
  - Generate an image on the blog
- Internal links can be added from the website's own domain.
- External links can be added by searching for other domains.
- By default, links on the internet are **follow links** unless a `nofollow` comment is added.
- Domain Authority helps indicate whether a domain has greater or lesser authority.
- The URL can also be edited using advanced settings, including no-follow options where applicable.
- Make page titles friendly by using words such as:
  - Top
  - Best
  - Browse words
  - Positive keywords
  - Best sources

## 5. Domain Authority

- **Domain Authority Checker** is a free tool.
- Domain Authority is used as a formula/measure for SEO.
- When looking for backlinks, prefer websites with better Domain Authority.

## 6. Google Analytics — Audience Analysis

Examples discussed in audience analysis:

- United States, apart from Taiwan, has a Chinese-speaking country/audience contributing to purchase.
- In Audiences:
  - Non-purchase
  - Add age
  - Unknown / 25–34

The examples were used to understand audience and purchase behaviour.

## 7. Tools Mentioned

Tools mentioned for tracking, analytics and customer/audience analysis:

- AppsFlyer
- Branch
- Amplitude
- CleverTap
- Instagram
- WhatsApp / Mailchimp

## Lecture 8
**Date:** 6 October 2026

### 1. GA4 Audiences
Audiences group users who meet conditions based on dimensions and/or events. They can be used for remarketing, including when exported or used with Google Ads.

- **Dimension example:** age group 18–24.
- **Event example:** viewed a particular product or tattoo page.
- **Combined audience example:** users aged 18–24 who viewed a selected page or completed a relevant event.
- Audiences are useful when a marketer wants to reach a defined user group again.

**Timing note from class:** the lecture discussed GA4 audience membership and the possibility of including recent prior activity (the transcript refers to a 30-day lookback). Exact eligibility and lookback behaviour depend on the audience configuration and product settings; verify in the account rather than assuming every audience automatically backfills.

### 2. Audiences vs. Segments
- **Audiences:** user groups intended for activation/remarketing; they are configured for an ongoing use case.
- **Segments:** ad-hoc groups used to analyse historical GA data, especially in Explore. They behave like filters for analysis and can be changed without creating a remarketing audience.
- Use segments when investigating what has already happened; use audiences when you intend to define users for future activation.

### 3. GA4 Explore
Explore is used to build custom reports and compare patterns that may not be visible in standard reports.

**Dimensions and metrics**
- Dimensions describe categories and usually appear as rows: country, age, device category, landing page.
- Metrics are measured values and usually appear as columns: purchases, add-to-cart events, sessions, engagement, revenue.

**Class exercise: build a report**
1. Open Explore and start a simple exploration.
2. Add a dimension such as Country.
3. Add metrics such as Purchases and Add to carts.
4. Place Country in Rows and the metrics in Values.
5. Review which countries generate purchases and add-to-cart activity.
6. Add a second dimension or segment only after the basic report is working.
7. Try different visualisations and compare how the same data is presented.

### 4. Comparison and interpretation exercises
- Compare All Users with Direct Traffic.
- Compare Mobile Traffic with All Users.
- Use Country and Device Category together to investigate which country/device combination has the highest purchase count.
- A landing-page report can combine Landing Page, Sessions and Bounce Rate. Sort by sessions and inspect high-traffic pages with unusually high bounce rates.
- The lecture used examples such as 600 sessions and a 60% bounce rate as investigation thresholds, not universal performance benchmarks.

### 5. Why this matters
- Reports should answer a clear question rather than contain as many dimensions as possible.
- Start with one dimension and one metric; then add complexity.
- Path exploration can help identify navigation patterns and points where users leave a website, informing page structure and journey optimisation.

### Practice checklist
- [ ] Create a report with two dimensions and two metrics.
- [ ] Add a segment and compare results.
- [ ] Identify the country/device combination with the most purchases.
- [ ] Find high-session landing pages and inspect their bounce rates.
- [ ] Change the visualisation and explain which view makes the pattern easiest to interpret.

## Lecture 9
**Date:** 13 October 2026

### 1. Google Ads campaign types
The lecture covered five campaign families: Search, Display, Video, Shopping and App.

- **Search:** text ads shown in response to search queries; commonly associated with PPC (pay-per-click) and search engine marketing (SEM).
- **Display:** image/banner and other formats on third-party sites and apps in the Google Display Network (GDN). Major properties such as Meta and Amazon operate their own advertising ecosystems and are not part of the GDN.
- **Video:** video ads, often on YouTube; video inventory can also appear in supported display environments.
- **Shopping:** product-listing ads showing product details such as image, name and price. These typically require product data through Google Merchant Center. Shopify/WooCommerce integrations may simplify feed setup; custom stores may require a product feed.
- **App:** campaigns designed to promote app installs or app engagement, depending on the setup.

### 2. Performance Max versus traditional campaigns
Performance Max uses Google automation to distribute ads across eligible Google inventory based on campaign goals, assets, signals and conversion measurement. Traditional Search/Display campaigns provide more explicit control over particular campaign types and settings.

The professor's planning point was that a new client with limited conversion history may benefit from starting with a more controlled campaign to learn and gather reliable data before relying heavily on automation. Automation is not automatically the right choice for every new account. The decision should consider objective, tracking quality, budget, creative assets and the amount of useful conversion data.

### 3. Google Keyword Planner
Path discussed in class: Tools → Planning → Keyword Planner → Discover new keywords. The tool can provide keyword ideas, average monthly search estimates, top-of-page bid ranges and forecasts for potential clicks/costs. Estimates are planning inputs, not guaranteed outcomes.

### 4. Ad groups and keyword intent
Group keywords by closely related intent so that the ad and landing page match the search. Class examples included programme name, fees, placements, trainers, syllabus and start date. Separate ad groups can make copy and landing-page relevance easier to manage.

### 5. Keyword match types
- **Broad match:** can match searches related to the keyword's meaning and intent; it offers reach but may bring less relevant queries if not monitored.
- **Phrase match:** targets searches that include the meaning of the keyword phrase, with additional words possible depending on current Google Ads matching rules.
- **Exact match:** targets searches with the same meaning or intent, including close variants; it is not necessarily a literal character-for-character match.

Review the actual search terms report and refine match types based on relevance and results.

### 6. Negative keywords
Negative keywords prevent ads from showing for unwanted searches. The class example used “cat test” as a desired keyword for a coaching-related context, while “cat blood test” or “cat urine test” represented irrelevant veterinary intent. Terms such as “blood” or “urine” may help exclude irrelevant traffic, but negative keyword match types must be selected carefully. An overly broad negative can block useful searches.

### 7. Display Network CTR benchmarks discussed in class
The lecture mentioned a typical GDN CTR range of approximately **0.35%–0.5%** and used **1% conversion rate** as an illustrative assumption. These were presented as rough planning benchmarks for situations where the planner has little prior data—not universal standards. Actual performance varies by audience, creative, placement, offer and landing page.

### 8. Planning takeaway
Start with the business objective, identify the audience and intent, select a campaign type, build tightly related ad groups, control irrelevant traffic with negatives, and evaluate performance using real campaign data.

<script src="assets/top-button.js"></script>