# 01 — Ringkasan audit PDF kalkulus

**Tanggal dokumentasi:** 19 Desember 2026

**Cakupan:** 26 berkas PDF di direktori root repositori.

**Sifat audit:** pemeriksaan berbasis bukti pada halaman/sampel yang disebutkan; bukan proofreading menyeluruh, penetapan kebijakan akademik, atau pendapat hukum.

## Navigasi laporan

- **01 — Ringkasan:** dokumen ini
- [02 — Temuan isi dan perhitungan](02-temuan-isi.md)
- [03 — Keterbacaan dan struktur](03-keterbacaan-struktur.md)
- [04 — Lisensi dan provenans](04-lisensi-provenans.md)
- [05 — Register 26 PDF](05-register-pdf.md)
- [Inventaris lengkap (CSV)](inventaris-pdf.csv)

## Ikhtisar

Inventaris memuat **26 PDF, 4.468 halaman, dan 89.350.538 byte** (≈89,35 MB desimal). Terdapat **20 halaman image-only** dan **39 halaman berkategori low-text**. Kategori low-text dapat bertumpang tindih dengan halaman yang memiliki teks; angka kategori tidak dijumlahkan sebagai kelas yang saling eksklusif. `Calculus-Review-1cnmf49.pdf` dan `limit.pdf` identik byte-per-byte (SHA-256 sama).

Audit sampel menemukan beberapa kekeliruan yang dapat dibuktikan langsung, antara lain rumus/limit yang salah pada *Dalil-l'Hospital*, kesalahan rumus parabola pada *Conic Section*, beberapa label/definisi fungsi yang tertukar pada *Kalkulus 1 pertemuan 5*, dan satu jawaban related-rates Kuta yang salah. Ada pula perbedaan bobot penilaian antardokumen kelas; laporan mencatat angka dan sumbernya tanpa menyimpulkan versi mana yang mengikat. Rincian, nomor halaman PDF, perhitungan pembanding, dan status tiap kandidat ada di [02](02-temuan-isi.md).

Pemeriksaan keterbacaan menemukan 20 halaman yang hanya berupa gambar dan beberapa simbol matematika yang mudah salah dibaca oleh ekstraksi teks. Bukti lisensi eksplisit ditemukan pada sejumlah materi, sementara pada beberapa PDF lain lisensi tidak ditemukan di halaman yang diperiksa. Ketiadaan pemberitahuan lisensi **bukan** bukti bahwa suatu berkas bebas digunakan. Lihat [03](03-keterbacaan-struktur.md) dan [04](04-lisensi-provenans.md).

## Metode dan batasan

1. Membuat inventaris nama berkas, ukuran, SHA-256, jumlah halaman, ukuran halaman, metadata PDF, dan indikator ekstraksi teks. Data lengkapnya disimpan di [inventaris-pdf.csv](inventaris-pdf.csv).
2. Mengekstrak teks dan metadata dengan PyMuPDF untuk menavigasi dokumen dan menemukan halaman yang perlu diperiksa.
3. Merender halaman/crop PDF untuk mengonfirmasi notasi, superskrip, tanda minus, diagram, dan teks yang rawan rusak saat diekstrak. Kutipan rumus dalam laporan tidak didasarkan pada hasil ekstraksi teks saja.
4. Memeriksa hitungan yang dapat diuji secara independen, termasuk dengan SymPy. Untuk jawaban soal, verifikasi hanya berlaku pada nomor yang disebutkan di laporan.
5. Mencatat pemberitahuan hak cipta/lisensi yang tampak pada dokumen. Pemeriksaan ini bukan penilaian hukum dan tidak memastikan seluruh rantai kepemilikan.

Audit ini bersifat **berbasis sampel, bukan pembuktian bahwa semua halaman yang tidak disebut bebas dari kesalahan**. Buku/kompilasi panjang diperiksa pada halaman atau bagian tertentu; ruang lingkup setiap berkas tercantum di [register](05-register-pdf.md). Nomor halaman yang diberikan adalah nomor halaman PDF, kecuali bila secara eksplisit ditulis sebagai nomor halaman cetak.

## Makna status

Status ditempelkan pada setiap kandidat temuan di laporan, dan pada register berkas dipakai untuk menyatakan cakupan pemeriksaan—bukan sebagai jaminan mutu seluruh PDF.

- **DIPERIKSA** — klaim/halaman yang disebut telah dikonfirmasi langsung pada PDF; bila relevan, hitungan juga diuji ulang.
- **DIPERIKSA SEBAGIAN** — hanya halaman, soal, metadata, atau bagian tertentu yang diperiksa; tidak ada kesimpulan menyeluruh.
- **BELUM DIBUKA** — bagian/klaim spesifik belum diperiksa. Ini bukan temuan kesalahan dan tidak menyiratkan bahwa isinya salah.
- **PERLU TINJAUAN AHLI** — bukti yang tampak menimbulkan ambiguitas atau memerlukan keputusan bidang/pemilik dokumen; laporan tidak mengubahnya menjadi klaim kesalahan yang pasti.

## Hasil yang terverifikasi dan yang masih terbuka

- Temuan yang dapat dipastikan dari halaman dan perhitungan tercantum di [02 — Temuan isi](02-temuan-isi.md).
- Catatan image-only, keterbacaan simbol, dan batas ekstraksi teks ada di [03 — Keterbacaan dan struktur](03-keterbacaan-struktur.md).
- Pemberitahuan hak cipta/lisensi serta keterbatasan penelusuran lisensi ada di [04 — Lisensi dan provenans](04-lisensi-provenans.md).
- Daftar 26 berkas beserta status dan halaman yang benar-benar ditinjau ada di [05 — Register PDF](05-register-pdf.md).

Tidak ada PDF sumber yang diubah. Folder `docs/` berisi laporan dan inventaris audit saja.
