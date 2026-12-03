# Pulse Music — Pemutar Musik Android Bergaya Apple Music dengan Deteksi TWS

Proyek Android Studio (Kotlin + Jetpack Compose + Material 3 + Media3 ExoPlayer) untuk pemutar musik lokal bergaya Apple Music yang mendukung pembacaan perangkat TWS (*True Wireless Stereo*) secara real-time.

## Fitur Utama
1. **Antarmuka Mirip Apple Music**:
   - Tema gelap elegan dengan aksen merah khas (`#FA243C`), tab **Dengarkan**, **Pustaka**, dan **Cari**.
   - **MiniPlayer** melayang dan layar **Now Playing** dengan gradien warna dinamis yang diambil otomatis dari sampul album (*Palette API*) serta animasi skala sampul album saat *play/pause*.
   - Dukungan **Lirik Sinkron (`.lrc`)** apabila file `.lrc` tersedia di folder yang sama dengan lagu.
2. **Pembacaan & Monitoring TWS Real-Time (`TwsMonitor.kt`)**:
   - Mendeteksi perangkat audio aktif melalui `AudioDeviceCallback` (Bluetooth A2DP, Bluetooth LE Audio TWS, USB DAC, dan Headset kabel).
   - Membaca **nama perangkat TWS**, **persentase baterai** (via `ACTION_BATTERY_LEVEL_CHANGED` & `BluetoothDevice.getBatteryLevel()`), serta **codec audio & sample rate** aktif (SBC, AAC, aptX, aptX HD, LDAC, LC3).
   - Dilengkapi **Dynamic Bass Boost** (AudioFX `BassBoost` + `Equalizer` terhubung ke `ExoPlayer`) dan auto-pause saat TWS terputus (`setHandleAudioBecomingNoisy(true)`).
3. **Pemutar Musik Latar Belakang (`MediaSessionService`)**:
   - Menggunakan AndroidX Media3 ExoPlayer dengan kontrol notifikasi/lockscreen dan dukungan tombol sentuh TWS (play/pause, next, previous).

## Cara Membuka & Menjalankan di Android Studio
1. Ekstrak file `PulseMusic-Android.zip`.
2. Buka **Android Studio** (versi Ladybug / Meerkat atau lebih baru) -> pilih **Open** -> arahkan ke folder `PulseMusicApp`.
3. Tunggu proses **Gradle Sync** selesai (pastikan koneksi internet aktif untuk mengunduh dependensi Media3, Coil, dan Compose).
4. Hubungkan HP Android (Android 8.0+ / API 26+) via USB Debugging, lalu klik **Run**.
5. Saat aplikasi pertama kali dibuka, berikan izin **Audio/Musik** dan **Perangkat Sekitar (Bluetooth)** agar daftar lagu dan informasi TWS terbaca lengkap.
