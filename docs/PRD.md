# Spesifikasi produk Rebellum

[Beranda](../README.md) · [Peta layar](IA.md) · [Skenario uji](QA.md)

Dokumen ini mencatat keputusan produk dan perilaku yang dapat ditinjau pada prototipe per 30 Desember 2026. Kriteria di bawah dapat dipakai untuk evaluasi desain. Efektivitasnya bagi pengguna masih perlu diuji dengan peserta.

## Masalah dan hasil yang diinginkan

Perencanaan membutuhkan angka yang menghubungkan kapasitas tim, pekerjaan yang sudah menghabiskan waktu, dan estimasi tersisa. Menghitung kartu terbuka saja melewatkan pekerjaan yang sudah menyerap waktu. Menjumlahkan seluruh estimasi sekaligus dengan aktual juga bisa menghitung jam yang sama dua kali.

Pekerjaan sehari-hari memerlukan hubungan yang sama jelasnya antara jadwal, catatan harian, dan kode. Satu story dapat menyentuh beberapa repo dan memiliki subtask. Tim perlu mengetahui PR mana yang masuk UAT dan mana yang masih menunggu tanpa menebak dari status story.

| Pengguna | Keputusan yang perlu diambil | Hasil yang dapat diperiksa |
| --- | --- | --- |
| Project manager | Apakah tim masih bisa menerima pekerjaan? | Melihat kapasitas, aktual, rencana, dan sisa dalam periode yang sama. Dapat menyimpan estimasi walau ada peringatan. |
| Koordinator tim | Apa yang perlu dijadwal ulang atau dibuka blokirnya? | Memfilter pekerjaan, melihat relasi, menggeser jadwal, dan meninjau status di Board. |
| Kontributor | Apa yang harus saya selesaikan dan laporkan? | Membedakan pekerjaan hari ini, berikutnya, dan selesai. Mencatat waktu lintas tugas tanpa menggandakan entri. |
| Developer atau reviewer | Perubahan mana yang belum masuk environment tujuan? | Memeriksa branch, PR, commit, asal subtask, dan alasan sebuah branch masih menunggu. |
| Pengelola workspace | Bagaimana tim mengatur cara bekerja? | Mengatur label, transisi, anggota, repo, dan aturan target branch. |

Peran pekerjaan di tabel ini berbeda dari pilihan akses Owner, Admin, Member, dan Viewer. Prototipe belum menerapkan pembatasan akses menyeluruh.

## Ruang lingkup dan kriteria penerimaan

| ID | Kemampuan | Kriteria yang bisa diamati | Rujukan |
| --- | --- | --- | --- |
| R01 | Workspace dan hierarki | Pengguna memilih atau membuat workspace, lalu membuat Project → Epic → Story → Subtask dengan parent yang sesuai. | [Panduan](USER-GUIDE.md) |
| R02 | Pengelolaan tugas | Detail memuat pemilik, tanggal, status, prioritas, label, estimasi, aktual, relasi, dan kolom turunan. Komentar tampil di Activity. | [Panduan](USER-GUIDE.md) |
| R03 | Dokumen | Deskripsi bisa ditulis dan ditinjau. Lampiran Markdown terbuka sebagai dokumen dengan jalur kembali ke tugas. | [Panduan](USER-GUIDE.md) |
| R04 | Tampilan kerja | List dan Gantt menawarkan kelompok dan kolom. Gantt menyediakan lima skala. Board mengikuti workflow dan menolak perpindahan terlarang. | [Navigasi](IA.md) |
| R05 | Waktu dan lembur | Catatan per tugas, kontributor, dan tanggal bisa dibuat, dikoreksi, dan dihapus. Total harian di atas 1 md menunjukkan lembur. | [Kapasitas](CAPACITY.md) |
| R06 | Dashboard | Team capacity mendukung periode, cakupan orang, dan pilihan widget. My work menunjukkan pekerjaan orang terpilih. | [Kapasitas](CAPACITY.md) |
| R07 | Konfigurasi | Status, label, dan tujuan transisi dapat disunting. Owner terakhir tetap terlindungi. Akun pribadi dan integrasi workspace punya pintu masuk terpisah. | [Pengaturan](SETTINGS.md) |
| R08 | Jejak kode | Branch dapat ditautkan. Judul commit dengan issue key dikenali. Story juga memuat branch subtask dengan label asal. | [GitHub](GITHUB.md) |
| R09 | Deployment | Pemilihan environment memisahkan yang sudah dan belum terdeploy. Pengguna bisa menelusuri ke PR dan membuka commit per branch. | [GitHub](GITHUB.md) |
| R10 | Pemetaan environment | Admin dapat menguji, menyimpan, dan membatalkan aturan Exact, Prefix, dan Contains. Angka berubah mengikuti aturan tersimpan. | [GitHub](GITHUB.md) |

## Keputusan yang memengaruhi interpretasi

- **Satuan waktu.** Satu hari standar 1 md. Ketika aktual melebihi batas itu, prototipe menampilkan lembur dan tetap mengizinkan penyimpanan. Istilah *Daily limit* di canvas merujuk pada contoh ini.
- **Perencanaan.** Story dan Subtask memiliki anggaran sendiri. Manajer perlu memisahkan usaha story dari usaha subtask agar angka tidak terhitung dua kali.
- **Ketergantungan.** Relasi membantu tim memutuskan urutan kerja. Aturan transisi status mengendalikan perpindahan. Keduanya berdiri sendiri.
- **Rilis.** Sebuah branch dapat aktif meski PR ke UAT sudah berhasil. PR yang telah digabung dapat pula masih menunggu deployment. Saran menutup tugas tetap membutuhkan tindakan pengguna.
- **Cakupan.** Tampilan Code memakai hasil filter. GitHub pada story memakai tautan story dan subtask langsung. Dua angka yang berbeda bisa sama-sama benar.

## Batas prototipe dan keputusan lanjutan

| Topik | Perilaku saat ini | Keputusan sebelum implementasi produksi |
| --- | --- | --- |
| Kalender | Kapasitas Senin–Jumat, tanggal acuan tetap | Siapa mengelola hari libur, cuti bersama, cuti yang disetujui, dan kapasitas individu? |
| Jam yang belum dicatat | Riwayat lama memakai angka contoh. Belum ada rekonsiliasi hari kosong berdasarkan rencana. | Apakah hari kosong membakar rencana, dan bagaimana koreksi mundur mengubah laporan? |
| Estimasi | Perubahan tertentu muncul di Activity | Tentukan riwayat revisi yang wajib disimpan, penanggung jawab, dan aturan pembulatan. |
| Hierarki | Empat tipe tetap di dalam workspace, kolom tambahan berbentuk teks | Apakah tipe, kedalaman hierarki, jenis nilai, dan aturan pewarisan perlu dapat diubah? |
| Kolaborasi | Data dalam satu frame, aksi akun dan undangan disimulasikan | Tentukan matriks izin, batas antar-workspace, akses bagi anggota yang dicabut, dan penanganan edit bersamaan. |
| Integrasi | Contoh merge, deployment, dan Sync now berasal dari fixture | Tentukan sumber bukti deployment, perilaku pada retry, rollback, PR ganda, dan repo dengan konvensi berbeda. |

Tidak ada penyimpanan permanen, pengiriman email, autentikasi nyata, eksekusi pipeline, atau layanan unggah produksi dalam cakupan demonstrasi. Lihat [catatan teknis](ARCHITECTURE.md) untuk batas implementasinya.
