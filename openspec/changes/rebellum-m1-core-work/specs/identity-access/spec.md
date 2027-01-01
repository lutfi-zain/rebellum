# Spec Delta: Identity and Access

## Purpose

Mengelola autentikasi Google OAuth (beserta `nonce`, `state`, PKCE, dan `email_verified`), sesi aman dengan proteksi CSRF/Origin, pembuatan dan pemilihan `Workspace`, siklus hidup undangan copy-link dan `Keanggotaan`, penegakan matriks RBAC server-side (`Owner`, `Admin`, `Member`, `Viewer`), perlindungan `Owner` terakhir, penutupan akun lintas `Workspace`, serta pengaturan `/account/{profile,security}`.

## ADDED Requirements

### Requirement: Google OAuth Sessions and Local-Only Test Adapter
Sistem SHALL mengautentikasi pengguna memakai Google OAuth (`google_sub`, `email_verified === true`, `state`, PKCE, dan `nonce` terikat cookie) dengan cookie sesi `HttpOnly`, `Secure` (dikecualikan hanya untuk loopback saat `APP_ENV === "local"`), dan `SameSite=Lax`, serta memverifikasi `Origin` dan `X-CSRF-Token` pada mutasi browser (dikecualikan bagi bootstrap login lokal ber-`Origin`). Endpoint uji lokal MUST mengembalikan HTTP 404 jika `APP_ENV !== "local"` atau bukan host loopback.

#### Scenario: Login Google OAuth dan proteksi CSRF pada mutasi
- **WHEN** pengguna menyelesaikan callback Google OAuth yang valid (dengan parameter `?redirect=...` aman sesama origin; tombol login berupa navigasi tautan bukan submit `<form>`) lalu mengirim `POST` mutasi tanpa header `X-CSRF-Token` atau dari `Origin` asing, lalu memilih logout
- **THEN** login mengonsumsi `oauth_states` secara atomik sebelum menukar kode, menghapus cookie `rebellum_oauth_state`, membentuk sesi masa berlaku tetap 30 hari (`Max-Age=2592000`), mutasi tanpa CSRF/`Origin` valid ditolak HTTP 403, dan logout mencabut sesi di DB sekaligus menghapus cookie

#### Scenario: Endpoint uji lokal nonaktif di staging dan production
- **WHEN** klien memanggil `POST /api/auth/local/session` ketika `APP_ENV` bukan `"local"` atau host bukan `127.0.0.1`/`localhost`
- **THEN** Worker mengembalikan HTTP 404 tanpa menerbitkan cookie sesi atau mengubah data

### Requirement: Workspace Lifecycle and Invitations
Pengguna terautentikasi SHALL dapat memilih atau membuat `Workspace` di `/workspaces` (duplikat nama ditolak atomik hanya terhadap `Workspace` dengan `Keanggotaan` aktif pemanggil) sehingga pembuat menjadi `Owner`. `Owner` atau `Admin` (`Admin` hanya untuk `Member`/`Viewer`) MUST dapat mengirim, mengirim ulang (khusus yang belum kedaluwarsa), dan mencabut undangan copy-link `/invites/{token}` dengan kedaluwarsa malas; hanya email cocok yang dapat menerima.

#### Scenario: Pembuatan Workspace dan penolakan duplikat yang sudah diikuti
- **WHEN** pengguna membuat `Workspace` dengan nama kosong, nama `"product team"` saat ia sudah memiliki `Keanggotaan` aktif di `"Product team"`, nama unik `"Growth ops"`, lalu pengguna luar yang belum bergabung membuat `"Product team"`
- **THEN** nama kosong ditolak HTTP 400, duplikat pada `Workspace` yang diikuti pemanggil ditolak HTTP 409, `"Growth ops"` berhasil (`data-track="workspace-buat"`) dan tampil di header (`notes` dan `timezone` opsional di `/w/{workspace}/settings/general` untuk paritas UI), serta pengguna luar berhasil membuat `Workspace` terpisah berslug unik tanpa oracle 409

#### Scenario: Penolakan batas kuota 20 Workspace ber-Owner aktif
- **WHEN** pengguna yang sudah memiliki 20 `Workspace` dengan peran `Owner` aktif mencoba membuat `Workspace` ke-21
- **THEN** server menolak permintaan dengan HTTP 422 `WORKSPACE_LIMIT_REACHED` tanpa membuat `Workspace` baru

#### Scenario: Validasi duplikat, penerimaan konkuren, dan email tidak cocok
- **WHEN** `Admin` mengirim undangan ke email aktif atau tertunda (atau mencoba mengundang peran `Admin`), mengirim ulang undangan aktif valid, dua request paralel menerima token sah (diikuti pencabutan `Keanggotaan` hasil penerimaan oleh `Owner` sebelum request kalah balapan dieksekusi), lalu akun dengan email berbeda membuka `/invites/{token}`
- **THEN** duplikat ditolak HTTP 409, undangan peran `Admin` oleh `Admin` ditolak HTTP 403, pengiriman valid mengembalikan `inviteUrl` sekali saja pada respons (token mentah tidak disimpan atau dikembalikan lagi pada `GET`, `data-track="undangan-kirim"`), `INSERT ... SELECT` ber-guard `invitations.last_mutation_id` mencegah request kalah balapan menyisipkan atau mengaktifkan kembali `Keanggotaan`, dan email berbeda ditolak HTTP 403

#### Scenario: Penolakan batas kuota 100 undangan pending aktif
- **WHEN** pada `Workspace` yang sudah memiliki 100 undangan berstatus `pending` belum kedaluwarsa, `Admin` mengirim undangan ke-101 ke email baru yang sah
- **THEN** server menolak permintaan dengan HTTP 422 `INVITATION_LIMIT_REACHED` tanpa menambah baris undangan

#### Scenario: Undangan kedaluwarsa atau dicabut serta undangan ulang
- **WHEN** penerima membuka `/invites/{token}` yang sudah dicabut atau melewati 7 hari, `Admin` mencoba mengirim ulang undangan kedaluwarsa tersebut, lalu `Admin` mengirim undangan baru ke email yang sama
- **THEN** halaman menampilkan status kedaluwarsa/dicabut dan pesan pemulihan tanpa membocorkan nama `Workspace`, pengiriman ulang atas baris kedaluwarsa ditolak HTTP 409, dan pembuatan undangan baru menandai baris kedaluwarsa menjadi `expired` lalu menerbitkan token baru

### Requirement: Server-Side RBAC Matrix and Last-Owner Guard
Server SHALL menegakkan matriks izin `Owner`, `Admin`, `Member`, dan `Viewer` pada setiap endpoint `Workspace` dengan memeriksa peran aktif langsung di SQL, mengizinkan `Admin` mengelola hanya `Member` dan `Viewer`, melindungi `Owner` terakhir secara atomik, menolak pengguna luar tanpa baris `memberships` dengan HTTP 404, menolak mantan anggota yang dicabut dengan HTTP 403, dan mengembalikan HTTP 404 jika anggota target tidak ditemukan.

#### Scenario: Batas manajemen peran dan perlindungan Owner terakhir
- **WHEN** `Admin` mencoba mempromosikan `Member` menjadi `Admin` (atau berpacu dengan `Owner` yang mempromosikan target itu), `Owner` yang baru diturunkan secara konkuren mencoba bertindak sebagai `Owner`, dua `Owner` tersisa mencoba menurunkan satu sama lain secara serentak, atau `Admin` mencabut anggota yang tidak ada
- **THEN** mutasi oleh `Admin` atas target atau peran baru `Admin`/`Owner` ditolak HTTP 403, guard SQL langsung atas peran aktif memastikan sedikitnya satu `Owner` aktif tersisa (request kalah akibat aktor kehilangan peran ditolak HTTP 403 dan pelanggaran `Owner` terakhir ditolak HTTP 409 `LAST_OWNER_PROTECTED`), dan target yang tidak ada mengembalikan HTTP 404

#### Scenario: Pencabutan akses seketika dan isolasi pengguna luar
- **WHEN** `Keanggotaan` seorang `Member` dicabut sementara tab browser-nya masih terbuka lalu ia mengirim simpan perubahan atau membuka `/w/{workspace}/list`, dan pengguna luar tanpa baris `memberships` meminta API `Workspace` tersebut
- **THEN** API menolak mantan anggota dengan HTTP 403 (`MEMBERSHIP_REVOKED`), UI membersihkan draf serta cache judul lalu mengarahkan ke `/workspaces` (berbeda dari HTTP 403 `FORBIDDEN` bagi anggota aktif atau `CSRF_INVALID` yang mempertahankan pengguna di layar), pengguna luar menerima HTTP 404 tanpa membocorkan keberadaan slug, dan atribusi riwayat lama tetap utuh

#### Scenario: Pengelolaan akun pribadi tanpa Keanggotaan aktif
- **WHEN** pengguna terautentikasi yang belum memiliki `Keanggotaan` aktif membuka `/account/profile` untuk memperbarui `"Display name"`, `"Job title"`, dan `"Timezone"`, lalu membuka `/account/security` untuk melihat daftar sesi (`"Signed in at"`) dan memilih `"Revoke other sessions"`
- **THEN** perubahan profil tersimpan ke akun sendiri dan seluruh sesi lain dicabut sehingga tidak lagi berlaku

#### Scenario: Penutupan akun pribadi dan perlindungan Owner terakhir lintas Workspace
- **WHEN** seorang `Owner` terakhir di salah satu `Workspace` menekan `"Close account"` dan mengonfirmasi dialog pada `/account/security` (yang memberi peringatan bahwa penutupan akun bersifat permanen pada M1; penghapusan `Workspace` ditunda di luar M1), lalu pada percobaan kedua ia telah mempromosikan `Owner` lain sehingga bukan `Owner` terakhir di `Workspace` mana pun
- **THEN** percobaan pertama ditolak HTTP 409 (`LAST_OWNER_PROTECTED`) dengan pesan pemulihan di `AlertBar` yang menyebut nama `Workspace` penghalang dan instruksi mempromosikan `Owner` lain terlebih dulu tanpa mencabut `Keanggotaan` mana pun, sedangkan percobaan kedua menutup `accounts` terlebih dulu (`last_mutation_id`), mencabut seluruh `Keanggotaan` aktif (mengisi `ended_at` dan `revoked_by_account_id` diri sendiri), mencabut seluruh sesi aktif, dan menghapus cookie sesi

#### Scenario: Privasi email anggota dan riwayat dicabut pada GET members
- **WHEN** `Member` atau `Viewer` membaca daftar anggota di `Workspace`, dibanding `Owner` atau `Admin`
- **THEN** `Member`/`Viewer` tidak menerima alamat `email` anggota aktif maupun daftar undangan, sementara `revokedMembers` bagi seluruh peran hanya memuat `accountId` dan `displayName` untuk atribusi riwayat
