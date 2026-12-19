# 03 — Keterbacaan dan struktur dokumen

[01 Ringkasan](01-ringkasan.md) · [02 Temuan isi](02-temuan-isi.md) · **03 Keterbacaan** · [04 Lisensi](04-lisensi-provenans.md) · [05 Register](05-register-pdf.md) · [Inventaris CSV](inventaris-pdf.csv)

Bagian ini membedakan keterbacaan **oleh manusia pada halaman PDF** dari ekstraksi teks mesin. Halaman image-only tidak otomatis sulit dibaca manusia, tetapi isi matematika pada halaman itu tidak tersedia sebagai teks yang dapat dicari/disalin. Sebaliknya, ekstraksi teks yang keliru bukan bukti bahwa PDF visualnya salah.

## 1. Halaman image-only dan low-text

Dari [inventaris](inventaris-pdf.csv), ada 20 halaman image-only pada enam berkas. Sebanyak 39 halaman berkategori low-text; kategori ini bertumpang tindih dengan image-only dan tidak boleh dijumlahkan seolah-olah terpisah.

| Berkas | Image-only | Low-text | Catatan |
|---|---:|---:|---|
| [2.4_chain_rule_practice_ws_1.pdf](../../../2.4_chain_rule_practice_ws_1.pdf) | 4 | 4 | Seluruh lembar dan kunci berupa gambar/tulisan tangan; rumus dicek dengan render visual. **Status: DIPERIKSA** untuk soal 1–14 dan kuncinya. |
| [Aturan Class Calculus 26 A.pdf](../../../Aturan%20Class%20Calculus%2026%20A.pdf) | 1 | 1 | Halaman 1 tidak memiliki teks ekstraksi; aturan kelas/bobot terbaca pada halaman 2. **Status: DIPERIKSA SEBAGIAN.** |
| [KALKULUS 1 pertemuan 1.pdf](../../../KALKULUS%201%20pertemuan%201.pdf) | 1 | 1 | Satu halaman gambar; aturan/bobot pada halaman 2 memiliki teks. **Status: DIPERIKSA SEBAGIAN.** |
| [KALKULUS 1 pertemuan 4.pdf](../../../KALKULUS%201%20pertemuan%204.pdf) | 5 | 5 | Beberapa slide hanya gambar; formula harus dibaca dari render. **Status: DIPERIKSA SEBAGIAN.** |
| [Kalkulus 1 pertemuan 5.pdf](../../../Kalkulus%201%20pertemuan%205.pdf) | 8 | 8 | Lebih dari sepertiga deck berupa halaman gambar; pemeriksaan selektif pada p. 6, 9–10, 14, 19–20. **Status: DIPERIKSA SEBAGIAN.** |
| [kalkulus1 week 2.pdf](../../../kalkulus1%20week%202.pdf) | 1 | 1 | Diagram/soal pada halaman gambar perlu diperiksa visual. **Status: DIPERIKSA SEBAGIAN.** |
| [book calculus.pdf](../../../book%20calculus.pdf) | 0 | 1 | Satu halaman low-text; sampel isi di halaman lain. **Status: DIPERIKSA SEBAGIAN.** |
| [math-deep.pdf](../../../math-deep.pdf) | 0 | 12 | Dua belas halaman low-text pada buku panjang; tidak dibaca satu per satu dalam audit ini. **Status untuk halaman tersebut: BELUM DIBUKA.** |
| [mml-book.pdf](../../../mml-book.pdf) | 0 | 6 | Enam halaman low-text; sampel lain saja yang diperiksa. **Status untuk halaman tersebut: BELUM DIBUKA.** |

## 2. Simbol matematika dan batas ekstraksi teks

| Berkas / halaman | Bukti dan implikasi | Status |
|---|---|---|
| [Bilangan.pdf, p. 4](../../../Bilangan.pdf#page=4) | Ekstraksi teks membuat `n ≠ 0` tampak seperti `n = 0`. Pada render visual, tanda yang dimaksud adalah “tidak sama dengan” (`≠`). Ini kegagalan pembacaan teks mesin, bukan kesalahan pada salinan visual. | **DIPERIKSA** |
| [calc_trig_derivatives_integrals.pdf, p. 1–2](../../../calc_trig_derivatives_integrals.pdf) | Sejumlah tanda minus pada tabel turunan/integral sangat tipis atau tidak tampak jelas pada render. Pemeriksaan piksel berbasis sampel menemukan 56/62 kandidat tanda pada p. 1 dan 11/18 pada p. 2; hitungan ini indikator keterlihatan, bukan ukuran aksesibilitas baku. Identitas yang dapat dibaca tetap dicocokkan dengan diferensiasi/integrasi simbolik, tetapi tanda yang tidak jelas perlu dibandingkan dengan sumber asli sebelum dipakai ulang. | **PERLU TINJAUAN AHLI** |
| [Dalil-l'Hospital.pdf, p. 1](../../../Dalil-lHospital.pdf#page=1) | Kalimat berakhir dengan “tidak dapat digunakan untuk …” pada halaman yang diperiksa. Belum dapat dipastikan dari PDF ini apakah kelanjutan terpotong oleh tata letak atau teks memang hilang. Rincian ada di [02](02-temuan-isi.md). | **PERLU TINJAUAN AHLI** |
| [2.4_chain_rule_practice_ws_1.pdf, p. 1–4](../../../2.4_chain_rule_practice_ws_1.pdf) | Header berbunyi “In Exercises 7–34”, sementara lembar yang tampak bernomor 1–14 dan kuncinya juga 1–14. Mungkin header berasal dari soal sumber yang lebih besar; pada worksheet ini penomoran tidak cocok. | **DIPERIKSA** |
| [Calculus-Review-1cnmf49.pdf, p. 4](../../../Calculus-Review-1cnmf49.pdf#page=4) | Kunci menampilkan nomor 8(a)–(c), tetapi soal 8 tidak muncul pada halaman soal 1–3 yang diperiksa. Ini dapat menandakan halaman soal yang hilang pada kompilasi; lihat [02](02-temuan-isi.md). | **DIPERIKSA** |
| [worksheet diferensial.pdf, p. 1–21](../../../worksheet%20diferensial.pdf) | Nama berkas menyebut “diferensial”, tetapi isi teridentifikasi sebagai latihan *Differential Equations* CIE A-Level P3 9709 (2020–2023), dengan marking scheme di halaman PDF 9–21. Ini berisiko menyesatkan pencarian/klasifikasi berkas; tidak berarti isi soal salah. | **DIPERIKSA SEBAGIAN** |
| [KALKULUS 1 pertemuan 4.pdf, p. 11](../../../KALKULUS%201%20pertemuan%204.pdf#page=11) | Langkah melengkapi kuadrat menyebut `[-8:2]²`; untuk keterbacaan dan menghindari ambiguitas, tulis `(-8/2)² = 16`. Perhitungan parabola yang ditampilkan menghasilkan puncak `(-7,4)` dan bentuk kuadrat yang benar. | **DIPERIKSA** |
| [KALKULUS 1 pertemuan 4.pdf, p. 11](../../../KALKULUS%201%20pertemuan%204.pdf#page=11) | Slide memakai istilah “titik pusat” untuk parabola. Istilah geometri yang biasa dipakai untuk titik tersebut adalah “titik puncak”; konteks pembelajaran/pilihan istilah perlu dikonfirmasi oleh pengajar. | **PERLU TINJAUAN AHLI** |
| [RPS_EL26A_Kalkulus_1.pdf, p. 1–3](../../../RPS_EL26A_Kalkulus_1.pdf) | Ada salah eja yang terlihat, misalnya `S.Riqdoh`, `Compaby`, `Kreysszig`, `EXCELL`, `demontrasi/demosntrasi`, dan `esay`. Bentuk baku yang dimaksud tampaknya `Rigdon`, `Company`, `Kreyszig`, `Excel`, `demonstrasi`, dan `esai`. | **DIPERIKSA** |

## 3. Pemeriksaan yang belum dilakukan

| Kandidat pemeriksaan | Ruang lingkup yang belum disentuh | Status |
|---|---|---|
| Aksesibilitas struktural PDF | Belum dilakukan audit tag PDF, urutan baca untuk pembaca layar, teks alternatif gambar, navigasi keyboard, atau pengujian dengan screen reader pada semua 26 PDF. | **BELUM DIBUKA** |
| Pemeriksaan visual menyeluruh | Belum dilakukan inspeksi manual halaman demi halaman atas semua 4.468 halaman untuk kontras, pemotongan, ukuran huruf, resolusi, dan keterbacaan seluruh persamaan. | **BELUM DIBUKA** |
| Validasi OCR/ekstraksi seluruh berkas | Belum dibandingkan setiap karakter hasil ekstraksi dengan render halaman; contoh `≠` pada *Bilangan.pdf* menunjukkan mengapa teks hasil ekstraksi tidak boleh dijadikan bukti tunggal. | **BELUM DIBUKA** |

Untuk status isi, perhitungan, dan lingkup per berkas, lihat [02 — Temuan isi](02-temuan-isi.md) dan [05 — Register](05-register-pdf.md).
