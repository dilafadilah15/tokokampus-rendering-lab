# ADR-001: Pemilihan Strategi Rendering Modern

**Tanggal:** 2026-12-09

**Penyusun:** Nurfadilah, 60900124008

**Proyek / Repositori:** tokokampus-rendering-lab (Next.js 14, App Router), https://github.com/dilafadilah15/tokokampus-rendering-lab

## 1. Context (Konteks & Permasalahan)

### Ringkasan Kebutuhan Aplikasi

- **Jenis Aplikasi:** E-commerce (TokoKampus), yaitu toko online perlengkapan mahasiswa.
- **Kebutuhan SEO:** Tinggi untuk katalog produk, detail produk, dan halaman panduan garansi karena harus mudah ditemukan mesin pencari. Rendah untuk keranjang karena bersifat pribadi.
- **Karakteristik Data:** Katalog produk berubah berkala, stok flash sale berubah real-time, dan halaman panduan hampir tidak pernah berubah.

### Temuan Baseline Profiling (Kondisi Awal)

Detail pengukuran ada di folder [baseline-profiling](./baseline-profiling/).

| Halaman / Rute | Strategi Awal | LCP (detik) | INP (ms) | CLS | Hambatan Utama (Bottleneck) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| /baseline-csr | CSR | 1,5 | 376 | 0,122 | Produk baru tampil setelah fetch 1,53 s, banner terlambat menggeser konten, dan proses berat 280 ms di main thread saat tombol diklik. TBT 1.970 ms. |
| /isr (pembanding) | ISR (30 detik) | 2,3 | tidak diukur | 0 | LCP lebih lambat dari baseline walaupun TTFB hanya 20,98 ms. Penyebab belum diverifikasi. TBT 560 ms. |

## 2. Decision (Keputusan Arsitektur)

Diputuskan untuk memakai pendekatan hybrid rendering dengan pemetaan berikut:

| Halaman / Rute | Strategi Terpilih | Teknik Pendukung (Caching / Streaming / Hydration) |
| :--- | :--- | :--- |
| / (Beranda) dan /ssg (Panduan belanja dan garansi) | SSG | Disajikan dari CDN, tanpa kerja server saat ada pengunjung. |
| /isr (Katalog produk) | ISR | Revalidate 30 detik, ditambah on-demand revalidation saat admin memperbarui produk. Katalog yang sebelumnya CSR (/baseline-csr) dipindahkan ke strategi ini. |
| /ssr (Flash sale dan stok real-time) | SSR | `force-dynamic` agar stok selalu terbaru. |
| /streaming (Detail produk dan ulasan) | SSR + Streaming | React Suspense: info produk dikirim lebih dulu, ulasan menyusul. |
| Interaksi keranjang | CSR (hanya pada komponen interaktif) | Proses berat dipindahkan keluar dari main thread, dan ruang untuk banner dicadangkan agar tidak menggeser konten. |

## 3. Justification (Justifikasi Metrik & Arsitektur)

**Halaman statis (/ dan /ssg) menggunakan SSG:**
- **Alasan Performa:** HTML sudah jadi saat build sehingga tidak ada proses di server saat dibuka. LCP diperkirakan paling cepat di antara semua strategi (belum diukur).
- **Alasan Bisnis/SEO:** Isi panduan dan garansi jarang berubah, sementara halamannya perlu terbaca mesin pencari.

**Katalog produk (/isr) menggunakan ISR:**
- **Alasan Performa:** Pada pengukuran, /isr menghasilkan CLS 0 dan TBT 560 ms, jauh lebih baik daripada CSR (CLS 0,122 dan TBT 1.970 ms). Produk sudah ada di HTML sehingga Speed Index 2,1 s, dibanding 4,5 s pada CSR.
- **Alasan Bisnis/SEO:** Harga dan stok katalog berubah berkala sehingga tidak perlu build ulang, dan HTML yang sudah berisi produk lebih mudah dibaca mesin pencari.

**Flash sale dan detail produk (/ssr dan /streaming) menggunakan SSR:**
- **Alasan Performa:** Stok harus selalu terbaru, sehingga TTFB yang lebih tinggi (server menunggu data sekitar 900 ms di /ssr) diterima sebagai harga yang dibayar. Pada /streaming, bagian ulasan yang lambat tidak menahan tampilnya info produk.
- **Alasan Bisnis/SEO:** Data real-time lebih penting daripada kecepatan cache, dan HTML tetap lengkap untuk mesin pencari.

**Keranjang menggunakan CSR:**
- **Alasan Performa:** Interaksi ini bersifat pribadi dan tidak perlu diindeks. Masalah INP 376 ms disebabkan proses berat di main thread, bukan karena CSR itu sendiri, sehingga perbaikannya ada di kode.
- **Alasan Bisnis/SEO:** SEO tidak dibutuhkan pada halaman pribadi.

## 4. Consequences (Konsekuensi & Mitigasi)

### Dampak Positif

- CLS dan TBT pada katalog diharapkan mendekati hasil /isr (CLS 0, TBT 560 ms), jauh di bawah baseline CSR.
- Beban server berkurang karena katalog dan halaman panduan tidak disusun ulang di setiap permintaan.
- SEO terbantu karena halaman publik sudah berisi konten sejak HTML pertama.

### Dampak Negatif (Trade-off) & Rencana Mitigasi

- **Risiko 1:** Pada ISR, pengunjung bisa melihat data lama sampai 30 detik setelah produk berubah.
  - **Mitigasi:** Memakai on-demand revalidation saat admin memperbarui data produk.
- **Risiko 2:** LCP /isr (2,3 s) lebih lambat daripada baseline, dan penyebabnya belum dipastikan.
  - **Mitigasi:** Mengulang pengukuran Lighthouse beberapa kali dan memeriksa elemen LCP sebelum keputusan ini diterapkan penuh.
- **Risiko 3:** SSR pada /ssr membuat beban server naik seiring jumlah pengunjung.
  - **Mitigasi:** Membatasi SSR hanya untuk halaman yang benar-benar butuh data real-time, dan memakai streaming agar bagian lambat tidak menahan seluruh halaman.
- **Risiko 4:** Pengaturan cache dan revalidate membuat konfigurasi lebih rumit.
  - **Mitigasi:** Mendokumentasikan aturan cache tiap rute di repositori dan mengukur ulang secara berkala dengan Lighthouse.

## 5. Referensi & Lampiran

- Matriks Perbandingan: [matriks-perbandingan.md](./matriks-perbandingan.md)
- Hasil Baseline Profiling: [baseline-profiling](./baseline-profiling/)