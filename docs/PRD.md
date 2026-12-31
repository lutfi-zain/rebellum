# Spesifikasi produk Rebellum

[Beranda](../README.md) · [Peta layar](IA.md) · [Glosarium](../GLOSSARY.md) · [Skenario uji](QA.md)

[Research log](../.factory/research/01.md) | Pilar 01 | [LOCKED] 18/18 keputusan | 31 Desember 2026

**Rilis pertama mencakup R01 sampai R10.** Tim dapat merencanakan kapasitas, mencatat pekerjaan dan menelusuri bukti rilis GitHub dalam satu workspace. Pemilik produk menyetujui [14 pilihan dari dua putaran](#keputusan-pilar-01) dan [empat keputusan akhir](#keputusan-akhir-mvp). Tidak ada keputusan produk Pilar 01 yang tertunda.

Dalam **uji utama**, PM menjelaskan ruang tersisa dari tugas dan catatan aktual. Di Gantt, Maya mencatat 0,5 md untuk RB-104 pada 30 Desember 2026. Dalam periode Juli 2026 sampai Juni 2027, PM melihat Burned naik dari 361 ke 361,5 md dan Planned turun dari 20 ke 19,5 md. Free to plan tetap 663 md. PM bisa membuka kembali entri yang menjelaskan perubahan ini. Angka tersebut memakai [data contoh](CAPACITY.md), termasuk riwayat simulasi, dengan kuota penuh dan tanpa pengecualian kalender.

## Masalah dan hasil yang diinginkan

Perencanaan membutuhkan angka yang menghubungkan kapasitas tim, pekerjaan yang sudah menghabiskan waktu, dan estimasi tersisa. Menghitung kartu terbuka saja melewatkan pekerjaan yang sudah menyerap waktu. Menjumlahkan seluruh estimasi sekaligus dengan aktual juga bisa menghitung jam yang sama dua kali.

Pekerjaan sehari-hari memerlukan hubungan yang sama jelasnya antara jadwal, catatan harian, dan kode. Satu story dapat menyentuh beberapa repo dan memiliki subtask. Tim perlu mengetahui PR mana yang masuk UAT dan mana yang masih menunggu tanpa menebak dari status story.

| Pengguna | Keputusan yang perlu diambil | Hasil yang dapat diperiksa |
| --- | --- | --- |
| Project manager | Apakah tim masih bisa menerima pekerjaan? | Melihat kapasitas, aktual, rencana, dan sisa dalam periode yang sama. Dapat menyimpan estimasi walau ada peringatan. |
| Koordinator tim | Apa yang perlu dijadwal ulang atau dibuka blokirnya? | Memfilter pekerjaan, melihat relasi, menggeser jadwal, dan meninjau status di Board. |
| Kontributor | Apa yang harus saya selesaikan dan laporkan? | Membedakan pekerjaan hari ini, berikutnya, dan selesai. Mencatat waktu lintas tugas tanpa menggandakan entri. |
| Developer atau reviewer | Branch mana yang pernah berhasil dirilis dan bagaimana kondisi terkininya? | Memeriksa branch, PR, commit, asal subtask, dan alasan sebuah branch masih menunggu. |
| Pengelola workspace | Bagaimana tim mengatur cara bekerja? | Mengatur label, transisi, anggota, repo, dan aturan target branch. |

Peran pekerjaan di tabel ini berbeda dari pilihan akses Owner, Admin, Member, dan Viewer. Prototipe belum menerapkan pembatasan akses menyeluruh.

## Keputusan Pilar 01

Pemilik produk mengonfirmasi kedua putaran dan empat rekomendasi terakhir pada 31 Desember 2026. Panduan yang dirujuk di bawah menggambarkan prototipe 30 Desember. Untuk perilaku MVP gunakan aturan berikut.

### [Putaran pertama](../.factory/decisions/putaran-1/index.html)

| Pokok keputusan | Pilihan | Dampak pada produk |
| --- | --- | --- |
| Rilis | R01-R10 lengkap | GitHub hanya-baca, sinkronisasi, jejak kode dan aturan environment masuk MVP. |
| Deployment | Pernah berhasil | Hitung keberhasilan historis per tautan dan environment. Tampilkan kondisi terkini secara terpisah. |
| Akses log | Kontributor sendiri | Hanya pencatat yang dapat membuat, mengoreksi dan menghapus log miliknya serta membaca Daily notes. |
| Kalender | Libur dan cuti | Owner dan Admin mengelola libur tim, cuti yang sudah disetujui dan kuota per orang, termasuk hari parsial. |
| Hari tanpa log | Proyeksi terpisah | Pertahankan alokasi hari yang lewat sebagai pembanding sampai log terkait masuk. |
| Estimasi | Tim penyunting | Owner, Admin dan Member dapat merevisi estimasi dengan riwayat di Activity. |
| Hierarki | Nama dan tipe kolom | Pengelola dapat mengganti nama empat tingkat dan mengatur kolom teks, angka atau tanggal. |

### [Putaran kedua](../.factory/decisions/index.html)

| Pokok keputusan | Pilihan | Dampak pada produk |
| --- | --- | --- |
| P01-A Riwayat | Ikuti aturan saat rilis | Perubahan aturan berlaku untuk rilis berikutnya. Bukti lama tetap pada environment asal. |
| P01-B Alokasi | Sesuai kuota | Bagi sisa estimasi sebanding dengan kuota bersih harian assignee. |
| P01-B Lembur | Ambang kuota bersih | Hitung kelebihan aktual per orang terhadap kuota bersih tanggal itu. |
| P01-C Proyeksi | Pulihkan proyeksi | Saat log hilang, gunakan kembali alokasi historis yang masih berlaku. |
| P01-D Akses | Tim terbuka | Tim penyunting dapat melihat beban dan My work rekan. Admin mengelola Member dan Viewer. |
| P01-E Kolom | Kosong eksplisit | Pengosongan lokal menghentikan pewarisan. Angka nol adalah nilai sah. |
| P01-F Retensi | Hapus catatan pribadi | Hapus Daily notes 30 hari setelah keanggotaan berakhir. Masa simpan catatan terpisah dari log. |

### Keputusan akhir MVP

| Area | Ketentuan yang disetujui |
| --- | --- |
| Riwayat rilis | Cakupan dimulai saat integrasi aktif. Simpan bukti selama workspace aktif. Hanya Owner dan Admin dapat mengoreksi klasifikasi dengan riwayat perubahan. |
| Retensi dan wilayah | Indonesia menjadi wilayah penggunaan awal. Hapus Daily notes 30 hari setelah keanggotaan berakhir. Tinjau kewajiban hukum sebelum memproses data nyata. |
| Penyajian | Tampilkan md dengan maksimal dua desimal. Bulatkan hanya ketika menampilkan hasil. Kalender dan hierarki berada di Workspace settings. |
| Mutu layanan | Pada 100+ tugas, target P95 untuk membuka daftar maksimal 2 detik dan untuk menyimpan maksimal 1 detik. |

## Batas rilis pertama

| ID | Kemampuan | Kriteria penerimaan MVP | Rujukan |
| --- | --- | --- | --- |
| R01 | Workspace dan hierarki | Pengguna memilih atau membuat workspace, lalu membuat Project → Epic → Story → Subtask dengan parent yang sesuai. Nama tampilan dapat diubah tanpa mengubah arti tingkat. | [Panduan](USER-GUIDE.md) |
| R02 | Pengelolaan tugas | Detail memuat assignee, tanggal, status, prioritas, label, estimasi, aktual, relasi, dan kolom turunan bertipe. Komentar dan revisi estimasi tampil di Activity. | [Panduan](USER-GUIDE.md) |
| R03 | Dokumen | Deskripsi bisa ditulis dan ditinjau. Lampiran Markdown terbuka sebagai dokumen dengan jalur kembali ke tugas. | [Panduan](USER-GUIDE.md) |
| R04 | Tampilan kerja | List dan Gantt menawarkan kelompok dan kolom. Gantt menyediakan lima skala. Board mengikuti workflow dan menolak perpindahan terlarang. | [Navigasi](IA.md) |
| R05 | Waktu dan lembur | Penyunting mencatat dan mengoreksi waktu sendiri per tugas dan tanggal. Lembur mengikuti kuota bersih per orang dan tanggal. | [Kapasitas](CAPACITY.md) |
| R06 | Dashboard | Team capacity menerapkan kalender dan kuota individu pada periode dan cakupan terpilih. Widget dapat dipilih. Proyeksi tampil terpisah dari aktual. My work menunjukkan pekerjaan orang terpilih. | [Kapasitas](CAPACITY.md) |
| R07 | Konfigurasi | Pengelola mengatur kalender, hierarki, tipe kolom, status, label dan transisi. Owner terakhir tetap terlindungi. Akun pribadi dan integrasi workspace punya pintu masuk terpisah. | [Pengaturan](SETTINGS.md) |
| R08 | Jejak kode | GitHub hanya-baca menyinkronkan metadata repo yang diizinkan. Branch dapat ditautkan. Judul commit dengan issue key dikenali. Story juga memuat branch subtask dengan label asal. | [GitHub](GITHUB.md) |
| R09 | Deployment | Pernah berhasil menunjukkan tautan dengan bukti sukses di environment terpilih. Pengguna dapat memeriksa revisi, waktu sukses, PR, commit dan kondisi terkini. | [GitHub](GITHUB.md) |
| R10 | Pemetaan environment | Admin dapat menguji, menyimpan, dan membatalkan aturan Exact, Prefix, dan Contains. Aturan tersimpan berlaku untuk rilis berikutnya. Riwayat tetap mengikuti aturan saat rilis. | [GitHub](GITHUB.md) |

### Batas cakupan

| Area | Masuk MVP | Ditunda ke fase 2 atau di luar cakupan |
| --- | --- | --- |
| Kolaborasi | Identitas, sesi, profil, undangan, data tersimpan per workspace, dokumen Markdown | Lampiran selain Markdown, diagram bebas dan pengiriman rangkuman otomatis |
| Waktu | Kalender dengan ketidakhadiran yang sudah disetujui, log pribadi dan proyeksi | Persetujuan cuti, penggajian dan pencatatan atas nama orang lain |
| Kode | Akses GitHub hanya-baca, tautan lokal, PR, bukti deployment dan pemetaan | Menulis ke repo, menjalankan pipeline dan menutup tugas otomatis |

## Aturan produk

### Kapasitas dan proyeksi

- Gunakan tanggal kerja dalam zona waktu workspace. Satu md setara delapan jam. Kurangi kuota harian dengan waktu tidak tersedia, paling rendah nol. Hitung irisan libur dan cuti sekali saja. Dashboard tidak menampilkan alasan cuti.
- Rencana mengikuti assignee. Aktual mengikuti kontributor. Perubahan penugasan atau kalender tidak memindahkan log lama. Story dan Subtask memiliki estimasi langsung masing-masing. Sisa tugas terbuka adalah nilai terbesar antara nol dan estimasi dikurangi aktual sepanjang waktu. Sisa tugas selesai nol.
- Untuk setiap tugas, hitung kuota bersih assignee pada seluruh hari dalam sisa jadwal sebelum membatasi laporan ke periode pilihan. Jika jumlah kuota positif, alokasi tiap hari = sisa estimasi dikali kuota bersih hari itu dibagi jumlah kuota. Lewati hari berkuota nol. Pertahankan seluruh sisa estimasi dan tandai kelebihan beban bila kapasitas kurang. Jika seluruh kuota nol, tampilkan sisa sebagai **Belum teralokasi** di luar Planned.
- Lembur harian = nilai terbesar antara nol dan total log aktif kontributor hari itu dikurangi kuota bersihnya. Pada kuota nol seluruh aktual menjadi lembur. Peringatan tidak menghalangi penyimpanan. Koreksi kalender menghitung ulang kapasitas, sisa rencana dan indikator lembur untuk tanggal terdampak, tanpa mengubah log aktual.
- Pada hari yang sudah lewat, tampilkan alokasi tersimpan tanpa log terkait sebagai **Proyeksi**. Ketika log untuk tugas, orang dan tanggal tersebut masuk, hilangkan proyeksi terkait dan gunakan nilai yang benar-benar dicatat. Hitung ulang laporan tanggal kerja serta sisa estimasi.
- Penghapusan log atau penyimpanan 0 memulihkan proyeksi pada kombinasi tugas, orang dan tanggal yang sama. Gunakan alokasi historis setelah koreksi tercatat. Jika alokasi nol atau tidak ada, jangan tampilkan proyeksi. Log kontributor lain tetap dihitung sebagai aktual tugas, tetapi tidak menutup proyeksi assignee.
- **Free to plan = Capacity - Burned - Planned**. Burned hanya berasal dari log dalam periode. Planned hanya memuat bagian sisa estimasi dalam periode. Proyeksi tidak menambah Actual, Burned, Planned atau lembur dan tidak mengurangi Free to plan.

Perhitungan memakai nilai penuh hingga hasil akhir. Tampilkan maksimal dua angka desimal pada semua nilai md di Dashboard, My work, List, Gantt, Board, detail dan dialog log. Jangan menjumlahkan angka yang sudah dibulatkan di layar. Langkah input log dan estimasi tetap berlaku.

### Estimasi dan hierarki

Sebelum menyimpan revisi, tampilkan dampak pada kapasitas. Peringatan tetap mengizinkan simpan. Activity mencatat nilai lama dan baru, pelaku dan waktu perubahan. Jika ada revisi bersamaan, pertahankan draf kedua agar pengguna bisa meninjau nilai terbaru.

Owner dan Admin membuka Workspace settings untuk mengatur kalender dan hierarki. Penggantian nama tingkat mempertahankan urutan parent, anggaran terpisah dan cakupan subtask langsung. Validasi nilai kolom sesuai tipe di workspace, tampilkan pratinjau dampak perubahan tipe dan tolak konversi yang menghilangkan data. Relasi memberi konteks urutan kerja. Hak perpindahan status mengikuti aturan transisi.

Kolom teks, angka dan tanggal membedakan tiga keadaan. Bila belum diisi, ikuti nilai terdekat dari leluhur. Bila sengaja dikosongkan, hentikan pencarian pada tingkat itu meski induk berubah. Bila diisi, gunakan nilai lokal termasuk angka 0. Tampilkan asal nilai. Aksi **Gunakan nilai induk** menghapus pilihan lokal dan memulihkan pewarisan.

### Bukti deployment

Riwayat dimulai saat integrasi GitHub aktif. Simpan bukti terverifikasi selama workspace aktif. Tampilkan awal cakupan dan tandai jeda sinkronisasi atau bukti yang hilang. Akses ke bukti mengikuti izin repo. Jangan menjanjikan cakupan sebelum aktivasi.

Indikator **Pernah berhasil** menghitung satu tautan branch satu kali bila sedikitnya satu revisi terkait memiliki bukti sukses untuk repo dan environment yang dipilih. Penyebut mencakup semua tautan yang terlihat setelah filter dan izin, termasuk yang belum memiliki PR. Code memakai cakupan workspace. Tab GitHub Story memakai tautan Story dan Subtask langsung. Dua tugas yang menautkan branch sama menyumbang dua baris.

Tampilkan revisi dan waktu sukses yang mendukung hitungan. Tampilkan kondisi terkini secara terpisah. Kegagalan berikutnya atau rollback tidak menghapus keberhasilan terdahulu. Merged, Done, dan kecocokan target PR saja tidak membuktikan sukses. Jangan menyimpulkan revisi yang sedang aktif dari angka historis.

Saat bukti pertama kali dikaitkan dengan rilis, pertahankan kelompok environment dan aturan yang berlaku saat rilis. Rincian menampilkan aturan tersebut. Menyimpan aturan baru tidak memindahkan sukses terdahulu. Untuk impor tanpa riwayat aturan, gunakan tujuan yang dibuktikan oleh deployment. Jika tujuan ambigu, tandai belum terverifikasi. Pencocokan pola saja tidak cukup.

Hanya Owner atau Admin yang berizin pada repo tersebut dapat memperbaiki klasifikasi historis yang salah. Catat pelaku, waktu, alasan, klasifikasi lama dan baru. Pertahankan bukti asli serta aturan saat rilis. Koreksi eksplisit harus didukung bukti dan dapat memperbarui ringkasan terkait. Mengubah aturan umum tetap tidak memindahkan riwayat.

Tandai riwayat yang tidak lengkap. Bila bukti tidak mencukupi, tampilkan "Belum terverifikasi" dan jangan tambahkan ke pembilang. Pertahankan keberhasilan yang dapat dibuktikan meskipun riwayat lain tidak lengkap. Percobaan berulang dan beberapa PR pada tautan yang sama tidak menambah jumlah tautan.

### Hak akses

Pengguna bekerja di browser desktop dan ponsel. Persona PM, koordinator, kontributor dan reviewer menjelaskan pekerjaan seseorang. Hak akses mengikuti keanggotaan aktif di workspace yang sedang dibuka. Owner, Admin dan Member dapat membandingkan beban rekan. Viewer melihat ringkasan tim dan tugas tanpa rincian beban individu.

| Tindakan di workspace aktif | Owner | Admin | Member | Viewer |
| --- | --- | --- | --- | --- |
| Baca tugas, dokumen, komentar dan kapasitas tim | Ya | Ya | Ya | Ya |
| Lihat beban per orang dan My work anggota lain | Ya | Ya | Ya | Tidak |
| Buat dan sunting pekerjaan, jadwal, relasi, lampiran, status dan komentar sendiri | Ya | Ya | Ya | Tidak |
| Isi dan revisi estimasi | Ya | Ya | Ya | Tidak |
| Buat, koreksi dan hapus log sendiri | Ya | Ya | Ya | Tidak |
| Buat, koreksi atau hapus log orang lain | Tidak | Tidak | Tidak | Tidak |
| Baca Daily notes pribadi | Sendiri | Sendiri | Sendiri | Tidak |
| Baca Code | Sesuai akses repo | Sesuai akses repo | Sesuai akses repo | Sesuai akses repo |
| Tautkan kode lokal pada repo yang boleh dilihat | Ya | Ya | Ya | Tidak |
| Koreksi klasifikasi historis pada repo yang diizinkan | Ya | Ya | Tidak | Tidak |
| Atur kalender, nama tingkat dan tipe kolom | Ya | Ya | Tidak | Tidak |
| Atur workflow, label, integrasi dan aturan | Ya | Ya | Tidak | Tidak |
| Undang, ubah peran dan cabut Member atau Viewer | Ya | Ya | Tidak | Tidak |
| Angkat, ubah atau cabut Admin dan Owner | Ya | Tidak | Tidak | Tidak |

- Viewing as hanya mengubah tampilan. Owner dan Admin dapat meminta koreksi lewat komentar. Setiap koreksi log mencatat pelaku, waktu dan selisih nilai tanpa membagikan Daily notes.
- Setiap akun mengatur profil dan sesinya sendiri. Pembuat workspace menjadi Owner. Tolak pencabutan atau penurunan Owner terakhir, termasuk bila dua pengelola mencoba bersamaan.
- Penerima undangan hanya dapat menerima undangan valid untuk identitasnya. Undangan tertunda, dicabut atau pengguna tanpa keanggotaan tidak mendapat akses isi workspace. Setelah pencabutan, hentikan akses termasuk lewat tautan langsung dan pertahankan atribusi riwayat.
- GitHub memasok metadata dari repo yang diizinkan. Koneksi pribadi tidak menambah izin workspace. Cabut tampilan metadata saat akses repo hilang. Perhitungan laporan mengikuti cakupan yang berhak dibaca pengguna.

### Retensi setelah anggota keluar

Wilayah penggunaan awal adalah Indonesia. Hentikan akses segera saat keanggotaan berakhir, termasuk saat akun ditutup. Pisahkan Daily notes dari tugas, tanggal, kontributor, jumlah md dan riwayat koreksi. Jangan salin isi pribadi ke Activity atau riwayat revisi. Hapus Daily notes milik anggota di workspace terkait 30 hari setelah keanggotaan itu berakhir. Aturan ini hanya berlaku pada catatan pribadi. Penghapusan catatan saja mempertahankan log dan atribusinya selama masih diperlukan untuk riwayat kerja yang sah, sehingga tidak mengubah Burned atau memulihkan proyeksi. Pengguna yang bergabung kembali tidak dapat memulihkan catatan yang telah dihapus.

Batas 30 hari merupakan kebijakan MVP. Sebelum memproses data nyata, tinjau dasar pemrosesan, jadwal retensi log dan atribusi, penutupan workspace serta pengecualian penghapusan sesuai konteks penggunaan di Indonesia. Catat setiap penyimpangan yang diwajibkan beserta alasannya. Lihat [rujukan peninjauan](../.factory/research/01.md#penutupan-pilar-01-pada-2026-12-31).

## Skenario penerimaan MVP

| Kasus | Hasil yang harus dapat diperiksa |
| --- | --- |
| 0 tugas atau filter tanpa hasil | Bedakan workspace baru dari hasil pencarian kosong. Tawarkan Add work sesuai izin atau Clear all. Tanpa log dan rencana, ruang bebas sama dengan kapasitas. |
| 1 entri disimpan dua kali | Untuk tugas, kontributor dan hari yang sama hanya ada satu nilai aktif. Simpan 0 pada log lama menghapus kontribusinya. Buka ulang setelah muat ulang untuk memeriksa hasil. |
| Koreksi bersamaan | Simpan pertama berlaku. Sesi kedua melihat nilai terbaru dan draf sendiri untuk meninjau ulang sebelum mencoba lagi. Catat pelaku, waktu dan nilai lama serta baru untuk log dan estimasi. |
| 100+ tugas dan judul panjang | Pencarian RB-104 tetap membuka tugas yang benar. Jumlah dan kapasitas mencakup semua hasil yang relevan meskipun hanya sebagian baris terlihat. Judul penuh bisa dibaca di detail. |
| Lembur dan presisi | Pada kuota bersih 1 md, Maya sudah mencatat 0,5 md di RB-111. Draf 1 md di RB-104 menampilkan 4 jam lembur, bisa disimpan atau dibatalkan. Nilai log 0 sampai 2 md per entri dengan langkah 0,05 md. Estimasi langsung nonnegatif dengan langkah 0,25 md. Jumlahkan alokasi tanpa pembulatan per hari. Tampilkan maksimal dua desimal. |
| Jadwal dan peran berubah | Pergantian assignee memindahkan rencana tersisa saja. Rentang terbalik ditolak. Perubahan nama status selesai mempertahankan makna selesai. Perpindahan terlarang ditolak dari Board maupun detail. |
| Data antar-workspace | Dua workspace memiliki RB-104. Pencarian, log, dokumen, tautan kode dan dashboard hanya memakai workspace aktif. Pencabutan saat menyunting menolak penyimpanan berikutnya. |
| Log milik orang lain | Saat Admin melihat My work Maya, Admin tidak dapat membaca Daily notes Maya atau menambah, mengubah maupun menghapus log atas namanya, termasuk dari Gantt dan Activity. |
| Libur dan cuti | Pada hari libur penuh dengan cuti setengah hari yang beririsan, kapasitas orang itu 0 md. Pada hari lain dengan kuota 0,5 md tanpa cuti, kapasitasnya 0,5 md. |
| Proyeksi digantikan log | Alokasi Maya 0,5 md untuk RB-104 kemarin tanpa log tampil sebagai proyeksi. Log mundur 0,25 md menghapus proyeksi itu dan menambah Burned 0,25 md pada periode terkait. |
| Kuota parsial | Bagi 1,5 md ke hari berkuota 1 dan 0,5 md. Hasilnya 1 dan 0,5 md. Pada hari kedua, aktual 0,75 md menghasilkan lembur 0,25 md atau 2 jam. Koreksi kuota ke nol membuat lembur 0,75 md tanpa mengubah aktual. |
| Jadwal tanpa kapasitas | Jika seluruh kuota nol, sisa 1,5 md muncul sebagai Belum teralokasi. Jika hanya satu hari berkuota 1 md, alokasikan 1,5 md ke hari itu dan tandai kelebihan 0,5 md. |
| Pemulihan proyeksi | Hapus log Maya pada kasus RB-104 di atas. Proyeksi kembali 0,5 md meski Julian mencatat waktu pada tugas dan tanggal yang sama. Koreksi alokasi Maya menjadi nol menghilangkan proyeksi. |
| Akses tim | Member dapat melihat My work rekan. Viewer tidak bisa membuka rincian itu lewat tautan langsung. Admin dapat mencabut Member tetapi tidak dapat mempromosikannya menjadi Admin. |
| Kolom turunan | Kosongkan tanggal turunan RB-104 lalu ubah tanggal Epic. Story tetap kosong sampai memilih Gunakan nilai induk. Angka lokal 0 tetap ditampilkan. |
| Anggota keluar | Akses berakhir seketika. Pada hari ke-30 setelah keanggotaan berakhir, Daily notes hilang jika tidak ada pengecualian hukum. Keanggotaan aktif di workspace lain tidak terpengaruh. Log yang masih disimpan tetap berkontribusi pada Burned dan tidak memicu proyeksi baru. |
| Estimasi direvisi | Member mengubah RB-104 dari 5 ke 5,25 md. Setelah simpan, Activity menunjukkan kedua nilai, pelaku dan waktu. Viewer tidak dapat merevisi. |
| Hierarki dan tipe | Ubah nama Story. RB-105 tetap anak RB-104. Konversi kolom berisi "January" ke angka menampilkan masalah sebelum simpan dan mempertahankan nilai asli. |
| Sukses lalu rollback | Setelah satu tautan berhasil di UAT lalu mengalami rollback, pembilang UAT tetap sama. Revisi dan waktu sukses dapat dibuka, kondisi terkini menunjukkan rollback. Bukti UAT tidak menambah Production. |
| Cakupan UAT | Untuk data contoh, UAT pada RB-104 memuat 2/3 tautan dan Code tanpa filter 3/5. PR #146 Merged yang masih Deploying tanpa bukti sukses terdahulu tidak menambah pembilang Production. Uji pemetaan tanpa menyimpan, lalu batalkan dan periksa hasil lama. |
| Perubahan aturan rilis | Simpan Prefix `release/` untuk Release. Sukses PR #142 pada `release/uat-q1` tetap di UAT dengan aturan lamanya. Pada data contoh UAT tetap 3/5. Rilis baru memakai aturan baru dan memerlukan bukti sendiri. |
| Riwayat dan koreksi | Tampilkan awal cakupan sejak aktivasi. Member tidak dapat mengubah klasifikasi PR #142. Koreksi oleh Admin yang memiliki akses repo menyisakan bukti asli, nilai lama dan baru, alasan, waktu dan pelaku. |
| Presisi alokasi | Bagi 1 md ke tiga hari berkuota sama. Tiap hari tampil 0,33 md. Total periode tetap 1 md. |
| Pengaturan tim | Owner dan Admin dapat membuka kalender serta hierarki dari Workspace settings. Member dan Viewer tidak dapat mengubahnya melalui tautan langsung. |
| GitHub tidak tersedia | Tampilkan waktu sinkronisasi terakhir dan penanda data usang bila masih berizin. Tanpa bukti, tampilkan belum terverifikasi. Percobaan ulang tidak menggandakan tautan atau bukti. |

Untuk memeriksa **mutu alur utama**, uji pada 1440 px dan 390 px tanpa gulir horizontal halaman. Timeline boleh bergulir di dalam area sendiri. Pengguna dapat mengubah tanggal dan status tanpa menyeret, termasuk dengan papan ketik. Saat simpan berlangsung, cegah pengiriman berulang. Saat gagal, pertahankan draf yang masih berizin dan tawarkan coba lagi.

### Target kinerja

Untuk workspace dengan 100 tugas atau lebih, ukur kedua alur secara terpisah pada desktop 1440 px dan ponsel 390 px. P95 berarti sedikitnya 95 persen pengamatan dalam tiap kelompok selesai dalam batas berikut.

| Alur | Mulai | Selesai | Batas P95 |
| --- | --- | --- | --- |
| Buka List | Pengguna memilih List | Daftar sudah menampilkan data dan tugas dapat dibuka | 2 detik |
| Simpan perubahan tugas atau log | Pengguna memilih simpan | Konfirmasi berhasil diterima dan nilai tersimpan terlihat | 1 detik |

Catat ukuran data, perangkat, kondisi jaringan, jumlah sampel dan kegagalan. Jangan hitung konfirmasi sementara sebagai keberhasilan. Angka di atas merupakan kriteria penerimaan. Pengukuran aktual dilakukan setelah aplikasi tersedia.

## Tindak lanjut teknis

- Uji batas akses saat seseorang keluar serta penghapusan Daily notes pada hari ke-30.
- Verifikasi sumber bukti tiap repo, kaitan revisi dengan beberapa PR dan cakupan impor historis. Pertahankan aturan saat rilis dan cegah penghitungan ganda.
- Finalisasi alamat rute dan uji izin akses langsung. Verifikasi koreksi kalender, pemulihan proyeksi dan riwayat koreksi klasifikasi rilis.
- Uji [target kinerja](#target-kinerja) untuk masing-masing alur dan ukuran layar.

Prototipe menyimulasikan riwayat kapasitas, akun, undangan dan GitHub. Skenario di atas adalah kriteria penerimaan produk. Lihat [batas demonstrasi](ARCHITECTURE.md) dan [bukti uji sebelumnya](QA.md).
