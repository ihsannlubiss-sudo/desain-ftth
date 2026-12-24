[README.md](https://github.com/user-attachments/files/36789756/README.md)
# Auto Design FTTH KMZ

## Overview

**Auto Design FTTH KMZ** adalah aplikasi web yang secara otomatis mendesain jaringan FTTH dari file KMZ berisi Boundary Cluster. Aplikasi menghasilkan struktur KMZ terpisah: **Boundary, Feeder, ODC, Drop Wire, ODP, Precon, dan HC**, kompatibel dengan **Google Earth Pro**.

## Fitur Utama

1. **Membaca & menampilkan Boundary Cluster** dari file KMZ yang diunggah.
2. **Desain jaringan FTTH otomatis**:
   - Penentuan koordinat ODC
   - Penentuan koordinat ODP
   - Jalur kabel Feeder menuju ODC
   - Jalur kabel Drop Wire (ODC → ODP)
   - Jalur kabel Precon (ODP → HC)
3. **Optimasi penempatan perangkat & jalur kabel** berdasarkan persebaran rumah, kondisi geografis, dan efisiensi panjang kabel.
4. **Validasi kapasitas & keterbatasan area**:
   - 1 ODC maksimal 4 ODP
   - 1 ODP maksimal 10 HC (Rumah/Homepass)
   - Semua HC terhubung ke ODP; semua ODP terhubung ke ODC; ODC terhubung ke Feeder jika titik sumber tersedia
   - Semua perangkat & jalur berada dalam Boundary Cluster
   - Minimal jalur kabel saling bersilangan
5. **Validasi & pengeditan desain manual** sebelum ekspor akhir.

## Alur Pengembangan

`Claude → GitHub → Vercel`

1. **Claude** – Membangun aplikasi, algoritma desain otomatis, routing kabel, validasi, dan export KMZ.
2. **GitHub** – Menyimpan dan mengelola seluruh source code + integrasi dengan Vercel.
3. **Vercel** – Deployment agar aplikasi dapat diakses online via browser.

## Teknologi

- **Framework**: Next.js 14
- **Map / Geospatial**: Leaflet, Turf.js, KML parsing (`kml-geojson`), KML export (`geojson-to-kml`)
- **State**: Zustand
- **Build**: TypeScript
- **Deployment**: Vercel

## Struktur Proyek

```
auto-design-ftth/
├── public/assets/
├── src/
│   ├── components/
│   │   ├── map/           # peta interaktif
│   │   ├── upload/        # uploader KMZ
│   │   └── editor/        # editor desain manual
│   ├── lib/
│   │   ├── kmz/           # parse/export KMZ
│   │   ├── geometry/      # hitungan geometri
│   │   ├── network/       # algoritma desain jaringan
│   │   └── utils/
│   ├── hooks/
│   ├── types/
│   ├── store/             # Zustand store
│   ├── app/               # pages & routes
│   │   ├── page.tsx       # upload & preview
│   │   ├── design.tsx     # layar desain otomatis
│   │   └── validate.tsx   # validasi & manual edit
│   └── constants/config.ts
├── package.json
├── tsconfig.json
├── next.config.js
├── README.md
└── .gitignore
```

## Struktur Output KMZ

Hasil ekspor berisi folder terpisah (untuk Google Earth Pro):
- `Boundary/` – poligon Boundary Cluster
- `Feeder/` – jalur Feeder menuju ODC
- `ODC/` – titik ODC
- `Drop Wire/` – jalur ODC → ODP
- `ODP/` – titik ODP
- `Precon/` – jalur ODP → HC
- `HC/` – titik Homepass/Rumah

## Ketentuan Kapasitas

| Elemen | Kapasitas |
|--------|-----------|
| ODC | 1 ODC maks. 4 ODP |
| ODP | 1 ODP maks. 10 HC |
| Feeder | Wajib terhubung jika titik sumber tersedia |

## Cara Menjalankan

```bash
npm install
npm run dev       # http://localhost:3000
npm run build
npm run start
```

## Roadmap Pengembangan

- [ ] Tahap 1: Setup proyek Next.js, struktur folder, TypeScript
- [ ] Tahap 2: KMZ Parser, Geometry Engine, Network Designer, KMZ Exporter
- [ ] Tahap 3: UI Upload/Preview, peta Leaflet, editor manual, validasi
- [ ] Tahap 4: GitHub repository + Vercel deployment
