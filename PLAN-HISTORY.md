# Mercy CockpitOS — Plan History & Rekap Lengkap Diskusi

Dokumen ini merekap secara menyeluruh seluruh alur diskusi, penjelasan teknis, saran, referensi perangkat, batasan keamanan, hingga usulan penamaan proyek untuk **Mercy CockpitOS** (Custom Android Car Launcher) di **Mercedes-Benz GLC 200 (2022, MBUX 98477)**.

---

## 1. Latar Belakang & Masalah Awal
- **Kendaraan:** Mercedes-Benz GLC 200 tahun 2022 dengan head unit MBUX (NTG 6, layar lebar horizontal 10,25 inci; nama koneksi Bluetooth/Wi-Fi bawaan `MBUX 98477`).
- **Masalah:** Mobil sudah memiliki fitur Android Auto, namun pengguna tidak puas dengan tampilan UI/UX serta keterbatasan fungsinya, sehingga ingin membuat aplikasi custom atau memodifikasi Android Auto.

---

## 2. Evaluasi 3 Jalur Teknis

Penjelasan dasar: tampilan utama/launcher Android Auto bawaan Google **tidak bisa dimodifikasi langsung** karena sistemnya terkunci ketat dan ditandatangani secara kriptografis. Ada 3 jalur alternatif yang dibandingkan:

1. **Bikin Aplikasi Android Auto Resmi (*Android for Cars App Library*):**
   - Bisa dijalankan di HP sendiri lewat Developer Mode (*Unknown Sources*) tanpa perlu publish ke Play Store.
   - *Batasan:* Tidak bisa mengubah layar utama/launcher; tampilan wajib mengikuti template baku Google dan kategori aplikasi dibatasi (navigasi, media, pesan, cuaca, POI/parkir/charging, atau kontrol IoT/smart home).
2. **Sideload / Modifikasi di HP Android:**
   - Gratis tanpa beli perangkat tambahan, tetapi sejak Android 14 ke atas Google makin agresif memblokirnya.
   - Rentan rusak setiap kali Android Auto atau OS Android update; untuk stabil dan bebas UI biasanya membutuhkan HP yang di-root.
3. **Pakai AI Box (Android Box) + Custom Android Launcher (DIPILIH):**
   - Dongle Android kecil dicolok ke port USB Mercedes, lalu menampilkan OS Android penuh di layar MBUX.
   - Memberikan kebebasan 100% membangun UI/UX launcher sendiri dari nol (bisa menggunakan Android native Kotlin/Jetpack Compose, Flutter, atau React Native).
   - Stabil karena berjalan sebagai aplikasi Android biasa, dan sudah bisa mulai dirancang serta diuji di emulator Android sebelum membeli dongle.

**Keputusan:** Memilih jalur **AI Box + Custom Android Launcher**.

---

## 3. Analisis Risiko terhadap Mobil & Catatan Teknis Mercedes

- **Keamanan sistem mobil:** AI Box **aman dan tidak merusak sistem mobil** maupun menggugurkan garansi, karena hanya colok ke port USB seperti HP biasa melalui protokol CarPlay/Android Auto standar — tidak menyentuh ECU, CAN bus, maupun firmware MBUX. Begitu dicabut, mobil langsung kembali 100% standar.
- **Catatan khusus Mercedes:** Mayoritas AI Box masuk lewat jalur **wired Apple CarPlay** (meskipun OS di dalam box-nya adalah Android). Hampir semua Mercedes dengan wired Android Auto juga memiliki wired CarPlay, tetapi tetap perlu dipastikan aktif di port USB-C konsol tengah.
- **Risiko kecil & mitigasinya:**
  - **Daya aki:** Jika port USB tetap mengalirkan listrik saat mobil mati dan mobil diparkir berhari-hari, dongle bisa menyedot aki. *Solusi:* cabut saat parkir lama atau pakai AI Box dengan fitur auto-sleep.
  - **Privasi akun:** Karena AI Box umumnya buatan vendor pihak ketiga, lebih aman login menggunakan **akun Google khusus mobil**, bukan akun pribadi utama.
  - **Panas kabin:** Dongle memiliki prosesor sendiri sehingga bisa hangat; tempatkan di area dengan sirkulasi udara yang baik, jangan tertumpuk di kompartemen tertutup rapat.
  - **Fokus menyetir:** Desain UI wajib memakai tombol besar, kontras tinggi, dan teks ringkas agar tidak mengganggu konsentrasi di jalan.

---

## 4. Alur Kerja Pengembangan & Referensi Belanja Perangkat (Shopee / Tokopedia)

### Alur Kerja (Coding → Mobil)
1. Koding aplikasi Android biasa (`.apk`) yang didaftarkan sebagai **Home Launcher**.
2. Install `.apk` ke AI Box melalui `adb install`, salin lewat microSD, atau unduh langsung dari link/GitHub Release lewat browser di AI Box.
3. Atur aplikasi buatan sendiri sebagai **Default Home Launcher** di pengaturan Android AI Box.
4. Biarkan AI Box tercolok di port USB Mercedes — setiap mobil menyala, layar langsung terbuka ke launcher custom. Untuk update kode berikutnya, bisa kirim update lewat Wi-Fi/hotspot tanpa harus cabut-colok ke laptop.

### Referensi Pencarian & Merek AI Box
- **Platform belanja:** Tersedia luas di **Shopee** dan **Tokopedia**.
- **Kata kunci pencarian:** `CarPlay AI Box` atau `Android AI Box CarPlay`.
- **Referensi merek & seri yang umum dipakai dan stabil:**
  - **Carlinkit:** seri *Tbox Plus*, *Tbox Max*, atau *Tbox Ambient* (punya slot microSD dan ramah untuk install APK).
  - **Ottocast:** seri *Picasou 2* atau *OttoAibox P3*.
  - Merek OEM Snapdragon lain yang menjalankan OS Android penuh.
- **4 hal penting agar tidak salah beli:**
  1. **Jangan tertukar dengan wireless adapter biasa:** Adapter murah (umumnya di bawah Rp500 ribuan) hanya mengubah CarPlay/Android Auto menjadi wireless dan **tidak memiliki OS Android**, sehingga tidak bisa di-install aplikasi. Pastikan deskripsi menyebut **Android AI Box** dengan spesifikasi RAM, storage, dan versi Android.
  2. **Chipset & RAM:** Pilih **Qualcomm Snapdragon** (misalnya QCM6125 atau SM6225) dengan **RAM minimal 4GB/64GB** (lebih nyaman **8GB/128GB**) agar animasi launcher mulus.
  3. **Kompatibilitas Mercedes:** Pastikan mendukung wired Apple CarPlay bawaan pabrik.
  4. **Dukungan microSD / ADB:** Memudahkan proses instalasi dan debugging `.apk`.

---

## 5. Konsep UI/UX, Aplikasi Harian, & Custom Apps

### Gaya Visual & Tata Letak
- Sempat ditawarkan 2 opsi gaya: *OEM+ elegan ala MBUX modern* vs *sporty ala AMG cockpit*.
- **Pilihan pengguna:** **OEM+ Elegan, Minimalis, Modern, Rounded** (tema gelap menyatu dengan interior GLC 200, sudut membulat lembut, target sentuh besar 56–64 dp, mode siang/malam otomatis, serta preset warna aksen UI yang dapat disamakan dengan warna ambient light kabin).
- **Layout 3 Zona untuk layar widescreen 10,25 inci:**
  1. **Dock Kiri (rounded pill, sisi pengemudi):** Jam, Home, Navigasi, tombol cepat Voice Note, App Drawer, dan tombol pintas kembali ke MBUX.
  2. **Area Utama Kiri-Tengah (~60–65%):** Peta navigasi aktif (bisa fullscreen sekali tap) atau jendela aplikasi.
  3. **Panel Kartu Kanan (~35–40%, modular):** Kartu Cloud Agent Status, kartu Media/YouTube, dan kartu Speed/GPS + Cuaca (plus ringkasan OBD2 di Fase 2).
- **Mode Jalan vs Mode Parkir:** Disarankan menyediakan toggle (atau deteksi kecepatan) agar saat melaju tampilan fokus ke peta, status ringkas, dan voice note, sementara YouTube/Instagram lebih nyaman untuk mode parkir atau penumpang.

### Aplikasi Harian
- **Google Maps, Waze, YouTube, Grok Bot, Gemini, Instagram, Chrome** — semuanya aplikasi Android standar yang langsung bisa di-install di AI Box dan dipin di Dock/App Drawer dengan gaya ikon monokrom/minimalis seragam.

### Desain 2 Custom App Utama
1. **Monitor Proses Coding Cloud Agent / Grok Build:**
   - **Kartu Status Live di Home:** Daftar agent berjalan dengan badge status (*Running*, *Selesai*, *Butuh Review*, *Error*), nama repo/PR, dan ringkasan satu baris yang diambil berkala dari API Cloud Agents dan/atau status PR/CI GitHub.
   - **Bacakan Status (Text-to-Speech):** Tombol untuk membacakan progres lewat speaker mobil agar mata tetap di jalan.
   - **Panel Detail (WebView Khusus):** Sekali tap saat parkir langsung membuka `cursor.com/agents` di dalam launcher untuk melihat detail atau membalas agent.
2. **Voice Note Taker:**
   - Memanfaatkan mikrofon bawaan Mercedes (otomatis diteruskan lewat AI Box).
   - Satu tombol besar **"Catat"** di Dock/Home → rekam suara → transkripsi dan perapian otomatis memakai AI (Whisper / Gemini) menjadi poin catatan atau to-do → konfirmasi suara (TTS) → simpan lokal dan sinkron otomatis ke tujuan pilihan (GitHub repo catatan, Grok Bot, atau Google Docs/Notion).

---

## 6. Penjelasan Data Kendaraan, Batasan Kontrol MBUX, & Rencana OBD2

### Klarifikasi Tanpa OBD2 (AI Box Saja)
- Jika hanya mencolokkan **AI Box saja** (1 colokan USB): seluruh launcher, aplikasi, Cloud Agent monitor, Voice Note, cuaca, kompas, jarak/durasi trip, dan speedometer berbasis GPS sudah berjalan penuh.
- Data mesin (RPM, boost, suhu radiator, aki, BBM) tidak terbaca lewat USB karena MBUX tidak mengirim data mesin ke jalur infotainment USB.

### Batasan Kontrol Kendaraan (AC, Ambient Light, Speedometer Cluster)
- **Tidak dapat dikontrol lewat AI Box:** AC, warna ambient light fisik, cluster speedometer utama di balik setir, mode berkendara (Comfort/Sport), dan kamera 360.
- **Alasan teknis:** Mercedes memisahkan jaringan kontrol kendaraan (*CAN bus* dan *Central Gateway*) dari port USB infotainment demi keamanan. Memaksa menulis perintah ke CAN bus berisiko memicu error kelistrikan dan menggugurkan garansi.
- **Pembagian kerja yang disepakati:**
  - Kontrol AC, ambient light, kamera 360, dan cluster speedometer utama tetap lewat tombol fisik GLC 200 atau pintasan satu tap kembali ke MBUX.
  - Speedometer tambahan tetap bisa tampil di layar tengah (GPS di Fase 1, ECU via OBD2 di Fase 2).
  - Sinkronisasi warna dilakukan secara visual lewat preset warna aksen di launcher yang serasi dengan palet ambient light Mercedes.

### Penjelasan & Rencana Modul OBD2 (Fase 2 — Disiapkan di Arsitektur, Dikerjakan Belakangan)
- **Apa itu OBD2:** Port diagnostik standar di bawah setir mobil. Data mesin dikirim nirkabel ke AI Box lewat adaptor OBD2 Bluetooth.
- **Referensi adaptor OBD2:** Pilih adaptor berkualitas dengan fitur **auto-sleep** agar tidak menyedot aki saat parkir, misalnya **Vgate iCar Pro** atau **OBDLink MX+** (hindari adaptor ELM327 murahan kisaran Rp30 ribuan karena sering putus/tidak stabil).
- **Prinsip keamanan:** 100% **read-only** (hanya baca data, tidak menulis ke ECU dan tidak menghapus error sembarangan tanpa konfirmasi).
- **Data yang dapat dibaca di GLC 200:**
  - *Data standar (umumnya langsung jalan):* RPM, kecepatan aktual ECU, tekanan turbo/boost (mesin turbo GLC 200), suhu air radiator (*coolant*), voltase aki, posisi pedal gas (*throttle*), beban mesin (*engine load*), estimasi konsumsi BBM, dan kode error mesin (*Check Engine / DTC*).
  - *Data lanjutan (bergantung PID khusus Mercedes, perlu diuji langsung):* Suhu oli mesin, suhu transmisi, tekanan ban (TPMS).
- **Fitur bernilai tambah dari OBD2 yang disepakati untuk Fase 2:**
  1. **Health Monitor & Peringatan Dini:** Pantau voltase aki & alternator sebelum aki drop, indikator mesin mencapai suhu kerja optimal, dan peringatan dini overheat.
  2. **Scan Kode Error (DTC) + Penjelasan AI:** Baca kode error lalu minta AI jelaskan dalam bahasa Indonesia awam (apakah masih aman jalan ke bengkel atau harus berhenti).
  3. **Trip Log & Estimasi BBM Otomatis:** Catat otomatis setiap perjalanan sejak mesin menyala hingga mati (jarak, durasi, kecepatan rata-rata, km/L, estimasi biaya bensin).
  4. **Otomasi Driving/Park Mode Akurat:** Pakai kecepatan aktual ECU & status idle (tetap akurat di basement/terowongan dibanding GPS).
  5. **Ringkasan Akhir Perjalanan:** Kartu ringkas otomatis selama beberapa detik saat mesin dimatikan.
  6. **Telemetry Performa (opsional):** Mini grafik sparkline boost turbo & beban mesin, serta timer akselerasi otomatis (0–60 dan 0–100 km/jam).
  7. **Pengingat Servis Berbasis Kilometer:** Akumulasi kilometer nyata untuk pengingat ganti oli, filter, dan servis berkala.

---

## 7. Saran Nama Aplikasi & Repository GitHub

Beberapa opsi nama yang disarankan sesuai gaya proyek:
- **Nuansa Elegan OEM+ ala Mercedes:**
  - **SternDrive** (*Stern* = bintang Mercedes dalam bahasa Jerman) → repo: `sterndrive-launcher`
  - **Lumina Cockpit** (nyambung dengan konsep ambient light & modern dark UI) → repo: `lumina-car-launcher`
- **Nuansa Minimalis & Produktivitas:**
  - **DriveDeck** (jelas memadukan dashboard berkendara dan dev deck) → repo: `drivedeck-launcher`
  - **CabinOS** (hangat, modern, bersih) → repo: `cabinos-launcher`
- **Langsung Jelas & Personal:**
  - **GLC Cockpit** → repo: `glc-cockpit-launcher`

---

## 8. Keputusan Penamaan & Langkah Berikutnya
- **Nama Aplikasi Terpilih:** **Mercy CockpitOS**
- **Saran Nama Repo GitHub:** `mercy-cockpit-os`
- **Selesai:** Penyusunan dokumen spesifikasi fitur (`FITUR.md`) dan rekap diskusi lengkap (`PLAN-HISTORY.md`).
- **Langkah selanjutnya:**
  1. Membuat repository GitHub (`mercy-cockpit-os`).
  2. Push `FITUR.md` dan `PLAN-HISTORY.md` ke repository GitHub.
  3. (Opsional) Membuat mockup UI interaktif proporsi layar 10,25 inci GLC 200 untuk validasi layout sebelum mulai koding Android.
  4. Mulai pengembangan aplikasi Android Launcher (Fase 1), dengan antarmuka modular `ObdService` siap pakai untuk Fase 2.

---

## 9. Penambahan Fitur Pengalaman Cockpit & Prototipe UI ke Repo
- Pengguna meminta saran fitur tambahan agar nuansa cockpit semakin terasa nyata dan menyetujui seluruh 7 fitur yang disarankan:
  1. **Drive Briefing saat Mobil Nyala** (animasi singkat + ringkasan suara AI 15 detik: cuaca, lalu lintas, status Cloud Agent/PR).
  2. **Preset Mode Cockpit 1 Tap** (*Commute*, *Night Focus* dengan layar redup untuk tol/malam, dan *Parkir/Lounge*).
  3. **Gestur Tanpa Lihat Layar** (tahan 1 detik untuk rekam Voice Note, geser dua jari untuk kontrol media).
  4. **Auto Parking Pin + Catatan Lantai** (simpan GPS parkir terakhir otomatis + catatan suara lantai/tiang parkir).
  5. **Info Ganjil-Genap & Batas Kecepatan (Jakarta)** (badge tipis ganjil/genap otomatis + peringatan halus batas tol).
  6. **Geofence Pengingat Tiba** (kartu ringkas catatan suara & PR siap review saat tiba di rumah/kantor).
  7. **Voice-to-Agent** (kirim instruksi suara cepat langsung ke Grok Bot / Gemini).
- **Prototipe Interaktif:** Versi prototipe UI/UX interaktif layar widescreen 10,25 inci juga dimasukkan langsung ke repository GitHub dalam format HTML standalone (`prototype/index.html`) agar dapat dibuka kapan saja di browser lokal tanpa proses build.

---

## 10. Penambahan Ekosistem Mini App Custom & Integrasi Repo Pribadi (11 Desember 2026)
- Pengguna mengusulkan ide Mini App custom baru dan meminta mengambil ide dari repo-repo GitHub miliknya yang sudah canggih. Setelah dievaluasi, pengguna menyetujui **seluruhnya** untuk ditambahkan ke dokumentasi.
- **Keputusan:** Menambahkan bagian baru **"Ekosistem Mini App Custom & Integrasi Repo Pribadi"** (bagian 9 di `FITUR.md`) yang terdiri dari dua kelompok:
  - **A. Mini App Utilitas & Hardware Companion (4 Mini App):**
    1. **CCTV Jabodetabek (Live Traffic Cam):** Grid 4–6 titik CCTV tol & jalan utama favorit (Jasa Marga / ATCS / RTTMC / stream HLS publik); full-grid saat Mode Parkir, cuplikan/audio ringkas saat mengemudi.
    2. **Dashcam & HP Cam Viewer:** Live view & tarik rekaman dashcam Wi-Fi (70mai, DDPAI, Viofo) via RTSP/HTTP lokal (disarankan SIM 4G di AI Box agar Wi-Fi tidak bentrok dengan hotspot HP), serta streaming kamera HP via WebRTC/MJPEG lokal.
    3. **Saldo e-Money via NFC Companion HP:** Dicatat jujur bahwa AI Box standar tidak punya chip NFC, sehingga tap dilakukan di belakang HP lalu companion HP mengirim saldo terakhir ke kartu "e-Money" di Mercy CockpitOS, plus alert saldo di bawah Rp50.000 sebelum masuk tol. Opsional jangka panjang: USB NFC reader (misalnya ACR122U) jika AI Box mendukung USB OTG.
    4. **Keyboard HP (Remote Typing via WebSocket/QR):** Scan QR code lokal di layar mobil dari browser HP, lalu ketik/paste URL, alamat, atau prompt dari HP yang langsung masuk ke kolom input aktif lewat WebSocket lokal + custom Android IME.
  - **B. Mini App Integrasi Repo GitHub Pribadi (6 Integrasi):**
    1. `task-ghostapp` & `journal-me-ghostapp` (`kodama-dev2`): tujuan sinkronisasi Voice Note Taker (tugas & jurnal harian).
    2. `finlog-catat` (`kodama-dev2`): catat pengeluaran bensin, tol, dan parkir lewat suara.
    3. `symon` & `synapse-watch` (`kodama-dev2`): kartu monitor status server, layanan, dan alert.
    4. `worldmonitor-kodam` & `sitrep-osint-sources` (`kodama-dev2`): Mini App *Situation Room* / ringkasan situasi & berita yang bisa dibacakan TTS saat macet.
    5. `loo-locator-joyride` & `kuliner-halal` (`kodama-dev2`): pintasan cari toilet/rest area dan tempat makan halal terdekat di sepanjang rute.
    6. `crypto-watchtower-ai` (`kodama-dev1`): widget pantau harga & alert pasar secara ringkas.
- **Prinsip yang disepakati:** Detail, grid penuh, dan video live hanya saat Mode Parkir; saat Mode Jalan cukup ringkasan/badge atau TTS. `README.md` juga diperbarui agar halaman depan repo sinkron dengan `FITUR.md`.

