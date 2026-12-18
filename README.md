# CampusTask – Pengelola Tugas Mahasiswa

CampusTask adalah aplikasi Android untuk membantu mahasiswa mengelola tugas perkuliahan, mencatat deadline, menentukan prioritas, dan memantau status pengerjaan tugas secara terstruktur.

Aplikasi ini dikembangkan sebagai proyek UAS mata kuliah Mobile Programming menggunakan Kotlin dan Jetpack Compose.

## Fitur Utama

- **Dashboard:** Menampilkan ringkasan tugas mahasiswa berdasarkan status pengerjaan.
- **Tambah Tugas:** Menambahkan tugas dengan judul, mata kuliah, deskripsi, deadline, prioritas, dan status.
- **Daftar Tugas:** Melihat seluruh tugas yang tersimpan.
- **Detail Tugas:** Melihat informasi lengkap tugas.
- **Edit Tugas:** Mengubah informasi tugas.
- **Hapus Tugas:** Menghapus tugas dengan dialog konfirmasi.
- **Filter Status:** Menyaring tugas berdasarkan status TODO, IN_PROGRESS, dan DONE.
- **Penyimpanan Lokal:** Menyimpan data tugas menggunakan Room Database.

## Teknologi yang Digunakan

- Kotlin
- Jetpack Compose
- Material 3
- Navigation
- ViewModel
- StateFlow
- Repository Pattern
- Room Database
- Kotlin Coroutines

## Arsitektur Aplikasi

CampusTask menggunakan pemisahan komponen untuk mengelola data dan antarmuka:

- **UI:** Jetpack Compose untuk membangun antarmuka pengguna.
- **ViewModel:** Mengelola state dan interaksi UI.
- **Repository:** Menghubungkan ViewModel dengan sumber data.
- **DAO:** Mengatur operasi database.
- **Room Database:** Menyimpan data tugas secara lokal.

## Struktur Project

```text
com.example.campustask
├── data
│   ├── Task.kt
│   ├── TaskDao.kt
│   ├── TaskDatabase.kt
│   └── TaskRepository.kt
├── navigation
│   └── AppNavigation.kt
├── ui
│   ├── screens
│   │   ├── DashboardScreen.kt
│   │   ├── TaskListScreen.kt
│   │   ├── AddEditTaskScreen.kt
│   │   └── TaskDetailScreen.kt
│   └── components
│       └── TaskCard.kt
└── viewmodel
    ├── TaskViewModel.kt
    ├── TaskViewModelFactory.kt
    └── TaskViewModelProvider.kt
```

## Cara Menjalankan Aplikasi

1. Clone repository ini:

   ```bash
   git clone https://github.com/Gufron2310/CampusTask.git
   ```

2. Buka project menggunakan Android Studio.
3. Tunggu proses Gradle Sync selesai.
4. Hubungkan perangkat Android atau jalankan emulator.
5. Klik tombol Run untuk menjalankan aplikasi.

## Identitas Pengembang

- **Nama:** Muhammad Syahrul Iqbal Gufroni
- **NIM:** 230605110150
- **Program Studi:** Teknik Informatika
- **Perguruan Tinggi:** UIN Maulana Malik Ibrahim Malang
- **Jenis Proyek:** Individu
- **Mata Kuliah:** Mobile Programming

## Repository

https://github.com/Gufron2310/CampusTask

## Pengembangan

CampusTask dikembangkan sebagai Minimum Viable Product (MVP) untuk memenuhi kebutuhan dasar pengelolaan tugas mahasiswa. Pengembangan lanjutan dapat mencakup notifikasi pengingat deadline menggunakan WorkManager serta penyempurnaan UI/UX.
