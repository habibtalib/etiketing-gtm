# Facebook Pixel Implementation Guide for Flutter Mobile App

## Overview
This guide provides complete implementation instructions for integrating Facebook Pixel (Meta Pixel) tracking in your Flutter mobile application for the ETiketing booking system.

## Prerequisites

1. **Facebook Business Account**
   - Create at: https://business.facebook.com/
   - Access to Meta Business Suite

2. **Facebook App ID**
   - Create app at: https://developers.facebook.com/
   - App Type: Business
   - Platform: iOS and Android

3. **Facebook Pixel ID**
   - Navigate to Events Manager → Data Sources → Pixels
   - Create new Pixel or copy existing ID
   - Format: 15-16 digit number (e.g., `1234567890123456`)

4. **Flutter Environment**
   - Flutter SDK 3.0+
   - Dart 2.17+
   - iOS 11.0+ / Android API 21+

## Step 1: Install Facebook SDK

### Add Dependencies

Update `pubspec.yaml`:

```yaml
dependencies:
  facebook_app_events: ^0.19.0
  flutter_facebook_auth: ^6.0.3  # Optional, for login
  app_tracking_transparency: ^2.0.4  # For iOS 14.5+ ATT
```

Install packages:
```bash
flutter pub get
```

## Step 2: Platform Configuration

### iOS Configuration

#### 1. Update Info.plist

Add to `ios/Runner/Info.plist`:

```xml
<!-- Facebook App ID -->
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>fb[YOUR_FACEBOOK_APP_ID]</string>
        </array>
    </dict>
</array>

<key>FacebookAppID</key>
<string>[YOUR_FACEBOOK_APP_ID]</string>

<key>FacebookClientToken</key>
<string>[YOUR_CLIENT_TOKEN]</string>

<key>FacebookDisplayName</key>
<string>ETiketing</string>

<key>FacebookAutoLogAppEventsEnabled</key>
<true/>

<key>FacebookAdvertiserIDCollectionEnabled</key>
<true/>

<!-- iOS 14+ App Tracking Transparency -->
<key>NSUserTrackingUsageDescription</key>
<string>This app will use your data to provide personalized ads and improve your experience</string>

<!-- LSApplicationQueriesSchemes for Facebook -->
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>fbapi</string>
    <string>fb-messenger-share-api</string>
</array>
```

#### 2. Update AppDelegate.swift

Edit `ios/Runner/AppDelegate.swift`:

```swift
import UIKit
import Flutter
import FBSDKCoreKit

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
    override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        // Facebook SDK initialization
        ApplicationDelegate.shared.application(
            application,
            didFinishLaunchingWithOptions: launchOptions
        )

        GeneratedPluginRegistrant.register(with: self)
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }

    override func application(
        _ app: UIApplication,
        open url: URL,
        options: [UIApplication.OpenURLOptionsKey : Any] = [:]
    ) -> Bool {
        ApplicationDelegate.shared.application(
            app,
            open: url,
            sourceApplication: options[UIApplication.OpenURLOptionsKey.sourceApplication] as? String,
            annotation: options[UIApplication.OpenURLOptionsKey.annotation]
        )
    }
}
```

### Android Configuration

#### 1. Update AndroidManifest.xml

Add to `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Permissions -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ADVERTISER_ID"/>

    <application>
        <!-- Facebook App ID -->
        <meta-data
            android:name="com.facebook.sdk.ApplicationId"
            android:value="@string/facebook_app_id"/>

        <!-- Facebook Client Token -->
        <meta-data
            android:name="com.facebook.sdk.ClientToken"
            android:value="@string/facebook_client_token"/>

        <!-- Facebook Auto Log App Events -->
        <meta-data
            android:name="com.facebook.sdk.AutoLogAppEventsEnabled"
            android:value="true"/>

        <!-- Facebook Advertiser ID Collection -->
        <meta-data
            android:name="com.facebook.sdk.AdvertiserIDCollectionEnabled"
            android:value="true"/>

        <!-- Facebook Activity -->
        <activity
            android:name="com.facebook.FacebookActivity"
            android:configChanges="keyboard|keyboardHidden|screenLayout|screenSize|orientation"
            android:label="@string/app_name" />

        <activity
            android:name="com.facebook.CustomTabActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="@string/fb_login_protocol_scheme" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

#### 2. Create strings.xml

Create `android/app/src/main/res/values/strings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">ETiketing</string>
    <string name="facebook_app_id">YOUR_FACEBOOK_APP_ID</string>
    <string name="facebook_client_token">YOUR_CLIENT_TOKEN</string>
    <string name="fb_login_protocol_scheme">fbYOUR_FACEBOOK_APP_ID</string>
</resources>
```

## Step 3: Create Facebook Pixel Manager

### Main Manager Class

Create `lib/services/facebook_pixel_manager.dart`:

```dart
import 'package:facebook_app_events/facebook_app_events.dart';
import 'package:app_tracking_transparency/app_tracking_transparency.dart';
import 'dart:io';
import 'dart:convert';
import 'package:crypto/crypto.dart';

class FacebookPixelManager {
  static final FacebookAppEvents _facebookAppEvents = FacebookAppEvents();
  static bool _isInitialized = false;
  static const bool DEBUG_MODE = true; // Set to false in production

  // Initialize Facebook Pixel
  static Future<void> initialize() async {
    if (_isInitialized) return;

    try {
      // Request tracking permission on iOS
      if (Platform.isIOS) {
        await _requestTrackingPermission();
      }

      // Set advertiser tracking
      await _facebookAppEvents.setAdvertiserTracking(enabled: true);

      // Enable auto log app events
      await _facebookAppEvents.setAutoLogAppEvents(enabled: true);

      // Set user ID if available
      await _setUserIdentification();

      _isInitialized = true;

      if (DEBUG_MODE) {
        print('Facebook Pixel initialized successfully');
        await _facebookAppEvents.logEvent(
          name: 'fb_mobile_app_open',
          parameters: {'source': 'flutter_init'},
        );
      }
    } catch (e) {
      print('Facebook Pixel initialization error: $e');
    }
  }

  // Request iOS tracking permission
  static Future<void> _requestTrackingPermission() async {
    try {
      final TrackingStatus status =
          await AppTrackingTransparency.requestTrackingAuthorization();

      if (status == TrackingStatus.authorized) {
        await _facebookAppEvents.setAdvertiserTracking(enabled: true);
      } else {
        await _facebookAppEvents.setAdvertiserTracking(enabled: false);
      }

      if (DEBUG_MODE) {
        print('Tracking authorization status: $status');
      }
    } catch (e) {
      print('Error requesting tracking permission: $e');
    }
  }

  // Set user identification
  static Future<void> _setUserIdentification() async {
    try {
      // Get user data from your app storage
      final userEmail = await _getUserEmail();
      final userPhone = await _getUserPhone();
      final userId = await _getUserId();

      if (userId != null) {
        await _facebookAppEvents.setUserID(userId);
      }

      // Set user data (hashed)
      if (userEmail != null) {
        await _facebookAppEvents.setUserData(
          email: _hashValue(userEmail),
          phone: userPhone != null ? _hashValue(userPhone) : null,
        );
      }
    } catch (e) {
      print('Error setting user identification: $e');
    }
  }

  // Hash sensitive data for privacy
  static String _hashValue(String value) {
    var bytes = utf8.encode(value.toLowerCase().trim());
    var digest = sha256.convert(bytes);
    return digest.toString();
  }

  // Placeholder methods - implement with your user service
  static Future<String?> _getUserEmail() async => null;
  static Future<String?> _getUserPhone() async => null;
  static Future<String?> _getUserId() async => null;
}
```

## Step 4: Implement Tracking Events

### Add Event Methods

Add to `facebook_pixel_manager.dart`:

```dart
class FacebookPixelManager {
  // ... previous code ...

  // Track search event
  static Future<void> trackSearch({
    required String from,
    required String to,
    required String departDate,
    String? returnDate,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_search',
        parameters: {
          'fb_content_type': 'bus_ticket',
          'fb_search_string': '$from to $to',
          'departure_date': departDate,
          'return_date': returnDate ?? '',
        },
      );

      if (DEBUG_MODE) {
        print('FB Event: Search | From: $from, To: $to');
      }
    } catch (e) {
      print('Error tracking search: $e');
    }
  }

  // Track view content (trip details)
  static Future<void> trackViewContent({
    required String tripId,
    required String operatorName,
    required double price,
    required String currency,
    required String from,
    required String to,
    required String departDate,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_content_view',
        parameters: {
          'fb_content_id': tripId,
          'fb_content_type': 'bus_trip',
          'fb_content': '$operatorName: $from - $to',
          'fb_currency': currency,
          'value': price,
        },
        valueToSum: price,
      );

      if (DEBUG_MODE) {
        print('FB Event: ViewContent | Trip: $tripId, Price: $price');
      }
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
    required String from,
    required String to,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_add_to_cart',
        parameters: {
          'fb_content_id': tripId,
          'fb_content_type': 'bus_seat',
          'fb_content': 'Seats: ${seatNumbers.join(", ")}',
          'fb_currency': currency,
          'fb_num_items': quantity,
          'route': '$from - $to',
        },
        valueToSum: totalAmount,
      );

      if (DEBUG_MODE) {
        print('FB Event: AddToCart | Seats: ${seatNumbers.length}, Amount: $totalAmount');
      }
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
    required String from,
    required String to,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_initiated_checkout',
        parameters: {
          'fb_content_id': bookingId,
          'fb_content_type': 'bus_booking',
          'fb_num_items': quantity,
          'fb_currency': currency,
          'fb_payment_info_available': '1',
          'route': '$from - $to',
        },
        valueToSum: totalAmount,
      );

      if (DEBUG_MODE) {
        print('FB Event: InitiateCheckout | Booking: $bookingId, Amount: $totalAmount');
      }
    } catch (e) {
      print('Error tracking initiate checkout: $e');
    }
  }

  // Track add payment info
  static Future<void> trackAddPaymentInfo({
    required String bookingId,
    required double totalAmount,
    required String currency,
    required String paymentMethod,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_add_payment_info',
        parameters: {
          'fb_content_id': bookingId,
          'fb_currency': currency,
          'fb_success': '1',
          'payment_method': paymentMethod,
        },
        valueToSum: totalAmount,
      );

      if (DEBUG_MODE) {
        print('FB Event: AddPaymentInfo | Method: $paymentMethod');
      }
    } catch (e) {
      print('Error tracking add payment info: $e');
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
    required String departDate,
  }) async {
    try {
      await _facebookAppEvents.logPurchase(
        amount: totalAmount,
        currency: currency,
        parameters: {
          'fb_content_id': bookingNo,
          'fb_content_type': 'bus_ticket',
          'fb_num_items': seatCount,
          'fb_content': '$operatorName: $from - $to',
          'departure_date': departDate,
          'customer_segment': 'mobile_app',
        },
      );

      if (DEBUG_MODE) {
        print('FB Event: Purchase | Booking: $bookingNo, Amount: $totalAmount $currency');
      }
    } catch (e) {
      print('Error tracking purchase: $e');
    }
  }

  // Track custom events
  static Future<void> trackCustomEvent({
    required String eventName,
    Map<String, dynamic>? parameters,
    double? valueToSum,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: eventName,
        parameters: parameters,
        valueToSum: valueToSum,
      );

      if (DEBUG_MODE) {
        print('FB Custom Event: $eventName | Params: $parameters');
      }
    } catch (e) {
      print('Error tracking custom event: $e');
    }
  }

  // Track app rating
  static Future<void> trackRating({
    required double rating,
    required String contentType,
    required String contentId,
    required int maxRating,
  }) async {
    try {
      await _facebookAppEvents.logEvent(
        name: 'fb_mobile_rate',
        parameters: {
          'fb_content_type': contentType,
          'fb_content_id': contentId,
          'fb_max_rating_value': maxRating,
          'rating_value': rating,
        },
        valueToSum: rating,
      );
    } catch (e) {
      print('Error tracking rating: $e');
    }
  }
}
```

## Step 5: Integration with App Screens

### 1. Main App Initialization

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'services/facebook_pixel_manager.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize Facebook Pixel
  await FacebookPixelManager.initialize();

  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'ETiketing',
      home: SearchPage(),
    );
  }
}
```

### 2. Search Screen Integration

```dart
import 'package:flutter/material.dart';
import '../services/facebook_pixel_manager.dart';

class SearchPage extends StatefulWidget {
  @override
  _SearchPageState createState() => _SearchPageState();
}

class _SearchPageState extends State<SearchPage> {
  final TextEditingController fromController = TextEditingController();
  final TextEditingController toController = TextEditingController();
  DateTime? selectedDate;

  void _handleSearch() async {
    final from = fromController.text;
    final to = toController.text;
    final departDate = selectedDate?.toIso8601String() ?? '';

    // Track search event
    await FacebookPixelManager.trackSearch(
      from: from,
      to: to,
      departDate: departDate,
    );

    // Navigate to trip list
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => TripListPage(
          from: from,
          to: to,
          departDate: departDate,
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Search Bus')),
      body: Column(
        children: [
          TextField(
            controller: fromController,
            decoration: InputDecoration(labelText: 'From'),
          ),
          TextField(
            controller: toController,
            decoration: InputDecoration(labelText: 'To'),
          ),
          ElevatedButton(
            onPressed: _handleSearch,
            child: Text('Search'),
          ),
        ],
      ),
    );
  }
}
```

### 3. Trip List Integration

```dart
class TripListPage extends StatelessWidget {
  final List<Trip> trips;

  void _selectTrip(BuildContext context, Trip trip) async {
    // Track view content
    await FacebookPixelManager.trackViewContent(
      tripId: trip.id,
      operatorName: trip.operatorName,
      price: trip.price,
      currency: 'MYR',
      from: trip.origin,
      to: trip.destination,
      departDate: trip.departureTime,
    );

    // Navigate to seat selection
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => SeatSelectionPage(trip: trip),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Select Trip')),
      body: ListView.builder(
        itemCount: trips.length,
        itemBuilder: (context, index) {
          final trip = trips[index];
          return ListTile(
            title: Text('${trip.operatorName}'),
            subtitle: Text('${trip.origin} to ${trip.destination}'),
            trailing: Text('RM ${trip.price}'),
            onTap: () => _selectTrip(context, trip),
          );
        },
      ),
    );
  }
}
```

### 4. Seat Selection Integration

```dart
class SeatSelectionPage extends StatefulWidget {
  final Trip trip;

  SeatSelectionPage({required this.trip});

  @override
  _SeatSelectionPageState createState() => _SeatSelectionPageState();
}

class _SeatSelectionPageState extends State<SeatSelectionPage> {
  List<String> selectedSeats = [];

  void _confirmSeats() async {
    final totalAmount = selectedSeats.length * widget.trip.price;

    // Track add to cart
    await FacebookPixelManager.trackAddToCart(
      tripId: widget.trip.id,
      seatNumbers: selectedSeats,
      totalAmount: totalAmount,
      currency: 'MYR',
      quantity: selectedSeats.length,
      from: widget.trip.origin,
      to: widget.trip.destination,
    );

    // Navigate to booking form
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => BookingFormPage(
          trip: widget.trip,
          selectedSeats: selectedSeats,
          totalAmount: totalAmount,
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Select Seats')),
      body: Column(
        children: [
          // Seat grid UI
          Expanded(
            child: GridView.builder(
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 4,
              ),
              itemBuilder: (context, index) {
                // Seat selection logic
                return GestureDetector(
                  onTap: () {
                    setState(() {
                      // Toggle seat selection
                    });
                  },
                  child: Container(
                    // Seat UI
                  ),
                );
              },
            ),
          ),
          ElevatedButton(
            onPressed: selectedSeats.isNotEmpty ? _confirmSeats : null,
            child: Text('Confirm ${selectedSeats.length} Seats'),
          ),
        ],
      ),
    );
  }
}
```

### 5. Booking Form Integration

```dart
class BookingFormPage extends StatefulWidget {
  final Trip trip;
  final List<String> selectedSeats;
  final double totalAmount;

  BookingFormPage({
    required this.trip,
    required this.selectedSeats,
    required this.totalAmount,
  });

  @override
  _BookingFormPageState createState() => _BookingFormPageState();
}

class _BookingFormPageState extends State<BookingFormPage> {
  final _formKey = GlobalKey<FormState>();
  final TextEditingController emailController = TextEditingController();
  final TextEditingController phoneController = TextEditingController();
  String selectedPaymentMethod = 'credit_card';

  void _proceedToPayment() async {
    if (_formKey.currentState!.validate()) {
      final bookingId = 'BK${DateTime.now().millisecondsSinceEpoch}';

      // Track initiate checkout
      await FacebookPixelManager.trackInitiateCheckout(
        bookingId: bookingId,
        totalAmount: widget.totalAmount,
        currency: 'MYR',
        quantity: widget.selectedSeats.length,
        customerEmail: emailController.text,
        from: widget.trip.origin,
        to: widget.trip.destination,
      );

      // Track add payment info
      await FacebookPixelManager.trackAddPaymentInfo(
        bookingId: bookingId,
        totalAmount: widget.totalAmount,
        currency: 'MYR',
        paymentMethod: selectedPaymentMethod,
      );

      // Navigate to payment gateway
      Navigator.push(
        context,
        MaterialPageRoute(
          builder: (context) => PaymentPage(
            bookingId: bookingId,
            totalAmount: widget.totalAmount,
            customerEmail: emailController.text,
            trip: widget.trip,
            seats: widget.selectedSeats,
          ),
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Booking Details')),
      body: Form(
        key: _formKey,
        child: Column(
          children: [
            TextFormField(
              controller: emailController,
              decoration: InputDecoration(labelText: 'Email'),
              validator: (value) => value!.isEmpty ? 'Required' : null,
            ),
            TextFormField(
              controller: phoneController,
              decoration: InputDecoration(labelText: 'Phone'),
              validator: (value) => value!.isEmpty ? 'Required' : null,
            ),
            DropdownButton<String>(
              value: selectedPaymentMethod,
              items: [
                DropdownMenuItem(
                  value: 'credit_card',
                  child: Text('Credit Card'),
                ),
                DropdownMenuItem(
                  value: 'online_banking',
                  child: Text('Online Banking'),
                ),
              ],
              onChanged: (value) {
                setState(() {
                  selectedPaymentMethod = value!;
                });
              },
            ),
            ElevatedButton(
              onPressed: _proceedToPayment,
              child: Text('Pay RM ${widget.totalAmount}'),
            ),
          ],
        ),
      ),
    );
  }
}
```

### 6. Payment Success Integration

```dart
class PaymentSuccessPage extends StatefulWidget {
  final String bookingNo;
  final double totalAmount;
  final String customerEmail;
  final Trip trip;
  final List<String> seats;

  PaymentSuccessPage({
    required this.bookingNo,
    required this.totalAmount,
    required this.customerEmail,
    required this.trip,
    required this.seats,
  });

  @override
  _PaymentSuccessPageState createState() => _PaymentSuccessPageState();
}

class _PaymentSuccessPageState extends State<PaymentSuccessPage> {
  @override
  void initState() {
    super.initState();
    _trackPurchase();
  }

  void _trackPurchase() async {
    // Track successful purchase
    await FacebookPixelManager.trackPurchase(
      bookingNo: widget.bookingNo,
      totalAmount: widget.totalAmount,
      currency: 'MYR',
      customerEmail: widget.customerEmail,
      from: widget.trip.origin,
      to: widget.trip.destination,
      operatorName: widget.trip.operatorName,
      seatCount: widget.seats.length,
      departDate: widget.trip.departureTime,
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Payment Successful')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(Icons.check_circle, size: 100, color: Colors.green),
            Text('Payment Successful!'),
            Text('Booking No: ${widget.bookingNo}'),
            Text('Amount: RM ${widget.totalAmount}'),
            ElevatedButton(
              onPressed: () {
                Navigator.of(context).popUntil((route) => route.isFirst);
              },
              child: Text('Back to Home'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## Step 6: Testing & Debugging

### 1. Enable Debug Mode

```dart
class FacebookPixelManager {
  static const bool DEBUG_MODE = true; // Enable for testing

  static Future<void> enableDebugMode() async {
    if (DEBUG_MODE) {
      // Log all events to console
      await _facebookAppEvents.logEvent(
        name: 'debug_mode_enabled',
        parameters: {'timestamp': DateTime.now().toIso8601String()},
      );
    }
  }
}
```

### 2. Test with Facebook Events Manager

1. **Access Events Manager**
   - Go to https://business.facebook.com/events_manager
   - Select your Pixel

2. **Test Events Tool**
   - Click "Test Events" tab
   - Enter your test device ID:
     - iOS: Settings → Privacy → Advertising → Advertising ID
     - Android: Settings → Google → Ads → Advertising ID

3. **Monitor Real-time Events**
   - Events appear within 20 seconds
   - Check event parameters and values

### 3. Debug Output

```dart
// Add debug logging
static void _logDebug(String message) {
  if (DEBUG_MODE) {
    final timestamp = DateTime.now().toIso8601String();
    print('[$timestamp] Facebook Pixel: $message');
  }
}
```

## Step 7: Advanced Configuration

### 1. Custom Audiences

```dart
// Create custom audience based on user actions
static Future<void> createCustomAudience({
  required String audienceName,
  required Map<String, dynamic> criteria,
}) async {
  await _facebookAppEvents.logEvent(
    name: 'custom_audience_${audienceName.toLowerCase()}',
    parameters: criteria,
  );
}

// Example: High-value customers
await FacebookPixelManager.createCustomAudience(
  audienceName: 'high_value_customers',
  criteria: {
    'total_purchases': 5,
    'total_spent': 1000.0,
    'customer_segment': 'vip',
  },
);
```

### 2. Dynamic Product Ads

```dart
// Track for dynamic retargeting
static Future<void> trackForDynamicAds({
  required String productId,
  required String productCategory,
  required double price,
  required String availability,
}) async {
  await _facebookAppEvents.logEvent(
    name: 'ViewContent',
    parameters: {
      'content_ids': [productId],
      'content_type': 'product',
      'content_category': productCategory,
      'value': price,
      'currency': 'MYR',
      'availability': availability,
    },
    valueToSum: price,
  );
}
```

### 3. Conversion Optimization

```dart
// Track high-intent actions for conversion optimization
static Future<void> trackHighIntent({
  required String action,
  required Map<String, dynamic> details,
}) async {
  await _facebookAppEvents.logEvent(
    name: 'fb_mobile_complete_registration',
    parameters: {
      'fb_registration_method': action,
      ...details,
    },
  );
}
```

## Step 8: Privacy & Compliance

### 1. GDPR Compliance

```dart
class PrivacyManager {
  static const String CONSENT_KEY = 'facebook_tracking_consent';

  static Future<bool> hasConsent() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool(CONSENT_KEY) ?? false;
  }

  static Future<void> requestConsent(BuildContext context) async {
    final consent = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Privacy Notice'),
        content: Text(
          'We use Facebook Pixel to improve your experience and show '
          'relevant ads. Your data will be processed according to our '
          'privacy policy. Do you consent to this tracking?'
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.of(context).pop(false),
            child: Text('Decline'),
          ),
          TextButton(
            onPressed: () => Navigator.of(context).pop(true),
            child: Text('Accept'),
          ),
        ],
      ),
    );

    if (consent == true) {
      final prefs = await SharedPreferences.getInstance();
      await prefs.setBool(CONSENT_KEY, true);
      await FacebookPixelManager.initialize();
    }
  }

  static Future<void> revokeConsent() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool(CONSENT_KEY, false);

    // Disable tracking
    await FacebookPixelManager._facebookAppEvents.setAdvertiserTracking(
      enabled: false,
    );
  }
}
```

### 2. Data Minimization

```dart
// Only collect necessary data
static Future<void> trackMinimalData({
  required String eventName,
  required String eventId,
}) async {
  await _facebookAppEvents.logEvent(
    name: eventName,
    parameters: {
      'event_id': eventId,
      'timestamp': DateTime.now().millisecondsSinceEpoch,
    },
  );
}
```

## Step 9: Performance Optimization

### 1. Event Batching

```dart
class EventBatcher {
  static final List<Map<String, dynamic>> _eventQueue = [];
  static Timer? _batchTimer;

  static void queueEvent(String name, Map<String, dynamic> params) {
    _eventQueue.add({'name': name, 'params': params});

    // Batch events every 10 seconds or when queue reaches 10
    if (_eventQueue.length >= 10) {
      _flushEvents();
    } else if (_batchTimer == null) {
      _batchTimer = Timer(Duration(seconds: 10), _flushEvents);
    }
  }

  static void _flushEvents() {
    for (var event in _eventQueue) {
      FacebookPixelManager._facebookAppEvents.logEvent(
        name: event['name'],
        parameters: event['params'],
      );
    }
    _eventQueue.clear();
    _batchTimer?.cancel();
    _batchTimer = null;
  }
}
```

### 2. Conditional Loading

```dart
// Only initialize for specific conditions
static Future<void> conditionalInit() async {
  // Check network type
  final connectivityResult = await Connectivity().checkConnectivity();

  // Only initialize on WiFi or when user opts in
  if (connectivityResult == ConnectivityResult.wifi ||
      await PrivacyManager.hasConsent()) {
    await initialize();
  }
}
```

## Step 10: Monitoring & Analytics

### Key Metrics to Monitor

1. **Event Volume**
   - Daily/Weekly active users
   - Event frequency by type
   - Conversion funnel metrics

2. **Revenue Metrics**
   - Purchase value distribution
   - Average order value
   - Customer lifetime value

3. **Attribution**
   - Last-click attribution
   - View-through conversions
   - Cross-device tracking

### Facebook Analytics Dashboard

1. Access at: https://www.facebook.com/analytics
2. Create custom dashboards for:
   - User acquisition funnel
   - Revenue tracking
   - Retention analysis
   - Cohort analysis

## Troubleshooting

### Common Issues

1. **Events not appearing**
   - Verify App ID and Client Token
   - Check internet connectivity
   - Ensure tracking permission granted (iOS)
   - Wait 20-30 minutes for first events

2. **iOS ATT Issues**
   - Must request before initialization
   - Test on real device (not simulator)
   - Check Info.plist configuration

3. **Android Issues**
   - Verify strings.xml values
   - Check ProGuard rules
   - Ensure manifest permissions

4. **Duplicate Events**
   - Implement deduplication with event IDs
   - Check navigation stack for double calls
   - Use proper lifecycle methods

### Debug Checklist

- [ ] Facebook App ID configured correctly
- [ ] Client Token added to configuration
- [ ] Platform-specific setup completed
- [ ] ATT permission requested (iOS)
- [ ] Events appear in Test Events tool
- [ ] Parameters passed correctly
- [ ] User identification working
- [ ] Consent management implemented

## Resources

- Facebook SDK Documentation: https://developers.facebook.com/docs/app-events
- Flutter Package: https://pub.dev/packages/facebook_app_events
- Events Manager: https://business.facebook.com/events_manager
- Facebook Analytics: https://www.facebook.com/analytics
- Support: https://developers.facebook.com/support/

---

*Last Updated: December 2024*
*Version: 1.0*
*Facebook SDK Version: 0.19.0*