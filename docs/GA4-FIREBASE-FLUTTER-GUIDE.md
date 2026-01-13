# Firebase Google Analytics 4 (GA4) Implementation Guide for Flutter

## Overview
This guide provides complete implementation instructions for integrating Firebase Analytics (GA4) in your Flutter mobile application for the ETiketing booking system.

## Prerequisites

1. **Google Account**
   - Access to Firebase Console: https://console.firebase.google.com/
   - Access to Google Analytics: https://analytics.google.com/

2. **Firebase Project**
   - Create new project or use existing
   - Enable Google Analytics during setup
   - Link to GA4 property

3. **Flutter Environment**
   - Flutter SDK 3.0+
   - Dart 2.17+
   - iOS 12.0+ / Android API 21+

## Step 1: Firebase Project Setup

### 1. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create Project"
3. Name: "ETiketing-App"
4. Enable Google Analytics
5. Select or create GA4 property
6. Configure data sharing settings

### 2. Register Apps

#### iOS App Registration
1. Click "Add app" → iOS icon
2. Bundle ID: `com.etiketing.app`
3. App nickname: "ETiketing iOS"
4. Download `GoogleService-Info.plist`

#### Android App Registration
1. Click "Add app" → Android icon
2. Package name: `com.etiketing.app`
3. App nickname: "ETiketing Android"
4. SHA-1 certificate (for release)
5. Download `google-services.json`

## Step 2: Flutter SDK Installation

### Add Dependencies

Update `pubspec.yaml`:

```yaml
dependencies:
  # Firebase Core
  firebase_core: ^2.24.0

  # Firebase Analytics (GA4)
  firebase_analytics: ^10.7.1

  # Optional: Remote Config for A/B testing
  firebase_remote_config: ^4.3.6

  # Optional: Crashlytics for error tracking
  firebase_crashlytics: ^3.4.7
```

Install packages:
```bash
flutter pub get
```

## Step 3: Platform Configuration

### iOS Configuration

#### 1. Add GoogleService-Info.plist
- Place `GoogleService-Info.plist` in `ios/Runner/`
- In Xcode, right-click Runner → Add Files
- Select `GoogleService-Info.plist`
- Ensure "Copy items if needed" is checked

#### 2. Update Podfile

Edit `ios/Podfile`:

```ruby
platform :ios, '12.0'

# Add at the top
$FirebaseAnalyticsWithoutAdIdSupport = true  # Optional: Remove if using AdSupport

target 'Runner' do
  use_frameworks!
  use_modular_headers!

  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))

  # Firebase pods will be auto-added
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '12.0'
    end
  end
end
```

Run pod install:
```bash
cd ios && pod install
```

### Android Configuration

#### 1. Add google-services.json
Place `google-services.json` in `android/app/`

#### 2. Update build.gradle files

**Project-level** `android/build.gradle`:

```gradle
buildscript {
    dependencies {
        // Add Google Services plugin
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

**App-level** `android/app/build.gradle`:

```gradle
// At the top
apply plugin: 'com.android.application'
apply plugin: 'com.google.gms.google-services'

android {
    compileSdkVersion 33

    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 33
        multiDexEnabled true
    }
}

dependencies {
    // Firebase BOM
    implementation platform('com.google.firebase:firebase-bom:32.7.0')
    implementation 'com.google.firebase:firebase-analytics'
}
```

## Step 4: Initialize Firebase Analytics

### Create Analytics Manager

Create `lib/services/ga4_analytics_manager.dart`:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_analytics/firebase_analytics.dart';
import 'dart:convert';
import 'package:crypto/crypto.dart';

class GA4AnalyticsManager {
  static FirebaseAnalytics? _analytics;
  static FirebaseAnalyticsObserver? _observer;
  static bool _isInitialized = false;
  static const bool DEBUG_MODE = true; // Set to false in production

  // Initialize Firebase and GA4
  static Future<void> initialize() async {
    if (_isInitialized) return;

    try {
      // Initialize Firebase
      await Firebase.initializeApp();

      // Get Analytics instance
      _analytics = FirebaseAnalytics.instance;

      // Create observer for navigation tracking
      _observer = FirebaseAnalyticsObserver(analytics: _analytics!);

      // Set default parameters
      await _setDefaultParameters();

      // Enable debug mode (remove in production)
      if (DEBUG_MODE) {
        await _analytics!.setAnalyticsCollectionEnabled(true);
      }

      _isInitialized = true;

      // Log app open event
      await _analytics!.logAppOpen();

      if (DEBUG_MODE) {
        print('GA4 Analytics initialized successfully');
      }
    } catch (e) {
      print('GA4 initialization error: $e');
    }
  }

  // Get observer for navigation tracking
  static FirebaseAnalyticsObserver? getObserver() => _observer;

  // Set default parameters for all events
  static Future<void> _setDefaultParameters() async {
    await _analytics!.setDefaultEventParameters({
      'platform': 'flutter',
      'app_version': '1.0.0',
      'environment': DEBUG_MODE ? 'development' : 'production',
    });
  }

  // Set user properties
  static Future<void> setUserProperties({
    String? userId,
    String? userType,
    String? membershipLevel,
  }) async {
    if (!_isInitialized) await initialize();

    if (userId != null) {
      await _analytics!.setUserId(id: _hashUserId(userId));
    }

    if (userType != null) {
      await _analytics!.setUserProperty(name: 'user_type', value: userType);
    }

    if (membershipLevel != null) {
      await _analytics!.setUserProperty(
        name: 'membership_level',
        value: membershipLevel,
      );
    }
  }

  // Hash user ID for privacy
  static String _hashUserId(String userId) {
    var bytes = utf8.encode(userId);
    var digest = sha256.convert(bytes);
    return digest.toString().substring(0, 16); // First 16 chars
  }

  // Enable/disable analytics collection (for privacy)
  static Future<void> setAnalyticsEnabled(bool enabled) async {
    await _analytics?.setAnalyticsCollectionEnabled(enabled);
  }
}
```

## Step 5: Implement E-commerce Tracking

### Add E-commerce Event Methods

Add to `ga4_analytics_manager.dart`:

```dart
class GA4AnalyticsManager {
  // ... previous code ...

  // Track search event
  static Future<void> trackSearch({
    required String searchTerm,
    required String origin,
    required String destination,
    required String departDate,
    String? returnDate,
    int? numberOfPassengers,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logSearch(
      searchTerm: '$origin to $destination',
      numberOfNights: returnDate != null ? 1 : 0,
      numberOfPassengers: numberOfPassengers,
      origin: origin,
      destination: destination,
      startDate: departDate,
      endDate: returnDate,
    );

    if (DEBUG_MODE) {
      print('GA4 Event: search | $origin to $destination');
    }
  }

  // Track view item list (trip list)
  static Future<void> trackViewItemList({
    required List<Map<String, dynamic>> trips,
    required String listId,
    required String listName,
  }) async {
    if (!_isInitialized) await initialize();

    final items = trips.map((trip) => AnalyticsEventItem(
      itemId: trip['id'],
      itemName: trip['operator_name'],
      itemCategory: 'bus_trip',
      itemVariant: trip['bus_type'],
      price: trip['price'],
      currency: 'MYR',
      itemListId: listId,
      itemListName: listName,
    )).toList();

    await _analytics!.logViewItemList(
      itemListId: listId,
      itemListName: listName,
      items: items,
    );

    if (DEBUG_MODE) {
      print('GA4 Event: view_item_list | ${trips.length} trips');
    }
  }

  // Track select item (trip selection)
  static Future<void> trackSelectItem({
    required String tripId,
    required String operatorName,
    required double price,
    required String origin,
    required String destination,
    required String departTime,
    required String busType,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logSelectItem(
      itemListId: 'search_results',
      itemListName: '$origin to $destination',
      items: [
        AnalyticsEventItem(
          itemId: tripId,
          itemName: operatorName,
          itemCategory: 'bus_trip',
          itemVariant: busType,
          price: price,
          currency: 'MYR',
          itemBrand: operatorName,
          locationId: origin,
        ),
      ],
    );

    if (DEBUG_MODE) {
      print('GA4 Event: select_item | Trip: $tripId');
    }
  }

  // Track view item (trip details/seat selection)
  static Future<void> trackViewItem({
    required String tripId,
    required String operatorName,
    required double price,
    required String origin,
    required String destination,
    required String busType,
    required int availableSeats,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logViewItem(
      currency: 'MYR',
      value: price,
      items: [
        AnalyticsEventItem(
          itemId: tripId,
          itemName: '$operatorName: $origin - $destination',
          itemCategory: 'bus_trip',
          itemVariant: busType,
          price: price,
          currency: 'MYR',
          itemBrand: operatorName,
          quantity: availableSeats,
        ),
      ],
    );

    if (DEBUG_MODE) {
      print('GA4 Event: view_item | Trip: $tripId, Price: $price');
    }
  }

  // Track add to cart (seat selection)
  static Future<void> trackAddToCart({
    required String tripId,
    required String operatorName,
    required List<String> seatNumbers,
    required double pricePerSeat,
    required double totalValue,
    required String origin,
    required String destination,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logAddToCart(
      currency: 'MYR',
      value: totalValue,
      items: [
        AnalyticsEventItem(
          itemId: '$tripId-seats',
          itemName: 'Seats: ${seatNumbers.join(", ")}',
          itemCategory: 'bus_seat',
          itemVariant: operatorName,
          price: pricePerSeat,
          currency: 'MYR',
          quantity: seatNumbers.length,
          itemBrand: operatorName,
        ),
      ],
    );

    if (DEBUG_MODE) {
      print('GA4 Event: add_to_cart | Seats: ${seatNumbers.length}, Value: $totalValue');
    }
  }

  // Track begin checkout
  static Future<void> trackBeginCheckout({
    required String bookingId,
    required double totalValue,
    required int seatCount,
    required String tripId,
    required String operatorName,
    String? coupon,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logBeginCheckout(
      currency: 'MYR',
      value: totalValue,
      coupon: coupon,
      items: [
        AnalyticsEventItem(
          itemId: tripId,
          itemName: operatorName,
          itemCategory: 'bus_booking',
          price: totalValue / seatCount,
          quantity: seatCount,
          currency: 'MYR',
        ),
      ],
    );

    if (DEBUG_MODE) {
      print('GA4 Event: begin_checkout | Booking: $bookingId, Value: $totalValue');
    }
  }

  // Track add payment info
  static Future<void> trackAddPaymentInfo({
    required String bookingId,
    required double value,
    required String paymentType,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logAddPaymentInfo(
      currency: 'MYR',
      value: value,
      paymentType: paymentType,
    );

    if (DEBUG_MODE) {
      print('GA4 Event: add_payment_info | Method: $paymentType');
    }
  }

  // Track purchase (payment success)
  static Future<void> trackPurchase({
    required String transactionId,
    required double totalValue,
    required double tax,
    required String currency,
    required String paymentMethod,
    required List<Map<String, dynamic>> items,
    String? coupon,
  }) async {
    if (!_isInitialized) await initialize();

    final analyticsItems = items.map((item) => AnalyticsEventItem(
      itemId: item['trip_id'],
      itemName: item['operator_name'],
      itemCategory: 'bus_ticket',
      itemVariant: item['seat_numbers'],
      price: item['price'],
      quantity: item['quantity'],
      currency: currency,
      itemBrand: item['operator_name'],
    )).toList();

    await _analytics!.logPurchase(
      transactionId: transactionId,
      currency: currency,
      value: totalValue,
      tax: tax,
      coupon: coupon,
      items: analyticsItems,
    );

    // Also log custom purchase details
    await _analytics!.logEvent(
      name: 'purchase_details',
      parameters: {
        'transaction_id': transactionId,
        'payment_method': paymentMethod,
        'booking_type': 'bus_ticket',
        'total_seats': items.fold(0, (sum, item) => sum + (item['quantity'] as int)),
      },
    );

    if (DEBUG_MODE) {
      print('GA4 Event: purchase | Transaction: $transactionId, Value: $totalValue');
    }
  }

  // Track refund
  static Future<void> trackRefund({
    required String transactionId,
    required double value,
    required String currency,
    String? reason,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logRefund(
      transactionId: transactionId,
      currency: currency,
      value: value,
    );

    if (reason != null) {
      await _analytics!.logEvent(
        name: 'refund_reason',
        parameters: {
          'transaction_id': transactionId,
          'reason': reason,
        },
      );
    }

    if (DEBUG_MODE) {
      print('GA4 Event: refund | Transaction: $transactionId, Value: $value');
    }
  }

  // Track custom events
  static Future<void> trackCustomEvent({
    required String eventName,
    Map<String, Object?>? parameters,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logEvent(
      name: eventName,
      parameters: parameters,
    );

    if (DEBUG_MODE) {
      print('GA4 Custom Event: $eventName | Params: $parameters');
    }
  }

  // Track screen view (manual)
  static Future<void> trackScreenView({
    required String screenName,
    String? screenClass,
    Map<String, Object?>? parameters,
  }) async {
    if (!_isInitialized) await initialize();

    await _analytics!.logScreenView(
      screenName: screenName,
      screenClass: screenClass ?? screenName.replaceAll(' ', ''),
      parameters: parameters,
    );

    if (DEBUG_MODE) {
      print('GA4 Screen View: $screenName');
    }
  }
}
```

## Step 6: Integration with App Screens

### 1. Main App Setup

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:firebase_analytics/firebase_analytics.dart';
import 'services/ga4_analytics_manager.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize GA4 Analytics
  await GA4AnalyticsManager.initialize();

  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'ETiketing',

      // Add navigation observer for automatic screen tracking
      navigatorObservers: [
        GA4AnalyticsManager.getObserver() ?? FirebaseAnalyticsObserver(
          analytics: FirebaseAnalytics.instance,
        ),
      ],

      // Named routes for better tracking
      routes: {
        '/': (context) => SearchPage(),
        '/trips': (context) => TripListPage(),
        '/seats': (context) => SeatSelectionPage(),
        '/booking': (context) => BookingFormPage(),
        '/payment': (context) => PaymentPage(),
        '/success': (context) => PaymentSuccessPage(),
      },
    );
  }
}
```

### 2. Search Screen Implementation

```dart
import 'package:flutter/material.dart';
import '../services/ga4_analytics_manager.dart';

class SearchPage extends StatefulWidget {
  @override
  _SearchPageState createState() => _SearchPageState();
}

class _SearchPageState extends State<SearchPage> {
  final TextEditingController fromController = TextEditingController();
  final TextEditingController toController = TextEditingController();
  DateTime? selectedDate;
  DateTime? returnDate;
  int passengerCount = 1;

  @override
  void initState() {
    super.initState();
    // Track screen view
    GA4AnalyticsManager.trackScreenView(
      screenName: 'Search',
      parameters: {'page_location': 'home'},
    );
  }

  void _handleSearch() async {
    final from = fromController.text;
    final to = toController.text;
    final depart = selectedDate?.toIso8601String() ?? '';
    final returnD = returnDate?.toIso8601String();

    // Track search event
    await GA4AnalyticsManager.trackSearch(
      searchTerm: '$from to $to',
      origin: from,
      destination: to,
      departDate: depart,
      returnDate: returnD,
      numberOfPassengers: passengerCount,
    );

    // Navigate to trip list
    Navigator.pushNamed(
      context,
      '/trips',
      arguments: {
        'from': from,
        'to': to,
        'departDate': depart,
        'returnDate': returnD,
        'passengers': passengerCount,
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Search Bus')),
      body: Padding(
        padding: EdgeInsets.all(16.0),
        child: Column(
          children: [
            TextField(
              controller: fromController,
              decoration: InputDecoration(
                labelText: 'From',
                prefixIcon: Icon(Icons.location_on),
              ),
            ),
            SizedBox(height: 16),
            TextField(
              controller: toController,
              decoration: InputDecoration(
                labelText: 'To',
                prefixIcon: Icon(Icons.location_on),
              ),
            ),
            SizedBox(height: 16),
            ListTile(
              leading: Icon(Icons.calendar_today),
              title: Text('Departure Date'),
              subtitle: Text(selectedDate?.toString() ?? 'Select date'),
              onTap: () async {
                final date = await showDatePicker(
                  context: context,
                  initialDate: DateTime.now(),
                  firstDate: DateTime.now(),
                  lastDate: DateTime.now().add(Duration(days: 90)),
                );
                if (date != null) {
                  setState(() => selectedDate = date);
                }
              },
            ),
            SizedBox(height: 24),
            ElevatedButton(
              onPressed: _handleSearch,
              child: Text('Search Buses'),
              style: ElevatedButton.styleFrom(
                minimumSize: Size(double.infinity, 50),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### 3. Trip List Screen

```dart
class TripListPage extends StatefulWidget {
  @override
  _TripListPageState createState() => _TripListPageState();
}

class _TripListPageState extends State<TripListPage> {
  List<Trip> trips = [];
  bool isLoading = true;

  @override
  void initState() {
    super.initState();
    _loadTrips();
  }

  void _loadTrips() async {
    // Get route arguments
    final args = ModalRoute.of(context)!.settings.arguments as Map;

    // Fetch trips from API
    final fetchedTrips = await TripService.fetchTrips(args);

    setState(() {
      trips = fetchedTrips;
      isLoading = false;
    });

    // Track view item list
    await GA4AnalyticsManager.trackViewItemList(
      trips: trips.map((trip) => {
        'id': trip.id,
        'operator_name': trip.operatorName,
        'price': trip.price,
        'bus_type': trip.busType,
      }).toList(),
      listId: 'search_results',
      listName: '${args['from']} to ${args['to']}',
    );
  }

  void _selectTrip(Trip trip) async {
    // Track item selection
    await GA4AnalyticsManager.trackSelectItem(
      tripId: trip.id,
      operatorName: trip.operatorName,
      price: trip.price,
      origin: trip.origin,
      destination: trip.destination,
      departTime: trip.departureTime,
      busType: trip.busType,
    );

    // Track view item
    await GA4AnalyticsManager.trackViewItem(
      tripId: trip.id,
      operatorName: trip.operatorName,
      price: trip.price,
      origin: trip.origin,
      destination: trip.destination,
      busType: trip.busType,
      availableSeats: trip.availableSeats,
    );

    // Navigate to seat selection
    Navigator.pushNamed(
      context,
      '/seats',
      arguments: {'trip': trip},
    );
  }

  @override
  Widget build(BuildContext context) {
    if (isLoading) {
      return Scaffold(
        body: Center(child: CircularProgressIndicator()),
      );
    }

    return Scaffold(
      appBar: AppBar(title: Text('Select Trip')),
      body: ListView.builder(
        itemCount: trips.length,
        itemBuilder: (context, index) {
          final trip = trips[index];
          return Card(
            margin: EdgeInsets.all(8.0),
            child: ListTile(
              leading: Icon(Icons.directions_bus),
              title: Text(trip.operatorName),
              subtitle: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text('${trip.origin} → ${trip.destination}'),
                  Text('Depart: ${trip.departureTime}'),
                  Text('Type: ${trip.busType}'),
                ],
              ),
              trailing: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Text(
                    'RM ${trip.price}',
                    style: TextStyle(
                      fontWeight: FontWeight.bold,
                      fontSize: 16,
                    ),
                  ),
                  Text('${trip.availableSeats} seats'),
                ],
              ),
              onTap: () => _selectTrip(trip),
            ),
          );
        },
      ),
    );
  }
}
```

### 4. Seat Selection Screen

```dart
class SeatSelectionPage extends StatefulWidget {
  @override
  _SeatSelectionPageState createState() => _SeatSelectionPageState();
}

class _SeatSelectionPageState extends State<SeatSelectionPage> {
  List<String> selectedSeats = [];
  late Trip trip;

  @override
  void initState() {
    super.initState();
    final args = ModalRoute.of(context)!.settings.arguments as Map;
    trip = args['trip'];
  }

  void _confirmSeats() async {
    if (selectedSeats.isEmpty) return;

    final totalValue = selectedSeats.length * trip.price;

    // Track add to cart
    await GA4AnalyticsManager.trackAddToCart(
      tripId: trip.id,
      operatorName: trip.operatorName,
      seatNumbers: selectedSeats,
      pricePerSeat: trip.price,
      totalValue: totalValue,
      origin: trip.origin,
      destination: trip.destination,
    );

    // Navigate to booking form
    Navigator.pushNamed(
      context,
      '/booking',
      arguments: {
        'trip': trip,
        'seats': selectedSeats,
        'totalValue': totalValue,
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Select Seats')),
      body: Column(
        children: [
          // Seat layout grid
          Expanded(
            child: GridView.builder(
              padding: EdgeInsets.all(16),
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 4,
                crossAxisSpacing: 8,
                mainAxisSpacing: 8,
              ),
              itemCount: 40, // Example seat count
              itemBuilder: (context, index) {
                final seatNumber = 'S${index + 1}';
                final isSelected = selectedSeats.contains(seatNumber);

                return GestureDetector(
                  onTap: () {
                    setState(() {
                      if (isSelected) {
                        selectedSeats.remove(seatNumber);
                      } else {
                        selectedSeats.add(seatNumber);
                      }
                    });
                  },
                  child: Container(
                    decoration: BoxDecoration(
                      color: isSelected ? Colors.blue : Colors.grey[300],
                      borderRadius: BorderRadius.circular(8),
                    ),
                    child: Center(
                      child: Text(
                        seatNumber,
                        style: TextStyle(
                          color: isSelected ? Colors.white : Colors.black,
                        ),
                      ),
                    ),
                  ),
                );
              },
            ),
          ),
          // Bottom bar
          Container(
            padding: EdgeInsets.all(16),
            decoration: BoxDecoration(
              color: Colors.white,
              boxShadow: [
                BoxShadow(
                  color: Colors.black12,
                  blurRadius: 4,
                  offset: Offset(0, -2),
                ),
              ],
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('Selected: ${selectedSeats.length} seats'),
                    Text(
                      'Total: RM ${(selectedSeats.length * trip.price).toStringAsFixed(2)}',
                      style: TextStyle(
                        fontWeight: FontWeight.bold,
                        fontSize: 18,
                      ),
                    ),
                  ],
                ),
                ElevatedButton(
                  onPressed: selectedSeats.isNotEmpty ? _confirmSeats : null,
                  child: Text('Continue'),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

### 5. Payment Success Screen

```dart
class PaymentSuccessPage extends StatefulWidget {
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
    final args = ModalRoute.of(context)!.settings.arguments as Map;

    // Track purchase event
    await GA4AnalyticsManager.trackPurchase(
      transactionId: args['transactionId'],
      totalValue: args['totalValue'],
      tax: args['tax'] ?? 0.0,
      currency: 'MYR',
      paymentMethod: args['paymentMethod'],
      items: [
        {
          'trip_id': args['tripId'],
          'operator_name': args['operatorName'],
          'seat_numbers': args['seats'].join(','),
          'price': args['pricePerSeat'],
          'quantity': args['seatCount'],
        },
      ],
      coupon: args['coupon'],
    );

    // Track custom success event
    await GA4AnalyticsManager.trackCustomEvent(
      eventName: 'booking_success',
      parameters: {
        'transaction_id': args['transactionId'],
        'route': '${args['origin']} to ${args['destination']}',
        'departure_date': args['departureDate'],
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map;

    return Scaffold(
      appBar: AppBar(title: Text('Payment Successful')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(
              Icons.check_circle,
              color: Colors.green,
              size: 100,
            ),
            SizedBox(height: 24),
            Text(
              'Payment Successful!',
              style: TextStyle(
                fontSize: 24,
                fontWeight: FontWeight.bold,
              ),
            ),
            SizedBox(height: 16),
            Text(
              'Booking ID: ${args['transactionId']}',
              style: TextStyle(fontSize: 18),
            ),
            Text(
              'Total: RM ${args['totalValue']}',
              style: TextStyle(fontSize: 18),
            ),
            SizedBox(height: 32),
            ElevatedButton(
              onPressed: () {
                Navigator.of(context).pushNamedAndRemoveUntil(
                  '/',
                  (route) => false,
                );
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

## Step 7: Debug and Testing

### 1. Enable Debug Mode

For Android, run with debug flag:
```bash
adb shell setprop debug.firebase.analytics.app com.etiketing.app
```

For iOS, add launch argument in Xcode:
- Edit Scheme → Run → Arguments
- Add: `-FIRDebugEnabled`

### 2. DebugView in Firebase Console

1. Go to Firebase Console → Analytics → DebugView
2. Select your app
3. View real-time events as they fire
4. Check event parameters and user properties

### 3. Local Testing

```dart
class GA4AnalyticsManager {
  // Add test mode
  static void enableTestMode() {
    if (DEBUG_MODE) {
      // Log events to console
      FirebaseAnalytics.instance.setConsoleLoggingEnabled(true);
    }
  }

  // Validate events before sending
  static bool _validateEvent(String eventName, Map<String, Object?>? params) {
    // Check event name length (max 40 chars)
    if (eventName.length > 40) {
      print('Event name too long: $eventName');
      return false;
    }

    // Check parameter count (max 25)
    if (params != null && params.length > 25) {
      print('Too many parameters: ${params.length}');
      return false;
    }

    return true;
  }
}
```

## Step 8: Advanced Features

### 1. Audiences

```dart
// Set audience membership
static Future<void> setAudience({
  required String audienceName,
  required bool isMember,
}) async {
  await _analytics!.setUserProperty(
    name: audienceName,
    value: isMember ? 'true' : 'false',
  );
}

// Example: Frequent travelers
await GA4AnalyticsManager.setAudience(
  audienceName: 'frequent_travelers',
  isMember: bookingCount > 5,
);
```

### 2. User Engagement

```dart
// Track user engagement metrics
static Future<void> trackEngagement({
  required int sessionDuration,
  required int screenViews,
  required bool isActiveUser,
}) async {
  await _analytics!.logEvent(
    name: 'user_engagement',
    parameters: {
      'session_duration': sessionDuration,
      'screen_views': screenViews,
      'is_active': isActiveUser,
    },
  );
}
```

### 3. Predictive Metrics

```dart
// Track for predictive analytics
static Future<void> trackPredictiveMetrics({
  required String userId,
  required double lifetimeValue,
  required int purchaseCount,
  required int daysSinceLastPurchase,
}) async {
  await _analytics!.setUserProperty(
    name: 'lifetime_value',
    value: lifetimeValue.toString(),
  );

  await _analytics!.setUserProperty(
    name: 'purchase_count',
    value: purchaseCount.toString(),
  );

  await _analytics!.logEvent(
    name: 'predictive_metrics',
    parameters: {
      'days_since_last_purchase': daysSinceLastPurchase,
      'churn_probability': _calculateChurnProbability(daysSinceLastPurchase),
    },
  );
}

static String _calculateChurnProbability(int days) {
  if (days < 30) return 'low';
  if (days < 60) return 'medium';
  return 'high';
}
```

## Step 9: Privacy & Compliance

### 1. Consent Management

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PrivacyManager {
  static const String ANALYTICS_CONSENT_KEY = 'analytics_consent';

  static Future<bool> hasAnalyticsConsent() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool(ANALYTICS_CONSENT_KEY) ?? false;
  }

  static Future<void> requestConsent(BuildContext context) async {
    final consent = await showDialog<bool>(
      context: context,
      barrierDismissible: false,
      builder: (context) => AlertDialog(
        title: Text('Analytics & Privacy'),
        content: Text(
          'We use Google Analytics to understand how you use our app '
          'and to improve your experience. This includes collecting '
          'anonymous usage data. No personal information is shared.',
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
      await prefs.setBool(ANALYTICS_CONSENT_KEY, true);
      await GA4AnalyticsManager.setAnalyticsEnabled(true);
    } else {
      await GA4AnalyticsManager.setAnalyticsEnabled(false);
    }
  }

  static Future<void> revokeConsent() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool(ANALYTICS_CONSENT_KEY, false);
    await GA4AnalyticsManager.setAnalyticsEnabled(false);

    // Delete user data
    await FirebaseAnalytics.instance.resetAnalyticsData();
  }
}
```

### 2. Data Retention

Configure in Firebase Console:
1. Go to Project Settings → Data Privacy
2. Set data retention period (2, 14, 26, 38, or 50 months)
3. Enable "Reset user data on app uninstall"

## Step 10: Performance Monitoring

### 1. Add Performance SDK

```yaml
dependencies:
  firebase_performance: ^0.9.3+6
```

### 2. Track Custom Traces

```dart
import 'package:firebase_performance/firebase_performance.dart';

class PerformanceTracker {
  static Future<T> trackOperation<T>({
    required String name,
    required Future<T> Function() operation,
    Map<String, String>? attributes,
  }) async {
    final Trace trace = FirebasePerformance.instance.newTrace(name);

    if (attributes != null) {
      attributes.forEach((key, value) {
        trace.putAttribute(key, value);
      });
    }

    await trace.start();

    try {
      final result = await operation();
      trace.setMetric('success', 1);
      return result;
    } catch (e) {
      trace.setMetric('error', 1);
      rethrow;
    } finally {
      await trace.stop();
    }
  }
}

// Usage example
final trips = await PerformanceTracker.trackOperation(
  name: 'fetch_trips',
  operation: () => TripService.fetchTrips(params),
  attributes: {
    'origin': 'KL',
    'destination': 'SG',
  },
);
```

## Step 11: Reports & Dashboards

### GA4 Reports Configuration

1. **Realtime Report**
   - Monitor active users
   - Track current events
   - Debug implementation

2. **Engagement Reports**
   - User engagement metrics
   - Event tracking
   - Conversion funnel

3. **Monetization Reports**
   - Revenue tracking
   - Purchase funnel
   - Product performance

4. **Custom Dimensions**
   ```dart
   // Set custom dimensions
   await _analytics!.setUserProperty(
     name: 'preferred_route',
     value: 'KL_SG',
   );
   ```

5. **Custom Metrics**
   ```dart
   // Track custom metrics
   await _analytics!.logEvent(
     name: 'booking_metrics',
     parameters: {
       'seats_per_booking': 2.5,
       'advance_booking_days': 7,
     },
   );
   ```

## Troubleshooting

### Common Issues

1. **Events not appearing in DebugView**
   - Ensure debug mode is enabled
   - Check internet connectivity
   - Verify Firebase initialization
   - Wait 1-2 minutes for events

2. **iOS build failures**
   - Run `pod install` in ios folder
   - Check minimum iOS version (12.0+)
   - Verify GoogleService-Info.plist location

3. **Android build failures**
   - Check google-services.json location
   - Verify Gradle plugin versions
   - Enable multidex if needed

4. **Missing purchase revenue**
   - Verify currency code (ISO 4217)
   - Check value parameter is numeric
   - Ensure transactionId is unique

### Validation Checklist

- [ ] Firebase project created and configured
- [ ] GA4 property linked to Firebase
- [ ] Platform files added (plist/json)
- [ ] Firebase initialized at app start
- [ ] Debug mode working
- [ ] Events appear in DebugView
- [ ] User properties set correctly
- [ ] Navigation tracking working
- [ ] E-commerce events implemented
- [ ] Consent management in place

## Resources

- Firebase Console: https://console.firebase.google.com/
- GA4 Documentation: https://developers.google.com/analytics/devguides/collection/ga4
- Flutter Firebase: https://firebase.flutter.dev/
- Firebase Analytics: https://firebase.google.com/docs/analytics
- GA4 Event Builder: https://ga-dev-tools.web.app/ga4/event-builder/

---

*Last Updated: December 2024*
*Version: 1.0*
*Firebase SDK: 10.7.1*