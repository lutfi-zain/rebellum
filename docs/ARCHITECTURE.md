# Catatan teknis dan batas implementasi

[Beranda](../README.md) · [Spesifikasi](PRD.md) · [QA](QA.md)

## Bentuk artefak

Implementasi yang bisa dicoba tersimpan di [halaman Workspace Doop](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU). Tiap frame berisi dokumen HTML, CSS, dan JavaScript mandiri. Doop menyuplai token, font, serta instance komponen. JavaScript memilih tampilan awal, merender konten utama, membuka dialog, dan menyimpan perubahan pada objek dalam memori. Repo ini menyediakan dokumentasi Markdown.

Dua bentuk skrip ada di canvas. Layar 01–10 memakai versi lebih panjang, sedangkan 11–14 memakai versi ringkas. Nama fungsi di bawah merujuk ke versi yang mudah dibaca pada [Task details](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=PhVP5siFXB). Beberapa fungsi lama didefinisikan kembali. Saat meninjau perilaku, periksa penugasan terakhir yang aktif serta handler yang memanggilnya.

| Area | Titik penelusuran di frame | Perilaku |
| --- | --- | --- |
| Navigasi | `scene`, `go`, `render`, `#main`, `#edit` | Tampilan utama dan dialog dalam satu dokumen |
| Hierarki | `work`, `path`, `leaves`, `editTask`, `detail` | Pembuatan, perubahan properti, hubungan parent, dan nilai turunan |
| Tampilan kerja | `v4Filtered`, `table`, `wireTimeline`, `board`, `move` | Seleksi tugas, kelompok, jadwal, dan perpindahan status |
| Perencanaan | `activeDashPeriod`, `capacityReport`, `remaining`, `myWorkPeriodView` | Periode, agregasi, dan cakupan orang |
| Waktu | `daily`, `logs`, `actual` | Pencatatan dan penggantian entri harian |
| Dokumen | `markdown`, `filePreview` | Pembaca teks, blok kode, dan diagram contoh |
| Workspace dan profil | `openSettingsV5`, `openAccountSettings` | Konfigurasi lokal, anggota, autentikasi simulasi |
| Kode | `renderCodeView`, `getBranchMeta`, `getTaskBranchesWithRollup`, `getTaskCommitsWithRollup` | Lifecycle, daftar tautan, penyertaan anak langsung |
| Rilis | `releaseModule`, `match`, `describe`, `mount`, `taskView`, `editor` | Evaluasi aturan, tampilan PR, pengelompokan dan draf mapping |

## Model data yang terlihat

Tabel ini memetakan kunci dan konsep yang dipakai di dalam frame. Skema database produksi masih terbuka.

| Objek | Kunci dan nilai penting | Hubungan dan batas |
| --- | --- | --- |
| Workspace | id, name, desc, members, color | Pemilih menentukan konteks header. Koleksi work tetap dibagi dalam dokumen. |
| Work item | id, title, type, parent, who, state, start, end, est, label, priority | ID numerik ditampilkan sebagai RB-n. Parent menunjuk item satu tingkat di atas. Tanggal berupa YYYY-MM-DD inklusif. |
| Isi item | desc, files, links, fields, values, events | File berisi teks atau objek berkas. Relasi berisi jenis dan ID tujuan. Nilai lokal dapat mengganti nilai leluhur. |
| Time log | day, who, md, note di dalam item | Kombinasi item, orang, hari menentukan entri yang diedit. |
| Person dan member | people, wsMembers, wsInvites, userAccount | Orang penugas dan akun pengelola merupakan kumpulan terpisah. Beberapa referensi orang menggunakan indeks array. |
| Workflow | flow, rules, labels | Status dan label memakai indeks. Aturan menyimpan daftar tujuan yang dilarang untuk setiap asal. |
| Branch | repo, branch, url di dalam item | Metadata disimpan dengan kunci gabungan repo dan nama branch. Satu branch bisa terkait lebih dari satu tugas. |
| Commit | sha, message, repo, branch, author, source, taskId, matchedKey | Satu taskId utama opsional. Daftar per branch dicari lewat repo dan nama branch. |
| Pull request | base, id, state, time, result | Fixture per pasangan repo dan branch. Hasil deployment disimpan terpisah dari status PR. |
| Environment | nama, mode, daftar pola | Satu target mendapat paling banyak satu environment. Pengujian membaca draf dan Save menerapkan daftar baru. |

## Aliran perubahan

```mermaid
flowchart TD
    Item[Story atau Subtask] --> Est[Estimasi dan jadwal]
    Item --> Log[Log per tanggal dan kontributor]
    Log --> Actual[Aktual]
    Actual --> Rem[Sisa estimasi]
    Est --> Rem
    Rem --> Plan[Alokasi per hari kerja]
    Log --> Burn[Burned per periode]
    Hist[Arsip simulasi] --> Burn
    Burn --> Free[Free to plan]
    Plan --> Free
    Cap[Kapasitas kalender] --> Free
    Item --> Link[Tautan repo dan branch]
    Link --> PR[PR dengan base branch]
    Map[Aturan tersimpan] --> Match[Environment terpilih]
    PR --> Match
    Match --> Group[Kelompok deployment]
    Evidence[Hasil deployment contoh] --> Group
    Link --> Commits[Daftar commit branch]
```

### Perbedaan yang perlu dipertahankan

- **Asal waktu.** Catatan mengikuti kontributor aktual. Rencana mengikuti assignee. Ketika assignee berubah, log lama tetap milik kontributor semula.
- **Cakupan.** `leaves()` menyertakan semua Story dan Subtask, termasuk Story yang memiliki anak. Menyalin total anak ke estimasi Story mengubah hasil dashboard.
- **Transaksi UI.** Editor memakai draf item. Detail inline dapat langsung mengubah objek. Mapping menyalin aturan ke draf dan memvalidasinya saat Save. Beberapa aksi keanggotaan langsung mengubah daftar.
- **Sumber status.** Hasil deployment ditentukan oleh hasil pada PR contoh. Perubahan status branch, saran Mark Done, dan pilihan environment tidak menulis hasil deployment.
- **Navigasi.** Perubahan dilihat kembali lewat tab dalam dokumen yang sama. Perpindahan ke URL frame lain membuat sesi mandiri.

## Rekomendasi untuk implementasi berikutnya

Bagian ini adalah usulan teknis. Prototipe belum menentukan framework, API, penyimpanan, atau infrastruktur.

| Risiko | Keputusan yang disarankan | Cara menguji |
| --- | --- | --- |
| Perubahan array menggeser referensi | Pakai ID stabil untuk orang, label, status, field, dan workspace. Simpan arti selesai sebagai properti. | Ubah urutan status dan cabut anggota. Riwayat serta hitungan lama tetap terhubung ke objek yang benar. |
| Perubahan lintas workspace | Batasi penyimpanan, permintaan data, dan tindakan berdasarkan workspace serta izin yang disepakati. | Dua workspace memakai nama repo dan issue key serupa tanpa saling memengaruhi. |
| Duplikasi waktu | Tetapkan kunci unik untuk item, kontributor, tanggal kerja. Tentukan kebijakan edit bersamaan dan revisi. | Dua penyimpanan serentak tidak menambah Burned dua kali. |
| Kesalahan kalender | Tetapkan kalender libur, cuti disetujui, zona tanggal kerja, pembulatan, dan kebijakan koreksi. | Bandingkan laporan lintas bulan dengan penjumlahan laporan harian pada data yang sama. |
| Riwayat kode berubah | Simpan ID repo, identitas commit lengkap, identitas PR per repo, serta bukti hasil deployment per revisi dan environment. | Ulangi peristiwa yang sama, ubah nama branch, lalu periksa riwayat lama. |
| PR digabung tetapi rilis gagal | Pisahkan event merge dan hasil rilis. Tetapkan aturan untuk rollback, retry, dan urutan peristiwa. | PR yang sudah Merged tetap berada di kelompok belum berhasil sampai ada bukti yang sesuai. |
| Dokumen tidak tersedia setelah refresh | Tentukan penyimpanan berkas, kontrol akses, validasi isi, dan batas pembacaan Markdown. | Buka ulang dokumen sebagai anggota berizin dan periksa penolakan setelah hak dicabut. |

Sebelum memigrasikan, cocokkan kembali inventaris [IA](IA.md), angka [kapasitas](CAPACITY.md), matriks [PR](GITHUB.md), serta [kontrak desain](../DESIGN.md). Gunakan skenario di [QA](QA.md) sebagai dasar pengujian yang dapat diulang.
