# Google Analytics 4 (GA4) Installation Guide

Three methods to install GA4 on your ETiketing WordPress site.

## Table of Contents

1. [Method 1: Via GTM (Recommended)](#method-1-via-gtm-recommended)
2. [Method 2: Via WordPress Plugin](#method-2-via-wordpress-plugin)
3. [Method 3: Hardcode in Plugin](#method-3-hardcode-in-plugin)

---

## Prerequisites

Before starting, you need a GA4 property and Measurement ID.

### Create GA4 Property

1. Go to: https://analytics.google.com/
2. Click **Admin** (bottom left gear icon)
3. Under **Account** column, select your account (or create new)
4. Click **Create Property**
5. Configure property:
   - **Property name:** `ETiketing - Production`
   - **Reporting time zone:** `(GMT+08:00) Kuala Lumpur`
   - **Currency:** `Malaysian Ringgit (MYR)`
6. Click **Next**
7. Business details:
   - **Industry category:** `Travel`
   - **Business size:** Select your size
8. Click **Next**
9. Business objectives: Select **Examine user behavior**
10. Click **Create**
11. Accept Terms of Service

### Get Measurement ID

1. After creating property, you'll see **Data collection** setup
2. Click **Web**
3. Configure data stream:
   - **Website URL:** `https://eticketing.my` (or your domain)
   - **Stream name:** `ETiketing Website`
   - **Enhanced measurement:** Toggle ON (recommended)
     - Page views ✓
     - Scrolls ✓
     - Outbound clicks ✓
     - Site search ✓
     - Form interactions ✓
     - Video engagement ✓
     - File downloads ✓
4. Click **Create stream**
5. **Copy your Measurement ID** (format: `G-XXXXXXXXXX`)

**Example:** `G-ABC123XYZ4`

---

## Method 1: Via GTM (Recommended)

**Advantages:**
- ✅ GTM already installed (GTM-M4XL6LCX)
- ✅ Easy to manage and update
- ✅ No additional code deployment
- ✅ Can add/remove without touching code

**Disadvantages:**
- ⚠️ Requires GTM console access

### Step 1.1: Add GA4 Config Tag in GTM

This was already covered in `GTM-CONSOLE-SETUP.md`, but here's a quick recap:

1. Go to GTM: https://tagmanager.google.com/
2. Select container: **GTM-M4XL6LCX**
3. Click **Tags** → **New**
4. Tag Configuration:
   - **Tag Type:** Google Analytics: GA4 Configuration
   - **Tag Name:** `GA4 - Config`
   - **Measurement ID:** Paste your `G-XXXXXXXXXX`
5. Triggering:
   - Select **All Pages**
6. Click **Save**
7. Click **Submit** → **Publish**

### Step 1.2: Verify Installation

1. Open your website: https://eticketing.my
2. Open browser DevTools (F12)
3. Go to **Network** tab
4. Filter: `collect`
5. Refresh page
6. Look for requests to `google-analytics.com/g/collect?...`
7. Should see your Measurement ID in URL

**✓ Done! GA4 is now tracking via GTM.**

---

## Method 2: Via WordPress Plugin

**Advantages:**
- ✅ No coding required
- ✅ Easy WordPress admin interface
- ✅ Automatic updates

**Disadvantages:**
- ⚠️ Another plugin to maintain
- ⚠️ Potential conflicts with other plugins
- ⚠️ May add extra database queries

### Recommended Plugin: Site Kit by Google

**Site Kit by Google** is the official Google plugin for WordPress.

#### Step 2.1: Install Site Kit Plugin

1. Login to WordPress admin: `https://eticketing.my/wp-admin`
2. Go to **Plugins** → **Add New**
3. Search for: `Site Kit by Google`
4. Find **Site Kit by Google** (by Google)
5. Click **Install Now**
6. Click **Activate**

#### Step 2.2: Connect to Google Account

1. After activation, you'll see **Set up Site Kit** screen
2. Click **Start setup**
3. Sign in with your Google account (same account with GA4 access)
4. Click **Allow** to grant permissions:
   - View and manage Google Analytics data
   - View Search Console data
   - etc.
5. Click **Go to my Dashboard**

#### Step 2.3: Connect Analytics

1. In Site Kit dashboard, find **Analytics** module
2. Click **Connect Service**
3. Select your GA4 property: **ETiketing - Production**
4. Select your data stream: **ETiketing Website**
5. Click **Configure Analytics**
6. Toggle ON: **Use snippet**
7. Click **Confirm**

#### Step 2.4: Verify Installation

1. Visit your website homepage
2. Open browser DevTools (F12) → **Network** tab
3. Filter: `gtag`
4. Refresh page
5. Look for `gtag/js?id=G-XXXXXXXXXX` request

**✓ Done! GA4 is now tracking via Site Kit plugin.**

#### Step 2.5: Verify in GA4

1. Go to GA4: https://analytics.google.com/
2. Click **Reports** → **Realtime**
3. Open your website in another tab
4. Within 1-2 minutes, you should see:
   - 1 user active
   - Page views appearing
   - Events: `page_view`, `first_visit`, `session_start`

---

## Method 3: Hardcode in Plugin

**Advantages:**
- ✅ Full control over implementation
- ✅ No extra plugins
- ✅ Consistent with GTM approach

**Disadvantages:**
- ⚠️ Requires manual code deployment
- ⚠️ Need to update files on server

This method adds GA4 directly to your custom plugin, similar to how we added GTM.

### Step 3.1: Get GA4 Tracking Code

After creating your GA4 property and data stream, Google provides tracking code:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-XXXXXXXXXX');
</script>
```

**Replace `G-XXXXXXXXXX` with your actual Measurement ID**

### Step 3.2: Add to functions.php

We'll add GA4 tracking code to the same functions.php file where GTM is installed.

**File:** `wp-content/plugins/eticketing-booking/includes/core/functions.php`

#### Option A: Add After GTM (Recommended)

Add this code after the GTM initialization functions (after line 2542):

```php
//GOOGLE ANALYTICS 4 (GA4)--------------------------------------------------------------------------------------------------------
/**
 * Initialize GA4 Tracking
 * Add this code to wp_head to initialize GA4 analytics
 */
add_action('wp_head', 'eticketing_ga4_init', 1);
function eticketing_ga4_init() {
    // Get GA4 Measurement ID from WordPress options (allows easy updates via admin)
    $ga4_measurement_id = 'G-XXXXXXXXXX'; // Replace with your Measurement ID

    if (empty($ga4_measurement_id)) {
        return; // Don't output code if no ID configured
    }
    ?>
    <!-- Google tag (gtag.js) -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=<?php echo esc_attr($ga4_measurement_id); ?>"></script>
    <script>
      window.dataLayer = window.dataLayer || [];
      function gtag(){dataLayer.push(arguments);}
      gtag('js', new Date());

      gtag('config', '<?php echo esc_js($ga4_measurement_id); ?>', {
        'currency': 'MYR',
        'send_page_view': true
      });
    </script>
    <?php
}
```

#### Option B: Use GTM's Data Layer (If GTM Already Installed)

Since GTM already initializes `window.dataLayer`, we can share it with GA4:

```php
//GOOGLE ANALYTICS 4 (GA4) via Shared Data Layer with GTM----------------------------------------
/**
 * Initialize GA4 Tracking (shares data layer with GTM)
 * Add this code to wp_head to initialize GA4 analytics
 */
add_action('wp_head', 'eticketing_ga4_init', 1);
function eticketing_ga4_init() {
    $ga4_measurement_id = 'G-XXXXXXXXXX'; // Replace with your Measurement ID

    if (empty($ga4_measurement_id)) {
        return;
    }
    ?>
    <!-- Google tag (gtag.js) - Integrated with GTM -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=<?php echo esc_attr($ga4_measurement_id); ?>"></script>
    <script>
      window.dataLayer = window.dataLayer || [];
      function gtag(){dataLayer.push(arguments);}
      gtag('js', new Date());

      // Configure GA4
      gtag('config', '<?php echo esc_js($ga4_measurement_id); ?>', {
        'currency': 'MYR',
        'send_page_view': true,
        'allow_google_signals': true,
        'allow_ad_personalization_signals': true
      });

      // Enhanced E-commerce tracking
      gtag('set', 'user_properties', {
        'customer_type': 'guest'
      });
    </script>
    <?php
}
```

### Step 3.3: Update functions.php on Server

1. **Backup existing file first:**
   ```bash
   # Via SFTP, download current functions.php as backup
   functions.php.backup
   ```

2. **Edit local file:**
   - Open: `wp-content/plugins/eticketing-booking/includes/core/functions.php`
   - Go to line 2542 (after GTM code)
   - Add GA4 code from Step 3.2 (Option A or B)
   - **Replace `G-XXXXXXXXXX` with your actual Measurement ID**

3. **Upload to server:**
   ```bash
   # Via SFTP
   sftp ftp.eticketing.com.my
   cd /wp-content/plugins/eticketing-booking/includes/core/
   put functions.php
   ```

### Step 3.4: Add Enhanced E-commerce Tracking (Optional)

If you want GA4 to track purchases directly (in addition to GTM), add this to your payment success page.

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php`

Add after the existing GTM purchase tracking (around line 120):

```php
<!-- GA4 Direct Purchase Tracking -->
<script>
// GA4 Purchase Event (direct tracking)
gtag('event', 'purchase', {
  transaction_id: '<?php echo esc_js($confirmBookingNo); ?>',
  value: <?php echo $totalAmount; ?>,
  currency: 'MYR',
  tax: 0,
  shipping: 0,
  items: [{
    item_id: '<?php echo esc_js($tripNo); ?>',
    item_name: '<?php echo esc_js($routeFrom . " to " . $routeTo); ?>',
    item_brand: '<?php echo esc_js($operator); ?>',
    item_category: 'Bus Ticket',
    price: <?php echo $totalAmount; ?>,
    quantity: 1
  }]
});
</script>
```

### Step 3.5: Verify Installation

1. Open your website: https://eticketing.my
2. View page source (Ctrl+U or Cmd+U)
3. Search for: `gtag/js?id=G-`
4. You should see:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   ```

5. Open DevTools (F12) → **Console** tab
6. Type: `gtag`
7. Should see: `function gtag(){dataLayer.push(arguments);}`

### Step 3.6: Test Tracking

1. Open website in incognito window
2. Open DevTools (F12) → **Network** tab
3. Filter: `collect`
4. Navigate through your site
5. You should see requests to:
   ```
   https://www.google-analytics.com/g/collect?v=2&tid=G-XXXXXXXXXX...
   ```

6. Check GA4 Real-Time report:
   - Go to: https://analytics.google.com/
   - **Reports** → **Realtime**
   - Should show 1 active user (you)

**✓ Done! GA4 is now tracking via hardcoded implementation.**

---

## Which Method Should You Choose?

### Choose Method 1 (GTM) if:
- ✅ You want centralized tag management
- ✅ You plan to add more marketing pixels (Facebook, TikTok, etc.)
- ✅ You want to avoid touching code in the future
- ✅ **RECOMMENDED if GTM is already installed** ⭐

### Choose Method 2 (Plugin) if:
- ✅ You prefer WordPress admin interface
- ✅ You want official Google support
- ✅ You want to see analytics in WordPress dashboard
- ✅ You're not comfortable with code

### Choose Method 3 (Hardcode) if:
- ✅ You want maximum control
- ✅ You want to minimize plugin dependencies
- ✅ You're comfortable deploying code
- ✅ You want fastest page load (no plugin overhead)

---

## Recommended Setup: GTM + GA4 Integration

Since you already have GTM installed (**GTM-M4XL6LCX**), the best approach is:

1. **Use Method 1** - Deploy GA4 via GTM
2. This keeps all tracking centralized in GTM
3. Easy to manage, update, or remove without code changes
4. Can add GA4 Config tag in GTM console in 2 minutes

### Quick Setup via GTM (2 Minutes)

1. Get your GA4 Measurement ID: `G-XXXXXXXXXX`
2. Login to GTM: https://tagmanager.google.com/
3. Click **Tags** → **New**
4. Select **Google Analytics: GA4 Configuration**
5. Enter Measurement ID: `G-XXXXXXXXXX`
6. Trigger: **All Pages**
7. Click **Save** → **Submit** → **Publish**
8. **Done!**

---

## Affected Files (Method 3 Only)

If you choose Method 3 (Hardcode), you need to upload:

### File 1: functions.php (GA4 Initialization)
```
wp-content/plugins/eticketing-booking/includes/core/functions.php
```
**What changed:** Added GA4 gtag.js initialization after GTM code (after line 2542)

### File 2: payment-success.php (Optional - Enhanced E-commerce)
```
wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php
```
**What changed:** Added GA4 purchase event tracking after line 120

---

## Verification Checklist

### In Browser
- [ ] Page source contains `gtag/js?id=G-XXXXXXXXXX`
- [ ] Console shows `gtag` function exists
- [ ] Network tab shows requests to `google-analytics.com/g/collect`

### In GA4 Real-Time Reports
- [ ] User count increases when visiting site
- [ ] Page views appear
- [ ] Events: `page_view`, `session_start`, `first_visit`
- [ ] Locations/devices show your data

### After Test Purchase
- [ ] `purchase` event appears in Real-Time
- [ ] Event parameters show transaction ID
- [ ] Revenue value matches booking amount

---

## Next Steps After Installation

1. **Wait 24-48 hours** for data collection
2. **Mark `purchase` as conversion:**
   - GA4 → **Admin** → **Events**
   - Find `purchase` event
   - Toggle **Mark as conversion** to ON
3. **Enable Google Signals:**
   - GA4 → **Admin** → **Data Settings** → **Data collection**
   - Enable **Google signals data collection**
4. **Link Google Ads** (if using):
   - GA4 → **Admin** → **Google Ads Links**
   - Click **Link** → Select Ads account

---

## Troubleshooting

### GA4 Not Tracking

**Check 1: Measurement ID is correct**
```javascript
// In browser console
dataLayer.forEach(item => console.log(item))
// Look for config with your G-XXXXXXXXXX
```

**Check 2: No browser extensions blocking**
- Disable ad blockers
- Disable privacy extensions
- Try incognito mode

**Check 3: Check Network tab**
- Open DevTools → Network
- Filter: `collect`
- Refresh page
- Should see `google-analytics.com/g/collect` requests

**Check 4: Verify property is not filtered**
- GA4 → **Admin** → **Data Settings** → **Data Filters**
- Ensure your IP is not filtered

### GTM and GA4 Both Installed - Duplicate Tracking?

**Issue:** If you use both Method 1 (GTM) and Method 3 (Hardcode), you'll have duplicate tracking.

**Solution:**
1. Choose ONE method
2. If GTM is already installed, use GTM to deploy GA4 (Method 1)
3. Remove hardcoded GA4 if duplicate tracking occurs

---

## Summary

| Method | Difficulty | Maintenance | Recommended For |
|--------|-----------|-------------|-----------------|
| **Method 1: GTM** | Easy | Easy | ⭐ Most users (GTM already installed) |
| **Method 2: Plugin** | Very Easy | Easy | WordPress admins, non-technical users |
| **Method 3: Hardcode** | Medium | Manual | Developers, maximum control |

**Our Recommendation:** Use **Method 1 (GTM)** since GTM-M4XL6LCX is already installed. It takes 2 minutes to set up in GTM console and requires no code deployment.

---

**Need Help?**
- GA4 Help Center: https://support.google.com/analytics/answer/9304153
- GTM Help: https://support.google.com/tagmanager
- Site Kit Plugin: https://wordpress.org/plugins/google-site-kit/
