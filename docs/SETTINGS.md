# Pengaturan workspace dan akun

[Beranda](../README.md) · [Workspace settings](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=RUB-4Y6CkN) · [Account settings](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=32MXwNBNyM)

## Pilih atau buat workspace

Klik nama tim di sebelah logo. Contoh awal mencakup Product team, Platform engineering, dan Design systems. **Create workspace** menerima nama unik tanpa membedakan kapitalisasi dan catatan singkat opsional. Nama baru menjadi workspace aktif. Prototipe menggunakan kumpulan tugas dan orang yang sama saat berpindah workspace.

## Alur kerja

Buka ikon roda gigi. Di ponsel, geser deretan tab secara horizontal untuk menemukan Members dan Integrations.

| Tab | Fungsi | Hal yang perlu diperiksa |
| --- | --- | --- |
| Workflow | Ubah nama status atau tambah tahap | Urutan awal To do, In progress, Blocked, Done. Tahap keempat menentukan selesai. Nama harus unik dan terisi. |
| Labels | Ubah atau tambah label | Frontend, Platform, Design, Research. Tiap item memilih satu label. Angka di daftar menunjukkan jumlah tugas terkait. |
| Transitions | Tentukan tujuan yang diizinkan dari setiap status asal | Centang tujuan untuk mengizinkan. Hilangkan centang untuk mencegah perpindahan. |
| General | Ubah nama workspace dan lihat unit kapasitas | Nama wajib diisi. Unit standar tetap 1 md = 8 jam. |
| Members | Kelola anggota dan undangan | Perubahan anggota langsung mengubah data demonstrasi. |
| Integrations | Kelola GitHub App, akses repo, otomatisasi, dan environment | Aturan pemetaan memakai draf sampai Save changes. |

**Contoh pembatasan.** Di Transitions, hilangkan Done pada baris From To do lalu pilih Save changes. Di Board, coba pindahkan Guest checkout dari To do ke Done. Kartu tetap di To do. Buka kembali Transitions dan centang Done untuk mengizinkannya lagi. Periksa aturan sesudah menambah status baru karena daftar transisi dibuat dari status yang sudah tersimpan.

## Members

[Buka daftar anggota](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=OiClJyDEnF). Data awal berisi empat anggota aktif dan dua undangan tertunda.

1. Pilih role **Admin**, **Member**, atau **Viewer** sebelum mengetik email. Mengubah pilihan dapat menggambar ulang formulir.
2. Masukkan alamat uji seperti `reviewer@example.invalid`, lalu klik **Send invite**. Email tidak valid, anggota aktif, dan undangan yang masih tertunda akan ditolak.
3. Di **Pending invitations**, gunakan **Resend** untuk memperbarui penanda waktu atau **Revoke** untuk menghapus undangan simulasi.
4. Pada anggota aktif, ubah role lewat menu pada baris anggota. **Revoke** menghapus anggota dari tabel. Promosikan anggota lain menjadi Owner sebelum menurunkan atau mencabut Owner terakhir.

| Role | Maksud akses di UI |
| --- | --- |
| Owner | Mengelola kepemilikan. Setidaknya satu Owner harus tersisa. |
| Admin | Mengatur workflow dan GitHub App. |
| Member | Mengelola tugas dan mencatat waktu. |
| Viewer | Membaca pekerjaan. |

Tabel menyatakan maksud desain. Simulasi tidak menguji otorisasi server. Mengubah anggota belum menyusun ulang daftar assignee atau kapasitas. **Copy invite link** menyalin alamat contoh statis. Tidak ada email yang dikirim.

## GitHub App untuk tim

1. Pilih **Integrations**. Saat terputus, gunakan **Install & authorize GitHub App** untuk mensimulasikan koneksi.
2. Pilih organisasi dan **Selected repositories** atau **All repositories**. Contoh awal memakai `rebellum-hq` dengan `rebellum/web` dan `rebellum/api`.
3. Atur opsi pengumpulan commit berdasarkan issue key, sinkronisasi lifecycle branch, dan saran menutup tugas ketika PR digabung.
4. Buka **Environment mapping**. Uji contoh target sebelum memilih **Save changes**. Panduan lengkap ada di [GitHub dan deployment](GITHUB.md).
5. **Sync now** menyimulasikan commit baru `c81f402` di RB-104 satu kali per sesi. Pemanggilan berikutnya tidak membuat salinan. **Disconnect** beralih ke mode manual. Data contoh yang sudah ada tetap dapat dilihat.

Opsi akses repo dan otomatisasi menunjukkan konfigurasi yang diinginkan. Fixture tidak menjalankan webhook atau memfilter ulang semua data berdasarkan izin. Simpan perubahan form sebelum menjalankan aksi yang menggambar ulang dialog.

## Akun pribadi

Klik avatar kanan atas. Menu menyediakan My work, Account settings, akses GitHub pribadi, Workspace members, dan Sign out.

| Tab | Yang dapat dilakukan |
| --- | --- |
| Profile | Ubah Display name, Job title, Email address, dan Timezone. Nama serta email wajib untuk Save profile. Kapasitas harian tampil sebagai informasi. |
| Connected accounts | Hubungkan, otorisasi ulang, atau putuskan identitas GitHub pribadi. Pilih Manage atau Authorize pada organisasi untuk melanjutkan ke konfigurasi workspace. |
| Notifications & Security | Pilih notifikasi mention, commit yang cocok, perbedaan status branch dengan tugas, dan rangkuman lembur. Revoke other sessions menampilkan konfirmasi simulasi. |

Koneksi personal mengaitkan identitas kontributor. Koneksi workspace mewakili akses organisasi. Pilihan timezone belum menggeser tanggal acuan atau kalender kerja. Sign out dan pencabutan sesi tidak memengaruhi akun nyata.

## Kapan perubahan berlaku?

Gunakan **Save changes** untuk workflow, label, transisi, nama workspace, sakelar otomatisasi, dan aturan environment. **Cancel** membuang draf mapping. Perubahan role, pengiriman atau pencabutan undangan simulasi, pilihan repo, dan perubahan koneksi terjadi langsung di memori. Cancel tidak membalikkan tindakan tersebut. Buka ulang frame untuk mengembalikan seluruh data contoh.
