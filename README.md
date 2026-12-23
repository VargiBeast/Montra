# Montra

Personal money tracking app — track, understand, and plan your money.

Live: https://vargibeast.github.io/Montra/ or https://montra.cash

## Stack

- React 19 + TypeScript + Vite
- Supabase (Auth, Postgres, Storage, Edge Functions)
- Lucide React icons
- Tesseract.js (local OCR for receipts)
- Capacitor for iOS/Android
- Stripe (via Edge Functions)

## Quick start

```bash
npm install
cp .env.example .env   # set VITE_SUPABASE_URL + VITE_SUPABASE_PUBLISHABLE_KEY
npm run dev
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Development server |
| `npm run build` | Typecheck + production build |
| `npm run typecheck` | TypeScript only |
| `npm test` | Run tests |

## Mobile

Uses Capacitor. After `npm run build`:

```bash
npx cap sync
npx cap open ios   # or android
```

## Safety

- Local-first where possible
- No service-role keys in client
- Data stored in Supabase with RLS
