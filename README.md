# WebGIS Leaflet — Catatan Praktikum

Izdihar Izzan Wibowo — J0403241016

Syarat dosen: **satu file HTML** berisi **titik, poligon, dan basemap**. Internet praktikum terbatas.

---

## 1. Ringkasan

| Hal | Keterangan |
|---|---|
| File utama | `WebGIS_J0403241016_IzdiharIzzanWibowo.html` (satu file, double-click langsung jalan) |
| Library | Leaflet 1.9.4, **sudah tertanam** di dalam HTML (tidak perlu internet) |
| Basemap | Esri Topografi (**butuh internet**, satu-satunya komponen yang online) |
| Data | GeoJSON ditulis **inline** sebagai variabel JavaScript |
| Data contoh | Baranangsiang (poligon), Vihara (titik), Jalan Kolektor (garis, opsional) |

Kalau internet mati: titik, poligon, dan garis tetap tampil. Basemap kosong dan muncul kotak kuning "Basemap gagal dimuat".

---

## 2. Kenapa inline, bukan fetch

| Cara | Kode | File | Double-click |
|---|---|---|---|
| Fetch/import | `fetch("data/x.geojson")` | HTML + `.geojson` terpisah | Diblokir browser di `file://` |
| **Inline** | `var dataPoligon = {...};` | **1 file HTML** | Jalan |

Browser memblokir `fetch()` ke file lokal lewat `file://`. Inline tidak melewati `fetch()`, jadi aman.
Jawaban singkat kalau ditanya dosen: *GeoJSON disimpan sebagai variabel JavaScript, lalu dibaca `L.geoJSON(variabel)` oleh Leaflet.*

---

## 3. Alur saat praktikum

### A. Data sudah GeoJSON
1. Buka file `.geojson` di VS Code, `Ctrl+A`, `Ctrl+C`.
2. Cek koordinat. Harus seperti `[106.8, -6.5]` (lng, lat). Angka ratusan ribu berarti masih UTM, reproject dulu (lihat B).
3. Di HTML, cari bagian `DATA — PASTE ISI FILE .geojson DI SINI`.
4. Hapus isi di antara `=` dan `;`, lalu `Ctrl+V`:
   ```js
   var dataPoligon = <paste di sini>;
   ```
5. Ulangi untuk `dataTitik` (dan `dataGaris` kalau ada).

### B. Data masih Shapefile (atau KML/GPKG)
1. QGIS: **Layer → Add Layer → Add Vector Layer** → pilih `.shp` → **Add**.
2. Cek nama kolom: klik kanan layer → **Open Attribute Table**. Catat kolom nama (misal `NAMOBJ`).
3. Kalau hanya sebagian fitur yang dipakai: **Select Features by Value / Expression**, lalu centang **Save only selected features** saat export.
4. Klik kanan layer → **Export → Save Features As…**
   - Format: `GeoJSON`
   - CRS: `EPSG:4326 - WGS 84` (wajib)
   - Layer Options → `COORDINATE_PRECISION` = `6` (file lebih kecil)
5. Lanjut ke langkah A.

### C. Tidak ada data garis
Ganti jadi `var dataGaris = null;`. Layer dan legendanya otomatis hilang.

### D. Sesuaikan pengaturan layer
Di bagian `1. PENGATURAN LAYER` pada `main script`:

| Properti | Fungsi |
|---|---|
| `name` | Nama di legenda dan kontrol layer |
| `color` | Warna layer |
| `label` | Kolom untuk judul popup (dicoba berurutan) |
| `fields` | Kolom yang tampil di popup. `[]` = semua kolom |
| `fokus: true` | Peta otomatis zoom ke layer ini saat dibuka |

Lalu ubah `<title>` dan `<h1>` sesuai wilayah, simpan, dan double-click.

---

## 4. Struktur kode (6 bagian)

1. **Pengaturan layer**: daftar `LAYERS` (nama, warna, kolom)
2. **Peta + basemap**: `L.map` dan `L.tileLayer` Esri Topografi
3. **Popup**: fungsi `buatPopup`, kolom null disembunyikan
4. **Tampilkan layer**: `L.geoJSON` dengan `style`, `pointToLayer`, `onEachFeature`
5. **Legenda**: dibuat otomatis dari `LAYERS`
6. **Koordinat kursor + peringatan internet**

Inti minimal yang memenuhi syarat:
```js
var map = L.map('map').setView([-6.61, 106.815], 15);

L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}',
  { attribution: 'Tiles © Esri' }).addTo(map);                       // basemap

L.geoJSON(dataPoligon, { style: { color: '#e11d48', fillOpacity: 0.2 } }).addTo(map);   // poligon

L.geoJSON(dataTitik, {
  pointToLayer: (f, ll) => L.circleMarker(ll, { radius: 8, color: '#7c3aed' })
}).addTo(map);                                                        // titik
```

---

## 5. Masalah yang pernah muncul

| Gejala | Penyebab | Solusi |
|---|---|---|
| OSM menampilkan "403 Access blocked" | OSM menolak request dari `file://` | Pakai Esri, atau jalankan lewat Live Server |
| Carto menampilkan "API KEY REQUIRED" | Carto sekarang butuh API key | Pakai Esri |
| Titik/poligon tidak muncul | GeoJSON dimuat pakai `fetch()` di `file://` | Pakai inline |
| Data nyasar ke laut / Antartika | Koordinat masih UTM, atau urutan lat/lng tertukar | Reproject ke EPSG:4326. GeoJSON = `[lng, lat]`, Leaflet = `[lat, lng]` |
| Popup penuh `null` | Banyak kolom kosong | Sudah difilter otomatis; atur `fields` bila perlu |
| Judul popup kosong | Kolom `label` bernilai null | Tambah kolom cadangan, misal `["NAMOBJ","REMARK"]` |
| Peta zoom terlalu jauh | Layer garis ikut menentukan extent | Set `fokus: true` pada layer utama |

---

## 6. Basemap

- Semua basemap tile butuh internet. Satu layar sekitar 300–600 KB, dan browser menyimpan tile yang sudah dimuat (cache).
- Tips: sebelum praktikum, buka file sekali dan geser/zoom area wilayahnya agar tile ter-cache.
- Kalau sinyal jelek, hindari Esri Satelit (paling berat).
- Alternatif offline penuh: export gambar dari QGIS, pasang dengan `L.imageOverlay` (gambar di-embed base64). Zoom terbatas.

---

## 7. Checklist sebelum praktikum

- [ ] File HTML terbuka via double-click dan ketiga layer muncul
- [ ] Basemap Topografi muncul saat ada internet (kotak kuning hilang)
- [ ] Latihan ganti data dari nol memakai data lain (satu kali saja)
- [ ] Hafal alur QGIS: Add Vector Layer, pilih fitur, Export GeoJSON EPSG:4326
- [ ] Tahu nama kolom nama di data (cek Attribute Table)
- [ ] Nama dan NIM sudah benar di header
- [ ] Bawa cadangan: HTML ini di flashdisk / cloud, dan QGIS terpasang

## 8. Sumber data contoh

Berkas `Baranangsiang.geojson`, `Vihara.geojson`, dan `Jalan_Kolektor.geojson`. Atribut mengikuti skema data RBI/BIG (`NAMOBJ`, `REMARK`, `WADMKC`, dst.).
