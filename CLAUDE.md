# OpenQuran

Quran TUI app — read and study the Quran in the terminal.

## Tech stack

- **Runtime:** Bun (not Node.js)
- **UI:** Ink (React for CLIs)
- **First-run setup:** @clack/prompts
- **Database:** bun:sqlite (local cache)
- **API:** quran.com API v4 — base URL: `https://api.quran.com/api/v4`

## Architecture

- `src/index.tsx` — Entry point: cache check → Clack first-run setup or Ink main app
- `src/app.tsx` — Root `<App />` Ink component
- `src/db/index.ts` — bun:sqlite setup + schema
- `src/api/quran.ts` — quran.com API client
- `src/views/ReadingView.tsx` — Continuous Arabic reading view
- `src/views/StudyView.tsx` — Ayah-by-ayah study view

## Two modes

1. **Reading View** — Continuous Arabic text, mushaf-style
2. **Study View** — Ayah-by-ayah with translation, tafsir, audio

## Config

Config directory: `~/.config/openquran/`

## Bun conventions

- Use `bun <file>` instead of `node <file>` or `ts-node <file>`
- Use `bun test` instead of `jest` or `vitest`
- Use `bun install` instead of `npm install`
- Use `bun run <script>` instead of `npm run <script>`
- Bun automatically loads .env — don't use dotenv
- `bun:sqlite` for SQLite — don't use `better-sqlite3`
- Prefer `Bun.file` over `node:fs`'s readFile/writeFile

## Running

```sh
bun run dev
```
