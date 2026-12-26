# ORIGIN VOICE CONTROL v1.0

Aplikasi Android Kotlin untuk kontrol suara berbahasa Indonesia.

## Target
- Redmi Note 12 / Android 8.0+
- minSdk 26, compileSdk 35
- Bahasa pengenalan: id-ID
- Kata pemicu: "Hey Origin"

## Perintah versi awal
- "Hey Origin" lalu "buka WhatsApp"
- "Hey Origin" lalu "buka YouTube"
- "Hey Origin" lalu "buka kamera"
- "Hey Origin" lalu "buka pengaturan"
- "Hey Origin" lalu "kembali ke layar utama"
- "Hey Origin" lalu "matikan Origin"

## Build
Buka folder ini di Android Studio atau IDE Android yang mendukung Gradle.
Build APK melalui task `:app:assembleDebug`.

## Catatan penting
Ini prototipe awal. Android SpeechRecognizer bukan mesin hotword hemat daya yang selalu aktif.
Layanan mikrofon foreground membutuhkan izin eksplisit, notifikasi persisten, dan dapat dibatasi
oleh MIUI/penghemat baterai. Pengenalan suara umumnya membutuhkan layanan speech recognition
yang tersedia dan koneksi jaringan pada sebagian perangkat. Jangan gunakan untuk merekam orang
tanpa sepengetahuan atau persetujuan mereka.
