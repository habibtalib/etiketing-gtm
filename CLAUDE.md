# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ETiketing is a WordPress Multisite installation with a custom booking plugin for bus ticketing. The main site runs at `tiketbas.my` with subdomain multisite configuration.

**Technology Stack:**
- WordPress 6.8+ (Multisite with subdomain install)
- PHP 8.1+ (currently running 8.3.27)
- MySQL database: `eticketi_wp`
- Custom WordPress plugin: `eticketing-booking` (v1.4.0)
- Theme: Makoa (Full Site Editing theme)

## Core Custom Plugin

Located at `wp-content/plugins/eticketing-booking/`.

### Plugin Architecture

**Main Entry Point:** `eticketing-booking.php`
- Loads configuration from `includes/config/constant.php`
- Initializes session management via persistent cookies (`session_user`, 3-hour expiration)
- Sets up WP Cron jobs for weekly data refresh (locations, operators)
- Auto-creates required pages on activation

**Initialization Flow:**
1. `token.php` obtains API access token (Guest login, 2hr transient cache)
2. Core modules loaded: `rest_init.php`, `helper.php`, `enqueue.php`, `shortcodes.php`
3. `proc_init.php` runs `Initial_Function` class for setup
4. Rewrite rules established for custom API endpoints
5. AJAX handlers registered for booking operations

**Key Directories:**
- `includes/config/` - Configuration and API constants (`constant.php`)
- `includes/core/` - Core functionality (functions.php, dbcontext.php, shortcodes.php, cron.php)
- `includes/admin/` - Admin dashboard views and handlers
- `includes/api/public/` - Public-facing API endpoints
- `includes/blocks/` - Custom Gutenberg blocks (search, promo, terminal, topdes, attraction)
- `includes/public/views/` - Booking flow templates

### External API Integration

**API Endpoints:** `api.eticketing.my` (production) / `api-test.eticketing.my` (testing)
- Configured in `includes/config/constant.php`
- `DEFAULT_API` and `DEFAULT_KEY` control active environment
- Payment gateways: Curlec (active) and Kiple

**Custom Rewrite Rules:**
- `/api/getseat` → `getSeat.php`
- `/api/getdestination` → `getDestination.php`

### Database Tables

All prefixed with `wp_eticketing_`:
- `booking`, `ticket`, `pdf_record` - Booking/ticket records
- `location`, `operator` - Cached API data (weekly refresh via cron)
- `promotion`, `popular_trip`, `terminal` - Admin-managed content
- `rating`, `settings` - Miscellaneous

### Session & State Management

**Critical Pattern:** All user state is tied to `session_user` cookie and stored in WordPress transients.

```php
$session_key = $_COOKIE['session_user'];
get_transient('trip_data' . $session_key);         // Available trips
get_transient('lokasiText' . $session_key);        // Origin location
get_transient('destinasiText' . $session_key);     // Destination
get_transient('access_token' . $session_key);      // API bearer token
```

If transients expire or cookie is lost, user sees "Ooops! We Lost You, Please Retry".

### Booking Flow

1. **Search Page** → `[eticket]` shortcode → `search-trip.php`
2. **Trip List** → `/seatview` → `[display_seat]` → `view-trip.php` (119KB)
3. **Seat Selection** → `/seatbooking` → `[display_booking_seat]` → `confirm-booking.php` (70KB)
4. **Payment** → Curlec/Kiple gateway → `/paymentCallback` → Success/Failed pages
5. **Ticket** → `/view-boarding-pass` → PDF generation

### Cron Jobs

```bash
# View scheduled cron events
wp cron event list

# Trigger manually
wp cron event run weekly_getLocation_refresh
wp cron event run weekly_getOperator_refresh
wp cron event run prewarm_api_cron
```

### AJAX Handlers

Registered in `eticketing-booking.php`:
- `booking_field_custom` - Seat booking form submission
- `check_promo_code` - Promo code validation
- `process_booking_fare` - Calculate booking fare
- `check_booking_ajax` - Check ticket status
- `download_pdf` - Generate boarding pass PDF
- Admin handlers: `insert_popular_trip`, `insert_terminal`, `insert_promotion`, etc.

## Common Development Tasks

### Add a new API endpoint

1. Create PHP file in `includes/api/public/`
2. Add rewrite rule in `core/functions.php::rewrite_api_rules()`:
   ```php
   add_rewrite_rule('^api/myendpoint/?$', 'index.php?eticketing_api=myendpoint', 'top');
   ```
3. Add case in `handle_api_var_request()`:
   ```php
   case 'myendpoint':
       require PLUGIN_DIR . '/includes/api/public/myEndpoint.php';
       exit;
   ```
4. Flush rewrite rules: Visit Settings → Permalinks in WordPress admin

### Add a new Gutenberg block

1. Create directory in `includes/blocks/[block-name]/`
2. Add `block.json` with block metadata
3. Create `render.php` for server-side rendering
4. Register in `core/functions.php::register_block_eticketing()`
5. Add assets to `assets/shared/` if needed

### Modify database schema

1. Update table creation in `core/dbcontext.php`
2. Deactivate and reactivate plugin to trigger `activate_plugin_db()`
3. Or use `dbDelta()` for incremental changes

### Debug transient data

```php
// Check specific transient
$session_key = 'your-session-id';
$data = get_transient('trip_data' . $session_key);
error_log(print_r($data, true));

// Query all transients
global $wpdb;
$wpdb->get_results("SELECT * FROM wp_options WHERE option_name LIKE '_transient_%trip_data%'");
```

## Auto-Generated Pages

Protected from deletion via `remove_edit_delete_page()`:

| Slug | Shortcode | Purpose |
|------|-----------|---------|
| `seatview` | `[display_seat]` | Trip list display |
| `seatbooking` | `[display_booking_seat]` | Seat selection/booking |
| `paymentCallback` | `[payment_callback]` | Payment gateway callback |
| `payment-success` | `[payment_success]` | Payment confirmation |
| `payment-failed` | `[payment_failed]` | Payment failure |
| `check-ticket` | `[check_ticket]` | Ticket verification |
| `view-boarding-pass` | `[boarding_pass]` | Boarding pass display |
| `apidoc` | - | OpenAPI documentation (noindex) |

## Troubleshooting

**"Ooops! We Lost You" error:**
- Session cookie expired (3-hour lifetime) or transients expired
- Check `$_COOKIE['session_user']` exists

**404 on /api/ endpoints:**
- Visit Settings → Permalinks to flush rewrite rules
- Verify `.htaccess` is writable

**Cron jobs not running:**
- Check `DISABLE_WP_CRON` is not set in `wp-config.php`
- Manually trigger: Navigate to `wp-cron.php?doing_wp_cron`

**API calls failing:**
- Check `DEFAULT_API` and `DEFAULT_KEY` in `constant.php`
- Test API directly: `curl http://api.eticketing.my/api/bus/v3/fromLocations?apiKey=...`
- Ensure `sslverify` is `false` in `wp_remote_get()` calls

**Database tables missing:**
- Deactivate and reactivate plugin via WordPress admin

## Development Notes

- **Debugging:** `WP_DEBUG`, `WP_DEBUG_DISPLAY`, `WP_DEBUG_LOG` enabled in `wp-config.php`
- **Error log:** `error_log` file in root directory
- **Memory limit:** 512M (`WP_MEMORY_LIMIT`)
- **No build process:** Direct PHP development, no package.json or composer
- **Third-party assets:** jQuery, SweetAlert, Splide carousel, Font Awesome (manually included)
- **Large view files:** `view-trip.php` (119KB) and `confirm-booking.php` (70KB) are monolithic

## Analytics Implementation

Documentation for GTM, GA4, Meta Pixel, and TikTok Pixel is in the `docs/` directory:
- `GTM-GUIDE.md` - Complete GTM implementation
- `GA4-INSTALLATION-GUIDE.md` - GA4 setup methods
- `META-TIKTOK-PIXEL-GUIDE.md` - Marketing pixel implementation
- Various troubleshooting guides for tracking issues
