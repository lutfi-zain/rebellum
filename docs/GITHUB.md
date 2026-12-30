# GitHub, pull request, dan deployment

[Beranda](../README.md) · [Code desktop](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=8MSGy8Zv99) · [Code mobile](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=yJ58T2OC7T) · [Task details](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=PhVP5siFXB)

## Jawab pertanyaan rilis

Untuk mengetahui apa yang belum masuk UAT, buka **Code → Branches**, kosongkan pencarian, pilih All dan All repositories, lalu klik **UAT**. Lihat **Not deployed to UAT**. Pada data awal ada dua kasus yang memerlukan tindak lanjut berbeda.

- `feat/tokenize` memiliki PR #145 yang masih Open. Buka linked PRs untuk melihat target dan status.
- `feat/revenue-chart` belum mempunyai PR yang cocok. Periksa apakah PR memang belum ada atau targetnya tidak masuk aturan.

Klik **By branch** untuk kembali ke daftar per branch. Klik judul Story untuk masuk ke tab GitHub. Daftar di sana hanya mencakup Story tersebut dan subtask langsungnya. Indikator seperti `via RB-105` menunjukkan asal branch.

## Empat status yang dibaca terpisah

| Objek | Contoh | Arti |
| --- | --- | --- |
| Work item | RB-104 · In progress | Posisi pekerjaan dalam workflow tim |
| Branch | feat/payment-token · Merged | Keadaan branch menurut metadata atau pengaturan manual |
| Pull request | #146 → main · Merged | Perubahan sudah digabung ke target tertentu |
| Deployment | Production · Deploying | Proses rilis ke lingkungan tersebut belum selesai |

Hanya hasil **Deployed** menambah pembilang. **Pending**, **Deploying**, dan **No PR** masuk kelompok Not deployed. **Unmapped** berarti PR ada tetapi targetnya tidak cocok dengan aturan mana pun. PR itu tetap dapat diperiksa di daftar detail. Menandai tugas Done atau mengubah lifecycle branch tidak membuat hasil deployment baru.

## Data contoh dan angka pembanding

Setiap sel menyebut PR, target, dan hasil deployment. Tanda kosong diwakili oleh No PR. Status PR yang sudah menghasilkan Deployed adalah Merged.

| Branch dan repo | Item | Dev | UAT | Production |
| --- | --- | --- | --- | --- |
| `feat/card-validation` · api | RB-103 | #126 → dev · Deployed | #128 → staging · Deployed | #131 → main · Deployed |
| `feat/saved-card` · web | RB-104 | #140 → dev · Deployed | #142 → release/uat-q1 · Deployed | #149 → main · Open, Pending |
| `feat/payment-token` · api | RB-104 | #133 → develop · Deployed | #138 → uat · Deployed | #146 → main · Merged, Deploying |
| `feat/tokenize` · api | RB-105 | #143 → dev · Deployed | #145 → uat · Open, Pending | No PR |
| `feat/revenue-chart` · web | RB-110 | No PR | No PR | No PR |
| **Code tanpa filter** | **5 baris** | **4/5** | **3/5** | **1/5** |
| **GitHub pada RB-104** | **3 baris** | **3/3** | **2/3** | **0/3** |

Angka menghitung baris tautan branch dalam cakupan tampilan. Sebuah tautan masuk penyebut sekalipun belum mempunyai PR. Dua tautan pada item berbeda ke branch yang sama dapat dihitung dua kali. Daftar PR, commit per branch, dan metadata lifecycle memakai pasangan **repo + branch**.

**Mengapa pencarian RB-104 di Code hanya menampilkan dua branch?** Pencarian Code menggunakan item yang ditautkan langsung. Tab GitHub di Story mengikutsertakan satu tingkat Subtask. Pada RB-104, branch ketiga berasal dari RB-105. Label `via RB-105` menjelaskan asalnya.

## Tautkan branch

1. Di Code → Branches atau Task details → GitHub, pilih **+ Link branch**. Pastikan pilihan **Work item** sesuai. Dialog contoh mengawali pilihan dengan RB-104 bila tersedia.
2. Masukkan `rebellum/web@feat/checkout-retry` atau URL seperti `https://github.com/rebellum/web/tree/feat/checkout-retry`. Periksa hasil pembacaan repo dan branch.
3. Pilih status awal lalu **Link branch**. Tautan yang sama dalam satu item tidak ditambahkan dua kali. Branch baru tidak memiliki riwayat deployment contoh.
4. Di Task details, hapus tautan milik item dari baris asal. Untuk branch turunan, buka subtask pemiliknya. Menghapus tautan tidak menghapus branch di GitHub.

Parser juga menerima alamat repo tanpa branch dan menggunakan `main` sebagai contoh. URL pull request menghasilkan nama pengganti seperti `pr/#142`. Parser tidak menanyakan nama head branch ke GitHub. Pakai bentuk `owner/repo@branch` untuk hasil yang jelas.

### Filter dan lifecycle

- Filter **All / Active / Merged / Stale / Mine** dapat digabung dengan pilihan repo serta pencarian nama branch, repo, ID, atau judul tugas. Mine menggunakan assignee pengguna contoh pertama. Closed tersedia sebagai status manual dan dapat dilihat lewat All.
- Saat tersambung dan sinkronisasi lifecycle aktif, UI memakai metadata contoh. Saat sinkronisasi mati atau terputus, branch tanpa override mengikuti tugas. Posisi Done menghasilkan Merged, posisi lainnya Active.
- Klik status branch untuk mengganti status manual. Override berlaku pada pasangan repo dan branch dalam sesi. Stale adalah data contoh, tanpa penghitung umur otomatis.
- **Merged · Mark Done?** muncul bila metadata menyatakan Merged, tugas masih terbuka, dan opsi saran aktif. Tindakan pengguna tetap mengikuti aturan transisi.
- **Active GitHub branches** di My work mengumpulkan branch dari pekerjaan terbuka orang terpilih. Filter Active di Code memeriksa lifecycle branch. Kedua jumlah bisa berbeda.

## Telusuri commit

Buka ringkasan commit pada branch untuk melihat SHA pendek, pesan, penulis, waktu relatif, dan sumber. Jumlah serta daftar dihitung dari pasangan repo dan branch. Commit yang tertaut ke tugas tetapi tidak cocok dengan branch yang terlihat dapat muncul di **Other linked commits**. Tampilan **Code → Commits** mencakup seluruh commit dengan filter All, Matched, Unmatched, dan Mine. Fixture awal memuat enam commit, lima tertaut dan satu belum tertaut.

### Pencocokan issue key

1. Klik **+ Log commit**. Isi judul `fix(checkout): [RB-104] keep saved card selected`, repo, branch, dan SHA pendek.
2. Periksa indikator deteksi dan tugas yang dipilih. Detektor memakai pola `\bRB-(\d+)\b` tanpa membedakan kapitalisasi. Kecocokan pertama menentukan deteksi. Hanya ID yang tersedia dapat ditautkan otomatis.
3. Pilih **Save commit**. Judul wajib diisi. Branch kosong menjadi `main`. SHA yang tersedia dipotong menjadi tujuh karakter untuk demo. Jika kosong, prototipe membuat nilai contoh.
4. Pada **Unmatched**, gunakan **Link to task**. Pilih Story atau Subtask dan periksa kembali di Matched. Aksi ini mengubah sumber menjadi Manual.

Contoh `rb-104` dikenali. `XRB-104` tidak cocok karena huruf X mendahului awalan tanpa batas kata. `RB-999` tidak menghasilkan tugas baru. Jika judul diubah setelah deteksi, periksa kembali pemilih tugas karena pilihan sebelumnya bisa tetap tersimpan. Mengklik sebuah issue key dalam pesan membuka detail item tersebut.

## Atur pemetaan environment

Buka **Environment rules** di Code atau **Workspace settings → Integrations → Environment mapping**. Satu baris memuat nama environment, satu mode pencocokan, dan satu atau beberapa pola dipisahkan koma. Semua repo dalam demonstrasi memakai daftar yang sama.

| Environment awal | Mode | Target | Contoh cocok | Contoh tidak cocok |
| --- | --- | --- | --- | --- |
| Dev | Exact | `dev, develop` | `develop` | `device-fix` |
| UAT | Contains | `uat, staging` | `release/uat-q1` | `UAT` |
| Production | Exact | `main, master, prod` | `main` | `feature/main` |
| Release, contoh tambahan | Prefix | `release/` | `release/2027.01` | `hotfix/release/2027.01` |

Aturan diterapkan ke **base branch PR**. Nama feature branch, judul commit, dan status tugas tidak ikut dicocokkan. Pencocokan membedakan huruf besar dan kecil. Pola diperlakukan sebagai teks biasa. Gunakan `release/` untuk awalan tanpa karakter bintang. Contains mencari substring di mana pun, sehingga `situation` juga memuat `uat`.

### Prioritas dan validasi

1. Kumpulkan seluruh pola yang sesuai. **Exact** menang atas **Prefix**, kemudian **Contains**.
2. Dalam mode yang sama, pola terpanjang menang. Bila panjang dan mode sama, baris pertama menang.
3. Tanpa kecocokan, tester menampilkan **No matching environment**. Sebuah PR hanya dipetakan ke satu environment.
4. Nama environment harus unik setelah spasi tepi dibuang dan kapitalisasi diabaikan. Isian pola wajib ada, tidak boleh memuat bagian kosong ataupun spasi di tengah pola. Kombinasi mode dan pola yang sama ditolak, termasuk pengulangan di baris sendiri.
5. Setidaknya satu environment harus tersisa. Saat penyimpanan gagal, perbaiki kolom yang disorot. Draf tetap terbuka.

### Uji perubahan sebelum menyimpan

| Langkah | Hasil pada tester atau daftar |
| --- | --- |
| Ketik `release/uat-q1` pada Test target branch | UAT melalui Contains `uat` |
| Add environment → Release → Prefix → `release/` | Release melalui Prefix, mengalahkan Contains |
| Tambahkan `release/uat-q1` ke daftar Exact Dev | Dev melalui Exact, mengalahkan Prefix |
| Hapus pola Exact tambahan dan pilih Save changes | PR #142 berpindah ke Release. Code tanpa filter menunjukkan UAT 2/5 dan Release 1/5. |
| Buka aturan lagi, hapus Release, lalu Cancel | Release tetap ada karena pembatalan membuang draf terakhir. |
| Hapus Release dan simpan | UAT kembali ke 3/5. |

Perubahan mapping hanya mengelompokkan ulang bukti yang ada. Tidak ada deployment yang dijalankan. Jika beberapa PR dalam satu branch masuk ke environment yang sama, daftar menampilkan semuanya dan ringkasan memakai entri terakhir dalam urutan data contoh. Definisi deployment terbaru di produksi masih perlu diputuskan.
