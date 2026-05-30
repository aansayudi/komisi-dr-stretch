# Komisi Dr. Stretch

Aplikasi web (statis, jalan 100% di browser) untuk menghitung **komisi trainer Dr. Stretch** dari file detail penjualan. Tidak ada data yang dikirim ke server — semua perhitungan terjadi di sisi browser.

## Cara Pakai

1. **Upload Master Data** — file Excel berisi sheet **`Nama Karyawan`** (kolom *Nama Karyawan* & *Outlet Default*) dan **`Nama Layanan`**.
2. **Upload Penjualan** — file `detil_penjualan*.xlsx` (export POS).
3. Sesuaikan parameter bila perlu, lalu klik **Hitung Komisi**.
4. **Export Excel** untuk mengunduh hasil (sheet *Komisi* + *Ringkasan VIP*).

## Logika Perhitungan

- **Nama Layanan & Nama Trainer** di-*split* dari kolom **Nama Produk**.
- Nilai diambil dari kolom **Sub Total**.
- Hanya transaksi berstatus **Lunas** yang dihitung (Refund / Belum Lunas dikecualikan).
- **Insentif Service** = `(Revenue − Variable A) ÷ Pajak × Rate Service`, hanya jika Revenue > Variable A.
- **Komisi VIP** = `(Revenue VIP outlet ÷ Pajak) × Rate VIP ÷ Jumlah Trainer outlet`.
- **THP** = Gaji Pokok + Insentif Service + Komisi VIP.

Parameter default: Gaji Pokok `4.800.000` · Variable A `17.832.320` · Rate Service `30%` · Pajak `÷1.1` · Rate VIP `20%`. Semua bisa diubah di UI.

## Privasi

Data karyawan & penjualan **tidak ditanam** di kode dan **tidak di-commit** ke repository (lihat `.gitignore`). File master di-upload manual setiap kali aplikasi dipakai.

## Menjalankan Lokal

```bash
python3 -m http.server 3000
# buka http://localhost:3000
```

## Teknologi

HTML + CSS + JavaScript murni, [SheetJS](https://sheetjs.com) (via CDN) untuk baca/tulis Excel. Tanpa build step — cocok untuk GitHub Pages.

---
Dibuat untuk PT. Welsome Nobasu Indonesia (Dr. Stretch Indonesia).
