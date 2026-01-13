# Google Tag Manager Console Setup Guide

Complete step-by-step guide to configure GTM console after deploying tracking code to your website.

## Prerequisites

✅ GTM tracking code deployed to server (6 files uploaded)
✅ GTM Container ID: **GTM-M4XL6LCX**
✅ Google Analytics 4 (GA4) property created
✅ Website accessible at production URL

---

## Table of Contents

1. [Access GTM Console](#1-access-gtm-console)
2. [Enable Preview Mode](#2-enable-preview-mode)
3. [Create Data Layer Variables](#3-create-data-layer-variables)
4. [Create GA4 Configuration Tag](#4-create-ga4-configuration-tag)
5. [Create Custom Event Triggers](#5-create-custom-event-triggers)
6. [Create Event Tags](#6-create-event-tags)
7. [Test Implementation](#7-test-implementation)
8. [Publish Container](#8-publish-container)
9. [Verify in GA4](#9-verify-in-ga4)

---

## 1. Access GTM Console

### Step 1.1: Login to GTM
1. Go to: https://tagmanager.google.com/
2. Sign in with your Google account
3. Select your container: **GTM-M4XL6LCX**

### Step 1.2: Verify Container
- **Container ID:** GTM-M4XL6LCX
- **Container Name:** ETiketing (or your container name)
- **Type:** Web

---

## 2. Enable Preview Mode

### Step 2.1: Start Preview Mode
1. In GTM console, click **Preview** button (top right)
2. Enter your website URL: `https://eticketing.my` (or your domain)
3. Click **Connect**
4. A new tab opens with your website in debug mode

### Step 2.2: Verify Data Layer
1. In the GTM debug panel (bottom of screen), click on "Container Loaded" event
2. Go to **Data Layer** tab
3. Verify you see:
   ```javascript
   {
     "gtm.start": [timestamp],
     "event": "gtm.js"
   }
   ```

**If you see this, GTM is installed correctly!** ✓

---

## 3. Create Data Layer Variables

These variables extract data from the `dataLayer` for use in tags.

### Step 3.1: Transaction Variables

#### 3.1.1 Booking Number
1. Click **Variables** in left sidebar
2. Under "User-Defined Variables", click **New**
3. Click "Variable Configuration"
4. Select **Data Layer Variable**
5. Configure:
   - **Variable Name:** `DLV - Booking Number`
   - **Data Layer Variable Name:** `transaction_details.booking_no`
   - **Data Layer Version:** Version 2
6. Click **Save**

#### 3.1.2 Total Amount
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Total Amount`
   - **Data Layer Variable Name:** `transaction_details.total_amount`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.1.3 Customer Email
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Customer Email`
   - **Data Layer Variable Name:** `transaction_details.customer_email`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.1.4 Route From
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Route From`
   - **Data Layer Variable Name:** `transaction_details.route_from`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.1.5 Route To
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Route To`
   - **Data Layer Variable Name:** `transaction_details.route_to`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.1.6 Operator
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Operator`
   - **Data Layer Variable Name:** `transaction_details.operator`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.1.7 Currency
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Currency`
   - **Data Layer Variable Name:** `transaction_details.currency`
   - **Data Layer Version:** Version 2
   - **Default Value:** `MYR`
4. Click **Save**

### Step 3.2: Booking Flow Variables

#### 3.2.1 Step Number
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Step`
   - **Data Layer Variable Name:** `step`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.2.2 Step Name
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Step Name`
   - **Data Layer Variable Name:** `step_name`
   - **Data Layer Version:** Version 2
4. Click **Save**

#### 3.2.3 Trip Type
1. Click **New** variable
2. Select **Data Layer Variable**
3. Configure:
   - **Variable Name:** `DLV - Trip Type`
   - **Data Layer Variable Name:** `trip_type`
   - **Data Layer Version:** Version 2
4. Click **Save**

**✓ Total Variables Created: 10**

---

## 4. Create GA4 Configuration Tag

This is the main tag that initializes GA4 tracking on all pages.

### Step 4.1: Get GA4 Measurement ID
1. Go to Google Analytics 4: https://analytics.google.com/
2. Click **Admin** (bottom left)
3. Under **Property** column, click **Data Streams**
4. Click your web data stream
5. Copy the **Measurement ID** (format: G-XXXXXXXXXX)

### Step 4.2: Create GA4 Config Tag
1. In GTM, click **Tags** in left sidebar
2. Click **New**
3. Click "Tag Configuration"
4. Select **Google Analytics: GA4 Configuration**
5. Configure:
   - **Tag Name:** `GA4 - Config`
   - **Measurement ID:** Paste your G-XXXXXXXXXX
   - **Configuration Settings:**
     - Click **Fields to Set**
     - Add field:
       - **Field Name:** `currency`
       - **Value:** `{{DLV - Currency}}`
6. Triggering:
   - Click "Triggering"
   - Select **All Pages**
7. Click **Save**

---

## 5. Create Custom Event Triggers

Triggers fire tags when specific events occur.

### Step 5.1: Search Initiated Trigger
1. Click **Triggers** in left sidebar
2. Click **New**
3. Configure:
   - **Trigger Name:** `CE - Search Initiated`
   - **Trigger Type:** Custom Event
   - **Event name:** `search_initiated`
   - **This trigger fires on:** All Custom Events
4. Click **Save**

### Step 5.2: Trip Selected Trigger
1. Click **New** trigger
2. Configure:
   - **Trigger Name:** `CE - Trip Selected`
   - **Trigger Type:** Custom Event
   - **Event name:** `trip_selected`
   - **This trigger fires on:** All Custom Events
3. Click **Save**

### Step 5.3: Begin Checkout Trigger
1. Click **New** trigger
2. Configure:
   - **Trigger Name:** `CE - Begin Checkout`
   - **Trigger Type:** Custom Event
   - **Event name:** `begin_checkout`
   - **This trigger fires on:** All Custom Events
3. Click **Save**

### Step 5.4: Purchase Trigger
1. Click **New** trigger
2. Configure:
   - **Trigger Name:** `CE - Purchase`
   - **Trigger Type:** Custom Event
   - **Event name:** `purchase`
   - **This trigger fires on:** All Custom Events
3. Click **Save**

### Step 5.5: Payment Failed Trigger
1. Click **New** trigger
2. Configure:
   - **Trigger Name:** `CE - Payment Failed`
   - **Trigger Type:** Custom Event
   - **Event name:** `payment_failed`
   - **This trigger fires on:** All Custom Events
3. Click **Save**

### Step 5.6: Booking Step Trigger
1. Click **New** trigger
2. Configure:
   - **Trigger Name:** `CE - Booking Step`
   - **Trigger Type:** Custom Event
   - **Event name:** `booking_step`
   - **This trigger fires on:** All Custom Events
3. Click **Save**

**✓ Total Triggers Created: 6**

---

## 6. Create Event Tags

These tags send events to GA4 when triggers fire.

### Step 6.1: Search Event Tag
1. Click **Tags** → **New**
2. Click "Tag Configuration"
3. Select **Google Analytics: GA4 Event**
4. Configure:
   - **Tag Name:** `GA4 - Search`
   - **Configuration Tag:** Select `GA4 - Config`
   - **Event Name:** `search`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `search_term` | `{{DLV - Route From}} to {{DLV - Route To}}` |
     | `trip_type` | `{{DLV - Trip Type}}` |
5. Triggering: Select `CE - Search Initiated`
6. Click **Save**

### Step 6.2: View Item List Event Tag
1. Click **New** tag
2. Select **Google Analytics: GA4 Event**
3. Configure:
   - **Tag Name:** `GA4 - View Item List`
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `view_item_list`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `item_list_name` | `Bus Trips` |
     | `route_from` | `{{DLV - Route From}}` |
     | `route_to` | `{{DLV - Route To}}` |
4. Triggering: Select `CE - Booking Step`
5. Click **Save**

### Step 6.3: Select Item Event Tag
1. Click **New** tag
2. Select **Google Analytics: GA4 Event**
3. Configure:
   - **Tag Name:** `GA4 - Select Item`
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `select_item`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `operator` | `{{DLV - Operator}}` |
4. Triggering: Select `CE - Trip Selected`
5. Click **Save**

### Step 6.4: Begin Checkout Event Tag
1. Click **New** tag
2. Select **Google Analytics: GA4 Event**
3. Configure:
   - **Tag Name:** `GA4 - Begin Checkout`
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `begin_checkout`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `value` | `{{DLV - Total Amount}}` |
     | `currency` | `{{DLV - Currency}}` |
     | `booking_no` | `{{DLV - Booking Number}}` |
4. Triggering: Select `CE - Begin Checkout`
5. Click **Save**

### Step 6.5: Purchase Event Tag (MOST IMPORTANT)
1. Click **New** tag
2. Select **Google Analytics: GA4 Event**
3. Configure:
   - **Tag Name:** `GA4 - Purchase`
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `purchase`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `transaction_id` | `{{DLV - Booking Number}}` |
     | `value` | `{{DLV - Total Amount}}` |
     | `currency` | `{{DLV - Currency}}` |
     | `tax` | `0` |
     | `shipping` | `0` |
     | `affiliation` | `ETiketing` |
     | `route_from` | `{{DLV - Route From}}` |
     | `route_to` | `{{DLV - Route To}}` |
     | `operator` | `{{DLV - Operator}}` |
     | `customer_email` | `{{DLV - Customer Email}}` |
4. Triggering: Select `CE - Purchase`
5. Click **Save**

### Step 6.6: Payment Failed Event Tag
1. Click **New** tag
2. Select **Google Analytics: GA4 Event**
3. Configure:
   - **Tag Name:** `GA4 - Payment Failed`
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `payment_failed`
   - **Event Parameters:**
     | Parameter Name | Value |
     |---|---|
     | `value` | `{{DLV - Total Amount}}` |
     | `currency` | `{{DLV - Currency}}` |
     | `booking_no` | `{{DLV - Booking Number}}` |
     | `route_from` | `{{DLV - Route From}}` |
     | `route_to` | `{{DLV - Route To}}` |
4. Triggering: Select `CE - Payment Failed`
5. Click **Save**

**✓ Total Event Tags Created: 6**
**✓ Total Tags (including Config): 7**

---

## 7. Test Implementation

### Step 7.1: Enable Preview Mode
1. Click **Preview** button (top right)
2. Enter your website URL
3. Click **Connect**

### Step 7.2: Test Stage 1 - Search
1. Navigate to search page
2. In GTM debug panel, verify these events fire:
   - `Container Loaded`
   - `booking_step` (step: 1)
3. Fill out search form and submit
4. Verify `search_initiated` event fires
5. Check **Variables** tab, verify data populated:
   - Route From
   - Route To
   - Trip Type

### Step 7.3: Test Stage 2 - Trip List
1. On trip list page, verify:
   - `booking_step` (step: 2) fires
   - Variables show route information
2. Click on a trip
3. Verify `trip_selected` fires (if implemented)

### Step 7.4: Test Stage 3 - Booking Form
1. On booking form page, verify:
   - `booking_step` (step: 3) fires
   - Total Amount variable populated
   - Operator variable populated
2. Submit booking form
3. Verify `begin_checkout` fires

### Step 7.5: Test Stage 4 - Purchase (CRITICAL)
1. Complete a test booking (use test payment if available)
2. On success page, verify:
   - `purchase` event fires
   - Transaction ID matches booking number
   - Total Amount matches payment
   - All variables populated correctly
3. **Check GA4 Tag fires:**
   - In debug panel, click `purchase` event
   - Go to **Tags Fired** tab
   - Verify `GA4 - Purchase` tag shows "Tag fired successfully"

### Step 7.6: Test Stage 5 - Payment Failed
1. Simulate a failed payment (cancel payment or use test card that fails)
2. On failed page, verify:
   - `payment_failed` event fires
   - Booking number captured

### Step 7.7: Review Tag Summary
In GTM debug panel:
1. Click **Summary** tab
2. Review all events fired during flow
3. Ensure no errors in **Errors** tab

**✓ If all events fire correctly and tags show "Tag fired successfully", testing is complete!**

---

## 8. Publish Container

### Step 8.1: Create Version
1. Exit Preview mode
2. Click **Submit** button (top right)
3. Configure version:
   - **Version Name:** `Initial GTM Setup - E-commerce Tracking`
   - **Version Description:**
     ```
     Deployed GTM tracking for ETiketing booking flow:
     - GA4 configuration tag
     - Search tracking
     - Trip selection tracking
     - Checkout tracking
     - Purchase event (e-commerce)
     - Payment failure tracking

     Container ID: GTM-M4XL6LCX
     Date: 2025-11-11
     ```
4. Click **Publish**

### Step 8.2: Verify Publication
1. You should see: "Your changes are now live"
2. Version number displayed (e.g., Version 1)
3. Container is now LIVE on production website

---

## 9. Verify in GA4

### Step 9.1: Check Real-Time Reports
1. Go to GA4: https://analytics.google.com/
2. Click **Reports** → **Realtime**
3. Open your website in another tab
4. In GA4 Realtime report, verify:
   - User count increases
   - Page views appear
   - Events appear in "Event count by Event name"

### Step 9.2: Test Purchase Event (MOST IMPORTANT)
1. Complete a test booking on your website
2. In GA4 Realtime:
   - Look for `purchase` event in event list
   - Click on it to see details
   - Verify:
     - `transaction_id` matches booking number
     - `value` matches total amount
     - `currency` = MYR

### Step 9.3: Check Conversions
1. In GA4, go to **Admin** → **Events**
2. Find `purchase` event
3. Toggle **Mark as conversion** to ON
4. Wait 24 hours for data processing

### Step 9.4: Create Custom Report (Optional)
1. Go to **Explore** → **Blank**
2. Add dimensions:
   - `Event name`
   - `route_from` (custom parameter)
   - `route_to` (custom parameter)
3. Add metrics:
   - `Event count`
   - `Total revenue`
4. Save report as "Booking Flow Analysis"

---

## Summary Checklist

### Variables (10)
- [ ] DLV - Booking Number
- [ ] DLV - Total Amount
- [ ] DLV - Customer Email
- [ ] DLV - Route From
- [ ] DLV - Route To
- [ ] DLV - Operator
- [ ] DLV - Currency
- [ ] DLV - Step
- [ ] DLV - Step Name
- [ ] DLV - Trip Type

### Triggers (6)
- [ ] CE - Search Initiated
- [ ] CE - Trip Selected
- [ ] CE - Begin Checkout
- [ ] CE - Purchase
- [ ] CE - Payment Failed
- [ ] CE - Booking Step

### Tags (7)
- [ ] GA4 - Config
- [ ] GA4 - Search
- [ ] GA4 - View Item List
- [ ] GA4 - Select Item
- [ ] GA4 - Begin Checkout
- [ ] GA4 - Purchase ⭐ CRITICAL
- [ ] GA4 - Payment Failed

### Testing
- [ ] Preview mode works
- [ ] All events fire correctly
- [ ] Variables populated with correct data
- [ ] GA4 receives events in Real-Time
- [ ] Purchase event tracked with revenue

### Publish
- [ ] Container published
- [ ] Version documented
- [ ] Live on production

---

## Troubleshooting

### Problem: GTM Debug Panel Not Appearing
**Solution:**
1. Ensure you're using Chrome or Firefox
2. Disable ad blockers
3. Clear browser cache
4. Try incognito/private window

### Problem: Events Not Firing
**Solution:**
1. Check browser console for JavaScript errors (F12)
2. Verify `dataLayer` exists: Type `dataLayer` in console
3. Check GTM Preview shows "Container Loaded"
4. Review code deployment - ensure all 6 files uploaded

### Problem: Variables Show "undefined"
**Solution:**
1. Check event actually fires (in GTM debug panel)
2. Verify data layer variable name matches exactly
3. Case-sensitive: `transaction_details.booking_no` not `booking_No`
4. Check PHP code extracts data correctly

### Problem: GA4 Not Receiving Data
**Solution:**
1. Verify GA4 Measurement ID is correct (G-XXXXXXXXXX)
2. Check GA4 Config tag fires on All Pages
3. Wait 1-2 minutes for real-time data to appear
4. Ensure GA4 property is not filtered (check Data Settings)

### Problem: Purchase Event Not Showing Revenue
**Solution:**
1. Verify `value` parameter contains numeric value (not string)
2. Check `currency` parameter = "MYR"
3. Verify `transaction_id` is unique for each purchase
4. Mark `purchase` event as conversion in GA4

---

## Next Steps

1. **Wait 24-48 hours** for GA4 to collect initial data
2. **Set up Google Ads conversion tracking** (if using Google Ads)
3. **Create GA4 Exploration reports** for booking funnel analysis
4. **Set up alerts** for purchase event drops
5. **Calculate CAC** using purchase value and ad spend data

---

## Support Resources

- **GTM Help:** https://support.google.com/tagmanager
- **GA4 Help:** https://support.google.com/analytics/answer/9304153
- **GTM Community:** https://www.reddit.com/r/GoogleTagManager/
- **GA4 Community:** https://www.reddit.com/r/GoogleAnalytics/

---

**Setup Complete! 🎉**

Your GTM container is now configured to track the complete booking flow and send e-commerce data to Google Analytics 4 for Customer Acquisition Cost (CAC) analysis.
