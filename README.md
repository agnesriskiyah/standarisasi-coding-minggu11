# Standarisasi Coding — Tugas Pengujian & Integrasi

## 📋 Deskripsi

Project ini merupakan implementasi standar pengujian dan integrasi kode menggunakan metode AAA (Arrange, Act, Assert) pada modul User dan ShoppingCart.

Project ini juga menerapkan CI Pipeline menggunakan GitHub Actions untuk menjalankan pengujian, linting, formatting, dan pemeriksaan test coverage secara otomatis.

## 🛠️ Teknologi

- Node.js
- Jest (Unit Testing)
- ESLint (Linting)
- Prettier (Code Formatting)
- GitHub Actions (Continuous Integration)

## 🚀 Cara Menjalankan

Clone repository:

```bash
git clone https://github.com/agnesriskiyah/standarisasi-coding-minggu11.git
cd standarisasi-coding-minggu11
```

Install dependencies:

```bash
npm install
```

Jalankan unit test:

```bash
npm test
```

Jalankan test coverage:

```bash
npm run test:coverage
```

Jalankan ESLint:

```bash
npm run lint
```

Periksa format kode:

```bash
npm run format:check
```

## 🧪 Hasil Pengujian

- Total test: 25
- Test passed: 25
- Test failed: 0
- Test coverage: 100%

## ⚙️ CI Pipeline

Project menggunakan GitHub Actions untuk menjalankan proses:

1. Checkout repository.
2. Setup Node.js.
3. Install dependencies.
4. Menjalankan ESLint.
5. Memeriksa format kode dengan Prettier.
6. Menjalankan unit test dan coverage.
7. Memeriksa coverage threshold.
8. Mengunggah coverage report sebagai artifact.

## 👩‍💻 Identitas

- Nama: Agnes Riskiyah Ismi
- NIM: E41250685
- Program Studi: D4 Teknik Informatika
- Institusi: Politeknik Negeri Jember
