---
title: Web Properties & 5-Tab IA
tags:
  - web
  - ux
repo: BetterCallDzuks/kovanica-web
routes: 38
---

# 07 · Web Properties & 5-Tab IA

Back to [[00 - Kovanica Protocol MOC]] · See [[Kovanica Architecture & Ecosystem.canvas]]

## Live Subdomains (`kovanica.online`)

| Subdomain | Role | Status |
| :--- | :--- | :--- |
| `https://kovanica.online` | Apex Landing (`LandingChrome`) & `/privacy` | Live (`200`) |
| `https://testnet.kovanica.online` | Primary Testnet Hub (`Shell` · 38 routes) | Down since 2026-11-30 (`seed1` retired) · relaunch pending |
| `https://docs.kovanica.online` | Protocol Documentation (`/docs`) | Live (`200`) |
| `https://playground.kovanica.online` | Built-in Playground (`/playground`) | Live (`200`) |
| `https://dash.kovanica.online` | Network Dashboard (`/dash`) | Live (`200`) |
| `https://rpc-testnet.kovanica.online/rpc` | Public Testnet JSON-RPC (Chain `2`) | Down · relaunch pending |
| `https://mainnet.kovanica.online` | Mainnet Gate (`1.1.2027`, Let's Encrypt TLS) | Live TLS (`200` · Launching) |

## 5 Standardized Pure Function Tabs

A single-source-of-truth `NAV_GROUPS` in `Shell` (shared with `HomeTestnet` and the Mobile More sheet) keeps every route ≤ 2 clicks away with zero duplicate labels:

1. **Explore:** `Explorer` (left-to-right multi-lane BlockDAG card graph, `Stealth (KVP-103)` tx badges & collapsed-by-default Live Mining/DAG Telemetry drawers), `Network`, `Mining Pool` (`/pool`), `Origins Map`, `Dashboard`, `Roadmap`
2. **Trade:** `Swap` (`/swap`, end-to-end client-signed AMM swaps, price-impact warnings, Pool Stats & optimized KVNC/KSMOKE artwork), `Liquidity Pools` (`/pools`, client-signed pool init, LP positions & 1-click Remove Liquidity), `Orderbook DEX`, `Atomic Swaps`
3. **Assets:** `RWA Registry` (`/rwa`), `Issue RWA` (client-signed KVP-106 issuance + inline JSON fallback), `Manage RWA`, `Multi-Asset` (end-to-end KVP-102 Create Token + balances/transfers), `Native NFTs` (end-to-end KVP-106 Create Collection & Mint NFT), `Token Listings`
4. **Wallet:** `Wallet`, `Faucet`, `Airdrops`, `CoinJoin`, `Ecosystem Tools`
5. **Build:** `Multisig`, `HTLC`, `Vaults`, `Stealth` (KVP-103 dual-key Ed25519 ECDH stealth addresses + 1-click `window.kovanica` extension import & on-chain auto-feed), `Docs`, `API Reference`, `Playground`, `Pricing & Services` (`/pricing`), `Privacy Policy` (`/privacy`)

> [!NOTE] UX & Ops Hardening (`kovanica-web` PRs #53–#56, deployed on `seed1` before its 2026-11-30 retirement)
> Apex landing (`kovanica.online`) features a streamlined 3-CTA Hero, curated 3×2 flagship grid, and `-95.1%` optimized `?v=2` coin icons; `testnet.kovanica.online` adds a 3-Step Quick Start and `Popular` / category filter tabs. Pre-Mainnet ops include `ops/nginx/rpc.kovanica.online.conf.example` and `scripts/synthetic-health-probe.mjs`.

> [!TIP] Design Preservation
> Every surface preserves Kovanica's dark zinc (`#09090b`), surface (`#121214` / `#1a1a1e`), gold (`#F2A900`), teal (`#2fbaa4`), blue (`#8aa0b4`), and `Fraunces` / `IBM Plex Sans` / `IBM Plex Mono` typography.

## Related Notes
- [[05 - DeFi, AMM & KVP-106 RWA]]
- [[06 - Six-Repository Ecosystem]]
- [[10 - Mining Pool & Stratum V1 TLS]]
- [[11 - Revenue & Non-Token Monetization]]
