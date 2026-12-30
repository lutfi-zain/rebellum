# Design system Rebellum

[Beranda](README.md) · [Referensi lengkap token dan komponen](docs/DESIGN-REFERENCE.md) · [Peta layar](docs/IA.md)

## 1. Tujuan visual

Rebellum menempatkan angka kapasitas, pekerjaan, dan bukti rilis pada satu ruang kerja. Pembaca harus bisa mengenali cakupan aktif sebelum menafsirkan angka. Judul dan pemilih periode mendahului ringkasan. Daftar tugas, rincian commit, serta aksi sekunder menyusul sesuai konteks.

Acuan desain berada di [System index](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=FPMzOvVFsK) dan [halaman Workspace](https://doop.lutfizain.my.id/c/mH5DS84HL6?page=yY6bfUSYtU). Komponen dasar berasal dari pustaka bersama dengan contoh commerce. Gunakan istilah Project, Story, dan md pada layar kerja. Contoh invoice menjelaskan visual komponen saja.

## 2. Warna dan kontras

[Palette, type & corners](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=phzsG8fAZm) · [Color roles & contrast](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=_-D4a1n0UA)

| Peran | Token | Penggunaan |
| --- | --- | --- |
| Halaman dan panel | `--color-ground`, `--color-surface` | Latar netral dan area kerja utama |
| Informasi | `--color-ink`, `--color-muted` | Konten penting dan metadata |
| Pemisah | `--color-line`, `--color-soft`, `--color-control` | Garis antarkelompok, pembatas halus, batas input |
| Aksi | `--color-primary`, `--color-inverse`, `--color-hover`, `--color-pressed` | Aksi utama, tab aktif, dan umpan balik pointer |
| Fokus | `--color-focus` | Garis fokus yang tetap terlihat pada komponen aktif |
| Ringkasan | `--color-lemon`, `--color-fog`, `--color-sage` | Pembeda kartu kapasitas dengan angka dan label eksplisit |
| Status | `--color-success` di atas `--color-positive`, `--color-info` di atas `--color-pending`, `--color-danger` di atas `--color-alert` | Berhasil, informasional, dan peringatan |
| Identitas | `--color-accent` | Aksen merek yang hemat |

Di Doop, tema awal adalah light. Atribut `data-doop-theme="dark"` mengaktifkan override tema pada akar atau subtree. Halaman 05 menyediakan contoh terang dan gelap. Pasangan frame aplikasi halaman 06 mendemonstrasikan desktop dan ponsel dalam tampilan terang. Belum ada bukti kesetaraan gelap untuk setiap layar kerja.

Papan 01.2 mencatat rasio ink/surface 16,35∶1 dan muted/surface 6,67∶1 untuk light. Pada dark angkanya 14,02∶1 dan 8,44∶1. Angka ini berlaku pada pasangan yang diukur. Periksa ulang teks kecil, grafik, elemen dengan opacity, dan status saat tema berubah.

## 3. Tipografi dan angka

| Pemakaian | Font dan bobot acuan | Ukuran dan ritme |
| --- | --- | --- |
| Display pada halaman contoh | Instrument Sans 500 | 64 px, tinggi baris 1,1, tracking −0,04 em |
| Judul halaman workspace | Instrument Sans 500 | 48 px desktop. Gunakan skala lebih kecil pada ponsel. |
| Nilai metrik | Instrument Sans 500 | 40 px, tinggi baris 1,1 |
| Judul panel | Instrument Sans 500 | 28 px pada contoh utama. Gunakan 20–24 px untuk area lebih rapat. |
| Isi dan penjelasan | IBM Plex Sans 400 | 16 px, tinggi baris 1,5. Tabel memakai 13–14 px. |
| Aksi | Instrument Sans atau IBM Plex Sans 500 | 14 px, tinggi baris sekitar 20 px |
| ID, SHA, branch, dan rasio | IBM Plex Mono 500 | 12–13 px. Gunakan angka tabular pada kolom numerik. |

Gunakan `--font-sans`, `--font-body`, dan `--font-mono`. Pertahankan bobot label antarstatus agar tab tidak bergeser. Tampilkan unit md atau h di dekat angka. Nama tugas boleh membungkus. Teks teknis yang panjang harus dapat dibaca ulang lewat detail atau salin.

## 4. Grid dan jarak

[Layout & motion](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=YDYPqtDdNg) menetapkan ritme 4 px. Gunakan 4–8 px dalam satu kelompok, 12–16 px antarkontrol, dan 20–32 px untuk pemisahan bagian. Margin desktop 48 px pada lebar 1440 px menyisakan 1344 px konten. Grid awal 12 kolom dengan gutter 16 px. Papan fondasi beralih ke 8 kolom pada 960 px dan 4 kolom pada 640 px. Margin ponsel 16 px menyisakan 358 px pada lebar 390 px.

Panel utama menampung toolbar dan isi yang dapat digulir. Sejajarkan nama tugas dengan atributnya. Gunakan ruang tambahan untuk daftar PR terbuka dan teks yang membungkus. Jangan menimpa baris di bawahnya.

## 5. Bentuk, kedalaman, dan lapisan

| Elemen | Radius acuan |
| --- | ---: |
| Inset kecil, checkbox | 4 px, 8 px |
| Field, toast | 12 px, 16 px |
| Panel, kartu utama | 24 px, 32 px |
| Kontrol kapsul | 999 px |

Untuk elemen bersarang, kurangi radius luar sebesar inset bila sudut mengikuti kurva yang sama. Contoh, radius luar 20 px dengan inset 8 px memberi radius dalam 12 px. Gunakan garis atau perbedaan permukaan untuk memisahkan baris. Papan fondasi memberi urutan z-index 100 untuk sticky heading, 200 menu, 300 dialog, dan 400 toast. Menu yang dibuka dari dialog harus berada di lapisan dialog agar dapat dipilih. Periksa urutan fokus bersamaan dengan lapisan visual.

## 6. Gerak dan interaksi

- Perpindahan tab, input keyboard, dan aksi berulang memberi hasil segera. Hover menggunakan perubahan warna selama 150 ms.
- Acuan masuk sheet adalah 220 ms dengan `cubic-bezier(.2, .8, .2, 1)`. Pada preferensi reduced motion, hilangkan transisi yang tidak diperlukan.
- Saat menggeser bar Gantt, jaga hubungan bar dan baris. Sediakan Dates pada detail untuk hasil yang sama tanpa drag.
- Perubahan filter, tester, dan tampilan kelompok tidak memerlukan animasi dekoratif. Hormati fokus saat komponen digambar ulang.

Durasi ini adalah pedoman desain. Implementasi tiap transisi dan seluruh fallback aksesibilitas belum diaudit satu per satu.

## 7. Komponen dan kontrak interaksi

[Galeri](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=A2h82WeB4x) · [Matriks state](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=bdePcymOGj) · [Anatomi](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=LELEKCzV7u) · [Ikon](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=q3xskjaFHF)

| Bagian | Komponen atau pola | Kontrak |
| --- | --- | --- |
| Navigasi | WorkspaceBar, Lockup, NavItem, Avatar | Pisahkan pemilih workspace, tujuan utama, dan akun. Pertahankan satu tujuan aktif. |
| Form | Button, IconButton, InputField, SearchField, Checkbox, Select | Label tetap terlihat. Satu aksi utama per keputusan. Ikon tunggal membutuhkan nama aksesibel. |
| Dashboard | Metric, Panel, grafik dan tabel | Cantumkan periode, unit, cakupan, dan arti setiap pola grafik. |
| Pekerjaan | WorkItem, ScheduleBar, BoardTask, Status | Pertahankan identitas RB dan status saat berpindah tampilan. Status memakai teks dan simbol. |
| Dialog detail | Header konteks, Overview, Relations, GitHub, Activity | Di desktop letakkan aktivitas di samping detail. Di ponsel gunakan Details dan Activity. |
| Rilis | Pemilih environment, ringkasan PR, detail commit, editor mapping | Gunakan tombol dengan keadaan terpilih dan disclosure yang bisa dibuka dengan keyboard. Hasil uji draf harus berubah saat mengetik. |
| Umpan balik | Toast, Skeleton, EmptyState, galat inline | Pertahankan draf yang gagal. Jelaskan tindakan pemulihan di tempat kesalahan terjadi. |

Beberapa pola workspace dirakit melalui JavaScript di dalam frame. Hanya master pada [inventaris Doop](docs/DESIGN-REFERENCE.md) yang memiliki ID komponen tersendiri. Contoh pemakaian instance pada canvas berikut memakai master yang sudah ada.

```html
<doop-use component="Button" tone="primary" state="rest" label="Save changes">
  <template slot="icon"></template>
</doop-use>
<doop-use component="WorkItem" ref="RB-104" title="Save a payment method"></doop-use>
```

## 8. Responsivitas dan aksesibilitas

- Layar workspace memakai ambang ponsel 720 px pada sejumlah handler. Ambang ini adalah keputusan implementasi di samping breakpoint fondasi. Muat ulang pada lebar tujuan untuk memeriksa perilaku yang dipilih saat inisialisasi.
- Pada Code desktop lebar, kolom Deployment memuat status environment. Pada ukuran ringkas, indikator berpindah ke bawah informasi branch. Di ponsel tabel menjadi kartu dan tombol View mengumpulkan pengaturan List atau Gantt.
- Targetkan kontrol setinggi 40 px desktop, 44 px untuk sentuhan, serta teks input 16 px pada ponsel. Periksa pembesaran dan nama panjang.
- Form perlu label persisten, fokus pada kesalahan pertama, dan pesan yang terhubung lewat `aria-describedby`. Gunakan `aria-invalid` pada kesalahan. Hasil tester memakai pengumuman sopan.
- Gunakan label teks untuk membedakan Pending, Deploying, No PR, dan Deployed. Periksa informasi yang sama dengan keyboard dan pembaca layar. Angka pada progress bar perlu tetap terlihat.
- Papan [Loading, feedback & recovery](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=Pr7ifnL7Pm) mengarahkan agar konfirmasi dapat dijeda dan galat tetap tersedia. Timer notifikasi prototipe belum membuktikan seluruh perilaku standar tersebut.

## 9. Panduan perubahan

1. Baca [Usage guidelines](https://doop.lutfizain.my.id/c/mH5DS84HL6?frame=ZZ5HcnxCSx), periksa master dan nama token, lalu cari contoh yang paling dekat di halaman 06.
2. Pertahankan prop dan slot komponen yang ada. Hindari menyalin nilai warna mentah atau mengubah master bersama hanya untuk memperbaiki satu konteks.
3. Tinjau keadaan normal, kosong, terlarang, gagal, dan setelah pembatalan. Uji desktop 1440 px, ponsel 390 px, dan satu ukuran menengah yang relevan.
4. Bila mengubah fungsi bersama, periksa kedua bentuk skrip dan semua pintu masuk pada [IA](docs/IA.md). Catat hasil dan keterbatasan di [QA](docs/QA.md).
