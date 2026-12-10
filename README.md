# Shaheen Money: SCF Build Award materials

Shaheen Money is a live, non-custodial Stellar wallet for P2P and cross-border payments into Lebanon and Syria: https://shaheen.money/

This repository holds the public materials for our Integration Track submission: **direct USDC cash-out to Whish and Digibank**.

| File | Contents |
|---|---|
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Technical architecture v1.1: system design, account and key model, the cash-out flow, and the integration plans for Bridge, CCTP, SDP and Soroswap |
| [`evidence/verified_transactions.csv`](evidence/verified_transactions.csv) | Every Shaheen transaction from Nov 2025 to Oct 2026, with its Stellar hash and explorer link, verified successful on mainnet |

## Codebase

Shaheen's production code (a Node.js backend on the Stellar SDK and a React Native app for iOS and Android) lives in private repositories. Read-only access for SCF reviewers is available on request.

## Onchain footprint

Every Shaheen user transaction is fee-bumped by the server account [`GC7TCZ5FDBUCE2FT5YRJZXORGNAWNZHKKRT7Z4BD4BOEGVVGMQW7E5WI`](https://stellar.expert/explorer/public/account/GC7TCZ5FDBUCE2FT5YRJZXORGNAWNZHKKRT7Z4BD4BOEGVVGMQW7E5WI), so its public history reproduces the evidence file without our database.

## Stellar building blocks

Bridge · CCTP · Stellar Disbursement Platform · Soroswap · SEP-10 · SEP-24 · SEP-30 · CAP-15 · CAP-33
