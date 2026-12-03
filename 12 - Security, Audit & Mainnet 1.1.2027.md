---
title: Security, Audit & Mainnet 1.1.2027
tags:
  - security
  - roadmap
mainnet_launch: 2027-01-01
---

# 12 · Security, Audit & Mainnet 1.1.2027

Back to [[00 - Kovanica Protocol MOC]]

## Canonical Chain Isolation

| Network | Chain ID | Canonical Tag | Status |
| :--- | :---: | :--- | :--- |
| **Mainnet** | `1` | `1-9b919beb41437b4e` | Owner-custody genesis frozen (`v1.0.3-node`, `308b765`) · Launches **1.1.2027** |
| **Testnet** | `2` | `2-cacc3b6fc60b798b` | **`v1.0.3-node` tagged (`308b765`)** · local staging re-genesis verified; public VPS 3-seed relaunch pending |
| **Devnet** | `3` | `3-<ephemeral>` | Local development only |

## Engineering & Governance Guardrails

- **Audit-Frozen L1 Consensus:** `kovanica-l1` consensus & cryptographic parameters remain frozen pending formal external security audit before Mainnet T0 (`1.1.2027`).
- **PR-Only Workflow Across All 5 Repos:** Zero direct commits to `main`, mandatory Conventional Commit PRs, `pr-policy.yml` gate, full CI (`typecheck`, `lint`, `test`, `build`).
- **Zero Mainnet/Testnet Leakage:** Mainnet pre-launch endpoints return explicit `503` (reads) / `403` (mutations) — never silently falling back to testnet data.
- **Zero Secret Leakage & CSP Hardening:** Per-request CSP nonces, HSTS, `X-Frame-Options: DENY`, strict `https://` URL sanitization on all sponsor/partner configs, and zero committed `.env` or keystore files.

## Pre-Mainnet `1.1.2027` Live Infrastructure Audit & Remediation (`2026-11-28`)

Full live audit, P0–P3 security hardening completion (`kovanica-l1` PRs #33, #36, #37, #38, #39), and 3-node dress rehearsal runbook live in `kovanica-web/docs/pre-mainnet-2027-infra-prep.md`:

- **Edge TLS SAN (`mainnet.kovanica.online`) — RESOLVED:** Issued Let's Encrypt cert via webroot (`CN=mainnet.kovanica.online`, valid until `2027-02-23`, auto-renewing) and added `443 ssl` + `http2` Nginx vhost; verified `HTTP/2 200`.
- **Certificate Runway:** All 8 Kovanica origin TLS certs expire `2027-01-13` to `2027-02-23` (safely past `1.1.2027`) with `certbot.timer` active.
- **Testnet Faucet (`kovanica-chain2-faucet`) — RESOLVED:** Fixed missing `KOVANICA_FAUCET_PASSPHRASE` container env; now `Up (healthy)` and returning `OK` on `/health`.
- **VPS `seed1` (`145.223.116.178`) Disk Hygiene — IMPROVED:** Reclaimed ~7.5 GB of Docker/npm/sccache/Playwright caches & systemd journals, bringing `/` from `75%` down to **`70–71%`** (`58G` free).
- **Security Hardening Completion (`2026-11-28`):** All P0, P1, P2, and P3 security audit items across `kovanica-l1` (including Stratum TLS hardening & `ConcurrencyLimitLayer`, bincode size bounds, contract RPC handler short-circuiting, and systemd sandboxing) are fully implemented, verified in CI, and merged into `main`. The external audit dossier (`kovanica-audit-dossier-fc5e54f.tar.gz`) is packaged and ready for auditor sign-off.
- **Remaining Pre-Mainnet Gates:** Provision Cloudflare DNS records (`testnet.kovanica.online` multi-seed A records, `pool`, `rpc-mainnet`, `seed.kovanica.online`, apex `CAA`), deploy the 3-seed fleet from `ops/provision/`, open external TCP `:8000` P2P on all 3 seeds, and execute the full-mesh 3-node dress rehearsal.

## Multi-Seed Hardening, `v0.3.0-node` Release & Relaunch Readiness (`2026-12-01` – `2026-12-02`)

- **Retired Single-VPS Assumption (`kovanica-l1` PRs #43–#47):** Replaced retired `seed1.kovanica.online` single-host assumptions with multi-seed DNS bootstrap (`testnet.kovanica.online:8000` / `mainnet.kovanica.online:8000`) and added repeatable Ansible + cloud-init provisioning roles under `ops/provision/` (all 18 YAML files & `ops/monitoring/validate-monitoring.py` validated).
- **Security Advisory Cleared (`kovanica-l1` PR #48):** Bumped `snow` `0.10.0` → `0.10.2` (clearing `RUSTSEC-2026-0626`) and pointed `node/scripts/install.sh` at `BetterCallDzuks/kovanica-l1`; all CI gates (`cargo deny`, `cargo audit`, `gitleaks`, workspace tests) green.
- **Published `v0.3.0-node` Release (`04d8984`):** Automated GitHub Release live with `x86_64`, `aarch64`, deterministic chain-2 genesis bundle (`sha256: 5857c83e...`, canonical tag `2-24cdb5fadd98b207`), and `SHA256SUMS`. End-to-end `install.sh --no-service` verified and `kovanica-web` `/download/*` routes updated to redirect directly to the release assets (PR #62).
- **Mainnet Ceremony Dry-Run Verified:** `ops/genesis/ceremony.sh --network mainnet` refuses `--generate-keys`, reproduces byte-identical `mainnet/` genesis files deterministically, and cuts a chain-1 bundle matching canonical tag `1-f35df34c92001436` (`sha256: d0ac07ba...`).
- **Public Testnet State:** Chain 2 remains **down** — the old `seed1` host was lost on 2026-11-30 and no replacement host is decided or ordered. The `v0.3.0-node` release and multi-seed provisioning are ready for relaunch, not live.

## Internal Security Audit Tracks 1–3 & Cross-Repo Pin Sync (`2026-12-02`)

- **`kovanica-l1` Hardening (`#55`–`#61`, `main` @ `7b98300`):**
  - Crypto & FFI (`#55`): zeroized secret key material, redacted VRF `Debug` output, hardened local RPC & `kovanica-light-ffi` bounds.
  - Execution & Wasmi Runtime (`#56`, `#57`, `#59`, `#60`): atomic batch rollback, hybrid treasury vesting at 4s cadence + fail-closed `NoStake82M` guard, rejection of NaN-producing WASM float operators for cross-arch determinism, enforced Wasmi compile limits, host storage key/probe & CPI gas metering, and CPI breadth cap.
  - Consensus Replay & Audit Minors (`#58`, `#61`): scoped MysticGhost replay `previous_tips` to prior rounds, closed Track 1–3 minors, added mainnet genesis tag pin test, and synced ADR/tokenomics docs.
- **`kovanica-sdk` Hardening (`#38`–`#39`, `main` @ `44221f6`):** Zeroized wallet secrets, hid `secretKey` from JSON serialization, added canonical DNS seeds/RPC defaults, and replaced variable-time BigInt Ed25519 math with constant-time `@noble/curves`.
- **Ecosystem Alignment:** `kovanica-apps` defaulted fresh MV3 browser extension installs to Testnet Chain 2 (`#44`) and synced SDK/L1 pins (`#45`, `#46`); `kovanica-playground` synced SDK pin to `44221f6` (`#34`).

## Full-Ecosystem Security Audit Tracks 4–8 & `v1.0.1-node` Release (`2026-12-02`)

- **L1 Network, RPC, Mempool & Stratum (`kovanica-l1#62` → `bc48b35`, Track 4):** Non-destructive `getWork` mempool peek, atomic eviction planning, overflow-checked `getLogs` range bounds, `eth_call`/`eth_estimateGas` gas cap & semaphore-bounded `spawn_blocking`, socket-IP-only `ban_peer`, PoW `MAX_TARGET_BITS` floor & pre-hash target verification, `Sponsored` bincode depth guard, and Stratum share/block dedup + pre-parse rate limiting.
- **L1 Storage, Snapshot & FFI (`kovanica-l1#63` → `cc81800`, Track 5):** PoW header verification in `sync_mobile_node_peer`, JNI `catch_unwind` boundaries, `kovanica-snapshot` symlink/integrity/16 MiB caps, `Account` corruption propagation instead of silent defaults, read-before-delete in `prune_dag_below`, atomic `export_snapshot`, and `wallet-core`/`light-ffi` secret zeroization.
- **L1 Protocol Modules (`kovanica-l1#64` → `ac64abe`, Track 6):** Recipient-bound `escrow` `approve(id, to)` + deadline/`Call.value` guards, `Token::set_minter` (`token_set_minter`) + `bridge` deposit sharding/allowlist/`total_burned <= total_minted`, `rwa` sharding + `rwa_set_paused`, `staking` self-stake/cooldown/unbond/`distribute_escrow` fixes, and `docs/CONTRACTS.md` / `ENTRY_POINTS` updated (`47` → `49`).
- **Infra, Monitoring & Ops (`kovanica-l1#66` → `beb9160`, Track 8):** Nginx `/metrics` `403` + anchored CORS, fixed Prometheus alerts & Grafana `commit_latency`, soak `KOVANICA_RPC_AUTH: "enable"`, K8s/Helm ports/schema/`securityContext` hardening, and Ansible UFW/`SHA256SUMS`/`aarch64`/nginx/atomic backups.
- **Apps & Web Hardening (`kovanica-apps#47` → `43256c1`, `kovanica-web#66` → `3296e99`, Tracks 7a/7b):** MV3 passkey PRF fail-closed, origin/frozen `chainId`/connected-tab isolation, `wallet-web` strict public-only SSRF proxy & `redirect: "error"`, desktop Tauri CSP & Android manifest hardening; Stripe redirect allowlist + `payment_status === "paid"` & `async_payment_succeeded`, `safe-url.ts` URI validation, and trusted proxy header hardening.
- **Dead Grok Scaffold Cleanup (`kovanica-apps#48` → `c741219`, `kovanica-web#67` → `71be5a4`):** Removed unused Grok auth/preview/app-data/PWA scaffolding (`-9,699` lines in `wallet-web`, `-3,679` lines in `kovanica-web`) and tightened `kovanica-web` `security-headers.ts` to enforce `X-Frame-Options: DENY` and `frame-ancestors 'none'` unconditionally.
- **`v1.0.1-node` Release (`kovanica-l1#67` → `9bb2dc1`):** Bumped Rust workspace (52 crates), `install.sh`, Ansible defaults, Helm/K8s manifests, and `README.md` to `1.0.1` and published hardened `x86_64`/`aarch64` release binaries + chain-2 genesis bundle + `SHA256SUMS`.
- **Snapshot v2 Full-State Format (`kovanica-l1#68` → `4a07f4c`):** Added `KVSNSP02` (`SNAPSHOT_VERSION = 2`) covering all 6 previously omitted persistent state tables (`LIGHT_SET`, `EMISSION_POLICY`, `MINING_REWARD_STATE`, `FEE_ACCOUNTING_STATE`, `SESSION_KEYS`, `STORAGE_DEPOSITS`) with `aux_state_leaf` cryptographic binding and backwards-compatible v1/v0 decode & import.
- **Genesis Contract Safety Gates (`kovanica-l1#69` → `ad7d255`):** Activated `REJECT_UNIX_SECONDS_FROM_HEIGHT = 0` (`htlc`, `vault`, `escrow`) and `CANCEL_PROTECTS_VESTED_FROM_HEIGHT = 0` (`vault`) from block 0 for Mainnet (`1.1.2027`) and fresh Testnet/Devnet launches.
- **`v1.0.2-node` Release (`kovanica-l1#70` → `fc78fee`):** Bumped workspace & deployment defaults to `1.0.2` and published `v1.0.2-node` release binaries + chain-2 genesis bundle + `SHA256SUMS`; synced `kovanica-apps` `kovanicaL1.testedRevision` and `kovanica-web` `/download/*` redirects.
- **External Audit Dossier Refresh & Hybrid PoW-Only Ecosystem Cleanup (`2026-12-03`):**
  - Regenerated external audit dossier at `v1.0.2-node` (`fc78fee`): `kovanica-audit-dossier-fc78fee.tar.gz` (`9.7M`, SHA-256 `75d1d0e530e18b753e9230b68ceddf6a2f3803a3ba2708f5888e917e34ffb1d0`).
  - Upgraded local Armbian Chain 2 staging seed to `kovanica-node 1.0.2` (`8dd4ba2b...`, verified `2-24cdb5fadd98b207`).
  - Removed obsolete PoS/validator/Mysticeti/slashing documents (`VALIDATOR-ONBOARDING.md`, `FORK-POLICY.md`, `ADR-0001`, `RFC-009`–`RFC-012`), dead `/stake` console UI, and legacy staking RPC methods from `kovanica-sdk` (`v1.0.0`) and `kovanica-playground`.
- **Owner-Custody Re-Genesis & `v1.0.3-node` Release (`kovanica-l1#72` → `308b765`, `kovanica-sdk v1.0.1` → `cdbf8d6`, `2026-12-03`):**
  - Generated 13 owner-controlled HD Keystore v2 wallets (`BIP-39` 24-word + `BIP-44 m/44'/3007'/0'/0'/0'`, CLI==SDK parity verified) covering Mainnet (`founder`, `treasury`, `seed-1..5`) and Testnet (`founder`, `treasury`, `faucet`, `seed-1..3`).
  - Executed deterministic genesis ceremonies via `ops/genesis/ceremony.sh`, freezing new canonical tags **`1-9b919beb41437b4e`** (Mainnet bundle SHA-256 `d7bc791fd2496b325eff31a62f91ecf1e52c40c0789cc75fbd469f4a40066ebf`) and **`2-cacc3b6fc60b798b`** (Testnet bundle SHA-256 `ca285b3fdcf764586e77ad1e26f65d9759e380a63f0d100e34e1332dc2acc9f9`) with unchanged `NoStake82M` tokenomics.
  - Re-genesised local Armbian staging node + `100,000 KVNC` Testnet faucet (`tx_hash` dispense verified E2E) and synced tags across all 6 repositories + Vault.
  - Packaged refreshed external audit dossier at `v1.0.3-node` (`308b765`): `kovanica-audit-dossier-308b765.tar.gz` (`9.6M`, SHA-256 `405f37c59f8b2af5fa96cdc51c6edde8f64fdddb0f88d77dea41cfaa83395e63`).

## Related Notes
- [[01 - Consensus & L1 Architecture]]
- [[03 - PRO-21 Address & Cryptography]]
- [[06 - Six-Repository Ecosystem]]
- [[00 - Kovanica Protocol MOC]]
