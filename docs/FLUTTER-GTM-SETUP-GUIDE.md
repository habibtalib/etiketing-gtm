# Flutter Mobile App - Google Tag Manager Setup Guide

Complete guide to implement Google Tag Manager (GTM) in Flutter mobile app for ETiketing.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [GTM Container Setup](#gtm-container-setup)
3. [Flutter Package Installation](#flutter-package-installation)
4. [Android Configuration](#android-configuration)
5. [iOS Configuration](#ios-configuration)
6. [Implementation Code](#implementation-code)
7. [Tracking Events](#tracking-events)
8. [E-commerce Tracking](#e-commerce-tracking)
9. [Testing & Debugging](#testing--debugging)
10. [Publishing Container](#publishing-container)

---

## Prerequisites

### Required Accounts
- ✅ Google Tag Manager account
- ✅ Google Analytics 4 property (G-MX6W0JTQFE)
- ✅ Apple Developer account (for iOS)
- ✅ Google Play Console account (for Android)

### Development Environment
- Flutter SDK 3.0+
- Android Studio / Xcode
- Physical device or emulator for testing

---

## GTM Container Setup

### Step 1: Create Mobile Container

1. Go to: https://tagmanager.google.com/
2. Click **Create Container**
3. Configure:
   - **Container name:** `ETiketing - Mobile App`
   - **Target platform:** Select based on your needs:
     - **iOS** (for iOS only)
     - **Android** (for Android only)
     - **iOS and Android** (recommended - single container for both)
4. Click **Create**
5. **Save Container IDs:**
   - Android: `GTM-XXXXXX`
   - iOS: `GTM-YYYYYY`
   - Or single ID if using combined container

### Step 2: Download Container Files

After creating container, GTM provides default container files:

**For Android:**
1. Download: `GTM-XXXXXX.json`
2. Save for later (will place in Android assets)

**For iOS:**
1. Download: `GTM-YYYYYY.json`
2. Save for later (will place in iOS bundle)

---

## Flutter Package Installation

### Step 1: Add Dependencies

Add to `pubspec.yaml`:

```yaml
dependencies:
  # Official Google Tag Manager package
  google_tag_manager: ^0.2.0

  # Firebase packages (required for GTM)
  firebase_core: ^2.24.0
  firebase_analytics: ^10.7.4

  # Optional: For easier event tracking
  flutter_gtm: ^0.1.0  # Community package with simpler API
```

### Step 2: Install Packages

```bash
flutter pub get
```

---

## Android Configuration

### Step 1: Add Container JSON

Place your GTM container file in Android assets:

```
android/app/src/main/assets/containers/GTM-XXXXXX.json
```

Create the `containers` folder if it doesn't exist.

### Step 2: Update AndroidManifest.xml

Add permissions in `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest>
    <!-- Internet permission -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application>
        <!-- Your existing config -->

        <!-- Google Services -->
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
    </application>
</manifest>
```

### Step 3: Add google-services.json

1. Go to Firebase Console: https://console.firebase.google.com/
2. Create/select project
3. Add Android app
4. Download `google-services.json`
5. Place in: `android/app/google-services.json`

### Step 4: Update build.gradle

**Project-level** (`android/build.gradle`):

```gradle
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

**App-level** (`android/app/build.gradle`):

```gradle
apply plugin: 'com.google.gms.google-services'

dependencies {
    implementation 'com.google.android.gms:play-services-tagmanager:18.0.4'
}
```

---

## iOS Configuration

### Step 1: Add Container JSON

1. Open Xcode
2. Right-click on `Runner` folder
3. Select **Add Files to "Runner"**
4. Add your `GTM-YYYYYY.json` file
5. Ensure **Copy items if needed** is checked
6. Ensure file is added to **Runner** target

### Step 2: Update Info.plist

Add to `ios/Runner/Info.plist`:

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

<!-- Firebase configuration -->
<key>FirebaseAppDelegateProxyEnabled</key>
<false/>
```

### Step 3: Add GoogleService-Info.plist

1. Go to Firebase Console
2. Add iOS app
3. Download `GoogleService-Info.plist`
4. Add to Xcode (drag to Runner folder)
5. Ensure added to Runner target

### Step 4: Update Podfile

In `ios/Podfile`:

```ruby
platform :ios, '12.0'

target 'Runner' do
  use_frameworks!
  use_modular_headers!

  # Add these pods
  pod 'GoogleTagManager', '~> 7.4.0'
  pod 'Firebase/Analytics'

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end
```

Run:
```bash
cd ios
pod install
```

---

## Implementation Code

### Step 1: Initialize GTM

Create `lib/services/gtm_service.dart`:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_analytics/firebase_analytics.dart';
import 'dart:io' show Platform;

class GTMService {
  static GTMService? _instance;
  static GTMService get instance => _instance ??= GTMService._();

  GTMService._();

  late FirebaseAnalytics _analytics;
  String? _sessionId;

  // Container IDs
  static const String _androidContainerId = 'GTM-XXXXXX';
  static const String _iosContainerId = 'GTM-YYYYYY';

  // Get platform-specific container ID
  String get containerId {
    return Platform.isAndroid ? _androidContainerId : _iosContainerId;
  }

  /// Initialize GTM and Firebase
  Future<void> initialize() async {
    try {
      // Initialize Firebase
      await Firebase.initializeApp();
      _analytics = FirebaseAnalytics.instance;

      // Generate session ID (similar to web session_user cookie)
      _sessionId = DateTime.now().millisecondsSinceEpoch.toString();

      // Set user properties
      await _analytics.setUserId(id: _sessionId);
      await _analytics.setUserProperty(
        name: 'app_platform',
        value: Platform.isAndroid ? 'android' : 'ios',
      );

      print('GTM initialized with container: $containerId');
    } catch (e) {
      print('Error initializing GTM: $e');
    }
  }

  /// Push event to data layer
  Future<void> pushEvent(String eventName, Map<String, dynamic> parameters) async {
    try {
      // Log to Firebase Analytics (GTM will pick this up)
      await _analytics.logEvent(
        name: eventName,
        parameters: parameters,
      );

      print('Event pushed: $eventName with params: $parameters');
    } catch (e) {
      print('Error pushing event: $e');
    }
  }

  /// Push data to data layer (similar to dataLayer.push)
  Future<void> pushData(Map<String, dynamic> data) async {
    // For each key-value pair, set as user property or event
    for (var entry in data.entries) {
      if (entry.value is String || entry.value is int || entry.value is double) {
        await _analytics.setUserProperty(
          name: entry.key,
          value: entry.value.toString(),
        );
      }
    }
  }
}
```

### Step 2: Initialize in main.dart

```dart
import 'package:flutter/material.dart';
import 'services/gtm_service.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize GTM
  await GTMService.instance.initialize();

  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'ETiketing',
      theme: ThemeData(primarySwatch: Colors.orange),
      home: SearchPage(),
      navigatorObservers: [
        // Track screen views automatically
        GTMNavigatorObserver(),
      ],
    );
  }
}
```

### Step 3: Create Navigator Observer

```dart
import 'package:flutter/material.dart';
import 'gtm_service.dart';

class GTMNavigatorObserver extends NavigatorObserver {
  @override
  void didPush(Route<dynamic> route, Route<dynamic>? previousRoute) {
    super.didPush(route, previousRoute);
    _trackScreen(route);
  }

  @override
  void didPop(Route<dynamic> route, Route<dynamic>? previousRoute) {
    super.didPop(route, previousRoute);
    if (previousRoute != null) {
      _trackScreen(previousRoute);
    }
  }

  void _trackScreen(Route<dynamic> route) {
    final String? screenName = route.settings.name;
    if (screenName != null) {
      GTMService.instance.pushEvent('screen_view', {
        'screen_name': screenName,
        'screen_class': route.runtimeType.toString(),
      });
    }
  }
}
```

---

## Tracking Events

### Stage 1: Search Page

```dart
class SearchPage extends StatelessWidget {
  final _fromController = TextEditingController();
  final _toController = TextEditingController();
  final _dateController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    // Track page view
    GTMService.instance.pushEvent('booking_step', {
      'step': 1,
      'step_name': 'search_form',
      'page_type': 'landing',
    });

    return Scaffold(
      body: Column(
        children: [
          // From field
          TextField(
            controller: _fromController,
            decoration: InputDecoration(labelText: 'From'),
          ),

          // To field
          TextField(
            controller: _toController,
            decoration: InputDecoration(labelText: 'To'),
          ),

          // Date picker
          TextField(
            controller: _dateController,
            decoration: InputDecoration(labelText: 'Departure Date'),
          ),

          // Search button
          ElevatedButton(
            onPressed: () => _performSearch(context),
            child: Text('Search Trips'),
          ),
        ],
      ),
    );
  }

  void _performSearch(BuildContext context) {
    // Track search event
    GTMService.instance.pushEvent('search_initiated', {
      'route_from': _fromController.text,
      'route_to': _toController.text,
      'depart_date': _dateController.text,
      'trip_type': 'one_way',
    });

    // Navigate to trip list
    Navigator.pushNamed(
      context,
      '/trip-list',
      arguments: {
        'from': _fromController.text,
        'to': _toController.text,
        'date': _dateController.text,
      },
    );
  }
}
```

### Stage 2: Trip List

```dart
class TripListPage extends StatelessWidget {
  final List<Trip> trips;

  @override
  Widget build(BuildContext context) {
    // Track page view
    GTMService.instance.pushEvent('booking_step', {
      'step': 2,
      'step_name': 'trip_list',
      'page_type': 'seatview',
      'available_trips': trips.length,
    });

    return Scaffold(
      body: ListView.builder(
        itemCount: trips.length,
        itemBuilder: (context, index) {
          final trip = trips[index];
          return TripCard(
            trip: trip,
            onTap: () => _selectTrip(context, trip),
          );
        },
      ),
    );
  }

  void _selectTrip(BuildContext context, Trip trip) {
    // Track trip selection
    GTMService.instance.pushEvent('trip_selected', {
      'trip_id': trip.id,
      'operator': trip.operatorName,
      'price': trip.price,
      'departure_time': trip.departureTime,
    });

    Navigator.pushNamed(
      context,
      '/seat-selection',
      arguments: trip,
    );
  }
}
```

### Stage 3: Seat Selection & Booking

```dart
class SeatSelectionPage extends StatelessWidget {
  final Trip trip;
  final List<String> selectedSeats = [];

  void _proceedToBooking(BuildContext context) {
    final totalAmount = selectedSeats.length * trip.price;

    // Track booking step with e-commerce data
    GTMService.instance.pushEvent('booking_step', {
      'step': 3,
      'step_name': 'seat_selection',
      'page_type': 'seatbooking',
      'ecommerce': {
        'checkout': {
          'actionField': {'step': 3},
          'products': [
            {
              'name': '${trip.from} to ${trip.to}',
              'id': trip.id,
              'price': trip.price,
              'brand': trip.operatorName,
              'category': 'Bus Ticket',
              'variant': selectedSeats.join(','),
              'quantity': selectedSeats.length,
            }
          ],
        },
      },
      'booking_details': {
        'route_from': trip.from,
        'route_to': trip.to,
        'depart_date': trip.date,
        'depart_time': trip.time,
        'operator': trip.operatorName,
        'trip_no': trip.id,
        'seats': selectedSeats.join(','),
        'seat_count': selectedSeats.length,
        'total_amount': totalAmount,
      },
    });

    // Track checkout begin
    GTMService.instance.pushEvent('begin_checkout', {
      'value': totalAmount,
      'currency': 'MYR',
      'items': [
        {
          'item_id': trip.id,
          'item_name': '${trip.from} to ${trip.to}',
          'item_category': 'Bus Ticket',
          'item_brand': trip.operatorName,
          'price': trip.price,
          'quantity': selectedSeats.length,
        }
      ],
    });

    Navigator.pushNamed(context, '/payment');
  }
}
```

### Stage 4: Payment Success

```dart
class PaymentSuccessPage extends StatelessWidget {
  final Booking booking;

  @override
  Widget build(BuildContext context) {
    // Track purchase event
    GTMService.instance.pushEvent('purchase', {
      'transaction_id': booking.confirmationNumber,
      'value': booking.totalAmount,
      'currency': 'MYR',
      'tax': 0,
      'shipping': 0,
      'items': [
        {
          'item_id': booking.tripId,
          'item_name': '${booking.from} to ${booking.to}',
          'item_category': 'Bus Ticket',
          'item_brand': booking.operator,
          'price': booking.pricePerSeat,
          'quantity': booking.seatCount,
        }
      ],
    });

    // Also push transaction details
    GTMService.instance.pushData({
      'booking_no': booking.confirmationNumber,
      'customer_email': booking.customerEmail,
      'route_from': booking.from,
      'route_to': booking.to,
      'operator': booking.operator,
      'total_amount': booking.totalAmount,
    });

    return Scaffold(
      body: Center(
        child: Column(
          children: [
            Icon(Icons.check_circle, color: Colors.green, size: 100),
            Text('Payment Successful!'),
            Text('Booking No: ${booking.confirmationNumber}'),
            ElevatedButton(
              onPressed: () => _downloadTicket(booking),
              child: Text('Download Ticket'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## E-commerce Tracking

### Product Data Structure

For consistency with web tracking, use this structure:

```dart
class ProductData {
  final String name;      // Route name: "Shah Alam to Depo Mutiara"
  final String id;        // Trip ID: "7X"
  final double price;     // Price: 170.00
  final String brand;     // Operator: "Mutiara Luxe"
  final String category;  // Always: "Bus Ticket"
  final String variant;   // Seat numbers: "2B,3B"
  final int quantity;     // Number of seats

  Map<String, dynamic> toJson() => {
    'name': name,
    'id': id,
    'price': price,
    'brand': brand,
    'category': category,
    'variant': variant,
    'quantity': quantity,
  };
}
```

### Enhanced E-commerce Events

```dart
class EcommerceTracking {
  static final GTMService _gtm = GTMService.instance;

  // View item list (trip search results)
  static void trackViewItemList(List<Trip> trips, String listName) {
    _gtm.pushEvent('view_item_list', {
      'item_list_name': listName,
      'items': trips.map((trip) => {
        'item_id': trip.id,
        'item_name': '${trip.from} to ${trip.to}',
        'item_category': 'Bus Ticket',
        'item_brand': trip.operator,
        'price': trip.price,
      }).toList(),
    });
  }

  // Select item (trip selection)
  static void trackSelectItem(Trip trip) {
    _gtm.pushEvent('select_item', {
      'item_list_name': 'Bus Trips',
      'items': [{
        'item_id': trip.id,
        'item_name': '${trip.from} to ${trip.to}',
        'item_category': 'Bus Ticket',
        'item_brand': trip.operator,
        'price': trip.price,
      }],
    });
  }

  // Add to cart (seat selection)
  static void trackAddToCart(Trip trip, List<String> seats) {
    _gtm.pushEvent('add_to_cart', {
      'currency': 'MYR',
      'value': trip.price * seats.length,
      'items': [{
        'item_id': trip.id,
        'item_name': '${trip.from} to ${trip.to}',
        'item_category': 'Bus Ticket',
        'item_brand': trip.operator,
        'price': trip.price,
        'quantity': seats.length,
      }],
    });
  }

  // Begin checkout
  static void trackBeginCheckout(Booking booking) {
    _gtm.pushEvent('begin_checkout', {
      'currency': 'MYR',
      'value': booking.totalAmount,
      'coupon': booking.promoCode ?? '',
      'items': [{
        'item_id': booking.tripId,
        'item_name': '${booking.from} to ${booking.to}',
        'item_category': 'Bus Ticket',
        'item_brand': booking.operator,
        'price': booking.pricePerSeat,
        'quantity': booking.seatCount,
      }],
    });
  }

  // Purchase
  static void trackPurchase(Booking booking) {
    _gtm.pushEvent('purchase', {
      'transaction_id': booking.confirmationNumber,
      'value': booking.totalAmount,
      'tax': 0,
      'shipping': 0,
      'currency': 'MYR',
      'coupon': booking.promoCode ?? '',
      'items': [{
        'item_id': booking.tripId,
        'item_name': '${booking.from} to ${booking.to}',
        'item_category': 'Bus Ticket',
        'item_brand': booking.operator,
        'price': booking.pricePerSeat,
        'quantity': booking.seatCount,
      }],
    });
  }
}
```

---

## Testing & Debugging

### Enable Debug Mode

```dart
class GTMService {
  static const bool _debugMode = true; // Set to false in production

  Future<void> pushEvent(String eventName, Map<String, dynamic> parameters) async {
    if (_debugMode) {
      print('🔵 GTM Event: $eventName');
      print('📊 Parameters: ${jsonEncode(parameters)}');
    }

    await _analytics.logEvent(
      name: eventName,
      parameters: parameters,
    );
  }
}
```

### Debug View in Firebase

1. Enable debug mode on device:

**Android:**
```bash
adb shell setprop debug.firebase.analytics.app com.yourcompany.etiketing
```

**iOS:**
Add to Xcode scheme:
```
-FIRDebugEnabled
```

2. Go to Firebase Console → Analytics → DebugView
3. Select your device
4. Watch events in real-time

### GTM Preview Mode for Mobile

1. In GTM Console, click **Preview**
2. You'll get a preview URL like:
   ```
   https://tagmanager.google.com/auth/preview#/XXX
   ```
3. Generate QR code from this URL
4. In your app, add QR scanner to read preview URL
5. Enable preview mode in app:

```dart
class GTMDebugHelper {
  static void enablePreview(String previewUrl) {
    // Parse preview parameters from URL
    final uri = Uri.parse(previewUrl);
    final previewId = uri.fragment;

    // Store preview ID
    SharedPreferences.getInstance().then((prefs) {
      prefs.setString('gtm_preview_id', previewId);
    });

    print('GTM Preview enabled: $previewId');
  }
}
```

---

## Publishing Container

### Step 1: Configure Tags in GTM

1. Go to GTM Console
2. Create tags for GA4:

**GA4 Configuration Tag:**
- Tag Type: Google Analytics: GA4 Configuration
- Measurement ID: G-MX6W0JTQFE
- Trigger: All Pages (Initialization)

**GA4 Event Tags:**
Create tags for each event:
- search_initiated
- trip_selected
- begin_checkout
- purchase
- etc.

### Step 2: Test Container

1. Click **Preview** in GTM
2. Test all events in app
3. Verify in GA4 Real-Time reports

### Step 3: Publish

1. Click **Submit** in GTM
2. Add version name: "Initial mobile app tracking v1.0"
3. Click **Publish**

### Step 4: Update Container in App (if needed)

If you update container configuration:

**Android:**
1. Download new container JSON from GTM
2. Replace in: `android/app/src/main/assets/containers/GTM-XXXXXX.json`
3. Rebuild app

**iOS:**
1. Download new container JSON from GTM
2. Replace in Xcode project
3. Rebuild app

---

## Best Practices

### 1. Session Management

Similar to web cookies, maintain session:

```dart
class SessionManager {
  static String? _sessionId;

  static String get sessionId {
    _sessionId ??= DateTime.now().millisecondsSinceEpoch.toString();
    return _sessionId!;
  }

  static void resetSession() {
    _sessionId = null;
  }
}
```

### 2. Offline Support

Handle offline events:

```dart
class OfflineEventQueue {
  static final List<Map<String, dynamic>> _queue = [];

  static void addEvent(String eventName, Map<String, dynamic> params) {
    _queue.add({
      'event': eventName,
      'params': params,
      'timestamp': DateTime.now().toIso8601String(),
    });
  }

  static Future<void> flush() async {
    if (await _isOnline()) {
      for (final event in _queue) {
        await GTMService.instance.pushEvent(
          event['event'],
          event['params'],
        );
      }
      _queue.clear();
    }
  }

  static Future<bool> _isOnline() async {
    // Check connectivity
    return true;
  }
}
```

### 3. User Properties

Set user properties for segmentation:

```dart
void setUserProperties(User user) {
  GTMService.instance.pushData({
    'user_type': user.isGuest ? 'guest' : 'registered',
    'user_id': user.id,
    'user_email': user.email,
    'app_version': '1.0.0',
    'os_version': Platform.operatingSystemVersion,
  });
}
```

---

## Common Issues & Solutions

### Issue: Events not appearing in GA4

**Solution:**
1. Check Measurement ID is correct
2. Verify Firebase is initialized
3. Check network connectivity
4. Enable debug mode to see events

### Issue: Container not loading

**Solution:**
1. Verify container JSON is in correct location
2. Check file naming matches container ID
3. Ensure Firebase configuration is complete

### Issue: iOS build fails

**Solution:**
1. Run `pod install` in ios folder
2. Clean build: `flutter clean`
3. Update iOS deployment target to 12.0+

### Issue: Duplicate events

**Solution:**
1. Check navigation observers aren't duplicated
2. Ensure events aren't fired in build() method
3. Use debouncing for rapid user actions

---

## Migration from Web to Mobile

### Key Differences

| Web | Mobile |
|-----|--------|
| `dataLayer.push()` | `GTMService.pushEvent()` |
| Cookie: `session_user` | `SessionManager.sessionId` |
| `window.location` | Navigator routes |
| Page views | Screen views |
| Click events | Tap gestures |

### Consistent Event Names

Use same event names as web for unified reporting:
- `search_initiated`
- `trip_selected`
- `begin_checkout`
- `purchase`
- `payment_failed`

### Data Structure Alignment

Maintain same data structure:
```dart
// Mobile (Flutter)
GTMService.instance.pushEvent('purchase', {
  'transaction_id': booking.confirmationNumber,
  'value': booking.totalAmount,
  'currency': 'MYR',
  // ... same as web
});
```

---

## Summary

1. **Create mobile GTM container** (iOS/Android)
2. **Add Firebase & GTM packages** to Flutter
3. **Configure native platforms** (Android/iOS)
4. **Initialize GTM** in main.dart
5. **Track events** at each booking stage
6. **Test** with Preview mode & DebugView
7. **Publish** container when ready

**Total implementation time:** 4-6 hours
**Testing time:** 2-3 hours per platform

---

## Resources

- [Firebase Flutter Setup](https://firebase.google.com/docs/flutter/setup)
- [Google Tag Manager for Mobile](https://developers.google.com/tag-platform/tag-manager/ios/v5)
- [Flutter GTM Package](https://pub.dev/packages/google_tag_manager)
- [GA4 Event Reference](https://developers.google.com/analytics/devguides/collection/ga4/reference/events)

---

**Ready to implement GTM in your Flutter app!** This setup ensures consistent tracking across web and mobile platforms with unified reporting in GA4.