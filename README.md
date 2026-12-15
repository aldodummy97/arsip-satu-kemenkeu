# Arsiper Satu Kemenkeu

Ekstensi Chrome untuk mengarsipkan surat masuk di Satu Kemenkeu (Sakem) secara otomatis. Cukup tekan **Start** sekali. Ekstensi akan memilih surat, mengeklik **Arsipkan**, lalu mengonfirmasi **Simpan** untuk setiap kelompok surat hingga selesai.

**[Unduh Arsiper Sakem v2.0 (ZIP)](https://github.com/aldodummy97/arsip-satu-kemenkeu/raw/refs/heads/main/arsip-satu-extension-v2_0.zip)** · [Instalasi](#instalasi) · [Cara pakai](#cara-pakai) · [Riwayat versi](#riwayat-versi)

> [!IMPORTANT]
> Untuk penggunaan internal. Versi 2.0 menggunakan Manifest V3 dan dirancang untuk tampilan Sakem 2025 ke atas. Tampilan sebelum 2025 tidak didukung.

## Instalasi

1. Unduh ZIP dari tautan di atas, lalu ekstrak ke folder permanen. Biarkan folder tersebut tetap di tempatnya selama ekstensi digunakan.
2. Buka `chrome://extensions` di bilah alamat Chrome.
3. Aktifkan **Developer mode** di pojok kanan atas.
4. Klik **Load unpacked**, lalu pilih folder hasil ekstraksi yang berisi `manifest.json`.

## Cara pakai

1. Buka **Surat Masuk** di Sakem dan periksa daftar surat yang akan diarsipkan.
2. Buka **Arsiper Sakem** dari menu ekstensi Chrome. Untuk penggunaan pertama, gunakan jeda bawaan **2.000 ms**.
3. Tekan **Start**. Pantau jumlah surat yang sudah diproses (**Processed**) dan yang tersisa (**Remaining**).
4. Tunggu hingga selesai atau tekan **Stop** untuk menghentikan proses. Periksa hasilnya di Sakem.

> [!WARNING]
> Ekstensi mencentang semua surat dalam setiap kelompok dan mengonfirmasi penyimpanan secara otomatis. Jika ada surat yang masih perlu ditindaklanjuti, periksa kembali daftar sebelum menekan **Start**.

## Pemantauan dan pengaturan

| Fitur | Cara kerja |
| --- | --- |
| Indikator tahap | Menampilkan urutan **Centang → Arsipkan → Simpan**. Kuning menandai tahap aktif dan hijau menandai tahap selesai. |
| Penghitung surat | Membaca jumlah total dari teks “dari X” pada navigasi halaman untuk menghitung surat yang diproses dan tersisa. |
| Activity Log | Mencatat waktu, tindakan, dan hasil setiap kelompok surat selama proses berlangsung. |
| Custom Delay | Mengatur jeda antartindakan dalam milidetik. Jika halaman lambat merespons, coba perpanjang jeda. |
| Auto Recovery | Mencoba kembali secara otomatis setelah lima siklus tanpa kemajuan. |

## Riwayat versi

### v2.0

- Menyesuaikan alur pengarsipan dengan tampilan Sakem 2025 dan mendeteksi dialog **Simpan** secara otomatis.
- Memperbaiki penghitung yang tidak diperbarui atau keliru membaca angka dari tab **Disposisi**.
- Menambahkan indikator tahap, bilah progres, dan warna log berdasarkan jenis pesan.

### v1.7

Versi awal untuk tampilan lama Sakem, dengan pengarsipan otomatis, penghitung surat, dan log aktivitas.

---

Dikembangkan oleh [Aldo Wicaks](https://github.com/aldodummy97).
