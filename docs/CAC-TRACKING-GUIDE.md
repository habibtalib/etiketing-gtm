# Customer Acquisition Cost (CAC) Tracking Guide
## ETiketing Complete Setup for Marketing ROI Analysis

This guide explains how to set up and track Customer Acquisition Cost (CAC) for your ETiketing bus booking platform using Google's marketing analytics stack.

---

## Table of Contents

1. [What is Customer Acquisition Cost (CAC)?](#what-is-customer-acquisition-cost-cac)
2. [Required Accounts](#required-accounts)
3. [Why You Need All Three Accounts](#why-you-need-all-three-accounts)
4. [Account Setup Process](#account-setup-process)
5. [Linking Accounts Together](#linking-accounts-together)
6. [Conversion Tracking Setup](#conversion-tracking-setup)
7. [CAC Calculation Methods](#cac-calculation-methods)
8. [Creating CAC Reports](#creating-cac-reports)
9. [Advanced: Attribution Models](#advanced-attribution-models)
10. [Troubleshooting](#troubleshooting)

---

## What is Customer Acquisition Cost (CAC)?

**Customer Acquisition Cost (CAC)** is the total cost of acquiring a new customer, including all marketing and advertising expenses.

### Formula:

```
CAC = Total Marketing Spend / Number of New Customers Acquired

Example:
- Total Ad Spend: RM 5,000
- New Bookings: 100
- CAC = RM 5,000 / 100 = RM 50 per customer
```

### Why CAC Matters for ETiketing:

- **Profitability**: Know if your marketing is profitable
- **Budget Planning**: Allocate budget to best-performing channels
- **Campaign Optimization**: Identify which ads work best
- **Growth Strategy**: Scale successful campaigns
- **Competitive Advantage**: Optimize better than competitors

### Key Metrics to Track Alongside CAC:

- **Customer Lifetime Value (LTV)**: Total revenue from a customer
- **LTV:CAC Ratio**: Should be at least 3:1 (healthy business)
- **Average Order Value (AOV)**: Average booking amount
- **Conversion Rate**: Percentage of visitors who book
- **Return on Ad Spend (ROAS)**: Revenue / Ad Spend

---

## Required Accounts

### ✅ YES - You Need All Three Accounts:

| Account | Purpose | Cost | Required? |
|---------|---------|------|-----------|
| **Google Ads** | Run paid advertising campaigns | Pay per click/impression | ✅ Yes |
| **Google Tag Manager (GTM)** | Deploy tracking tags without coding | Free | ✅ Yes |
| **Google Analytics 4 (GA4)** | Analyze website data & conversions | Free | ✅ Yes |
| **Google Looker Studio** (Optional) | Create visual CAC dashboards | Free | 🔵 Recommended |

---

## Why You Need All Three Accounts

### 1. Google Ads Account

**What it does:**
- Runs your paid search, display, and video campaigns
- Tracks how much you spend on advertising
- Provides click and impression data
- Shows which keywords/ads drive traffic

**For CAC Calculation:**
- **Provides**: Total ad spend (the numerator in CAC formula)
- **Tracks**: Cost per click, daily budget, campaign costs

**Example ETiketing Use Cases:**
- Search ads: "bus ticket KL to Penang"
- Display ads: Retargeting users who abandoned booking
- YouTube ads: Promotional videos
- Shopping campaigns: Dynamic ads with routes and prices

### 2. Google Tag Manager (GTM)

**What it does:**
- Centralized tag management system
- Deploys tracking codes without editing website code
- Sends conversion data to Google Ads and GA4
- Manages multiple marketing pixels (Facebook, TikTok, etc.)

**For CAC Calculation:**
- **Provides**: The connection between your website and tracking tools
- **Tracks**: User actions (bookings, form submissions, downloads)

**Example ETiketing Use Cases:**
- Track when booking is completed
- Track form abandonment
- Track boarding pass downloads
- Fire conversion events to Google Ads

### 3. Google Analytics 4 (GA4)

**What it does:**
- Analyzes all website traffic and user behavior
- Tracks conversions and revenue
- Shows user journey from landing to purchase
- Provides attribution data (which channels get credit)

**For CAC Calculation:**
- **Provides**: Number of conversions (the denominator in CAC formula)
- **Tracks**: Revenue, conversion rate, user behavior

**Example ETiketing Use Cases:**
- Track bookings by traffic source
- Calculate conversion rate by campaign
- Monitor funnel drop-off points
- Analyze customer demographics

---

## Account Setup Process

### Step 1: Create Google Analytics 4 (GA4) Account

**Time Required**: 10 minutes

1. **Go to Google Analytics**: https://analytics.google.com/
2. **Click "Start measuring"**
3. **Account Setup**:
   - Account name: "ETiketing"
   - Check all data sharing settings (recommended)
4. **Property Setup**:
   - Property name: "tiketbas.my"
   - Reporting time zone: "(GMT+08:00) Malaysia Time - Kuala Lumpur"
   - Currency: "Malaysian Ringgit (RM)"
5. **Business Information**:
   - Industry: "Travel and Tourism"
   - Business size: Select your company size
   - Intended use: "Generate leads", "Measure customer engagement"
6. **Accept Terms of Service**
7. **Choose Platform**: Web
8. **Set up data stream**:
   - Website URL: `https://tiketbas.my`
   - Stream name: "Main Website"
   - Enhanced measurement: Enable all (recommended)
9. **Get Measurement ID**: Save this (format: `G-XXXXXXXXXX`)

### Step 2: Create Google Tag Manager (GTM) Account

**Time Required**: 5 minutes

1. **Go to Tag Manager**: https://tagmanager.google.com/
2. **Create Account**:
   - Account name: "ETiketing"
   - Country: "Malaysia"
3. **Setup Container**:
   - Container name: "tiketbas.my"
   - Target platform: "Web"
4. **Install GTM Code**: Follow the GTM-GUIDE.md for implementation
5. **Save Container ID**: Format: `GTM-XXXXXXX`

### Step 3: Create Google Ads Account

**Time Required**: 15 minutes

1. **Go to Google Ads**: https://ads.google.com/
2. **Click "Start now"**
3. **Switch to Expert Mode**: Click "Switch to Expert Mode" at bottom
4. **Choose Goal**: "Get more website sales or sign-ups"
5. **Skip Campaign Creation**: Click "Create an account without a campaign"
6. **Billing Information**:
   - Country: "Malaysia"
   - Time zone: "(GMT+08:00) Kuala Lumpur"
   - Currency: "Malaysian Ringgit (MYR)"
7. **Skip Payment**: You can add billing later
8. **Save Customer ID**: Format: `123-456-7890`

---

## Linking Accounts Together

### Link Google Ads → Google Analytics 4

**Why**: Send conversion data from GA4 to Google Ads for campaign optimization.

**Steps**:

1. **In Google Analytics**:
   - Go to **Admin** (bottom left)
   - Under "Property", click **Google Ads Links**
   - Click **Link**
   - Select your Google Ads account
   - Click **Next**
   - Enable "Personalized advertising"
   - Enable "Auto-tagging"
   - Click **Next**
   - Review and click **Submit**

2. **In Google Ads**:
   - Go to **Tools & Settings** → **Linked accounts**
   - Find Google Analytics
   - Verify the link status is "Linked"

### Link Google Tag Manager → Google Analytics 4

**Why**: GTM will send events to GA4 for tracking.

**Steps**:

1. **In GTM**:
   - Go to **Tags** → **New**
   - Name: "GA4 - Configuration"
   - Tag Type: **Google Analytics: GA4 Configuration**
   - Measurement ID: Enter your GA4 ID (`G-XXXXXXXXXX`)
   - Triggering: **All Pages**
   - Save and Publish

### Link Google Tag Manager → Google Ads

**Why**: Send conversion events directly to Google Ads.

**Steps**:

1. **In Google Ads**:
   - Go to **Tools & Settings** → **Measurement** → **Conversions**
   - Click **New conversion action**
   - Choose **Website**
   - Select **Add conversion manually using code**
   - Fill in conversion details:
     - Goal and action optimization: "Purchase"
     - Conversion name: "Booking Completed"
     - Value: Use transaction-specific value
     - Count: "Every"
     - Click-through conversion window: "30 days"
     - View-through conversion window: "1 day"
   - Click **Create and continue**
   - Copy the **Conversion ID** and **Conversion Label**

2. **In GTM**:
   - Go to **Tags** → **New**
   - Name: "Google Ads - Booking Conversion"
   - Tag Type: **Google Ads Conversion Tracking**
   - Conversion ID: Paste from Google Ads
   - Conversion Label: Paste from Google Ads
   - Conversion Value: `{{DLV - total_amount}}` (from data layer)
   - Triggering: Custom Event = `purchase`
   - Save and Publish

---

## Conversion Tracking Setup

### Define Your Conversions

For ETiketing, you should track these conversions:

#### Primary Conversion: Completed Booking

**Value**: Yes (actual booking amount)
**Count**: Every conversion
**Attribution**: Last click

#### Secondary Conversions:

1. **Search Initiated**
   - Event: User submits search form
   - Value: No
   - Purpose: Measure search intent

2. **Trip Selected**
   - Event: User clicks "Select" on a trip
   - Value: No
   - Purpose: Measure consideration

3. **Add to Cart** (Seat Selection)
   - Event: User selects seats
   - Value: Yes (estimated value)
   - Purpose: Measure high-intent users

### Set Up Conversions in GA4

1. **Go to GA4** → **Configure** → **Events**
2. **Mark as Conversion**:
   - Find event: `purchase`
   - Toggle **Mark as conversion**
3. **Create Custom Conversions** (if needed):
   - Click **Create event**
   - Event name: `high_value_booking`
   - Matching conditions:
     - Parameter: `value`
     - Operator: `greater than`
     - Value: `200` (RM 200+)
   - Mark as conversion

### Set Up Conversions in Google Ads

Follow steps in "Linking Accounts" section above to set up:
- Booking Completed (Primary)
- Add to Cart (Secondary)

---

## CAC Calculation Methods

### Method 1: Google Ads Built-in Reports (Basic)

**Best for**: Quick overview of paid search CAC

**Steps**:
1. In Google Ads, go to **Campaigns**
2. Add these columns:
   - Cost
   - Conversions
   - Cost per conversion
3. **Formula**: Cost per conversion = Your CAC (for Google Ads traffic only)

**Pros**:
- ✅ Easy to access
- ✅ Real-time data
- ✅ Campaign-specific

**Cons**:
- ❌ Only shows Google Ads traffic
- ❌ Doesn't include other marketing costs

### Method 2: Google Analytics 4 Advertising Reports (Intermediate)

**Best for**: Multi-channel CAC analysis

**Steps**:
1. In GA4, go to **Reports** → **Acquisition** → **Traffic acquisition**
2. View by **Session source/medium**
3. Add secondary dimension: **Session campaign**
4. Export to Google Sheets
5. Calculate manually:

```
CAC = Total Marketing Spend / Total Conversions
```

**Pros**:
- ✅ Includes all traffic sources
- ✅ Campaign-level detail
- ✅ Free tool

**Cons**:
- ❌ Manual calculation needed
- ❌ Requires cost import for non-Google channels

### Method 3: Google Looker Studio Dashboard (Advanced - Recommended)

**Best for**: Automated, visual CAC tracking with all channels

**Steps**:

1. **Create New Report**:
   - Go to https://lookerstudio.google.com/
   - Click **Create** → **Report**
   - Add data source: Google Ads
   - Add data source: Google Analytics 4

2. **Create CAC Calculation**:
   - Add **Scorecard** visualization
   - Metric: Create calculated field
   - Formula:
   ```
   CAC = SUM(Cost) / SUM(Conversions)
   ```
   - Name: "Customer Acquisition Cost"

3. **Create CAC Trend Chart**:
   - Add **Time Series** chart
   - Dimension: Date
   - Metrics: Cost, Conversions, CAC
   - Breakdown: Campaign

4. **Create Channel Comparison**:
   - Add **Table** chart
   - Dimension: Source/Medium
   - Metrics: Cost, Conversions, CAC, Revenue, ROAS

**Example Dashboard Sections**:

```
┌─────────────────────────────────────────────────┐
│          ETiketing CAC Dashboard                │
├─────────────────────────────────────────────────┤
│ Overall Metrics (This Month)                    │
│ ┌──────────┬──────────┬──────────┬──────────┐  │
│ │ Ad Spend │ Bookings │   CAC    │   ROAS   │  │
│ │ RM 8,500 │   170    │  RM 50   │   3.2x   │  │
│ └──────────┴──────────┴──────────┴──────────┘  │
├─────────────────────────────────────────────────┤
│ CAC by Channel                                  │
│ ┌──────────────────┬────────┬──────┬────────┐  │
│ │ Channel          │ Spend  │ Conv │  CAC   │  │
│ ├──────────────────┼────────┼──────┼────────┤  │
│ │ Google Search    │ RM 5K  │  95  │ RM 53  │  │
│ │ Facebook Ads     │ RM 2K  │  45  │ RM 44  │  │
│ │ Display Ads      │ RM 1.5K│  30  │ RM 50  │  │
│ └──────────────────┴────────┴──────┴────────┘  │
├─────────────────────────────────────────────────┤
│ CAC Trend (Last 30 Days)                        │
│ [Line Chart showing daily CAC fluctuations]     │
├─────────────────────────────────────────────────┤
│ Route Performance                               │
│ ┌────────────────┬────────┬──────┬────────┐    │
│ │ Route          │ Spend  │ Conv │  CAC   │    │
│ ├────────────────┼────────┼──────┼────────┤    │
│ │ KL → Penang    │ RM 2K  │  50  │ RM 40  │    │
│ │ KL → JB        │ RM 1.5K│  35  │ RM 43  │    │
│ │ Penang → Ipoh  │ RM 1K  │  20  │ RM 50  │    │
│ └────────────────┴────────┴──────┴────────┘    │
└─────────────────────────────────────────────────┘
```

### Method 4: Custom Spreadsheet (Full Control)

**Best for**: Including all marketing costs (not just ads)

**Steps**:

1. **Create Google Sheet with these columns**:

| Date | Channel | Campaign | Ad Spend | Other Costs | Total Cost | Bookings | CAC | AOV | Revenue | ROAS | LTV:CAC |
|------|---------|----------|----------|-------------|------------|----------|-----|-----|---------|------|---------|

2. **Import Data**:
   - Google Ads: Use Add-on "Supermetrics" or manual export
   - GA4: Export conversion data
   - Manual: Add other costs (content creation, agencies, etc.)

3. **Create Formulas**:

```
CAC = Total Cost / Bookings
ROAS = Revenue / Ad Spend
Profit = Revenue - Total Cost
Profit Margin = (Profit / Revenue) * 100
```

4. **Include All Costs**:
   - Ad spend (Google, Facebook, TikTok)
   - Content creation
   - Marketing agency fees
   - Marketing tools (Canva, scheduling tools)
   - Email marketing platform
   - Promotions/discounts given

---

## Creating CAC Reports

### Weekly CAC Report (For Quick Reviews)

**Metrics to Include**:
- Total ad spend this week
- Total conversions this week
- CAC this week vs last week
- Best performing campaign
- Worst performing campaign

**Sample Weekly Report**:

```markdown
# ETiketing Weekly CAC Report
Week of: Jan 1-7, 2025

## Summary
- Total Spend: RM 2,150
- Total Bookings: 45
- CAC: RM 47.78
- Change vs Last Week: ↓ 8.5% (improved)

## Top Performers
1. "Bus Tickets KL Penang" campaign - RM 38 CAC
2. Retargeting Display Ads - RM 42 CAC
3. YouTube Video Ads - RM 45 CAC

## Needs Attention
1. Generic Search campaign - RM 85 CAC (pause or optimize)
2. Singapore routes - RM 72 CAC (review targeting)

## Actions This Week
- Increase budget on campaign #1 by 20%
- Pause campaign #1 (underperforming)
- Test new ad copy for Singapore routes
```

### Monthly CAC Deep Dive Report

**Sections to Include**:

1. **Executive Summary**
   - Overall CAC trend
   - Total spend vs target
   - Key wins and challenges

2. **Channel Performance**
   - CAC by channel
   - ROAS by channel
   - Recommended budget shifts

3. **Campaign Analysis**
   - Top 5 best CAC campaigns
   - Bottom 5 worst CAC campaigns
   - A/B test results

4. **Route Analysis**
   - CAC by popular routes
   - Route-specific ROAS
   - Seasonal trends

5. **Recommendations**
   - Budget reallocation
   - New campaigns to test
   - Campaigns to pause

### Quarterly Business Review

**Key Questions to Answer**:

1. **Is CAC sustainable?**
   - Compare CAC to Average Order Value
   - Calculate LTV:CAC ratio
   - Determine breakeven point

2. **Which channels are most efficient?**
   - Rank channels by CAC
   - Analyze full funnel performance
   - Consider attribution models

3. **How can we improve?**
   - Landing page optimization
   - Ad creative refresh
   - Targeting refinement
   - Bid strategy changes

---

## Advanced: Attribution Models

### What is Attribution?

**Attribution** determines which touchpoints get credit for a conversion.

**Example Customer Journey**:
```
1. Saw Facebook ad (Day 1)
2. Clicked Google Search ad (Day 3)
3. Visited directly (Day 5)
4. Clicked email link (Day 7)
5. Booked via Google Search ad (Day 10) ✓
```

**Question**: Which channel gets credit for the booking?

### Common Attribution Models

#### 1. Last Click (Default)

**Credit**: 100% to last touchpoint (Google Search ad)

**Pros**:
- ✅ Simple
- ✅ Matches Google Ads default

**Cons**:
- ❌ Ignores earlier touchpoints
- ❌ Undervalues awareness channels

**Best for**: Performance marketing focus

#### 2. First Click

**Credit**: 100% to first touchpoint (Facebook ad)

**Pros**:
- ✅ Values awareness campaigns

**Cons**:
- ❌ Ignores conversion touchpoints

**Best for**: Brand awareness campaigns

#### 3. Linear

**Credit**: Equal credit to all touchpoints (25% each)

**Pros**:
- ✅ Fair to all channels

**Cons**:
- ❌ Doesn't reflect actual influence

**Best for**: Balanced view

#### 4. Time Decay

**Credit**: More credit to recent touchpoints
- Email: 40%
- Direct: 30%
- Google Search: 20%
- Facebook: 10%

**Pros**:
- ✅ Values closing touchpoints
- ✅ Still credits early awareness

**Best for**: Long sales cycles

#### 5. Data-Driven (GA4 Default)

**Credit**: AI determines credit based on actual impact

**Pros**:
- ✅ Most accurate
- ✅ Based on your data

**Cons**:
- ❌ Requires sufficient data (1000+ conversions)
- ❌ Less transparent

**Best for**: Mature accounts with lots of data

### How to Change Attribution Model in GA4

1. Go to **Admin** → **Data display** → **Attribution settings**
2. Select **Reporting attribution model**:
   - Data-driven (default)
   - Last click
   - First click
   - Linear
   - Time decay
3. Click **Save**

**Impact on CAC**:
- Last click: Higher CAC for conversion-focused channels
- First click: Higher CAC for awareness channels
- Linear/Data-driven: More balanced CAC across channels

---

## CAC Benchmarks & Goals

### Industry Benchmarks (Travel/Tourism)

| Metric | Good | Average | Poor |
|--------|------|---------|------|
| CAC | < RM 30 | RM 30-60 | > RM 60 |
| ROAS | > 4:1 | 2:1 - 4:1 | < 2:1 |
| LTV:CAC | > 3:1 | 2:1 - 3:1 | < 2:1 |
| Conversion Rate | > 5% | 2% - 5% | < 2% |

**Note**: Benchmarks vary by route, season, and competition.

### Setting Your CAC Goals

**Step 1: Calculate Maximum Allowable CAC**

```
Maximum CAC = (Average Order Value × Gross Margin %) / Target Profit %

Example:
- Average booking: RM 80
- Gross margin: 20% = RM 16
- Target profit: 50% of margin = RM 8
- Maximum CAC = RM 8 (stay below this to be profitable)
```

**Step 2: Set Tiered Goals**

| Goal Type | CAC Target | Action |
|-----------|------------|--------|
| Excellent | < RM 30 | Scale aggressively |
| Good | RM 30-45 | Maintain & optimize |
| Acceptable | RM 45-60 | Monitor closely |
| Poor | > RM 60 | Pause or fix immediately |

**Step 3: Monthly Improvement Targets**

```
Month 1: Establish baseline CAC
Month 2: Reduce CAC by 10%
Month 3: Reduce CAC by additional 5%
Month 4: Maintain or improve by 2-3%
```

---

## Troubleshooting

### Issue 1: No Conversions Showing in Google Ads

**Possible Causes**:
- ✗ Conversion tag not firing
- ✗ Google Ads and GA4 not linked
- ✗ Conversion not imported from GA4

**Solutions**:
1. Check GTM Preview mode - does conversion tag fire?
2. Verify Google Ads link in GA4 Admin
3. Import GA4 conversions in Google Ads:
   - Go to **Tools & Settings** → **Conversions**
   - Click **New conversion action** → **Import**
   - Choose **Google Analytics 4**
   - Select conversions to import

### Issue 2: CAC Seems Too High

**Possible Causes**:
- ✗ Poor targeting
- ✗ Weak ad creative
- ✗ Bad landing page experience
- ✗ High competition keywords
- ✗ Including all costs (not just ad spend)

**Solutions**:
1. Review Search Terms Report - add negative keywords
2. Test new ad variations
3. Improve landing page conversion rate
4. Focus on lower competition routes
5. Separate calculation: "Ad CAC" vs "Total CAC"

### Issue 3: Different Conversion Counts Between GA4 and Google Ads

**This is Normal!** Here's why:

| Difference | Reason |
|------------|--------|
| GA4 > Google Ads | GA4 counts all sources; Ads only counts ad clicks |
| Google Ads > GA4 | Different attribution windows; view-through conversions |
| ±10% variance | Expected due to different tracking methods |

**Best Practice**: Use GA4 as source of truth for total conversions, Google Ads for paid attribution.

### Issue 4: Can't See Cost Data in GA4

**Solution**: Import cost data

1. **For Google Ads**: Link accounts (covered in "Linking Accounts")
2. **For Other Channels** (Facebook, TikTok):
   - Go to **Admin** → **Data import**
   - Choose **Cost data**
   - Upload CSV with: Date, Source, Medium, Campaign, Cost
   - Map fields
   - Import

**CSV Format**:
```csv
Date,Source,Medium,Campaign,Cost
2025-01-01,facebook,cpc,summer-promo,150.00
2025-01-01,tiktok,cpc,video-ads,200.00
```

---

## Quick Start Checklist

**Phase 1: Setup (Week 1)**
- [ ] Create GA4 account
- [ ] Create GTM account
- [ ] Create Google Ads account
- [ ] Install GTM on website (follow GTM-GUIDE.md)
- [ ] Implement GA4 configuration tag
- [ ] Test tracking in Preview mode

**Phase 2: Linking (Week 2)**
- [ ] Link Google Ads → GA4
- [ ] Link GTM → GA4
- [ ] Set up conversion tracking
- [ ] Create conversion actions in Google Ads
- [ ] Import GA4 conversions to Google Ads
- [ ] Test conversion tracking with test booking

**Phase 3: Campaigns (Week 3)**
- [ ] Launch first Google Search campaign
- [ ] Set daily budget
- [ ] Add conversion tracking to campaigns
- [ ] Start with 5-10 keywords
- [ ] Monitor daily

**Phase 4: Analysis (Week 4+)**
- [ ] Collect 1-2 weeks of data
- [ ] Calculate baseline CAC
- [ ] Create weekly CAC report
- [ ] Set up Looker Studio dashboard (optional)
- [ ] Set CAC goals
- [ ] Optimize based on data

---

## Additional Resources

### Learning Resources
- [Google Ads Skillshop](https://skillshop.withgoogle.com/) - Free certification courses
- [GA4 Documentation](https://support.google.com/analytics/answer/10089681) - Official GA4 guide
- [GTM Fundamentals](https://analytics.google.com/analytics/academy/course/5) - Free course

### Tools
- [Google Ads Keyword Planner](https://ads.google.com/home/tools/keyword-planner/) - Find keywords & estimate costs
- [Google Optimize](https://optimize.google.com/) - Free A/B testing tool
- [Looker Studio](https://lookerstudio.google.com/) - Free dashboard builder

### ETiketing-Specific Resources
- `GTM-GUIDE.md` - Complete GTM implementation guide
- `CLAUDE.md` - Codebase architecture documentation
- Error logs: `/error_log` - Troubleshooting tracking issues

---

## Summary: Your CAC Tracking Journey

```mermaid
graph LR
    A[Setup Accounts] --> B[Link Accounts]
    B --> C[Implement Tracking]
    C --> D[Launch Campaigns]
    D --> E[Collect Data]
    E --> F[Calculate CAC]
    F --> G[Create Reports]
    G --> H[Optimize]
    H --> D
```

### The Complete Stack:

```
┌─────────────────────────────────────────┐
│         Customer Journey                │
├─────────────────────────────────────────┤
│ 1. User sees ad (Google Ads)            │
│ 2. Clicks ad (GTM tracks)               │
│ 3. Lands on website (GA4 tracks)        │
│ 4. Books ticket (GTM fires conversion)  │
│ 5. Conversion recorded in Ads & GA4     │
│ 6. CAC calculated automatically         │
└─────────────────────────────────────────┘

Cost Data (Google Ads) + Conversions (GA4) = CAC
```

---

**Last Updated**: 2025-01-11
**Version**: 1.0
**Estimated Setup Time**: 2-4 weeks
**Ongoing Maintenance**: 2-4 hours/week

---

## Need Help?

**Common Questions**:
- "Do I need a big budget to start?" - No, start with RM 50/day
- "How long until I see results?" - 2-4 weeks minimum
- "What's a good starting CAC?" - Aim for < 50% of your AOV
- "Should I hire an agency?" - Not initially; learn basics first

**Support Channels**:
- Google Ads Support: [support.google.com/google-ads](https://support.google.com/google-ads)
- GA4 Community: [analyticshelp.io](https://analyticshelp.io)
- GTM Community: [measureschool.com](https://measureschool.com)

**For ETiketing Technical Issues**:
- Check `/error_log` for tracking errors
- Review GTM Preview mode
- Verify transient data: `SELECT * FROM wp_options WHERE option_name LIKE '_transient_%'`
- Check browser console for JavaScript errors
