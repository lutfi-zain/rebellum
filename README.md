# Rebellum

Rebellum membantu tim proyek menjawab tiga pertanyaan. Berapa kapasitas yang masih bisa dijanjikan? Pekerjaan apa yang perlu ditangani hari ini? Perubahan kode mana yang sudah sampai ke lingkungan tujuan?

**[Buka Dashboard](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=A3dwV1wcam)** · [Coba di ponsel](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=suSXr9LiDx) · [Lihat canvas Doop](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU)

Repo ini berisi dokumentasi prototipe interaktif per **30 Desember 2026**. Aplikasi contoh berjalan di Doop. Tidak ada server, paket aplikasi, atau langkah instalasi lokal di repo ini. Gunakan data rekaan. Muat ulang frame untuk mengembalikan data awal. Membuka tautan frame lain juga memulai sesi sendiri.

**Pilar 01 selesai pada 31 Desember 2026 [LOCKED].** Untuk 18 keputusan MVP, gunakan [PRD](docs/PRD.md#keputusan-pilar-01), [peta rute produk](docs/IA.md#peta-rute-produk) dan [glosarium](GLOSSARY.md).

**Pilar 02 selesai pada 31 Desember 2026 [LOCKED].** Design system v2.0 (139 token, 40 master, 36 pemeriksaan WCAG 2.2 AA, 6 frame paritas Light/Dark Workspace) diselaraskan dari SOT [06 · Rebellum / Workspace](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU). Gunakan [DESIGN.md](DESIGN.md), [referensi token dan komponen](docs/DESIGN-REFERENCE.md), serta [log riset Pilar 02](.factory/research/02.md). Panduan demo menjelaskan perilaku prototipe sebelumnya.

## Coba dalam lima menit

1. **Lihat kapasitas.** Buka Dashboard → Team capacity untuk periode Jul 2026 – Jun 2027. Empat anggota memiliki 1.044 md. Setelah 361 md terpakai dan 20 md direncanakan, tersisa **663 md**. Satu man-day (md) setara dengan delapan jam.
2. **Telusuri pekerjaan.** Di List, cari `RB-104` dan buka **Save a payment method**. Periksa estimasi 5 md, aktual 1,5 md, dan dua subtask. Di Overview, buka `checkout-flow.md` lalu kembali ke tugas.
3. **Periksa rilis.** Di tab GitHub pilih **UAT**. Dua dari tiga branch sudah terdeploy. Buka PR pada `feat/tokenize` untuk melihat mengapa branch dari RB-105 masih menunggu.
4. **Bandingkan dengan seluruh tim.** Buka **Open Code view →** lalu pilih **UAT**. Dengan filter kosong, tiga dari lima branch sudah terdeploy. Perbedaan angka berasal dari cakupan daftar.
5. **Uji aturan.** Klik **Environment rules** dan masukkan `release/uat-q1` di **Test target branch**. Hasil awalnya UAT melalui Contains. Pilih **Cancel** untuk keluar tanpa mengubah aturan.

## Pilih panduan

| Kebutuhan | Bacaan |
| --- | --- |
| Memahami tujuan, peran, cakupan MVP dan kriteria penerimaan | [Spesifikasi produk](docs/PRD.md) |
| Membuka layar tertentu atau mengikuti alur antarlayar | [Peta navigasi dan 28 frame](docs/IA.md) |
| Mengelola pekerjaan, jadwal, dokumen, dan waktu harian | [Panduan pengguna](docs/USER-GUIDE.md) |
| Menelusuri angka dashboard sampai ke entri waktu | [Kapasitas dan perhitungan](docs/CAPACITY.md) |
| Mengelola anggota, workflow, GitHub App, dan profil | [Pengaturan workspace dan akun](docs/SETTINGS.md) |
| Menautkan commit, memahami status PR, dan mengatur environment | [GitHub dan deployment](docs/GITHUB.md) |
| Menerapkan gaya visual dan kontrak interaksi | [Design system](DESIGN.md) · [Token dan komponen Doop](docs/DESIGN-REFERENCE.md) |
| Memahami struktur data dan menyiapkan implementasi | [Catatan teknis](docs/ARCHITECTURE.md) |
| Mengulang pengujian atau meninjau batas verifikasi | [Skenario dan bukti pengujian](docs/QA.md) |

## Batas penggunaan

Undangan, akun, PR, commit, deployment, dan riwayat kapasitas memakai data simulasi. Tombol salin dapat menulis ke clipboard dan tautan eksternal dapat membuka situs lain. Jangan masukkan kredensial, isi repo privat, atau data anggota sungguhan.

Dokumentasi memakai label Inggris persis seperti yang terlihat di UI dan koma desimal dalam penjelasan Indonesia. `1.5 md` di UI berarti 1,5 md. Jika perilaku berubah, perbarui panduan fitur dan skenario uji yang sesuai. Perubahan frame atau token juga perlu dicatat di [peta layar](docs/IA.md) atau [referensi desain](docs/DESIGN-REFERENCE.md).
