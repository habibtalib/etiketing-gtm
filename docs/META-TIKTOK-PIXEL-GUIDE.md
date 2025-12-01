# Meta (Facebook) & TikTok Pixel Implementation Guide

Complete guide to implement Meta Pixel and TikTok Pixel tracking for ETiketing booking flow.

## Table of Contents

1. [Overview](#overview)
2. [Meta Pixel Setup](#meta-pixel-setup)
3. [TikTok Pixel Setup](#tiktok-pixel-setup)
4. [Implementation via GTM](#implementation-via-gtm)
5. [Direct Implementation](#direct-implementation)
6. [Testing & Debugging](#testing--debugging)
7. [Flutter Mobile App Implementation](#flutter-mobile-app-implementation)

---

## Overview

### Why Add Meta & TikTok Pixels?

- **Conversion Tracking:** Track bookings from Meta/TikTok ads
- **Retargeting:** Create audiences who viewed but didn't book
- **Lookalike Audiences:** Find similar users to your customers
- **ROAS Measurement:** Calculate Return on Ad Spend
- **Dynamic Ads:** Show specific routes users searched

### Events to Track

| Stage | Meta Event | TikTok Event | Description |
|-------|------------|--------------|-------------|
| 1 | PageView, Search | PageView, Search | Landing page & search |
| 2 | ViewContent | ViewContent | View trip list |
| 3 | AddToCart | AddToCart | Select seats |
| 4 | InitiateCheckout | InitiateCheckout | Begin payment |
| 5 | Purchase | CompletePayment | Successful booking |

---

## Meta Pixel Setup

### Step 1: Create Meta Pixel

1. Go to: https://business.facebook.com/events_manager
2. Click **Connect Data Sources** → **Web**
3. Select **Meta Pixel** → **Connect**
4. Name your pixel: `ETiketing Pixel`
5. Enter website URL: `https://eticketing.my`
6. Click **Continue**

### Step 2: Get Pixel ID

After creation, you'll get:
- **Pixel ID:** `XXXXXXXXXXXXXXX` (15-16 digits)
- Save this for implementation

### Step 3: Verify Domain

1. Go to **Settings** → **Domain Verification**
2. Add domain: `eticketing.my`
3. Add meta tag to site or verify via DNS

---

## TikTok Pixel Setup

### Step 1: Create TikTok Pixel

1. Go to: https://ads.tiktok.com/
2. Navigate to **Assets** → **Events**
3. Click **Manage** → **Web Events**
4. Click **Create Pixel**
5. Select **TikTok Pixel**
6. Configure:
   - **Pixel Name:** `ETiketing Pixel`
   - **Installation Method:** Manual
7. Click **Create**

### Step 2: Get Pixel Code

After creation, you'll get:
- **Pixel ID:** `XXXXXXXXXX` (10-12 characters)
- Save this for implementation

---

## Implementation via GTM

### Method A: GTM Templates (Recommended)

#### Meta Pixel via GTM

**Step 1: Add Meta Pixel Template**

1. In GTM, go to **Templates** → **Search Gallery**
2. Search for: `Facebook Pixel`
3. Select official **Facebook Pixel** by Facebook
4. Click **Add to Workspace**

**Step 2: Create Meta Configuration Tag**

1. Go to **Tags** → **New**
2. **Tag Type:** Facebook Pixel
3. Configure:
   - **Tag Name:** `Meta Pixel - Configuration`
   - **Pixel ID:** `YOUR_PIXEL_ID`
   - **Event Name:** `PageView`
   - **Object Properties:** Leave empty
4. **Triggering:** All Pages
5. **Save**

**Step 3: Create Meta Event Tags**

**Search Event:**
```javascript
Tag Name: Meta Pixel - Search
Tag Type: Facebook Pixel
Pixel ID: YOUR_PIXEL_ID
Event Name: Search
Object Properties:
  - content_type: product
  - content_ids: ['bus_ticket']
  - route_from: {{DLV - Route From}}
  - route_to: {{DLV - Route To}}
  - travel_date: {{DLV - Depart Date}}
Trigger: CE - Search Initiated
```

**ViewContent Event:**
```javascript
Tag Name: Meta Pixel - View Content
Tag Type: Facebook Pixel
Pixel ID: YOUR_PIXEL_ID
Event Name: ViewContent
Object Properties:
  - content_type: product
  - content_ids: {{DLV - Trip ID}}
  - content_name: {{DLV - Route From}} to {{DLV - Route To}}
  - content_category: Bus Ticket
  - value: {{DLV - Total Amount}}
  - currency: MYR
Trigger: CE - Booking Step (step = 2)
```

**AddToCart Event:**
```javascript
Tag Name: Meta Pixel - Add to Cart
Tag Type: Facebook Pixel
Pixel ID: YOUR_PIXEL_ID
Event Name: AddToCart
Object Properties:
  - content_type: product
  - content_ids: {{DLV - Trip ID}}
  - content_name: {{DLV - Route From}} to {{DLV - Route To}}
  - value: {{DLV - Total Amount}}
  - currency: MYR
  - num_items: {{DLV - Seat Count}}
Trigger: CE - Booking Step (step = 3)
```

**InitiateCheckout Event:**
```javascript
Tag Name: Meta Pixel - Initiate Checkout
Tag Type: Facebook Pixel
Pixel ID: YOUR_PIXEL_ID
Event Name: InitiateCheckout
Object Properties:
  - content_type: product
  - content_ids: {{DLV - Trip ID}}
  - value: {{DLV - Total Amount}}
  - currency: MYR
  - num_items: {{DLV - Seat Count}}
Trigger: CE - Begin Checkout
```

**Purchase Event:**
```javascript
Tag Name: Meta Pixel - Purchase
Tag Type: Facebook Pixel
Pixel ID: YOUR_PIXEL_ID
Event Name: Purchase
Object Properties:
  - content_type: product
  - content_ids: {{DLV - Trip ID}}
  - content_name: {{DLV - Route From}} to {{DLV - Route To}}
  - value: {{DLV - Total Amount}}
  - currency: MYR
  - num_items: {{DLV - Seat Count}}
  - order_id: {{DLV - Booking Number}}
Trigger: CE - Purchase
```

#### TikTok Pixel via GTM

**Step 1: Add TikTok Template**

1. In GTM, **Templates** → **Search Gallery**
2. Search for: `TikTok Pixel`
3. Select **TikTok Pixel** by TikTok
4. Click **Add to Workspace**

**Step 2: Create TikTok Configuration Tag**

1. **Tags** → **New**
2. **Tag Type:** TikTok Pixel
3. Configure:
   - **Tag Name:** `TikTok Pixel - Configuration`
   - **Pixel Code:** `YOUR_TIKTOK_PIXEL_ID`
   - **Event Name:** `PageView`
4. **Triggering:** All Pages
5. **Save**

**Step 3: Create TikTok Event Tags**

Similar to Meta, create tags for:
- Search
- ViewContent
- AddToCart
- InitiateCheckout
- CompletePayment (instead of Purchase)

---

### Method B: Custom HTML Tags

If templates aren't available, use Custom HTML tags:

#### Meta Pixel Custom HTML

**Configuration Tag:**

```html
<!-- Meta Pixel Code -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');

fbq('init', 'YOUR_PIXEL_ID');
fbq('track', 'PageView');
</script>

<!-- Backup noscript -->
<noscript>
<img height="1" width="1" style="display:none"
src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"/>
</noscript>
```

**Purchase Event Tag:**

```html
<script>
// Get data from GTM variables
var bookingNumber = {{DLV - Booking Number}};
var totalAmount = {{DLV - Total Amount}};
var routeFrom = {{DLV - Route From}};
var routeTo = {{DLV - Route To}};

// Track purchase
fbq('track', 'Purchase', {
  content_type: 'product',
  content_ids: ['bus_ticket'],
  content_name: routeFrom + ' to ' + routeTo,
  value: totalAmount,
  currency: 'MYR',
  order_id: bookingNumber
});
</script>
```

#### TikTok Pixel Custom HTML

**Configuration Tag:**

```html
<!-- TikTok Pixel Code -->
<script>
!function (w, d, t) {
  w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie"],ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e},ttq.load=function(e,n){var i="https://analytics.tiktok.com/i18n/pixel/events.js";ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=i,ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},ttq._o[e]=n||{};var o=document.createElement("script");o.type="text/javascript",o.async=!0,o.src=i+"?sdkid="+e+"&lib="+t;var a=document.getElementsByTagName("script")[0];a.parentNode.insertBefore(o,a)};

  ttq.load('YOUR_TIKTOK_PIXEL_ID');
  ttq.page();
}(window, document, 'ttq');
</script>
```

**CompletePayment Event Tag:**

```html
<script>
// Get data from GTM variables
var bookingNumber = {{DLV - Booking Number}};
var totalAmount = {{DLV - Total Amount}};

// Track complete payment
ttq.track('CompletePayment', {
  content_type: 'product',
  content_id: 'bus_ticket',
  content_name: {{DLV - Route From}} + ' to ' + {{DLV - Route To}},
  value: totalAmount,
  currency: 'MYR',
  quantity: {{DLV - Seat Count}}
});
</script>
```

---

## Direct Implementation

### Method C: Direct Code Implementation (Without GTM)

Add to `functions.php` after GTM code:

```php
// META & TIKTOK PIXELS
add_action('wp_head', 'eticketing_pixels_init', 2);
function eticketing_pixels_init() {
    ?>
    <!-- Meta Pixel Code -->
    <script>
    !function(f,b,e,v,n,t,s)
    {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
    n.callMethod.apply(n,arguments):n.queue.push(arguments)};
    if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
    n.queue=[];t=b.createElement(e);t.async=!0;
    t.src=v;s=b.getElementsByTagName(e)[0];
    s.parentNode.insertBefore(t,s)}(window, document,'script',
    'https://connect.facebook.net/en_US/fbevents.js');

    fbq('init', 'YOUR_META_PIXEL_ID');
    fbq('track', 'PageView');
    </script>

    <!-- TikTok Pixel Code -->
    <script>
    !function (w, d, t) {
      w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie"],ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e},ttq.load=function(e,n){var i="https://analytics.tiktok.com/i18n/pixel/events.js";ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=i,ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},ttq._o[e]=n||{};var o=document.createElement("script");o.type="text/javascript",o.async=!0,o.src=i+"?sdkid="+e+"&lib="+t;var a=document.getElementsByTagName("script")[0];a.parentNode.insertBefore(o,a)};

      ttq.load('YOUR_TIKTOK_PIXEL_ID');
      ttq.page();
    }(window, document, 'ttq');
    </script>
    <?php
}
```

### Add to Each Page View

**search-trip.php (Add after GTM tracking):**

```javascript
<!-- Meta & TikTok Tracking: Stage 1 - Search -->
<script>
// Track search form submission
document.getElementById('searchTripForm').addEventListener('submit', function(e) {
    var from = document.getElementById('from').value;
    var to = document.getElementById('to').value;
    var departDate = document.getElementById('fromDate').value;

    // Meta Pixel
    fbq('track', 'Search', {
        content_type: 'destination',
        departure_city: from,
        destination_city: to,
        departing_departure_date: departDate,
        travel_type: 'bus'
    });

    // TikTok Pixel
    ttq.track('Search', {
        content_type: 'product',
        query: from + ' to ' + to
    });
});
</script>
```

**view-trip.php (Add after GTM tracking):**

```javascript
<!-- Meta & TikTok Tracking: Stage 2 - View Content -->
<script>
// Track trip list view
fbq('track', 'ViewContent', {
    content_type: 'product',
    content_ids: ['bus_ticket'],
    content_category: 'Bus Ticket',
    content_name: '<?php echo esc_js($locName . " to " . $desName); ?>',
    value: 0,
    currency: 'MYR'
});

ttq.track('ViewContent', {
    content_type: 'product',
    content_id: 'bus_ticket',
    content_name: '<?php echo esc_js($locName . " to " . $desName); ?>',
    currency: 'MYR'
});
</script>
```

**confirm-booking.php (Add after GTM tracking):**

```php
<!-- Meta & TikTok Tracking: Stage 3 - Add to Cart -->
<script>
// Track seat selection
fbq('track', 'AddToCart', {
    content_type: 'product',
    content_ids: ['<?php echo esc_js($tripNo); ?>'],
    content_name: '<?php echo esc_js($departFrom . " to " . $departTo); ?>',
    value: <?php echo $totalAmount; ?>,
    currency: 'MYR',
    num_items: <?php echo count($seatNumbers); ?>
});

ttq.track('AddToCart', {
    content_type: 'product',
    content_id: '<?php echo esc_js($tripNo); ?>',
    content_name: '<?php echo esc_js($departFrom . " to " . $departTo); ?>',
    value: <?php echo $totalAmount; ?>,
    currency: 'MYR',
    quantity: <?php echo count($seatNumbers); ?>
});

// Track checkout initiation
document.addEventListener('DOMContentLoaded', function() {
    var paymentForm = document.querySelector('form[action*="process_booking_fare"]');
    if (paymentForm) {
        paymentForm.addEventListener('submit', function(e) {
            // Meta Pixel
            fbq('track', 'InitiateCheckout', {
                content_type: 'product',
                content_ids: ['<?php echo esc_js($tripNo); ?>'],
                value: <?php echo $totalAmount; ?>,
                currency: 'MYR',
                num_items: <?php echo count($seatNumbers); ?>
            });

            // TikTok Pixel
            ttq.track('InitiateCheckout', {
                content_type: 'product',
                content_id: '<?php echo esc_js($tripNo); ?>',
                value: <?php echo $totalAmount; ?>,
                currency: 'MYR',
                quantity: <?php echo count($seatNumbers); ?>
            });
        });
    }
});
</script>
```

**payment-success.php (Add after GTM tracking):**

```php
<!-- Meta & TikTok Tracking: Stage 4 - Purchase Success -->
<script>
// Track successful purchase
fbq('track', 'Purchase', {
    content_type: 'product',
    content_ids: ['<?php echo esc_js($tripNo); ?>'],
    content_name: '<?php echo esc_js($routeFrom . " to " . $routeTo); ?>',
    value: <?php echo $totalAmount; ?>,
    currency: 'MYR',
    num_items: 1,
    order_id: '<?php echo esc_js($confirmBookingNo); ?>'
});

ttq.track('CompletePayment', {
    content_type: 'product',
    content_id: '<?php echo esc_js($tripNo); ?>',
    content_name: '<?php echo esc_js($routeFrom . " to " . $routeTo); ?>',
    value: <?php echo $totalAmount; ?>,
    currency: 'MYR',
    quantity: 1,
    order_id: '<?php echo esc_js($confirmBookingNo); ?>'
});
</script>
```

---

## Testing & Debugging

### Meta Pixel Testing

#### Method 1: Meta Pixel Helper Chrome Extension

1. Install: [Meta Pixel Helper](https://chrome.google.com/webstore/detail/meta-pixel-helper)
2. Navigate through booking flow
3. Extension icon shows:
   - Green = Pixel found and working
   - Number = Events fired on page
4. Click icon to see event details

#### Method 2: Facebook Events Manager

1. Go to: https://business.facebook.com/events_manager
2. Select your pixel
3. Click **Test Events** tab
4. Enter your website URL
5. Click **Open Website**
6. Navigate through booking flow
7. Events appear in real-time

#### Method 3: Browser Console

```javascript
// Check if Meta Pixel loaded
if (typeof fbq !== 'undefined') {
    console.log('Meta Pixel loaded');

    // Get pixel ID
    if (window._fbq && window._fbq.loaded) {
        console.log('Pixel initialized');
    }
}

// Manually test purchase event
fbq('track', 'Purchase', {
    value: 170,
    currency: 'MYR',
    content_type: 'product'
});
```

### TikTok Pixel Testing

#### Method 1: TikTok Pixel Helper Chrome Extension

1. Install: [TikTok Pixel Helper](https://chrome.google.com/webstore/detail/tiktok-pixel-helper)
2. Navigate through booking flow
3. Extension shows events in real-time

#### Method 2: TikTok Events Manager

1. Go to: https://ads.tiktok.com/
2. Navigate to **Assets** → **Events**
3. Select your pixel
4. Click **Test Events**
5. Enter test event code
6. Navigate through site
7. Events appear in dashboard

#### Method 3: Browser Console

```javascript
// Check if TikTok Pixel loaded
if (typeof ttq !== 'undefined') {
    console.log('TikTok Pixel loaded');
}

// Manually test event
ttq.track('CompletePayment', {
    value: 170,
    currency: 'MYR'
});
```

---

## Flutter Mobile App Implementation

### Meta SDK for Flutter

**Step 1: Add Dependencies**

```yaml
dependencies:
  facebook_app_events: ^0.18.0
```

**Step 2: Configure Platforms**

**Android (`android/app/src/main/AndroidManifest.xml`):**

```xml
<application>
    <meta-data
        android:name="com.facebook.sdk.ApplicationId"
        android:value="@string/facebook_app_id"/>

    <meta-data
        android:name="com.facebook.sdk.ClientToken"
        android:value="@string/facebook_client_token"/>
</application>
```

**iOS (`ios/Runner/Info.plist`):**

```xml
<key>FacebookAppID</key>
<string>YOUR_FACEBOOK_APP_ID</string>
<key>FacebookClientToken</key>
<string>YOUR_CLIENT_TOKEN</string>
<key>FacebookDisplayName</key>
<string>ETiketing</string>
```

**Step 3: Implementation**

```dart
import 'package:facebook_app_events/facebook_app_events.dart';

class MetaPixelService {
  static final facebookAppEvents = FacebookAppEvents();

  // Initialize
  static Future<void> init() async {
    await facebookAppEvents.setAdvertiserTracking(enabled: true);
  }

  // Track search
  static void trackSearch(String from, String to, String date) {
    facebookAppEvents.logEvent(
      name: 'Search',
      parameters: {
        'departure_city': from,
        'destination_city': to,
        'departing_departure_date': date,
        'travel_type': 'bus',
      },
    );
  }

  // Track purchase
  static void trackPurchase(Booking booking) {
    facebookAppEvents.logPurchase(
      amount: booking.totalAmount,
      currency: 'MYR',
      parameters: {
        'order_id': booking.confirmationNumber,
        'content_type': 'product',
        'content_id': booking.tripId,
        'num_items': booking.seatCount,
      },
    );
  }

  // Track view content
  static void trackViewContent(Trip trip) {
    facebookAppEvents.logViewContent(
      content: trip.id,
      contentId: trip.id,
      contentType: 'product',
      currency: 'MYR',
      price: trip.price,
    );
  }

  // Track add to cart
  static void trackAddToCart(Trip trip, List<String> seats) {
    facebookAppEvents.logAddToCart(
      content: trip.id,
      contentId: trip.id,
      contentType: 'product',
      currency: 'MYR',
      price: trip.price * seats.length,
    );
  }

  // Track initiate checkout
  static void trackInitiateCheckout(double totalAmount, int numItems) {
    facebookAppEvents.logInitiatedCheckout(
      totalPrice: totalAmount,
      currency: 'MYR',
      contentType: 'product',
      numItems: numItems,
    );
  }
}
```

### TikTok SDK for Flutter

**Step 1: Add Dependencies**

```yaml
dependencies:
  tiktok_sdk: ^0.2.0  # Community package
```

**Step 2: Implementation**

```dart
class TikTokPixelService {
  static const String pixelId = 'YOUR_TIKTOK_PIXEL_ID';

  // Since there's no official TikTok SDK for Flutter,
  // we'll use a WebView approach or HTTP API

  static Future<void> trackEvent(String event, Map<String, dynamic> params) async {
    // Option 1: Use WebView to execute JavaScript
    // Option 2: Use TikTok Events API

    final url = 'https://analytics.tiktok.com/api/v1/pixel/track';
    final body = {
      'pixel_code': pixelId,
      'event': event,
      'timestamp': DateTime.now().millisecondsSinceEpoch,
      'properties': params,
    };

    // Send HTTP request
    await http.post(
      Uri.parse(url),
      headers: {'Content-Type': 'application/json'},
      body: jsonEncode(body),
    );
  }

  // Track search
  static void trackSearch(String from, String to) {
    trackEvent('Search', {
      'content_type': 'product',
      'query': '$from to $to',
    });
  }

  // Track complete payment
  static void trackCompletePayment(Booking booking) {
    trackEvent('CompletePayment', {
      'content_type': 'product',
      'content_id': booking.tripId,
      'content_name': '${booking.from} to ${booking.to}',
      'value': booking.totalAmount,
      'currency': 'MYR',
      'quantity': booking.seatCount,
      'order_id': booking.confirmationNumber,
    });
  }
}
```

### Unified Tracking Service

```dart
class PixelTrackingService {
  static void trackBookingStep(int step, Map<String, dynamic> data) {
    switch (step) {
      case 1: // Search
        MetaPixelService.trackSearch(
          data['from'],
          data['to'],
          data['date'],
        );
        TikTokPixelService.trackSearch(
          data['from'],
          data['to'],
        );
        break;

      case 2: // View content
        MetaPixelService.trackViewContent(data['trip']);
        TikTokPixelService.trackEvent('ViewContent', {
          'content_id': data['trip'].id,
          'value': data['trip'].price,
        });
        break;

      case 3: // Add to cart
        MetaPixelService.trackAddToCart(
          data['trip'],
          data['seats'],
        );
        TikTokPixelService.trackEvent('AddToCart', {
          'content_id': data['trip'].id,
          'value': data['totalAmount'],
        });
        break;

      case 4: // Initiate checkout
        MetaPixelService.trackInitiateCheckout(
          data['totalAmount'],
          data['seatCount'],
        );
        TikTokPixelService.trackEvent('InitiateCheckout', {
          'value': data['totalAmount'],
        });
        break;

      case 5: // Purchase
        MetaPixelService.trackPurchase(data['booking']);
        TikTokPixelService.trackCompletePayment(data['booking']);
        break;
    }
  }
}
```

---

## Conversion API (Server-Side Tracking)

### Why Use Conversion API?

- **iOS 14.5+ Privacy:** Bypasses tracking restrictions
- **Ad Blockers:** Server-side events aren't blocked
- **Data Accuracy:** More reliable than browser pixels
- **Deduplication:** Prevents double counting with Event ID

### Meta Conversion API

**Add to functions.php:**

```php
function send_meta_conversion_api($event_name, $data) {
    $access_token = 'YOUR_ACCESS_TOKEN';
    $pixel_id = 'YOUR_PIXEL_ID';

    $url = "https://graph.facebook.com/v18.0/$pixel_id/events";

    $event_data = [
        'data' => [[
            'event_name' => $event_name,
            'event_time' => time(),
            'event_source_url' => $_SERVER['HTTP_REFERER'] ?? '',
            'user_data' => [
                'client_ip_address' => $_SERVER['REMOTE_ADDR'],
                'client_user_agent' => $_SERVER['HTTP_USER_AGENT'],
                'em' => hash('sha256', $data['email'] ?? ''), // Hashed email
                'ph' => hash('sha256', $data['phone'] ?? ''), // Hashed phone
            ],
            'custom_data' => $data['custom_data'] ?? [],
            'action_source' => 'website',
            'event_id' => $data['event_id'] ?? uniqid(), // For deduplication
        ]],
        'access_token' => $access_token,
    ];

    wp_remote_post($url, [
        'body' => json_encode($event_data),
        'headers' => ['Content-Type' => 'application/json'],
    ]);
}

// Call after successful booking
add_action('booking_completed', function($booking_id) {
    $booking = get_booking($booking_id);

    send_meta_conversion_api('Purchase', [
        'custom_data' => [
            'value' => $booking->total_amount,
            'currency' => 'MYR',
            'content_type' => 'product',
            'content_ids' => [$booking->trip_id],
            'order_id' => $booking->confirmation_number,
        ],
        'email' => $booking->customer_email,
        'phone' => $booking->customer_phone,
        'event_id' => 'purchase_' . $booking->confirmation_number,
    ]);
});
```

### TikTok Events API

```php
function send_tiktok_events_api($event_name, $data) {
    $access_token = 'YOUR_ACCESS_TOKEN';
    $pixel_code = 'YOUR_PIXEL_CODE';

    $url = 'https://business-api.tiktok.com/open_api/v1.3/pixel/track/';

    $event_data = [
        'pixel_code' => $pixel_code,
        'event' => $event_name,
        'timestamp' => time(),
        'context' => [
            'ip' => $_SERVER['REMOTE_ADDR'],
            'user_agent' => $_SERVER['HTTP_USER_AGENT'],
            'page' => [
                'url' => $_SERVER['REQUEST_URI'],
                'referrer' => $_SERVER['HTTP_REFERER'] ?? '',
            ],
        ],
        'properties' => $data,
    ];

    wp_remote_post($url, [
        'body' => json_encode(['batch' => [$event_data]]),
        'headers' => [
            'Content-Type' => 'application/json',
            'Access-Token' => $access_token,
        ],
    ]);
}
```

---

## Event Mapping Reference

### Standard E-commerce Events

| Your Event | Meta Pixel | TikTok Pixel | GA4 |
|------------|------------|--------------|-----|
| search_initiated | Search | Search | search |
| trip_selected | ViewContent | ViewContent | select_item |
| booking_step (3) | AddToCart | AddToCart | add_to_cart |
| begin_checkout | InitiateCheckout | InitiateCheckout | begin_checkout |
| purchase | Purchase | CompletePayment | purchase |
| payment_failed | CustomEvent | CustomEvent | payment_failed |

### Custom Parameters

**Meta Required Parameters:**
- `value` (number)
- `currency` (string)
- `content_type` (always 'product')
- `content_ids` (array)

**TikTok Required Parameters:**
- `value` (number)
- `currency` (string)
- `content_type` (always 'product')
- `content_id` (string)

---

## Troubleshooting

### Common Issues

**Issue: Pixel not firing**
- Check pixel ID is correct
- Verify no ad blockers active
- Check browser console for errors
- Use pixel helper extensions

**Issue: Purchase value is 0**
- Ensure `{{DLV - Total Amount}}` variable populated
- Check data type (should be number, not string)
- Verify variable name matches data layer

**Issue: Duplicate events**
- Use Event ID for deduplication
- Check not firing both client and server side without dedup
- Ensure events only fire once per action

**Issue: iOS tracking not working**
- Implement Conversion API
- Use Aggregated Event Measurement
- Verify domain verification complete

---

## Compliance & Privacy

### Cookie Consent

Add consent check before pixels:

```javascript
// Check for cookie consent
if (hasConsent('marketing')) {
    // Initialize Meta Pixel
    fbq('init', 'PIXEL_ID');
    fbq('track', 'PageView');

    // Initialize TikTok Pixel
    ttq.load('PIXEL_ID');
    ttq.page();
}
```

### GDPR/PDPA Compliance

```javascript
// Disable tracking for opted-out users
function disableTracking() {
    // Meta
    fbq('consent', 'revoke');

    // TikTok
    ttq.disableCookie();

    // Clear cookies
    document.cookie = '_fbp=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;';
    document.cookie = '_ttp=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;';
}
```

---

## Testing Checklist

### Before Going Live

- [ ] Meta Pixel ID configured correctly
- [ ] TikTok Pixel ID configured correctly
- [ ] All 5 booking stages tracked
- [ ] Purchase events show correct revenue
- [ ] Test in Meta Events Manager
- [ ] Test in TikTok Events Manager
- [ ] Test on mobile devices
- [ ] Test with iOS 14.5+
- [ ] Verify no duplicate events
- [ ] Check page load performance

### After Going Live

- [ ] Monitor Events Manager daily for first week
- [ ] Check conversion rates match expectations
- [ ] Verify purchase values accurate
- [ ] Set up custom audiences
- [ ] Create lookalike audiences
- [ ] Launch retargeting campaigns

---

## Summary

1. **Create pixels** in Meta Business Manager & TikTok Ads Manager
2. **Choose implementation method:**
   - GTM (recommended) - easier to manage
   - Direct code - more control
3. **Add tracking to all 5 stages** of booking flow
4. **Test thoroughly** with pixel helpers
5. **Consider Conversion API** for iOS tracking
6. **Monitor performance** after launch

**Implementation time:** 2-3 hours
**Testing time:** 1-2 hours per platform

With Meta and TikTok pixels properly configured, you can:
- Track ROI from social media ads
- Build custom audiences for retargeting
- Create lookalike audiences
- Optimize ads for conversions
- Measure true ROAS across platforms