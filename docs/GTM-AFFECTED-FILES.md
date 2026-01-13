# GTM Implementation - Affected Files

This document lists all files modified for Google Tag Manager implementation in the ETiketing booking system.

## Summary

**Total Files Modified:** 6
**GTM Container ID:** GTM-M4XL6LCX ✓ (configured)
**Implementation Date:** 2025-11-11
**Approach:** Plugin modification (wp-content/plugins/eticketing-booking/)

---

## Files to Copy to Server

Copy these files from your local machine to the server using FTP/SFTP. All paths are relative to WordPress root directory.

### 1. Core Functions File (GTM Initialization)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/core/functions.php
```

**What Changed:**
- Added GTM initialization code at line 2509
- Added `eticketing_gtm_init()` function to inject GTM script in `<head>`
- Added `eticketing_gtm_noscript()` function to inject GTM noscript in `<body>`
- Hooks: `wp_head` (priority 0) and `wp_body_open` (priority 1)

**Lines Modified:** Added after line 2508 (at end of file)

---

### 2. Search Trip Page (Stage 1 - Landing Page)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php
```

**What Changed:**
- Added GTM tracking script before closing `</div>` tag
- Tracks page view event: `booking_step` (step 1)
- Tracks form submission event: `search_initiated`
- Captures search parameters: from, to, dates, trip type

**Lines Modified:** Added before final `</div>` tag (end of file)

---

### 3. Trip List Page (Stage 2 - Seat View)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php
```

**What Changed:**
- Added GTM tracking script after line 1121
- Tracks trip list view: `booking_step` (step 2)
- Added `trackTripSelection()` JavaScript function
- Captures available trips count, route details, departure date

**Lines Modified:** After line 1121, before main JavaScript section

---

### 4. Booking Form Page (Stage 3 - Seat Selection)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php
```

**What Changed:**
- Added PHP data extraction after `<body>` tag (line 12)
- Tracks seat selection: `booking_step` (step 3)
- Tracks payment initiation: `begin_checkout`
- Includes Enhanced E-commerce checkout data
- Captures seat numbers, total amount, operator, route details

**Lines Modified:** After line 12 (after `<body>` tag)

---

### 5. Payment Success Page (Stage 4 - Purchase Confirmation)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php
```

**What Changed:**
- Added PHP data extraction after line 69
- Tracks successful purchase: `purchase` event (step 5)
- Includes Enhanced E-commerce purchase data
- Captures transaction ID, revenue, booking details
- Used for CAC (Customer Acquisition Cost) calculation

**Lines Modified:** After line 69 (before HTML output)

---

### 6. Payment Failed Page (Stage 5 - Payment Failure)

**File Path:**
```
wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php
```

**What Changed:**
- Added PHP data extraction at line 1 (before opening `<div>`)
- Tracks failed payment: `payment_failed` event (step 5)
- Captures failure reason from `$_GET['error']`
- Includes checkout data for abandoned cart analysis

**Lines Modified:** Before opening `<div>` tag (beginning of file)

---

## Deployment Steps

### 1. GTM Container ID ✓

Container ID **GTM-M4XL6LCX** has been configured in:
- `functions.php` (2 occurrences) ✓

### 2. FTP/SFTP Upload

Upload all 6 files to the server maintaining the exact directory structure:

```bash
# Using SFTP (recommended)
sftp ftp.eticketing.com.my
cd /wp-content/plugins/eticketing-booking/includes/

# Upload core functions file
put core/functions.php core/functions.php

# Upload view files
put public/views/search-trip.php public/views/search-trip.php
put public/views/view-trip.php public/views/view-trip.php
put public/views/confirm-booking.php public/views/confirm-booking.php
put public/views/payment-success.php public/views/payment-success.php
put public/views/payment-failed.php public/views/payment-failed.php
```

### 3. Clear Caches

After uploading files:
1. Clear WordPress object cache (if using Redis/Memcached)
2. Clear server-side cache (OPcache, Varnish, etc.)
3. Test in incognito/private browser window

### 4. Verify Installation

1. Open browser Developer Tools (F12)
2. Go to Console tab
3. Type: `dataLayer` and press Enter
4. You should see an array with GTM initialization data

---

## Testing Checklist

### Stage 1: Landing Page (search-trip.php)
- [ ] Navigate to search page
- [ ] Check `dataLayer` for `booking_step` event (step 1)
- [ ] Submit search form
- [ ] Check for `search_initiated` event with route data

### Stage 2: Trip List (view-trip.php)
- [ ] View trip list page
- [ ] Check for `booking_step` event (step 2)
- [ ] Click on a trip
- [ ] Check for `trip_selected` event (if implemented on trip links)

### Stage 3: Booking Form (confirm-booking.php)
- [ ] Select seats and view booking form
- [ ] Check for `booking_step` event (step 3)
- [ ] Verify e-commerce checkout data in dataLayer
- [ ] Submit form
- [ ] Check for `begin_checkout` event

### Stage 4: Payment Success (payment-success.php)
- [ ] Complete a test booking
- [ ] On success page, check for `purchase` event
- [ ] Verify transaction data (ID, revenue, products)
- [ ] Check GTM Preview mode shows purchase event

### Stage 5: Payment Failed (payment-failed.php)
- [ ] Simulate a failed payment (if possible)
- [ ] Check for `payment_failed` event
- [ ] Verify failure reason is captured

---

## GTM Container Configuration

After deploying code, configure GTM:

### Variables to Create
1. **Transaction ID** - Data Layer Variable: `transaction_details.booking_no`
2. **Revenue** - Data Layer Variable: `transaction_details.total_amount`
3. **Route From** - Data Layer Variable: `transaction_details.route_from`
4. **Route To** - Data Layer Variable: `transaction_details.route_to`

### Tags to Create
1. **GA4 Configuration Tag** - Fires on All Pages
2. **GA4 Purchase Event** - Fires on custom event `purchase`
3. **GA4 Begin Checkout Event** - Fires on custom event `begin_checkout`
4. **GA4 Search Event** - Fires on custom event `search_initiated`

### Triggers to Create
1. **Purchase Trigger** - Custom Event: `purchase`
2. **Checkout Trigger** - Custom Event: `begin_checkout`
3. **Search Trigger** - Custom Event: `search_initiated`
4. **Payment Failed Trigger** - Custom Event: `payment_failed`

---

## Important Notes

⚠️ **Before Going Live:**
1. ~~Replace `GTM-XXXXXXX` with actual container ID~~ ✓ Done (GTM-M4XL6LCX)
2. Test all booking flow stages
3. Verify GTM Preview mode shows all events
4. Check GA4 Real-Time reports for data

⚠️ **Backup:**
- Create backup of all 6 files before upload
- Keep local copies of original files

⚠️ **Server Configuration:**
- Ensure PHP 8.1+ is installed
- Verify WordPress debug log for PHP errors after deployment
- Check error_log file in root directory

---

## Support

If you encounter issues:
1. Check error_log: `/error_log` (WordPress root)
2. Enable WP_DEBUG in wp-config.php
3. Use browser console to check for JavaScript errors
4. Use GTM Preview mode to debug tracking

---

## Booking Flow Summary

```
Stage 1: Landing Page → search-trip.php
         Event: booking_step, search_initiated

Stage 2: Trip List → view-trip.php
         Event: booking_step, trip_selected

Stage 3: Booking Form → confirm-booking.php
         Event: booking_step, begin_checkout

Stage 4: Payment Success → payment-success.php
         Event: purchase (E-commerce)

Stage 5: Payment Failed → payment-failed.php
         Event: payment_failed
```

---

**Implementation Complete:** All 6 files configured with GTM-M4XL6LCX and ready for server deployment.
**Next Step:** Upload to production server and test in GTM Preview mode.
