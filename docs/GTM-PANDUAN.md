# Panduan Pelaksanaan Google Tag Manager (GTM)
## Penjejakan Aliran Tempahan ETiketing

Panduan ini menyediakan arahan langkah demi langkah untuk melaksanakan penjejakan Google Tag Manager sepanjang aliran tempahan ETiketing, dari halaman utama hingga pembayaran selesai.

---

## Kandungan

1. [Gambaran Keseluruhan](#gambaran-keseluruhan)
2. [Persediaan Akaun GTM](#persediaan-akaun-gtm)
3. [Pemasangan Container](#pemasangan-container)
4. [Pelaksanaan Data Layer](#pelaksanaan-data-layer)
5. [Titik Penjejakan Funnel](#titik-penjejakan-funnel)
6. [Penjejakan Enhanced E-commerce](#penjejakan-enhanced-e-commerce)
7. [Konfigurasi Tag](#konfigurasi-tag)
8. [Ujian & Debugging](#ujian--debugging)
9. [Pertimbangan WordPress Multisite](#pertimbangan-wordpress-multisite)

---

## Gambaran Keseluruhan

### Peringkat Aliran Tempahan

Aliran tempahan ETiketing terdiri daripada peringkat-peringkat utama berikut:

1. **Halaman Utama** - Borang carian (`[eticket]` shortcode)
2. **Senarai Perjalanan** - Paparan perjalanan yang tersedia (`/seatview`)
3. **Pemilihan Tempat Duduk** - Peta tempat duduk dan borang tempahan (`/seatbooking`)
4. **Pemprosesan Pembayaran** - Callback gateway (`/paymentCallback`)
5. **Penyelesaian** - Berjaya (`/payment-success`) atau Gagal (`/payment-failed`)
6. **Pas Menaiki** - Penjanaan tiket (`/view-boarding-pass`)

### Metrik Utama untuk Dijejak

- **Kadar Penukaran Funnel**: Halaman Utama → Carian → Pemilihan Perjalanan → Tempahan → Pembayaran
- **Titik Drop-off**: Di mana pelanggan meninggalkan proses tempahan
- **Hasil**: Jumlah nilai tempahan, purata nilai pesanan
- **Laluan Popular**: Laluan yang paling dicari dan ditempah
- **Kadar Kejayaan Pembayaran**: Pembayaran berjaya vs gagal

---

## Persediaan Akaun GTM

### Langkah 1: Cipta Akaun GTM

1. Pergi ke [Google Tag Manager](https://tagmanager.google.com/)
2. Klik **Create Account**
3. Masukkan butiran akaun:
   - **Nama Akaun**: ETiketing (atau nama syarikat anda)
   - **Negara**: Malaysia
   - **Nama Container**: tiketbas.my
   - **Platform Sasaran**: Web
4. Terima Syarat Perkhidmatan
5. Klik **Create**

### Langkah 2: Dapatkan Kod Container

Selepas mencipta container, GTM akan memberikan dua kod snippet:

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

**Nota:** Gantikan `GTM-XXXXXXX` dengan ID container sebenar anda.

---

## Pemasangan Container

### Kaedah 1: Theme Functions (Disyorkan untuk Multisite)

Tambah kod GTM ke `functions.php` tema Makoa anda:

**Fail:** `wp-content/themes/makoa/functions.php`

```php
<?php
/**
 * Google Tag Manager - Kod Head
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
 * Google Tag Manager - Kod Body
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

### Kaedah 2: Integrasi Plugin (Kawalan Lebih Baik)

Tambah kod GTM ke plugin ETiketing untuk kawalan yang lebih baik:

**Fail:** `wp-content/plugins/eticketing-booking/includes/core/functions.php`

Tambah fungsi-fungsi ini:

```php
/**
 * Inisialisasi GTM Data Layer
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

## Pelaksanaan Data Layer

Data layer menghantar maklumat tempahan ke GTM. Laksanakan ini pada setiap peringkat aliran tempahan.

### Peringkat 1: Halaman Utama - Borang Carian

**Fail:** `wp-content/plugins/eticketing-booking/includes/public/views/search-trip.php`

Tambah sebelum tag penutup `</div>`:

```php
<script>
// Jejak paparan borang carian
window.dataLayer = window.dataLayer || [];
dataLayer.push({
    'event': 'booking_step',
    'step': 1,
    'step_name': 'borang_carian',
    'page_type': 'halaman_utama'
});
</script>
```

Tambah penjejakan penghantaran carian ke form submit handler:

```javascript
<script>
// Tambah ke logik penghantaran borang sedia ada
document.querySelector('form').addEventListener('submit', function(e) {
    var from = document.querySelector('[name="from"]').value;
    var to = document.querySelector('[name="to"]').value;
    var departDate = document.querySelector('[name="depart_date"]').value;
    var returnDate = document.querySelector('[name="return_date"]').value || '';

    dataLayer.push({
        'event': 'carian_dimulakan',
        'step': 1,
        'step_name': 'carian_dihantar',
        'laluan_dari': from,
        'laluan_ke': to,
        'tarikh_pergi': departDate,
        'tarikh_balik': returnDate,
        'jenis_perjalanan': returnDate ? 'pergi_balik' : 'sehala'
    });
});
</script>
```

### Peringkat 2: Halaman Senarai Perjalanan

**Fail:** `wp-content/plugins/eticketing-booking/includes/public/views/view-trip.php`

Tambah selepas pembolehubah PHP ditetapkan (sekitar baris 50):

```php
<?php
// Selepas data perjalanan dimuatkan
$locName = get_transient('lokasiText' . $_COOKIE['session_user']);
$desName = get_transient('destinasiText' . $_COOKIE['session_user']);
$departDate = get_transient('depart_date' . $_COOKIE['session_user']);
$data = get_transient('trip_data' . $_COOKIE['session_user']);

// Kira perjalanan yang tersedia
$availableTrips = is_array($data) ? count($data) : 0;
?>

<script>
// Jejak paparan senarai perjalanan
dataLayer.push({
    'event': 'booking_step',
    'step': 2,
    'step_name': 'senarai_perjalanan',
    'page_type': 'seatview',
    'laluan_dari': '<?php echo esc_js($locName); ?>',
    'laluan_ke': '<?php echo esc_js($desName); ?>',
    'tarikh_pergi': '<?php echo esc_js($departDate); ?>',
    'perjalanan_tersedia': <?php echo $availableTrips; ?>
});
</script>
```

Tambah penjejakan pemilihan perjalanan (tambah ke butang pilih tempat duduk):

```javascript
<script>
// Tambah ke butang pemilihan perjalanan
function jejak_pemilihan_perjalanan(tripId, namaOperator, harga, masa) {
    dataLayer.push({
        'event': 'perjalanan_dipilih',
        'step': 2,
        'step_name': 'perjalanan_dipilih',
        'trip_id': tripId,
        'operator': namaOperator,
        'harga': harga,
        'masa_berlepas': masa
    });
}
</script>
```

### Peringkat 3: Pemilihan Tempat Duduk & Borang Tempahan

**Fail:** `wp-content/plugins/eticketing-booking/includes/public/views/confirm-booking.php`

Tambah selepas `$bookingFareResponse` tersedia (sekitar baris 150):

```php
<?php
// Ekstrak butiran tempahan
$departFrom = $bookingFareResponse['departTrip']['from']['name'];
$departTo = $bookingFareResponse['departTrip']['to']['name'];
$departDate = $bookingFareResponse['departTrip']['date'];
$departTime = $bookingFareResponse['departTrip']['time'];
$operator = $bookingFareResponse['departTrip']['busOperator']['name'];
$tripNo = $bookingFareResponse['departTrip']['tripNo'];

// Kira nombor tempat duduk
$seatNumbers = array_map(function($seat) {
    return $seat['seatNo'];
}, $bookingFareResponse['departTrip']['seatPrices']);

// Kira jumlah
$totalAmount = 0;
foreach ($bookingFareResponse['priceItems'] as $item) {
    $totalAmount += floatval($item['amount']);
}
?>

<script>
// Jejak pemilihan tempat duduk dan paparan borang tempahan
dataLayer.push({
    'event': 'booking_step',
    'step': 3,
    'step_name': 'pemilihan_tempat_duduk',
    'page_type': 'seatbooking',
    'ecommerce': {
        'checkout': {
            'actionField': {'step': 3},
            'products': [{
                'name': '<?php echo esc_js($departFrom . " ke " . $departTo); ?>',
                'id': '<?php echo esc_js($tripNo); ?>',
                'price': '<?php echo $totalAmount; ?>',
                'brand': '<?php echo esc_js($operator); ?>',
                'category': 'Tiket Bas',
                'variant': '<?php echo esc_js(implode(",", $seatNumbers)); ?>',
                'quantity': <?php echo count($seatNumbers); ?>
            }]
        }
    },
    'butiran_tempahan': {
        'laluan_dari': '<?php echo esc_js($departFrom); ?>',
        'laluan_ke': '<?php echo esc_js($departTo); ?>',
        'tarikh_pergi': '<?php echo esc_js($departDate); ?>',
        'masa_pergi': '<?php echo esc_js($departTime); ?>',
        'operator': '<?php echo esc_js($operator); ?>',
        'no_perjalanan': '<?php echo esc_js($tripNo); ?>',
        'tempat_duduk': '<?php echo esc_js(implode(",", $seatNumbers)); ?>',
        'bilangan_tempat': <?php echo count($seatNumbers); ?>,
        'jumlah_bayaran': <?php echo $totalAmount; ?>
    }
});
</script>
```

Tambah penjejakan permulaan pembayaran ke penghantaran borang pembayaran:

```javascript
<script>
// Jejak bila pengguna teruskan ke pembayaran
document.querySelector('form[action*="process_booking_fare"]').addEventListener('submit', function(e) {
    dataLayer.push({
        'event': 'mula_checkout',
        'step': 3,
        'step_name': 'pembayaran_dimulakan',
        'kaedah_bayaran': 'gateway',
        'nilai': <?php echo $totalAmount; ?>,
        'mata_wang': 'MYR'
    });
});
</script>
```

### Peringkat 4: Pembayaran Berjaya

**Fail:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-success.php`

Tambah selepas butiran tempahan dimuatkan (sekitar baris 150):

```php
<?php
// Ekstrak data pembayaran berjaya
$confirmBookingNo = $details['confirmBookingNo'];
$customerEmail = $details['customerEmail'];
$totalAmount = $details['totalAmount'] ?? 0;
$routeFrom = $details['departTrip']['from']['name'] ?? '';
$routeTo = $details['departTrip']['to']['name'] ?? '';
$operator = $details['departTrip']['busOperator']['name'] ?? '';
$tripNo = $details['departTrip']['tripNo'] ?? '';
?>

<script>
// Jejak pembelian berjaya
dataLayer.push({
    'event': 'pembelian',
    'step': 5,
    'step_name': 'pembayaran_berjaya',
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
                'name': '<?php echo esc_js($routeFrom . " ke " . $routeTo); ?>',
                'id': '<?php echo esc_js($tripNo); ?>',
                'price': '<?php echo $totalAmount; ?>',
                'brand': '<?php echo esc_js($operator); ?>',
                'category': 'Tiket Bas',
                'quantity': 1
            }]
        }
    },
    'butiran_transaksi': {
        'no_tempahan': '<?php echo esc_js($confirmBookingNo); ?>',
        'email_pelanggan': '<?php echo esc_js($customerEmail); ?>',
        'laluan_dari': '<?php echo esc_js($routeFrom); ?>',
        'laluan_ke': '<?php echo esc_js($routeTo); ?>',
        'operator': '<?php echo esc_js($operator); ?>',
        'jumlah_bayaran': <?php echo $totalAmount; ?>,
        'mata_wang': 'MYR'
    }
});
</script>
```

### Peringkat 5: Pembayaran Gagal

**Fail:** `wp-content/plugins/eticketing-booking/includes/public/views/payment-failed.php`

Tambah penjejakan kegagalan pembayaran:

```php
<script>
dataLayer.push({
    'event': 'pembayaran_gagal',
    'step': 5,
    'step_name': 'pembayaran_gagal',
    'page_type': 'payment-failed',
    'jenis_ralat': 'payment_gateway'
});
</script>
```

### Peringkat 6: Muat Turun Pas Menaiki

Tambah ke event klik butang muat turun dalam `payment-success.php`:

```javascript
<script>
function openPDFModal(url) {
    // Kod fungsi sedia ada...

    // Jejak paparan pas menaiki
    dataLayer.push({
        'event': 'pas_menaiki_dilihat',
        'step': 6,
        'step_name': 'paparan_pas_menaiki',
        'no_tempahan': '<?php echo esc_js($confirmBookingNo); ?>'
    });

    // Teruskan dengan kod modal sedia ada...
}

// Jejak muat turun pas menaiki
document.querySelector('a[download]').addEventListener('click', function() {
    dataLayer.push({
        'event': 'pas_menaiki_dimuat_turun',
        'step': 6,
        'step_name': 'muat_turun_pas_menaiki',
        'no_tempahan': '<?php echo esc_js($confirmBookingNo); ?>'
    });
});
</script>
```
