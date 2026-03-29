# The 20 Claude Prompts For Local SEO
## Complete Guide for Home Services & Local Businesses

**Based on Sarvesh Shrivastava's system** - adapted for Claude with step-by-step instructions.

---

## BEFORE YOU START: Load Your Business Context

Paste this into Claude FIRST (before any prompt). Claude will reference this for all future prompts:

```
Here is everything you need to know about my business before we start any SEO work. Reference this every time I ask you to run an audit, build a strategy, or analyze competitors. Never ask me for this information again.

BUSINESS BASICS:
- Business name: [your business name]
- Address: [full address]
- Phone: [phone number]
- Website: [website URL]
- Google Business Profile: [GBP URL]
- Years in business: [X years]
- Team size: [solo / small team / large team]

SERVICES + MARKET:
- Primary service: [what you do]
- Secondary services: [service 2], [service 3], [service 4]
- Service areas: [city 1], [city 2], [city 3], [city 4], [city 5]
- Target customer: [who your best customer is]
- Average job value: [$X]

SEO GOALS:
- Top 5 keywords I want to rank for: [keyword 1], [keyword 2], [keyword 3], [keyword 4], [keyword 5]
- Keywords I currently rank for: [keyword 1], [keyword 2]
- Keywords I should rank for but don't: [keyword 1], [keyword 2]

CURRENT STANDINGS:
- Google reviews: [X] total, [X] star rating, [X] new reviews per month
- GBP monthly views: [X impressions if known]
- Monthly website traffic: [X visits if known]
- Current map pack status: [ranking for X, not ranking for Y]
- Biggest SEO problem right now: [one sentence - be honest]

COMPETITORS:
- [competitor name] - [GBP URL] - [website] - [why they're beating you if you know]
- [competitor name] - [GBP URL] - [website] - [why they're beating you if you know]
- [competitor name] - [GBP URL] - [website] - [why they're beating you if you know]

WHAT I'VE ALREADY TRIED:
[List any SEO work already done - agency, DIY, tools used, what worked, what didn't]

HOW I WANT YOU TO WORK:
- Always prioritize quick wins over long-term plays unless I ask otherwise
- When you give me a recommendation, tell me the impact level (high/medium/low) and how long it will take to see results
- Always output data in spreadsheet format when comparing competitors
- When you're unsure about something, tell me - don't guess
- Never ask me for this information again. Use it as the base for everything we do together.
```

---

## PART 1: GOOGLE BUSINESS PROFILE (Prompts 1-8)

### Prompt 1: GBP Category Audit
**What it does:** Finds missing categories that competitors rank with (affects map pack visibility)

**Copy & Paste:**
```
Open Chrome and go to Google Maps. Search '[service] in [city]' for these 3 keywords: [keyword1], [keyword2], [keyword3]. For each search, note which of my competitors show up in the Map Pack. Then open each competitor's GBP listing and extract their primary category and all secondary categories. Put everything in a spreadsheet. One tab per keyword. Columns: business name, primary category, secondary categories, star rating, review count, ranking position. Highlight any categories my competitors have that I'm missing from my GBP. Then give me a prioritized list of categories I should add, ranked by how many top competitors have them. Start with the ones all 3 competitors share - those are non-negotiable. End with the ones only 1 competitor has - those are differentiation opportunities.
```

**Why it matters:** Adding 1 secondary category can make you appear in completely new search results within days. This is the fastest local SEO win.

**Timeline:** 2-3 hours hands-on work
**Impact:** HIGH (immediate visibility increase)

---

### Prompt 2: GBP Attributes Audit
**What it does:** Finds missing profile attributes (veteran-owned, free estimates, 24/7, etc.)

**Copy & Paste:**
```
Open Chrome and go to my Google Business Profile at [URL] and these competitors: [URL1], [URL2], [URL3]. For each listing, extract every visible attribute and tag - things like 'veteran-owned,' 'free estimates,' 'offers online appointments,' 'wheelchair accessible,' '24/7 availability,' and any others shown. Put everything in a spreadsheet. Columns: attribute name, my listing (yes/no), competitor 1 (yes/no), competitor 2 (yes/no), competitor 3 (yes/no). Highlight every attribute my competitors have that I'm missing. Then create three separate lists:
1. Attributes ALL top competitors have - these are table stakes
2. Attributes 2 out of 3 competitors have - these are strong recommendations  
3. Attributes only 1 competitor has - these are differentiation opportunities

For each missing attribute, tell me the likely ranking impact (high/medium/low) and whether it also affects click-through rate.
```

**Why it matters:** Attributes help you rank AND increase click-through rates. Two-for-one play.

**Timeline:** 1-2 hours
**Impact:** MEDIUM (better rankings + higher CTR)

---

### Prompt 3: Competitor Review Teardown
**What it does:** Analyzes review velocity (how fast competitors get new reviews vs you)

**Copy & Paste:**
```
Open Chrome and go to these competitor GBP listings: [URL1], [URL2], [URL3]. For each competitor, read their last 50 reviews. Extract:
- Total review count
- Average star rating
- How many reviews in the last 30 days
- How many reviews in the last 60 days
- How many reviews in the last 90 days
- The most mentioned services in reviews (list top 5)
- The most mentioned neighborhoods or cities (list top 5)
- The most mentioned staff names if any

Put this in a spreadsheet. Then tell me: What's my current review velocity vs each competitor? What services are they getting reviewed for that I'm not? What neighborhoods/cities are they dominating in reviews that I should focus on?
```

**Why it matters:** Review velocity matters MORE than total review count. Google tracks how fast you're getting reviews.

**Timeline:** 2-3 hours
**Impact:** HIGH (shows you where to focus review generation)

---

### Prompt 4: Review Generation Strategy
**What it does:** Builds a tactical plan to generate more reviews faster

**Copy & Paste:**
```
Based on my current review velocity and my competitors' velocity, create a 90-day review generation strategy. Include:
1. A weekly review target I should hit to outpace competitors
2. Which services I should ask for reviews about (based on competitor mentions)
3. Which neighborhoods/cities I should focus review efforts on (based on competitor dominance)
4. 5 specific places/situations where I can ask for reviews (timing + method)
5. An email template asking for Google reviews
6. An SMS template asking for Google reviews
7. How to incentivize reviews legally (without violating Google's TOS)

Format this as an action checklist I can start this week.
```

**Why it matters:** Strategic review generation beats random requests. This gives you a roadmap.

**Timeline:** 1-2 hours
**Impact:** HIGH (compounds over 90 days)

---

### Prompt 5: GBP Photo Strategy
**What it does:** Analyzes competitor photos and recommends what you should add

**Copy & Paste:**
```
Go to my GBP and these 3 competitors' GBP listings: [URL1], [URL2], [URL3]. Count:
- How many photos each has
- What types of photos (before/after, team, office, projects, customer testimonials, etc.)
- How many of each type

Then extract the specific photos they're using. For me, recommend:
1. How many total photos I should have
2. What breakdown of photo types (X before/afters, Y team photos, Z project photos)
3. Specific photo gaps I have vs competitors
4. 10 specific photos I should take this month to close those gaps
5. The best order to arrange my photos (what appears first = gets most views)

Format as a checklist with due dates.
```

**Why it matters:** More photos = better GBP performance. Photo quality signals to Google that you're an active, legitimate business.

**Timeline:** 2-3 hours
**Impact:** MEDIUM (gradual CTR increase)

---

### Prompt 6: GBP Q&A Opportunity Audit
**What it does:** Finds questions your competitors are answering that you're not

**Copy & Paste:**
```
Go to these competitor GBP listings: [URL1], [URL2], [URL3]. Extract every question in their Q&A section and the answers they provided. Put in spreadsheet: Question | Competitor 1 Answer | Competitor 2 Answer | Competitor 3 Answer.

Then highlight:
1. Questions ALL 3 are answering (I need to answer these)
2. Questions 2 out of 3 are answering (I should answer these)
3. Questions only 1 is answering (these are differentiators)

For each question I'm missing, tell me: What's the ranking impact? What's the conversion impact?

Then give me word-for-word answers I should provide for the high-impact questions.
```

**Why it matters:** Q&A is underused. Answering the right questions builds trust + helps rankings.

**Timeline:** 1-2 hours
**Impact:** MEDIUM (trust + some ranking boost)

---

### Prompt 7: GBP Posts Strategy
**What it does:** Analyzes what posts competitors are making and their frequency

**Copy & Paste:**
```
Go to my GBP and these 3 competitors' GBP listings: [URL1], [URL2], [URL3]. Count:
- How many GBP posts each has made in the last 30 days
- What types (offers, updates, events, photos, tips)
- The frequency pattern (daily, weekly, etc.)

Then tell me:
1. What's the optimal posting frequency I should aim for?
2. What types of posts get the most engagement typically?
3. What posts are my competitors making that I should copy?
4. 8 specific post ideas I should make in the next month (one per week)

Format each post idea with: Topic | Copy | Best day to post | Expected impact.
```

**Why it matters:** GBP posts get priority in Google Maps. Regular posting = higher visibility.

**Timeline:** 1-2 hours
**Impact:** MEDIUM (consistent visibility boost)

---

### Prompt 8: GBP Technical Audit
**What it does:** Finds broken or missing elements on your GBP

**Copy & Paste:**
```
Go to my Google Business Profile at [URL]. Audit:
- Business name accuracy (matches how customers search for you?)
- Address accuracy (correct formatting?)
- Phone number (does it route to the right place?)
- Website link (does it go to the right homepage?)
- Service areas (are all my cities listed?)
- Business hours (are they accurate? Any seasonal changes I'm missing?)
- Website (does it have a chat function, appointment booking, etc.?)
- Messaging enabled (can customers message me directly?)

For each item, tell me: Is this correct? Is it optimized? What's the impact if it's wrong?

Then give me specific fixes to make this week.
```

**Why it matters:** Broken details tank your conversions. Customers can't reach you = you don't get the call.

**Timeline:** 30 minutes
**Impact:** HIGH (could be losing calls right now)

---

## PART 2: WEBSITE SEO (Prompts 9-14)

### Prompt 9: Homepage Content Audit
**What it does:** Analyzes what keywords your homepage targets vs competitors

**Copy & Paste:**
```
Go to my website homepage at [URL] and these competitor homepages: [URL1], [URL2], [URL3]. For each, extract:
- Main headline
- Subheadline
- What problem it solves
- What services are mentioned
- What keywords appear in the H1, H2, H3 tags
- What call-to-action is used

Put in spreadsheet. Then tell me:
1. What keywords am I targeting that competitors aren't?
2. What keywords are competitors targeting that I'm missing?
3. What's my homepage missing vs theirs? (credibility signals, social proof, etc.)
4. Rewrite my homepage headline to better target my top 5 keywords
5. What content blocks should I add below the fold?

Format homepage rewrite as specific HTML/copy changes.
```

**Why it matters:** Your homepage is your #1 ranking asset. If it's not optimized, you're leaving ranking power on the table.

**Timeline:** 2-3 hours
**Impact:** HIGH

---

### Prompt 10: Service Page Keyword Analysis
**What it does:** Finds which service pages should rank for which keywords

**Copy & Paste:**
```
I want to rank for these keywords: [keyword1], [keyword2], [keyword3], [keyword4], [keyword5].

My service pages are at these URLs: [URL1], [URL2], [URL3], [URL4].

For each keyword, tell me:
1. Which of my service pages should target it?
2. Is that page currently optimized for that keyword? (check H1, meta description, first paragraph)
3. What's missing from that page?
4. Rewrite that page's H1, meta description, and first paragraph to target this keyword
5. What internal links should point to this page to boost its ranking?

Format as a spreadsheet with: Keyword | Current Page | Missing Elements | Updated H1 | Updated Meta | Updated Intro.
```

**Why it matters:** Each service page should own specific keywords. Misalignment = wasted SEO potential.

**Timeline:** 3-4 hours
**Impact:** HIGH

---

### Prompt 11: Local Landing Page Strategy
**What it does:** Builds targeted landing pages for each service area

**Copy & Paste:**
```
My service areas are: [city1], [city2], [city3], [city4], [city5].
My primary service is: [service].

I want to rank for "[service] in [city]" for each area. Create:
1. A template landing page structure for "[service] in [city]"
2. The H1 that should be on every city landing page
3. The meta description (155 characters max)
4. The intro paragraph (explain why the city matters + your experience there)
5. A section that lists neighborhoods/suburbs in that city
6. A local social proof section (how many customers in that city, reviews from that city)
7. A call-to-action at the bottom (phone number + online booking)

Then give me the exact URLs these pages should live at and how to link them from your homepage.

Format as a complete HTML structure I can use.
```

**Why it matters:** Local landing pages = massive ranking boost for "[service] in [city]" searches.

**Timeline:** 4-6 hours
**Impact:** VERY HIGH

---

### Prompt 12: Blog Content Strategy
**What it does:** Identifies what blog content your competitors are ranking with

**Copy & Paste:**
```
Search Google for these keywords: [keyword1], [keyword2], [keyword3]. For the top 10 organic results for each keyword, extract:
- Page title
- URL
- First sentence of the page
- What word count it seems to be (estimate high/medium/low)
- What type of content (how-to, list, comparison, etc.)

Put in spreadsheet. Then tell me:
1. What's the common content structure for pages ranking for these keywords?
2. What word count do I need to target?
3. What format (list, how-to, video, etc.) is most common?
4. 5 blog post ideas I should write that would rank for my target keywords
5. For each post, what should the H1 be? What are the 5 main sections?

Format as: Blog Topic | Target Keyword | Word Count | Format | H1 | 5 Main Sections.
```

**Why it matters:** Blog content drives traffic for commercial intent keywords competitors aren't covering locally.

**Timeline:** 4-5 hours
**Impact:** MEDIUM (long-term organic growth)

---

### Prompt 13: Schema Markup Audit
**What it does:** Checks if your website has proper schema markup (helps Google understand your business)

**Copy & Paste:**
```
Go to my website [URL] and use the Google Structured Data Testing Tool. Check for:
- LocalBusiness schema
- Service schema  
- Review/AggregateRating schema
- Organization schema
- Address/telephone schema

For each type, tell me:
1. Do I have it? (yes/no/incomplete)
2. Is it correct?
3. What's missing?
4. What schema should I add that I don't have?
5. What's the ranking impact if I'm missing this?

Then give me the exact JSON-LD code I should add to my website footer.
```

**Why it matters:** Schema markup helps Google understand your business. Missing it = leaving ranking power on the table.

**Timeline:** 1-2 hours
**Impact:** MEDIUM

---

### Prompt 14: On-Page SEO Checklist
**What it does:** Reviews if your pages follow on-page SEO best practices

**Copy & Paste:**
```
Audit my homepage [URL] against this checklist:

Page Title: Is it under 60 characters? Does it include my primary keyword? Does it include my city?
Meta Description: Is it 155-160 characters? Does it include the keyword? Does it have a call-to-action?
H1 Tag: Do I have exactly ONE H1? Does it include my primary keyword?
H2/H3 Tags: Are they logical? Do they break up content? Do they include secondary keywords?
First paragraph: Does it include my target keyword in the first 100 words?
Internal links: Do I link to my service pages from the homepage?
Call-to-action: Is there a clear CTA above the fold?
Page speed: Does it load in under 3 seconds?
Mobile friendly: Does it look good on mobile?
Images: Do they have alt text with keywords?
Social proof: Do I show reviews/testimonials/logos?

For each item, tell me: PASS/FAIL and specific fix needed.

Then give me a priority list: Critical fixes (do this week) | Important (do this month) | Nice-to-have.
```

**Why it matters:** On-page SEO is foundational. Get this right and everything else compounds.

**Timeline:** 1-2 hours
**Impact:** HIGH

---

## PART 3: LINK BUILDING & AUTHORITY (Prompts 15-18)

### Prompt 15: Local Citation Audit
**What it does:** Finds online directories where you should list your business

**Copy & Paste:**
```
My business is a [service type] in [city/region]. Audit these directories:
- Google Business Profile
- Yelp
- Better Business Bureau (BBB)
- Facebook Business
- Apple Maps
- Nextdoor
- HomeAdvisor (if home services)
- Thumbtack (if home services)
- Local chamber of commerce
- Local business associations

For each, tell me:
1. Do I have a listing?
2. Is it complete (full name, address, phone, website, hours)?
3. Is the information consistent with other listings?
4. What's the ranking impact? (HIGH/MEDIUM/LOW)

Then create a spreadsheet of citations I'm missing with sign-up instructions for each.
```

**Why it matters:** Local citations = local authority. Google uses citations to verify you're real.

**Timeline:** 2-3 hours
**Impact:** MEDIUM (consistency boost)

---

### Prompt 16: Backlink Strategy
**What it does:** Identifies where to get quality backlinks locally

**Copy & Paste:**
```
My business: [name]
My industry: [service]
My city: [city]

Find 20 high-authority local backlink opportunities:
- Local newspaper/news sites
- Local business blogs
- Industry directories
- Local sponsorships
- Local associations
- Chamber of commerce
- Local influencer/bloggers
- Local government resources
- Educational institutions
- Non-profits I could partner with

For each, tell me:
1. Website name
2. Domain authority (if known)
3. Whether they accept guest posts / mentions
4. The exact person to contact
5. What type of content I could pitch

Format as: Opportunity | DA | Contact | Pitch Angle.
```

**Why it matters:** 3-5 high-quality local backlinks >> 100 low-quality backlinks.

**Timeline:** 3-4 hours
**Impact:** HIGH (if executed)

---

### Prompt 17: Press Release Strategy
**What it does:** Identifies press release opportunities to build authority

**Copy & Paste:**
```
I'm a [service] business in [city]. Create 12 press release ideas I could publish over the next year:

1. Newsworthy angles (new service, milestone, award, sponsorship, etc.)
2. Seasonal tie-ins (what's happening in my industry Q1-Q4?)
3. Local interest angles (what's happening in my city I can tie to?)
4. Expert positioning angles (how can I position myself as the expert?)

For each press release, tell me:
- Headline
- Why it's newsworthy
- Where I could publish it (local news, industry sites, etc.)
- Estimated ranking impact
- Timeline to publish

Format as a 12-month calendar: Month | Release Idea | Newswire to Use | Expected Backlinks.
```

**Why it matters:** Press releases = authority + backlinks. One good release can drive 10-20 quality backlinks.

**Timeline:** 2-3 hours
**Impact:** MEDIUM-HIGH

---

### Prompt 18: Partnership & Referral Link Building
**What it does:** Finds businesses to partner with for mutual backlink exchange

**Copy & Paste:**
```
I'm a [service] business in [city]. Find 15 complementary businesses I could partner with:

For example, if I'm a plumber, I should partner with:
- HVAC companies (same customer base)
- Water damage restoration
- Home inspectors
- Real estate agents
- Property management companies

For each business type, tell me:
1. 3 specific businesses in my area
2. Why they'd want to link to me
3. Why I'd want to link to them
4. The pitch email I should send
5. The mutual benefit (their audience + mine)

Format as: Business Type | Company Name | Their Benefit | My Benefit | Pitch Subject Line.
```

**Why it matters:** Referral partnerships = natural backlinks + real business referrals.

**Timeline:** 2-3 hours
**Impact:** MEDIUM

---

## PART 4: CONVERSION & TRACKING (Prompts 19-20)

### Prompt 19: Conversion Rate Optimization Audit
**What it does:** Identifies where people abandon your website funnel

**Copy & Paste:**
```
My website is [URL]. My goal is to get [phone calls / online bookings / form submissions].

Audit these pages:
- Homepage
- [Service Page 1]
- [Service Page 2]
- Contact page / booking page

For each page, tell me:
1. What's the main call-to-action?
2. Is the CTA above the fold? (users see it without scrolling)
3. Is it clear what action I want the user to take?
4. What could prevent someone from taking that action?
5. What social proof is on the page? (reviews, logos, testimonials)
6. How many form fields are on the contact form? (more = lower conversion)
7. Is the form mobile-friendly?

Then, for each page, give me:
- 3 CTA improvements
- 1 form optimization (reduce fields / simplify)
- 2 social proof additions
- 1 trust signal addition (guarantee, guarantee, etc.)

Format as: Page | Current CTA | Better CTA | Form Improvement | Trust Signal.
```

**Why it matters:** More traffic means nothing if nobody converts. Even 10% CTA improvement = massive revenue increase.

**Timeline:** 2-3 hours
**Impact:** VERY HIGH (immediate ROI)

---

### Prompt 20: SEO Analytics & Tracking Setup
**What it does:** Ensures you're tracking the right metrics

**Copy & Paste:**
```
I want to track my local SEO success. Set up tracking for:

1. Google Business Profile metrics
   - Which metrics matter most?
   - How do I access them?
   - What's a "good" number?

2. Website traffic
   - What's the right tool to use? (Google Analytics, etc.)
   - What metrics should I track?
   - How do I track organic vs paid vs direct?

3. Rankings
   - What tool should I use to track keyword rankings?
   - Which 5-10 keywords should I track?
   - What's "good" ranking progress?

4. Conversions
   - How do I track phone calls?
   - How do I track online bookings?
   - How do I track form submissions?

5. Local authority
   - How do I track my citations?
   - How do I track my backlinks?
   - How do I track reviews?

Then create a monthly reporting dashboard template I should fill out. Include:
- Metric | Last Month | This Month | Change | Target | Status (On Track / Behind / Ahead).
```

**Why it matters:** What gets measured gets improved. Without tracking, you're flying blind.

**Timeline:** 1-2 hours
**Impact:** CRITICAL (can't improve what you don't measure)

---

## IMPLEMENTATION TIMELINE

**Week 1-2: Foundation (Prompts 1-8)**
- Fix GBP categories, attributes, photos
- Generate review strategy
- Set up Q&A answers

**Week 3-4: Website (Prompts 9-14)**
- Rewrite homepage
- Optimize service pages
- Add schema markup

**Week 5-8: Authority (Prompts 15-18)**
- Build citations
- Reach out for backlinks
- Create first press release

**Week 9-12: Optimization (Prompts 19-20)**
- Improve conversion rates
- Set up analytics
- Track progress

---

## SUCCESS METRICS

After 90 days, you should see:
- ✅ Increased GBP impressions (+30-50%)
- ✅ Higher review velocity (+5-10 reviews/month)
- ✅ Better website traffic (+20-40%)
- ✅ More phone calls / bookings (+15-25%)
- ✅ Higher keyword rankings (3-5 keywords moving to page 1)

---

**Last Updated:** 2026-03-29
**Based on:** Sarvesh Shrivastava's "Top 20 Claude Prompts For SEO"
**Adapted for:** Local service businesses
