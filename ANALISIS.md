# Analisis Kasus: Tim dengan 15 Developer

## 1. Identifikasi Masalah

Berdasarkan skenario, terdapat beberapa masalah dalam proses pengembangan perangkat lunak:

| #   | Masalah                   | Dampak                                         |
| --- | ------------------------- | ---------------------------------------------- |
| 1   | Tidak ada branch strategy | Konflik merge dan branch main sering rusak     |
| 2   | Tidak ada code review     | Kode berkualitas rendah dapat masuk ke project |
| 3   | Tidak ada CI/CD           | Bug tidak terdeteksi sebelum production        |
| 4   | Test coverage hanya 25%   | Regresi tidak terdeteksi                       |
| 5   | Tidak ada quality gate    | Tidak ada standar minimum kualitas kode        |

### Akar Masalah

Kurangnya standarisasi proses integrasi kode. Semua developer bekerja tanpa kontrak yang jelas tentang bagaimana kode diintegrasikan.

## 2. Standar yang Harus Diterapkan Pertama

### Prioritas 1 (Minggu 1–2): Branch Protection + Code Review

- **Alasan:** Menghentikan kerusakan pada branch main. Tanpa perlindungan, branch main tetap berisiko rusak.
- **Aksi:** Aktifkan branch protection pada branch main dan wajibkan minimal 1 reviewer.

### Prioritas 2 (Minggu 3–4): CI Sederhana

- **Alasan:** Mendeteksi kerusakan build dan test lebih awal.
- **Aksi:** Terapkan GitHub Actions minimal untuk menjalankan lint dan test.

### Prioritas 3 (Minggu 5–8): Menaikkan Test Coverage Bertahap

- **Alasan:** Menaikkan coverage dari 25% menjadi 80% secara langsung merupakan lompatan yang terlalu besar.
- **Aksi:** Targetkan kenaikan coverage sebesar 10% setiap 2 minggu.

### Prioritas 4 (Minggu 9–12): Quality Gate + CD

- **Alasan:** Setelah budaya standarisasi terbentuk, otomasi quality gate dapat diterapkan secara penuh.
- **Aksi:** Terapkan coverage threshold pada CI dan auto-deploy ke staging.

## 3. Roadmap 3 Bulan

### Bulan 1 — Fondasi

- [ ] Aktifkan branch protection di main.
- [ ] Terapkan conventional commits.
- [ ] Wajib Pull Request (PR) dan minimal 1 reviewer.
- [ ] Setup CI dasar (lint dan test).
- [ ] Sosialisasi standar kepada tim.

### Bulan 2 — Peningkatan

- [ ] Test coverage naik menjadi 50%.
- [ ] Wajib unit test untuk fitur baru.
- [ ] Setup coverage reporting (Codecov).
- [ ] Mulai menerapkan code review checklist.
- [ ] Refactor 5 modul paling kritis dengan test.

### Bulan 3 — Otomasi Penuh

- [ ] Test coverage naik menjadi 70%.
- [ ] Quality gate aktif (CI gagal jika coverage turun).
- [ ] CD ke staging otomatis.
- [ ] Dokumentasi standar lengkap.
- [ ] Retrospective dan mengukur jumlah bug production.

## 4. Metrik Keberhasilan

| Metrik                | Baseline | Target 3 Bulan |
| --------------------- | -------- | -------------- |
| Test coverage         | 25%      | ≥70%           |
| Bug production/minggu | ~5       | ≤1             |
| Waktu merge PR        | ?        | <1 hari        |
| Broken main/bulan     | ?        | 0              |
| Waktu code review     | ?        | <4 jam         |
