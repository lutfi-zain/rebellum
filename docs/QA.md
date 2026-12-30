# Pengujian dan serah terima prototipe

[Beranda](../README.md) · [Persyaratan](PRD.md) · [Inventaris frame](IA.md)

## Versi yang didokumentasikan

| Objek | Bukti |
| --- | --- |
| Canvas | [Rebellum · Project Management Design System](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU), halaman 06, ID `yY6bfUSYtU` |
| Revisi | 28 frame berstatus draft. Waktu perubahan terakhir pada frame dalam rentang 30 Desember 2026, 09.37.20–09.37.30 UTC. |
| Cakupan | 14 tampilan × 2 ukuran. Sampul 00 dan contoh commerce tidak termasuk pengujian aplikasi. |
| Acuan data | Product team, empat orang, dua Project, dua Epic, lima Story, tiga Subtask. Tanggal acuan 30 Desember 2026. |
| Acuan desain | [DESIGN.md](../DESIGN.md) dan [135 token serta 28 master](DESIGN-REFERENCE.md) |

### Hasil pemeriksaan yang sudah dilakukan

Hasil berikut berasal dari pemeriksaan saat implementasi. Saat penulisan dokumentasi, waktu perubahan seluruh frame dicocokkan kembali dengan metadata canvas.

| Pemeriksaan | Hasil dan batas bukti |
| --- | --- |
| Pembacaan setelah penyuntingan | 28 dari 28 dokumen frame memuat perubahan untuk aturan environment. |
| Render Chrome dari dokumen Doop | 28 dari 28 terbuka dengan navigasi dan isi utama. Contoh dialog membuka dialog yang sesuai. Tidak ditemukan kelebihan lebar pada akar dokumen di ukuran frame awal. |
| Interaksi Code dan Task details | Kedua bentuk skrip diuji pada 1440 dan 390 px. Empat kombinasi melewati pemeriksaan pengelompokan, commit, pencarian, validasi, prioritas mapping, Save, Cancel, dan penghapusan aturan. |
| Pengaturan langsung | Pada kedua ukuran, tester di Integrations mengenali `release/uat-q1` sebagai UAT dan `main` sebagai Production. |
| Lebar menengah | Setelah perbaikan, pemeriksaan terarah mencakup 721, 768, 960, 961, 1024, 1119, 1120, 1140, dan 1200 px. Cakupan berbeda per lebar. |
| Screenshot native Doop | Delapan frame berhasil diambil pada tahap awal. Layanan berikutnya gagal membuka Chromium. Pemeriksaan 28 frame dilanjutkan dengan dokumen hasil ekspansi Doop di Chrome. Audit geometri native seluruh frame belum selesai. |

Inspeksi native menandai beberapa batas area gulir dan konten di belakang dialog. Pada Code mobile, daftar dapat digulir hingga branch terakhir. Belum ada audit lengkap pembaca layar, perangkat sentuh fisik, seluruh kombinasi tema gelap, dan pengujian kegunaan dengan peserta.

## Cara menjalankan ulang

Gunakan [peta frame](IA.md) untuk membuka kondisi awal setiap kasus. Gunakan data uji. Untuk kasus yang mencakup beberapa layar, pindah lewat navigasi internal agar perubahan tetap tersedia. Muat ulang frame sebelum beralih ke kasus yang membutuhkan data awal. Ulangi skenario utama pada lebar desktop 1440 px dan ponsel 390 px. Catat ID frame, ukuran, langkah, hasil aktual, dan bukti jika ada perbedaan.

Tabel berikut memuat skenario regresi yang disarankan. Bandingkan hasil aktual dengan kolom terakhir. Hanya bagian hasil pemeriksaan di atas yang mencatat pengujian yang sudah dijalankan.

### Pekerjaan, dokumen, dan perencanaan

| Kasus | Syarat | Langkah | Hasil yang diharapkan |
| --- | --- | --- | --- |
| W01 | R01 | Buka pemilih workspace. Buat nama kosong, nama Product team, lalu nama unik. | Dua percobaan pertama ditolak, nama unik tampil pada header. |
| W02 | R01, R02 | Add work → Subtask → RB-104. Coba simpan tanpa judul lalu isi judul. | Form tetap terbuka saat kosong. Setelah disimpan, anak terlihat pada Story yang dipilih. |
| W03 | R02 | Periksa Release train di RB-104. Beri nilai khusus untuk RB-105 lalu kembali ke RB-104. | Nilai lokal anak bisa berbeda dan nilai induk tidak berubah. |
| W04 | R02 | Buka Relations di RB-104 dan telusuri Depends on. Tambahkan komentar pada tugas tujuan. | RB-103 terbuka. Komentar muncul di Activity → Comments. |
| W05 | R03 | Preview deskripsi dengan heading dan blok kode. Buka checkout-flow.md, perbesar, pulihkan, lalu kembali. | Teks, diagram contoh, dan kode tampil. Pengguna kembali ke RB-104. |
| W06 | R03 | Coba pilih berkas Markdown 200.001 byte. Pilih kembali berkas kecil yang valid. | Berkas besar tidak masuk lampiran. Berkas valid dapat dibaca. |
| W07 | R04 | Cari RB-104, pilih tanggal yang beririsan, lalu ubah pencarian agar kosong. Klik Clear all. | Hasil mempertimbangkan rentang. Filter dapat dihapus tanpa mengubah item. |
| W08 | R04 | Di Gantt, ganti Day sampai Year dan kembali. Ubah Group, pilih kolom Actual, dan geser bar. | Label skala dan kelompok berubah. Jadwal baru dapat diperiksa pada detail. |
| W09 | R04, R07 | Nonaktifkan To do → Done. Coba pindah kartu Guest checkout ke Done. Aktifkan kembali dan coba lagi. | Perpindahan pertama ditolak. Setelah izin dipulihkan, kartu dapat berpindah. |
| W10 | R05 | Buka Daily log, periksa tanggal 29 Desember, hapus log 0,5 md. | Aktual RB-104 menjadi 1 md dan sisa estimasi menjadi 4 md. |
| W11 | R05 | Buka Daily limit. Bandingkan draf 1 md dengan 0,5 md. Simpan 0,5 md, lalu koreksi kombinasi yang sama. | Draf awal menunjukkan 4 jam lembur. Draf kedua tepat 1 md total. Edit mengganti entri. |
| W12 | R06 | Periksa Team capacity awal. Nonaktifkan semua widget dan simpan. Aktifkan satu lalu Restore defaults. | Awalnya 663 md masih bebas. Minimal satu widget wajib aktif. Reset kembali ke empat widget. |
| W13 | R06 | Buka My work sebagai Maya. Bandingkan Desember 2026 dengan periode yang tidak mencakup hari ini. | Ringkasan beralih dari fokus hari ini ke periode, dengan tugas yang beririsan. |
| W14 | R06 | Masukkan estimasi melampaui sisa tim pada Story baru. | Peringatan menyebut selisih. Penyimpanan tetap tersedia. |

### Keanggotaan dan integrasi

| Kasus | Syarat | Langkah | Hasil yang diharapkan |
| --- | --- | --- | --- |
| G01 | R07 | Invite satu alamat uji. Coba duplikat, Resend, lalu Revoke. | Tidak ada dua undangan untuk alamat sama. Undangan dapat dibatalkan. |
| G02 | R07 | Coba menurunkan role satu-satunya Owner. Promosikan anggota lain lalu tinjau menu lagi. | Owner terakhir terlindungi. Saat ada dua Owner, pilihan berubah. |
| G03 | R07 | Buka avatar → Connected accounts → Manage. Gunakan Sync now dua kali. | Integrations terbuka. Commit contoh c81f402 hanya ditambahkan sekali. |
| G04 | R08 | Log commit dengan judul `fix: [RB-104] retry`. Tautkan commit Unmatched ke RB-105. | Issue key pertama dikenali. Commit kedua tampil sebagai Manual setelah ditautkan. |
| G05 | R08 | Buka GitHub pada RB-104. Fokuskan ringkasan commit pertama lalu tekan Enter. | Tiga branch, termasuk via RB-105. Dua commit pada feat/saved-card dapat dibuka dan ditutup. |
| G06 | R09 | Pilih UAT pada RB-104 lalu buka Code dan pilih UAT tanpa filter. | Pada Story 2/3, pada Code 3/5. PR #145 masih Pending. |
| G07 | R09 | Pilih Production di Code. Cari feat/payment-token. | PR #146 Merged dan Deploying tetap masuk kelompok belum terdeploy. |
| G08 | R09 | Tautkan `rebellum/web@feat/uat-tests` sebagai branch baru. | Nama branch saja tidak memberi deployment. UAT berubah menjadi 3/6. |
| G09 | R10 | Jalankan [uji prioritas mapping](GITHUB.md) dengan Release dan pola Exact tambahan. | Exact mengalahkan Prefix dan Prefix mengalahkan Contains. Perubahan tersimpan mengelompokkan ulang PR #142. |
| G10 | R10 | Buat nama kosong, lalu pola Exact dev duplikat. Perbaiki, simpan, hapus baris baru, dan pilih Cancel. | Fokus diarahkan ke masalah. Draf dapat diperbaiki. Pembatalan terakhir mempertahankan aturan tersimpan. |
| G11 | R10 | Masukkan `device-fix`, `UAT`, dan `release/uat-q1` pada aturan awal. | Dua input pertama tidak cocok. Input terakhir cocok dengan UAT. |

## Uji aksesibilitas dan kegunaan berikutnya

1. Selesaikan navigasi Code → aturan → kembali hanya dengan keyboard. Periksa fokus saat panel diperluas, daftar digambar ulang, dan dialog ditutup.
2. Dengan pembaca layar, periksa apakah rasio environment, perubahan hasil tester, dan pesan validasi memiliki nama yang jelas dan diumumkan satu kali.
3. Pada ponsel fisik, uji jangkauan tombol Save dengan keyboard layar terbuka. Periksa daftar panjang, pembesaran teks, landscape, dan reduced motion.
4. Uji nama branch serta nama environment panjang, tugas tanpa catatan, daftar tanpa hasil, koneksi terputus, dan beberapa PR menuju satu environment.
5. Untuk sesi dengan peserta, berikan tugas netral berikut dan catat langkah, kesalahan, dan jawaban peserta tanpa membocorkan jalur menu.

> Tim akan menjalankan pengujian UAT. Tentukan perubahan kartu tersimpan yang masih tertinggal, siapa pemilik tugasnya, dan bukti apa yang mendukung kesimpulan Anda. Setelah itu, periksa apakah tim masih punya ruang untuk pekerjaan 10 md pada periode yang sedang terlihat.

Kunci untuk fasilitator memakai fixture awal. RB-105 milik Julian Cole masih memiliki PR #145 yang Open ke UAT. Periode awal menampilkan 663 md bebas untuk tim. Sisa agregat ini belum menjamin ketersediaan orang tertentu pada tanggal tertentu.
