# 🌴 PalmTag — Penerapan Biometrik Alamiah sebagai Pengganti RFID pada Sistem Ketelusuran Tandan Buah Sawit Rakyat Berbasis Edge-AI

> **Tugas Akhir / Capstone Design Project Teknik Informatika — Universitas Trisakti**  
> **Judul:** Penerapan Biometrik Alamiah sebagai Pengganti RFID pada Sistem Ketelusuran Tandan Buah Sawit Rakyat Berbasis Edge-AI  
> **Kelompok:** PalmTag (5 Personel)

---

## 📌 Latar Belakang & Urgensi Masalah

Di Indonesia, sekitar **41% lahan kelapa sawit nasional dikelola oleh petani swadaya (*independent smallholders*)**. Kendati menguasai porsi lahan yang luas, sumbangsih hasil produksi CPO (*Crude Palm Oil*) mereka baru mencapai sekitar **35–40%** (Ditjenbun, 2024; BPDPKS, 2023). Ketimpangan produktivitas (*yield gap*) ini diperparah oleh:
1. **Regulasi Ketat EUDR (Regulation EU 2023/1115):** Uni Eropa mewajibkan bukti *Traceability to Plantation* (TTP) hingga titik koordinat geospasial presisi. Buah sawit tanpa kepastian asal-usul terancam diboikot oleh Pabrik Kelapa Sawit (PKS) besar.
2. **Kelemahan Kritis Tag Fisik (Paku RFID & Stiker):**
   - **RFID Paku Fisik:** Biaya konsumabel paku mahal (Rp 2.500–Rp 4.000/tandan), alat pembaca mahal, risiko paku keras merusak mesin perontok (*thresher*) dan pelumat (*digester*) di PKS, serta bahaya manuver drone jarak ekstrem 5 cm (Farrell et al., 2020; Teoh et al., 2021).
   - **Tag Visual (QR Code):** Rentan tertutup lumpur kebun, getah, dan lumut, serta mensyaratkan garis pandang (*line-of-sight*) tegak lurus.
3. **Keterbatasan Fasilitas Kebun Rakyat:** Sering berada di area *blank spot* tanpa internet dan kanopi pohon yang tinggi mempersulit pengamatan dari bawah.

---

## 💡 Solusi Inovasi Informatika: PalmTag Smart Vision & Ranging Pod

Kelompok kami **TIDAK membuat wahana drone dari nol** (wahana disediakan oleh kelompok eksternal). Kami merancang **Modul Payload Cerdas (*Smart Vision & Ranging Pod*)** berbiaya rendah, ringan ($< 180\text{ gram}$), dan *plug-and-play* yang dipasang pada drone.

Modul ini menghadirkan inovasi **Virtual RFID berbasis Biometrik Alamiah**:
1. **Rekognisi Biometrik Alamiah Tandan:** Mengidentifikasi karakteristik fisik alami tandan sawit (kerapatan brondolan, rasio bentuk, dan tekstur eksokarp GLCM) dengan model standardisasi foto (jarak $1.5 - 2\text{ m}$ dan normalisasi crop RoI diameter $10\text{ cm}$).
2. **Pembangkitan Bio-UID (Virtual RFID):** Membangkitkan tanda tangan digital unik persisten berbasis hash kriptografis `UUIDv5` tanpa menggunakan paku fisik (Zero Consumable OpEx) dan 100% aman bagi mesin pabrik.
3. **Estimasi Jarak Ganda (Offline & Online):**
   - *Offline:* Sensor Time-of-Flight (ToF VL53L1X) presisi milimeter + estimasi skala visual *pinhole*.
   - *Online:* Telemetri serial MAVLink dari Flight Controller drone (Altitude AGL & heading).
4. **Pencatatan Koordinat Ganda (GPS & Cartesian):**
   - *Global GPS (WGS84):* Kepatuhan audit EUDR dan batas poligon lahan (GeoJSON).
   - *Cartesian Lokal $(X, Y, Z)$ Kanopi:* Posisi relatif sudut tandan pada tajuk $360^\circ$ pohon dan ketinggian pelepah.

---

## 🔄 Rantai Ketelusuran Rantai Pasok (End-to-End Traceability)

```
[1. Drone di Pohon]            [2. Verifikasi di TPH]           [3. Pengangkutan Truk]           [4. Jembatan Timbang PKS]
Inspeksi jarak 1.5-3m  ───►  Mandor foto RoI 10cm     ───►  Penerbitan QR Manifest  ───►  Scan QR & Spot-Check
Ekstraksi Bio-UID + GPS      Cocokkan Biometrik >85%        Bundel Seluruh Bio-UID        Segregated Certified CPO
```

---

## 👥 Tim Pengembang (5 Personel)

| No | Divisi | Nama | NIM | Fokus Deliverable Utama |
|:---:|:---|:---|:---|:---|
| **1** | **SC 2** | **Yustianas Rombon** *(Ketua)* | 064002300015 | **Spatial Positioning & Dual Ranging:** Estimasi jarak ganda (ToF + visual scale + MAVLink) & sistem koordinat GPS-Cartesian. |
| **2** | **SC 1** | **Muhammad Reza Sugiarto** | 064002300035 | **Edge-AI & Biometric Vision:** Model YOLO Nano, ekstraksi fitur biometrik (kerapatan, kontur, tekstur GLCM), dan normalisasi RoI $10\text{ cm}$. |
| **3** | **RD 1** | **Rafael Gala Herlambang** | 064002300036 | **Virtual RFID Engine & Geodatabase:** Mesin Bio-UID (UUIDv5), database SpatiaLite, skema poligon EUDR. |
| **4** | **RPL 1** | **Nuzurul Haqi Fadillah** | 064002300022 | **Farmer Dashboard & Offline PWA:** Aplikasi web offline-first, peta panen. |
| **5** | **RPL 2** | **Miftah Ramadhan** | 064002300028 | **Flight Comm & Multitask Backend:** Bridge serial MAVLink, backend FastAPI. |

---

## 🏗️ Struktur Repositori & Dokumentasi

```
drone_project/
├── PROPOSAL_CAPSTONE.md           ← Naskah lengkap Proposal Capstone Design Project (Markdown)
├── PROPOSAL_CAPSTONE.docx         ← Berkas dokumen Microsoft Word Proposal Capstone
├── README.md                      ← Ringkasan & panduan utama proyek
├── docs/
│   ├── PROJECT_OVERVIEW.md        ← Detail latar belakang, inovasi biometrik, & value proposition
│   ├── SYSTEM_ARCHITECTURE.md     ← Arsitektur komputasi Edge Pi, sensor pod, & diagram data
│   ├── TAGGING_METHODS_COMPARISON.md ← Analisis komparatif 4 metode pelabelan tandan sawit
│   ├── TRACEABILITY_BUSINESS_PROCESS.md ← Flowchart 4 fase rantai nilai TTP & kepatuhan EUDR
│   └── YOLO_DATASET_GUIDE.md      ← Panduan dataset YOLO, standardisasi RoI 10cm, & label pohon
├── hardware/
│   ├── PAYLOAD_DESIGN.md          ← Desain 3D Smart Vision & Ranging Pod non-kontak
│   └── RFID_SPEC.md               ← Spesifikasi teknis Virtual RFID & Bio-UID 128-bit
├── software/
│   ├── PAYLOAD_LOGIC.md           ← Pipeline OpenCV biometrik, ToF ranging, & SpatiaLite
│   └── INTERFACE_DRONE.md         ← Komunikasi MAVLink over serial dengan Flight Controller
├── team/
│   └── TASK_DIVISION.md           ← Matriks tugas 5 personel & jadwal pelaksanaan
└── research/
    └── REFERENCES.md              ← Kajian pustaka lengkap, jurnal IEEE/Elsevier, & regulasi EUDR
```

---

## 💰 Rencana Anggaran Biaya (RAB) Riset BPDP

Rincian lengkap dan file Excel resmi tersedia pada [RAB.md](file:///c:/Users/yusti/.gemini/antigravity-ide/scratch/drone_project/RAB.md) dan [RAB_dan_Kebutuhan_Barang_Project.xlsx](file:///c:/Users/yusti/.gemini/antigravity-ide/scratch/drone_project/RAB_dan_Kebutuhan_Barang_Project.xlsx).

| No | Kategori Pengeluaran (Ketetapan BPDP) | Persentase | Estimasi Biaya (Rp) | Cakupan Komponen Utama |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Peralatan Penunjang** | 30% | Rp 6.000.000 | SBC Raspberry Pi 5 8GB & Active Cooler, Kamera Resmi Pi Cam V2 (8MP IMX219), Dual ToF VL53L1X, GPS Ublox M8N, Power Supply 27W & UBEC 5V 5A, MicroSD 128GB SanDisk Extreme A2 V30, Telemetri UART, Alat Kalibrasi |
| **2** | **Bahan Habis Pakai** | 40% | Rp 8.000.000 | 15 Tandan Sampel Fisik TBS Sawit, Kompensasi Akuisisi 700 Citra Biometrik Petani, Baterai Mandiri Modul (PD 65W), **Housing Sensor ToF, Bracket Kamera & Enclosure Pod Siap Pakai (Ready-made)**, Damping Balls Silikon, Kuota IoT |
| **3** | **Perjalanan** | 15% | Rp 3.000.000 | Transportasi Operasional Lapangan 4x Kunjungan (Trisakti Jakarta – Kebun IPB Jonggol Bogor PP) dan Uang Harian/Konsumsi Tim Peneliti |
| **4** | **Lain-lain** | 15% | Rp 3.000.000 | Langganan Cloud GPU Pelatihan AI (Colab Pro/RunPod), Sewa Server VPS Backend & Database Bio-UID, Administrasi & Penjilidan Laporan, Publikasi Ilmiah & HKI |
| | **TOTAL KESELURUHAN** | **100%** | **Rp 20.000.000** | *(Dua Puluh Juta Rupiah)* |

> *Catatan Pengadaan Awal (Fase 1):* Untuk belanja awal pengembangan (bench-test lab & prototipe AI), dialokasikan **Rp 6.660.000** (atau **Rp 4.560.000** jika memakai opsi RPi 5 4GB) dengan link marketplace Tokopedia terverifikasi pada file spreadsheet `RAB_dan_Kebutuhan_Barang_Project.xlsx` (Sheet 1). Seluruh kebutuhan filamen mentah telah diganti menjadi komponen housing & bracket siap pakai (*ready-made*).
#   T r a c e a b i l i t y _ A g r o _ S a w i t  
 