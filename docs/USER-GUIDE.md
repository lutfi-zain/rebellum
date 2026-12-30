# Panduan menggunakan Rebellum

[Beranda](../README.md) · [Semua layar](IA.md) · [Pengaturan](SETTINGS.md)

## Mulai dengan satu pekerjaan

Buka [List](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=SLXs6TAfN4) dan cari `RB-104`. Story **Save a payment method** berada di jalur berikut.

```text
Product team
└── Commerce (RB-101, Project)
    └── Faster checkout (RB-102, Epic)
        └── Save a payment method (RB-104, Story)
            ├── Tokenize saved cards (RB-105, Subtask)
            └── Review error states (RB-106, Subtask)
```

Project menampung Epic. Epic mengelompokkan Story. Story dan Subtask dapat mempunyai pemilik, estimasi, waktu aktual, serta branch masing-masing. Ketika merencanakan, masukkan di Story hanya usaha yang belum dialokasikan ke Subtask.

## Buat pekerjaan

1. Klik **+ Add work** atau buka [contoh Add work](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=d9bID3o8de).
2. Pilih tipe di kiri atas. Project berada langsung di workspace. Pilih parent satu tingkat di atas untuk tipe lain. Mengganti tipe dapat mengubah daftar parent dan pilihan awal.
3. Isi judul. Pilih status, satu assignee, tanggal mulai dan akhir, prioritas, serta satu label. Pilihan prioritas adalah Urgent, High, Normal, dan Low.
4. Untuk Story atau Subtask, isi **Estimate** dalam md. Field angka menawarkan langkah 0,25 md. Estimasi Project dan Epic dinonaktifkan. Jika ada peringatan kapasitas, tinjau rencana sebelum melanjutkan. Form tetap mengizinkan penyimpanan.
5. Isi deskripsi dan lampiran. Gunakan **Fields**, **Relations**, atau **GitHub** di sisi kanan. Di ponsel beralih dari **Details** ke **Fields & links**.
6. Pilih **Create story** atau tombol Create sesuai tipe. Saat menyunting lewat editor, pilih **Save changes**. Item baru mendapat ID dengan awalan `RB-`.

Jika hasil baru tidak terlihat, hapus filter dan periksa parent yang dipilih. Form menahan penyimpanan bila judul kosong, parent wajib belum dipilih, tanggal terbalik, berkas masih dibaca, atau tautan GitHub tidak dapat diproses. Perbaiki isian lalu simpan kembali.

## Periksa dan ubah detail

Buka [Task details](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=PhVP5siFXB) dari judul, kartu, atau ID yang dapat diklik. Beberapa perubahan properti langsung berlaku saat dipilih. Menutup detail tidak membatalkan perubahan yang sudah diterapkan.

| Area | Yang dapat dilakukan |
| --- | --- |
| Judul dan properti | Sunting judul, status, assignee, tanggal, prioritas, estimasi, dan label. Tujuan status terlarang tidak bisa dipilih. |
| Overview | Baca atau sunting deskripsi, buka pekerjaan anak, lampiran, dan custom fields. |
| Relations | Tinjau hubungan dan buka item yang terkait. |
| GitHub | Lihat pekerjaan kode sendiri dan subtask, periksa PR dan commit, atau buka Code. Lihat [panduan GitHub](GITHUB.md). |
| Time logged | Bandingkan aktual dengan estimasi lalu gunakan Log time untuk menambah atau mengoreksi catatan. |
| Activity | Pilih All activity, Comments, atau Time logs. Tulis komentar dan pilih Comment. Di ponsel buka tab Activity. |

### Kolom turunan dan relasi

Buat kolom teks di tab **Fields** dengan nama unik. Pada contoh, Project Commerce menyediakan `Release train` bernilai January dan Epic Faster checkout menyediakan `QA owner` bernilai Maya Chen. Buka RB-104 untuk melihat keduanya. Ubah nilai pada anak bila perlu pengecualian. Nilai lokal paling dekat dengan item mengalahkan nilai leluhur, termasuk bila berupa teks kosong.

Di **Relations**, pilih jenis hubungan lalu pilih Story atau Subtask tujuan. Arti hubungan dibaca dari tugas yang sedang terbuka.

| Jenis | Arti bagi pengguna |
| --- | --- |
| Depends on | Tugas ini bergantung pada tujuan. RB-104 bergantung pada RB-103. |
| Blocked by | Tugas ini terhambat oleh tujuan. RB-106 terhambat oleh RB-105. |
| Blocks | Tugas ini menghambat tujuan. |
| Related to | Keduanya terkait tanpa urutan wajib. |

Editor mencegah tautan kedua ke tujuan yang sama. Hapus tautan lama bila ingin mengganti jenisnya. Jangan mengandalkan pemindahan tanggal otomatis, pencegahan siklus, atau pembuatan relasi balik.

### Deskripsi dan lampiran Markdown

Di editor, ketik pada **Write** dan periksa **Preview**. Di detail desktop, klik dua kali deskripsi untuk menyunting. Format contoh berikut memakai fitur yang didukung pembaca.

````markdown
## Acceptance criteria

- Keep the **saved card** selected.
- Ask before storing a card.
- Handle `retry` after an error.

```ts
payment.retry({ preserveSelection: true })
```
````

Pembaca mengenali heading, tebal, miring, daftar berpoin, kode sebaris, tautan HTTP(S), blok kode berpagar, serta contoh diagram Mermaid. Blok kode memiliki aksi **Copy**. Periksa [checkout-flow.md](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=_DwKLepcD0) untuk contoh tampilan. Dukungan sintaks Mermaid terbatas pada visualisasi prototipe.

Pilih **Attach** atau **browse** untuk menambahkan berkas. Ekstensi `.md` dan `.markdown` dibaca sebagai teks. Batas pembaca adalah 200.000 byte per berkas Markdown. Jika terlalu besar, pecah dokumen dan pilih ulang. Berkas lain disimpan sebagai objek lokal selama sesi. Pembaca dokumen mendukung perbesar, pulihkan ukuran, dan kembali ke tugas.

## Cari pekerjaan dan atur tampilan

| Tampilan | Gunakan ketika | Kontrol utama |
| --- | --- | --- |
| [List](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=SLXs6TAfN4) | Menelusuri hierarki atau membandingkan atribut | Hierarchy, Filters, Group, Columns |
| [Gantt](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=9vmy6yzYhE) | Meninjau jadwal atau mengisi waktu per hari | Skala, rentang tanggal, Group, Columns, bar dan sel harian |
| [Board](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=H0giz1mTVj) | Meninjau pekerjaan per status | Kolom workflow, kartu, Filters, tambah tugas |
| [My work](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=Re077bhwk2) | Menetapkan fokus pribadi | Viewing as, periode, Today, Upcoming, Done, Log |

**Filters** menggabungkan teks pencarian, Project, Assignee, Status, Label, dan rentang tanggal. Pencarian mengabaikan kapitalisasi dan mencakup ID, judul, serta nama leluhur. Sebuah tugas cocok bila jadwalnya bersinggungan dengan rentang, termasuk hari pertama dan terakhir. Periksa jumlah hasil sebelum **Apply filters**. Gunakan **Clear all** untuk memulai kembali.

List dan Gantt mendukung pengelompokan Task, Story, Project, atau Assignee. Task mengelompokkan berdasarkan tipe. Kolom yang dapat dipilih meliputi Assignee, Status, Estimate, Actual, Start, End, Label, dan Project. Daftar kolom disimpan terpisah per tampilan dalam sesi. Di ponsel buka **View → Customize columns**.

### Jadwalkan dan catat waktu

1. Di Gantt pilih **Day**, **Week**, **Month**, **Quarter**, atau **Year**. Pilih periode pada skala yang lebih luas untuk meninjau rinciannya. Pemilih tanggal membantu berpindah ke rentang tertentu.
2. Geser bar untuk menjadwalkan ulang. Periksa tanggal pada detail sebagai konfirmasi. Gunakan pemilih Dates sebagai alternatif tanpa drag.
3. Di Day, klik perpotongan tanggal dan baris tugas. Pastikan **Work date** dan **Contributor** benar. Pilih jumlah md dan isi **Daily notes**.
4. Gunakan **Save log** untuk catatan baru atau **Update log** untuk koreksi. Pilih **Delete log** untuk menghapus entri yang ada. Hapus berlaku langsung. Lihat [contoh lintas tugas dan lembur](CAPACITY.md).
5. Buka Dashboard dalam frame yang sama. Pilih periode yang mencakup tanggal tersebut agar dampak ke Burned terlihat.

### Pindahkan kartu di Board

Seret kartu ke kolom tujuan atau buka detail dan pilih status. Bila ditolak, periksa **Workspace settings → Transitions** pada baris status asal. Relasi Blocked by dan kolom Blocked adalah dua data berbeda. Memindahkan kartu tidak menghapus relasi.

## Jika hasilnya tidak sesuai

- **Daftar kosong.** Periksa workspace, orang, periode, dan filter aktif. Code memiliki pencarian dan filter terpisah.
- **Log tampak hilang.** Buka kombinasi tanggal, tugas, dan kontributor yang sama. Periksa apakah sesi sudah dimuat ulang.
- **Tidak ada branch pada tugas.** Periksa asal tautan dan repo. Commit yang menyebut issue key tidak otomatis menciptakan tautan branch.
- **Angka tidak berubah.** Pastikan perubahan sudah tersimpan, periode mencakup tanggal, dan layar masih berada dalam sesi yang sama.
