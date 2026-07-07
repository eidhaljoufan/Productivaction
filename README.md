**ProductivAction
**

ProductivAction adalah aplikasi produktivitas berbasis Android yang dikembangkan menggunakan Java Native dan Material Design 3. Aplikasi ini dirancang untuk membantu pengguna mengelola aktivitas sehari-hari melalui berbagai fitur dalam satu aplikasi yang sederhana, modern, dan mudah digunakan.

Dengan menggabungkan pengelolaan jadwal, daftar tugas, catatan, pengatur waktu fokus, hingga rekomendasi aktivitas secara acak, ProductivAction bertujuan membantu pengguna meningkatkan produktivitas tanpa memerlukan koneksi internet maupun layanan cloud.

Latar Belakang

Banyak aplikasi produktivitas hanya berfokus pada satu fungsi, seperti mencatat tugas atau membuat jadwal. ProductivAction dikembangkan sebagai solusi all-in-one yang mengintegrasikan beberapa fitur produktivitas ke dalam satu aplikasi dengan antarmuka yang konsisten, ringan, dan mudah dipahami.

Selain itu, aplikasi ini juga menerapkan konsep accessibility melalui fitur Voice Assistant serta algoritma sederhana untuk memberikan insight terhadap aktivitas pengguna.

Fitur Utama
Dashboard modern dengan Material Design 3.
Schedule Planner untuk mengatur aktivitas harian.
Todo List untuk mencatat dan mengelola tugas.
Notes untuk menyimpan catatan penting.
Focus Timer (Pomodoro) untuk membantu menjaga konsentrasi.
Random Task Generator dengan daftar aktivitas yang dapat disesuaikan pengguna.
Voice Assistant berbasis Text-to-Speech.
Habit Insight untuk menampilkan ringkasan penggunaan aplikasi berdasarkan aktivitas pengguna.
Navigation Drawer untuk memudahkan perpindahan antar fitur.
Penyimpanan data lokal menggunakan SharedPreferences.
Teknologi yang Digunakan
Java
Android Studio
Android SDK
XML Layout
Material Components
SharedPreferences
TextToSpeech API
Arsitektur Aplikasi

ProductivAction menggunakan arsitektur Android Native yang sederhana sehingga mudah dipahami dan dikembangkan.

User
   │
   ▼
Activity
   │
   ▼
XML Layout
   │
   ▼
SharedPreferences

Seluruh data pengguna disimpan secara lokal menggunakan SharedPreferences, sehingga aplikasi dapat digunakan tanpa koneksi internet.

Tampilan Aplikasi

Aplikasi mengusung tema Dark Mode dengan kombinasi warna ungu dan biru sebagai identitas visual. Seluruh halaman menggunakan desain yang konsisten dengan prinsip Material Design 3, meliputi:

Rounded Card
Modern Typography
Gradient Background
Material Icons
Ripple Effect
Smooth Activity Transition
Algoritma yang Diterapkan

Walaupun tidak menggunakan Artificial Intelligence maupun Machine Learning, ProductivAction menerapkan beberapa algoritma sederhana untuk meningkatkan pengalaman pengguna.

Random Task Generator

Memilih aktivitas secara acak.
Mencegah aktivitas yang sama muncul dua kali berturut-turut menggunakan variabel lastRandom.

Habit Insight

Menghitung frekuensi penggunaan setiap fitur.
Menampilkan aktivitas yang paling sering digunakan.
Menjadi dasar pemberian insight produktivitas.

Voice Assistant

Membacakan informasi aplikasi menggunakan Text-to-Speech.
Kecepatan pembacaan dapat disesuaikan melalui menu Settings.
Keunggulan
Antarmuka modern dan mudah digunakan.
Seluruh fitur berada dalam satu aplikasi.
Tidak memerlukan koneksi internet.
Penyimpanan data lokal yang ringan.
Mendukung aksesibilitas melalui Voice Assistant.
Struktur kode sederhana sehingga mudah dipelajari dan dikembangkan.
Pengembangan Selanjutnya

Beberapa fitur yang dapat dikembangkan pada versi berikutnya antara lain:

Sinkronisasi menggunakan Firebase atau Cloud Database.
Login dan manajemen akun pengguna.
Statistik produktivitas yang lebih lengkap.
Pengingat (Reminder) berbasis notifikasi.
Kalender terintegrasi.
Visualisasi grafik produktivitas.
AI Assistant untuk memberikan rekomendasi aktivitas yang lebih personal.
Pengembang

Jhodie Naufal Kertoprodjo

Project ini dikembangkan sebagai bagian dari pembelajaran pengembangan aplikasi Android Native menggunakan Java, dengan fokus pada penerapan antarmuka modern, manajemen data lokal, serta implementasi algoritma sederhana dalam aplikasi produktivitas.
