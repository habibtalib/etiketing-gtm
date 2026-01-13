# GTM + GA4 Multi-Environment Setup Guide

Complete setup guide for staging and production environments.

## Your Setup

- **Staging:** https://tiketbas.my/
- **Production:** https://www.eticketing.my/ (already has GA4)

---

## Recommended Architecture

### ✅ Use SAME Google Account

**One Google Account for both environments:**
- Easier to manage everything in one place
- Can copy configurations between environments
- Single billing (if needed)
- Consistent access control

### ✅ Use DIFFERENT GTM Containers

**Two separate GTM containers:**
- **Staging Container:** GTM-STAGING
- **Production Container:** GTM-M4XL6LCX (you already have this)

**Why separate containers?**
- Prevents accidental staging data in production analytics
- Can test GTM changes safely in staging
- Different team members can have different access levels
- Easy to see which environment you're working on

### ✅ Use DIFFERENT GA4 Properties

**Two separate GA4 properties:**
- **Staging Property:** ETiketing - Staging (G-STAGING123)
- **Production Property:** ETiketing - Production (G-LIVE456)

**Why separate properties?**
- ❌ **NO mixing of test data with real customer data**
- Clean production analytics for business decisions
- Can experiment freely in staging
- Accurate CAC calculations in production

---

## Current Situation Analysis

### Production (www.eticketing.my)
- ✅ Already has GA4 installed
- ❌ No GTM yet (you have GTM-M4XL6LCX code ready but not deployed)
- **Action needed:** Deploy GTM, integrate with existing GA4

### Staging (tiketbas.my)
- ❌ No GTM
- ❌ No GA4
- **Action needed:** Set up from scratch with separate container/property

---

## Setup Architecture Diagram

```
Google Account: your-email@gmail.com
│
├── GTM Account: ETiketing
│   ├── Container 1: ETiketing - Staging
│   │   └── Container ID: GTM-XXXXXXX (new)
│   │       └── Domain: tiketbas.my
│   │
│   └── Container 2: ETiketing - Production
│       └── Container ID: GTM-M4XL6LCX (existing)
│           └── Domain: www.eticketing.my
│
└── GA4 Account: ETiketing
    ├── Property 1: ETiketing - Staging
    │   └── Measurement ID: G-XXXXXXXXXX (new)
    │       └── Data Stream: tiketbas.my
    │
    └── Property 2: ETiketing - Production
        └── Measurement ID: G-YYYYYYYYYY (existing)
            └── Data Stream: www.eticketing.my
```

---

## Step-by-Step Setup

---

## Part 1: Create Staging Environment

### Step 1.1: Create Staging GTM Container

1. Go to: https://tagmanager.google.com/
2. Click **Create Account** (or use existing account)
3. Configure:
   - **Account Name:** `ETiketing` (if new) or use existing
   - **Country:** Malaysia
   - Click **Continue**
4. Configure Container:
   - **Container name:** `ETiketing - Staging`
   - **Target platform:** Web
   - Click **Create**
5. Accept Terms of Service
6. **Copy the new Container ID** (e.g., `GTM-ABC123`)

**Save this ID for later:** `GTM-___________` (staging)

### Step 1.2: Create Staging GA4 Property

1. Go to: https://analytics.google.com/
2. Click **Admin** (bottom left)
3. Under **Account**, select your account (or create new)
4. Click **Create Property** (under Property column)
5. Configure:
   - **Property name:** `ETiketing - Staging`
   - **Reporting time zone:** `(GMT+08:00) Kuala Lumpur`
   - **Currency:** `Malaysian Ringgit (MYR)`
6. Click **Next**
7. Business details:
   - **Industry:** Travel
   - **Business size:** Your size
8. Click **Next** → **Create**
9. Set up Data Stream:
   - Click **Web**
   - **Website URL:** `https://tiketbas.my`
   - **Stream name:** `Tiketbas Staging`
   - **Enhanced measurement:** Toggle ON
10. Click **Create stream**
11. **Copy Measurement ID** (e.g., `G-ABC123XYZ`)

**Save this ID for later:** `G-___________` (staging)

### Step 1.3: Configure Staging Files

Update the 6 files you already modified, but create **STAGING versions**:

**File:** `wp-content/plugins/eticketing-booking/includes/core/functions.php`

Change line 2525 from:
```php
})(window,document,'script','dataLayer','GTM-M4XL6LCX');</script>
```

To:
```php
})(window,document,'script','dataLayer','GTM-STAGING-ID');</script>
```

And line 2538 from:
```php
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-M4XL6LCX"
```

To:
```php
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-STAGING-ID"
```

**Replace `GTM-STAGING-ID` with your actual staging container ID**

### Step 1.4: Deploy to Staging Server

Upload all 6 files to **tiketbas.my** server:

1. `wp-content/plugins/eticketing-booking/includes/core/functions.php` (with staging GTM ID)
2. `wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php`
3. `wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php`
4. `wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php`
5. `wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php`
6. `wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php`

### Step 1.5: Configure Staging GTM Container

Follow **GTM-CONSOLE-SETUP.md** but use:
- **Container:** ETiketing - Staging (GTM-STAGING-ID)
- **GA4 Measurement ID:** G-STAGING-ID (from Step 1.2)

Create the same setup:
- 10 Data Layer Variables
- 6 Triggers
- 7 Tags (GA4 Config with staging Measurement ID)

### Step 1.6: Test Staging

1. Go to: https://tiketbas.my/
2. Open GTM Preview mode (in staging container)
3. Test complete booking flow
4. Verify events in GA4 Real-Time (staging property)

---

## Part 2: Setup Production Environment

### Step 2.1: Verify Production GA4 Property

1. Go to: https://analytics.google.com/
2. Click **Admin** → **Property Settings**
3. Find your existing production property
4. Note the property name (e.g., `ETiketing - Production`)
5. Go to **Data Streams**
6. Click on your web stream (`www.eticketing.my`)
7. **Copy Measurement ID** (e.g., `G-PRODID123`)

**Save this ID:** `G-___________` (production)

### Step 2.2: Check Existing GA4 Installation

**Option A: GA4 Installed via Plugin**

1. Login to WordPress: https://www.eticketing.my/wp-admin
2. Go to **Plugins** → **Installed Plugins**
3. Look for: Site Kit by Google, MonsterInsights, or other analytics plugins
4. **If found:** Note the plugin name

**Option B: GA4 Hardcoded in Theme**

1. Go to **Appearance** → **Theme File Editor**
2. Check `header.php` for:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-
   ```
3. **If found:** Note the location

**Option C: GA4 via GTM (Already Exists)**

1. Check if GTM container already exists on production
2. View page source: https://www.eticketing.my/
3. Search for: `googletagmanager.com/gtm.js?id=GTM-`
4. **If found:** Production already has GTM (skip to Part 3)

### Step 2.3: Decision Point

**Scenario 1: Production has GA4 via Plugin/Hardcode (No GTM)**

✅ **Recommended Action:** Add GTM alongside existing GA4

**Why?**
- Keep existing GA4 for historical data continuity
- GTM provides additional tracking (e-commerce events)
- Eventually can migrate fully to GTM

**How?**
1. Deploy GTM code to production (GTM-M4XL6LCX)
2. Keep existing GA4 installation as-is
3. In GTM, add GA4 Config tag pointing to SAME Measurement ID
4. Result: Same data, enhanced tracking via GTM

**Scenario 2: Production has GA4 via GTM (Already Exists)**

✅ **Recommended Action:** Update existing GTM container

**How?**
1. Access existing GTM container
2. Add new tags/triggers/variables from GTM-CONSOLE-SETUP.md
3. No code changes needed

**Scenario 3: Production has No Analytics**

✅ **Recommended Action:** Deploy GTM + GA4 together

**How?**
1. Deploy all 6 files with GTM-M4XL6LCX
2. Configure GTM with GA4 Config tag
3. Fresh start with proper tracking

### Step 2.4: Deploy GTM to Production

**Files already have GTM-M4XL6LCX configured** ✓

Upload to **www.eticketing.my** server:

```bash
# Via SFTP
sftp ftp.eticketing.com.my
cd /wp-content/plugins/eticketing-booking/includes/

# Upload core file
put core/functions.php core/functions.php

# Upload view files
put public/views/search-trip.php public/views/search-trip.php
put public/views/view-trip.php public/views/view-trip.php
put public/views/confirm-booking.php public/views/confirm-booking.php
put public/views/payment-success.php public/views/payment-success.php
put public/views/payment-failed.php public/views/payment-failed.php
```

### Step 2.5: Configure Production GTM Container

1. Go to: https://tagmanager.google.com/
2. Select container: **GTM-M4XL6LCX**
3. Follow **GTM-CONSOLE-SETUP.md**:
   - Create 10 Data Layer Variables
   - Create 6 Triggers
   - Create 7 Tags
4. **IMPORTANT:** Use **production GA4 Measurement ID** (G-PRODID123)

### Step 2.6: Handle Existing GA4 Installation

**If keeping existing GA4 plugin/code:**

1. **Do NOT remove** existing GA4
2. In GTM, when creating GA4 Config tag:
   - Use the SAME Measurement ID as existing installation
   - Set `send_page_view: false` to avoid duplicate page views

```javascript
GA4 Config Tag Settings:
- Configuration Settings → Fields to Set
  - Field: send_page_view, Value: false
```

3. This allows:
   - ✅ Historical data continuity
   - ✅ GTM tracks events (purchase, search, etc.)
   - ✅ Existing GA4 tracks page views
   - ❌ No duplicate data

**If removing existing GA4:**

1. Deactivate/remove analytics plugin OR
2. Remove hardcoded GA4 from theme
3. GTM will handle ALL tracking (recommended after testing)

---

## Part 3: Keeping Environments in Sync

### Method 1: Manual Copy (Simple)

When you make changes in staging GTM:

1. Test changes in staging container
2. Manually recreate same changes in production container
3. Variable names, triggers, tags should match

**Pros:** Full control, easy to understand
**Cons:** Manual work, prone to errors

### Method 2: Export/Import (Recommended)

GTM allows exporting/importing configurations:

#### Export from Staging
1. In staging GTM container
2. Go to **Admin** → **Export Container**
3. Select version to export
4. Download JSON file

#### Import to Production
1. In production GTM container
2. Go to **Admin** → **Import Container**
3. Upload staging JSON
4. Select: **Merge** → **Rename conflicting tags**
5. Review changes carefully
6. **IMPORTANT:** Update GA4 Config tag with production Measurement ID
7. Publish

**Pros:** Fast, accurate
**Cons:** Need to update environment-specific values (Measurement ID)

### Method 3: GTM Environments (Advanced)

GTM has built-in Environments feature:

1. In GTM, go to **Admin** → **Environments**
2. Default environments:
   - Latest (production)
   - Development (staging)
3. Each environment has unique container snippet
4. Use different snippets on different domains

**This is overkill for your setup** - stick with Method 2

---

## Environment-Specific Configuration

### What Should Be DIFFERENT

| Item | Staging | Production |
|------|---------|-----------|
| GTM Container ID | GTM-STAGING | GTM-M4XL6LCX |
| GA4 Measurement ID | G-STAGING | G-PRODUCTION |
| Domain | tiketbas.my | www.eticketing.my |
| Data Stream Name | Tiketbas Staging | ETiketing Production |

### What Should Be THE SAME

| Item | Both Environments |
|------|-------------------|
| Data Layer structure | Identical |
| Variable names | Identical |
| Trigger names | Identical |
| Tag names | Identical |
| Event names | Identical |
| Event parameters | Identical |

---

## Testing Strategy

### Staging Testing (tiketbas.my)
**Duration:** 5-7 days

1. Complete 20+ test bookings
2. Verify all events in GA4 Real-Time (staging property)
3. Check Revenue data accuracy
4. Test edge cases

### Production Deployment (www.eticketing.my)
**After staging validation**

1. Deploy GTM code to production
2. Configure production GTM container (same setup, different Measurement ID)
3. Test with 5-10 real bookings
4. Monitor for 48 hours
5. Compare data with existing GA4 (if applicable)

### Parallel Monitoring (First 2 Weeks)

Monitor both environments:
- Staging: Test new features before production
- Production: Real customer data

---

## Handling Existing Production GA4

### Scenario: You Want to Keep Historical Data

**Setup:**
```
Production (www.eticketing.my):
├── Existing GA4 Plugin/Code (keep for page views)
└── GTM + GA4 Config (for e-commerce events)
    └── Both point to SAME Measurement ID
```

**Configuration:**
1. Keep existing GA4 installation
2. Deploy GTM with GTM-M4XL6LCX
3. In GTM GA4 Config tag:
   - Measurement ID: G-PRODUCTION (same as existing)
   - Set `send_page_view: false`
4. Result: No duplicate page views, enhanced event tracking

### Scenario: Fresh Start (Recommended)

**Setup:**
```
Production (www.eticketing.my):
├── Remove existing GA4 plugin/code
└── GTM handles ALL tracking
```

**Configuration:**
1. Remove existing GA4 (after exporting historical data)
2. Deploy GTM with GTM-M4XL6LCX
3. In GTM, GA4 Config handles everything
4. Result: Clean, centralized tracking via GTM

**How to Preserve Historical Data:**
1. Before removing old GA4, note the date
2. Keep old GA4 property accessible for historical reports
3. New GTM data starts from deployment date
4. Can compare year-over-year with old data

---

## Configuration Summary

### Staging (tiketbas.my)

**Files to Upload:**
- 6 PHP files with **staging GTM container ID**

**GTM Container:**
- **Name:** ETiketing - Staging
- **ID:** GTM-STAGING
- **GA4 Config Tag → Measurement ID:** G-STAGING

**GA4 Property:**
- **Name:** ETiketing - Staging
- **Measurement ID:** G-STAGING
- **Data Stream:** tiketbas.my

### Production (www.eticketing.my)

**Files to Upload:**
- 6 PHP files with **GTM-M4XL6LCX** (already configured ✓)

**GTM Container:**
- **Name:** ETiketing - Production
- **ID:** GTM-M4XL6LCX ✓
- **GA4 Config Tag → Measurement ID:** G-PRODUCTION

**GA4 Property:**
- **Name:** ETiketing - Production (existing)
- **Measurement ID:** G-PRODUCTION (existing)
- **Data Stream:** www.eticketing.my (existing)

---

## Quick Start Checklist

### Staging Setup
- [ ] Create staging GTM container (get GTM-STAGING ID)
- [ ] Create staging GA4 property (get G-STAGING ID)
- [ ] Update functions.php with GTM-STAGING ID
- [ ] Upload 6 files to tiketbas.my server
- [ ] Configure staging GTM container (10 vars, 6 triggers, 7 tags)
- [ ] Test in GTM Preview mode
- [ ] Verify data in GA4 staging property
- [ ] Complete 20+ test bookings

### Production Setup
- [ ] Get production GA4 Measurement ID (G-PRODUCTION)
- [ ] Verify GTM-M4XL6LCX in files (already done ✓)
- [ ] Upload 6 files to www.eticketing.my server
- [ ] Configure production GTM container (10 vars, 6 triggers, 7 tags)
- [ ] Use G-PRODUCTION in GA4 Config tag
- [ ] Decide: keep or remove existing GA4
- [ ] Test in GTM Preview mode
- [ ] Monitor for 48 hours
- [ ] Compare with historical data (if applicable)

---

## Cost Considerations

### Google Tag Manager
- ✅ **Free** (unlimited containers, unlimited tags)

### Google Analytics 4
- ✅ **Free** up to 10 million events/month per property
- Your estimated traffic (both sites): ~100K-500K events/month
- **Cost:** $0

### Total Cost: $0
No additional cost for separate environments.

---

## Best Practices

### 1. Clear Naming Convention
```
Staging Container: ETiketing - Staging
Production Container: ETiketing - Production

Staging Property: ETiketing - Staging (tiketbas.my)
Production Property: ETiketing - Production (www.eticketing.my)
```

### 2. Access Control
- Admin access: Owner only
- Editor access: Developers (can edit but not publish)
- Viewer access: Marketing team, analysts

### 3. Version Control
- Always create version descriptions in GTM
- Document changes: "Added purchase event tracking - 2025-11-11"
- Use GTM workspace for testing before publishing

### 4. Data Separation
- **NEVER** mix staging and production data
- Use IP filters in GA4 if needed (exclude your office IP from production)
- Tag staging data with custom dimension (optional)

### 5. Testing Workflow
```
1. Make changes in Staging GTM → Test → Publish
2. Export staging configuration → Import to Production
3. Update environment-specific values (Measurement ID)
4. Test in Production GTM Preview → Publish
```

---

## TL;DR - Quick Answer

**Setup:** Use SAME Google account, DIFFERENT containers & properties

**Staging (tiketbas.my):**
- New GTM container: `GTM-STAGING` (create new)
- New GA4 property: `G-STAGING` (create new)
- Deploy 6 files with staging GTM ID

**Production (www.eticketing.my):**
- Existing GTM container: `GTM-M4XL6LCX` ✓ (already have)
- Existing GA4 property: `G-PRODUCTION` ✓ (already have)
- Deploy 6 files with `GTM-M4XL6LCX` ✓ (already configured)

**Next Steps:**
1. Create staging GTM + GA4 (new)
2. Test staging for 5-7 days
3. Deploy to production (use existing GTM-M4XL6LCX + GA4)
4. Monitor production for 48 hours
5. You're done!

---

**Total Time:**
- Staging setup: 2-3 hours
- Production setup: 1-2 hours
- Testing: 5-7 days (staging) + 2 days (production)
