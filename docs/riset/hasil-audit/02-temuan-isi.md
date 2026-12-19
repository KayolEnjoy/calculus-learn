# 02 — Temuan isi dan perhitungan

[← 01 Ringkasan](01-ringkasan.md) · [03 Keterbacaan](03-keterbacaan-struktur.md) · [04 Lisensi](04-lisensi-provenans.md) · [05 Register](05-register-pdf.md) · [Inventaris CSV](inventaris-pdf.csv)

Halaman di bawah adalah nomor halaman PDF, bukan selalu nomor halaman cetak. Status **DIPERIKSA** berarti hal yang disebut telah dibandingkan dengan halaman yang dirender atau dihitung ulang; itu tidak berarti semua isi berkas telah dikoreksi.

## A. Kesalahan rumus, notasi, atau label yang terkonfirmasi

### [Dalil-l'Hospital.pdf](../../../Dalil-lHospital.pdf)

Seluruh tiga halaman ditinjau secara visual. Beberapa masalah cukup jelas untuk dilaporkan sebagai temuan:

| Halaman PDF | Bukti pada dokumen | Pembanding / dampak | Status |
|---|---|---|---|
| 1 | Lemma 3 menulis `f(x) = f(a) + f′(c)(x−c) + E(x)`. | Jika ekspansi dilakukan di sekitar `c` seperti yang ditunjukkan oleh suku `(x−c)` dan `f′(c)`, suku konstanta harus `f(c)`, bukan `f(a)`. | **DIPERIKSA** |
| 1 | Kalimat hipotesis menulis bahwa `f(x)` dan `g′(x)` mempunyai turunan di `c`. | Dalam konteks teorema yang membandingkan turunan `f` dan `g`, objek yang lazim dan konsisten adalah `f` dan `g`; menulis `g′` meminta turunan kedua. Periksa kesesuaian redaksi dengan naskah sumber. | **DIPERIKSA** |
| 1 | Pembuktian menuju Theorem 1 memakai rasio turunan pada suatu titik `c`, sementara pernyataan teorema menyatakan limit rasio turunan. | Langkah dari titik antara `c` ke limit tidak dinyatakan dengan jelas pada pembuktian yang diperiksa. Karena validitasnya bergantung pada hipotesis/argumen limit yang dimaksud penulis, ini tidak dinyatakan sebagai kesalahan bukti yang pasti. | **PERLU TINJAUAN AHLI** |
| 1 | Kalimat “Maka teorema atau aturan tersebut tidak dapat digunakan untuk …” berhenti setelah kata “untuk” pada halaman itu. | Kelanjutan objek kalimat tidak tampak pada halaman yang diperiksa. Perlu dibandingkan dengan berkas sumber untuk membedakan pemenggalan tata letak dari teks yang hilang. | **PERLU TINJAUAN AHLI** |
| 2 | Theorem 4 kembali menyebut `f(x)` dan `g′(x)` mempunyai turunan di `c`. | Sama seperti p. 1: notasi tersebut meminta turunan kedua `g` dan tidak selaras dengan rasio `f′/g′` pada aturan. | **DIPERIKSA** |
| 2 | Untuk `x→0+`, kalimat menyebut basis `x+1` menuju `0`. | `x+1→1`, sedangkan `cot x→+∞`. Pernyataan tentang basisnya salah. | **DIPERIKSA** |
| 2 | Langkah logaritma terbaca `ln y(x) = cot x ln(x+1) = (cos x)(ln x + 1)/sin x`. | Dari `cot x·ln(x+1)`, bentuk pembilang yang konsisten adalah `cos x·ln(x+1)`, bukan `cos x·(ln x+1)`. Perbedaan kurung mengubah ekspresi. | **DIPERIKSA** |
| 3 | Baris akhir menulis `e^{lim ln y(x)} = e^1 = 1`. | `e^1=e`, bukan `1`. Karena langkah tepat sebelumnya pada p. 3 menyatakan `lim ln y(x)=1`, hasil limit yang konsisten adalah `e`, bukan `1`. | **DIPERIKSA** |

### [Kalkulus 1 pertemuan 5.pdf](../../../Kalkulus%201%20pertemuan%205.pdf)

| Halaman PDF | Bukti pada dokumen | Pembanding / dampak | Status |
|---|---|---|---|
| 6 | Sumbu horizontal `x` diberi label “ordinat” dan sumbu vertikal `y` “absis”. | Istilah koordinat tertukar: sumbu horizontal adalah sumbu-`x`/absis; sumbu vertikal adalah sumbu-`y`/ordinat. | **DIPERIKSA** |
| 9 | Judul menyebut “Fungsi Surjektif”, sementara uraian mendefinisikan fungsi injektif dan diagram memasangkan 1→3, 2→6, 3→9, 4→12 dengan elemen kodomain lain yang tidak mendapat pasangan. | Definisi/diagram yang ditampilkan bukan contoh surjektif karena tidak semua elemen kodomain terpetakan; judul tidak sesuai dengan isi. | **DIPERIKSA** |
| 10 | Judul menyebut “Fungsi Injektif”; pada diagram, Danau Toba dan Keraton Yogya sama-sama dipetakan ke Yogyakarta. | Dua input berbeda mempunyai output yang sama, sehingga diagram bukan contoh fungsi injektif. Jika tiga kota yang tampak adalah seluruh kodomain, diagram justru mengenai onto/surjektif; label “injektif” tetap tidak sesuai. | **DIPERIKSA** |
| 14 | Syarat pada fungsi eksponensial ditulis `0 < x < 1` untuk basis `a`. | Syarat basis yang dimaksud adalah `0 < a < 1`; `x` merupakan variabel masukan. | **DIPERIKSA** |
| 19 | Notasi komposisi terbaca `(g ∘ x)(x)`. | Dalam konteks komposisi dua fungsi yang sedang dibahas, simbol fungsi di dalam komposisi seharusnya `f`, yakni `(g ∘ f)(x)`. | **DIPERIKSA** |
| 20 | Pada butir pertama latihan, pasangan aturan ditulis seperti `f(x) x²+1` dan `g(x) 2x−1`, tanpa tanda sama dengan pada baris tersebut. | Relasi fungsi tidak dituliskan lengkap; tanda `=` diperlukan agar aturan yang diberikan terbaca sebagai persamaan fungsi. | **DIPERIKSA** |

### [Conic Section.pdf](../../../Conic%20Section.pdf)

| Halaman PDF | Bukti pada dokumen | Pembanding / dampak | Status |
|---|---|---|---|
| 6 | Setelah menyimpulkan `y² = 4ax`, kalimat berikut menyatakan persamaan parabola dengan directrix `x=−a` dan focus `(a,0)` sebagai `y = 4ax`. | Kuadrat pada `y` hilang. Bentuk yang konsisten dengan kesimpulan tepat sebelumnya adalah `y² = 4ax`. | **DIPERIKSA** |

### [limit trigonometri.pdf](../../../limit%20trigonometri.pdf)

| Halaman PDF | Bukti pada dokumen | Pembanding / dampak | Status |
|---|---|---|---|
| 5 (halaman cetak 151) | Prosa berbunyi “But that plainly wrong.” | Secara gramatikal, kalimat memerlukan kata kerja bantu (“But that is plainly wrong.”). Ini kesalahan redaksional, bukan perubahan hasil kalkulus. | **DIPERIKSA** |
| 5 | Identitas tercetak sebagai `cos²(x) − 1 = −sin(x)`. | Identitas yang benar adalah `cos²(x) − 1 = −sin²(x)`. Pangkat dua pada sinus hilang. | **DIPERIKSA** |
| 5 | Pada satu baris “regroup”, limit di bawah tanda limit tertulis `x→1`; langkah berikutnya pada derivasi yang sama memakai `x→0`. | Untuk limit trigonometri yang sedang dihitung, baris “regroup” seharusnya konsisten memakai `x→0`. | **DIPERIKSA** |
| 5 | Label grafik tertulis `y = cos2(x)`. | Label yang sesuai dengan grafik/identitas di bagian itu adalah `y = cos²(x)`; superskrip dua tidak tampil sebagai superskrip. | **DIPERIKSA** |

### [Calculus-Review-1cnmf49.pdf](../../../Calculus-Review-1cnmf49.pdf) / [limit.pdf](../../../limit.pdf)

Kedua nama berkas menunjuk ke PDF identik (SHA-256 sama; lihat [inventaris](inventaris-pdf.csv)).

| Halaman PDF | Bukti pada dokumen | Pemeriksaan | Status |
|---|---|---|---|
| 33 | Kunci *4.6 Related Rates*, soal 6, memberi `91/12 ft/sec`. | Tangga 13 ft, alas `x=12`, sehingga tinggi `y=5`. Dari `x²+y²=169` dan `dy/dt=−7`, `dx/dt=−(y/x)(dy/dt)=35/12 ft/sec`. Jadi jawaban tercetak tidak cocok. | **DIPERIKSA** |
| 4 | Kunci memuat bagian `8(a)–(c)`, tetapi tidak ada soal nomor 8 pada halaman soal 1–3 yang diperiksa. | Ada jawaban tanpa butir soal yang terlihat pada bagian worksheet tersebut. Mungkin halaman soal terlewat dari kompilasi; audit tidak menetapkan asalnya. | **DIPERIKSA** |

## B. Perbedaan administrasi yang perlu diklarifikasi

Tiga dokumen kelas memuat distribusi bobot berbeda. Penjumlahan masing-masing versi mencapai 100%, tetapi dokumen-dokumen ini dapat berasal dari tahun/kelas/versi yang berbeda; laporan tidak memilih salah satunya sebagai kebijakan yang benar.

| Dokumen dan halaman PDF | Bobot yang tertulis | Status |
|---|---|---|
| [RPS_EL26A_Kalkulus_1.pdf, p. 2–4](../../../RPS_EL26A_Kalkulus_1.pdf#page=2) | Sepuluh entri penilaian masing-masing 4% (40% total), UTS 25%, UAS 35%; total terhitung 100%. | **DIPERIKSA** |
| [Aturan Class Calculus 26 A.pdf, p. 2](../../../Aturan%20Class%20Calculus%2026%20A.pdf#page=2) | Kehadiran 15%, kuis 5%, tugas 30%, UTS 20%, UAS 30%. | **DIPERIKSA** |
| [KALKULUS 1 pertemuan 1.pdf, p. 2](../../../KALKULUS%201%20pertemuan%201.pdf#page=2) | Tugas 30%; UTS 30% (kehadiran 5% + ujian 25%); UAS 40% (kehadiran 5% + ujian 35%). | **DIPERIKSA** |
| [RTM_EL26A_Kalkulus_1.pdf, p. 1](../../../RTM_EL26A_Kalkulus_1.pdf#page=1) | Tidak ada distribusi bobot yang tercantum pada halaman RTM yang diperiksa. | **DIPERIKSA** |

**Kesimpulan administratif:** bila semua dokumen dimaksudkan berlaku untuk kelas/kurikulum yang sama, pembobotannya tidak konsisten dan perlu ditetapkan oleh pemilik mata kuliah. **Status kandidat konflik: PERLU TINJAUAN AHLI.**

## C. Kandidat yang tidak dinyatakan sebagai kesalahan pasti

| Berkas / halaman | Pengamatan dan alasan kehati-hatian | Status |
|---|---|---|
| [kalkulus1 week 2.pdf, p. 11](../../../kalkulus1%20week%202.pdf#page=11) | Faktor tengah pada langkah bentuk polar tampak seperti `16.4`; tanda titik dapat berarti perkalian `16·4`, tetapi jika dibaca sebagai desimal tidak konsisten dengan `r⁴=(2√2)⁴=64`. Hasil akhir `−32−32√3 i` sesuai dengan bentuk polar dan faktor 64. Minta pemeriksaan naskah/slide sumber sebelum menyebutnya salah hitung. | **PERLU TINJAUAN AHLI** |
| [calc_trig_derivatives_integrals.pdf, p. 2](../../../calc_trig_derivatives_integrals.pdf#page=2) | Tabel memberi `∫ dx/(x√(x²−a²)) = (1/a) arcsec(x/a)`. Bentuk ini sesuai pada domain tertentu (misalnya `a>0, x>a`); domain dan konvensi cabang invers-sekan perlu dinyatakan agar berlaku jelas untuk seluruh domain real. Rumus tidak dinyatakan salah tanpa klarifikasi asumsi. | **PERLU TINJAUAN AHLI** |

## D. Cek pembanding tanpa temuan pada cakupan yang diuji

Daftar ini hanya menyatakan hasil pada soal/halaman yang benar-benar diperiksa; bukan jaminan untuk seluruh PDF.

- **DIPERIKSA — [2.4_chain_rule_practice_ws_1.pdf](../../../2.4_chain_rule_practice_ws_1.pdf):** turunan kunci tulisan tangan untuk soal 1–14 cocok dengan diferensiasi simbolik pada soal yang terbaca.
- **DIPERIKSA — [5-1-composition-of-functions.pdf](../../../5-1-composition-of-functions.pdf):** materi 8 halaman yang diperiksa tidak menghasilkan temuan isi.
- **DIPERIKSA SEBAGIAN — [differentiation-of-trig.pdf](../../../differentiation-of-trig.pdf):** Exercise 1 a–j serta contoh turunan `tan`, `cot`, `sec`, dan `csc` yang diperiksa cocok dengan diferensiasi simbolik.
- **DIPERIKSA SEBAGIAN — [Sistem Bilangan dan Bilangan Kompleks.pdf](../../../Sistem%20Bilangan%20dan%20Bilangan%20Kompleks.pdf):** akar pangkat tiga `−8i` pada p. 26 dan hasil kali/modulus/argumen `z₁,z₂` pada p. 27 konsisten dengan perhitungan ulang.
- **DIPERIKSA SEBAGIAN — [Conic Section.pdf](../../../Conic%20Section.pdf):** contoh fokus parabola, contoh hiperbola, eksentrisitas elips, serta baris rumus garis singgung yang diperiksa pada p. 10–14 konsisten.
- **DIPERIKSA SEBAGIAN — [limit trigonometri.pdf](../../../limit%20trigonometri.pdf):** jawaban kunci nomor ganjil 1–29 yang diperiksa cocok dengan kalkulasi; catatan salah cetak p. 5 tetap berlaku.
- **DIPERIKSA SEBAGIAN — [book calculus.pdf](../../../book%20calculus.pdf) dan [appcalc.pdf](../../../appcalc.pdf):** definisi/teorema ekstrem dan halaman terpilih yang dicatat di register konsisten dalam sampel; tidak dilakukan pembuktian menyeluruh atas kedua buku.
