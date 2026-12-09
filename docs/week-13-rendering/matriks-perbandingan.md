# Matriks Perbandingan Strategi Rendering Modern

**Tanggal:** 2026-12-09

**Penyusun:** Nurfadilah, 60900124008

**Proyek / Repositori:** tokokampus-rendering-lab (Next.js 14, App Router), https://github.com/dilafadilah15/tokokampus-rendering-lab

## 1. Tabel Perbandingan Strategi Rendering

| Dimensi Evaluasi | CSR (Client-Side Rendering) | SSR (Server-Side Rendering) | SSG (Static Site Generation) | ISR (Incremental Static Regeneration) |
| :--- | :--- | :--- | :--- | :--- |
| Mekanisme Kerja Utama | Pada /baseline-csr, server hanya mengirim HTML kerangka dan JavaScript. Produk baru tampil setelah browser selesai mengambil data dari `/api/products`, yang memakan 1,53 detik. | Pada /ssr, HTML disusun server di setiap permintaan. Server menunggu data 900 ms sebelum mengirim HTML, sehingga halaman baru mulai tampil setelah itu. | Pada /ssg, HTML sudah dibuat saat `npm run build`. Timestamp tidak berubah saat di-refresh, artinya halaman yang sama disajikan ke semua pengunjung. | Pada /isr, HTML dibuat saat build lalu disusun ulang tiap 30 detik di latar belakang. Selama proses itu pengunjung tetap menerima versi cache yang lama. |
| Peran Hydration, Streaming, & Caching | Seluruh tampilan dibangun di browser. Hanya file JS dan CSS yang disimpan di cache browser, sedangkan respons API diset `no-store` sehingga data selalu diambil ulang. | HTML dikirim lengkap lalu di-hydrate. Rute /streaming memakai Suspense: info produk tampil lebih dulu dan ulasan menyusul sekitar 1,8 detik kemudian. Rute /ssr tidak memakai cache HTML (`force-dynamic`). | HTML statis di-hydrate di browser dan dapat disimpan di CDN, sehingga server tidak ikut bekerja saat ada pengunjung. | HTML disimpan di cache dan diperbarui dengan pola stale-while-revalidate. Pada proyek ini jedanya 30 detik, dan pembaruan juga bisa dipicu manual (on-demand). |
| Dampak ke Core Web Vitals (LCP, INP, CLS) | **LCP:** 1,5 s. Elemen LCP-nya teks kerangka yang sudah ada di HTML, bukan daftar produk, sehingga fetch yang lambat tidak ikut terhitung.<br>**INP:** 376 ms akibat proses berat 280 ms saat tombol diklik.<br>**CLS:** 0,122 akibat banner yang muncul terlambat dan menggeser konten. | **LCP:** diperkirakan tertahan oleh TTFB karena server menunggu data 900 ms.<br>**INP:** diperkirakan baik selama hydration tidak berat.<br>**CLS:** diperkirakan rendah karena isi halaman sudah ada di HTML awal.<br>(Belum diukur.) | **LCP:** diperkirakan paling cepat karena HTML siap dan TTFB kecil.<br>**INP:** diperkirakan baik karena JavaScript yang dijalankan sedikit.<br>**CLS:** diperkirakan rendah.<br>(Belum diukur.) | **LCP:** 2,3 s, lebih lambat dari baseline walaupun TTFB hanya 20,98 ms. Penyebabnya belum dipastikan.<br>**INP:** TBT 560 ms.<br>**CLS:** 0. |
| Kesiapan SEO | **Rendah.** HTML awal belum berisi produk, sehingga konten baru terbaca setelah JavaScript dijalankan. | **Tinggi.** Produk dan stok sudah ada di HTML dan selalu terbaru. | **Tinggi.** Konten sudah lengkap di HTML dan dimuat sangat cepat. | **Tinggi.** Konten sudah lengkap di HTML dan diperbarui berkala. |
| Beban Server & Infrastruktur | Server tidak menyusun halaman, sehingga hosting murah. Beban pindah ke browser pengguna dan ke API. | CPU dan RAM terpakai di setiap permintaan, jadi biaya naik mengikuti jumlah pengunjung. | Tidak ada pekerjaan server saat ada pengunjung. Biayanya ada di waktu build dan CDN. | Sangat ringan. Server hanya bekerja saat halaman dibuat ulang, bukan di setiap permintaan. |
| Kesesuaian Frekuensi Perubahan Data | Dinamis dan interaktif (data tiap pengguna) | Real-time atau sangat dinamis | Statis (jarang berubah) | Periodik (berubah tiap menit, jam, atau hari) |
| Kelebihan Utama | 1. Interaksi kaya setelah halaman termuat.<br>2. Server sederhana.<br>3. Cocok untuk halaman yang butuh login. | 1. Data selalu terbaru.<br>2. SEO baik.<br>3. Bisa dipadukan dengan streaming. | 1. Paling cepat.<br>2. Biaya hosting rendah.<br>3. Mudah disimpan di CDN. | 1. Cepat seperti SSG.<br>2. Data tetap diperbarui tanpa build ulang.<br>3. Beban server rendah. |
| Kekurangan / Trade-off Utama | 1. Produk tampil lambat karena menunggu JavaScript dan API.<br>2. SEO lemah.<br>3. CLS dan INP buruk jika tidak dioptimalkan, seperti terlihat pada baseline. | 1. TTFB lebih tinggi.<br>2. Beban server besar.<br>3. Sulit disimpan di cache. | 1. Data basi sampai build ulang.<br>2. Build makin lama kalau halaman banyak.<br>3. Tidak cocok untuk data real-time. | 1. Pengunjung bisa melihat data lama sampai pembaruan selesai.<br>2. Pengaturan cache lebih rumit.<br>3. Data tidak real-time. |
| Contoh Halaman di Proyek (Cocok) | Keranjang belanja dan halaman akun atau pesanan pengguna. | /ssr (Flash Sale dan stok real-time) dan hasil pencarian. | /ssg (Panduan belanja dan garansi), FAQ, dan halaman tentang kami. | /isr (Katalog produk) dan halaman detail produk. |
| Contoh Halaman di Proyek (Tidak Cocok) | Katalog produk publik seperti /baseline-csr: produk baru muncul setelah sekitar 1,5 s dan SEO-nya lemah. | Halaman panduan dan garansi: isinya tidak berubah tetapi tetap disusun ulang di setiap permintaan. | Flash sale dan stok real-time: datanya cepat basi. | Flash sale yang stoknya harus akurat sampai hitungan detik, dan keranjang pribadi. |

## 2. Analisis Trade-off pada Konteks Proyek

Tantangan terbesar TokoKampus adalah menjaga halaman tetap cepat dimuat sekaligus menampilkan data yang masih segar. Pada baseline, rute CSR memiliki TBT 1.970 ms, INP 376 ms, dan CLS 0,122, sedangkan rute ISR memiliki TBT 560 ms dan CLS 0. Halaman publik seperti katalog dan panduan perlu cepat dan mudah ditemukan mesin pencari, sehingga lebih cocok disusun di server atau dibuat statis. Halaman yang bergantung pada data pengguna, seperti keranjang, masih wajar disusun di browser.

Untuk kesegaran data, SSG paling cepat tetapi datanya baru berubah setelah build ulang. ISR menjadi jalan tengah untuk katalog yang berubah berkala. SSR hanya dipakai untuk halaman yang datanya harus selalu terbaru, seperti stok flash sale, dengan konsekuensi TTFB yang lebih tinggi. Analisis ini menjadi dasar keputusan pada dokumen ADR-001-rendering-strategy.md.

## 3. Referensi

- Dokumentasi Next.js (Rendering dan Caching): https://nextjs.org/docs
- Core Web Vitals, web.dev: https://web.dev/articles/vitals
- Materi Pekan 13, Analisis Strategi Rendering Modern: https://courses.arctri.cloud/PL/Pekan-13_Analisis_Strategi_Rendering_Modern.html
- Hasil pengukuran: ./baseline-profiling/laporan-profiling.md