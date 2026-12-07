# Keuangan KKN 36 — Database & Aplikasi

Aplikasi keuangan KKN Kelompok 36 (Tepus, Sidoharjo) + database online di repo ini.

- **Aplikasi:** `index.html` — buka di https://arifannd.github.io/keuangan-kkn36/ (aktifkan GitHub Pages: Settings → Pages → Branch `main`, Folder `/ (root)` → Save)
- **Database:** `data/keuangan-kel36.json` — seluruh data (transaksi, pos anggaran, anggota, kas mingguan) dalam satu file JSON. HP dan laptop membaca & menulis file yang sama lewat GitHub API, jadi selalu sinkron.

## Data awal

Diimpor dari `RAB_KEL_36_TEPUS_SIDOHARJO.xlsx` dan sudah dihitung ulang (7 Des 2026):

| | |
|---|---|
| Pemasukan | Rp 6.860.000 |
| Pengeluaran | Rp 2.961.304 |
| Saldo | Rp 3.898.696 |
| Transaksi | 83 (80 keluar + 3 masuk) |

Pos anggaran: Konsumsi Rp 720.865 / 3.150.000 · Program Kerja Rp 1.028.923 / 1.500.000 · Posko Rp 700.000 / 1.000.000 · Bensin Rp 285.000 / 600.000 · Lain-lain Rp 226.516 / 500.000.

## Cara mengaktifkan sinkron (sekali saja, per perangkat)

1. Buat repo ini (Private) — sudah dilakukan.
2. Aktifkan GitHub Pages (lihat di atas) untuk mendapatkan link aplikasi.
3. Buat token: github.com → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token → Repository access: **Only select repositories** → pilih `keuangan-kkn36` → Repository permissions → **Contents: Read and write** → Generate → salin tokennya (hanya tampil sekali).
4. Buka aplikasi → tab **Data** → kartu **Sinkron GitHub** → isi Owner (`arifannd`), Repo (`keuangan-kkn36`), Path (`data/keuangan-kel36.json`), dan token → **Simpan Pengaturan**. Ulangi langkah 4 di HP dan di laptop (token disimpan di masing-masing perangkat, tidak pernah masuk ke repo ini).

## Cara kerja sinkron

- Setiap perubahan di aplikasi otomatis terunggah ke `data/keuangan-kel36.json` ( jeda ±2,5 detik).
- Saat aplikasi dibuka, data terbaru dari GitHub dimuat bila perangkat ini tidak punya perubahan yang belum tersinkron.
- Bila dua perangkat mengubah data bersamaan, aplikasi bertanya dulu sebelum menimpa (tidak ada data yang hilang diam-diam).
- Tanpa token, aplikasi tetap berfungsi penuh secara lokal (LocalStorage); sinkron tinggal belum aktif.
- Tiap unggahan tercatat sebagai commit di repo ini — riwayat perubahan bisa dilihat di tab **Commits**.

## File

| File | Isi |
|---|---|
| `index.html` | Aplikasi (satu file, offline-ready, PWA) |
| `data/keuangan-kel36.json` | Database (state aplikasi) |
| `README.md` | Dokumen ini |
