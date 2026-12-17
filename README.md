# Log Audit Tahan Manipulasi: Hash Chain, HMAC, Merkle Tree, dan Tanda Tangan Digital

Proyek UAS Studi Kasus Keamanan dan Integritas Data, Program Studi S-1 Sains Data, Universitas Negeri Surabaya, Semester Gasal 2026/2027.

**Kelompok 1**

| Nama | NIM |
|---|---|
| Sulisa Dermawati Br Sinulingga | 25031554012 |
| Denielson Javier Latuparissa | 25031554065 |
| Sonnya Gratia Plena Leo | 25031554138 |

## Deskripsi

Sebuah koperasi mahasiswa mencatat transaksi simpan-pinjam di file log. Auditor eksternal perlu memastikan bahwa:

1. tidak ada baris yang diubah, dihapus, disisipkan, atau ditukar urutannya, dan
2. log benar-benar diterbitkan oleh bendahara resmi.

Proyek ini membangun sistem log yang dapat diperiksa keutuhannya, lalu menyerang sistem itu sendiri dengan tujuh skenario serangan (A1 sampai A7) dan dua serangan pilihan kelompok (B1 dan B2). Tujuannya menunjukkan bahwa satu primitif kriptografi saja tidak cukup, sehingga pertahanan harus berlapis.

## Tiga versi sistem yang dibandingkan

| Versi | Komponen | Kunci |
|---|---|---|
| V-hash | hash chain SHA-256 | tanpa kunci |
| V-hmac | hash chain + HMAC-SHA256 per entri | kunci simetris bersama |
| V-ttd | hash chain + Merkle tree per batch + tanda tangan Ed25519 pada checkpoint | private key (penanda tangan) dan public key (verifikator) |

Setiap entri berisi `id`, `timestamp`, `data`, `prev_hash`, `hash`, dan `hmac`. Setiap checkpoint berisi nomor batch, jumlah entri, root Merkle, dan waktu, lalu ditandatangani.

## Konfigurasi yang dipakai

| Parameter | Nilai |
|---|---|
| Seed | 1077 |
| Jumlah entri | 5.000 |
| Ukuran batch Merkle | 512 (10 checkpoint, batch terakhir berisi 392 entri) |
| Algoritma tanda tangan | Ed25519 |
| Mode uji cepat | `False` (hasil final) |
| ID konfigurasi | `0dd4926c` |

## Struktur repositori

```
.
├── Proyek_KID_2026_Audit_log.ipynb   # notebook utama (kode dan hasil)
├── grafik1_deteksi.png               # Grafik 1: matriks deteksi serangan
├── grafik2_waktu.png                 # Grafik 2: waktu verifikasi penuh vs bukti satu entri
├── konfig_kelompok.json              # konfigurasi dan identitas kelompok
└── README.md
```

Laporan evaluasi keamanan dikumpulkan terpisah (maks. 15 halaman).

## Cara menjalankan

Kebutuhan: Python 3.10 atau lebih baru.

```bash
pip install cryptography pandas matplotlib
```

Library lain yang dipakai berasal dari pustaka standar Python (`hashlib`, `hmac`, `json`, `random`). Library `bcrypt`, `argon2-cffi`, dan `PyJWT` tidak dipakai karena tidak diperlukan oleh desain ini.

Lalu buka notebook di Jupyter atau Google Colab dan jalankan semua sel dari atas ke bawah (**Runtime, Run all**). Pada akhir proses akan terbentuk `grafik1_deteksi.png`, `grafik2_waktu.png`, dan `konfig_kelompok.json`.

Data uji dibuat dengan skrip sendiri (`random.Random(seed)`), sehingga log yang sama selalu dihasilkan untuk seed yang sama.

## Pilihan desain

- **Serialisasi:** hanya `id`, `timestamp`, `data`, dibentuk sebagai JSON dengan `sort_keys=True` dan `separators=(",", ":")`. Dengan begitu isi yang sama selalu menghasilkan byte yang sama. `prev_hash`, `hash`, dan `hmac` tidak ikut diserialisasi.
- **Penautan hash:** `hash = SHA-256(serialisasi(entri) + prev_hash)`, dan entri pertama memakai `prev_hash` berisi 64 karakter nol.
- **HMAC:** dihitung atas data yang sama dengan hash, memakai kunci rahasia.
- **Merkle tree:** penggabungan dilakukan pada byte (bukan string hex). Jika jumlah daun ganjil, daun terakhir digandakan.
- **Verifikasi rantai:** penelusuran dilanjutkan dengan hash yang tercatat di entri, bukan hasil hitung ulang, agar satu kerusakan tidak menandai semua entri sesudahnya.
- **Tanda tangan:** Ed25519 dipilih karena tanda tangannya hanya 64 byte, serta pembuatan kunci dan penandatanganan lebih cepat daripada RSA-PSS.

## Hasil: matriks deteksi

![Grafik 1](grafik1_deteksi.png)

| Serangan | V-hash | V-hmac | V-ttd |
|---|---|---|---|
| A1 ubah nilai satu entri | terdeteksi | terdeteksi | terdeteksi |
| A2 hapus satu entri | terdeteksi | terdeteksi | terdeteksi |
| A3 sisipkan entri palsu | terdeteksi | terdeteksi | terdeteksi |
| A4 tukar urutan dua entri | terdeteksi | terdeteksi | terdeteksi |
| A5 ubah entri lalu hitung ulang rantai (tanpa kunci) | **lolos** | terdeteksi | terdeteksi |
| A6 hitung ulang rantai dan HMAC (kunci HMAC bocor) | **lolos** | **lolos** | terdeteksi |
| A7 potong entri terakhir (truncation) | **lolos** | **lolos** | terdeteksi |

Lokalisasi: untuk A1 sampai A4, posisi yang dilaporkan `verifikasi_rantai` selalu berada dalam jarak 1 indeks dari entri sasaran (indeks 2500).

## Serangan pilihan kelompok

| Serangan | Deskripsi | V-hash | V-hmac | V-ttd | V-ttd + catatan pembanding |
|---|---|---|---|---|---|
| B1 | Hapus batch terakhir beserta checkpoint-nya | lolos | lolos | lolos | terdeteksi |
| B2 | Ganti seluruh log dan checkpoint dengan versi lama yang tanda tangannya sah | lolos | lolos | lolos | terdeteksi |

Tanda tangan membuktikan keaslian, tetapi tidak membuktikan kelengkapan dan keterbaruan. Mitigasi yang diuji: menyimpan jumlah batch dan root batch terakhir di tempat terpisah dari file log, lalu mencocokkannya saat verifikasi. Pada simulasi B2, log lama dibuat dengan seed berbeda yang ditandatangani kunci yang sama, sebagai pengganti log lama yang pernah diterbitkan.

## Hasil: evaluasi kuantitatif

**Waktu verifikasi** (Grafik 2, skala log):

![Grafik 2](grafik2_waktu.png)

| Jumlah entri | Verifikasi penuh | Bukti Merkle satu entri | Rasio |
|---|---|---|---|
| 1.000 | 20,96 ms | 2,26 ms | 9,3x |
| 10.000 | 272,56 ms | 2,19 ms | 124,4x |

Waktu verifikasi penuh naik sebanding jumlah entri, sedangkan bukti Merkle hampir konstan karena hanya bergantung pada ukuran satu batch (9 hash untuk batch 512). Waktu bukti yang diukur mencakup pembuatan bukti dan verifikasinya. Angka waktu bergantung pada mesin yang dipakai.

**Overhead penyimpanan** (ukuran biner, 5.000 entri):

| Komponen | Total | Per entri |
|---|---|---|
| hash rantai | 160.000 byte | 32 byte |
| `prev_hash` | 160.000 byte | 32 byte |
| HMAC | 160.000 byte | 32 byte |
| tanda tangan checkpoint (10 x 64 byte) | 640 byte | 0,13 byte |

## Keterbatasan

- `KUNCI_HMAC` diturunkan dari seed agar hasil dapat direproduksi. Pada sistem nyata, kunci harus acak dan disimpan di tempat aman (secret manager atau HSM).
- Perlindungan tanda tangan bergantung pada kerahasiaan private key. Jika private key bocor, penyerang dapat menandatangani checkpoint palsu.
- Catatan pembanding pada mitigasi B1 dan B2 disimulasikan di dalam notebook. Pada sistem nyata, catatan itu harus disimpan atau dikirim ke pihak lain di luar file log.
- Grafik waktu hanya memakai dua titik ukur (1.000 dan 10.000 entri).
