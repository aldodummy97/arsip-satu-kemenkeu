![Arsiper Sakem v2.0 — Ekstensi Chrome untuk Satu Kemenkeu. Ilustrasi progres pengarsipan.](https://raw.githubusercontent.com/aldodummy97/arsip-satu-kemenkeu/11e1b5bcd1514c37a6db69ac2dd48462ea491983/Sakem-Blue.png)

**[Unduh v2.0 (ZIP)](https://github.com/aldodummy97/arsip-satu-kemenkeu/raw/refs/heads/main/arsip-satu-extension-v2_0.zip)** · [Instalasi](#instalasi) · [Cara pakai](#cara-pakai) · [Pantau progres](#pantau-progres) · [Riwayat versi](#riwayat-versi)

**Arsiper Satu Kemenkeu** mengarsipkan surat masuk secara otomatis. Tekan **Start** sekali untuk memulai. Arsiper Sakem mencentang surat, memilih **Arsipkan**, lalu menekan **Simpan** hingga proses selesai.

**Untuk penggunaan internal** · Chrome Manifest V3 · Tampilan Sakem 2025 atau lebih baru

## Instalasi

1. Ekstrak ZIP ke folder permanen. Biarkan folder tetap di sana selama ekstensi digunakan.
2. Buka `chrome://extensions` di Chrome dan aktifkan **Developer mode**.
3. Klik **Load unpacked**, lalu pilih folder yang berisi `manifest.json`.

## Cara pakai

> **Periksa daftar surat sebelum menekan Start.** Ekstensi memilih semua surat dalam setiap kelompok dan mengonfirmasi penyimpanan secara otomatis.

1. Buka **Surat Masuk** di Sakem, lalu pilih **Arsiper Sakem** dari menu ekstensi Chrome.
2. Gunakan jeda bawaan **2.000 ms** untuk percobaan pertama, lalu tekan **Start**.
3. Pantau proses hingga selesai atau tekan **Stop** untuk berhenti. Periksa hasilnya di Sakem.

## Pantau progres

| Indikator | Cara membacanya |
| --- | --- |
| **Processed / Remaining** | Jumlah surat yang sudah diproses dan yang tersisa, berdasarkan total pada navigasi halaman. |
| **Stage Indicator** | Kuning menandai tahap aktif. Hijau berarti tahap tersebut selesai. |
| **Activity Log** | Catatan waktu, tindakan, dan hasil setiap kelompok surat. |

**Proses tersendat?** Ekstensi mencoba kembali setelah lima siklus tanpa kemajuan. Jika halaman lambat merespons, tekan **Stop**, perpanjang **Custom Delay**, lalu periksa daftar surat sebelum memulai lagi.

## Riwayat versi

- **v2.0** — Mendukung tampilan Sakem 2025, mendeteksi dialog **Simpan**, dan memperbaiki penghitungan surat agar tidak mengambil angka dari tab Disposisi. Menambahkan indikator tahap, bilah progres, dan log berwarna.
- **v1.7** — Versi awal untuk tampilan lama Sakem dengan pengarsipan otomatis, penghitung surat, dan log aktivitas.

Dikembangkan oleh [Aldo Wicaks](https://github.com/aldodummy97).
