# TikTok Pixel Implementation Guide for Flutter Mobile App

## Overview
This guide covers the complete implementation of TikTok Pixel tracking in your Flutter mobile application for the ETiketing booking system.

## Prerequisites

1. **TikTok Business Account**
   - Create at: https://ads.tiktok.com/
   - Access to TikTok Ads Manager

2. **TikTok Pixel ID**
   - Navigate to Assets → Events → Web Events
   - Create new Pixel or copy existing Pixel ID
   - Format: `XXXXXXXXXXXXXXXXX` (17 characters)

3. **Flutter Development Environment**
   - Flutter SDK 3.0+
   - Dart 2.17+
   - iOS/Android development setup

## Step 1: Install TikTok Events SDK

### Add Dependencies

Add to your `pubspec.yaml`:

```yaml
dependencies:
  tiktok_events_sdk: ^0.2.0
  # Alternative package if official SDK not available
  webview_flutter: ^4.4.2  # For web-based pixel implementation
```

Run flutter pub get:
```bash
flutter pub get
```

## Step 2: Initialize TikTok Pixel

### Create TikTok Manager Class

Create `lib/services/tiktok_pixel_manager.dart`:

```dart
import 'package:tiktok_events_sdk/tiktok_events_sdk.dart';
import 'dart:convert';

class TikTokPixelManager {
  static const String PIXEL_ID = 'YOUR_TIKTOK_PIXEL_ID'; // Replace with actual ID
  static TikTokEventsSdk? _sdk;

  // Initialize TikTok Pixel
  static Future<void> initialize() async {
    try {
      _sdk = TikTokEventsSdk(PIXEL_ID);
      await _sdk!.init(
        appId: 'com.eticketing.app', // Your app bundle ID
        isDev: false, // Set to true for development
      );

      // Enable automatic tracking
      await _sdk!.setAutoTrack(true);

      // Set user identification (optional)
      await _identifyUser();

      print('TikTok Pixel initialized successfully');
    } catch (e) {
      print('TikTok Pixel initialization error: $e');
    }
  }

  // Identify logged-in user
  static Future<void> _identifyUser() async {
    // Get user data from your app storage
    final userEmail = await getUserEmail(); // Implement this
    final userPhone = await getUserPhone(); // Implement this

    if (userEmail != null) {
      await _sdk!.identify(
        externalId: userEmail,
        email: hashValue(userEmail), // Hash for privacy
        phoneNumber: userPhone != null ? hashValue(userPhone) : null,
      );
    }
  }

  // Hash sensitive data
  static String hashValue(String value) {
    var bytes = utf8.encode(value.toLowerCase().trim());
    var digest = sha256.convert(bytes);
    return digest.toString();
  }
}
```

### Initialize in Main App

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'services/tiktok_pixel_manager.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize TikTok Pixel
  await TikTokPixelManager.initialize();

  runApp(MyApp());
}
```

## Step 3: Implement Tracking Events

### Create Event Tracking Methods

Add to `lib/services/tiktok_pixel_manager.dart`:

```dart
class TikTokPixelManager {
  // ... previous code ...

  // Track search event
  static Future<void> trackSearch({
    required String from,
    required String to,
    required String departDate,
    String? returnDate,
  }) async {
    try {
      await _sdk!.track(
        eventName: 'Search',
        parameters: {
          'content_type': 'bus_ticket',
          'query': '$from to $to',
          'departure_date': departDate,
          'return_date': returnDate ?? '',
        },
      );
    } catch (e) {
      print('Error tracking search: $e');
    }
  }

  // Track view content (trip selection)
  static Future<void> trackViewContent({
    required String tripId,
    required String operatorName,
    required double price,
    required String currency,
    required String from,
    required String to,
  }) async {
    try {
      await _sdk!.track(
        eventName: 'ViewContent',
        parameters: {
          'content_id': tripId,
          'content_name': '$operatorName: $from - $to',
          'content_type': 'bus_trip',
          'price': price,
          'currency': currency,
        },
      );
    } catch (e) {
      print('Error tracking view content: $e');
    }
  }

  // Track add to cart (seat selection)
  static Future<void> trackAddToCart({
    required String tripId,
    required List<String> seatNumbers,
    required double totalAmount,
    required String currency,
    required int quantity,
  }) async {
    try {
      await _sdk!.track(
        eventName: 'AddToCart',
        parameters: {
          'content_id': tripId,
          'content_type': 'bus_seat',
          'seats': seatNumbers.join(','),
          'value': totalAmount,
          'currency': currency,
          'quantity': quantity,
        },
      );
    } catch (e) {
      print('Error tracking add to cart: $e');
    }
  }

  // Track initiate checkout
  static Future<void> trackInitiateCheckout({
    required String bookingId,
    required double totalAmount,
    required String currency,
    required int quantity,
    required String customerEmail,
  }) async {
    try {
      await _sdk!.track(
        eventName: 'InitiateCheckout',
        parameters: {
          'content_id': bookingId,
          'content_type': 'bus_booking',
          'value': totalAmount,
          'currency': currency,
          'quantity': quantity,
          'email': hashValue(customerEmail),
        },
      );
    } catch (e) {
      print('Error tracking initiate checkout: $e');
    }
  }

  // Track purchase completion
  static Future<void> trackPurchase({
    required String bookingNo,
    required double totalAmount,
    required String currency,
    required String customerEmail,
    required String from,
    required String to,
    required String operatorName,
    required int seatCount,
  }) async {
    try {
      await _sdk!.track(
        eventName: 'CompletePayment',
        parameters: {
          'content_id': bookingNo,
          'content_type': 'bus_ticket',
          'value': totalAmount,
          'currency': currency,
          'quantity': seatCount,
          'email': hashValue(customerEmail),
          'route': '$from - $to',
          'operator': operatorName,
        },
      );
    } catch (e) {
      print('Error tracking purchase: $e');
    }
  }

  // Track custom events
  static Future<void> trackCustomEvent({
    required String eventName,
    Map<String, dynamic>? parameters,
  }) async {
    try {
      await _sdk!.track(
        eventName: eventName,
        parameters: parameters ?? {},
      );
    } catch (e) {
      print('Error tracking custom event: $e');
    }
  }
}
```

## Step 4: Integrate with Booking Flow

### 1. Search Page Integration

```dart
// In your search page widget
class SearchPage extends StatelessWidget {
  void _handleSearch() async {
    // Your existing search logic
    String from = fromController.text;
    String to = toController.text;
    String departDate = selectedDate.toString();

    // Track search event
    await TikTokPixelManager.trackSearch(
      from: from,
      to: to,
      departDate: departDate,
    );

    // Navigate to trip list
    Navigator.push(context, ...);
  }
}
```

### 2. Trip List Page Integration

```dart
// In your trip list widget
class TripListPage extends StatelessWidget {
  void _selectTrip(Trip trip) async {
    // Track view content
    await TikTokPixelManager.trackViewContent(
      tripId: trip.id,
      operatorName: trip.operatorName,
      price: trip.price,
      currency: 'MYR',
      from: trip.origin,
      to: trip.destination,
    );

    // Navigate to seat selection
    Navigator.push(context, ...);
  }
}
```

### 3. Seat Selection Integration

```dart
// In your seat selection widget
class SeatSelectionPage extends StatelessWidget {
  void _confirmSeats() async {
    // Track add to cart
    await TikTokPixelManager.trackAddToCart(
      tripId: widget.tripId,
      seatNumbers: selectedSeats,
      totalAmount: calculateTotal(),
      currency: 'MYR',
      quantity: selectedSeats.length,
    );

    // Navigate to booking form
    Navigator.push(context, ...);
  }
}
```

### 4. Booking Form Integration

```dart
// In your booking form widget
class BookingFormPage extends StatelessWidget {
  void _proceedToPayment() async {
    // Track initiate checkout
    await TikTokPixelManager.trackInitiateCheckout(
      bookingId: generatedBookingId,
      totalAmount: widget.totalAmount,
      currency: 'MYR',
      quantity: widget.seatCount,
      customerEmail: emailController.text,
    );

    // Navigate to payment
    Navigator.push(context, ...);
  }
}
```

### 5. Payment Success Integration

```dart
// In your payment success widget
class PaymentSuccessPage extends StatelessWidget {
  @override
  void initState() {
    super.initState();
    _trackPurchase();
  }

  void _trackPurchase() async {
    // Track purchase completion
    await TikTokPixelManager.trackPurchase(
      bookingNo: widget.bookingNo,
      totalAmount: widget.totalAmount,
      currency: 'MYR',
      customerEmail: widget.customerEmail,
      from: widget.from,
      to: widget.to,
      operatorName: widget.operatorName,
      seatCount: widget.seatCount,
    );
  }
}
```

## Step 5: iOS Configuration

### Update Info.plist

Add to `ios/Runner/Info.plist`:

```xml
<key>NSUserTrackingUsageDescription</key>
<string>This app needs permission to track your activity for providing personalized ads</string>

<!-- Add TikTok App ID -->
<key>TikTokAppID</key>
<string>YOUR_TIKTOK_APP_ID</string>
```

### Enable App Tracking Transparency

```dart
import 'package:app_tracking_transparency/app_tracking_transparency.dart';

// Request tracking permission
void requestTrackingPermission() async {
  final status = await AppTrackingTransparency.requestTrackingAuthorization();
  if (status == TrackingStatus.authorized) {
    // Initialize or enable TikTok tracking
    await TikTokPixelManager.initialize();
  }
}
```

## Step 6: Android Configuration

### Update AndroidManifest.xml

Add permissions to `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

<!-- Add TikTok configuration -->
<meta-data
    android:name="com.tiktok.sdk.ApplicationId"
    android:value="YOUR_TIKTOK_APP_ID" />
```

## Step 7: Testing Implementation

### 1. Enable Debug Mode

```dart
class TikTokPixelManager {
  static const bool DEBUG_MODE = true; // Set to false in production

  static Future<void> initialize() async {
    _sdk = TikTokEventsSdk(PIXEL_ID);
    await _sdk!.init(
      appId: 'com.eticketing.app',
      isDev: DEBUG_MODE, // Enable debug mode
    );

    if (DEBUG_MODE) {
      _sdk!.setLogLevel(LogLevel.debug);
    }
  }
}
```

### 2. Test with TikTok Events Manager

1. Open TikTok Ads Manager
2. Navigate to **Assets** → **Events** → **Test Events**
3. Add your test device:
   - iOS: Use IDFA
   - Android: Use Google Advertising ID
4. Monitor events in real-time

### 3. Verify Events

Check console logs for event firing:
```
TikTok Event: Search | Parameters: {content_type: bus_ticket, query: KL to SG}
TikTok Event: ViewContent | Parameters: {content_id: TRIP123, price: 50.00}
TikTok Event: CompletePayment | Parameters: {value: 50.00, content_id: ETK123456}
```

## Step 8: Advanced Features

### 1. User Properties

```dart
// Set user properties for better targeting
static Future<void> setUserProperties() async {
  await _sdk!.updateUserProperties({
    'user_type': 'frequent_traveler',
    'preferred_route': 'KL-SG',
    'booking_count': '5',
  });
}
```

### 2. Custom Audiences

```dart
// Track for custom audience creation
static Future<void> trackForAudience(String audienceType) async {
  await _sdk!.track(
    eventName: 'CustomAudience',
    parameters: {
      'audience_type': audienceType,
      'timestamp': DateTime.now().toIso8601String(),
    },
  );
}
```

### 3. Revenue Tracking

```dart
// Enhanced revenue tracking
static Future<void> trackRevenue({
  required double amount,
  required String currency,
  required String productId,
}) async {
  await _sdk!.trackRevenue(
    amount: amount,
    currency: currency,
    productId: productId,
    additionalData: {
      'payment_method': 'credit_card',
      'discount_applied': false,
    },
  );
}
```

## Troubleshooting

### Common Issues and Solutions

1. **Events not appearing in TikTok dashboard**
   - Verify Pixel ID is correct
   - Check internet connectivity
   - Ensure app has necessary permissions
   - Wait 24-48 hours for data to appear

2. **iOS App Tracking Transparency issues**
   - Ensure NSUserTrackingUsageDescription is set
   - Request permission before initializing pixel
   - Test on real device (not simulator)

3. **Duplicate events**
   - Implement debouncing for button clicks
   - Use unique event IDs
   - Check navigation flow for multiple calls

4. **Data privacy compliance**
   - Always hash sensitive data (email, phone)
   - Implement user consent flow
   - Provide opt-out mechanism

## Performance Optimization

### 1. Batch Events

```dart
// Queue events and send in batches
class EventQueue {
  static final List<Map<String, dynamic>> _queue = [];

  static void addEvent(String name, Map<String, dynamic> params) {
    _queue.add({'name': name, 'params': params});

    if (_queue.length >= 10) {
      flushEvents();
    }
  }

  static Future<void> flushEvents() async {
    for (var event in _queue) {
      await TikTokPixelManager.trackCustomEvent(
        eventName: event['name'],
        parameters: event['params'],
      );
    }
    _queue.clear();
  }
}
```

### 2. Conditional Loading

```dart
// Only load TikTok SDK for specific regions
static Future<void> conditionalInitialize() async {
  final userRegion = await getUserRegion();

  if (shouldLoadTikTok(userRegion)) {
    await initialize();
  }
}
```

## Compliance & Privacy

### GDPR Compliance

```dart
// Implement consent management
class ConsentManager {
  static Future<bool> hasConsent() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool('tiktok_consent') ?? false;
  }

  static Future<void> requestConsent() async {
    // Show consent dialog
    final consent = await showConsentDialog();

    if (consent) {
      await TikTokPixelManager.initialize();
    }
  }
}
```

### Data Retention

- TikTok retains event data for 1 year
- User identifiers retained for 13 months
- Configure data retention in TikTok Ads Manager

## Monitoring & Reporting

### Key Metrics to Track

1. **Event Volume**
   - Daily active users
   - Event frequency
   - Conversion rates

2. **Revenue Metrics**
   - Average order value
   - Revenue per user
   - Purchase frequency

3. **User Journey**
   - Search to booking rate
   - Cart abandonment rate
   - Payment success rate

### Dashboard Setup

1. Access TikTok Ads Manager
2. Navigate to **Reporting** → **Custom Reports**
3. Create reports for:
   - Event funnel analysis
   - Revenue tracking
   - User segmentation

## Appendix: Event Reference

| Event Name | When to Fire | Required Parameters |
|------------|--------------|-------------------|
| Search | User searches for trips | query, departure_date |
| ViewContent | User views trip details | content_id, price |
| AddToCart | User selects seats | value, quantity |
| InitiateCheckout | User starts checkout | value, content_id |
| AddPaymentInfo | User adds payment info | value |
| CompletePayment | Payment successful | value, content_id, currency |
| Subscribe | User subscribes to alerts | predicted_ltv |

## Support & Resources

- TikTok Business Help Center: https://ads.tiktok.com/help/
- Flutter Package Documentation: https://pub.dev/packages/tiktok_events_sdk
- TikTok Pixel Helper Chrome Extension
- Developer Support: developers@tiktok.com

---

*Last Updated: December 2024*
*Version: 1.0*