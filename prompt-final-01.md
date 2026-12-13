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
