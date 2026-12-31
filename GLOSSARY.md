# Bahasa kerja Rebellum

[Research log](.factory/research/01.md) | [Keputusan Pilar 01](docs/PRD.md#keputusan-pilar-01) | [Peta layar](docs/IA.md)

## Orang dan pekerjaan

**Workspace** adalah ruang kerja yang mengelompokkan anggota, aturan kerja, proyek dan koneksi tim. Hindari menyebutnya Project.

**Keanggotaan** adalah hubungan satu akun dengan satu **Workspace**. Owner, Admin, Member dan Viewer adalah peran akses di ruang itu.

**Owner** adalah pemegang kepemilikan **Workspace**. Selalu ada sedikitnya satu Owner. Hindari memakai Owner untuk penanggung jawab tugas.

**Work item** adalah satu pekerjaan dengan identitas seperti RB-104. Project menampung Epic, Epic menampung Story, dan Story dapat memiliki Subtask.

**Tingkat hierarki** adalah kedudukan sebuah **Work item** dalam empat tingkat tetap. Nama tampilan dapat berbeda per **Workspace** tanpa mengubah hubungan induk dan anak.

**Kolom tambahan** adalah atribut pekerjaan bertipe teks, angka atau tanggal. Nilai setempat mengesampingkan nilai yang diwarisi dari induk.

**Kosong eksplisit** adalah pilihan mengosongkan **Kolom tambahan** sehingga nilai dari leluhur tidak berlaku. Kolom yang belum diisi tetap mewarisi nilai terdekat, sedangkan angka nol adalah nilai lokal yang sah.

**Tugas** adalah Story atau Subtask yang memiliki usaha sendiri. Pekerjaan anak tidak otomatis menjadi bagian dari estimasi langsung induknya.

**Assignee** adalah orang yang menerima alokasi rencana sebuah **Tugas**.

**Kontributor** adalah orang yang usahanya dicatat dalam **Log harian**. Pergantian **Assignee** tidak memindahkan usaha yang sudah dicatat.

**Tim penyunting** mencakup Owner, Admin dan Member yang berhak mengubah estimasi. Hak itu tidak memberi izin menyunting **Log harian** orang lain.

**Tim terbuka** berarti **Tim penyunting** dapat melihat beban dan My work rekan tanpa memperoleh akses ke catatan pribadi mereka. Admin dapat mengelola Member dan Viewer, sedangkan hak mengelola Admin dan Owner berada pada **Owner**.

**Revisi estimasi** adalah perubahan anggaran usaha langsung sebuah **Tugas**. Riwayatnya mencakup nilai sebelum dan sesudah, orang yang mengubah serta waktu perubahan.

**Transisi** adalah perpindahan yang diizinkan dari satu status pekerjaan ke status lain. Relasi Blocked by menyatakan hambatan dan tidak mengubah status menjadi Blocked.

## Kapasitas

**Man-day (md)** adalah satuan usaha setara delapan jam. Dua orang yang masing-masing bekerja empat jam menghasilkan total 1 md.

**Nilai tampilan md** adalah jumlah usaha yang dibulatkan saat ditampilkan hingga maksimal dua desimal. Total selalu dihitung dari nilai penuh.

**Log harian** adalah jumlah usaha untuk satu **Tugas**, satu **Kontributor** dan satu tanggal kerja. Hanya kontributor itu yang dapat membuat, mengoreksi atau menghapus log dan membaca catatan pribadinya.

**Daily notes** adalah catatan pribadi kontributor yang menyertai **Log harian**. Masa simpannya berakhir 30 hari setelah **Keanggotaan** di workspace terkait berakhir. Penghapusan catatan saja tidak mengubah jumlah usaha.

**Lembur** adalah selisih positif total aktual harian seseorang terhadap **Kuota bersih** pada tanggal itu. Jika kuotanya nol, seluruh usaha aktual hari tersebut dihitung sebagai lembur.

**Aktual (Actual)** adalah jumlah seluruh **Log harian** sebuah tugas sepanjang waktu.

**Sisa estimasi (Remaining)** adalah estimasi langsung dikurangi **Aktual**, paling rendah nol. Tugas selesai bersisa nol, sedangkan tugas Blocked masih membawa sisa.

**Kuota harian** adalah jumlah md yang tersedia bagi seseorang sebelum pengurangan libur tim dan cuti yang disetujui. Kuota dapat mencakup sebagian hari.

**Kuota bersih** adalah **Kuota harian** setelah memperhitungkan libur tim dan cuti yang disetujui, paling rendah nol. Waktu yang beririsan mengurangi kuota sekali saja.

**Kapasitas (Capacity)** adalah jumlah **Kuota bersih** orang yang dipilih dalam periode laporan.

**Alokasi harian** adalah bagian usaha sebuah **Tugas** yang direncanakan untuk seorang **Assignee** pada tanggal tertentu. Besarnya sebanding dengan **Kuota bersih** hari itu terhadap total kuota dalam sisa jadwal.

**Belum teralokasi** adalah sisa usaha yang tidak mendapat slot karena seluruh kuota dalam sisa jadwal nol. Usaha ini tetap terlihat terpisah dari **Terencana (Planned)**.

**Proyeksi** adalah alokasi positif hari yang telah lewat tanpa **Log harian** untuk tugas, orang dan tanggal yang sama. Proyeksi hilang ketika log itu masuk dan kembali saat log dihapus jika alokasi historis setelah koreksi masih positif.

**Terpakai (Burned)** adalah usaha aktual yang tanggal kerjanya masuk periode dan cakupan kontributor terpilih.

**Terencana (Planned)** adalah bagian **Sisa estimasi** yang dialokasikan ke **Assignee** dalam periode. Remaining est. di My work menghitung seluruh sisa tugas yang bersinggungan dengan periode.

**Free to plan** adalah **Kapasitas** setelah dikurangi **Terpakai** dan **Terencana**. Proyeksi tidak mengurangi angka ini.

**Over capacity** adalah kekurangan kapasitas sebesar nilai mutlak **Free to plan** yang negatif.

## Kode dan rilis

**Issue key** adalah penanda pekerjaan seperti RB-104 di dalam **Workspace**. Penyebutan kunci pada judul commit dapat menghubungkan commit ke tugas.

**Tautan branch** menghubungkan satu **Tugas** dengan satu branch pada sebuah repo. Dua tugas yang menautkan branch sama menghasilkan dua baris dalam hitungan Code.

**Pull request (PR)** adalah usulan penggabungan perubahan ke branch tujuan. Merged menjelaskan hasil penggabungan.

**Environment** adalah lingkungan tujuan seperti UAT. Aturan pemetaan mengelompokkan PR berdasarkan branch tujuan. Unmapped berarti tidak ada aturan yang cocok.

**Deployment** adalah upaya menerapkan revisi tertentu ke satu **Environment**. Deployed membutuhkan bukti keberhasilan tersendiri, terpisah dari status Done atau Merged.

**Pernah berhasil** berarti setidaknya satu revisi terkait **Tautan branch** memiliki bukti sukses di **Environment** yang dipilih. Tiap tautan dihitung sekali di lingkungan itu, termasuk bila percobaan berikutnya gagal atau terjadi rollback.

**Aturan saat rilis** adalah aturan yang menentukan kelompok **Environment** pada saat rilis tersebut. Perubahan aturan berikutnya tidak memindahkan keberhasilan yang sudah tercatat.

**Cakupan riwayat rilis** dimulai saat integrasi GitHub aktif. Rebellum mempertahankan bukti yang tersedia selama **Workspace** aktif dan menandai periode dengan bukti tidak lengkap.

**Koreksi klasifikasi** adalah pembetulan kelompok **Environment** berdasarkan bukti oleh Owner atau Admin yang memiliki akses repo. Riwayat pembetulan mencatat pelaku, waktu, alasan serta kelompok sebelum dan sesudah perubahan, dengan bukti asli tetap utuh.

**Kondisi terkini** adalah keadaan terbaru yang dapat diverifikasi untuk tautan dan lingkungan terkait. Keberhasilan historis saja tidak menunjukkan revisi yang sedang aktif.

**Belum terverifikasi** berarti bukti yang tersedia belum cukup untuk memastikan hasil. Riwayat yang tidak lengkap dapat menyisakan keberhasilan yang belum diketahui.
