# Spec Delta: Platform and Tenancy

## Purpose

Menyediakan fondasi monorepo Bun workspaces, isolasi data antar `Workspace` melalui satu seam query-builder D1 berlingkup `Workspace` (`ScopedDb`, ditambah seam pre-tenant `globalDb`), shell UI responsif dengan paritas token Light dan Dark, header keamanan HTML/API, validasi Zod, serta propagasi W3C `traceparent` dan atribut `data-track` bebas PII.

## ADDED Requirements

### Requirement: Single Workspace-Scoped D1 Seam
Sistem SHALL membatasi akses data berlingkup `Workspace` melalui seam `ScopedDb` (pengecualian terbatas empat transaksi pre-tenant/lintas-tenant di `globalDb`: `createWorkspaceWithDefaults`, `renameWorkspaceIfUniqueForActor`, `acceptInviteAtomically`, `closeAccountSafely`) yang mewajibkan `workspace_id` non-kosong, composite FK SQLite, dan `batch()` ber-guard SQL. Route handler HTTP MUST NOT memanggil `env.DB.prepare` atau SQL mentah.

#### Scenario: Isolasi data antar Workspace dengan Issue key serupa
- **WHEN** `Workspace` A dan `Workspace` B sama-sama memiliki `Work item` `RB-104`, lalu anggota aktif `Workspace` A mencari `RB-104` dan membuka detailnya
- **THEN** API hanya mengembalikan data milik `Workspace` A, permintaan ke slug `Workspace` asing mengembalikan HTTP 404 tanpa membocorkan judul `Work item`, dan SQLite menolak referensi FK lintas `Workspace`

#### Scenario: Penolakan query tanpa konteks Workspace
- **WHEN** pemanggil internal mencoba menginisialisasi `ScopedDb` dengan `workspaceId` kosong atau hanya spasi
- **THEN** sistem menolak inisialisasi dengan galat validasi sebelum query D1 dieksekusi

#### Scenario: Kegagalan atomik pada penulisan dependen
- **WHEN** salah satu pernyataan di dalam `batch()` gagal akibat pelanggaran kendala D1 atau guard `UPDATE` mencocokkan 0 baris pada request kalah balapan
- **THEN** kegagalan kendala membatalkan seluruh transaksi tanpa baris parsial, dan pernyataan anak ber-guard `last_mutation_id` tidak menulis baris audit hantu

### Requirement: Semantic OKLCH Shell and Responsive Parity
Aplikasi SHALL merender `WorkspaceBar` dan UI memakai 139 token Doop (25 semantik OKLCH Light/Dark, 38 primitif, 76 non-warna) lewat `data-doop-theme`, tanpa hex mentah di luar blok token atau `--color-slate-50`/`--color-mist-50`/`--color-citrus-400` di selektor komponen, serta mendukung `forced-colors`, `prefers-reduced-motion`, `z-index` 100/200/300/350/400, dan `tabular-nums`.

#### Scenario: Tampilan desktop dan ponsel tanpa gulir horizontal halaman
- **WHEN** pengguna membuka `/` (mengalihkan ke `/workspaces` bila terautentikasi atau `/login` bila belum), `/login`, serta seluruh 10 rute aplikasi aktif M1 (`/workspaces`, `/invites/{token}`, `/account/{tab}`, `/w/{workspace}/list`, `/w/{workspace}/timeline`, `/w/{workspace}/board`, `/w/{workspace}/work/new`, `/w/{workspace}/work/{key}`, `/w/{workspace}/work/{key}/file/{file}`, `/w/{workspace}/settings/{tab}`) pada viewport `1440x900` dan `390x844` di tema Light dan Dark
- **THEN** `document.documentElement.scrollWidth <= window.innerWidth`, tinggi `WorkspaceBar` adalah `40 px` di desktop dan `32-36 px` di ponsel, dan seluruh nilai `md` tampil dengan `tabular-nums`

#### Scenario: Keadaan memuat dan kesalahan pada shell
- **WHEN** data rute utama sedang dimuat lebih dari `400 ms` atau gagal diambil dari API
- **THEN** UI menampilkan `Skeleton` sambil mempertahankan label cakupan (seperti judul halaman, nama `Workspace`, dan header kolom) tanpa angka `"0 md"` sementara, dan saat gagal menampilkan panel pemulihan dengan tombol `"Retry"`

### Requirement: Trace Context, Security Headers, and Zero-PII Telemetry
Sistem SHALL meneruskan W3C `traceparent` ke Worker dan mencatat log JSON beratribut semantik OTel bebas PII, mengirim CSP, `nosniff`, `Referrer-Policy: no-referrer`, dan `Cache-Control: private, no-store` (seluruh `/api/*`), memvalidasi input HTTP dengan Zod `.strict()` serta output allowlist strip, memblokir source map publik (`404`), dan memasang `data-track` kebab-case `objek-aksi` bebas PII.

#### Scenario: Propagasi traceparent dan redaksi log
- **WHEN** browser mengirim permintaan API (termasuk mutasi ber-payload email, token, atau judul `Work item` serta unmatched 404 pada `/api/invites/<token>`) dengan header `traceparent` valid
- **THEN** respons mengembalikan `traceparent` dengan `trace_id` yang sama, log Worker terstruktur memuat `trace_id` serta atribut `http.request.method`/`http.route`/`http.response.status_code` memakai route template atau label statis (`"<spa:/invites/:token>"`, `"<spa>"`, `"<blocked>"`, `"<unmatched>"`) dan `error.type` terbatas kode, dan email, token, serta judul `Work item` tidak pernah tertulis di log

#### Scenario: Header keamanan dokumen HTML SPA dan blokir source map
- **WHEN** klien meminta dokumen HTML `/invites/{token}` atau `/w/{workspace}/list`, aset `/assets/*` yang ada, aset `/assets/*` yang hilang, endpoint `/api/*`, serta `/*.map` atau `/assets/*.map` (termasuk varian huruf besar `.MAP` atau `%2emap`) pada origin Worker lokal terbuild, `staging`, atau `production`
- **THEN** dokumen HTML memuat `Content-Security-Policy` (termasuk `img-src 'self' data:; form-action 'self'; object-src 'none'`), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, dan `Cache-Control` tepat (`private, no-store` pada `/invites/*`, `no-cache` pada dokumen lain); `/assets/*` yang ada memuat `public, max-age=31536000, immutable`; `/api/*` memuat `Cache-Control: private, no-store`; dan aset `/assets/*` yang hilang maupun seluruh permintaan `.map`/`.MAP`/`%2emap` mengembalikan HTTP 404 ber-`traceparent` dengan `Cache-Control: private, no-store` sementara nol berkas `.map` berada di `apps/web/dist/`

#### Scenario: Penolakan field tak dikenal dan batas ukuran body JSON
- **WHEN** klien mengirim properti tambahan tidak sah (mass assignment) seperti `isOwner: true` atau body JSON melebihi 300.000 byte ke endpoint pembaruan data
- **THEN** validator Zod `.strict()` menolak field tak dikenal dengan HTTP 400 dan middleware ukuran body menolak JSON > 300.000 byte dengan HTTP 413 sehingga kolom sensitif tidak berubah
