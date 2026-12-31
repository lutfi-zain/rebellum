# Design system Rebellum (v2.0)

[Beranda](README.md) · [Referensi lengkap token dan komponen](docs/DESIGN-REFERENCE.md) · [Peta layar](docs/IA.md) · [PRD](docs/PRD.md)

[Research log](.factory/research/02.md) | Pilar 02 | **[LOCKED]** v2.0 (SOT: Page 06) | 31 Desember 2026

## 1. Tujuan visual dan sumber kebenaran

Rebellum menempatkan angka kapasitas, pekerjaan, dan bukti rilis pada satu ruang kerja operasional (`Operate`). Pembaca harus bisa mengenali cakupan aktif sebelum menafsirkan angka. Judul dan pemilih periode mendahului ringkasan. Daftar tugas, rincian commit, serta aksi sekunder menyusul sesuai konteks.

Sumber kebenaran visual (SOT) adalah halaman [06 · Rebellum / Workspace](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU) (1 sampul panduan + 14 pasang frame desktop/ponsel = 28 layar aplikasi) pada canvas [mH5DS84HL6](https://doop.lutfizain.my.id/c/mH5DS84HL6). Papan sistem desain [00 · System index](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=FPMzOvVFsK), `01` hingga `04`, **6 frame paritas Light/Dark Workspace** di `05 · Screens`, dan style guide Doop `rebellum-workspace` telah selaras dengan halaman 06 dan terverifikasi pada 31 Desember 2026. Guideline `rebellum-commerce`, 8 frame atas `05 · Screens`, dan 8 master commerce lama dipertahankan sebagai arsip referensi saja.

## 2. Warna OKLCH dan kontras (36 pemeriksaan WCAG 2.2 AA)

[Palette, type & corners](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=phzsG8fAZm) · [Color roles & contrast](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_-D4a1n0UA)

Canvas menyimpan **139 token** (termasuk **25 override tema gelap**). Audit pada seluruh 5 bundle halaman 06 SOT mengonfirmasi **0 token hilang** dan **0 warna hex mentah**. Tema awal adalah Light (`data-doop-theme="light"`); tema gelap memakai `data-doop-theme="dark"`. Seluruh nilai di bawah berada di dalam gamut sRGB.

### Peran warna semantik (sRGB + OKLCH)

| Token | Light | OKLCH Light | Dark | OKLCH Dark | Peran Workspace |
| --- | --- | --- | --- | --- | --- |
| `--color-ground` | `#EEF0F4` | `oklch(0.9548 0.0058 264.5)` | `#15191F` | `oklch(0.2120 0.0134 258.4)` | Latar halaman |
| `--color-surface` | `#FFFFFF` | `oklch(1.0000 0.0000 0.0)` | `#212730` | `oklch(0.2708 0.0189 258.4)` | Panel dan kartu utama |
| `--color-ink` | `#19202C` | `oklch(0.2424 0.0253 261.1)` | `#F6F7F9` | `oklch(0.9759 0.0029 264.5)` | Teks utama |
| `--color-muted` | `#515D70` | `oklch(0.4754 0.0343 259.5)` | `#B8C3D4` | `oklch(0.8140 0.0268 259.0)` | Metadata dan label |
| `--color-line` | `#D7DBE2` | `oklch(0.8904 0.0105 261.8)` | `#404956` | `oklch(0.4024 0.0249 257.5)` | Pembatas kelompok |
| `--color-control` | `#798292` | `oklch(0.6047 0.0266 262.0)` | `#929EB1` | `oklch(0.6960 0.0311 259.6)` | Batas input dan kontrol |
| `--color-soft` | `#E4E8EF` | `oklch(0.9300 0.0104 261.8)` | `#303845` | `oklch(0.3387 0.0254 260.1)` | Latar hover, tab, dan chip netral |
| `--color-primary` | `#19202C` | `oklch(0.2424 0.0253 261.1)` | `#F6F7F9` | `oklch(0.9759 0.0029 264.5)` | CTA utama dan tab aktif |
| `--color-inverse` | `#FFFFFF` | `oklch(1.0000 0.0000 0.0)` | `#19202C` | `oklch(0.2424 0.0253 261.1)` | Teks di atas `--color-primary` |
| `--color-hover` | `#344158` | `oklch(0.3740 0.0433 261.6)` | `#DCE3ED` | `oklch(0.9134 0.0156 257.2)` | Hover tombol utama |
| `--color-pressed` | `#0D1119` | `oklch(0.1774 0.0178 264.0)` | `#C2CDDA` | `oklch(0.8438 0.0218 252.5)` | Pressed tombol utama |
| `--color-lemon` | `#F4F3A7` | `oklch(0.9476 0.0959 107.5)` | `#474725` | `oklch(0.3890 0.0518 108.6)` | Kartu Burned, Epic, Unverified |
| `--color-fog` | `#DCE6F0` | `oklch(0.9203 0.0174 248.0)` | `#283C51` | `oklch(0.3490 0.0450 250.4)` | Kartu Planned, Story, RB chip |
| `--color-sage` | `#D2E4CF` | `oklch(0.8997 0.0341 141.2)` | `#2B4437` | `oklch(0.3618 0.0384 161.0)` | Kartu Free to plan dan Subtask |
| `--color-accent` | `#F25425` | `oklch(0.6552 0.2021 36.2)` | `#FF835C` | `oklch(0.7426 0.1605 38.1)` | Aksen merek (hemat) |
| `--color-danger` | `#AD3512` | `oklch(0.5040 0.1620 35.7)` | `#FFAC91` | `oklch(0.8186 0.1052 38.8)` | Teks/border Overtime dan rollback |
| `--color-alert` | `#FFE6DC` | `oklch(0.9425 0.0307 43.1)` | `#4B2B24` | `oklch(0.3277 0.0496 33.1)` | Latar peringatan Overtime dan galat |
| `--color-success` | `#265D3B` | `oklch(0.4313 0.0814 154.0)` | `#A4E7BA` | `oklch(0.8711 0.0919 154.7)` | Teks Deployed / Within quota |
| `--color-positive` | `#D7EBD9` | `oklch(0.9203 0.0321 148.2)` | `#253F31` | `oklch(0.3418 0.0406 159.7)` | Latar Deployed / Ever deployed |
| `--color-info` | `#345889` | `oklch(0.4572 0.0907 256.5)` | `#B4D4FF` | `oklch(0.8612 0.0692 255.9)` | Teks Deploying dan Proyeksi |
| `--color-pending` | `#DFEAFB` | `oklch(0.9339 0.0259 259.0)` | `#2B405C` | `oklch(0.3672 0.0555 255.9)` | Latar Deploying dan Proyeksi |
| `--color-focus` | `#214EBB` | `oklch(0.4635 0.1791 263.8)` | `#99C3FF` | `oklch(0.8093 0.0966 257.3)` | Garis fokus keyboard |
| `--color-plot` | `#5579AD` | `oklch(0.5714 0.0907 257.5)` | `#A5C9FF` | `oklch(0.8290 0.0857 258.3)` | Batang grafik dan beban aktual |

### Matriks kontras WCAG 2.2 AA (18 pasangan x Light/Dark = 36 lulus)

| Pasangan token | Rasio Light | Rasio Dark | Syarat AA | Status |
| --- | ---: | ---: | --- | --- |
| `--color-ink` / `--color-surface` | 16.35:1 | 14.02:1 | >= 4.5:1 | PASS |
| `--color-muted` / `--color-surface` | 6.67:1 | 8.44:1 | >= 4.5:1 | PASS |
| `--color-ink` / `--color-ground` | 14.33:1 | 16.45:1 | >= 4.5:1 | PASS |
| `--color-muted` / `--color-ground` | 5.84:1 | 9.91:1 | >= 4.5:1 | PASS |
| `--color-ink` / `--color-soft` | 13.31:1 | 11.02:1 | >= 4.5:1 | PASS |
| `--color-muted` / `--color-soft` | 5.43:1 | 6.64:1 | >= 4.5:1 | PASS |
| `--color-inverse` / `--color-primary` | 16.35:1 | 15.25:1 | >= 4.5:1 | PASS |
| `--color-ink` / `--color-lemon` | 14.19:1 | 8.92:1 | >= 4.5:1 | PASS |
| `--color-muted` / `--color-lemon` | 5.79:1 | 5.37:1 | >= 4.5:1 | PASS |
| `--color-ink` / `--color-fog` | 12.94:1 | 10.56:1 | >= 4.5:1 | PASS |
| `--color-ink` / `--color-sage` | 12.25:1 | 9.87:1 | >= 4.5:1 | PASS |
| `--color-success` / `--color-positive` | 6.19:1 | 8.02:1 | >= 4.5:1 | PASS |
| `--color-danger` / `--color-alert` | 5.34:1 | 6.92:1 | >= 4.5:1 | PASS |
| `--color-info` / `--color-pending` | 5.96:1 | 6.93:1 | >= 4.5:1 | PASS |
| `--color-control` / `--color-surface` | 3.87:1 | 5.54:1 | >= 3.0:1 | PASS |
| `--color-focus` / `--color-surface` | 7.31:1 | 8.30:1 | >= 3.0:1 | PASS |
| `--color-plot` / `--color-surface` | 4.44:1 | 8.87:1 | >= 3.0:1 | PASS |
| `--color-accent` / `--color-surface` | 3.46:1 | 6.19:1 | >= 3.0:1 | PASS |

### Aturan migrasi tema gelap (wajib saat build Pilar 05)

Prototipe halaman 06 dibekukan sebagai SOT Light mode. Saat mengimplementasikan frontend produksi dengan dukungan Light + Dark:
- Ganti **63 selektor** yang memakai primitif `--color-slate-50` (`.tr:hover`, `.group`, `.day.off`, `.ddBtn:hover`, `.dpBtn:hover`, `.ctxChip`, `.codeTableRow:hover`, `.mobViewBtn:hover`, dll.) menjadi token semantik `--color-soft`.
- Ganti `--color-mist-50` pada `.day.now` dan `.srcBadge.auto` menjadi `--color-pending`.
- Ganti border `--color-citrus-400` pada badge/bar overtime menjadi `color-mix` berbasis `--color-control` agar kontras Dark mode terjaga.
- Normalisasikan `z-index: 9999` pada `.rbPop` dan `.rbCal` menjadi `200` (menu halaman) atau `350` (popover di dalam dialog).
- Gunakan `@media (forced-colors: active)` dengan warna sistem (`ButtonFace`, `ButtonText`, `CanvasText`, `border: 1px solid`) untuk tombol, badge status, dan bar jadwal.

Bukti paritas tema gelap tersedia di halaman `05 · Screens` ([Cap 1440 L](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=zLWugYZ5ZN), [Cap 1440 D](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=jh28qI7POV), [Cap 390 L](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Ucwyh0z15j), [Cap 390 D](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_rtyyvLYDb), [Code 1440 L](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=ohg0vdyGyu), [Code 1440 D](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=5DYFy88EhB)).

## 3. Tipografi dan angka

- Keluarga: `--font-sans` (`Instrument Sans`), `--font-body` (`IBM Plex Sans`), `--font-mono` (`IBM Plex Mono`), `font-synthesis: none`.
- Skala inti 5 tingkat untuk layar kerja (pengecualian SOT: `--text-17` judul sheet rapat, `--text-40` metrik, `--text-64` sampul):
  - `xs` (`--text-12`, 12 px, `IBM Plex Mono` 500, tracking `--tracking-004`): ID `RB-104`, SHA, branch, badge.
  - `sm` (`--text-14`, 14 px, `IBM Plex Sans` 400-500, leading 1.4-1.5): kontrol, tabel, aksi.
  - `base` (`--text-16`, 16 px, `IBM Plex Sans` 400, leading 1.5, measure 60-75 char): isi utama dan input ponsel (anti-zoom iOS).
  - `lg` (`--text-28`, 28 px, `Instrument Sans` 500, tracking `--tracking-n0025`, leading 1.1, `text-wrap: balance`): judul panel.
  - `xl` (`--text-48` halaman / `--text-40` metrik, `Instrument Sans` 500, tracking `--tracking-n004`, leading 1.1): judul workspace dan KPI.
- Terapkan `font-variant-numeric: tabular-nums` pada seluruh angka `md`, jam, rasio, dan tanggal.
- Pertahankan `font-weight` konstan saat hover atau tab aktif agar lebar elemen tidak bergeser.

## 4. Grid, jarak, dan elevasi

[Layout & motion](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=YDYPqtDdNg)

- Grid jarak 4 px (`--spacing-4` sampai `--spacing-96`); 2 px hanya untuk penyesuaian optis.
- Desktop 1440 px: margin 48 px, 12 kolom (`repeat(12, minmax(0, 1fr))`), gutter 16 px, tinggi top navbar seragam **40 px** (`[Lockup + Workspace switcher] · [Dashboard | List | Gantt | Board | Code] · [Settings + Avatar]`).
- Breakpoint fondasi: 960 px (8 kolom) dan 640 px (4 kolom). Ambang responsif halaman 06 SOT: **720 px** (kartu bertumpuk, satu tombol `View` popover di toolbar ponsel, tab `Details`/`Activity`, tinggi top navbar **32-36 px** satu baris, margin ponsel 16 px pada 390 px, `min-width: 0` pada seluruh flex/grid child).
- Radius sudut (tanda `*` dipromosikan dari SOT): `4 px` key chip, `8 px` filter/checkbox, `10 px *` popover item, `12 px` field/bar, `14 px *` code row, `16 px` board card/toast, `24 px` panel, `32 px` feature/metric, `999 px` kapsul. Untuk sudut bersarang: `inner = outer - inset`.
- Elevasi Light memakai bayangan halus (`--color-shadow`); Dark memakai ring `1px` (`--color-ring`).
- Skala z-index: `100` sticky, `200` popover/menu, `300` dialog, `350` nested popover dalam dialog, `400` toast.

## 5. Gerak dan interaksi

- `0 ms`: keyboard, pergantian tab, filter, dan pengelompokan.
- `120-150 ms`: perubahan warna, latar, dan border saat hover.
- `160 ms ease-out`: umpan balik transform.
- `180-220 ms cubic-bezier(.2, .8, .2, 1)`: masuk sheet/dialog dan perubahan lebar bar.
- `0 ms`: `@media (prefers-reduced-motion: reduce)`.
- Saat interaksi dibatalkan di tengah transisi, balik arah dari posisi saat ini dan jaga indikator fokus tetap terlihat.

## 6. Komponen dan kontrak (`whenToUse` / `whenNotToUse`)

[Galeri 03.1](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=A2h82WeB4x) · [Matriks state 03.2](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=bdePcymOGj) · [Anatomi 03.3](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=LELEKCzV7u) · [Do/Don't 03.4](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=ZZ5HcnxCSx) · [Recovery 04.1](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Pr7ifnL7Pm)

Total **40 master komponen** di Doop (14 primitif bersama + 2 helper dokumen + 16 domain Workspace + 8 arsip commerce lama; [daftar lengkap ID](docs/DESIGN-REFERENCE.md)):

| Komponen | `whenToUse` | `whenNotToUse` | Kontrak aksesibilitas & state |
| --- | --- | --- | --- |
| `Button` / `IconButton` | Aksi utama/sekunder (maks 1 primary per keputusan) | Jangan dipakai untuk navigasi rute (pakai link) atau modal konfirmasi sederhana | 40 px desktop / 44 px touch; nonaktifkan kirim ganda saat menyimpan |
| `NavItem` | Tujuan navigasi global (`Dashboard`, `List`, `Gantt`, `Board`, `Code`) | Jangan dipakai untuk tab dalam layar (pakai `TabStrip`) | `aria-current="page"`, bobot huruf konstan |
| `WorkspaceBar` | Header global tunggal (`[Lockup + Switcher] · [5 nav] · [Settings + Avatar]`) | Jangan duplikasi di dalam modal/drawer | Tinggi seragam 40 px desktop / 32-36 px ponsel |
| `Lockup` | Identitas merek Rebellum di header dan halaman masuk | Jangan gabungkan dengan logo pihak ketiga dalam satu lockup | `alt`/teks tetap terbaca pada Light dan Dark |
| `Avatar` | Identitas anggota tim di header, baris, dan kartu | Jangan dipakai sebagai pengganti logo merek | `alt=""` bila nama anggota sudah tampil berdampingan |
| `Status` | Label status generik/workflow bila bukan status deployment | Jangan mengganti `EnvStatus` pada bukti rilis GitHub | Multi-sinyal (ikon/dot + teks) |
| `Checkbox` | Pilihan biner independen (`Include subtasks`, opsi kolom) | Jangan dipakai untuk aksi langsung yang tidak bisa dibatalkan | Native `<input type="checkbox">`, target sentuh >= 40 px |
| `Select` | Alias dasar dropdown di arsip commerce | Untuk layar Workspace baru, gunakan `PopoverSelect` | Controlled/uncontrolled parity (`value`/`onChange`, `defaultValue`) |
| `SearchField` | Pencarian global `work items`, `RB` keys, dan branch | Jangan dipakai untuk memilih 1 dari 3 opsi tetap | `type="search"`, fokus kembali ke sini setelah `Clear all` |
| `InputField` | Input teks/angka dengan label persisten (`Enter value...`) | Jangan andalkan placeholder sebagai label | Error 3 sinyal: border + ikon + pesan lewat `aria-describedby` & `aria-invalid` |
| `TabStrip` | Beralih mode dalam satu layar (`Team capacity`/`My work`, `Branches`/`Commits`, `Details`/`Activity`) | Jangan dipakai untuk navigasi global antarhalaman | `role="tablist"`, `aria-selected`, bobot huruf konstan |
| `PopoverSelect` | Pengganti `<select>` native (periode, status, assignee, group, zoom, workspace switcher) | Jangan dipakai untuk 2 opsi biner singkat (pakai `TabStrip` atau checkbox) | `aria-haspopup="listbox"`, navigasi panah + Esc |
| `DateRangeTrigger` | Satu kalender terpadu untuk rentang mulai-selesai (Task detail, Add work, Filter, Dashboard period) | Jangan dipakai untuk stempel waktu tunggal yang tidak bisa diubah | `aria-haspopup="dialog"`; alternatif non-drag wajib untuk Gantt (WCAG 2.5.7) |
| `FilterChip` | Status filter aktif/konteks di toolbar List, Gantt, Board, Code | Jangan dipakai sebagai pengganti badge status workflow | State `rest`/`hover`/`active`/`focus`, bobot konstan |
| `Metric` | KPI kapasitas periode (`Capacity`, `Burned`, `Planned`, `Free to plan`) | Jangan tampilkan delta palsu tanpa seri waktu nyata | Cantumkan periode, cakupan, dan unit `md` |
| `WorkItem` | Ringkasan baris/judul tugas dengan kunci `RB` | Jangan tampilkan tanpa identitas tingkat atau induk saat konteks ambigu | Judul panjang membungkus aman di detail |
| `ScheduleBar` | Bar rentang waktu di tampilan Gantt | Jangan menjadi satu-satunya cara mengubah jadwal (wajib ada `DateRangeTrigger`) | `fog`/`sage`/`lemon`/`alert`/`soft`, teks terlihat |
| `BoardTask` | Kartu tugas di kolom Kanban Board | Jangan dipakai sebagai baris tabel padat di List | Alternatif status picker wajib selain drag kartu |
| `WorkTypeChip` | Kunci mono `RB-104` dan tingkat hierarki (`Project`, `Epic`, `Story`, `Subtask`) | Jangan dipakai untuk label status deployment | `tabular-nums`, tetap mengikuti nama tingkat kustom workspace |
| `EnvStatus` | Status rilis GitHub (`Deployed`, `Deploying`, `Pending`, `No PR`, `Unverified`, `Rolled back`) | Jangan mencampur bukti historis `Pernah berhasil` dengan status terkini; jangan mengganti status workflow tugas | Multi-sinyal: titik + batas putus-putus (`No PR`) + teks |
| `OvertimeBadge` | Penanda `Overtime`, `Projection`, `Unallocated`, atau `Within quota` | Jangan masukkan `Projection` ke dalam `Burned`, `Planned`, atau `Free to plan` | `tabular-nums` + teks eksplisit |
| `CapacitySlider` | Input log harian `0-2 md` dengan garis kuota bersih `1 md` dan quick chip | Jangan aktifkan pada log milik anggota lain | `role="slider"`, `aria-valuetext`; quick chip `0..1.5` sebagai alternatif non-drag; jangan blokir simpan di atas 1 md |
| `ProgressBar` | Kemajuan tugas atau kuota harian dengan angka terlihat | Jangan tampilkan batang warna tanpa label rasio `md` | `normal`/`done`/`over`, angka mono tabular |
| `AlertBar` | Peringatan non-blokir inline (Daily limit/overtime, GitHub stale sync, catatan aturan rilis historis) | Jangan gunakan untuk konfirmasi sukses singkat (pakai `Toast`) | `role="status"`, ikon + border + instruksi pemulihan |
| `CodeBranchRow` | Baris branch di tampilan Code dengan slot `key` (`WorkTypeChip`) dan `status` (`EnvStatus`) | Jangan menampilkan metadata repo yang tidak diizinkan | Truncate aman (`min-width: 0`) |
| `CommitRow` | Baris commit di tampilan Code dengan SHA mono dan slot `key` (`WorkTypeChip`) | Jangan memaksa pencocokan kunci lintas workspace | Truncate aman dan aksi salin SHA |
| `Toast` | Konfirmasi simpan atau galat asinkron | Jangan hilangkan galat secara otomatis | Konfirmasi jeda saat hover/fokus; galat tetap tampil sampai ditangani |
| `Skeleton` | Loading tanpa lompatan tata letak (CLS = 0, jeda `> 400ms`) | Jangan tampilkan angka `0 md` sementara saat memuat | Set `aria-busy`, pertahankan label cakupan/periode |
| `EmptyState` | Pemisahan workspace kosong (`Add work`) vs filter kosong (`Clear all`) | Jangan menampilkan layar kosong tanpa sebab dan CTA | `Clear all` mengembalikan fokus ke `SearchField` |
| `Panel` / `DocHeading` | Wadah seksi bertajuk dan tajuk halaman dokumentasi | Jangan menumpuk `Panel` bersarang lebih dari 2 tingkat | Gunakan `inner = outer - inset` |

## 7. Ikon, aset, dan merek pihak ketiga

[Symbols, marks & media](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=q3xskjaFHF)

- Ikon UI memakai grid 24 px satu keluarga stroke (`lucide`, ditambah `git-branch`, `git-pull-request`, `copy` dari `tabler` dan `kanban` dari `solar` pada papan 02.1; seluruh 13 URL SVG terverifikasi HTTP `200`).
- Logo integrasi pihak ketiga memakai vektor asli dari `search_logos` (GitHub: `https://doop.lutfizain.my.id/icons/iconify/simple-icons/github.svg`). Dilarang memakai kotak abu-abu atau inisial sebagai logo merek.
- Avatar memakai foto asli dengan `alt=""` bila nama anggota sudah tampil di sampingnya.

## 8. Verifikasi akhir & checklist Pilar 02

- [x] `DESIGN.md` memuat token Light & Dark **OKLCH** + sRGB dalam gamut dengan **36 rasio kontras WCAG 2.2 AA** (`>= 4.5:1` / `>= 3:1`) dan dukungan `@media (forced-colors: active)`.
- [x] Skala tipografi inti 5 tingkat, `tabular-nums`, constant hover weight, aturan sudut konsentris/seragam, dan skala `z-index` ditetapkan.
- [x] `DESIGN.md` menamai referensi terverifikasi (`06 · Rebellum / Workspace`) dan menautkan [.factory/research/02.md](.factory/research/02.md).
- [x] Seluruh primitif inti dan komponen domain Workspace mendokumentasikan `whenToUse`, `whenNotToUse`, serta state empty/skeleton/3-signal error.
- [x] Seluruh 16 papan DS + paritas Light/Dark diuji di Chromium headless lokal (`ovX=False`, `unexp=0`, `badImg=0`) termasuk uji batas ekstrem `390x844` (88-char unbroken text, `10,440.75 md`, `124 items`), bebas artefak template dekoratif.

Catatan tindak lanjut di luar penguncian Pilar 02 (migrasi `--color-slate-50` di Pilar 05, Doop remote Chromium `EAGAIN`, komentar `9vmy6yzYhE`) tercatat di [.factory/research/02.md](.factory/research/02.md#gap-di-luar-penguncian-kontrak-pilar-02).
