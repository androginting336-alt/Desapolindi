# GEO PLAN – Simulator Wilayah Geografi 3D

Game simulasi pembangunan wilayah bergaya low-poly. Pemain mengelola miniatur **Desa Sei Mencirim**
(Kec. Sunggal, Kab. Deli Serdang, Sumatera Utara) dan belajar konsep geografi: elevasi, drainase,
tata guna lahan, zonasi, transportasi, dan keseimbangan ekonomi–lingkungan.

> **Semua angka, peta, elevasi, dan koordinat adalah DATA SIMULASI / ilustratif**, bukan data resmi BPS, BIG, atau DEM.

## Fitur
- Peta 3D 56×56 sel (1 sel ≈ 25 m), kamera putar/zoom, terrain mengikuti elevasi model 20–25 mdpl
- Alat bangun: rumah, perdagangan, fasilitas desa, pertanian (sawah, sawit/karet), industri, transportasi, infrastruktur
- Zonasi 7 jenis, 13 layer GIS, alat ukur jarak/luas, editor terrain
- Simulasi ekonomi, penduduk, transportasi, lingkungan, event, kebijakan, misi, level, pencapaian
- Pelajaran geografi + kuis, panduan fungsi
- Simpan banyak proyek (localStorage), laporan otomatis, ekspor PNG / GeoJSON / laporan HTML

## Menjalankan lokal
Tidak perlu build. Buka lewat server statis apa pun:

```bash
npm run dev        # atau: npx serve .
# lalu buka http://localhost:3000
```

## Deploy ke GitHub
```bash
cd geoplan-vercel
git init
git add .
git commit -m "GEO PLAN: prototipe awal"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Deploy ke Vercel
**Lewat dashboard (disarankan):**
1. Buka https://vercel.com/new dan impor repositori GitHub tadi.
2. *Framework Preset*: **Other**. Kosongkan *Build Command* dan *Output Directory*.
3. Klik **Deploy**. Setiap `git push` akan otomatis memperbarui situs.

**Lewat CLI:**
```bash
npm i -g vercel
vercel          # pratinjau
vercel --prod   # produksi
```

## Struktur
```
index.html        # seluruh aplikasi (HTML + CSS + JS)
vendor/three.min.js  # three.js r128 (lisensi MIT, https://threejs.org)
vercel.json       # konfigurasi cache/header
package.json      # skrip dev opsional
```

## Catatan
- Ini **prototipe statis satu file**. Stack lengkap di spesifikasi awal (Next.js, React Three Fiber, MapLibre, Turf.js, Recharts, Supabase) belum diterapkan; grafik memakai SVG ringan dan penyimpanan memakai localStorage peramban.
- Pengaturan grafis (Tinggi/Sedang/Rendah) dan opsi bayangan ada di panel **🏅 Kebijakan**. Jika terasa berat, pilih *Rendah*.
- Ekspor PDF langsung belum ada: gunakan *Cetak / PDF* di jendela laporan atau unduh laporan `.html` lalu cetak ke PDF.
- Tambahkan berkas `LICENSE` sesuai pilihan Anda sebelum mempublikasikan repositori.
