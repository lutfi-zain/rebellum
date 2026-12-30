# Kapasitas, estimasi, dan catatan harian

[Beranda](../README.md) · [Team capacity](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=A3dwV1wcam) · [My work](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=Re077bhwk2)

## Baca angka dari kiri ke kanan

Untuk tim Product team pada 1 Juli 2026 sampai 30 Juni 2027, prototipe menampilkan angka awal berikut. Tanggal hari ini dikunci ke **30 Desember 2026**.

| Kartu | Nilai | Cara menghitung |
| --- | ---: | --- |
| Capacity | 1.044 md | 261 hari Senin–Jumat × 4 orang |
| Burned | 361 md | 354 md riwayat simulasi + 7 md log contoh dalam periode |
| Planned | 20 md | Sisa estimasi pekerjaan terbuka yang dialokasikan ke hari dalam periode |
| Free to plan | 663 md | 1.044 − 361 − 20 |
| Sisa sebelum rencana | 683 md | 1.044 − 361. Angka ini masih mencakup 20 md yang sudah direncanakan. |

Jika hasil akhir negatif, kartu berubah menjadi **Over capacity** dan menampilkan besar kekurangan. Contoh, tambahan 670 md sepenuhnya di dalam periode, tanpa perubahan lain, menghasilkan kelebihan 7 md.

### Pilih cakupan

- Buka pilihan periode. Preset mencakup Jul 2026 – Jun 2027, Full year 2026, Last year (2025), Next year (2027), dan Dec 2026. Rentang khusus mencakup tanggal mulai dan akhir. Laporan menghitung paling banyak 24 bulan.
- **Customize → Capacity scope** memilih Entire team atau satu orang. Pilih minimal satu widget dari Capacity totals, Monthly capacity, Project allocation, dan Team workload. Gunakan **Save dashboard** atau **Restore defaults**.
- Grafik bulanan menunjukkan bagian terpakai dan terencana. **By project** membandingkan alokasi proyek. **Team workload** memisahkan beban dan ruang tersisa per orang. Gunakan **Open Gantt** untuk melihat jadwal.
- Peringatan editor memakai sisa **seluruh tim** pada periode aktif, sekalipun dashboard sedang menampilkan satu orang. Nilai yang dibandingkan adalah perubahan estimasi terhadap estimasi sebelumnya. Pembagian per hari pada laporan bisa menghasilkan angka berbeda ketika jadwal melintasi batas periode.

## Dari tugas ke laporan

```text
actual(item)    = jumlah semua md log item
remaining(item) = 0 jika status berada pada tahap selesai
                  max(0, estimate − actual) untuk status lainnya

burned(period)  = riwayat contoh + jumlah log dengan tanggal di dalam periode
planned(period) = jumlah bagian remaining yang jatuh di dalam periode
free(period)    = capacity − burned − planned
```

1. **Hitung aktual** untuk setiap Story dan Subtask secara terpisah. Aktual item memakai seluruh tanggal, sedangkan Burned dibatasi periode. Log masuk ke kontributor yang dipilih meski assignee berbeda.
2. **Tentukan hari rencana.** Mulai pada tanggal yang lebih akhir antara tanggal mulai dan hari ini. Jika tanggal akhir sudah lewat, gunakan hari awal perhitungan sebagai akhir. Ambil hari Senin–Jumat di rentang itu. Jika tidak ada, algoritme contoh menggunakan hari awal sebagai satu slot.
3. **Bagi rata** sisa estimasi ke hari rencana. Jumlahkan hanya slot yang masuk periode. Rencana dibebankan ke assignee. Tanggal akhir ikut dihitung.
4. **Agregasikan** ke bulan, orang, dan Project teratas. Item pada posisi status keempat dianggap selesai sekalipun namanya diubah. Blocked masih membawa sisa estimasi.
5. **Hitung kapasitas** dari hari kerja setiap orang. Libur nasional, cuti, jadwal paruh waktu, dan penyesuaian berdasarkan zona waktu belum mengurangi nilai. Jam konversi tetap 8 per md.

Riwayat sebelum Desember 2026 dimodelkan per bulan dan orang, lalu dibagi ke dua proyek contoh. Angka tersebut tidak mempunyai entri harian yang bisa dibuka satu per satu. Karena generator memakai jumlah hari dalam rentang terpilih, dua potongan periode historis tidak dijamin menghasilkan total yang sama dengan periode penuh.

### Rekonsiliasi delapan tugas contoh

| Item | Estimate | Actual | Remaining |
| --- | ---: | ---: | ---: |
| RB-103 · Card validation | 2 | 2 | 0 |
| RB-104 · Save a payment method | 5 | 1,5 | 3,5 |
| RB-105 · Tokenize saved cards | 3 | 1 | 2 |
| RB-106 · Review error states | 2 | 0 | 2 |
| RB-107 · Guest checkout | 4 | 0 | 4 |
| RB-110 · Revenue breakdown | 4 | 2 | 2 |
| RB-111 · Verify date ranges | 3 | 0,5 | 2,5 |
| RB-112 · Export monthly CSV | 4 | 0 | 4 |
| **Jumlah, md** | **27** | **7** | **20** |

**Mengapa menambah aktual bisa membiarkan Free to plan tetap?** Catat 0,5 md lagi pada RB-104 pada 30 Desember. Aktual menjadi 2 md dan remaining menjadi 3 md. Pada periode awal, Burned naik ke 361,5 md dan Planned turun ke 19,5 md. Free to plan tetap 663 md. Jika aktual sudah melewati estimasi, tidak ada lagi sisa yang bisa berkurang. Tambahan aktual kemudian mengurangi ruang bebas.

## Catatan harian

Buka lewat sel hari di Gantt, tombol Log pada My work, atau **Log time** di detail. Kunci entri adalah kombinasi **item + kontributor + tanggal**. Membuka kombinasi yang sama memuat nilai lama. Mengubah tanggal atau kontributor memilih kombinasi lain. Catatan awal tidak otomatis berpindah.

| Besaran | Aturan |
| --- | --- |
| Hari standar | 1 md = 8 jam. 0,5 md = 4 jam. 0,25 md = 2 jam. |
| Nilai entri | Kontrol mendukung 0–2 md. Tombol panah kiri dan kanan mengubah 0,05 md atau 24 menit. |
| Total hari | Jumlah log tugas lain untuk orang dan hari yang sama + nilai baru. Nilai lama pada tugas yang diedit diganti. |
| Lembur | `max(0, total hari − 1)`. Batas 2 md berlaku pada satu entri. Skala visual berhenti di 2 md. |
| Hapus | **Delete log** atau simpan 0 pada entri lama. Ikon hapus juga ada di Activity dan log hari ini di My work. Tidak ada Undo. |
| Catatan | Daily notes dapat menyimpan alasan koreksi atau ringkasan pekerjaan. Masukkan catatan setelah memilih orang dan tanggal. |

**Contoh lembur.** [Daily limit](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=JhbyI-BgFe) membuka RB-104 dengan draf 1 md untuk Maya. Ia telah mencatat 0,5 md pada RB-111. Sebelum disimpan, total yang diproyeksikan adalah 1,5 md dan lembur 0,5 md atau 4 jam. Turunkan draf ke 0,5 md untuk menghilangkan peringatan. Cancel tidak menambah log.

**Contoh koreksi.** [Daily log](https://doop.lutfizain.my.id/c/mH5DS84HL6/proto?frame=wgl9opQ00k) membuka 0,5 md tanggal 29 Desember pada RB-104. Hapus entri untuk menurunkan aktual dari 1,5 md ke 1 md. Sisa estimasi naik dari 3,5 ke 4 md dengan status awal In progress.

## My work dan Team capacity

**Viewing as** memilih orang dalam data contoh. Tugas harus ditugaskan kepada orang tersebut dan bersinggungan dengan periode. Jika hari ini termasuk dalam periode, Today memuat tugas terbuka yang sudah dimulai, termasuk yang terlambat. Upcoming memuat tugas terbuka yang belum dimulai. Done memuat yang selesai. Bila periode tidak mencakup hari ini, tab Active dan ringkasan periode menggantikan fokus harian.

**Remaining est.** di My work menjumlahkan seluruh sisa tugas terbuka yang bersinggungan dengan periode. **Planned** pada Team capacity hanya mengambil bagian alokasi yang jatuh dalam periode. Komponen lain menampilkan log, branch dari pekerjaan terbuka, dependensi, dan komentar rekan. Daftar komentar tersebut belum mengenali mention secara khusus.
