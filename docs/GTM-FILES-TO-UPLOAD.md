# GTM Implementation - Files to Upload to Server

Complete list of files modified for GTM tracking. Upload these to your production server.

---

## Server Details

**Production Server:** eticketing.my / www.eticketing.my
**Upload Method:** FTP/SFTP
**Server:** ftp.eticketing.com.my

---

## Files to Upload (7 files)

### 1. Core Plugin File (GTM Initialization)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/core/functions.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/core/functions.php
```

**What changed:**
- Added GTM initialization code (lines 2509-2542)
- Adds GTM script to `<head>` via `wp_head` hook
- Adds GTM noscript to `<body>` via `wp_body_open` hook

---

### 2. Search Page (Stage 1)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php
```

**What changed:**
- Added tracking for search form view (`booking_step` event)
- Added tracking for search submission (`search_initiated` event)

---

### 3. Trip List Page (Stage 2)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php
```

**What changed:**
- Added tracking for trip list view (`booking_step` event)
- Added `trackTripSelection()` function (note: needs to be connected to buttons)

---

### 4. Booking Form Page (Stage 3)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php
```

**What changed:**
- Added PHP data extraction for booking details
- Added tracking for seat selection (`booking_step` event)
- Added tracking for payment initiation (`begin_checkout` event)
- Includes e-commerce product data

---

### 5. Payment Success Page (Stage 4)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php
```

**What changed:**
- Added PHP data extraction for transaction details
- Added tracking for successful purchase (`purchase` event)
- Includes e-commerce transaction data
- **CRITICAL for revenue tracking and CAC calculation**

---

### 6. Payment Failed Page (Stage 5)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php
```

**What changed:**
- Added PHP data extraction for failed transaction
- Added tracking for failed payment (`payment_failed` event)
- Captures failure reason

---

### 7. Payment Callback Page (NEW FIX)

**Local Path:**
```
/Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-callback.php
```

**Server Path:**
```
/wp-content/plugins/eticketing-booking/includes/public/views/payment-callback.php
```

**What changed:**
- Added GTM script directly to custom HTML (success case)
- Added GTM script directly to custom HTML (failure case)
- Added GTM noscript in both cases
- **JUST FIXED** - resolves "Not tagged" issue

---

## Upload Instructions

### Method 1: Via SFTP (Recommended)

```bash
# Connect to server
sftp ftp.eticketing.com.my

# Navigate to plugin directory
cd /wp-content/plugins/eticketing-booking/includes/

# Upload core file
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/core/functions.php core/functions.php

# Upload view files
cd public/views/
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php search-trip.php
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php view-trip.php
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php confirm-booking.php
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php payment-success.php
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php payment-failed.php
put /Users/habib/Git/etiketing/wp-content/plugins/eticketing-booking/includes/public/views/payment-callback.php payment-callback.php
```

### Method 2: Via FTP Client (FileZilla, Cyberduck, etc.)

1. Connect to: `ftp.eticketing.com.my`
2. Navigate to: `/wp-content/plugins/eticketing-booking/includes/`
3. Upload these files maintaining directory structure:
   - `core/functions.php`
   - `public/views/search-trip.php`
   - `public/views/view-trip.php`
   - `public/views/confirm-booking.php`
   - `public/views/payment-success.php`
   - `public/views/payment-failed.php`
   - `public/views/payment-callback.php`

### Method 3: Via cPanel File Manager

1. Login to cPanel
2. Go to **File Manager**
3. Navigate to: `/wp-content/plugins/eticketing-booking/includes/`
4. Upload files to correct directories

---

## Post-Upload Checklist

### 1. Clear All Caches

- **Browser cache:** Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- **WordPress cache:** If using caching plugin (WP Super Cache, W3 Total Cache)
- **Server cache:** OPcache, Varnish, CDN cache

### 2. Verify GTM Installation

1. Go to: `https://eticketing.my`
2. View page source (Ctrl+U or Cmd+U)
3. Search for: `GTM-M4XL6LCX`
4. **Should find:** GTM script in `<head>` and noscript in `<body>`

### 3. Test in GTM Preview Mode

1. GTM Console → **Preview** button
2. Enter: `https://eticketing.my`
3. Click **Connect**
4. Verify:
   - **Google Tag G-MX6W0JTQFE** fires ✓
   - **GA4 - Config** fires ✓
   - Navigate through booking flow and check events

### 4. Check Tag Coverage

1. GTM Console → **Admin** → **Tag Coverage**
2. Wait 24 hours for data collection
3. Verify all pages show as "Tagged"
4. `/paymentcallback/` should now be "Tagged" ✓

### 5. Verify in GA4 Real-Time

1. Go to: https://analytics.google.com/
2. **Reports** → **Realtime**
3. Navigate through booking flow on your site
4. Check events appear:
   - `page_view` ✓
   - `search` (from search_initiated)
   - `view_item_list` (from booking_step)
   - `begin_checkout` ✓
   - `purchase` ✓ (after completing booking)

---

## Backup Before Upload

**IMPORTANT:** Create backups before uploading

### Backup These Files on Server:

```bash
# Via SSH/SFTP - create backup directory
cd /wp-content/plugins/eticketing-booking/
mkdir backup-before-gtm-$(date +%Y%m%d)

# Copy files to backup
cp includes/core/functions.php backup-before-gtm-*/
cp includes/public/views/*.php backup-before-gtm-*/
```

### Or Download Existing Files First:

Use FTP client to download existing files to your local machine before uploading new versions.

---

## Rollback Plan

If something goes wrong after upload:

### Quick Rollback

1. Access server via FTP/SFTP
2. Navigate to: `/wp-content/plugins/eticketing-booking/includes/core/`
3. Edit `functions.php`
4. Comment out GTM code (lines 2509-2542):
   ```php
   /*
   // Temporarily disabled GTM
   add_action('wp_head', 'eticketing_gtm_init', 0);
   function eticketing_gtm_init() {
       // ... GTM code ...
   }
   */
   ```
5. Save file
6. Site returns to normal (without GTM tracking)

### Full Rollback

1. Restore backup files from `backup-before-gtm-*` directory
2. Replace all 7 files with backup versions
3. Clear all caches

---

## Summary

**Total Files:** 7
**Upload Time:** 5-10 minutes
**Testing Time:** 30-60 minutes
**Full Testing:** 24-48 hours for complete verification

**Critical Files:**
- ⭐ `payment-success.php` - Purchase event tracking (revenue)
- ⭐ `payment-callback.php` - Fixes "Not tagged" issue
- ⭐ `functions.php` - GTM initialization

**After Upload:**
1. Clear all caches
2. Test GTM Preview mode
3. Complete test booking
4. Verify purchase event in GA4
5. Check Tag Coverage after 24 hours

---

## File Sizes

Approximate file sizes (for upload time estimation):

| File | Size |
|------|------|
| functions.php | ~100 KB |
| search-trip.php | ~35 KB |
| view-trip.php | ~119 KB (largest) |
| confirm-booking.php | ~70 KB |
| payment-success.php | ~8 KB |
| payment-failed.php | ~4 KB |
| payment-callback.php | ~10 KB |

**Total:** ~346 KB (upload time: 1-2 minutes on average connection)

---

## Contact Points

**If issues occur after upload:**
1. Check WordPress error log: `/error_log`
2. Check PHP errors in browser console (F12)
3. Test in incognito window (eliminates cache issues)
4. Rollback using backup files if critical issue

---

**Ready to Upload!** All files are prepared and ready for deployment to production server.
