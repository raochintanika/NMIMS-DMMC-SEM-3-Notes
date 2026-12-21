# WEB ANALYTICS & STRATEGY FORMULATION

> **Purpose:** A standalone guide for exam preparation. It explains the terms before using them, follows the professor’s 112-slide presentation, and adds clearly labelled examples where they help with application questions.

---

## How to use this guide

1. Learn the **bold definitions** and comparison tables first.
2. Understand the examples; adapt them to the case in the exam.
3. Practise the short-note and case-answer structures at the end.
4. Treat **[PPT]** as content directly supported by the professor’s slides and **[Exam support]** as an explanatory example added to make application easier.

## Exam pattern shared by the professor

- **Q1: 20 marks** — four short notes × 5 marks.
- **Q2, Q3 and Q4: 10 marks each.**
- All questions are compulsory.
- Questions may be theoretical or case-based, and topics may be mixed.

---

# UNIT 1 — FOUNDATIONS OF WEB ANALYTICS

## 1. What is web analytics? [PPT]

**Web analytics is the practice of collecting, measuring and analysing data about how users interact with a website or digital application.**

Its purpose is to understand visitor behaviour so a business can:
- Improve user experience (UX).
- Evaluate and improve marketing campaigns.
- Increase conversions such as purchases, enquiries and sign-ups.
- Make decisions using evidence rather than assumptions.

**Example:** An online clothing store notices that many users view a product but do not add it to the cart. Analytics helps the team investigate product information, price, delivery charges or page usability.

## 2. Google Search Console vs Google Analytics [PPT]

| Google Search Console (GSC) | Google Analytics 4 (GA4) |
|---|---|
| Measures how a website performs in Google Search. | Measures what users do on the website or app. |
| Focuses on the journey **before the click** from Google Search. | Focuses on behaviour **after users arrive**. |
| Search queries, impressions, clicks, CTR, average position. | Users, sessions, events, engagement, pages, leads and sales. |
| Useful for SEO visibility and search performance. | Useful for acquisition, behaviour, conversion and retention analysis. |

**Example:** GSC shows that “best running shoes” generated 5,000 impressions and 300 clicks. GA4 helps determine whether those visitors viewed products, added shoes to cart and purchased.

**Remember:** GSC answers “How are people finding us through Google Search?” GA4 answers “What are people doing on our digital property?”

## 3. How a web analytics tool works [PPT]

1. A tracking tag/code is implemented on the website or app.
2. A visitor arrives through a source/channel such as Organic Search, Paid Search, Social, Referral or Direct.
3. The tag records configured interactions, such as page views, clicks, scrolls and purchases.
4. The data is sent to the analytics platform.
5. The platform processes and organises the data into reports.
6. Marketers analyse the reports and take action.

A typical journey:

**Traffic source → Landing page → Pages/events → Exit page or conversion → Analytics report**

### What can go wrong? [Exam support]

- Tracking code is missing or installed on only some pages.
- The same tag fires twice, creating duplicate events.
- Events are configured incorrectly.
- Consent choices, browser restrictions or ad blockers limit collection.
- UTMs are inconsistent or missing.
- Internal links are tagged and overwrite the original campaign source.
- A website redesign breaks tracking.

### Tracking best practices [Exam support]

- Define business objectives before choosing metrics.
- Install and test tags consistently across relevant pages.
- Use a documented event and UTM naming convention.
- Test events in real time/debugging tools before launch.
- Avoid duplicate tags and duplicate purchase events.
- Respect consent, privacy laws and platform policies.
- Exclude or investigate internal, spam and bot traffic where appropriate.
- Review data quality regularly; do not assume every invalid visit is automatically removed.

## 4. Data strategy vs data analytics [PPT]

| Basis | Data Strategy | Data Analytics |
|---|---|---|
| Meaning | Long-term plan for collecting, storing and governing data. | Examining data to discover insights and patterns. |
| Main question | What data do we need and how should we manage it? | What happened, why did it happen and what may happen next? |
| Objective | Keep data clean, secure, accessible and aligned with goals. | Answer business questions and guide decisions. |
| Focus | Architecture, governance, privacy and data quality. | Reporting, trends, forecasting and modelling. |
| Nature | Proactive and foundational. | Uses available data to understand and predict outcomes. |
| Typical owners | Leadership, CDO, IT, legal/compliance. | Analysts, data scientists, marketing and BI teams. |
| Examples of tools | Cloud/data platforms and CRM systems. | GA4, Excel, Tableau and Power BI. |

**Example:** A retailer’s data strategy decides what customer data can be collected, where it is stored and who can access it. Data analytics uses that data to find which campaign brings the highest-value customers.


## 5A. Analytics as a decision-making process [Class]

The class describes **“analytics = story with data”**: use evidence to explain what happened, make projections and support decisions with reason. A report should not merely list numbers. It should explain what the numbers suggest, what business question they answer and what action should be tested.

### Data ownership and advertising data [Class — terminology caveat]

- **First-party data:** data collected directly by a business from its own website, app, customers or channels.
- **Second-party data:** another organisation’s first-party data shared directly with a partner. The class notes associate Google/Meta Ads with second-party data, but that is not a universal definition; use the standard distinction above if asked to define the term.
- **Meta Pixel:** a tracking tool that helps an advertiser measure website actions and connect them with Meta advertising activity. It is conceptually similar to a website tracking tag.

## 5B. SEO analytics and supporting tools [Class]

**SEO analytics** evaluates how a website performs in organic search and what can be improved to increase relevant visibility and visits. Search Console reports search performance; SEO research and audit tools help investigate keywords, competitors, links and technical issues.

| Tool | Main use in the class notes |
|---|---|
| Ubersuggest | Keyword research; search volume indicates demand. Long-tail keywords can help identify specific questions and blog/FAQ opportunities. |
| AnswerThePublic | Finds questions and search phrases people ask around a topic; useful for content ideas and prompt research. |
| Ahrefs | Backlink and competitor research; helps identify link-building and differentiation opportunities. |
| SEOptimer | Website SEO/site-experience audit; review findings and recommend improvements. |
| Rank Math, Yoast, All in One SEO | WordPress SEO plugins that help manage page titles, descriptions and other SEO settings. |

### Keyword research logic

Consider three things:
1. **Demand:** Is there meaningful search volume?
2. **Competition/supply:** How difficult is it to compete for the keyword?
3. **Relevance:** Does the keyword matter to the client’s product, service and audience?

A relevant keyword with demand and relatively low competition may be a useful opportunity. Long-tail keywords are more specific phrases and can be useful for FAQs and blog content.

### On-page SEO terms

- **Snippet:** The search-result presentation, including title and description.
- **Permalink:** The URL of a page or post.
- **Backlink:** A link from another website to your website.
- **Domain Authority:** A third-party SEO metric used as an estimate of a domain’s comparative ranking strength; it is not a Google ranking score.
- **Internal link:** A link to another page on the same website.
- **External link:** A link to a different website.
- **nofollow:** A link attribute that signals a search engine not to treat the link as a standard endorsement signal.

Class note: include the target keyword naturally in the page URL/permalink and early in the content; use relevant internal and external links. Do not force keywords unnaturally.

## 5C. Core Web Vitals and website performance [Class]

Core Web Vitals are user-experience measures:
- **LCP (Largest Contentful Paint):** how quickly the largest main content element becomes visible; relates to loading performance.
- **INP (Interaction to Next Paint):** how responsive the page is to user interactions.
- **CLS (Cumulative Layout Shift):** how much unexpected layout movement occurs while the page loads.

**Performance basics from class:**
- Heavy pages and large image payloads can slow loading. Compress and optimise images rather than uploading unnecessarily large files.
- **JavaScript** adds behaviour and interactivity to a page.
- **CSS** controls presentation, styling and layout.
- Slow or unstable pages can cause users to abandon a journey before converting.

**Example:** If a mobile product page loads slowly and its purchase button shifts position while loading, the business should investigate image weight, scripts and layout stability before spending more to send traffic to that page.

## 5D. GA4 collection, cookies and implementation [Class]

The study edition records this simplified collection flow:

**User lands → tracking implementation runs → browser/device identifiers and permitted interaction data are collected → data is sent to GA4 → GA4 processes it → reports become available.**

A **cookie** is a small piece of information stored by a browser. Analytics implementations may use cookies and other identifiers to help recognise browsers and sessions. Do not assume GA4 receives a visitor’s name, email or gender automatically; personally identifying information is not automatically available and must not be sent to GA4 in ways prohibited by its policies.

### Why tracking data may be missing

- The visitor rejects analytics consent.
- Browser settings, privacy controls or extensions restrict tracking.
- The page fails to load the tracking implementation.
- The tag is absent from a landing page or template.
- A site change breaks the tag or event setup.
- Implementation or debugging errors prevent the event from firing.

### WordPress implementation approaches [Class]

1. **Plugin:** install a suitable analytics/plugin integration.
2. **Google Tag Manager (GTM):** manage multiple tracking tags from a tag-management interface.
3. **Direct Google tag:** add the Google tag to the site’s shared `<head>` template; independently built landing pages may need their own implementation.

- **GTM:** a tag-management system used to deploy and manage tags.
- **Google Analytics Debugger:** a browser extension/tool used in class to check whether analytics tracking is firing.
- **TasteWP:** a temporary WordPress test environment used in class to create a test site, access WordPress admin, install plugins and practise implementation.

Test implementation before relying on reports. A shared website header usually allows a tag to be added once for pages using that header; standalone landing pages must be checked separately.


## 5. Why is data analytics important? Seven use cases [PPT]

| Use case | What analytics helps the business do | Example / useful metrics |
|---|---|---|
| 1. Customer acquisition | Identify which channels bring valuable visitors. | Compare CPA and landing-page conversion rate for Search, Social and Email. |
| 2. Personalised marketing | Use browsing and purchase behaviour to personalise content. | Recommend products based on past purchases; track recommendation CTR and conversion lift. |
| 3. Customer journey analysis | Discover paths, loops and drop-off points before conversion. | Identify whether users visit product, reviews and delivery pages before buying. |
| 4. Subscription retention | Detect reduced usage and possible churn. | Monitor DAU/MAU, logins and feature adoption in a subscription app. |
| 5. Customer loyalty | Compare loyalty members with non-members. | Track programme sign-ups, reward redemptions and repeat purchases. |
| 6. Customer Lifetime Value (LTV) | Identify customers likely to generate long-term revenue. | Compare predicted LTV by acquisition channel and payback period. |
| 7. Cross-selling and up-selling | Recommend complementary products or higher-value plans. | Suggest a phone case with a phone (cross-sell) or a premium plan (up-sell); track AOV and recommendation take-rate. |

**Cross-sell:** Recommend a related or complementary product.  
**Up-sell:** Encourage a customer to choose a higher-priced or upgraded option.  
**Customer Lifetime Value (LTV/CLV):** The revenue or value a business expects from a customer over the relationship.

---

# UNIT 2 — SESSIONS, CHANNELS AND KEY METRICS

## 6. Users and sessions [PPT + clarification]

- **User:** An individual visitor recognised by the analytics system.
- **Session:** A group of interactions during a visit. The professor’s slide describes a 30-minute window. In GA4, a session begins when a user views a page/screen and no session is already active; the default session timeout is 30 minutes of inactivity.
- One user can generate multiple sessions over time and can arrive through different channels in different sessions.
- A campaign/source change alone does not necessarily start a new GA4 session.

**Example:** A person visits from Organic Search in the morning, returns through a paid ad in the evening, and visits directly the next day. This may be one user with multiple sessions.

## 7. Engaged session [PPT]

A session is an **engaged session** if it meets at least one of these conditions:
- It lasts longer than 10 seconds (the class slide uses this threshold).
- It includes at least one conversion/key event.
- It includes two or more page or screen views.

## 8. Important website metrics

| Metric | Meaning | Example |
|---|---|---|
| Users | People who interacted with the site/app. | 1,000 users visited. |
| New users | Users recorded as visiting for the first time in the selected reporting context. | 300 new users. |
| Sessions | Visits/interactions grouped into sessions. | 1,400 sessions from 1,000 users. |
| Views / page views | Number of page or screen views. | Product pages viewed 2,500 times. |
| Pages per session | Page views divided by sessions. | 2,000 views ÷ 1,000 sessions = 2 pages/session. |
| Average engagement time | Average time the site/app was actively in focus. | Users actively viewed pages for an average of 90 seconds. |
| Engaged sessions per user | Engaged sessions divided by users. | 800 engaged sessions ÷ 500 users = 1.6. |
| Engagement rate | Engaged sessions divided by total sessions × 100. | 700 ÷ 1,000 × 100 = 70%. |
| Bounce rate | Percentage of sessions that were **not engaged**. | 30% bounce rate means 30% of sessions were not engaged. |
| CTR | Clicks ÷ impressions × 100. | 100 clicks ÷ 2,000 impressions = 5%. |
| Conversion rate | Conversions divided by the relevant user/session denominator × 100. | 50 purchases ÷ 1,000 sessions = 5% session conversion rate. |
| CPA | Advertising cost ÷ acquisitions. | ₹10,000 ÷ 20 customers = ₹500 CPA. |
| AOV | Revenue ÷ number of orders. | ₹50,000 ÷ 100 orders = ₹500 AOV. |

**Important bounce-rate correction:** In GA4, bounce rate is the percentage of sessions that were not engaged. It is not simply the percentage of visitors who viewed one page. A single-page visit can still be engaged if it meets an engagement condition.

**Average engagement time is not simply elapsed session time.** It measures the time the site/app was in focus/active for the user.

## 9. Channels, sources and landing/exit pages [PPT]

- **Channel:** Broad category of traffic, such as Direct, Organic Search, Paid Search, Organic Social, Display or Referral.
- **Source:** The specific origin, such as Google, Instagram, a newsletter or another website.
- **Medium:** The type of traffic, such as organic, CPC, email or referral.
- **Landing page:** The first page a user enters during a session.
- **Exit page:** The last page viewed before the session ends.

**Examples:**
- Google search result click → Source: Google; Medium: Organic; Channel: Organic Search.
- Instagram paid campaign → Source: Instagram; Medium: Paid Social; channel classification depends on tagging/rules.
- A link from another website → Referral traffic.
- Typed URL or bookmark → often Direct.

**Unassigned** means GA4 could not classify the traffic using its channel rules. It is not the same thing as Direct.

---


## 8A. Additional metrics and class examples [Class]

The original study edition also includes the following metric concepts and classroom observations. Treat the numerical thresholds below as **class examples**, not universal performance standards.

- **Visit/session duration:** class example of approximately 2.5 minutes; the notes mention “more than 2 minutes” as a useful classroom benchmark.
- **Pages per visit/session:** class example of around 6 pages; “more than 3” is described as healthy in that classroom context. The right level depends on the website and user task.
- **Abandoned cart rate:** share of shopping carts created but not completed as purchases.
- **Revenue per visitor (RPV):** revenue divided by visitors, using a clearly stated visitor definition and period.
- **Cart conversion rate:** share of carts that become completed purchases; define the denominator consistently.
- **Product conversion rate:** share of product viewers or relevant product sessions that lead to purchase; state the denominator.
- **Exit rate:** proportion of page views/sessions for which a page is the final page in the journey, depending on the report definition.
- **Return rate:** share of purchased items/orders returned.
- **Sales by category/source:** revenue broken down by product category or acquisition source.
- **Coupon usage:** number/share of orders using a promotional code.
- **User flow/path:** sequence of pages or events users take through the site.

### Improving engagement and pages per session [Class]

Possible optimisation ideas from the study notes:
- Add comparison tools, interactive elements and useful videos.
- Improve mobile formatting and page usability.
- Add relevant internal navigation prompts.
- Recommend related products or content.
- Keep forms short and ask only for necessary information.
- Make buttons and clickable elements obvious.
- Offer clear next steps so users can continue their journey.

A class example suggests investigating landing pages with high session volume and a high bounce rate (the notes use 600 sessions and 60% bounce as an investigation example, not a universal cutoff).

### Class website observations [Class example]

The notes include an NMIMS website observation of roughly 50% desktop and 49% mobile traffic, with Direct around 41% and Organic Search around 44%. These are observations from that exercise, not benchmarks for all education websites. The class discussion also suggested first-time visitors may lean mobile while returning visitors may lean desktop; validate this with the actual report before making a business claim.


# UNIT 3 — UTM PARAMETERS, ATTRIBUTION AND EVENT TRACKING

## 10. UTM parameters [PPT]

**UTM (Urchin Tracking Module) parameters are tags added to a URL so analytics platforms can identify the campaign that brought a visitor.**

| Parameter | Purpose | Example |
|---|---|---|
| `utm_source` | Where traffic came from. | `instagram`, `linkedin`, `whatsapp` |
| `utm_medium` | Type of traffic. | `social`, `email`, `cpc`, `post` |
| `utm_campaign` | Campaign name. | `farmers-day`, `diwali-sale` |
| `utm_content` | Distinguishes creatives/links. | `video_a`, `banner_b` |
| `utm_term` | Often identifies paid-search keywords. | `running-shoes` |

### Worked example: Pepperfry WhatsApp offer [PPT scenario]

Pepperfry sends a 15% discount on home décor to customers who recently purchased large furniture.

Example tagged URL:

`https://www.pepperfry.com/home-decor?utm_source=whatsapp&utm_medium=message&utm_campaign=home_decor_15off&utm_content=recent_furniture_customers`

This lets the marketer identify WhatsApp as the source, message as the medium and the home décor offer as the campaign.

### UTM best practices [PPT + exam support]

1. Use consistent spelling and letter case; `Facebook` and `facebook` may be treated differently.
2. Do not use spaces; use hyphens or underscores.
3. Use `?` to begin query parameters and `&` to add further parameters.
4. Keep campaign names clear and consistent.
5. Do not put personal or sensitive information in URLs.
6. Test tagged links before publishing.
7. **Do not add campaign UTMs to internal website links** because this can overwrite the original acquisition information.

## 11. Attribution models [PPT]

**Attribution is the method used to assign credit for a conversion to the marketing touchpoints in the customer journey.**

Example journey: Organic Search → Paid Ad → Direct visit → Purchase.

| Model | How credit is assigned |
|---|---|
| Data-driven | Uses machine learning and available conversion-path data to distribute credit. |
| First click | 100% credit to the first channel. |
| Last click | 100% credit to the last eligible channel. |
| Linear | Equal credit to all touchpoints. |
| Position-based | 40% to first, 40% to last and the remaining 20% shared among middle touchpoints. |
| Time decay | More credit to touchpoints closer to the conversion. |
| Ads-preferred | In the class example, gives credit to the last Google Ads interaction; if none exists, the last channel receives credit. |

**Worked example — three touchpoints:** Social → Search → Email → Purchase.
- First click: Social gets 100%.
- Last click: Email gets 100%.
- Linear: each gets 33.3%.
- Position-based: Social 40%, Email 40%, Search 20%.
- Time decay: Email gets the most credit, then Search, then Social.

**Class-slide caveat:** The slide says Direct can never get 100% attribution in its last-click example. Treat this as a platform/rule-specific classroom point, not a universal law of attribution.

**Current GA4 caveat:** First-click, linear, time-decay and position-based models are no longer selectable in current GA4 attribution settings. They remain useful theoretical models for understanding attribution and may appear in course material.

## 12. Events in GA4 [PPT]

**An event is a recorded user interaction or occurrence on a website/app.** Examples include a page view, click, scroll, video start, form submission or purchase.

### Enhanced measurement events listed in the slides

| Event | What it records |
|---|---|
| `page_view` | A page load/view. |
| `scroll` | First time a user reaches approximately 90% page depth. |
| `click` | Outbound link click to another domain. |
| `video_start` | Embedded video starts. |
| `video_progress` | Video reaches 10%, 25%, 50% or 75%. |
| `video_complete` | Video finishes. |
| `file_download` | Click on a link to a recognised file type. |
| `form_start` | First interaction with a form in a session. |
| `form_submit` | Form submission. |

Enhanced measurement must be enabled/configured in the web data stream; exact collection depends on setup and implementation.

### Event tracking: service website vs e-commerce website

**Service-based website** — example: a life coach, clinic or salon. [Exam support]
- `page_view` — page visit.
- `view_service` — user views a service page.
- `click_call` — taps the phone number.
- `click_whatsapp` — taps WhatsApp contact.
- `form_start` / `form_submit` — begins/submits enquiry form.
- `booking_start` / `booking_complete` — starts/completes appointment booking.
- `generate_lead` — qualified enquiry/lead event.

**E-commerce website** — events listed in the professor’s slides:

| Funnel stage | Events |
|---|---|
| Product discovery | `view_item_list`, `select_item`, `view_item` |
| Cart actions | `add_to_cart`, `remove_from_cart`, `view_cart` |
| Checkout | `begin_checkout`, `add_shipping_info`, `add_payment_info` |
| Purchase/post-purchase | `purchase`, `refund` |

**Example analysis:** If many users add products to cart but few purchase, investigate shipping charges, payment failures, checkout complexity and delivery information.

### Events vs key events/conversions

- An **event** records an interaction.
- A **key event** is an event identified as important to the business, such as a purchase, booking or qualified lead.
- Course slides use the term **conversion**; GA4’s interface now uses **key event** for important business outcomes.

---

# UNIT 4 — KEY GA4 REPORTS, AUDIENCES AND SEGMENTS

## 13. User lifecycle [PPT]

The slides describe four stages:

1. **Acquisition:** How users arrive.
2. **Engagement:** What users do.
3. **Monetization:** What revenue or purchases result.
4. **Retention:** Whether users return.

## 14. Key GA4 report areas and marketer use

| Report area | What it tells the marketer | Useful metrics/examples |
|---|---|---|
| Acquisition | Where users and sessions come from. | New users, sessions, source/medium, channel, engaged sessions, key events. |
| Engagement — Events | Which interactions occur. | Event count, form submits, add-to-cart, video starts. |
| Engagement — Pages & Screens | Which pages/screens people view. | Views, engagement time, page performance. |
| Landing page | Which page users enter through. | Sessions, engagement rate, key events by landing page. |
| Demographics | Audience characteristics where data is available. | Age, gender, language, geography. |
| Tech | Devices and technology used. | Device category, browser, operating system. |
| Monetization | Revenue and e-commerce performance. | Purchases, revenue, product views, add-to-cart, refunds, AOV. |
| Retention/cohorts | Whether users return over time. | Returning users and cohort activity/value. |
| Real-time | Recent activity and implementation checks. | Active users, locations and events in the recent period. |
| Insights | Unusual changes and possible opportunities. | Spikes, drops and automated insights. |

### User Acquisition vs Traffic Acquisition

- **User Acquisition:** Focuses on the source/medium that first brought a user to the property.
- **Traffic Acquisition:** Focuses on the source/medium of sessions. One user can have sessions from multiple sources.

**Example:** A person first discovers a store through Instagram, then returns through Google Search. User acquisition may credit Instagram as the first source, while traffic acquisition can show both session sources.

### Demographics and technology

Demographic reports may include age, gender, language and geography. Technology reports may include device, browser and operating system. Data availability depends on implementation, consent, platform thresholds and reporting settings.

## 15. Audiences vs segments [PPT]

| Audiences | Segments |
|---|---|
| Groups of users defined for ongoing use/activation. | Subsets of data used for analysis. |
| Useful for remarketing and ongoing audience tracking. | Useful for ad-hoc analysis in Explore. |
| Generally build membership moving forward. | Can be applied to historical data in analysis. |
| May be shared with connected advertising platforms, subject to setup, consent and policy. | Do not automatically create an advertising audience. |

**Audience example:** Users who viewed a product but did not purchase — useful for a remarketing campaign.

**Segment example:** Analyse users who viewed a product but did not purchase last month to understand where they dropped off.

**Memory trick:** Audience = activate; Segment = analyse.

The professor’s slide mentions possible audience backfill up to 30 days. Do not assume this applies to every audience; it depends on platform configuration and eligibility.

## 16. E-commerce tracking and 120-day value [PPT]

The slides mention two WooCommerce approaches:
- **GTM4WP:** More flexible/customisable implementation using Google Tag Manager and an e-commerce data layer.
- **WooCommerce Google Analytics Integration:** More direct setup for store owners seeking a simpler integration.

**120-day average value example:** If a cohort of 100 original users spends ₹32,000 over 120 days:

`Average 120-day value per original user = ₹32,000 ÷ 100 = ₹320`

Use the original cohort size as the denominator in this example.

---


## 15A. GA4 reporting, Explore and analysis tools [Class]

### Real-time reports

The class notes describe Real-time as a view of activity in roughly the last 30 minutes. It is useful for checking whether a new tag, event or campaign is being recorded. Reports/views discussed include:
- Real-time Overview
- Geography
- Events and Event Count
- Key Events
- User Acquisition
- Traffic Acquisition
- User Acquisition Cohort
- Lead Acquisition
- Non-Google Campaigns (using UTM-tagged campaign data)

Event counts can be noisy. Filter or segment the report and connect the number to a meaningful business question.

### Dimensions vs metrics

- **Dimension:** a descriptive attribute/category, such as country, age group, device category, landing page or language.
- **Metric:** a number that can be measured, such as sessions, purchases, add-to-carts, revenue or engagement time.

In a simple exploration, dimensions commonly form the rows and metrics form the values/columns.

### GA4 Explore workflow [Class]

Example question: Which countries generate the most purchases and add-to-carts?

1. Open **Explore** and start a blank/simple exploration.
2. Add **Country** as a dimension.
3. Add **Purchases** and **Add to carts** as metrics.
4. Put Country in rows and the metrics in values.
5. Review the results; add a second dimension only when needed.
6. Choose a visualisation that makes the comparison easy to interpret.

Other class exercises:
- Compare All Users with Direct Traffic.
- Compare Mobile with All Users.
- Use Country × Device Category to find the strongest purchase combinations.
- Sort landing pages by sessions and inspect bounce/engagement.
- Use Path Exploration to see navigation sequences and where users leave.

### Annotations, comparisons and filters [Class]

- **Annotations:** notes added to a report to explain a spike/drop, campaign launch, product launch or other event.
- **Comparison:** places data subsets side by side, such as mobile vs desktop.
- **Filter:** narrows a report to the data relevant to a question.
- Reports may be customised and shared.

### Acquisition reporting details [Class]

- **User Acquisition** is analysed at the user level and helps understand how users were first acquired.
- **Traffic Acquisition** is session-based and shows where sessions came from.
- **Cohort analysis** groups users by a shared starting point/time and examines behaviour or value over time.
- **Lead Acquisition** helps examine the sources and performance of lead-generating traffic.
- **Non-Google Campaigns** can use UTM parameters to analyse campaigns outside Google Ads.
- **Cross-Network** is a channel grouping associated with Google Ads campaigns spanning multiple networks.

The class notes recommend comparing periods thoughtfully (for example, a previous period or a matching day-of-week period) and checking whether changes in purchase share or engagement are meaningful. A report shows association/patterns; it does not by itself prove causation.


# UNIT 5 — OTHER ANALYTICS TOOLS

## 17. GA4 vs Adobe Analytics vs Mixpanel [PPT]

| Basis | Google Analytics 4 | Adobe Analytics | Mixpanel |
|---|---|---|---|
| Best suited for | Broad website/app analytics, marketing and e-commerce. | Large enterprises with complex data and reporting needs. | Product teams, SaaS and digital products. |
| Main strength | Acquisition, event-based measurement and Google ecosystem integration. | Advanced segmentation, governance, attribution and complex customer journeys. | Product usage, funnels, cohorts and retention. |
| Typical users | Small to large organisations. | Large enterprises and multinationals. | Start-ups, scale-ups and product teams. |
| Example question | Which campaign brings purchases? | How do customers move across multiple channels and systems? | Which app feature makes users return or convert? |
| Pricing approach | Free version; paid enterprise GA360. | Enterprise/custom pricing. | Free tier and usage-based paid plans. |

### When should a marketer use each?

- Use **GA4** to understand website/app traffic, acquisition, events, conversions and e-commerce performance.
- Use **Adobe Analytics** when a large organisation needs advanced analysis, governance, custom reporting and complex cross-channel data.
- Use **Mixpanel** when the priority is understanding product behaviour, feature adoption, funnels and user retention.

### Similarities

All three tools collect and analyse digital interaction data, support segmentation and funnel analysis, and help organisations make evidence-based improvements.

## 18. Similarweb and SEO/site audit tools [PPT]

**Similarweb** provides website and market intelligence that can help marketers understand traffic patterns, competitors and audience behaviour. It can support media planning and market research. Website and app data may be reported separately, so check which property type is being compared.

**SEOptimer** is presented in the slides as an SEO/site audit tool. The class activity asks students to select a popular website, run an audit, identify at least 10 insights and recommend actions.

---


## 18A. Additional tools named in the course notes [Course guide / Class]

The syllabus-aligned study edition names several tools beyond the three compared above. The original notes do not provide detailed feature-by-feature teaching for every one, so the descriptions below are brief orientation, not claims that all were covered in class.

- **Kissmetrics:** customer behaviour and funnel analytics, often used to understand user journeys and conversion behaviour.
- **Woopra:** customer journey analytics across digital touchpoints.
- **Webtrends:** digital analytics and measurement platform.
- **Piwik (now associated with the Matomo project):** web analytics platform; the course notes list the older Piwik name.
- **AppsFlyer:** mobile measurement and attribution.
- **Branch:** mobile linking and attribution/deep-linking.
- **Amplitude:** product analytics, funnels and retention.
- **CleverTap:** customer engagement and lifecycle messaging/analytics.
- **Google Tag Manager:** manages and deploys tracking tags; it is not itself a full web analytics reporting platform.
- **Google Analytics Debugger:** helps check analytics implementation.
- **TasteWP:** temporary WordPress testing environment, not an analytics reporting tool.

**Exam distinction:** GA4, Adobe Analytics and Mixpanel are explicitly compared in the professor’s slides. The other tools are named in the broader course notes/guide; keep their coverage concise unless the professor specifically emphasised them.



# UNIT 7 — WEB ANALYTICS STRATEGY AND HOW TO CREATE ONE

> **[Synthesis / Exam support]** The original syllabus-aligned notes explicitly marked Units 5 and 6 as gaps: they did not contain a dedicated lecture explanation of analytics strategy or a step-by-step strategy-building framework. The following is a practical framework for answering the syllabus topics. Do not present it as a verbatim professor framework.

## 22. What is a web analytics strategy?

A **web analytics strategy** is a structured plan for using digital data to measure business goals, understand user behaviour and improve decisions. It connects business objectives to questions, KPIs, tracking methods, reporting and optimisation.

### Why a strategy matters

- Keeps measurement connected to business goals.
- Prevents collecting data that no one uses.
- Defines consistent KPIs and event names.
- Improves data quality and reporting consistency.
- Helps teams identify customer journey problems.
- Makes it easier to compare campaigns and periods.
- Turns reporting into decisions and measurable improvements.

## 23. How to create a web analytics strategy

1. **Understand the business:** identify the business model, audience, products/services and customer journey.
2. **Set objectives:** for example, increase qualified leads, online sales, repeat purchases or subscriptions.
3. **Write measurement questions:** Which channel brings qualified leads? Where do users abandon checkout? Which product pages lead to purchases?
4. **Choose KPIs:** connect each question to a measurable indicator.
5. **Define events and conversions:** decide which actions must be tracked, such as `generate_lead`, `begin_checkout` or `purchase`.
6. **Plan data collection:** choose GA4, tag implementation, UTM conventions, consent and any integrations.
7. **Check data quality:** test tags, events, UTMs, duplicates and reporting consistency.
8. **Build reports and audiences:** create dashboards/Explore reports and audience groups where useful.
9. **Analyse and interpret:** explain patterns, compare segments and identify friction.
10. **Optimise and review:** run improvements, measure outcomes and revisit KPIs regularly.

### Measurement plan example — service business

| Business objective | Measurement question | KPI/event | Possible action |
|---|---|---|---|
| Increase qualified enquiries | Which channel brings enquiries? | Leads by source/medium; `generate_lead` | Improve high-quality channels and landing pages. |
| Improve booking completion | Where do users abandon? | `booking_start`, `booking_complete` | Simplify booking steps. |
| Increase phone enquiries | Do users use the call button? | `click_call` | Make contact details more visible. |

### Measurement plan example — e-commerce

| Business objective | Measurement question | KPI/event | Possible action |
|---|---|---|---|
| Increase product interest | Which products attract views? | `view_item`, item views | Improve product discovery and content. |
| Increase cart additions | Which products are added? | `add_to_cart` rate | Test images, descriptions and price presentation. |
| Improve checkout completion | Where do users drop off? | `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase` | Investigate delivery, payment and form friction. |
| Improve repeat purchases | Which customers return? | Returning purchasers, cohort revenue | Test loyalty and retention campaigns. |

## 24. Customer journey optimisation [Synthesis / Exam support]

A customer journey can be analysed as:

**Awareness → Discovery → Consideration → Conversion → Retention → Advocacy**

At each stage, identify the user action, data to collect, KPI and possible improvement.

- **Awareness:** impressions, reach and brand visibility.
- **Discovery:** clicks, sessions, source/medium and landing pages.
- **Consideration:** product/service views, scrolls, video engagement, comparison activity.
- **Conversion:** leads, bookings, add-to-cart, checkout and purchase.
- **Retention:** repeat sessions, repeat purchases, subscriptions and cohort value.
- **Advocacy:** referrals, reviews, recommendations and repeat business.

Use path exploration, funnel analysis, event tracking and audience/segment comparisons to identify drop-offs. A drop-off indicates where to investigate; it does not automatically tell you why users left. Combine quantitative analytics with user feedback, usability testing and controlled experiments where possible.


# UNIT 8 — AI, MACHINE LEARNING AND PREDICTIVE ANALYTICS

## 19. AI/ML in web analytics [PPT]

AI (Artificial Intelligence) and ML (Machine Learning) help analytics tools identify patterns, automate analysis and estimate likely outcomes.

| Application | What it does | Example |
|---|---|---|
| Natural-language analysis | Lets users ask questions in everyday language. | “Which countries generated the most revenue last month?” |
| Anomaly detection | Flags unusual changes in metrics. | Revenue suddenly drops after a checkout update. |
| Data quality/noise support | Helps identify suspicious or automated patterns. | Investigate unusual bot-like traffic. Do not assume all bots are removed automatically. |
| UX friction detection | Helps identify problems in user journeys. | Users repeatedly click a broken coupon button. |
| Automated summaries | Turns reports into readable explanations. | A summary highlights that mobile conversion fell. |
| Conversion probability | Predicts which users may convert. | Identify users likely to purchase in the next seven days. |
| Churn prediction | Estimates which users may stop using a service. | Identify subscribers at risk of leaving. |
| Forecasting | Estimates future traffic or demand. | Predict higher traffic during a holiday sale. |
| Data-driven attribution | Uses modelling to distribute conversion credit. | Estimate the contribution of different touchpoints. |
| Smart bidding | Uses predicted conversion likelihood to adjust bids. | Automated bidding seeks users more likely to convert. |

## 20. Predictive analytics

**Predictive analytics uses historical and current data, statistical techniques and machine learning to estimate future outcomes or behaviour.**

Predictions are probabilities, not guarantees.

### Four types of analytics

| Type | Question answered | Example |
|---|---|---|
| Descriptive | What happened? | Website traffic fell by 20%. |
| Diagnostic | Why did it happen? | Mobile checkout errors increased. |
| Predictive | What may happen next? | Sales may fall if the error continues. |
| Prescriptive | What should we do? | Fix checkout and test the purchase journey. |

## 21. AI brand visibility metrics [PPT]

These slides discuss how often a brand appears in AI-generated answers for a topic.

- **My Visibility:** Percentage of relevant AI answers that mention the brand. If the brand appears in 47 out of 100 answers, visibility is **47%**. The slide prints 47.67%, but 47 ÷ 100 = 47%; 47.67% appears to be an arithmetic error.
- **Core Average:** Average visibility benchmark for the main competitors in the category.
- **Brand Mention Share:** Brand mentions divided by all brand mentions × 100. Example: 80 mentions out of 1,000 total brand mentions = 8%.
- **Out of Core:** Portion of brand visibility/mentions coming from topics outside its main category.

### AI brand visibility report sections

1. **Brand Overview:** Overall presence and competitive visibility.
2. **Prompt Tracking:** Which prompts/questions lead to brand mentions.
3. **Citation Analysis:** Which websites or sources AI answers cite.
4. **Sentiment Analysis:** Whether brand mentions are positive, negative or neutral.

**Example recommendation:** If a brand appears often in AI answers but is rarely cited from authoritative sources, it can improve useful, credible content and digital PR opportunities.

---


## Additional GA4 practice topics from the original study edition [Class]

Use the Google Merchandise Store demo property if it is available to you. The original notes list practice questions involving:
- Compare User Acquisition sources by engaged sessions, average engagement time, returning users, event count and add-to-cart activity.
- Compare current and previous periods to identify changes in purchase share.
- Use cohorts to investigate active days, weeks and revenue by source/medium.
- Review non-Google campaigns by engaged sessions and add-to-carts.
- In Monetization, identify products with many views or add-to-carts but weak sales.
- Compare purchase journeys across mobile and desktop, and across browsers.
- Review retention and 120-day cohort value.

The source notes preserve some partial answers from an earlier class exercise, but the original question sheet was incomplete; therefore this guide does not invent a definitive answer key.


# EXAM APPLICATION TOOLKIT

## 22. How to answer a 5-mark short note

Use this compact structure:
1. **Definition** — explain the concept in one or two sentences.
2. **Key points** — give three or four relevant features.
3. **Example** — show how it works in a real business.
4. **Importance** — state why a marketer uses it.

## 23. How to answer a 10-mark case question

Use this sequence:

1. **Identify the business objective.** Is it awareness, leads, sales, retention or revenue?
2. **Identify the problem.** Is traffic low, engagement weak, cart abandonment high or retention falling?
3. **Choose the relevant tool/report.** For example, GSC for search performance; GA4 for on-site behaviour.
4. **Choose metrics/events.** Name the exact measures you would inspect.
5. **Interpret the likely pattern.** Explain what the data could indicate without claiming causation prematurely.
6. **Recommend action.** Suggest a practical test or improvement.
7. **Measure again.** State which KPI should improve.

### Mini case: High traffic, low sales

An online store receives many visitors but few purchases.

- Check **Traffic Acquisition** to identify which channels bring visitors.
- Check **Landing Page** and **Pages & Screens** to identify weak pages.
- Check e-commerce events: `view_item`, `add_to_cart`, `begin_checkout`, `add_payment_info`, `purchase`.
- Compare device categories to identify mobile-specific issues.
- Check whether users abandon at shipping or payment.
- Improve product information, delivery clarity and checkout usability.
- Measure add-to-cart rate, checkout completion, purchase conversion rate and revenue.

## 24. Common exam confusions

| Do not confuse | Correct distinction |
|---|---|
| GSC vs GA4 | Search performance vs on-site/app behaviour. |
| Data strategy vs data analytics | Plan and governance vs analysis and insights. |
| User vs session | Person vs visit/session grouping. |
| Source vs channel | Specific origin vs broad traffic category. |
| Landing page vs home page | First page of a session; it need not be the home page. |
| Bounce rate vs one-page visit | GA4 bounce rate is the share of non-engaged sessions. |
| Event vs key event | Any tracked interaction vs an interaction marked as business-important. |
| Audience vs segment | Ongoing user group for activation vs analytical subset. |
| UTM vs tracking code | Campaign labels on links vs on-site measurement implementation. |
| Cross-sell vs up-sell | Complementary item vs higher-tier/more expensive option. |
| Predictive vs prescriptive | What may happen vs what action to take. |

---

# QUICK REVISION SHEET

- **Web analytics:** Collect, measure and analyse digital behaviour.
- **GSC:** Search queries, impressions, clicks, CTR, average position.
- **GA4:** Users, sessions, events, engagement, conversions and revenue.
- **Data strategy:** What data to collect, store, govern and protect.
- **Data analytics:** What happened, why and what may happen next.
- **Engaged session:** More than 10 seconds, a key event, or 2+ views (as in class slide).
- **Bounce rate:** Percentage of non-engaged sessions in GA4.
- **UTMs:** Source, medium, campaign, content, term.
- **Attribution:** Assigning conversion credit across touchpoints.
- **Events:** Track user actions.
- **Audience:** Build a group for ongoing activation/remarketing.
- **Segment:** Analyse a subset of data.
- **GA4:** General web/app analytics and marketing measurement.
- **Adobe Analytics:** Enterprise-level advanced analytics.
- **Mixpanel:** Product analytics, funnels and retention.
- **AI/ML:** Automate analysis, identify patterns and estimate outcomes.
- **Predictive analytics:** Estimate what may happen next.

## Practice questions

1. Define web analytics and explain its importance to a digital marketer.
2. Differentiate Google Search Console and Google Analytics 4 with an example.
3. Explain how a web analytics tool collects and reports website data. What can go wrong?
4. Differentiate data strategy and data analytics.
5. Explain any four business uses of web analytics.
6. Define session and engaged session. Explain pages per session and bounce rate.
7. Explain UTM parameters and write a tagged URL for a WhatsApp campaign.
8. Explain first-click, last-click, linear, position-based, time-decay and data-driven attribution.
9. Differentiate event tracking on a service website and an e-commerce website.
10. Explain GA4 Acquisition, Engagement and Monetization reports and their marketing uses.
11. Differentiate audiences and segments with examples.
12. Compare GA4, Adobe Analytics and Mixpanel.
13. Explain five applications of AI/ML in web analytics.
14. Define predictive analytics and differentiate descriptive, diagnostic, predictive and prescriptive analytics.
15. A website has high traffic but low conversions. Explain how you would investigate and recommend improvements.

---

**Study note:** This guide is based primarily on the professor’s *Web Analytics & Strategy Formulation* presentation (112 slides). Explanatory service-business examples and answer frameworks are labelled as exam support. Platform interfaces and features can change; where a current GA4 convention differs from older classroom terminology, both have been identified.

<script src="assets/top-button.js"></script>