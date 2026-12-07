# AI Agent Skills: Otomasi Operasional Magang

Repositori ini berisi **5 AI Agent Skills** berbasis standar terbuka (`SKILL.md`) yang dirancang untuk mengotomatisasi aktivitas administratif dan operasional harian mahasiswa magang di lima sektor berbeda.

## Daftar Studi Kasus & Alur Kerja AI Agent

| No | Lokasi Magang | Nama Skill | Fokus Tugas & Alur Kerja Baru |
| :--- | :--- | :--- | :--- |
| **1** | Administrasi Perkantoran (Pemda) | `pemda-notulensi-rapat` | Transkrip poin rapat -> Ekstraksi keputusan & PIC -> Tabel matriks tindak lanjut rapat dinas. |
| **2** | Klinik Dokter (Registrasi & Layanan) | `klinik-jadwal-kontrol` | Verifikasi status rujukan/BPJS -> Pencocokan jadwal praktik dokter -> Draf pengingat kontrol pasien. |
| **3** | Digital Marketing Agency | `agency-brief-kompetitor` | Analisis kelemahan/keunggulan kompetitor -> Pemetaan USP produk -> Penyusunan *Creative Brief* klien. |
| **4** | Perusahaan Sawit (Bagian HRD) | `sawit-rekap-absensi` | Validasi log kehadiran & jam lembur kebun/pabrik -> Deteksi ketidakhadiran -> Rekapitulasi data payroll. |
| **5** | Bank (Bagian Kredit) | `bank-monitoring-kolektibilitas` | Klasifikasi hari tunggakan nasabah (DPD) -> Penentuan status kolektibilitas -> Draf surat pengingat/SP. |

## Cara Penggunaan
1. Salin folder `skills/` ke dalam direktori kerja AI Agent yang mendukung format `SKILL.md` (seperti OpenCode, Cursor, atau Claude Code).
2. Jalankan perintah menggunakan format `/nama-skill` diikuti data studi kasus yang ingin diproses.
