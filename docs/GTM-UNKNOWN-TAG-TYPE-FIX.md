# GTM "Unknown Tag Type" Error - Fix Guide

Complete guide to fix "Unknown Tag Type" errors in Google Tag Manager.

## Problem Description

When viewing GTM Preview mode or Tag Summary, all GA4 tags show:
- ❌ **"Unknown Tag Type - Fired X times"**
- ❌ **"Unknown Tag Type - Failed X times"**

Instead of:
- ✅ **"Google Analytics: GA4 Configuration"**
- ✅ **"Google Analytics: GA4 Event"**

**Screenshot Evidence:**
```
Tags fired:
├── Google Tag G-MX6W0JTQFE ✓ (Unknown Tag Type - Fired 3 times)
├── GA4 - Config ❌ (Unknown Tag Type - Fired 3 times)
├── GA4 - Search ❌ (Unknown Tag Type - Failed 1 time)
└── GA4 - View Item List ❌ (Unknown Tag Type - Failed 3 times)

Tags not fired:
├── GA4 - Select Item ❌ (Unknown Tag Type)
├── GA4 - Begin Checkout ❌ (Unknown Tag Type)
├── GA4 - Purchase ❌ (Unknown Tag Type)
└── GA4 - Payment Failed ❌ (Unknown Tag Type)
```

## Root Cause

The tag type was not properly selected during tag creation. This happens when:
- Custom HTML tag was created instead of GA4 tag
- Tag type selector wasn't used correctly
- Browser extension interfered with GTM interface
- Tag was imported incorrectly

**Result:** GTM doesn't recognize the tag type and cannot execute it properly.

---

## Solution: Recreate All Tags with Correct Tag Type

**Total Time:** 20-30 minutes

**What You'll Create:**
- 1 GA4 Configuration tag
- 6 GA4 Event tags

---

## Step 1: Delete Broken Tags

Before creating new tags, remove the broken ones.

### Delete Process

1. Go to GTM: https://tagmanager.google.com/
2. Select container: **GTM-M4XL6LCX**
3. Click **Tags** (left sidebar)
4. Select these tags (check the boxes):
   - [ ] GA4 - Config
   - [ ] GA4 - Search
   - [ ] GA4 - View Item List
   - [ ] GA4 - Select Item
   - [ ] GA4 - Begin Checkout
   - [ ] GA4 - Purchase
   - [ ] GA4 - Payment Failed
5. Click **Delete** button (trash icon at top)
6. Confirm deletion

**⚠️ IMPORTANT: Do NOT delete "Google Tag G-MX6W0JTQFE"** - this tag is working correctly.

**After deletion, you should have:**
- Variables: 10+ (keep all)
- Triggers: 6+ (keep all)
- Tags: 1 (Google Tag G-MX6W0JTQFE only)

---

## Step 2: Create GA4 Configuration Tag

This is the main tag that initializes GA4 tracking.

### Creation Steps

1. Click **Tags** → **New** button
2. Click on **Tag Configuration** box (empty box at top)
3. **Tag Type Selector** appears - search for: `GA4`
4. You should see these options:
   ```
   Google Analytics: GA4 Configuration
   Google Analytics: GA4 Event
   ```
5. Click on: **Google Analytics: GA4 Configuration**
6. Configure tag:

   **Tag Configuration:**
   - **Measurement ID:** `G-MX6W0JTQFE`
   - **Configuration Settings:** (optional, leave empty for now)

7. Click on **Triggering** box (empty box at bottom)
8. **Choose a trigger** dialog appears
9. Select: **All Pages** (built-in trigger)
10. Click anywhere outside dialog to close
11. **Tag Name** (top): Enter `GA4 - Config`
12. Click **Save** (top right)

**✅ Result:** GA4 Config tag created and will fire on all pages

---

## Step 3: Create GA4 Event Tags

Create 6 event tags that send data to GA4.

---

### Tag 1: GA4 - Search

Tracks search form submissions.

**Steps:**

1. Click **New** tag
2. Click **Tag Configuration** box
3. Search for: `GA4`
4. Select: **Google Analytics: GA4 Event** (NOT Configuration)
5. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** Click dropdown, select `GA4 - Config`
   - **Event Name:** `search`
   - **Event Parameters:** Click **Add Row** button twice, add these:

   | Parameter Name | Value |
   |----------------|-------|
   | `search_term` | `{{DLV - Route From}} to {{DLV - Route To}}` |
   | `trip_type` | `{{DLV - Trip Type}}` |

   **How to add parameters:**
   - Click **Add Row**
   - **Parameter Name:** Type `search_term`
   - **Value:** Click the "+" icon → Select variable `DLV - Route From`, then manually add ` to `, then click "+" again and select `DLV - Route To`
   - Repeat for second parameter

6. Click **Triggering** box
7. Select trigger: **CE - Search Initiated**
8. **Tag Name:** `GA4 - Search`
9. Click **Save**

**✅ Done:** Search event will fire when users submit search form

---

### Tag 2: GA4 - View Item List

Tracks trip list page views.

**Steps:**

1. Click **New** tag
2. **Tag Configuration** → Search `GA4` → **Google Analytics: GA4 Event**
3. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `view_item_list`
   - **Event Parameters:** Add 3 rows:

   | Parameter Name | Value |
   |----------------|-------|
   | `item_list_name` | `Bus Trips` |
   | `route_from` | `{{DLV - Route From}}` |
   | `route_to` | `{{DLV - Route To}}` |

   **How to add text value ("Bus Trips"):**
   - **Parameter Name:** `item_list_name`
   - **Value:** Just type `Bus Trips` (no variable, plain text)

4. **Triggering:** `CE - Booking Step`
5. **Tag Name:** `GA4 - View Item List`
6. **Save**

**✅ Done:** View item list event fires on trip list page

---

### Tag 3: GA4 - Select Item

Tracks when users select a specific trip.

**Steps:**

1. **New** tag
2. **Tag Configuration** → `GA4` → **Google Analytics: GA4 Event**
3. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `select_item`
   - **Event Parameters:** Add 1 row:

   | Parameter Name | Value |
   |----------------|-------|
   | `operator` | `{{DLV - Operator}}` |

4. **Triggering:** `CE - Trip Selected`
5. **Tag Name:** `GA4 - Select Item`
6. **Save**

**✅ Done:** Select item event fires when trip is selected

---

### Tag 4: GA4 - Begin Checkout

Tracks when users start the checkout process.

**Steps:**

1. **New** tag
2. **Tag Configuration** → `GA4` → **Google Analytics: GA4 Event**
3. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `begin_checkout`
   - **Event Parameters:** Add 3 rows:

   | Parameter Name | Value |
   |----------------|-------|
   | `value` | `{{DLV - Total Amount}}` |
   | `currency` | `{{DLV - Currency}}` |
   | `booking_no` | `{{DLV - Booking Number}}` |

4. **Triggering:** `CE - Begin Checkout`
5. **Tag Name:** `GA4 - Begin Checkout`
6. **Save**

**✅ Done:** Begin checkout event fires when payment is initiated

---

### Tag 5: GA4 - Purchase ⭐ CRITICAL

Tracks completed purchases (most important for revenue tracking and CAC).

**Steps:**

1. **New** tag
2. **Tag Configuration** → `GA4` → **Google Analytics: GA4 Event**
3. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `purchase`
   - **Event Parameters:** Add 10 rows:

   | Parameter Name | Value |
   |----------------|-------|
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

   **Note:** For `tax`, `shipping`, and `affiliation`:
   - Type the values directly (0, 0, ETiketing)
   - These are constants, not variables

4. **Triggering:** `CE - Purchase`
5. **Tag Name:** `GA4 - Purchase`
6. **Save**

**✅ Done:** Purchase event tracks revenue and transaction data

---

### Tag 6: GA4 - Payment Failed

Tracks failed payment attempts.

**Steps:**

1. **New** tag
2. **Tag Configuration** → `GA4` → **Google Analytics: GA4 Event**
3. Configure:

   **Tag Configuration:**
   - **Configuration Tag:** `GA4 - Config`
   - **Event Name:** `payment_failed`
   - **Event Parameters:** Add 5 rows:

   | Parameter Name | Value |
   |----------------|-------|
   | `value` | `{{DLV - Total Amount}}` |
   | `currency` | `{{DLV - Currency}}` |
   | `booking_no` | `{{DLV - Booking Number}}` |
   | `route_from` | `{{DLV - Route From}}` |
   | `route_to` | `{{DLV - Route To}}` |

4. **Triggering:** `CE - Payment Failed`
5. **Tag Name:** `GA4 - Payment Failed`
6. **Save**

**✅ Done:** Payment failed event tracks abandoned checkouts

---

## Step 4: Verify Tags Created Correctly

### Check Tag List

1. Go to **Tags** in left sidebar
2. You should now see **8 tags total**:

   | Tag Name | Tag Type | Trigger |
   |----------|----------|---------|
   | Google Tag G-MX6W0JTQFE | Google Tag | All Pages |
   | GA4 - Config | Google Analytics: GA4 Configuration | All Pages |
   | GA4 - Search | Google Analytics: GA4 Event | CE - Search Initiated |
   | GA4 - View Item List | Google Analytics: GA4 Event | CE - Booking Step |
   | GA4 - Select Item | Google Analytics: GA4 Event | CE - Trip Selected |
   | GA4 - Begin Checkout | Google Analytics: GA4 Event | CE - Begin Checkout |
   | GA4 - Purchase | Google Analytics: GA4 Event | CE - Purchase |
   | GA4 - Payment Failed | Google Analytics: GA4 Event | CE - Payment Failed |

3. **Verify Tag Type column shows:**
   - ✅ "Google Analytics: GA4 Configuration"
   - ✅ "Google Analytics: GA4 Event"
   - ❌ NOT "Unknown Tag Type"

---

## Step 5: Test in Preview Mode

### Enable Preview Mode

1. Click **Preview** button (top right)
2. **Tag Assistant** tab opens
3. Enter your website URL: `https://tiketbas.my`
4. Click **Connect**
5. New browser tab opens with your site + GTM debug panel

### Test Landing Page

1. On your website homepage/search page
2. In GTM debug panel (bottom), you should see:
   ```
   Summary → Container Loaded

   Tags Fired:
   ├── Google Tag G-MX6W0JTQFE ✓
   │   └── Google Tag - Tag fired successfully
   └── GA4 - Config ✓
       └── Google Analytics: GA4 Configuration - Tag fired successfully
   ```

3. **Verify:**
   - ✅ No "Unknown Tag Type"
   - ✅ Shows "Google Analytics: GA4 Configuration"
   - ✅ Status: "Tag fired successfully"

### Test Search Submission

1. Fill out search form on your site
2. Submit search
3. In GTM debug panel, click on **search_initiated** event
4. Check **Tags Fired** tab:
   ```
   GA4 - Search ✓
   └── Google Analytics: GA4 Event - Tag fired successfully
   ```

### Test Complete Booking Flow

Navigate through booking flow and verify each event fires correctly:

| Page | Event | Tag Should Fire |
|------|-------|-----------------|
| Landing | Page view | GA4 - Config |
| Search submit | search_initiated | GA4 - Search |
| Trip list | booking_step | GA4 - View Item List |
| Trip selected | trip_selected | GA4 - Select Item |
| Checkout | begin_checkout | GA4 - Begin Checkout |
| Payment success | purchase | GA4 - Purchase ⭐ |
| Payment failed | payment_failed | GA4 - Payment Failed |

**For each event, verify:**
- ✅ Tag type shows "Google Analytics: GA4 Event"
- ✅ Status: "Tag fired successfully"
- ✅ Variables populated correctly (check Variables tab)

---

## Step 6: Verify in GA4 Real-Time

While testing in Preview mode, check GA4 receives the data:

1. Open new tab: https://analytics.google.com/
2. Go to **Reports** → **Realtime**
3. You should see:
   - **Event count by Event name:**
     - `page_view`
     - `search`
     - `view_item_list`
     - `begin_checkout`
     - `purchase` (after completing test booking)

4. Click on **purchase** event
5. Verify parameters:
   - `transaction_id` = booking number
   - `value` = booking amount
   - `currency` = MYR

**✅ If events appear in GA4 Real-Time, tags are working correctly!**

---

## Step 7: Publish Container

Once all tests pass:

1. Exit Preview mode
2. Click **Submit** button (top right)
3. **Submission Configuration:**
   - **Version Name:** `Fixed Unknown Tag Type - Recreated GA4 Tags`
   - **Version Description:**
     ```
     Recreated all GA4 tags with correct tag types:
     - 1 GA4 Configuration tag (G-MX6W0JTQFE)
     - 6 GA4 Event tags (search, view_item_list, select_item, begin_checkout, purchase, payment_failed)

     Fixed "Unknown Tag Type" errors.
     All tags now show proper Google Analytics: GA4 types.
     Tested in Preview mode - all events fire correctly.

     Date: 2025-11-12
     ```
4. Click **Publish**

**✅ Container now live with working GA4 tags!**

---

## Verification Checklist

Use this checklist to ensure everything is working:

### In GTM Console
- [ ] All tags show proper tag type (no "Unknown Tag Type")
- [ ] GA4 - Config uses "Google Analytics: GA4 Configuration"
- [ ] Event tags use "Google Analytics: GA4 Event"
- [ ] All event tags reference "GA4 - Config" in Configuration Tag field
- [ ] All tags have appropriate triggers assigned

### In GTM Preview Mode
- [ ] GA4 - Config fires on all pages
- [ ] GA4 - Search fires on search submission
- [ ] GA4 - View Item List fires on trip list page
- [ ] GA4 - Begin Checkout fires on checkout initiation
- [ ] GA4 - Purchase fires on payment success ⭐
- [ ] All tags show "Tag fired successfully"
- [ ] Variables populate with correct data

### In GA4 Real-Time
- [ ] Events appear in Real-Time report
- [ ] Purchase events show correct revenue
- [ ] Transaction IDs match booking numbers
- [ ] Event parameters populated correctly

### After 24 Hours (GA4 Reports)
- [ ] Events appear in Reports → Engagement → Events
- [ ] Purchase events appear in Monetization → E-commerce purchases
- [ ] Revenue data matches actual bookings
- [ ] Conversion tracking working (purchase marked as conversion)

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Using Custom HTML Tag
**Wrong:**
- Tag Configuration → Custom HTML
- Paste GA4 code as HTML

**Correct:**
- Tag Configuration → Google Analytics: GA4 Event
- Use GTM's native GA4 tag type

### ❌ Mistake 2: Not Selecting Tag Type
**Wrong:**
- Leave Tag Configuration empty
- Just add trigger

**Correct:**
- Click Tag Configuration box
- Select tag type from gallery
- Then configure settings

### ❌ Mistake 3: Using Wrong Tag Type
**Wrong:**
- Use "Google Analytics: GA4 Configuration" for event tags
- Use "Google Analytics: GA4 Event" for config tag

**Correct:**
- **Config tag:** Use "GA4 Configuration"
- **Event tags:** Use "GA4 Event"

### ❌ Mistake 4: Not Referencing Config Tag
**Wrong:**
- Event tag → Configuration Tag field = empty

**Correct:**
- Event tag → Configuration Tag = "GA4 - Config"

### ❌ Mistake 5: Wrong Measurement ID Format
**Wrong:**
```
GTM-M4XL6LCX        ← This is GTM Container ID
G-MX6W0JTQFE123     ← Extra characters
"G-MX6W0JTQFE"      ← Has quotes
```

**Correct:**
```
G-MX6W0JTQFE        ← Exactly as shown in GA4
```

---

## Troubleshooting

### Issue: Tags Still Show "Unknown Tag Type"

**Cause:** Tags were edited, not recreated

**Fix:**
1. Delete the problematic tag completely
2. Create NEW tag (don't edit broken one)
3. Select proper tag type from gallery
4. Save and test

### Issue: Event Tags Not Firing

**Check 1: Configuration Tag Reference**
- Edit event tag
- Verify **Configuration Tag** field = "GA4 - Config"

**Check 2: Trigger Assignment**
- Verify trigger is selected
- Check trigger conditions are met

**Check 3: Variables Exist**
- Go to Variables
- Verify all DLV variables exist (10 total)

### Issue: Events Not in GA4 Real-Time

**Check 1: Measurement ID**
- Verify G-MX6W0JTQFE in GA4 Config tag
- Check this matches your GA4 property

**Check 2: Data Stream**
- GA4 → Admin → Data Streams
- Verify tiketbas.my stream exists
- Verify Enhanced Measurement is ON

**Check 3: Browser/Network**
- Check browser console for errors (F12)
- Look for blocked requests
- Disable ad blockers
- Try incognito mode

### Issue: Purchase Event Not Showing Revenue

**Check 1: Value Parameter**
- Purchase tag → Event Parameters
- Verify `value` parameter = `{{DLV - Total Amount}}`
- Variable must return numeric value

**Check 2: Currency Parameter**
- Verify `currency` parameter = `{{DLV - Currency}}` or `MYR`

**Check 3: Mark as Conversion**
- GA4 → Admin → Events
- Find `purchase` event
- Toggle **Mark as conversion** to ON

---

## Summary

### What Was Fixed

**Before:**
- ❌ 7 tags showing "Unknown Tag Type"
- ❌ Tags not executing properly
- ❌ Events not tracked in GA4
- ❌ No revenue data

**After:**
- ✅ 7 properly configured GA4 tags
- ✅ Correct tag types (GA4 Configuration & GA4 Event)
- ✅ All events firing successfully
- ✅ Revenue tracking working
- ✅ Data flowing to GA4

### Tags Created

| # | Tag Name | Tag Type | Event Name | Purpose |
|---|----------|----------|------------|---------|
| 1 | GA4 - Config | GA4 Configuration | - | Initialize GA4 tracking |
| 2 | GA4 - Search | GA4 Event | search | Track search submissions |
| 3 | GA4 - View Item List | GA4 Event | view_item_list | Track trip list views |
| 4 | GA4 - Select Item | GA4 Event | select_item | Track trip selections |
| 5 | GA4 - Begin Checkout | GA4 Event | begin_checkout | Track checkout starts |
| 6 | GA4 - Purchase | GA4 Event | purchase | Track completed purchases ⭐ |
| 7 | GA4 - Payment Failed | GA4 Event | payment_failed | Track failed payments |

### Next Steps

1. ✅ Tags recreated with correct types
2. ✅ Tested in Preview mode
3. ✅ Verified in GA4 Real-Time
4. ✅ Published to production
5. ⏳ Monitor for 24-48 hours
6. ⏳ Verify purchase events track revenue
7. ⏳ Mark purchase as conversion in GA4
8. ⏳ Begin CAC tracking and analysis

---

**Total Time to Fix:** 20-30 minutes
**Difficulty:** Medium
**Impact:** Critical (enables all GA4 tracking and revenue measurement)

---

**Fix Complete!** All tags now properly configured with correct tag types. GA4 tracking is fully operational.
