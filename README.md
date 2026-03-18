# 📍 Aplikasi Pelacak GPS (Flutter)

## 🧠 Deskripsi Singkat
Aplikasi pelacak GPS berbasis **Flutter** dengan integrasi backend untuk pelacakan lokasi real-time, manajemen perangkat, geofence, dan notifikasi pengguna.

---

## 🚀 Panduan Instalasi & Menjalankan Aplikasi

### Prasyarat

Pastikan perangkat kamu sudah terinstal:

| Kebutuhan | Versi Minimum | Link |
|---|---|---|
| Flutter SDK | 3.0.0 | [flutter.dev](https://flutter.dev/docs/get-started/install) |
| Dart SDK | 3.0.0 | (sudah termasuk dalam Flutter) |
| Android Studio / VS Code | Terbaru | [Android Studio](https://developer.android.com/studio) |
| Android SDK | API 21+ | Via Android Studio |
| Git | Terbaru | [git-scm.com](https://git-scm.com) |

### Langkah 1 — Clone Repository

```bash
git clone https://github.com/GhaniPutra/Ngetces.git
cd Ngetces
```

### Langkah 2 — Install Dependensi

```bash
flutter pub get
```

### Langkah 3 — Periksa Konfigurasi Flutter

Pastikan environment Flutter kamu sudah siap:

```bash
flutter doctor
```

Semua item wajib harus berstatus ✅ sebelum melanjutkan. Jika ada yang ❌, ikuti petunjuk yang ditampilkan untuk memperbaikinya.

### Langkah 4 — Hubungkan Perangkat / Emulator

**Menggunakan perangkat fisik (Android):**
1. Aktifkan **Developer Options** di pengaturan HP
2. Aktifkan **USB Debugging**
3. Hubungkan HP ke komputer via USB
4. Izinkan koneksi debugging jika diminta

**Menggunakan emulator:**
```bash
# Tampilkan daftar emulator yang tersedia
flutter emulators

# Jalankan emulator tertentu
flutter emulators --launch <emulator_id>
```

Verifikasi perangkat terhubung:
```bash
flutter devices
```

### Langkah 5 — Jalankan Aplikasi

```bash
flutter run
```

**Opsi tambahan:**

```bash
# Jalankan dalam mode release (lebih cepat, tidak ada debug tools)
flutter run --release

# Jalankan di perangkat tertentu jika ada lebih dari satu
flutter run -d <device_id>

# Jalankan dengan verbose output untuk debugging
flutter run -v
```

### Langkah 6 — Build APK (Opsional)

```bash
# Build APK debug
flutter build apk

# Build APK release (dioptimalkan)
flutter build apk --release
```

File APK akan tersimpan di: `build/app/outputs/flutter-apk/app-release.apk`

---

## ⚙️ Backend

> Saat ini belum termasuk dalam struktur proyek Flutter.

Aplikasi pelacak GPS memerlukan backend yang kuat untuk penyimpanan data, komunikasi real-time, dan logika bisnis. Berikut komponen utamanya:

### 🗄️ Basis Data (Database)
**Tujuan:** Menyimpan akun pengguna, perangkat GPS, data lokasi real-time & historis, konfigurasi geofence, dan peringatan.  
**Contoh:** PostgreSQL, MongoDB, Firebase Firestore, AWS DynamoDB.

### 🧩 API / Server
**Tujuan:** Menyediakan endpoint agar frontend Flutter bisa berinteraksi dengan backend.  
**Contoh:** Node.js (Express/NestJS), Python (Django/FastAPI), Go (Gin/Echo), Java (Spring Boot).

### 🔐 Otentikasi & Otorisasi
**Tujuan:** Kelola login, registrasi, reset password, dan akses data pengguna.  
**Contoh:** JWT, OAuth 2.0, Firebase Authentication, AWS Cognito.

### 🔁 Komunikasi Real-time
**Tujuan:** Mengirim pembaruan lokasi instan tanpa polling.  
**Contoh:** WebSockets (Socket.IO), Firebase Realtime Database, AWS IoT Core.

### 📍 Geocoding & Reverse Geocoding
**Tujuan:** Konversi koordinat geografis ↔ alamat.  
**Contoh:** Google Maps API, OpenStreetMap Nominatim, Mapbox Geocoding API.

### 🚧 Geofencing
**Tujuan:** Menentukan batas virtual & memicu notifikasi saat perangkat masuk/keluar area.  
**Contoh:** Implementasi geospasial database, API Geofencing.

### 🔔 Notifikasi Push
**Tujuan:** Kirim peringatan (geofence, baterai lemah, SOS, dll).  
**Contoh:** Firebase Cloud Messaging (FCM), Apple Push Notification service (APNs).

### ☁️ Hosting / Deployment
**Contoh:** AWS, Google Cloud Platform, Microsoft Azure, Heroku, DigitalOcean.

---

## 📱 Frontend (Aplikasi Flutter)

### 🔄 Manajemen State
Direktori `providers` menunjukkan penggunaan **Provider**. Pastikan strategi yang konsisten dan skalabel.  
**Alternatif:** Riverpod, Bloc, MobX.

### 🧭 Navigasi & Routing
Gunakan solusi routing yang jelas.  
**Contoh:** go_router, Navigator 2.0, auto_route.

### 📍 Layanan Lokasi
**Tujuan:** Mengambil lokasi perangkat & izin.  
**Pustaka:** geolocator.

### 🗺️ Integrasi Peta
**Tujuan:** Menampilkan peta interaktif.  
**Pustaka:** flutter_map.

### 📡 Integrasi Bluetooth
**Tujuan:** Komunikasi dengan perangkat GPS eksternal.  
**Pustaka:** flutter_blue_plus.

### 🧩 Komponen UI Utama
- Dashboard / Home Screen  
- Manajemen Perangkat  
- Pelacakan Real-time  
- Manajemen Geofence  
- Peringatan / Notifikasi  
- Profil & Akun Pengguna  
- Visualisasi Data (grafik, statistik)

### ⚠️ Penanganan Error & Logging
Gunakan penanganan kesalahan yang kuat dan logging untuk debugging.  
**Pustaka:** logger, sentry.

### 💾 Penyimpanan Lokal
**Tujuan:** Cache data, preferensi, mode offline.  
**Pustaka:** sqflite, flutter_secure_storage.

### 🧪 Pengujian
- **Unit Test**  
- **Widget Test**  
- **Integration Test**

---

## 🎨 Aset (Gambar, Ikon, Logo)

### 🖼️ Logo Aplikasi
Digunakan di splash screen, ikon aplikasi, dan dalam UI.  
**Format:** PNG / SVG.

### 🧭 Ikon
Untuk navigasi, tombol, perangkat, status, dll.  
**Format:** SVG / PNG.

### 📍 Penanda Peta
Ikon kustom untuk perangkat, pusat geofence, atau POI.  
**Format:** PNG.

### 🪶 Ilustrasi / Empty State
Untuk halaman kosong seperti "Belum ada perangkat yang ditambahkan".

### 🚀 Splash Screen
**Format:** PNG / JPG.

### 🌐 Favicon (Web)
**Lokasi:** `web/favicon.png`

---

## 💡 Catatan
- Struktur backend belum diimplementasikan.  
- Aplikasi Flutter masih fokus pada UI, integrasi lokasi, dan Bluetooth.  
- Backend dan API akan ditambahkan di tahap berikutnya.

---

## 📦 Teknologi Utama
- **Frontend:** Flutter (Dart)  
- **Backend (rencana):** Node.js / Firebase / Go  
- **Database (rencana):** PostgreSQL / Firestore  
- **Real-time:** WebSocket / FCM  
- **Map:** OpenStreetMap (flutter_map)

---

## 👨‍💻 Kontributor
- Akmal Ghani – Pengembang Flutter & UI/UX
