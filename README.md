# Belajar Vibe Coding

Starter project backend menggunakan **Bun**, **ElysiaJS**, **Drizzle ORM**, dan **MySQL**.

## Prasyarat
- [Bun](https://bun.sh/) (v1.x atau lebih baru)
- Server database **MySQL**

## Setup
1. Install dependencies:
   ```bash
   bun install
   ```

2. Salin `.env.example` menjadi `.env` lalu sesuaikan kredensial MySQL kamu:
   ```bash
   cp .env.example .env
   ```

3. Push schema Drizzle ke database MySQL (atau generate & migrate):
   ```bash
   bun run db:push
   ```

## Menjalankan Server
- Mode development (auto-reload):
  ```bash
  bun run dev
  ```
- Mode production:
  ```bash
  bun run start
  ```

Server akan berjalan di `http://localhost:3000` (atau sesuai `PORT` di `.env`).

## Scripts Tersedia
- `bun run dev` — Menjalankan server dengan `--watch`
- `bun run start` — Menjalankan server
- `bun run typecheck` — Pengecekan tipe TypeScript (`bun check`)
- `bun run db:generate` — Generate file migrasi Drizzle
- `bun run db:migrate` — Menjalankan migrasi Drizzle
- `bun run db:push` — Push perubahan schema langsung ke MySQL
- `bun run db:studio` — Membuka Drizzle Studio
