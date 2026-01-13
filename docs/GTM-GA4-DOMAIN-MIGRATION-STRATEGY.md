# GTM + GA4 Domain Migration Strategy

Migration from **www.eticketing.my** → **tiketbas.my**

## Your Situation

- **Old Domain (Current Live):** https://www.eticketing.my/ - will be discontinued
- **New Domain (Will Be Live):** https://tiketbas.my/ - will become production
- **Current Setup:** www.eticketing.my has GA4 already installed
- **Goal:** Migrate to tiketbas.my while preserving analytics data

---

## Recommended Strategy: Single Production Setup

### ✅ Use ONE Production Environment

Since tiketbas.my will REPLACE www.eticketing.my (not run parallel):

**One GTM Container:**
- **Container:** GTM-M4XL6LCX (use this for tiketbas.my)
- **Domain:** tiketbas.my (new production)

**One GA4 Property:**
- **Property:** ETiketing - Production (existing)
- **Measurement ID:** G-PRODUCTION (existing from www.eticketing.my)
- **Action:** Add NEW data stream for tiketbas.my

**Why this approach?**
- ✅ Preserves historical data from www.eticketing.my
- ✅ Continuous analytics (no data gap)
- ✅ Same Measurement ID = year-over-year comparisons work
- ✅ One GA4 property to manage
- ✅ Accurate CAC calculations over time

---

## Migration Timeline

### Phase 1: Prepare New Domain (Days 1-7)
**Setup tiketbas.my with GTM + GA4**

### Phase 2: Testing Period (Days 8-14)
**Parallel operation - both domains live**

### Phase 3: Domain Switch (Day 15)
**Redirect www.eticketing.my → tiketbas.my**

### Phase 4: Cleanup (Days 16-30)
**Monitor new domain, deprecate old domain**

---

## Detailed Migration Steps

---

## Phase 1: Prepare New Domain (tiketbas.my)

### Step 1.1: Update GA4 Property - Add New Data Stream

Your existing GA4 property needs to track BOTH domains during transition.

1. Go to: https://analytics.google.com/
2. Click **Admin** → Select your existing property
3. Click **Data Streams**
4. Click **Add stream** → **Web**
5. Configure:
   - **Website URL:** `https://tiketbas.my`
   - **Stream name:** `Tiketbas (New Production)`
   - **Enhanced measurement:** Toggle ON
6. Click **Create stream**
7. Note: This uses the SAME Measurement ID (G-PRODUCTION)

**Result:**
- One GA4 property tracking TWO domains
- Same Measurement ID: G-PRODUCTION
- Both domains feed into same reports

### Step 1.2: Deploy GTM to New Domain (tiketbas.my)

Your files are already configured with **GTM-M4XL6LCX** ✓

**Upload to tiketbas.my server:**

```bash
# Via SFTP to tiketbas.my server
sftp user@tiketbas.my
cd /wp-content/plugins/eticketing-booking/includes/

# Upload all 6 files
put core/functions.php core/functions.php
put public/views/search-trip.php public/views/search-trip.php
put public/views/view-trip.php public/views/view-trip.php
put public/views/confirm-booking.php public/views/confirm-booking.php
put public/views/payment-success.php public/views/payment-success.php
put public/views/payment-failed.php public/views/payment-failed.php
```

**Files already have GTM-M4XL6LCX configured - no changes needed ✓**

### Step 1.3: Configure GTM Container

GTM container **GTM-M4XL6LCX** will serve tiketbas.my.

1. Go to: https://tagmanager.google.com/
2. Select container: **GTM-M4XL6LCX**
3. Follow **GTM-CONSOLE-SETUP.md** to create:
   - 10 Data Layer Variables
   - 6 Triggers
   - 7 Tags
4. **IMPORTANT:** In GA4 Config tag, use **EXISTING production Measurement ID** (G-PRODUCTION)

### Step 1.4: Test on New Domain

1. Go to: https://tiketbas.my/
2. Enable GTM Preview mode
3. Complete test booking
4. Verify events fire correctly
5. Check GA4 Real-Time:
   - Go to: https://analytics.google.com/
   - **Reports** → **Realtime**
   - Should see your test traffic
   - Look for data stream: **Tiketbas (New Production)**

**Expected Result:**
- Events appear in GA4 Real-Time
- Data tagged with tiketbas.my hostname
- Same GA4 property as old domain

---

## Phase 2: Parallel Operation (Both Domains Live)

During this phase, both domains are live and tracking to same GA4 property.

### Step 2.1: Add Hostname Dimension in GA4

To distinguish traffic between domains:

1. Go to GA4 → **Admin** → **Custom definitions**
2. Click **Create custom dimension**
3. Configure:
   - **Dimension name:** `Domain`
   - **Scope:** Event
   - **Event parameter:** `hostname` (built-in)
4. Click **Save**

Now you can filter reports by domain:
- www.eticketing.my = old traffic
- tiketbas.my = new traffic

### Step 2.2: Monitor Both Domains (7-14 Days)

**On tiketbas.my:**
- Complete 20+ real bookings
- Monitor all events fire correctly
- Verify purchase events track revenue
- Check for JavaScript errors

**On www.eticketing.my:**
- Continue normal operations
- Current GA4 keeps working
- Compare booking flow metrics with tiketbas.my

**In GA4 Reports:**
- Use hostname filter to compare domains
- Verify tiketbas.my events match www.eticketing.my patterns
- Check conversion rates are similar

### Step 2.3: Compare Data Quality

Create GA4 Exploration report:

1. **Explore** → **Blank**
2. **Dimensions:** Add `Hostname`
3. **Metrics:** Add:
   - `Event count`
   - `Sessions`
   - `Purchase revenue`
   - `Conversions` (purchase event)
4. **Filters:** Date range = last 7 days
5. Compare:
   ```
   www.eticketing.my:
   - Events: 10,000
   - Sessions: 2,000
   - Revenue: RM 50,000
   - Purchases: 500

   tiketbas.my:
   - Events: 1,000
   - Sessions: 200
   - Revenue: RM 5,000
   - Purchases: 50
   ```

**Verify:**
- Event distribution is similar (not exact numbers, but patterns)
- Purchase events capture revenue correctly
- No major discrepancies

---

## Phase 3: Domain Switch

### Step 3.1: Pre-Switch Checklist

- [ ] tiketbas.my GTM/GA4 tested for 7+ days
- [ ] 20+ successful bookings completed on tiketbas.my
- [ ] All events fire correctly (verified in GTM Preview)
- [ ] Purchase events track revenue accurately
- [ ] No JavaScript errors in browser console
- [ ] Mobile and desktop tested
- [ ] Payment gateway works on tiketbas.my
- [ ] Email notifications work from tiketbas.my

### Step 3.2: DNS and Redirect Strategy

**Option A: Simple Redirect (Recommended)**

Set up 301 redirects on www.eticketing.my → tiketbas.my:

```apache
# In .htaccess on www.eticketing.my server
RewriteEngine On
RewriteCond %{HTTP_HOST} ^(www\.)?eticketing\.my$ [NC]
RewriteRule ^(.*)$ https://tiketbas.my/$1 [R=301,L]
```

**Benefits:**
- SEO: Search engines transfer rankings to new domain
- User bookmarks: Automatically redirect to new domain
- Existing links: Continue to work

**Option B: DNS Switch (Alternative)**

Point www.eticketing.my DNS to tiketbas.my server:
- Update A record for eticketing.my
- Update A record for www.eticketing.my
- Point to tiketbas.my server IP

**Not recommended** - breaks historical links

### Step 3.3: Update External References

Before switching:
- [ ] Update Google Search Console (add tiketbas.my property)
- [ ] Update Google My Business (if applicable)
- [ ] Update social media profiles (Facebook, Instagram)
- [ ] Update email signatures
- [ ] Update marketing materials
- [ ] Notify partners/affiliates of domain change
- [ ] Update payment gateway callback URLs (if needed)

### Step 3.4: Switch Day

**Morning:**
1. Announce domain change to customers (email, social media)
2. Implement 301 redirects on www.eticketing.my
3. Test: Visit www.eticketing.my → should redirect to tiketbas.my
4. Monitor GA4 Real-Time for traffic spike

**Throughout Day:**
1. Monitor GA4 Real-Time reports every 2 hours
2. Check for error spikes in browser console
3. Monitor booking completion rate
4. Check payment gateway success rate
5. Verify email notifications working

**Evening:**
1. Review full day metrics in GA4
2. Compare with previous day (on old domain)
3. Check for issues

### Step 3.5: Post-Switch Monitoring (Days 1-7)

**Daily Checks:**
- GA4 Real-Time: Verify traffic levels
- E-commerce purchases: Check revenue tracking
- Conversion rate: Compare to historical average
- Error logs: Check for PHP/JavaScript errors
- Payment success rate: Monitor transaction completions

**Expected Metrics:**
```
Day 1: 70-90% of normal traffic (some users may still have cached old domain)
Day 2-3: 90-100% of normal traffic
Day 4-7: 100% of normal traffic on tiketbas.my
```

---

## Phase 4: Cleanup

### Step 4.1: Remove Old Data Stream (After 30 Days)

After 30 days, when all traffic moved to tiketbas.my:

1. Go to GA4 → **Admin** → **Data Streams**
2. Click on old stream: **www.eticketing.my**
3. Click **Delete stream** (top right)
4. Confirm deletion

**Note:** Historical data preserved, just stops collecting new data from old domain

### Step 4.2: Update GTM Container Settings

In GTM container GTM-M4XL6LCX:

1. Go to **Admin** → **Container Settings**
2. Update:
   - **Container name:** `ETiketing - Production (tiketbas.my)` (optional, for clarity)
   - **Description:** Add note about domain migration

### Step 4.3: Deprecate Old Domain

**After 60-90 days:**
- Stop renewing www.eticketing.my domain (or keep for brand protection)
- Remove 301 redirects (optional, recommended to keep for SEO)
- Archive old website files

**Keep 301 redirects for at least 1 year** for SEO and user bookmarks.

---

## Data Continuity Strategy

### Historical Data Preservation

With this migration strategy, you get:

**Before Migration (Jan-Oct 2025):**
- Data from: www.eticketing.my
- Hostname: www.eticketing.my
- All historical metrics preserved

**During Migration (Nov 2025):**
- Data from: www.eticketing.my + tiketbas.my
- Can filter by hostname
- Both domains in same reports

**After Migration (Dec 2025+):**
- Data from: tiketbas.my only
- Historical data still accessible
- Year-over-year comparisons work

### GA4 Reports Will Show:

```
Revenue Report (Jan 2024 - Jan 2026):
├── Jan-Oct 2024: www.eticketing.my (RM 500,000)
├── Nov-Dec 2024: Mixed (www.eticketing.my + tiketbas.my)
└── Jan 2025+: tiketbas.my (RM 600,000)

Total Revenue (2 years): RM 1.1M
Year-over-year growth: +20%
```

**Continuity maintained ✓**

---

## Alternative Strategy: Fresh Start

If you DON'T want historical data continuity:

### Create NEW GA4 Property

1. Create new GA4 property: **ETiketing - New**
2. Get new Measurement ID: G-NEWPROD456
3. Use GTM-M4XL6LCX with NEW Measurement ID
4. Deploy to tiketbas.my

**Result:**
- Clean slate from tiketbas.my
- Old data in separate property
- No mixing of domains

**When to use this:**
- Complete rebranding
- Different business model
- Want clear separation
- Don't need historical comparisons

**Disadvantages:**
- Lose year-over-year comparisons
- Two GA4 properties to manage
- No continuity for CAC calculations

**NOT recommended for your case** - you want continuous analytics.

---

## Rollback Plan

If migration has critical issues:

### Emergency Rollback (Within 24 Hours)

1. **Remove 301 redirects** on www.eticketing.my
2. **Point DNS back** to old server (if changed)
3. **Disable GTM** on tiketbas.my temporarily:
   ```php
   // In functions.php, comment out:
   // add_action('wp_head', 'eticketing_gtm_init', 0);
   ```
4. **Announce rollback** to customers
5. **Investigate issues** on tiketbas.my
6. **Fix and retry** migration when ready

### Partial Rollback (Soft Launch)

If issues are non-critical:
1. Keep redirects in place
2. Fix issues on live tiketbas.my
3. Monitor closely
4. No need to rollback completely

**Common Issues and Fixes:**

| Issue | Fix |
|-------|-----|
| Events not firing | Check GTM container ID in code |
| Revenue not tracking | Verify PHP variables in payment-success.php |
| High bounce rate | Check page load speed, server issues |
| Payment failures | Verify payment gateway URLs updated |

---

## GTM + GA4 Configuration Summary

### Single Production Setup

**GTM Container:**
- **ID:** GTM-M4XL6LCX
- **Name:** ETiketing - Production
- **Serves:** tiketbas.my (after migration)

**GA4 Property:**
- **Name:** ETiketing - Production (existing)
- **Measurement ID:** G-PRODUCTION (existing - get this from current www.eticketing.my setup)
- **Data Streams:**
  - Stream 1: www.eticketing.my (deprecated after migration)
  - Stream 2: tiketbas.my (new production) ✓

**Files Deployment:**
- Already configured with GTM-M4XL6LCX ✓
- Upload 6 files to tiketbas.my server
- No code changes needed

**GTM Console Configuration:**
- 10 Variables
- 6 Triggers
- 7 Tags (GA4 Config → Measurement ID: G-PRODUCTION from existing property)

---

## Migration Timeline Summary

```
Week 1 (Days 1-7):
├── Deploy GTM to tiketbas.my
├── Add tiketbas.my data stream to GA4
├── Configure GTM container
└── Test with 20+ bookings

Week 2 (Days 8-14):
├── Both domains live (parallel operation)
├── Monitor data quality
├── Compare metrics
└── Prepare for switch

Week 3 (Day 15):
├── Implement 301 redirects
├── Switch DNS (if needed)
├── Monitor traffic migration
└── Daily checks

Week 4-6 (Days 16-30):
├── Monitor new domain performance
├── Verify all systems stable
├── Remove old data stream (after 30 days)
└── Archive old domain
```

**Total Migration Time:** 2-4 weeks

---

## Quick Start: What You Need Right Now

### Step 1: Get Your Existing GA4 Measurement ID

1. Go to: https://analytics.google.com/
2. Find the GA4 property for www.eticketing.my
3. Go to **Admin** → **Data Streams**
4. Click on existing stream
5. **Copy Measurement ID** (G-XXXXXXXXXX)

**Save this:** `G-___________`

### Step 2: Add tiketbas.my Data Stream

1. In same GA4 property, click **Add stream** → **Web**
2. URL: `https://tiketbas.my`
3. Stream name: `Tiketbas Production`
4. Click **Create**
5. Uses SAME Measurement ID ✓

### Step 3: Deploy to tiketbas.my

Your 6 files already have GTM-M4XL6LCX configured ✓

Upload to tiketbas.my server (no code changes needed)

### Step 4: Configure GTM Console

1. Go to: https://tagmanager.google.com/
2. Container: GTM-M4XL6LCX
3. Follow GTM-CONSOLE-SETUP.md
4. **Use the Measurement ID from Step 1** (existing production ID)

### Step 5: Test on tiketbas.my

- Complete test bookings
- Verify events in GA4 Real-Time
- Monitor for 7 days

### Step 6: Switch Domains

- Implement 301 redirects
- Monitor for 30 days
- Done!

---

## Cost and Resources

**Google Services:**
- GTM: Free
- GA4: Free (up to 10M events/month)
- Total: $0

**Time Investment:**
- Setup: 3-4 hours
- Testing: 7-14 days monitoring
- Migration: 1 day (switch day)
- Post-migration: 30 days monitoring

**Team Required:**
- 1 Developer (deploy code, configure GTM)
- 1 Analyst (monitor GA4, verify data)
- 1 Marketing (update external references)

---

## FAQ

**Q: Will I lose historical data?**
A: No. Using same GA4 property preserves all historical data from www.eticketing.my.

**Q: Do I need two GTM containers?**
A: No. One container (GTM-M4XL6LCX) serves the new domain (tiketbas.my).

**Q: What happens to old domain analytics?**
A: Historical data remains in GA4. After migration, new data comes from tiketbas.my only.

**Q: Can I test without affecting production?**
A: Yes. During Phase 2 (parallel operation), test on tiketbas.my while www.eticketing.my continues normal operation.

**Q: How long should redirects stay active?**
A: Keep 301 redirects for at least 1 year (recommended: permanently for SEO).

**Q: What if I want to keep both domains?**
A: If both domains remain active long-term, use the Multi-Environment Setup guide instead (GTM-GA4-MULTI-ENVIRONMENT-SETUP.md).

---

## TL;DR - Quick Answer

**Setup:** Single production environment, domain migration

**Configuration:**
- Use SAME GA4 property (existing from www.eticketing.my)
- Use ONE GTM container (GTM-M4XL6LCX)
- Add tiketbas.my as NEW data stream in existing GA4 property

**Strategy:**
1. Get existing GA4 Measurement ID from www.eticketing.my
2. Add tiketbas.my data stream to SAME GA4 property
3. Deploy GTM to tiketbas.my (files already configured ✓)
4. Configure GTM console with existing Measurement ID
5. Test tiketbas.my for 7-14 days (both domains live)
6. Redirect www.eticketing.my → tiketbas.my
7. Monitor for 30 days
8. Done - tiketbas.my is now production with continuous analytics

**Result:** Seamless migration with historical data preserved ✓
