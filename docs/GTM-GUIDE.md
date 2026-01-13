# Google Tag Manager (GTM) Implementation Guide
## ETiketing Booking Flow Tracking

This guide provides step-by-step instructions for implementing Google Tag Manager tracking throughout the ETiketing booking flow, from landing page to payment completion.

---

## Table of Contents

1. [Overview](#overview)
2. [GTM Account Setup](#gtm-account-setup)
3. [Container Installation](#container-installation)
4. [Data Layer Implementation](#data-layer-implementation)
5. [Funnel Tracking Points](#funnel-tracking-points)
6. [Enhanced E-commerce Tracking](#enhanced-e-commerce-tracking)
7. [Tag Configuration](#tag-configuration)
8. [Testing & Debugging](#testing--debugging)
9. [WordPress Multisite Considerations](#wordpress-multisite-considerations)

---

## Overview

### Booking Flow Stages

The ETiketing booking flow consists of these key stages:

1. **Landing Page** - Search form (`[eticket]` shortcode)
2. **Trip List** - Available trips display (`/seatview`)
3. **Seat Selection** - Seat map and booking form (`/seatbooking`)
4. **Payment Processing** - Gateway callback (`/paymentCallback`)
5. **Completion** - Success (`/payment-success`) or Failed (`/payment-failed`)
6. **Boarding Pass** - Ticket generation (`/view-boarding-pass`)

### Key Metrics to Track

- **Funnel Conversion Rate**: Landing → Search → Trip Selection → Booking → Payment
- **Drop-off Points**: Where users abandon the booking process
- **Revenue**: Total booking value, average order value
- **Popular Routes**: Most searched and booked routes
- **Payment Success Rate**: Successful vs failed payments

---

## GTM Account Setup

### Step 1: Create GTM Account

1. Go to [Google Tag Manager](https://tagmanager.google.com/)
2. Click **Create Account**
3. Enter account details:
   - **Account Name**: ETiketing (or your company name)
   - **Country**: Malaysia
   - **Container Name**: tiketbas.my
   - **Target Platform**: Web
4. Accept Terms of Service
5. Click **Create**

### Step 2: Get Container Code

After creating the container, GTM will provide two code snippets:

```html
<!-- Google Tag Manager (Head) -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
<!-- End Google Tag Manager -->

<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
```

**Note:** Replace `GTM-XXXXXXX` with your actual container ID.

---

## Container Installation

### Method 1: Theme Functions (Recommended for Multisite)

Add GTM code to your Makoa theme's `functions.php`:

**File:** `wp-content/themes/makoa/functions.php`

```php
<?php
/**
 * Google Tag Manager - Head Code
 */
add_action('wp_head', 'eticketing_gtm_head', 1);
function eticketing_gtm_head() {
    ?>
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
    <!-- End Google Tag Manager -->
    <?php
}

/**
 * Google Tag Manager - Body Code
 */
add_action('wp_body_open', 'eticketing_gtm_body', 1);
function eticketing_gtm_body() {
    ?>
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->
    <?php
}
```

### Method 2: Plugin Integration (Better Control)

Add GTM code to the ETiketing plugin for better control:

**File:** `wp-content/plugins/eticketing-booking/includes/core/functions.php`

Add these functions:

```php
/**
 * Initialize GTM Data Layer
 */
add_action('wp_head', 'eticketing_gtm_init', 0);
function eticketing_gtm_init() {
    ?>
    <script>
    window.dataLayer = window.dataLayer || [];
    </script>
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-XXXXXXX');</script>
    <!-- End Google Tag Manager -->
    <?php
}

add_action('wp_body_open', 'eticketing_gtm_noscript', 1);
function eticketing_gtm_noscript() {
    ?>
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->
    <?php
}
```

---

## Data Layer Implementation

The data layer passes booking information to GTM. Implement these at each stage of the booking flow.

### Stage 1: Landing Page - Search Form

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php`

Add before the closing `</div>` tag:

```php
<script>
// Track search form view
window.dataLayer = window.dataLayer || [];
dataLayer.push({
    'event': 'booking_step',
    'step': 1,
    'step_name': 'search_form',
    'page_type': 'landing'
});
</script>
```

Add search submission tracking to the form submit handler:

```javascript
<script>
// Add to existing form submission logic
document.querySelector('form').addEventListener('submit', function(e) {
    var from = document.querySelector('[name="from"]').value;
    var to = document.querySelector('[name="to"]').value;
    var departDate = document.querySelector('[name="depart_date"]').value;
    var returnDate = document.querySelector('[name="return_date"]').value || '';

    dataLayer.push({
        'event': 'search_initiated',
        'step': 1,
        'step_name': 'search_submitted',
        'route_from': from,
        'route_to': to,
        'depart_date': departDate,
        'return_date': returnDate,
        'trip_type': returnDate ? 'round_trip' : 'one_way'
    });
});
</script>
```

### Stage 2: Trip List Page

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php`

Add after the PHP variables are set (around line 50):

```php
<?php
// After trip data is loaded
$locName = get_transient('lokasiText' . $_COOKIE['session_user']);
$desName = get_transient('destinasiText' . $_COOKIE['session_user']);
$departDate = get_transient('depart_date' . $_COOKIE['session_user']);
$data = get_transient('trip_data' . $_COOKIE['session_user']);

// Count available trips
$availableTrips = is_array($data) ? count($data) : 0;
?>

<script>
// Track trip list view
dataLayer.push({
    'event': 'booking_step',
    'step': 2,
    'step_name': 'trip_list',
    'page_type': 'seatview',
    'route_from': '<?php echo esc_js($locName); ?>',
    'route_to': '<?php echo esc_js($desName); ?>',
    'depart_date': '<?php echo esc_js($departDate); ?>',
    'available_trips': <?php echo $availableTrips; ?>
});
</script>
```

Add trip selection tracking (add to seat selection button):

```javascript
<script>
// Add to trip selection buttons
function trackTripSelection(tripId, operatorName, price, time) {
    dataLayer.push({
        'event': 'trip_selected',
        'step': 2,
        'step_name': 'trip_selected',
        'trip_id': tripId,
        'operator': operatorName,
        'price': price,
        'departure_time': time
    });
}
</script>
```

### Stage 3: Seat Selection & Booking Form

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php`

Add after the `$bookingFareResponse` is available (around line 150):

```php
<?php
// Extract booking details
$departFrom = $bookingFareResponse['departTrip']['from']['name'];
$departTo = $bookingFareResponse['departTrip']['to']['name'];
$departDate = $bookingFareResponse['departTrip']['date'];
$departTime = $bookingFareResponse['departTrip']['time'];
$operator = $bookingFareResponse['departTrip']['busOperator']['name'];
$tripNo = $bookingFareResponse['departTrip']['tripNo'];

// Calculate seat numbers
$seatNumbers = array_map(function($seat) {
    return $seat['seatNo'];
}, $bookingFareResponse['departTrip']['seatPrices']);

// Calculate totals
$totalAmount = 0;
foreach ($bookingFareResponse['priceItems'] as $item) {
    $totalAmount += floatval($item['amount']);
}
?>

<script>
// Track seat selection and booking form view
dataLayer.push({
    'event': 'booking_step',
    'step': 3,
    'step_name': 'seat_selection',
    'page_type': 'seatbooking',
    'ecommerce': {
        'checkout': {
            'actionField': {'step': 3},
            'products': [{
                'name': '<?php echo esc_js($departFrom . " to " . $departTo); ?>',
                'id': '<?php echo esc_js($tripNo); ?>',
                'price': '<?php echo $totalAmount; ?>',
                'brand': '<?php echo esc_js($operator); ?>',
                'category': 'Bus Ticket',
                'variant': '<?php echo esc_js(implode(",", $seatNumbers)); ?>',
                'quantity': <?php echo count($seatNumbers); ?>
            }]
        }
    },
    'booking_details': {
        'route_from': '<?php echo esc_js($departFrom); ?>',
        'route_to': '<?php echo esc_js($departTo); ?>',
        'depart_date': '<?php echo esc_js($departDate); ?>',
        'depart_time': '<?php echo esc_js($departTime); ?>',
        'operator': '<?php echo esc_js($operator); ?>',
        'trip_no': '<?php echo esc_js($tripNo); ?>',
        'seats': '<?php echo esc_js(implode(",", $seatNumbers)); ?>',
        'seat_count': <?php echo count($seatNumbers); ?>,
        'total_amount': <?php echo $totalAmount; ?>
    }
});
</script>
```

Add payment initiation tracking to the payment form submit:

```javascript
<script>
// Track when user proceeds to payment
document.querySelector('form[action*="process_booking_fare"]').addEventListener('submit', function(e) {
    dataLayer.push({
        'event': 'begin_checkout',
        'step': 3,
        'step_name': 'payment_initiated',
        'payment_method': 'gateway',
        'value': <?php echo $totalAmount; ?>,
        'currency': 'MYR'
    });
});
</script>
```

### Stage 4: Payment Success

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php`

Add after the booking details are loaded (around line 150):

```php
<?php
// Extract payment success data
$confirmBookingNo = $details['confirmBookingNo'];
$customerEmail = $details['customerEmail'];
$totalAmount = $details['totalAmount'] ?? 0;
$routeFrom = $details['departTrip']['from']['name'] ?? '';
$routeTo = $details['departTrip']['to']['name'] ?? '';
$operator = $details['departTrip']['busOperator']['name'] ?? '';
$tripNo = $details['departTrip']['tripNo'] ?? '';
?>

<script>
// Track successful purchase
dataLayer.push({
    'event': 'purchase',
    'step': 5,
    'step_name': 'payment_success',
    'page_type': 'payment-success',
    'ecommerce': {
        'purchase': {
            'actionField': {
                'id': '<?php echo esc_js($confirmBookingNo); ?>',
                'affiliation': 'ETiketing',
                'revenue': '<?php echo $totalAmount; ?>',
                'tax': '0',
                'shipping': '0',
                'coupon': ''
            },
            'products': [{
                'name': '<?php echo esc_js($routeFrom . " to " . $routeTo); ?>',
                'id': '<?php echo esc_js($tripNo); ?>',
                'price': '<?php echo $totalAmount; ?>',
                'brand': '<?php echo esc_js($operator); ?>',
                'category': 'Bus Ticket',
                'quantity': 1
            }]
        }
    },
    'transaction_details': {
        'booking_no': '<?php echo esc_js($confirmBookingNo); ?>',
        'customer_email': '<?php echo esc_js($customerEmail); ?>',
        'route_from': '<?php echo esc_js($routeFrom); ?>',
        'route_to': '<?php echo esc_js($routeTo); ?>',
        'operator': '<?php echo esc_js($operator); ?>',
        'total_amount': <?php echo $totalAmount; ?>,
        'currency': 'MYR'
    }
});
</script>
```

### Stage 5: Payment Failed

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php`

Add payment failure tracking:

```php
<script>
dataLayer.push({
    'event': 'payment_failed',
    'step': 5,
    'step_name': 'payment_failed',
    'page_type': 'payment-failed',
    'error_type': 'payment_gateway'
});
</script>
```

### Stage 6: Boarding Pass Download

Add to the download button click event in `payment-success.php`:

```javascript
<script>
function openPDFModal(url) {
    // Existing function code...

    // Track boarding pass view
    dataLayer.push({
        'event': 'boarding_pass_viewed',
        'step': 6,
        'step_name': 'boarding_pass_view',
        'booking_no': '<?php echo esc_js($confirmBookingNo); ?>'
    });

    // Continue with existing modal code...
}

// Track boarding pass download
document.querySelector('a[download]').addEventListener('click', function() {
    dataLayer.push({
        'event': 'boarding_pass_downloaded',
        'step': 6,
        'step_name': 'boarding_pass_download',
        'booking_no': '<?php echo esc_js($confirmBookingNo); ?>'
    });
});
</script>
```

---

## Enhanced E-commerce Tracking

### Configure Enhanced E-commerce in GTM

1. Go to GTM Dashboard
2. Click **Variables** → **Configure**
3. Under **Built-in Variables**, enable:
   - All E-commerce variables
   - Page URL
   - Page Path
   - Page Hostname

### Create E-commerce Settings Variable

1. Go to **Variables** → **New**
2. Name: "Ecommerce - Data Layer"
3. Variable Type: **Data Layer Variable**
4. Data Layer Variable Name: `ecommerce`
5. Save

---

## Tag Configuration

### 1. Google Analytics 4 (GA4) Configuration Tag

**Create GA4 Configuration Tag:**

1. In GTM, go to **Tags** → **New**
2. Name: "GA4 - Configuration"
3. Tag Type: **Google Analytics: GA4 Configuration**
4. Measurement ID: Your GA4 Measurement ID (e.g., G-XXXXXXXXXX)
5. Triggering: **All Pages**
6. Save

### 2. Booking Funnel Step Tracking

**Create Custom Event Tags for Each Step:**

#### Step 1: Search Form View

- **Tag Name**: "GA4 - Search Form View"
- **Tag Type**: Google Analytics: GA4 Event
- **Configuration Tag**: GA4 - Configuration
- **Event Name**: `booking_step_1_search`
- **Event Parameters**:
  - `step_name`: `{{DLV - step_name}}`
  - `page_type`: `{{DLV - page_type}}`
- **Trigger**: Custom Event = `booking_step` + step = `1`

#### Step 2: Trip List View

- **Tag Name**: "GA4 - Trip List View"
- **Tag Type**: Google Analytics: GA4 Event
- **Configuration Tag**: GA4 - Configuration
- **Event Name**: `booking_step_2_trips`
- **Event Parameters**:
  - `route_from`: `{{DLV - route_from}}`
  - `route_to`: `{{DLV - route_to}}`
  - `available_trips`: `{{DLV - available_trips}}`
- **Trigger**: Custom Event = `booking_step` + step = `2`

#### Step 3: Seat Selection

- **Tag Name**: "GA4 - Seat Selection"
- **Tag Type**: Google Analytics: GA4 Event
- **Configuration Tag**: GA4 - Configuration
- **Event Name**: `begin_checkout`
- **Event Parameters**:
  - Include E-commerce object
- **Trigger**: Custom Event = `begin_checkout`

#### Step 4: Purchase Event

- **Tag Name**: "GA4 - Purchase"
- **Tag Type**: Google Analytics: GA4 Event
- **Configuration Tag**: GA4 - Configuration
- **Event Name**: `purchase`
- **Event Parameters**:
  - `transaction_id`: `{{DLV - booking_no}}`
  - `value`: `{{DLV - total_amount}}`
  - `currency`: `MYR`
  - Include E-commerce object
- **Trigger**: Custom Event = `purchase`

### 3. Search Initiated Event

- **Tag Name**: "GA4 - Search Initiated"
- **Tag Type**: Google Analytics: GA4 Event
- **Event Name**: `search_initiated`
- **Event Parameters**:
  - `route_from`: `{{DLV - route_from}}`
  - `route_to`: `{{DLV - route_to}}`
  - `trip_type`: `{{DLV - trip_type}}`
- **Trigger**: Custom Event = `search_initiated`

### 4. Payment Failed Event

- **Tag Name**: "GA4 - Payment Failed"
- **Tag Type**: Google Analytics: GA4 Event
- **Event Name**: `payment_failed`
- **Event Parameters**:
  - `error_type`: `payment_gateway`
- **Trigger**: Custom Event = `payment_failed`

---

## Testing & Debugging

### Step 1: Use GTM Preview Mode

1. In GTM, click **Preview**
2. Enter your website URL: `https://tiketbas.my`
3. Click **Connect**
4. A new window opens with Tag Assistant

### Step 2: Test the Booking Flow

1. **Landing Page**:
   - Check "booking_step" event fires
   - Verify step = 1

2. **Search Form Submission**:
   - Check "search_initiated" event fires
   - Verify route data is captured

3. **Trip List Page**:
   - Check "booking_step" event fires with step = 2
   - Verify available_trips count

4. **Seat Selection**:
   - Check "begin_checkout" event fires
   - Verify e-commerce data is present

5. **Payment Success**:
   - Check "purchase" event fires
   - Verify transaction_id and revenue

### Step 3: Use Browser Console

Open browser console and check data layer:

```javascript
console.log(window.dataLayer);
```

### Step 4: Google Analytics DebugView

1. Go to GA4 Property
2. Navigate to **Configure** → **DebugView**
3. Complete a test booking
4. Verify events appear in real-time

---

## WordPress Multisite Considerations

### Different GTM Containers per Subdomain

If you need different tracking per subdomain:

```php
/**
 * Dynamic GTM Container based on subdomain
 */
add_action('wp_head', 'eticketing_gtm_multisite_head', 1);
function eticketing_gtm_multisite_head() {
    $host = $_SERVER['HTTP_HOST'];

    // Define GTM containers per subdomain
    $gtm_containers = array(
        'tiketbas.my' => 'GTM-MAIN123',
        'sg.tiketbas.my' => 'GTM-SG456',
        'my.tiketbas.my' => 'GTM-MY789'
    );

    // Get appropriate container or use default
    $gtm_id = $gtm_containers[$host] ?? 'GTM-DEFAULT';

    ?>
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','<?php echo $gtm_id; ?>');</script>
    <!-- End Google Tag Manager -->
    <?php
}
```

### Multisite User Context

Add user role information to data layer:

```php
<script>
dataLayer.push({
    'user_role': '<?php echo is_user_logged_in() ? current_user_can('administrator') ? 'admin' : 'user' : 'guest'; ?>',
    'site_id': '<?php echo get_current_blog_id(); ?>',
    'network_site': '<?php echo is_multisite() ? 'yes' : 'no'; ?>'
});
</script>
```

---

## Custom Dimensions & Metrics (Optional)

### Recommended Custom Dimensions in GA4

1. **Booking Reference** - `booking_no`
2. **Bus Operator** - `operator`
3. **Route** - `route_from` to `route_to`
4. **Trip Type** - `one_way` or `round_trip`
5. **Seat Count** - `seat_count`

### Recommended Custom Metrics in GA4

1. **Total Revenue** - `total_amount`
2. **Average Seat Price** - Calculated metric
3. **Booking Abandonment Rate** - Calculated from funnel

---

## Summary Checklist

- [ ] GTM account and container created
- [ ] Container code installed in theme/plugin
- [ ] Data layer implemented on landing page
- [ ] Search form submission tracking added
- [ ] Trip list view tracking added
- [ ] Seat selection tracking added
- [ ] Payment success tracking added (with e-commerce data)
- [ ] Payment failed tracking added
- [ ] Boarding pass tracking added
- [ ] GA4 configuration tag created
- [ ] All event tags created in GTM
- [ ] Tags published in GTM
- [ ] Testing completed using Preview mode
- [ ] Verified events in GA4 DebugView
- [ ] Multisite configurations applied (if needed)

---

## Additional Resources

- [Google Tag Manager Documentation](https://support.google.com/tagmanager)
- [GA4 E-commerce Documentation](https://developers.google.com/analytics/devguides/collection/ga4/ecommerce)
- [GTM Data Layer Reference](https://developers.google.com/tag-platform/tag-manager/web/datalayer)
- [WordPress wp_head hook](https://developer.wordpress.org/reference/hooks/wp_head/)

---

## Support

For questions or issues with this implementation:
- Review error_log at `/error_log` for PHP errors
- Check browser console for JavaScript errors
- Use GTM Preview mode for debugging
- Review transient data: `SELECT * FROM wp_options WHERE option_name LIKE '_transient_%'`

---

**Last Updated**: 2025-01-11
**Version**: 1.0
**Author**: ETiketing Development Team
