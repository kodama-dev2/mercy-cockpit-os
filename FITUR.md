# Mercy CockpitOS — Spesifikasi Fitur & Konsep UI/UX

Dokumen ini merangkum seluruh rancangan tampilan, fitur Fase 1 (AI Box), fitur Fase 2 (OBD2), perangkat keras yang dibutuhkan, serta batasan teknis untuk aplikasi **Mercy CockpitOS** (Custom Android Car Launcher) yang dirancang khusus untuk layar widescreen **Mercedes-Benz GLC 200 (2022, MBUX 10,25 inci)**.

---

## 1. Target Perangkat & Jalur Implementasi

- **Kendaraan:** Mercedes-Benz GLC 200 tahun 2022 (MBUX / NTG 6, layar tengah horizontal 10,25 inci, koneksi `MBUX 98477`).
- **Arsitektur Utama:** Aplikasi Android native (`.apk`) yang berfungsi sebagai **Home Launcher** dan dijalankan di atas **CarPlay AI Box (Android AI Box)** yang dicolok ke port USB konsol tengah Mercedes.
- **Alur Pengembangan & Deploy:**
  1. Koding aplikasi Android (target layar landscape/widescreen).
  2. Build file `.apk`.
  3. Install ke AI Box via `adb install`, microSD, atau unduh langsung (OTA / GitHub Release).
  4. Jadikan aplikasi sebagai **Default Home Launcher** di pengaturan Android AI Box.
  5. AI Box tetap tercolok di port USB Mercedes — setiap mobil menyala, layar langsung menampilkan launcher custom.

---

## 2. Konsep UI/UX (OEM+ Elegan Minimalis Modern Rounded)

### Gaya Visual
- **Tema Utama:** *Dark Luxury OEM+* yang menyatu dengan interior kabin Mercedes-Benz GLC 200.
- **Bentuk Elemen:** Sudut membulat lembut (*modern rounded cards & pill dock*), tipografi bersih, kontras tinggi, minim teks berlebihan agar aman dilihat sekilas saat menyetir.
- **Sinkronisasi Ambient Light (Visual):** Pengaturan preset warna aksen UI (garis highlight, indikator aktif, grafik) agar senada dengan warna ambient light kabin Mercedes.
- **Mode Siang / Malam Otomatis:** Berubah otomatis mengikuti jam atau pilihan manual agar tidak menyilaukan di malam hari.
- **Ergonomi Berkendara:** Target sentuh besar (minimal 56–64 dp) di area yang mudah dijangkau tangan pengemudi.

### Tata Letak Layar Widescreen (3 Zona)
1. **Dock Kiri (Rounded Pill, tetap di sisi pengemudi):**
   - Jam digital & indikator koneksi/hotspot.
   - Tombol Home.
   - Pintasan Navigasi (Google Maps / Waze).
   - Tombol cepat **Voice Note Taker** ("Catat").
   - App Drawer (daftar semua aplikasi dengan ikon monokrom/seragam).
   - Tombol pintas kembali ke **MBUX Bawaan** (untuk akses cepat kamera 360, pengaturan mobil, dll.).
2. **Area Utama Kiri-Tengah (~60–65% lebar layar):**
   - Peta navigasi aktif (Google Maps atau Waze) yang dapat diperbesar layar penuh dengan sekali tap, atau jendela aplikasi aktif.
3. **Panel Kartu Kanan (~35–40% lebar layar, modular & dapat digeser):**
   - **Kartu Cloud Agent / Grok Build:** Status live proses coding agent.
   - **Kartu Media:** Kontrol pemutaran besar (YouTube / musik).
   - **Kartu Status Perjalanan & Mobil:** Kecepatan GPS, cuaca, durasi trip (dan ringkasan OBD2 pada Fase 2).

### Mode Jalan vs Mode Parkir
- **Mode Jalan (*Driving Mode*):** Menyederhanakan tampilan ke peta, kartu status ringkas, dan tombol voice note; menyembunyikan aplikasi hiburan berat (YouTube, Instagram) untuk mengurangi distraksi.
- **Mode Parkir:** Membuka akses penuh ke seluruh aplikasi dan tampilan detail.
- *Pemicu:* Pada Fase 1 menggunakan toggle manual atau estimasi kecepatan GPS; pada Fase 2 menggunakan data kecepatan aktual dari OBD2 agar akurat di basement/terowongan.

---

## 3. Aplikasi Harian yang Diintegrasikan

Semua aplikasi Android standar di-install di AI Box dan dipin rapi di Dock atau App Drawer:
- [ ] **Google Maps** (navigasi utama)
- [ ] **Waze** (navigasi alternatif / info lalu lintas)
- [ ] **YouTube** (hiburan / audio podcast saat parkir atau untuk penumpang)
- [ ] **Grok Bot** (asisten kerja & coding)
- [ ] **Gemini** (asisten AI & dukungan transkripsi/ringkasan)
- [ ] **Instagram** (hiburan saat parkir)
- [ ] **Google Chrome** (browser umum & akses web app)

---

## 4. Fitur Custom App (Fase 1 — AI Box Saja)

### A. Monitor Proses Coding Cloud Agent / Grok Build
- [ ] **Kartu Status Live di Home:** Menampilkan daftar agent yang sedang berjalan dengan badge status (*Running*, *Selesai*, *Butuh Review*, *Error*), nama repository/PR, dan ringkasan satu baris.
- [ ] **Sumber Data:** Polling berkala dari API Cloud Agents dan/atau status PR & CI GitHub.
- [ ] **Bacakan Status (Text-to-Speech):** Satu tombol untuk membacakan update progres coding lewat speaker mobil agar mata tetap fokus ke jalan.
- [ ] **Panel Detail (WebView Khusus):** Sekali tap kartu saat parkir langsung membuka halaman `cursor.com/agents` di dalam launcher untuk melihat detail atau membalas agent.

### B. Voice Note Taker (Catat Ide Sambil Menyetir)
- [ ] **Rekam Satu Sentuhan:** Tombol besar di Dock/Home memanfaatkan mikrofon bawaan Mercedes lewat AI Box.
- [ ] **Transkripsi & Perapian Otomatis:** Audio diubah menjadi teks (Speech-to-Text / Whisper / Gemini) dan dirapikan otomatis menjadi poin catatan atau to-do.
- [ ] **Baca Balik (TTS):** Konfirmasi suara singkat setelah catatan tersimpan.
- [ ] **Sinkronisasi Otomatis:** Simpan lokal di AI Box sekaligus sinkron ke tujuan pilihan (GitHub repo catatan, Grok Bot, atau Notion/Docs).

### C. Info Perjalanan Tanpa OBD2 (Berbasis GPS & Sistem)
- [ ] Speedometer real-time berbasis GPS AI Box.
- [ ] Jarak tempuh, durasi perjalanan, dan arah kompas.
- [ ] Cuaca & suhu lokasi saat ini.
- [ ] Status koneksi internet/hotspot dan waktu lokal.

---

## 5. Fitur Modul OBD2 (Fase 2 — Direncanakan dari Awal, Dikerjakan Belakangan)

Arsitektur aplikasi menyiapkan antarmuka `ObdService` yang bersifat opsional/modular. Selama adaptor belum terpasang, launcher tetap berjalan normal tanpa error.

- **Prinsip Keamanan:** 100% **read-only** (hanya membaca data, tidak mengirim perintah tulis ke ECU).
- **Perangkat Tambahan:** Adaptor OBD2 Bluetooth berkualitas dengan fitur *auto-sleep* (misalnya **Vgate iCar Pro** atau **OBDLink MX+**; hindari ELM327 murahan).

### Fitur yang Direncanakan:
- [ ] **Live Telemetry Dasar:** RPM, kecepatan aktual dari ECU, tekanan turbo (*boost*), suhu air radiator (*coolant*), voltase aki, posisi pedal gas (*throttle*), beban mesin (*engine load*).
- [ ] **Health Monitor & Peringatan Dini:**
  - Pantau kesehatan aki dan pengisian alternator (peringatan sebelum aki drop).
  - Indikator mesin mencapai suhu kerja optimal.
  - Peringatan dini jika suhu radiator melewati batas normal.
- [ ] **Scan Kode Error Mesin (DTC) + Penjelasan AI:** Membaca kode *Check Engine* lalu meminta AI menjelaskan artinya dalam bahasa Indonesia awam (apakah aman tetap jalan ke bengkel atau harus berhenti).
- [ ] **Trip Log & Estimasi BBM Otomatis:** Mencatat otomatis setiap perjalanan sejak mesin menyala hingga mati (jarak, durasi, kecepatan rata-rata, estimasi km/L, estimasi biaya bensin).
- [ ] **Otomasi Driving/Park Mode Akurat:** Menggunakan kecepatan aktual dari ECU dan status idle mesin untuk mengunci/membuka mode berkendara.
- [ ] **Ringkasan Akhir Perjalanan:** Kartu ringkas otomatis selama beberapa detik saat mesin dimatikan (jarak, waktu, BBM, kondisi aki).
- [ ] **Telemetry Performa (Opsional):** Mini grafik sparkline boost turbo & beban mesin, serta timer akselerasi otomatis (0–60 dan 0–100 km/jam).
- [ ] **Pengingat Servis Berbasis Kilometer:** Akumulasi jarak tempuh nyata untuk pengingat ganti oli, filter, dan servis berkala.

*(Catatan: Data lanjutan seperti suhu oli, suhu transmisi, dan TPMS bergantung pada PID yang dibuka Mercedes dan akan diuji langsung saat Fase 2.)*

---

## 6. Batasan Teknis & Keamanan (Yang Tidak Bisa / Tidak Dilakukan)

- **Kontrol Kendaraan Tetap di MBUX:** AC, warna ambient light fisik, cluster speedometer di balik setir, mode berkendara (Comfort/Sport), dan kamera 360 **tidak dapat dikontrol** lewat AI Box maupun OBD2 read-only karena terpisah di jaringan CAN bus / Central Gateway Mercedes. Pengoperasiannya tetap melalui tombol fisik GLC 200 atau pintasan kembali ke MBUX.
- **Keamanan Aki:** Cabut AI Box jika mobil diparkir berhari-hari apabila port USB tetap mengalirkan daya saat mesin mati. Untuk OBD2, wajib pakai adaptor dengan *auto-sleep*.
- **Privasi Akun:** Gunakan akun Google khusus mobil di AI Box (bukan akun pribadi utama).
- **Suhu Perangkat:** Tempatkan AI Box di area dengan sirkulasi udara cukup di konsol tengah.

---

## 7. Checklist Hardware & Persiapan Awal

- [ ] Pastikan port USB-C di konsol tengah GLC 200 2022 memiliki wired Apple CarPlay aktif.
- [ ] Beli **Android AI Box CarPlay** (chipset Qualcomm Snapdragon, RAM minimal 4GB/64GB atau 8GB/128GB, bukan wireless adapter biasa; contoh: Carlinkit Tbox Plus/Max/Ambient atau Ottocast Picasou 2 / OttoAibox P3).
- [ ] Siapkan akun Google khusus mobil untuk login di AI Box.
- [ ] (Fase 2) Beli adaptor OBD2 Bluetooth dengan fitur *auto-sleep* (Vgate iCar Pro / OBDLink).

---

## 8. Fitur Pengalaman Cockpit (Disetujui — Fase 1)

Fitur tambahan agar pengalaman di kabin GLC 200 terasa seperti cockpit modern yang menyatu dan aman dipakai tanpa banyak melihat layar:

- [ ] **Drive Briefing saat Mobil Nyala:** Animasi pembuka singkat (*Mercy CockpitOS · GLC 200*) diikuti ringkasan suara AI 15 detik (cuaca, lalu lintas arah rutin, dan status Cloud Agent / PR yang baru selesai semalam; dapat dimatikan kapan saja).
- [ ] **Preset Mode Cockpit (1 Tap):**
  - **Commute:** Peta besar + ETA Rumah/Kantor + kartu Cloud Agent + Voice Note.
  - **Night Focus (Tol / Malam):** Layar super gelap (*Night Dimming*), hanya menampilkan kecepatan besar, arah belokan berikutnya, dan kontrol musik agar mata tidak lelah.
  - **Parkir / Lounge:** Membuka akses penuh ke YouTube, Instagram, Chrome, dan WebView `cursor.com/agents`.
- [ ] **Gestur Tanpa Lihat Layar:** Tahan 1 detik di area peta/dock untuk langsung mulai rekam **Voice Note**, dan geser dua jari untuk ganti lagu atau atur volume tanpa mencari tombol kecil.
- [ ] **Auto Parking Pin + Catatan Lantai:** Otomatis menyimpan koordinat GPS terakhir saat mobil berhenti/dimatikan, lengkap dengan pintasan catatan suara cepat (contoh: *"parkir di P3 dekat lift utara"*) agar tidak lupa posisi parkir di mall.
- [ ] **Info Ganjil-Genap & Batas Kecepatan (Jakarta):** Badge tipis di pojok layar yang otomatis menampilkan status hari ganjil/genap serta peringatan halus saat kecepatan melewati batas tol yang diatur pengguna.
- [ ] **Geofence Pengingat Tiba:** Begitu mobil memasuki area rumah atau kantor, tampil kartu ringkas berisi rangkuman catatan suara hari itu dan jumlah PR/agent yang siap ditinjau.
- [ ] **Voice-to-Agent:** Selain mencatat ide, tersedia tombol suara cepat untuk langsung mengirim instruksi singkat ke Grok Bot atau Gemini tanpa mengetik.

---

## 9. Ekosistem Mini App Custom & Integrasi Repo Pribadi

Mini App adalah modul kecil yang tampil sebagai kartu di Panel Kanan atau sebagai pintasan di App Drawer Mercy CockpitOS. Prinsip umum untuk semua Mini App:
- **Aman saat menyetir:** Saat Mode Jalan, Mini App hanya menampilkan ringkasan satu baris/badge atau dibacakan lewat TTS. Tampilan detail, grid penuh, dan video live hanya dibuka saat **Mode Parkir**.
- **Modular:** Setiap Mini App bisa diaktifkan/dinonaktifkan dari pengaturan, dan kegagalan koneksi satu Mini App tidak mengganggu launcher utama.
- **Privasi:** Token/API key repo pribadi disimpan terenkripsi di AI Box dan memakai akun/token dengan izin seminimal mungkin (*read-only* bila cukup).

### A. Mini App Utilitas & Hardware Companion

#### 1. CCTV Jabodetabek (Live Traffic Cam)
- [ ] **Grid 4–6 Titik Favorit:** Menampilkan grid CCTV tol & jalan utama yang dipilih pengguna (misalnya kamera Jasa Marga, ATCS Dishub, RTTMC Korlantas, atau stream HLS publik lainnya) untuk cek visual kemacetan atau banjir sebelum lewat.
- [ ] **Mode Parkir:** Tampilkan full-grid 4–6 kamera dengan sekali tap untuk memperbesar satu kamera.
- [ ] **Saat Mengemudi:** Hanya cuplikan gambar statis (*snapshot* yang diperbarui berkala) atau ringkasan audio singkat, tanpa video bergerak agar tidak mendistraksi.
- [ ] **Catatan Teknis:** Ketersediaan dan format stream publik bergantung pada penyedia (sebagian memakai HLS/MJPEG, sebagian hanya snapshot JPEG) dan bisa berubah sewaktu-waktu; perlu fallback "kamera tidak tersedia".

#### 2. Dashcam & HP Cam Viewer
- [ ] **Dashcam Wi-Fi (70mai, DDPAI, Viofo):** Live view kamera depan dan tarik daftar/file rekaman lewat RTSP atau HTTP lokal dashcam (protokol berbeda tiap merek, perlu diuji per perangkat).
- [ ] **Catatan Jaringan:** AI Box hanya punya satu radio Wi-Fi. Jika Wi-Fi AI Box tersambung ke hotspot dashcam, koneksi hotspot HP bisa terputus. Solusi: gunakan **SIM 4G di AI Box** untuk internet, sehingga Wi-Fi bebas dipakai untuk dashcam (atau sebaliknya).
- [ ] **HP Cam:** HP menjalankan halaman/companion kecil yang men-streaming kamera via WebRTC atau MJPEG lokal (satu hotspot/Wi-Fi) ke layar mobil, misalnya untuk memantau kursi belakang, anak, atau barang.
- [ ] **Keamanan Berkendara:** Live view video hanya aktif saat Mode Parkir atau untuk penumpang; saat Mode Jalan layar kembali ke tampilan ringkas.

#### 3. Saldo e-Money via NFC Companion HP
- [ ] **Keterbatasan Hardware (dicatat jujur):** AI Box standar **tidak memiliki chip NFC**, sehingga kartu Flazz/e-Money/Brizzi/TapCash **tidak bisa di-tap langsung** ke layar mobil atau ke AI Box.
- [ ] **Solusi Companion HP:** Tap kartu di belakang HP seperti biasa → companion mini di HP membaca saldo terakhir → otomatis dikirim lewat Bluetooth atau Wi-Fi lokal ke kartu **"e-Money"** di Mercy CockpitOS.
- [ ] **Alert Saldo Rendah:** Peringatan suara/badge halus jika saldo di bawah Rp50.000 sebelum masuk gerbang tol.
- [ ] **Tampilan:** Saat Mode Jalan hanya tampil angka saldo terakhir + waktu pembaruan; riwayat transaksi lengkap hanya saat Mode Parkir.
- [ ] **Opsional Jangka Panjang:** USB NFC reader (misalnya ACR122U) jika model AI Box mendukung USB OTG dan tersedia port USB tambahan.
- [ ] **Catatan Teknis:** Pembacaan saldo NFC bergantung pada dukungan NFC HP dan format kartu masing-masing penerbit; companion hanya membaca saldo, tidak melakukan transaksi.

#### 4. Keyboard HP (Remote Typing via WebSocket/QR)
- [ ] **Pairing via QR Code:** Layar mobil menampilkan QR code kecil berisi alamat server lokal (satu hotspot/Wi-Fi) → buka dari browser HP tanpa perlu install aplikasi berat.
- [ ] **Kirim Teks Real-time:** Ketik atau paste URL, alamat tujuan, atau prompt di HP, langsung terkirim ke kolom input aktif di Mercy CockpitOS lewat WebSocket lokal.
- [ ] **Custom Android IME:** Mercy CockpitOS menyediakan keyboard/IME sendiri di AI Box yang menerima teks dari HP dan memasukkannya ke field yang sedang aktif.
- [ ] **Keamanan:** Sesi pairing memakai token acak per sesi dan hanya menerima koneksi dari jaringan lokal yang sama.
- [ ] **Aturan Berkendara:** Mengetik dari HP sebaiknya dilakukan oleh penumpang atau saat mobil berhenti/parkir; pengemudi tetap diarahkan memakai input suara (Voice Note / Voice-to-Agent).

### B. Mini App Integrasi Repo GitHub Pribadi (`kodama-dev2` & `kodama-dev1`)

#### 1. `task-ghostapp` & `journal-me-ghostapp` (`kodama-dev2`)
- [ ] Jadikan tujuan sinkronisasi langsung untuk **Voice Note Taker** di mobil: catatan tugas masuk ke `task-ghostapp`, catatan jurnal/refleksi harian masuk ke `journal-me-ghostapp`.
- [ ] Konfirmasi suara (TTS) setelah catatan berhasil tersinkron; jika offline, antre lokal lalu kirim saat koneksi kembali.

#### 2. `finlog-catat` (`kodama-dev2`)
- [ ] Catat pengeluaran bensin, tol, dan parkir lewat suara (contoh: *"isi bensin 300 ribu"*) → otomatis diparsing menjadi nominal + kategori → masuk ke log keuangan `finlog-catat`.
- [ ] Ringkasan pengeluaran perjalanan singkat saat akhir trip (Mode Parkir).

#### 3. `symon` & `synapse-watch` (`kodama-dev2`)
- [ ] Kartu monitor status server, layanan, dan alert langsung di Panel Kanan layar mobil.
- [ ] Saat Mode Jalan tampil badge jumlah layanan bermasalah + opsi "bacakan alert" lewat TTS; detail hanya saat Mode Parkir.

#### 4. `worldmonitor-kodam` & `sitrep-osint-sources` (`kodama-dev2`)
- [ ] Mini App **Situation Room**: ringkasan situasi & berita global/lokal dari `worldmonitor-kodam` dan daftar sumber `sitrep-osint-sources`.
- [ ] Dibacakan lewat TTS saat macet agar tetap bisa mengikuti update tanpa melihat layar.

#### 5. `loo-locator-joyride` & `kuliner-halal` (`kodama-dev2`)
- [ ] Pintasan cepat untuk mencari toilet/rest area terdekat (`loo-locator-joyride`) dan tempat makan halal terdekat (`kuliner-halal`) di sepanjang rute.
- [ ] Hasil ditampilkan sebagai daftar singkat dengan jarak/ETA dan tombol besar "Navigasi ke sini" (membuka Google Maps/Waze).

#### 6. `crypto-watchtower-ai` (`kodama-dev1`)
- [ ] Widget ringkas pantau harga & alert pasar dari `crypto-watchtower-ai` di Panel Kanan.
- [ ] Alert dibacakan lewat TTS; grafik dan detail hanya ditampilkan saat Mode Parkir.

