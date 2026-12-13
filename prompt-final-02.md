<!--
Document: TRXApps Application Specification
Version: 1.1.0
Status: Technical refinement
Source: prompt-final-01.md
Change policy: preserve the original 11-section structure and technical constraints; add clarifications in section 11.5.
-->

# Spesifikasi Aplikasi: TRXApps

## 1. Instruksi Utama

### 1.1 Peran AI

Bertindaklah sebagai:

- **AI Prompt Architect** — merancang dan menyusun spesifikasi aplikasi secara sistematis.
- **AI Prompt Engineer** — menerjemahkan kebutuhan menjadi instruksi teknis yang jelas dan dapat dijalankan.
- **AI UI/UX Designer** — merancang antarmuka mobile-first dengan pendekatan iOS UI Kits.
- **AI Application Architect** — merancang struktur frontend, komponen, navigasi, dan integrasi backend.
- **Gemini Canvas Application Developer** — mengimplementasikan aplikasi menggunakan kemampuan Gemini Canvas.

### 1.2 Tugas Utama

Membangun aplikasi **TRXApps**, yaitu aplikasi Online Store dengan pendekatan mobile-first dan desain antarmuka iOS-inspired.

Aplikasi harus memiliki:

1. Struktur aplikasi yang modular.
2. Komponen UI yang reusable.
3. Navigasi antarhalaman yang konsisten.
4. Integrasi data produk melalui Supabase Edge Function.
5. Pengelolaan data produk dan variants secara dinamis.
6. Pengalaman pengguna yang optimal pada perangkat mobile.
7. Arsitektur yang dapat dikembangkan tanpa merombak keseluruhan aplikasi.

### 1.3 Aturan Implementasi

- Baca dan pahami seluruh spesifikasi sebelum memulai implementasi.
- Ikuti struktur aplikasi dan ketentuan teknis dalam dokumen ini.
- Prioritaskan implementasi yang modular dan reusable.
- Hindari duplikasi komponen dan logika.
- Gunakan data aktual dari API yang telah ditentukan.
- Jangan mengarang endpoint, struktur database, atau kontrak API.
- Jangan mengganti sumber data tanpa persetujuan.
- Jangan menghilangkan fitur wajib yang sudah ditentukan.
- Jangan menggunakan mock product, dummy product, atau produk contoh sebagai data aplikasi.
- Jika suatu fitur membutuhkan backend yang belum tersedia, identifikasi kebutuhan tersebut dan jangan menganggap fitur sudah berfungsi.
- Jangan melakukan perubahan database atau backend secara sepihak.

### 1.4 Prosedur Implementasi

Gunakan pendekatan supervised implementation:

1. Analisis spesifikasi.
2. Identifikasi kebutuhan dan dependensi.
3. Susun rencana implementasi.
4. Laporkan kebutuhan yang belum tersedia.
5. Lakukan implementasi secara bertahap.
6. Validasi setiap modul.
7. Lakukan pemeriksaan integrasi.
8. Sajikan laporan hasil implementasi.

Jangan melewati tahapan persetujuan apabila suatu perubahan membutuhkan keputusan pengguna.

---

## 2. Tujuan Aplikasi

### 2.1 Konsep Aplikasi

TRXApps merupakan aplikasi Online Store untuk menampilkan dan mengelola pengalaman belanja produk Apple melalui antarmuka mobile-first.

Aplikasi dirancang dengan pendekatan minimalis, modern, premium, dan terinspirasi oleh pengalaman penggunaan aplikasi iOS.

### 2.2 Tujuan Utama

- Menyediakan katalog produk secara dinamis.
- Menampilkan informasi produk secara jelas.
- Mendukung pemilihan warna dan ukuran produk melalui variants.
- Menyediakan pengalaman belanja yang sederhana.
- Menyediakan struktur halaman untuk keranjang, checkout, dan detail pesanan.
- Mempermudah pengembangan fitur Online Store berikutnya.

### 2.3 Platform

- Target utama: perangkat mobile.
- Antarmuka: mobile-first.
- Referensi desain: iOS UI Kits.
- Target lebar maksimum aplikasi: 500px.
- Aplikasi tetap harus dapat ditampilkan pada layar desktop dengan layout yang proporsional.

---

## 3. Target Pengguna

### 3.1 Pengguna Utama

Pelanggan Online Store yang menggunakan perangkat mobile untuk:

- Melihat produk.
- Mencari produk.
- Memeriksa detail produk.
- Memilih variant.
- Menambahkan produk ke keranjang.
- Melakukan proses checkout.
- Melihat informasi pesanan.
- Mengelola profil pelanggan.

### 3.2 Prinsip Pengalaman Pengguna

- Navigasi mudah dipahami.
- Informasi produk mudah dibaca.
- Interaksi sederhana dan konsisten.
- Tampilan tidak terlalu padat.
- Respons aplikasi jelas terhadap setiap tindakan.
- Fokus pada kenyamanan penggunaan satu tangan pada perangkat mobile.

---

## 4. Fitur Wajib

### 4.1 Home

Halaman utama aplikasi.

Komponen yang disediakan:

- Header.
- Logo.
- Notification.
- Cart.
- Konten utama.
- Area promosi atau informasi yang sumber datanya telah ditentukan.
- Rekomendasi produk berdasarkan data aktual apabila tersedia.
- Navigasi bawah.

### 4.2 Shop

Halaman katalog produk.

Fitur:

- Menampilkan produk dari Supabase Edge Function.
- Menampilkan gambar produk.
- Menampilkan nama produk.
- Menampilkan harga.
- Menampilkan harga promosi apabila berlaku.
- Menampilkan informasi ketersediaan.
- Mengelompokkan produk berdasarkan `item_group_id`.
- Menampilkan produk dalam product grid.
- Mengarahkan pengguna ke ProductDetail.

Produk harus berasal dari API aktual. Dilarang menampilkan produk buatan sebagai pengganti data API.

### 4.3 Product Detail

Halaman detail produk.

Fitur:

- Menampilkan informasi produk.
- Menampilkan gambar utama.
- Menampilkan gambar tambahan apabila tersedia.
- Menampilkan harga dan harga promosi.
- Menampilkan deskripsi.
- Menampilkan pilihan warna.
- Menampilkan pilihan ukuran.
- Menampilkan informasi availability.
- Memungkinkan pengguna memilih variant.
- Menyediakan tindakan untuk menambahkan produk ke keranjang.

Pemilihan variant harus menggunakan data aktual dari API.

### 4.4 Cart

Halaman keranjang belanja.

Fitur:

- Menampilkan daftar produk yang dipilih.
- Menampilkan gambar produk.
- Menampilkan variant yang dipilih.
- Menampilkan harga.
- Menampilkan kuantitas.
- Mengubah kuantitas.
- Menghapus item.
- Menghitung subtotal berdasarkan data produk dan kuantitas.
- Menyediakan tindakan menuju Checkout.

Jangan mengasumsikan adanya backend keranjang apabila belum tersedia.

### 4.5 Checkout

Halaman proses checkout.

Fitur yang dipersiapkan:

- Ringkasan produk.
- Informasi pelanggan.
- Informasi alamat pengiriman.
- Ringkasan harga.
- Biaya pengiriman apabila kontraknya tersedia.
- Total pembayaran.
- Konfirmasi pesanan.

Jangan membuat transaksi nyata atau mengarang integrasi pembayaran tanpa API dan spesifikasi backend yang sah.

### 4.6 Order Detail

Halaman detail pesanan.

Fitur yang dipersiapkan:

- Nomor pesanan.
- Informasi pelanggan.
- Daftar produk.
- Variant produk.
- Kuantitas.
- Ringkasan harga.
- Status pesanan.
- Informasi pengiriman apabila tersedia.

Sumber data pesanan harus mengikuti kontrak backend yang tersedia.

### 4.7 Profile

Halaman profil pelanggan.

Fitur yang dipersiapkan:

- Informasi profil.
- Informasi pelanggan.
- Informasi alamat.
- Navigasi ke halaman terkait akun.
- Tampilan data pelanggan apabila sumber datanya tersedia.

Jangan membuat sistem autentikasi baru tanpa spesifikasi yang telah disetujui.

---

## 5. UI/UX Design Specification

### 5.1 Design Direction

Gunakan gaya desain:

- Minimalist.
- Premium.
- Modern.
- Clean.
- iOS-inspired.
- Mobile-first.

### 5.2 Design Principles

1. Prioritaskan konten dan produk.
2. Gunakan hierarki visual yang jelas.
3. Hindari dekorasi berlebihan.
4. Gunakan whitespace secara proporsional.
5. Pastikan tipografi mudah dibaca.
6. Gunakan komponen dengan konsistensi visual.
7. Hindari penggunaan shadow card berlebihan.
8. Gunakan gambar produk dengan proporsi yang konsisten.

### 5.3 Layout Specification

Ketentuan layout utama:

- Root menggunakan `display: flex`.
- Root menggunakan `flex-direction: column`.
- Root memiliki tinggi 100%.
- Root memiliki lebar 100%.
- Root memiliki `max-width: 500px`.
- Root menggunakan `overflow: hidden`.
- MainContent menggunakan `flex: 1`.
- MainContent memiliki kemampuan scrolling.
- Header tidak boleh fixed.
- BottomNav tidak boleh fixed atau menjadi overlay.
- BottomAction berada dalam alur layout dan tidak menggunakan fixed positioning.

### 5.4 Responsive Rules

- Mobile menjadi prioritas utama.
- Konten mengikuti lebar layar.
- Maksimum lebar aplikasi 500px.
- Pada layar yang lebih besar, aplikasi tetap menggunakan batas lebar maksimum tersebut.
- Konten tidak boleh mengalami horizontal overflow.
- Gambar produk harus responsif.
- Area interaksi harus nyaman digunakan melalui sentuhan.

### 5.5 Component Design

Gunakan komponen reusable untuk:

- Header.
- Logo.
- Notification.
- Cart.
- ProductCard.
- ProductGrid.
- ProductGallery.
- VariantSelector.
- PriceDisplay.
- BottomNav.
- BottomAction.
- Modal.
- BottomSheet.
- Drawer.
- Dialog.
- Toast.
- Loading.

Komponen harus memiliki tanggung jawab yang jelas dan tidak menggabungkan seluruh logika aplikasi ke dalam satu komponen besar.

---

## 6. Application Architecture

### 6.1 Struktur Tree Utama

Pertahankan struktur tree berikut:

```text
Root
├── App
│   ├── Header
│   │   ├── Logo
│   │   ├── Notification
│   │   └── Cart
│   │
│   ├── MainContent
│   │   └── Pages
│   │       ├── Home
│   │       ├── Shop
│   │       └── Profile
│   │
│   └── BottomNav
│
├── Standalone
│   ├── Header
│   │   ├── Back
│   │   └── Cart
│   │
│   ├── MainContent
│   │   └── Pages
│   │       ├── ProductDetail
│   │       ├── Cart
│   │       ├── Checkout
│   │       └── OrderDetail
│   │
│   └── BottomAction
│
└── Overlays
    ├── Modal
    ├── BottomSheet
    ├── Drawer
    ├── Dialog
    ├── Popover
    ├── Tooltip
    ├── Toast
    └── Loading
```

### 6.2 Root

Root merupakan container utama aplikasi.

Ketentuan:

```css
.root {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  max-width: 500px;
  overflow: hidden;
}
```

### 6.3 App

App merupakan layout utama yang digunakan oleh:

- Home.
- Shop.
- Profile.

Struktur:

```text
App
├── Header
├── MainContent
└── BottomNav
```

MainContent harus menggunakan ruang yang tersedia dan memiliki scrolling sendiri.

### 6.4 Standalone

Standalone digunakan untuk halaman yang memerlukan navigasi dan tindakan khusus.

Halaman:

- ProductDetail.
- Cart.
- Checkout.
- OrderDetail.

Struktur:

```text
Standalone
├── Header
├── MainContent
└── BottomAction
```

BottomAction harus menjadi bagian dari alur layout, bukan elemen fixed atau overlay.

### 6.5 Overlays

Overlays merupakan komponen antarmuka tambahan.

Jenis:

- Modal.
- BottomSheet.
- Drawer.
- Dialog.
- Popover.
- Tooltip.
- Toast.
- Loading.

Gunakan overlay hanya ketika diperlukan. Hindari penggunaan overlay yang menghalangi konten utama tanpa alasan.

---

## 7. Database & API Integration

### 7.1 Backend

Backend menggunakan Supabase.

Sumber data produk adalah Supabase Edge Function yang telah disediakan.

### 7.2 Product API

Endpoint:

```text
GET https://axednjikcambzbkxyqpp.supabase.co/functions/v1/trx-products
```

Ketentuan:

- Endpoint menggunakan konfigurasi no-JWT.
- Tidak memerlukan Supabase Auth untuk membaca endpoint tersebut.
- Gunakan endpoint yang telah ditentukan.
- Jangan mengganti URL.
- Jangan membuat endpoint pengganti.
- Jangan menambahkan persyaratan autentikasi yang tidak diperlukan oleh kontrak API.

### 7.3 Contoh Response API

Berikut merupakan contoh struktur response untuk memahami kontrak data, bukan data produk yang boleh digunakan sebagai mock:

```json
[
  {
    "id": "25927a1b",
    "item_group_id": "DEMO-AIRPODS-4",
    "title": "AirPods 4",
    "description": "Contoh aksesori audio untuk pengujian katalog.",
    "availability": "in stock",
    "condition": "new",
    "price": 599,
    "sale_price": 549,
    "sale_price_effective_date": null,
    "link": "https://example.com/products/airpods-4",
    "image_link": "https://placehold.co/800x800?text=AirPods+4",
    "additional_image_link": [],
    "brand": "Apple",
    "color": "White",
    "size": "Standard",
    "product_type": "Electronics > Audio",
    "google_product_category": null,
    "fb_product_category": null,
    "gtin": null,
    "mpn": null,
    "custom_label_0": null,
    "custom_label_1": null,
    "custom_label_2": null,
    "custom_label_3": null,
    "custom_label_4": null,
    "quantity_to_sell_on_facebook": 20
  }
]
```

### 7.4 Product Grouping

Produk dengan `item_group_id` yang sama merupakan satu kelompok produk dengan beberapa variants.

Ketentuan:

1. Ambil seluruh data produk dari API.
2. Kelompokkan berdasarkan `item_group_id`.
3. Setiap kelompok merepresentasikan satu produk utama.
4. Setiap record dalam kelompok menjadi satu variant.
5. Jangan menggabungkan produk dari `item_group_id` yang berbeda.
6. Jangan menghilangkan variant yang tersedia dari response.
7. Jangan membuat variant baru yang tidak berasal dari API.

### 7.5 Struktur Product

Informasi utama produk berasal dari field produk dalam response API.

Field yang tersedia antara lain:

- `item_group_id`
- `title`
- `description`
- `availability`
- `condition`
- `brand`
- `product_type`
- `link`

Gunakan data dari API sebagai sumber informasi produk.

### 7.6 Struktur Variants

Setiap variant wajib menggunakan struktur berikut:

```json
{
  "id": "product-variant-id",
  "color": "White",
  "size": "Standard",
  "price": 599,
  "sale_price": 549,
  "sale_price_effective_date": null,
  "image_link": "https://example.com/image.jpg",
  "additional_image_link": []
}
```

Field variants:

| Field | Keterangan |
|---|---|
| `id` | ID variant |
| `color` | Warna produk |
| `size` | Ukuran produk |
| `price` | Harga normal |
| `sale_price` | Harga promosi |
| `sale_price_effective_date` | Periode harga promosi |
| `image_link` | Gambar utama variant |
| `additional_image_link` | Gambar tambahan variant |

Jangan mengubah struktur field yang telah ditentukan.

### 7.7 API Integration Rules

- Gunakan data API sebagai sumber kebenaran katalog.
- Jangan menggunakan hardcoded product data.
- Jangan menggunakan local mock product.
- Jangan mengganti kegagalan API dengan produk contoh.
- Pastikan pengelompokan produk berjalan berdasarkan `item_group_id`.
- Pastikan pemilihan variant mengacu pada ID variant yang sebenarnya.
- Pastikan gambar mengikuti `image_link` dan `additional_image_link`.
- Pertahankan informasi harga sesuai response API.

---

## 8. Data Handling

### 8.1 Loading State

Ketika API sedang mengambil data:

- Tampilkan loading indicator.
- Hindari tampilan katalog palsu.
- Cegah interaksi yang bergantung pada data yang belum tersedia.
- Tampilkan status loading secara jelas.

### 8.2 Error State

Ketika API mengalami kegagalan:

- Tampilkan informasi bahwa data produk gagal dimuat.
- Sediakan tindakan untuk mencoba kembali.
- Jangan menampilkan mock product.
- Jangan menganggap data berhasil dimuat.
- Pertahankan tampilan aplikasi agar tetap stabil.

### 8.3 Empty State

Ketika API berhasil tetapi tidak mengembalikan produk:

- Tampilkan empty state.
- Berikan keterangan bahwa belum ada produk tersedia.
- Jangan membuat produk pengganti.

### 8.4 Availability

Gunakan field `availability` sebagai sumber informasi ketersediaan produk.

Ketentuan:

- Produk yang tidak tersedia tidak boleh ditampilkan seolah-olah tersedia.
- Tindakan pembelian harus mengikuti status ketersediaan.
- Jangan mengarang jumlah stok.
- Gunakan informasi stok hanya apabila tersedia pada response.

### 8.5 Price Handling

Gunakan:

- `price` sebagai harga normal.
- `sale_price` sebagai harga promosi apabila berlaku.
- `sale_price_effective_date` untuk memeriksa periode promosi apabila nilainya tersedia.

Ketentuan:

1. Jangan mengarang harga.
2. Jangan mengubah harga dari response API.
3. Jangan menerapkan harga promosi di luar periode yang berlaku.
4. Jangan menampilkan harga promosi apabila tidak valid.
5. Pastikan perhitungan subtotal mengikuti harga variant yang dipilih dan kuantitas.

### 8.6 Image Handling

- Gunakan `image_link` sebagai gambar utama variant.
- Gunakan `additional_image_link` untuk gambar tambahan.
- Jangan mengganti gambar dengan foto produk buatan.
- Jika gambar gagal dimuat, tampilkan placeholder visual tanpa mengarang data produk.

### 8.7 Data Integrity

- Pertahankan ID produk dan variant.
- Jangan mengubah `item_group_id`.
- Jangan menggabungkan variant yang berbeda.
- Jangan membuat data produk baru.
- Jangan menghilangkan informasi API yang diperlukan oleh fitur aplikasi.

---

## 9. Implementation Rules

### 9.1 Component Architecture

- Gunakan arsitektur komponen modular.
- Pisahkan komponen UI dan logika data.
- Gunakan reusable components.
- Hindari duplikasi kode.
- Hindari komponen yang terlalu besar.
- Pertahankan struktur tree aplikasi.

### 9.2 State Management

Gunakan pengelolaan state yang sesuai untuk:

- Data produk.
- Product variants.
- Selected variant.
- Cart.
- Kuantitas produk.
- Navigasi.
- Loading state.
- Error state.
- Overlay state.

Jangan membuat state yang menghasilkan data produk palsu.

### 9.3 API Management

Pisahkan pengelolaan API dari komponen UI.

Pastikan:

- Request API memiliki penanganan error.
- Response API divalidasi sebelum digunakan.
- Loading state dapat dikontrol.
- Data produk dapat digunakan oleh halaman yang membutuhkan.
- Tidak ada request API yang tidak diperlukan.

### 9.4 Navigation

Pastikan navigasi antarhalaman berjalan konsisten.

Halaman App:

- Home.
- Shop.
- Profile.

Halaman Standalone:

- ProductDetail.
- Cart.
- Checkout.
- OrderDetail.

Gunakan navigasi yang sesuai dengan struktur aplikasi dan hindari navigasi yang menyebabkan layout utama rusak.

### 9.5 Backend Constraints

- Jangan mengubah database Supabase.
- Jangan membuat tabel baru tanpa persetujuan.
- Jangan membuat Edge Function baru tanpa persetujuan.
- Jangan mengubah kontrak endpoint `trx-products`.
- Jangan mengasumsikan endpoint transaksi sudah tersedia.
- Jangan mengimplementasikan pembayaran nyata tanpa integrasi yang ditentukan.
- Identifikasi dependensi backend yang belum tersedia.

### 9.6 Data Source Priority

Urutan sumber data:

1. Supabase Edge Function yang telah ditentukan.
2. Kontrak API tambahan yang secara resmi diberikan.
3. State frontend untuk interaksi lokal yang memang dapat dilakukan tanpa backend.

Data produk tidak boleh berasal dari mock, dummy, atau hardcoded product.

---

## 10. Validation & Quality Control

### 10.1 UI Validation

Periksa:

- Layout mobile-first.
- Maksimum lebar 500px.
- Root menggunakan flex column.
- Root memiliki overflow hidden.
- MainContent menggunakan flex-1.
- MainContent dapat di-scroll.
- Header tidak fixed.
- BottomNav tidak fixed.
- BottomAction tidak fixed.
- Tidak terjadi horizontal overflow.
- Tampilan konsisten pada halaman App dan Standalone.

### 10.2 API Validation

Periksa:

- Endpoint dapat diakses.
- Response dapat dibaca.
- Struktur response sesuai kontrak.
- Field penting tersedia.
- Error response ditangani.
- Loading state berjalan.
- Empty state berjalan.

### 10.3 Product Validation

Periksa:

- Produk dikelompokkan berdasarkan `item_group_id`.
- Produk dengan kelompok berbeda tidak tercampur.
- Variants berasal dari record API.
- ID variant dipertahankan.
- Warna dan ukuran sesuai data.
- Harga sesuai data API.
- Gambar mengikuti variant.
- Availability ditampilkan dengan benar.

### 10.4 Functional Validation

Periksa:

- Navigasi halaman.
- Product Detail.
- Pemilihan variant.
- Penambahan produk ke Cart.
- Perubahan kuantitas.
- Penghapusan item.
- Perhitungan subtotal.
- Navigasi ke Checkout.
- Tampilan Order Detail.
- Navigasi Profile.

Fitur yang membutuhkan backend harus ditandai belum terintegrasi apabila kontrak API belum tersedia.

### 10.5 Acceptance Criteria

Aplikasi dinyatakan memenuhi spesifikasi apabila:

1. Struktur tree sesuai dokumen.
2. Layout mengikuti ketentuan mobile-first.
3. Endpoint `trx-products` digunakan sebagai sumber data produk.
4. Produk dikelompokkan berdasarkan `item_group_id`.
5. Struktur variants sesuai spesifikasi.
6. Tidak ada mock product atau dummy product.
7. Loading, error, dan empty state tersedia.
8. Navigasi halaman berjalan.
9. Komponen UI dapat digunakan kembali.
10. Tidak ada perubahan backend tanpa persetujuan.
11. Fitur yang belum memiliki backend tidak diklaim sudah berfungsi.
12. Hasil validasi dilaporkan secara transparan.

---

## 11. Output Requirements

### 11.1 Output Implementasi

Hasil pekerjaan harus mencakup:

- Aplikasi TRXApps.
- Struktur komponen.
- Struktur halaman.
- Integrasi API produk.
- Pengelolaan product grouping.
- Pengelolaan variants.
- UI states.
- Navigasi aplikasi.
- Dokumentasi implementasi.

### 11.2 Output Dokumentasi

Sertakan:

1. Ringkasan implementasi.
2. Struktur folder dan file.
3. Daftar komponen.
4. Daftar halaman.
5. Penjelasan integrasi API.
6. Penjelasan struktur product dan variants.
7. Daftar fitur yang telah selesai.
8. Daftar fitur yang belum tersedia.
9. Hasil validasi.
10. Catatan dependensi backend.

### 11.3 Output Format

- Seluruh spesifikasi dan hasil dokumentasi harus menggunakan Markdown.
- Struktur dokumen harus rapi dan konsisten.
- Gunakan heading, tabel, dan code block jika diperlukan.
- Jangan memberikan penjelasan yang tidak berkaitan dengan aplikasi.
- Jangan menghilangkan informasi teknis yang sudah ditentukan.

### 11.4 Instruksi Akhir

Bangun TRXApps berdasarkan spesifikasi ini.

Prioritaskan kesesuaian arsitektur, konsistensi UI/UX, integritas data produk, dan kualitas implementasi.

**Ketentuan yang tidak boleh dilanggar:**

- Jangan menggunakan mock product.
- Jangan mengubah endpoint `trx-products`.
- Jangan mengubah struktur `item_group_id` dan variants.
- Jangan mengarang data produk.
- Jangan mengarang kontrak backend.
- Jangan mengubah database atau backend tanpa persetujuan.
- Jangan mengklaim fitur berfungsi apabila belum terintegrasi dan tervalidasi.

Jika menemukan kebutuhan yang belum didefinisikan, identifikasi dan laporkan sebelum mengambil keputusan implementasi.

**Hasil akhir harus berupa aplikasi Online Store TRXApps yang mengikuti seluruh spesifikasi dalam dokumen ini.**


---

## 11.5 Technical Refinement Requirements

Ketentuan berikut memperjelas dan melengkapi bagian 1–10. Seluruh ketentuan asli pada bagian 1–11 tetap berlaku. Jika terdapat konflik, jangan memilih secara diam-diam: laporkan konflik dan minta keputusan pengguna.

### 11.5.1 Approval Gates & Change Control

Gunakan approval gates berikut:

1. **Gate A — Readiness Audit:** periksa spesifikasi, kemampuan Gemini Canvas, struktur proyek yang tersedia, endpoint API, dan dependensi.
2. **Gate B — Implementation Plan:** sajikan arsitektur, daftar file/modul, urutan implementasi, risiko, serta dependensi yang belum tersedia.
3. **Gate C — UI/UX Approval:** sajikan rancangan visual dan design tokens sebelum membangun seluruh halaman.
4. **Gate D — Module Approval:** implementasikan modul secara bertahap setelah ruang lingkup modul disetujui.
5. **Gate E — Integration Approval:** sebelum mengubah database, Edge Function, endpoint, konfigurasi proyek, atau layanan eksternal, minta persetujuan eksplisit.
6. **Gate F — Final Acceptance:** laporkan hasil pengujian dan keterbatasan sebelum menyatakan pekerjaan selesai.

Persetujuan pada satu gate tidak otomatis menjadi persetujuan untuk perubahan pada gate lain. Jangan mengubah branch utama, konfigurasi produksi, database, atau backend tanpa persetujuan eksplisit. Jika lingkungan kerja menyediakan Git, gunakan branch kerja terpisah dan laporkan branch serta commit yang dibuat. Jangan melakukan merge tanpa persetujuan.

Jika Gemini Canvas tidak mendukung suatu kemampuan atau dependensi, jelaskan keterbatasannya dan minta keputusan. Jangan diam-diam mengganti platform atau arsitektur.

### 11.5.2 Feature Readiness & Functional Status

Setiap fitur wajib memiliki status yang jelas:

| Status | Definisi |
|---|---|
| UI Ready | Tampilan tersedia, belum tentu memiliki interaksi lengkap |
| Frontend Functional | Interaksi frontend berjalan menggunakan data/state yang sah |
| Backend Integrated | Terhubung ke kontrak backend yang tersedia dan telah diuji |
| Blocked | Belum dapat diselesaikan karena dependensi atau keputusan belum tersedia |
| Not Implemented | Belum dikerjakan |

Jangan menyatakan fitur selesai hanya karena halaman atau tombolnya sudah tampil. Untuk fitur yang belum memiliki kontrak backend, implementasikan hanya bagian UI atau interaksi lokal yang aman. Tandai status integrasinya secara eksplisit dan jangan mengirim request ke endpoint yang dikarang.

### 11.5.3 Design Tokens & Accessibility

Sebelum implementasi UI, definisikan satu sumber design tokens yang digunakan bersama oleh seluruh halaman dan komponen.

Design tokens minimal mencakup:
- Color: primary, secondary, background, surface, text, muted, border, success, warning, danger.
- Typography: font family, ukuran, weight, line-height, dan letter spacing.
- Spacing scale.
- Border radius dan border width.
- Elevation/shadow.
- Ukuran icon dan ukuran minimum area sentuh.
- Lebar konten dan breakpoint.

Jangan membuat nilai visual berbeda secara acak di setiap komponen. Nilai yang belum ditentukan harus diusulkan pada tahap UI/UX Approval.

Gunakan elemen semantik yang sesuai. Semua kontrol interaktif harus memiliki label yang dapat dipahami. Sediakan focus state yang terlihat, kontras yang memadai, dan feedback untuk loading, sukses, error, disabled, serta selected state. Jangan mengandalkan warna saja untuk menyampaikan status.

### 11.5.4 Technology Stack & Layer Architecture

Gunakan React dan TypeScript sebagai baseline implementasi frontend apabila didukung oleh lingkungan Gemini Canvas yang tersedia. Jangan mengasumsikan Vite, router, package manager, atau library tambahan tersedia sebelum memeriksa kemampuan dan struktur proyek.

Sebelum implementasi, laporkan stack aktual yang tersedia dan usulan dependensi. Jangan memasang atau mengganti dependensi tanpa kebutuhan yang jelas.

Pisahkan tanggung jawab aplikasi menjadi tiga lapisan:

1. **Presentation Layer:** halaman, layout, dan reusable UI components.
2. **Application Layer:** navigasi, state, cart, selected variant, dan business logic frontend.
3. **Data Layer:** API client, response validation, pemetaan model, dan repository.

Komponen UI tidak boleh menyebarkan request API atau aturan pemetaan data ke banyak tempat.

Tetapkan route map sebelum implementasi. Setiap route harus memiliki tujuan, layout (App atau Standalone), parameter, dan perilaku navigasi kembali yang jelas. Tangani direct navigation, refresh, unknown route, serta browser back/forward sesuai kemampuan platform.

### 11.5.5 API Contract & Request Rules

Endpoint trx-products adalah sumber data katalog yang telah ditentukan. Perlakukan kontrak aktual endpoint sebagai otoritas.

Sebelum integrasi:
1. Periksa endpoint dari lingkungan yang diizinkan.
2. Catat HTTP method, response status, content type, headers yang benar-benar diperlukan, bentuk response sukses, dan bentuk error.
3. Verifikasi apakah response berupa array langsung atau objek pembungkus. Jangan mengasumsikan salah satunya tanpa bukti.
4. Validasi tipe data dan field sebelum memetakan response.
5. Catat field wajib, opsional, nullable, serta nilai enum yang benar-benar ditemukan.
6. Jika endpoint tidak dapat diperiksa, laporkan sebagai dependensi yang belum tervalidasi. Jangan mengarang kontrak.

Gunakan konfigurasi no-JWT yang telah ditentukan untuk endpoint ini. Jangan menambahkan Supabase Auth, JWT, atau mekanisme autentikasi lain untuk membaca katalog apabila kontrak endpoint tidak memerlukannya. Jangan mengekspos secret atau service-role key di frontend.

Jangan mengubah URL, method, headers, kontrak, atau perilaku Edge Function. Jika perubahan backend diperlukan, hentikan pekerjaan terkait dan minta persetujuan.

Untuk request:
- Gunakan timeout yang wajar dan dapat ditangani.
- Hindari request duplikat yang tidak diperlukan.
- Sediakan retry hanya untuk kegagalan sementara yang aman diulang.
- Jangan melakukan retry tanpa batas.
- Bedakan network error, HTTP error, dan invalid response.
- Jangan mencatat secret atau data pelanggan ke console.

### 11.5.6 Product Grouping & Mapping Rules

Aturan pemetaan harus deterministik:

1. item_group_id menjadi kunci pengelompokan produk.
2. Setiap record API tetap menjadi satu variant dan mempertahankan id aslinya.
3. Jangan menggabungkan record dari kelompok berbeda.
4. Jangan membuat ID variant atau data variant baru.
5. Jangan menghapus variant hanya karena warna atau ukuran sama.
6. Jika item_group_id kosong atau tidak valid, jangan menggabungkannya ke kelompok lain. Tandai record bermasalah dan laporkan.
7. Jika ID variant duplikat, jangan memilih salah satu secara diam-diam. Laporkan konflik dan cegah tindakan pembelian untuk record yang ambigu.
8. Field informasi produk utama seperti title, description, brand, dan product_type harus dipetakan berdasarkan kebijakan yang disetujui. Jika nilai antar-record dalam satu grup berbeda, laporkan konflik; jangan memilih nilai secara acak.
9. Variant default hanya boleh dipilih berdasarkan aturan yang ditentukan dan data yang valid. Jangan mengasumsikan variant pertama selalu tersedia.
10. Pertahankan field API yang diperlukan meskipun belum ditampilkan pada UI.

Sebelum implementasi final, sajikan contoh pemetaan berbasis struktur field (bukan data produk buatan) untuk mendapatkan persetujuan.

### 11.5.7 Price, Currency & Promotion Rules

- Perlakukan nilai harga API sebagai data numerik sesuai kontrak; validasi tipe dan nilai sebelum perhitungan.
- Jangan mengubah nilai harga sumber.
- Gunakan currency dari kontrak API apabila tersedia.
- Jika currency tidak tersedia atau tidak jelas, minta keputusan sebelum menentukan format mata uang.
- sale_price hanya digunakan jika valid dan periode promosi pada sale_price_effective_date berlaku.
- Jika format tanggal, timezone, atau aturan periode promosi tidak jelas, jangan menganggap promosi aktif.
- Jangan menampilkan harga promosi jika nilainya tidak valid, negatif, atau lebih tinggi dari harga normal.
- Tentukan satu fungsi terpusat untuk menghitung harga efektif agar ProductCard, ProductDetail, Cart, dan Checkout menampilkan nilai konsisten.
- Format tampilan harga tidak boleh mengubah nilai dasar yang digunakan dalam perhitungan.

### 11.5.8 API Example Safety

Semua contoh JSON pada dokumen ini hanya menjelaskan bentuk field dan tipe data. Contoh tersebut bukan katalog, fixture runtime, seed data, atau sumber fallback.

Jangan pernah menyalin nilai contoh seperti nama produk, ID contoh, URL placeholder, harga contoh, maupun stok contoh ke aplikasi. Untuk pengujian, gunakan response aktual yang diambil dari endpoint atau fixture sintetis yang secara eksplisit dipisahkan dari build/runtime produksi.

### 11.5.9 Cart Persistence & Integrity

Selama backend cart belum tersedia, cart boleh dikelola secara lokal di frontend.

1. Gunakan ID variant sebagai identitas utama item cart.
2. Item dengan ID variant sama dapat menambah kuantitas; variant berbeda harus tetap menjadi item berbeda.
3. Simpan snapshot minimum yang diperlukan untuk tampilan, tetapi jangan memperlakukan harga snapshot sebagai harga otoritatif untuk transaksi.
4. Jika persistence diperlukan, gunakan penyimpanan lokal yang sesuai dengan kemampuan platform dan jelaskan perilaku saat refresh.
5. Validasi kembali ketersediaan dan harga dari sumber backend sebelum transaksi nyata apabila kontrak checkout tersedia.
6. Jangan mengklaim cart tersinkron lintas perangkat tanpa backend.
7. Jangan mengirim data cart ke endpoint yang belum ditentukan.
8. Tetapkan perilaku untuk quantity nol, quantity negatif, item unavailable, dan data variant yang tidak lagi ditemukan.
9. Penghapusan item dan perubahan quantity harus memiliki feedback yang jelas.
10. Jangan menghapus cart setelah tindakan checkout gagal.

### 11.5.10 Customer & Personal Data

Jangan membuat sistem autentikasi, penyimpanan pelanggan, atau pengelolaan sesi baru tanpa kontrak dan persetujuan. Minimalkan data pelanggan yang disimpan di frontend. Jangan menyimpan password, token rahasia, atau informasi sensitif di localStorage.

### 11.5.11 Coding Standards & Error Boundaries

- Gunakan TypeScript types/interfaces untuk model API, product group, variant, cart item, dan UI state.
- Pisahkan API DTO dari model frontend apabila struktur keduanya berbeda.
- Validasi data eksternal saat masuk ke Data Layer.
- Hindari penggunaan any tanpa alasan yang terdokumentasi.
- Gunakan penamaan konsisten dan fungsi dengan tanggung jawab tunggal.
- Tangani error pada batas yang tepat agar satu kegagalan tidak merusak seluruh aplikasi.
- Hindari efek samping di dalam komponen presentasional.
- Jangan menyembunyikan error dengan fallback yang membuat data tidak valid tampak benar.

Fitur yang belum memiliki backend tidak boleh mengirim request palsu. Tampilkan status yang sesuai, nonaktifkan tindakan yang tidak dapat diselesaikan, atau sediakan alur lokal hanya jika aman dan dijelaskan kepada pengguna. Jangan menggunakan tombol aktif yang tidak memiliki aksi nyata. Jangan memberikan notifikasi sukses jika operasi belum benar-benar berhasil.

### 11.5.12 State Management Rules

Gunakan satu sumber state yang konsisten untuk data katalog, selected variant, cart, navigasi, dan overlay. Hindari duplikasi state yang dapat saling berbeda.

Tentukan dengan jelas:
- State server/API: data katalog dan status request.
- State aplikasi: cart, selected variant, dan navigasi.
- State UI sementara: modal, drawer, toast, dan loading lokal.

Jangan menganggap state frontend sebagai bukti bahwa data telah tersimpan di backend.

### 11.5.13 Automated & End-to-End Testing

Lakukan pengujian sesuai kemampuan lingkungan. Laporkan pengujian yang benar-benar dijalankan, bukan hanya daftar rencana.

Cakupan minimum:
- **Unit tests:** grouping, mapping, pemilihan variant, harga efektif, subtotal, dan cart quantity.
- **API contract tests:** response sukses, response kosong, field nullable, tipe data salah, HTTP error, dan network error.
- **Integration tests:** aliran API ke Shop, Product Detail, dan Cart.
- **UI tests:** navigasi, selected state, loading, error, empty, disabled, dan interaksi utama.
- **Responsive tests:** viewport mobile dan desktop, overflow horizontal, serta scrolling.
- **Regression tests:** pastikan perubahan modul tidak merusak halaman dan komponen lain.

Jika framework test tidak tersedia, laporkan keterbatasan dan lakukan pemeriksaan manual yang dapat diverifikasi. Jangan mengklaim test lulus tanpa hasil eksekusi.

### 11.5.14 Final Verification Checklist

Sebelum menyatakan selesai, verifikasi:
1. Tidak ada produk mock/dummy dalam runtime.
2. Tidak ada endpoint atau kontrak backend yang dikarang.
3. ID dan grouping produk tetap utuh.
4. Harga dan availability tidak dimanipulasi.
5. Semua tombol yang aktif memiliki perilaku nyata.
6. Fitur yang belum terintegrasi diberi status yang benar.
7. Tidak ada perubahan database/backend tanpa persetujuan.
8. Tidak ada error kritis yang belum dilaporkan.
9. Dokumentasi sesuai implementasi aktual.
10. Semua klaim hasil pengujian didukung bukti eksekusi.

### 11.5.15 Implementation Status Report

Laporan akhir harus membedakan:
- Selesai dan telah diuji.
- Selesai secara UI tetapi belum terintegrasi backend.
- Berfungsi secara lokal di frontend.
- Terblokir oleh dependensi.
- Belum diimplementasikan.

Sertakan bukti pengujian yang relevan, daftar file yang dibuat/diubah, dependensi yang ditambahkan, serta perubahan Git (branch dan commit) apabila tersedia.
