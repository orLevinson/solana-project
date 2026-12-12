# solana-project

A TypeScript bot that detects new pump.fun token launches on Solana in real time, filters them, and trades them, with a dry-run mode and a React dashboard.

## What it does

The bot subscribes to pump.fun program logs over WebSocket, picks out token creations, runs each new token through five safety filters, and buys the ones that pass. Open positions are monitored and closed by a configurable exit strategy.

## How it works

- **Listener** (`src/listener`): `connection.onLogs` on the pump.fun program; fetches the parsed transaction to get the mint, creator wallet and creator buy size.
- **Filters** (`src/filters`), run in parallel with `Promise.all`, all must pass: metadata (socials and image), mint/freeze authority revoked, bundled-buy detection in the first slots, creator wallet history (age, balance, RugCheck score), holder concentration.
- **Buy/sell engines** (`src/trading`): build instructions with `@pump-fun/pump-sdk`, support both Token and Token-2022 mints, and submit as Jito bundles to several block-engine endpoints at once, with simulation, retries and a dynamic tip.
- **Position manager**: polls price (pump.fun REST API, falling back to reading the bonding curve account on-chain) and applies stepped take-profit, a moving stop loss and a time stop. State is persisted to JSON files.
- **API and dashboard**: a separate Express process serves status, balance, positions and PnL; a React + Vite + Tailwind dashboard charts them.

All tunable parameters live in `sniper-bot/config.ts`.

## Tech stack

TypeScript, Node.js, `@solana/web3.js`, `@solana/spl-token`, `@pump-fun/pump-sdk`, Jito bundles, Express, React 19, Vite, Tailwind, Recharts, Docker Compose, Caddy.

## Running

Create `sniper-bot/.env` with `HELIUS_RPC_URL`, `HELIUS_WS_URL`, `WALLET_PRIVATE_KEY`, and optionally `JITO_BLOCK_ENGINE_URL`, `API_PORT`, `DRY_RUN`.

```bash
cd sniper-bot
npm install
npm run dev          # bot only; DRY_RUN is on unless DRY_RUN=false
docker-compose up -d # bot, API, dashboard and Caddy
```

## Status and limitations

- Dry-run mode simulates balance and trades without sending transactions; it is the default.
- No automated tests.
- The API has no authentication.
- Not financial advice. Trading new tokens can lose all funds used.
