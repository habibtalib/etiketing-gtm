# GTM Missing on Payment Callback Page - Fix

The `/paymentcallback/` page is not tagged with GTM because it generates custom HTML that bypasses WordPress header/footer.

## File to Update

**File:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-callback.php`

---

## Fix: Add GTM Code Directly

Since this file generates its own HTML (doesn't use `wp_head()`), we need to add GTM code directly.

### Location 1: Success Case (Line 123)

**Find (around line 125):**
```html
<head>
    <meta charset="UTF-8">
    <title>Processing Payment...</title>
```

**Replace with:**
```html
<head>
    <meta charset="UTF-8">
    <title>Processing Payment...</title>

    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-M4XL6LCX');</script>
    <!-- End Google Tag Manager -->
```

**Find (around line 174):**
```html
<body>
    <div class="container">
```

**Replace with:**
```html
<body>
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-M4XL6LCX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->

    <div class="container">
```

### Location 2: Failure Case (Line 194)

**Find (around line 196):**
```html
<head>
    <meta charset="UTF-8">
    <title>Processing Payment...</title>
```

**Replace with:**
```html
<head>
    <meta charset="UTF-8">
    <title>Processing Payment...</title>

    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-M4XL6LCX');</script>
    <!-- End Google Tag Manager -->
```

**Find (around line 245):**
```html
<body>
    <div class="container">
```

**Replace with:**
```html
<body>
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-M4XL6LCX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->

    <div class="container">
```

---

## Test After Fix

1. Complete a test booking
2. Payment gateway redirects to `/paymentcallback/`
3. Check GTM Tag Coverage again
4. Should show `/paymentcallback/` as "Tagged"

---

## Note: This Page is Transient

The payment callback page:
- Only displays for 1 second
- Automatically redirects to success/failure page
- No user interaction possible

**Tracking value is minimal** - the important events (`purchase` or `payment_failed`) fire on the destination pages (payment-success.php and payment-failed.php), which already have GTM tracking.

**You may choose to skip tracking this page** if you only care about final outcomes.
