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
| **Mainnet** | `1` | `1-f35df34c92001436` | Audit-frozen RC (`v1.0.0-mainnet`) · Launches **1.1.2027** |
| **Testnet** | `2` | `2-24cdb5fadd98b207` | **Live** (`rpc-testnet.kovanica.online`, `seed1.kovanica.online:8000`) |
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
- **Remaining Pre-Mainnet Gates:** Provision Cloudflare DNS records (`pool`, `rpc-mainnet`, `seed2`, `seed3`, apex `CAA`), bring online independent `seed2` & `seed3` VPS hosts, open external TCP `:8000` P2P on all 3 seeds, and execute the full-mesh 3-node dress rehearsal.

## Related Notes
- [[01 - Consensus & L1 Architecture]]
- [[03 - PRO-21 Address & Cryptography]]
- [[06 - Six-Repository Ecosystem]]
- [[00 - Kovanica Protocol MOC]]
