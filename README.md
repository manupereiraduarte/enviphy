# Enviphy

Self-settling agreements on Solana based on physical conditions.

A payer locks SOL in a program-owned vault and sets temperature and humidity limits. The provider submits readings during the agreement. When the term ends, the program pays the provider if every reading stayed in range, or refunds the payer if there was a breach.

Solo capstone project for the Turbin3 Builders cohort (Q1 2026).

- **Program on devnet:** [`2dF1MZUAvR8uF8YorNKyKg8Dn7nzGqvSkAMF5ZzDfmye`](https://explorer.solana.com/address/2dF1MZUAvR8uF8YorNKyKg8Dn7nzGqvSkAMF5ZzDfmye?cluster=devnet)
- **Interactive walkthrough:** [portfolio page](https://manuelpereiraduarte.vercel.app/en/projects/enviphy)
- **Presentation:** [YouTube, 13 min, Spanish with English subtitles](https://youtu.be/Anz2cFVf8bw)

## Status

MVP on devnet. Readings are entered manually from the web app. Receiving them from ESP32 devices is designed but not implemented.

## How it works

| Instruction | What it does |
| --- | --- |
| `initialize_agreement` | Creates the agreement: ranges, duration, grace period, amount, payer and provider |
| `deposit_funds` | Moves the payer's SOL to the vault and charges a 1% protocol fee |
| `process_telemetry` | Stores a reading and marks a breach if it is out of range or arrives after the grace period |
| `resolve_agreement` | After the term ends, pays the provider or refunds the payer |
| `close_agreement` | Closes the accounts of a resolved or unfunded agreement |

Each agreement uses three PDAs: `config` (the terms), `state` (status and last reading) and `vault` (the funds). Diagrams are in [`docs/diagrams`](docs/diagrams).

## Known limitations

- The provider reports its own readings, so the data is only as reliable as the provider. Device-signed readings are the next step.
- The program has not been audited and is not meant for mainnet.

## Stack

Rust and Anchor for the program, TypeScript and ts-mocha for the integration tests, and Next.js with Wallet Adapter for the frontend.

## Run it

Program and tests (you need a devnet wallet with SOL in `~/.config/solana/id.json`):

```bash
cd enviphy
yarn install
anchor build
git restore Anchor.toml programs/enviphy/src/lib.rs # the first build replaces the program ID
anchor test --skip-deploy
```

Frontend:

```bash
cd enviphy-frontend
npm install
npm run dev
```
