# Mercy CockpitOS

Custom Android Car Launcher bergaya **OEM+ Elegan Minimalis Modern Rounded** yang dirancang khusus untuk layar widescreen 10,25 inci **Mercedes-Benz GLC 200 (2022, MBUX)** melalui **CarPlay Android AI Box**.

## Dokumentasi & Prototipe

- [`FITUR.md`](./FITUR.md) — Spesifikasi lengkap UI/UX, aplikasi harian, fitur cockpit, custom app (Cloud Agent / Grok Build Monitor, Voice Note Taker, Voice-to-Agent), rencana Fase 2 OBD2 (*read-only*), batasan teknis, checklist hardware, fitur pengalaman cockpit, serta ekosistem Mini App custom & integrasi repo GitHub pribadi.
- [`PLAN-HISTORY.md`](./PLAN-HISTORY.md) — Rekap menyeluruh diskusi awal, perbandingan 3 jalur teknis, analisis risiko, referensi belanja perangkat, hingga seluruh keputusan desain.
- [`prototype/index.html`](./prototype/index.html) — Prototipe UI/UX interaktif layar 10,25 inci (standalone HTML/CSS/JS, tinggal buka langsung di browser tanpa build).

## Ringkasan Fase

- **Fase 1 (AI Box Saja):** Launcher OEM+ 3 zona (Dock kiri, Peta aktif, Kartu modular kanan), Preset Mode Cockpit (*Commute*, *Night Focus*, *Parkir/Lounge*), Drive Briefing suara saat mobil menyala, gestur tanpa lihat layar, Auto Parking Pin + catatan lantai, info Ganjil-Genap & batas kecepatan Jakarta, Geofence pengingat tiba, integrasi aplikasi harian (Google Maps, Waze, YouTube, Grok Bot, Gemini, Instagram, Chrome), Monitor Cloud Agents + TTS, Voice Note Taker, dan Voice-to-Agent.
- **Fase 2 (Modul OBD2 — Read-Only):** Integrasi adaptor OBD2 Bluetooth (*auto-sleep*) untuk live telemetry mesin, Health Monitor aki & suhu, scan kode error (DTC) + penjelasan AI, trip log & estimasi BBM otomatis, otomasi Driving/Park Mode akurat, ringkasan akhir perjalanan, telemetry performa, dan pengingat servis berbasis kilometer.
- **Ekosistem Mini App Custom & Integrasi Repo Pribadi:** Mini App utilitas & hardware companion (CCTV Jabodetabek, Dashcam & HP Cam Viewer, Saldo e-Money via NFC Companion HP, Keyboard HP via QR/WebSocket) serta integrasi repo GitHub pribadi (`task-ghostapp` & `journal-me-ghostapp`, `finlog-catat`, `symon` & `synapse-watch`, `worldmonitor-kodam` & `sitrep-osint-sources`, `loo-locator-joyride` & `kuliner-halal`, `crypto-watchtower-ai`). Detail di bagian 9 [`FITUR.md`](./FITUR.md).
