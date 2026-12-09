# Laporan Baseline Profiling — Pekan 13

**Penyusun:** Nurfadilah, 60900124008

**Proyek:** tokokampus-rendering-lab (Next.js 14, App Router)

**Kondisi pengukuran:** mode produksi (`npm run build` lalu `npm start`), Chrome Incognito, Lighthouse Mobile (kategori Performance dan SEO).

## 1. Hasil Pengukuran

| Metrik | /baseline-csr (CSR) | /isr (ISR, revalidate 30 detik) |
| :--- | :--- | :--- |
| LCP | 1,5 s | 2,3 s |
| TBT | 1.970 ms | 560 ms |
| INP (klik tombol keranjang) | 376 ms | tidak diukur |
| CLS | 0,122 | 0 |
| TTFB (Waiting for server response) | 12,02 ms | 20,98 ms |
| Speed Index | 4,5 s | 2,1 s |

Skor Lighthouse /baseline-csr: Performance 66, SEO 100.

Sumber data: LCP, TBT, CLS, dan Speed Index diambil dari Lighthouse. INP diambil dari tab Performance pada /baseline-csr (CPU 4x slowdown, Slow 4G). TTFB diambil dari tab Network dengan Disable cache aktif.

## 2. Lampiran

![Lighthouse](./lighthouse-baseline-csr.png)

![Flame chart](./performance-flamechart-csr.png)

## 3. Bottleneck Utama

1. **Client-side fetch menunda tampilnya produk.** Pada /baseline-csr, HTML awal hanya berisi kerangka halaman (TTFB 12 ms). Daftar produk baru tampil setelah request `/api/products?delay=1500` selesai, yang memakan 1,53 s pada tab Network. Akibatnya Speed Index mencapai 4,5 s, sedangkan /isr hanya 2,1 s karena HTML-nya sudah berisi produk.
2. **Banner promo tanpa ruang yang disiapkan memicu layout shift.** Banner muncul terlambat (1,8 detik) dan mendorong konten di bawahnya. CLS bernilai 0,122, melewati batas 0,1, sedangkan pada /isr CLS bernilai 0.
3. **Proses berat di main thread saat tombol diklik.** Fungsi `simulateHeavyClientWork` memblokir main thread sekitar 280 ms setiap kali tombol diklik. Di flame chart, proses ini tampak sebagai Long Task (blok merah), dan INP mencapai 376 ms, di atas batas 200 ms. TBT 1.970 ms juga menunjukkan main thread sering terblokir oleh eksekusi JavaScript.

## 4. Catatan Temuan

- LCP /baseline-csr (1,5 s) tergolong baik karena elemen LCP-nya adalah teks kerangka halaman yang sudah ada di HTML awal, bukan daftar produk yang menunggu fetch.
- LCP /isr (2,3 s) lebih lambat daripada baseline. TTFB /isr hanya 20,98 ms sehingga server bukan penyebabnya. Penyebab pastinya belum diverifikasi, dan nilai Lighthouse bisa berbeda antar pengukuran karena memakai simulated throttling.