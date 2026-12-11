# Dynamic Island Android

Overlay bergaya Dynamic Island di bagian atas layar Android, dibuat dengan Kotlin dan Jetpack Compose. Overlay menampilkan kontrol musik dan bisa melebar saat ditekan.

## Target

| Item | Nilai |
|---|---|
| minSdk | 30 (Android 11) |
| targetSdk | 36 (Android 16) |
| Bahasa | Kotlin |
| UI | Jetpack Compose (Material 3) |

## Fitur

- [x] Overlay pil di atas aplikasi lain
- [x] Pil melebar dan mengecil saat ditekan
- [x] Membaca judul, artis, dan cover dari sesi musik yang aktif
- [x] Tombol play, pause, dan skip

## Struktur Project

```
app/src/main/java/com/example/dynamicisland/
├── MainActivity.kt                 # Cek izin overlay dan akses notifikasi
├── service/
│   ├── OverlayService.kt           # Foreground service, pemilik WindowManager
│   └── MediaListenerService.kt     # NotificationListenerService, akses MediaSession
├── overlay/
│   ├── IslandWindow.kt             # Pembungkus ComposeView dengan lifecycle sendiri
│   └── IslandState.kt              # State bersama: media, expanded, kontrol
└── ui/
    └── IslandPill.kt               # Composable pil
```

## Tahapan Pengerjaan

### Tahap 1: Izin overlay

`MainActivity` mengecek `Settings.canDrawOverlays()`. Jika belum diizinkan, user diarahkan ke `ACTION_MANAGE_OVERLAY_PERMISSION`. Status dicek ulang saat `ON_RESUME`.

### Tahap 2: Overlay kosong

`OverlayService` berjalan sebagai foreground service dan menampilkan `IslandWindow` lewat `WindowManager` dengan `TYPE_APPLICATION_OVERLAY`.

- `foregroundServiceType="specialUse"` wajib di Android 14 ke atas.
- Notifikasi channel dibuat dengan `IMPORTANCE_MIN` supaya tidak mengganggu.

### Tahap 3: Compose di luar Activity

`ComposeView` di overlay tidak punya lifecycle sendiri. `OverlayOwner` menyediakan `LifecycleOwner`, `SavedStateRegistryOwner`, dan `ViewModelStoreOwner`.

> Urutan `performAttach()` lalu `performRestore(null)` harus dijaga. Kalau dibalik, Compose akan crash.

### Tahap 4: Membaca data musik

`MediaListenerService` memakai `MediaSessionManager.getActiveSessions()` dan mendengarkan perubahan sesi. Data dikirim ke `IslandState` lewat `MediaInfo`.

- Membutuhkan akses notifikasi yang diaktifkan user.
- Metadata dan status play diambil dari `MediaController.Callback`.

### Tahap 5: Izin akses notifikasi

`MainActivity` menambahkan langkah kedua: cek `NotificationManagerCompat.getEnabledListenerPackages()` dan arahkan user ke `ACTION_NOTIFICATION_LISTENER_SETTINGS`.

### Tahap 6: Kontrol dan pil melebar

`IslandPill` membaca state dari `IslandState` dan menampilkan:

- **Compact:** judul lagu saat diputar, atau teks default.
- **Expanded:** cover, judul, artis, tombol play/pause, dan skip.

Ukuran pil dianimasikan dengan `animateDpAsState`. Karena `IslandWindow` memakai `WRAP_CONTENT`, window mengikuti ukuran konten secara otomatis.

## Cara Menjalankan

1. Clone repo ini dan buka di Android Studio.
2. Sesuaikan `applicationId` dan package name jika perlu.
3. Build dan install ke perangkat Android 11 sampai 16 atau lebih baru.
4. Buka aplikasi, beri izin **Tampil di atas aplikasi lain**.
5. Beri izin **Akses notifikasi** untuk aplikasi ini.
6. Tekan **Jalankan overlay**.

## Cara Tes

- [ ] Overlay tetap muncul saat berpindah ke aplikasi lain
- [ ] Putar musik di Spotify atau YouTube Music, judul muncul di pil
- [ ] Ketuk pil, pil melebar dan menampilkan cover, judul, dan artis
- [ ] Tombol play/pause mengubah status musik
- [ ] Tombol skip berpindah ke lagu berikutnya

## Catatan Kompatibilitas

- **Android 11 sampai 12:** izin notifikasi otomatis aktif. Foreground service lebih longgar.
- **Android 13:** `POST_NOTIFICATIONS` perlu izin runtime.
- **Android 14 ke atas:** `foregroundServiceType` wajib dideklarasikan.
- **Android 15 ke atas:** ada batasan tambahan untuk beberapa tipe foreground service.
- Sentuhan di overlay bisa berbeda antarperangkat dan versi, jadi perlu diuji di lebih dari satu HP.

## Rencana Berikutnya

- [ ] Timer dan stopwatch
- [ ] Notifikasi singkat yang muncul di overlay
- [ ] Animasi window manual jika diperlukan
- [ ] Pengaturan warna dan ukuran pil
