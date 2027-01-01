# Spec Delta: Work Management

## Purpose

Mengatur hierarki empat tingkat (`Project -> Epic -> Story -> Subtask`), pembuatan dan penyuntingan `Work item` dengan `Issue key` stabil `RB-n`, kontrol konkurensi optimistik dan `Revisi estimasi`, `Kolom tambahan` tiga keadaan dengan pratinjau dan penjaga konversi tipe (`P01-E`), relasi, komentar, serta dokumen lampiran Markdown aman (`R01`-`R03`).

## ADDED Requirements

### Requirement: Four-Level Hierarchy and Custom Level Names
Sistem SHALL menegakkan hierarki tetap `Project -> Epic -> Story -> Subtask` dengan `Issue key` `RB-n` berurutan unik per `Workspace` via counter atomik, mewajibkan `Project` tanpa parent dan tingkat lain merujuk parent tepat satu tingkat di atas (tanpa siklus atau self-parent), menerapkan nama `Tingkat hierarki` kustom ke UI dan filter, serta menolak penghapusan induk beranak.

#### Scenario: Pembuatan subtask dan penggantian nama tingkat
- **WHEN** pada fixture `Product team` (`RB-104` memiliki anak `RB-105`), `Member` membuat `Subtask` baru di bawah `RB-104` lewat `"Add work"` lalu menyimpan dengan `"Create"` (`data-track="pekerjaan-buat"`), lalu `Admin` mengganti nama tampilan tingkat `Story` menjadi `"Feature"` di `/w/{workspace}/settings/hierarchy`
- **THEN** `Subtask` tersimpan dengan `Issue key` `RB-n` baru di `Workspace` aktif, seluruh label dan filter menampilkan `"Feature"`, dan `RB-105` tetap menjadi anak `RB-104`

#### Scenario: Penolakan hierarki ilegal, batas 1.000 item M1, dan hapus induk beranak
- **WHEN** pengguna mencoba membuat `Story` tanpa parent `Epic`, memilih parent lintas `Workspace`, membuat item ke-1.001 dalam satu `Workspace` pada M1, atau menghapus `Story` yang masih memiliki `Subtask`
- **THEN** server menolak permintaan dengan HTTP 400 (parent tidak valid), HTTP 422 `WORKSPACE_ITEM_LIMIT_REACHED` (batas 1.000 item M1), atau HTTP 409 (masih memiliki anak) beserta kode galat terstruktur

### Requirement: Work Item Editing, Optimistic Concurrency, and Estimate Revisions
`Tim penyunting` (`Owner`, `Admin`, `Member`) SHALL menyunting atribut `Work item` (termasuk `priority`), jadwal berpasangan opsional (`startDate <= endDate`), dan estimasi langsung non-negatif langkah 0,25 md maks 10.000 md (`480000000`) pada `Story`/`Subtask` (`PATCH` menolak `statusId`/`levelKey`/`issueNum`/`issueKey` HTTP 400). Sistem MUST mendeteksi konflik via `version`, mencatat `Revisi estimasi` atomik, dan memenuhi P95 simpan `<= 1` detik (1.000 ms) pada 100+ `Tugas`.

#### Scenario: Revisi estimasi tercatat dan Viewer ditolak
- **WHEN** `Member` mengubah estimasi `RB-104` dari 5 md menjadi 5,25 md (input angka menerima desimal titik `"5.25"`; UI menampilkan `"5.25 md"`), lalu `Viewer` mencoba melakukan perubahan yang sama melalui API langsung
- **THEN** `"Activity"` mencatat nilai lama `"5 md"`, nilai baru `"5.25 md"`, pelaku, dan waktu perubahan untuk `Member` (dengan `"Actual"` `"0 md"` dan `"Remaining"` `"5.25 md"` pada M1) pada P95 simpan <= 1.000 ms di `1440x900` dan `390x844`, sedangkan `Viewer` ditolak HTTP 403

#### Scenario: Konflik suntingan bersamaan mempertahankan draf kedua
- **WHEN** dua sesi membuka `RB-104` versi 3, sesi pertama berhasil menyimpan menjadi versi 4, lalu sesi kedua mengirim perubahan dengan versi dasar 3
- **THEN** server menolak sesi kedua dengan HTTP 409 sambil mengembalikan `latestItem` versi 4 tanpa menulis baris `estimate_revisions` hantu, dan UI mempertahankan draf sesi kedua untuk ditinjau ulang

#### Scenario: Validasi rentang tanggal dan form kosong
- **WHEN** pengguna mencoba menyimpan `"Add work"` dengan judul kosong, hanya mengisi salah satu dari tanggal mulai/akhir, atau mengisi tanggal akhir lebih awal dari tanggal mulai
- **THEN** form menolak penyimpanan, menyorot kolom input yang bermasalah dengan pesan terhubung `aria-describedby`, dan mempertahankan seluruh draf

### Requirement: Three-State Custom Columns and Type Conversion Guard
Sistem SHALL mendukung `Kolom tambahan` bertipe teks, angka (`abs <= 999999999999999`; `text -> number` maks 15 digit numerik total tanpa notasi ilmiah; `number -> text` memakai `%.15g`), atau tanggal dengan 3 keadaan: `unset` (`"Inherited"`), `explicit_empty` (`"Cleared"`), dan `local_value` (`"Local"`, termasuk `0`). Ubah tipe MUST berpratinjau ber-`version` dan atomik.

#### Scenario: Kosong eksplisit menghentikan pewarisan dan angka nol sah
- **WHEN** pengguna mengosongkan kolom turunan pada `RB-104` lalu mengubah nilainya pada `Epic` induk, serta mengisi angka lokal `0` pada kolom numerik
- **THEN** `RB-104` tetap kosong hingga aksi `"Use parent value"` dipilih untuk menghapus baris pengecualian dan memulihkan pewarisan, sementara nilai lokal `0` tampil sebagai nilai sah dengan badge `"Local"` (dibedakan dari `"Inherited"` dan `"Cleared"`)

#### Scenario: Penolakan batas kuota 50 Kolom tambahan
- **WHEN** pada `Workspace` yang sudah memiliki 50 `Kolom tambahan`, `Admin` mencoba menambahkan `Kolom tambahan` ke-51
- **THEN** server menolak permintaan dengan HTTP 422 `CUSTOM_FIELD_LIMIT_REACHED` tanpa membuat definisi kolom baru

#### Scenario: Pratinjau dan penolakan konversi tipe yang merusak data
- **WHEN** `Admin` meminta pratinjau dan mencoba mengubah kolom teks yang memuat nilai `"January"` (atau string tak valid/berisiko hilang presisi seperti 16 digit `"9007199254740993"`, nol di depan `"007"`, `"-0.0"`, atau notasi ilmiah `"1e-7"`; desimal nol akhir seperti `"1.50"` dikonversi ke 1,5) maupun tanggal tak valid seperti `"2026-13-01"`
- **THEN** endpoint pratinjau mengembalikan `version` dan daftar konflik terkait memakai aturan identik dengan SQLite, guard SQLite atomik (memperlakukan nilai `NULL` atau tak valid sebagai konflik) menolak penyimpanan dengan HTTP 409 memakai `expectedVersion` dan `last_mutation_id`, dan tipe serta nilai asli tetap utuh

#### Scenario: Penolakan expectedFieldType usang saat mutasi Work item
- **WHEN** pengguna mengirim `POST` atau `PATCH` `Work item` dengan `expectedFieldType` usang karena `Admin` baru mengubah tipe `Kolom tambahan` tersebut secara konkuren
- **THEN** server menolak penyimpanan dengan HTTP 409 `CUSTOM_FIELD_TYPE_CHANGED` agar klien me-refetch `GET /api/w/:ws/settings` sebelum mencoba kembali

#### Scenario: Peringatan konversi number ke text dan penolakan balik tanpa suntingan
- **WHEN** `Admin` membuka pratinjau konversi `number -> text` dan kemudian mencoba mengonversi balik hasilnya ke `number` tanpa menyunting nilai
- **THEN** teks peringatan statis di UI memberi tahu bahwa nilai dibulatkan ke 15 digit signifikan dan konversi balik ke `number` ditolak HTTP 409 tanpa suntingan untuk 0 < |x| < 0,0001 (`1e-4`; notasi ilmiah seperti `"1e-05"`, `"1e-14"`) maupun nilai 0,0001 <= |x| < 1 yang string desimalnya melebihi 15 digit numerik total (seperti `"0.123456789012345"`, `"0.000123456789012"`)

### Requirement: Work Relations, Comments, and Markdown Attachments
Sistem SHALL mendukung relasi `"Depends on"`, `"Blocked by"`, `"Blocks"`, dan `"Related to"` (tanpa tautan diri sendiri, lintas `Workspace`, atau duplikat bolak-balik), komentar di `"Activity"`, pratinjau Markdown aman (tanpa diagram; fallback `<pre>` bila melampaui batas aman), dan lampiran mentah `.md`/`.markdown` ASCII maks 200.000 byte UTF-8 pada `/w/{workspace}/work/{key}/file/{file}` dengan `"Expand"`/`"Restore"`.

#### Scenario: Validasi lampiran Markdown dan pembaca dokumen aman
- **WHEN** `Member` mengunggah berkas Markdown mentah (`Content-Type: text/markdown`, opsional `charset=utf-8`, header `X-Attachment-Filename` ASCII tanpa spasi) 200.001 byte UTF-8, berkas non-Markdown, nama berkas tak valid, atau UTF-8 tak valid, lalu mengunggah `retry-notes.md` yang valid (dan mencoba mengunggah ulang `retry-notes.md`), kemudian membuka `checkout-flow.md` yang sudah terlampir di `RB-104`, menekan `"Expand"`, lalu `"Restore"` (atau `Escape`), dan `"Back to RB-104"`
- **THEN** berkas 200.001 byte ditolak HTTP 413, media type salah ditolak HTTP 415, nama berkas tak valid atau UTF-8/NUL tak valid ditolak HTTP 400, nama duplikat (case-insensitive) ditolak HTTP 409, respons `GET` lampiran membawa `X-Content-Type-Options: nosniff`, `checkout-flow.md` dirender aman via lexer Markdown (tautan eksternal memakai `rel="noopener noreferrer"`, tanpa eksekusi skrip HTML/JS atau auto-fetch gambar eksternal; konten melampaui batas aman fallback ke teks `<pre>`), `"Expand"`/`"Restore"` memperbesar dan memulihkan panel pembaca pada `1440x900` maupun `390x844`, dan `"Back to RB-104"` mengembalikan pengguna ke `RB-104`

#### Scenario: Penolakan batas kuota lampiran, relasi, dan komentar
- **WHEN** `Member` mencoba mengunggah lampiran ke-21 pada satu `Work item` (atau ke-201 dalam satu `Workspace`), menambahkan relasi ke-101 pada satu `Work item`, atau mengirim komentar ke-201 pada satu `Work item`
- **THEN** server menolak masing-masing permintaan dengan HTTP 422 `ATTACHMENT_LIMIT_REACHED`, `RELATION_LIMIT_REACHED`, atau `COMMENT_LIMIT_REACHED` tanpa menyimpan baris baru

#### Scenario: Relasi Blocked by dan penolakan lampiran dilepas
- **WHEN** pada fixture `Product team` (`RB-107` belum memiliki relasi ke `RB-105`), `Member` menambahkan relasi `"Blocked by"` dari `RB-107` ke `RB-105`, mencoba menautkan `RB-105` ke dirinya sendiri, lalu membuka tautan berkas yang sudah dilepas
- **THEN** status workflow `RB-107` tidak berubah otomatis menjadi `"Blocked"`, tautan ke diri sendiri ditolak HTTP 400, dan tautan berkas yang sudah dilepas mengembalikan HTTP 404 dengan tautan kembali ke `Work item`

#### Scenario: Penolakan akses dokumen bagi mantan anggota dan pengguna luar
- **WHEN** mantan anggota yang dicabut atau pengguna luar tanpa baris `memberships` meminta API lampiran `GET /api/w/{workspace}/work/RB-104/attachments/checkout-flow.md`
- **THEN** server menolak mantan anggota dengan HTTP 403 dan pengguna luar dengan HTTP 404 tanpa mengirimkan isi dokumen
