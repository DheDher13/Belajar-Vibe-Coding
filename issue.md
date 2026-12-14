# Planning: Setup Project Baru (Bun + ElysiaJS + Drizzle + MySQL)

## Tujuan
Membuat fondasi/starter project backend baru di folder root repository ini menggunakan **Bun** sebagai runtime & package manager, **ElysiaJS** sebagai web framework, serta **Drizzle ORM** yang terhubung ke database **MySQL**.

Target dari task ini adalah menghasilkan struktur project yang bersih, minimal, dan siap pakai untuk pengembangan fitur selanjutnya.

---

## Tech Stack & Dependencies
- **Runtime & Package Manager**: Bun (TypeScript)
- **Web Framework**: `elysia`
- **ORM & Migration Tool**: `drizzle-orm` (runtime) dan `drizzle-kit` (devDependency)
- **Database Driver**: `mysql2` (driver MySQL yang kompatibel dengan Drizzle di Bun)

---

## Usulan Struktur Folder (High-Level)
```text
.
├── src/
│   ├── db/
│   │   ├── index.ts       # Inisialisasi koneksi MySQL & instance Drizzle
│   │   └── schema.ts      # Definisi schema tabel awal (placeholder/contoh sederhana)
│   └── index.ts           # Entry point server ElysiaJS & route dasar
├── drizzle.config.ts      # Konfigurasi Drizzle Kit (dialect MySQL)
├── .env.example           # Template environment variables
├── .gitignore             # Abaikan node_modules, .env, file build, dll.
├── package.json           # Dependencies dan scripts
├── tsconfig.json          # Konfigurasi TypeScript untuk Bun
└── README.md              # Panduan singkat setup & cara menjalankan project
```

---

## Langkah Implementasi

- [ ] **1. Inisialisasi Project Bun**
  - Inisialisasi project TypeScript baru menggunakan Bun langsung di folder ini.
  - Siapkan `.gitignore` standar untuk project Bun/TypeScript (pastikan `.env` dan `node_modules` tidak ikut ter-commit).

- [ ] **2. Install Dependencies**
  - Pasang `elysia`, `drizzle-orm`, dan `mysql2`.
  - Pasang `drizzle-kit` sebagai dev dependency.

- [ ] **3. Konfigurasi Environment**
  - Buat file `.env.example` berisi variabel yang dibutuhkan untuk server dan koneksi MySQL (seperti `PORT` dan `DATABASE_URL` atau kredensial DB terpisah).

- [ ] **4. Setup Drizzle ORM & Koneksi MySQL**
  - Buat `drizzle.config.ts` dengan dialect `mysql` yang mengarah ke `src/db/schema.ts` dan membaca konfigurasi database dari environment variables.
  - Buat modul koneksi database (`src/db/index.ts`) menggunakan connection pool `mysql2` yang dibungkus Drizzle.
  - Buat satu contoh definisi tabel yang sangat sederhana di `src/db/schema.ts` sebagai referensi/verifikasi schema.

- [ ] **5. Setup Server ElysiaJS**
  - Buat entry point aplikasi di `src/index.ts` yang menjalankan server ElysiaJS pada port dari environment variable (dengan nilai default, misal `3000`).
  - Sediakan route dasar untuk pengecekan server (misal `GET /` atau `GET /health`) agar server mudah diverifikasi saat dijalankan.

- [ ] **6. Tambahkan Scripts di `package.json`**
  - Siapkan script untuk pengembangan dan produksi (misal `dev` dengan watch mode dan `start`).
  - Siapkan script utilitas Drizzle Kit (misal `db:generate`, `db:migrate`, `db:push`, dan `db:studio`).

- [ ] **7. Dokumentasi Ringkas**
  - Tambahkan `README.md` singkat yang menjelaskan prasyarat (Bun & MySQL), cara menyalin `.env.example`, cara install dependency, menjalankan perintah Drizzle, dan menjalankan server.

---

## Batasan (Scope & Constraints)
- **Tetap minimal**: Cukup buat pondasi/boilerplate yang rapi; belum perlu fitur bisnis, autentikasi, atau CRUD kompleks.
- **Gunakan ekosistem Bun**: Prioritaskan perintah `bun` / `bunx` dan fitur bawaan Bun (seperti pembacaan `.env` otomatis oleh Bun).
- **Keamanan**: Jangan commit file `.env` yang berisi kredensial asli ke Git.

---

## Kriteria Selesai (Acceptance Criteria)
1. Semua dependency utama (`elysia`, `drizzle-orm`, `mysql2`, `drizzle-kit`) terpasang dan tercatat di `package.json`.
2. Tidak ada error TypeScript saat dilakukan pengecekan tipe.
3. Server ElysiaJS dapat dijalankan dengan Bun dan endpoint dasar (`/health` atau `/`) merespons dengan benar.
4. Konfigurasi Drizzle (`drizzle.config.ts`, `src/db/index.ts`, `src/db/schema.ts`) valid dan siap digunakan untuk migrasi/push ke MySQL setelah `.env` diisi.
5. `README.md` dan `.env.example` tersedia dan cukup jelas untuk developer lain.
