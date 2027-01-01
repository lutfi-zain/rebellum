# Spec Delta: Execution Views

## Purpose

Menyediakan tampilan operasional `List`, `Board`, dan `Gantt` (`/w/{workspace}/timeline`) beserta konfigurasi workflow, label, dan matriks `Transisi` di `/w/{workspace}/settings/{tab}`, dengan paritas desktop `1440x900` dan ponsel `390x844`, alternatif non-drag keyboard, serta target kinerja P95 `List <= 2` detik pada 100+ `Tugas` (`R04`, `R07` non-kalender/non-integrasi).

## ADDED Requirements

### Requirement: List View Search, Filters, Grouping, and P95 Target
Rute `/w/{workspace}/list` SHALL mendukung pencarian server-side case-insensitive atas `Issue key` `RB-n`, judul, dan judul `Work item` leluhur, filter gabungan (Project, Assignee, Status, Label, tanggal beririsan), paginasi `"Load more"` (`nextCursor`), grup (`"Task"` = 4 grup `levelKey`/`Tingkat hierarki`, `"Story"`, `"Project"`, `"Assignee"`), `Kolom tambahan`, popover `"View"` di `390x844`, serta P95 `<= 2` detik (2.000 ms) pada 100+ `Tugas`.

#### Scenario: Pemisahan empty state Workspace baru dan filter kosong
- **WHEN** `Member` membuka `List` pada `Workspace` kosong, lalu pada `Workspace` berisi `Work item` ia mencari teks tanpa hasil dan menekan `"Clear all"`
- **THEN** `Workspace` kosong menampilkan CTA `"Add work"`, sedangkan pencarian kosong menampilkan `"Clear all"` yang menghapus filter dan mengembalikan fokus ke `SearchField`

#### Scenario: Pencarian, paginasi Load more, dan hitungan baris pada 100+ Tugas
- **WHEN** pengguna pada desktop `1440x900` dan ponsel `390x844` membuka `List` pada `Workspace` berisi sedikitnya 100 `Tugas` (`perf-team`), menerapkan filter server-side (`data-track="filter-terapkan"`), meminta halaman dengan `limit < totalCount` lalu menekan `"Load more"`, dan mencari `RB-104`
- **THEN** P95 waktu hingga daftar tampil dan `Work item` dapat dibuka <= 2.000 ms, halaman tidak memiliki gulir horizontal, pengelompokan diterapkan atas baris yang sudah dimuat (dengan pemberitahuan saat `nextCursor !== null` bahwa hasil belum lengkap), `"Load more"` memuat sisa baris tanpa duplikasi, `RB-104` membuka `Work item` yang benar, dan `totalCount` mencakup seluruh hasil yang lolos filter

#### Scenario: Viewer tidak melihat tombol Add work
- **WHEN** pengguna berperan `Viewer` membuka `/w/{workspace}/list`
- **THEN** seluruh `Work item` terlihat dalam mode baca, tetapi aksi `"Add work"` disembunyikan dan permintaan pembuatan `Work item` melalui API ditolak HTTP 403

### Requirement: Workflow Settings and Board Transition Enforcement
`Owner` dan `Admin` SHALL dapat mengelola status (`is_done` tahan ganti nama), label, dan `Transisi` di `/w/{workspace}/settings/{tab}` sambil menolak nama ganda atau hapus nilai terpakai secara atomik. `/w/{workspace}/board` (hanya `Tugas` dengan pemberitahuan bila > 200 cocok) dan detail `Work item` MUST menegakkan `Transisi` secara atomik lewat drag maupun pemilih status keyboard melalui satu endpoint `Transisi`.

#### Scenario: Penolakan perpindahan terlarang lewat drag dan keyboard
- **WHEN** `Admin` mematikan `Transisi` `"To do"` ke `"Done"` lalu `Member` mencoba memindahkan `RB-107` dari `"To do"` ke `"Done"` di `Board` (via drag atau pemilih status keyboard) maupun di detail `Work item` (`/w/{workspace}/work/RB-107`)
- **THEN** guard SQL atomik menolak dengan HTTP 422, kartu dan status tetap berada di `"To do"`, dan aksi valid memicu `data-track="status-ubah"` serta menaikkan `version` setelah `Transisi` diizinkan kembali

#### Scenario: Penggantian nama status selesai mempertahankan makna
- **WHEN** pada fixture default dengan status selesai `"Done"` (`sort_order = 4`, `is_done = 1`, JSON `isDone: true`), `Admin` mengganti nama `"Done"` menjadi `"Shipped"` (termasuk penukaran dua nama dalam satu `PUT`) lalu mencoba menghapus label yang masih terpasang pada `RB-104`
- **THEN** item berstatus `"Shipped"` tetap dihitung bersisa `"0 md"`, penukaran nama berhasil tanpa galat unik, dan penghapusan label aktif membatalkan seluruh batch dengan HTTP 409

#### Scenario: Penolakan batas ukuran payload workflow, label, dan Transisi
- **WHEN** `Admin` mengirim `PUT /api/w/{workspace}/settings/workflow` atau `labels` berisi 0 atau 51 item, atau mengirim `PUT /api/w/{workspace}/settings/transitions` berisi 0 atau 2.451 pasangan
- **THEN** validator server menolak permintaan dengan HTTP 400 `VALIDATION_ERROR` tanpa mengubah konfigurasi tersimpan

#### Scenario: Member dan Viewer ditolak mengubah workflow
- **WHEN** `Member` atau `Viewer` membuka langsung `/w/{workspace}/settings/workflow`, `/w/{workspace}/settings/labels`, atau `/w/{workspace}/settings/transitions` dan mengirim pembaruan status, label, atau `Transisi` via API langsung
- **THEN** antarmuka menolak akses pengaturan tim dan API mengembalikan HTTP 403

### Requirement: Five-Scale Gantt Timeline and Non-Drag Scheduling
Rute `/w/{workspace}/timeline` SHALL menyediakan lima skala (`Day`, `Week`, `Month`, `Quarter`, `Year`), pengelompokan (`"None"`, `"Project"`, `"Assignee"`), pilihan kolom (`"Status"`, `"Assignee"`, `"Estimate"`, `"Actual"` bernilai `"0 md"` pada M1, `"Remaining"`), pemberitahuan bila > 200 baris disertai tautan ke `List`, gulir horizontal internal tanpa gulir halaman root di `1440x900` atau `390x844`, serta `ScheduleBar` (drag) dan `DateRangeTrigger` non-drag.

#### Scenario: Ganti skala dan ubah jadwal lewat keyboard maupun drag
- **WHEN** `Member` pada `1440x900` atau `390x844` beralih antar skala `Day` hingga `Year`, mengubah jadwal `RB-104` memakai `DateRangeTrigger` melalui keyboard, lalu menggeser `ScheduleBar` (snap 1 hari pada `Day`/`Week`/`Month` dan 7 hari pada `Quarter`/`Year`, simpan pesimistik saat pointer dilepas)
- **THEN** label skala berubah sesuai pilihan, jadwal baru tersimpan di server memakai offset hari integer UTC (`setUTCFullYear` agar paritas penuh dengan SQLite termasuk tahun `0000..0099`; bila `409`/`403`, posisi `ScheduleBar` dikembalikan dan `AlertBar` tampil), gulir horizontal hanya terjadi di dalam kontainer timeline, dan tidak ada overflow pada halaman root
