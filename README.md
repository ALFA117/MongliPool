<div align="center">

<img src="frontend/public/logo.svg" alt="MongliPool logo" width="110" />

# MongliPool

### Your money, your secret: a ZK privacy pool on Stellar with built-in regulatory compliance.

[![Live demo](https://img.shields.io/badge/Live_demo-mongli--pool.vercel.app-05D5A1?style=for-the-badge&logo=vercel&logoColor=white)](https://mongli-pool.vercel.app)
[![Video](https://img.shields.io/badge/Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/Me4MJGTcKgA)
[![Pitch deck](https://img.shields.io/badge/Pitch_deck-10_slides-0066FF?style=for-the-badge)](https://presentacionde-monglipool.vercel.app)
[![Stellar Hacks: ZK](https://img.shields.io/badge/Stellar_Hacks-ZK_2025-111?style=for-the-badge)](https://dorahacks.io/hackathon/stellar-hacks-zk)

![Stellar Testnet](https://img.shields.io/badge/Stellar-Testnet-7D00FF?logo=stellar&logoColor=white)
![Soroban](https://img.shields.io/badge/Soroban-Rust-000000?logo=rust&logoColor=white)
![Circom](https://img.shields.io/badge/Circom-Groth16_%2F_BN254-1e1e1e)
![snarkjs](https://img.shields.io/badge/snarkjs-WASM-444)
![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tests](https://img.shields.io/badge/contract_tests-18%2F18-05D5A1)
![License](https://img.shields.io/badge/License-MIT-555)

<br/>

<img src="docs/img/hero.jpg" alt="MongliPool on a laptop and a phone: 'Your money, your secret' hero over the animated 3D background" width="100%" />

**[▶ Try the app](https://mongli-pool.vercel.app)** · **[Guided demo (no wallet)](https://mongli-pool.vercel.app)** · **[Pitch deck](https://presentacionde-monglipool.vercel.app)** · **[How it works](#-how-it-works)** · **[Contracts](#-contracts-stellar-testnet)**

</div>

---

> [!WARNING]
> Hackathon prototype on **Stellar testnet**. The ZK cryptography is real (Groth16/BN254 verified on-chain), but the circuit has not been externally audited and the trusted setup is local. Do not use with real funds. See [SECURITY_AUDIT.md](SECURITY_AUDIT.md).

## 🎯 The problem

On Stellar every payment is public. A DAO treasurer who pays 15 contributors each month exposes everyone's salary and the whole payroll structure. Mixers hide the trail but give up compliance entirely — the treasurer has to choose between privacy and accountability.

## 💡 The solution: privacy and compliance together

MongliPool breaks the public link between a deposit and its withdrawal with a **zero-knowledge proof**, while an **Authorized Set Provider (ASP)** approves which deposits are legitimate and an **auditor view key** can reconstruct the full history when required.

> Think of it as a communal vault: you deposit through one door and withdraw through another. Nobody can tell both doors are yours — but an authorized auditor can verify everything is legitimate.

| Who sees what | Public | Auditor |
|:--|:--:|:--:|
| That deposits and withdrawals happened | ✅ | ✅ |
| Which deposit maps to which withdrawal | — | ✅ |
| Full pool history | — | ✅ |

## ✨ The app

<table>
<tr>
<td width="50%"><img src="docs/img/tour3.jpg" alt="Guided demo, step 3 of 8 ('2. Deposit funds'): your device generates a secret receipt" /><p align="center"><sub><b>Guided demo</b> in 8 steps, no wallet needed.</sub></p></td>
<td width="50%"><img src="docs/img/compliance.jpg" alt="Private and compliant section: ZK proofs on Soroban, view-key audit, nullifier, ASP; 3D privacy visualization" /><p align="center"><sub><b>Private and compliant:</b> the ASP approves deposits and only the auditor's view key sees the details.</sub></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/img/explorer.jpg" alt="Pool explorer listing anonymous commitments with total deposits and XLM TVL read from the contract" /><p align="center"><sub><b>Pool explorer:</b> every anonymous commitment registered in the contract.</sub></p></td>
<td width="50%"><img src="docs/img/stats.jpg" alt="Pool metrics: TVL, total deposits, commitments and registered roots read from the testnet contract" /><p align="center"><sub><b>Pool metrics:</b> read directly from the testnet contract via RPC.</sub></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/img/auditor.jpg" alt="Audit panel: paste the DAO private key to decrypt the pool history in the browser" /><p align="center"><sub><b>Audit panel:</b> the DAO view key decrypts the history locally in the browser.</sub></p></td>
<td width="50%"><img src="docs/img/business.jpg" alt="Business model page: conceptual revenue streams and an honest comparison with traditional mixers" /><p align="center"><sub><b>Business model:</b> conceptual revenue streams and an honest comparison.</sub></p></td>
</tr>
</table>

<div align="center">
<img src="docs/img/tres.jpg" alt="Three phones: the hero, 'Connect your wallet first' with Freighter or a temporary testnet account, and the pool metrics" width="100%" />
<br/><sub>On a phone: home, <b>Connect your wallet first</b> (Freighter, or a temporary testnet account via Friendbot) and pool metrics.</sub>
</div>

## 🧠 How it works

```mermaid
flowchart LR
    U["Browser: secret and nullifier"] -->|Poseidon| CM["Commitment"]
    CM -->|deposit 1-1000 XLM| PP["privacy_pool: Merkle tree depth 20"]
    U -->|encrypted receipt| VK["View key: NaCl box"]
    U -->|snarkjs WASM, about 30 s| PR["Groth16 proof"]
    PR -->|withdraw to any address| PP
    PP --> GV["groth16_verifier: BN254 pairing"]
    PP --> AR["asp_registry: allowlist root"]
    PP -->|nullifier| NS["Double-spend check"]
    VK --> AU["Auditor panel"]
```

**Flow:** deposit → ZK proof generated in the browser (21,781 constraints) → proof verified on-chain with a BN254 pairing → funds sent to any address → double-spend prevented by the nullifier.

### What's real vs. simplified

| Feature | Status | Notes |
|---------|--------|-------|
| ZK proof (Groth16/BN254) | ✅ Real | Generated in browser, verified on-chain |
| On-chain verification | ✅ Real | BN254 pairing in a Soroban contract |
| Merkle tree (Poseidon) | ✅ Real | Depth 20, synced between frontend and contract |
| Double-spend prevention | ✅ Real | Nullifier registered on-chain |
| ASP compliance | ✅ Real | Contract validates the ASP root before ZK verification |
| Asymmetric view key | ✅ Real | NaCl box (Curve25519), ephemeral keypair per deposit |
| Variable amounts | ✅ Real | 1–1000 XLM per deposit |
| Trusted setup | ⚠️ Local | Standard for ZK prototypes |
| Root updates | ⚠️ Permissionless | Production: on-chain Merkle or trusted relayer |
| Circuit audit | ⚠️ Pending | Required before mainnet |

Full vulnerability assessment (12 items): [SECURITY_AUDIT.md](SECURITY_AUDIT.md) · proof serialization: [docs/PROOF_FORMAT.md](docs/PROOF_FORMAT.md) · roadmap: [FUTURE_IMPROVEMENTS.md](FUTURE_IMPROVEMENTS.md).

## 🎤 Pitch deck

<a href="https://presentacionde-monglipool.vercel.app"><img src="docs/img/deck.jpg" alt="MongliPool pitch deck cover on a laptop and a phone: logo, tagline and Groth16 / Stellar Testnet tags" width="100%" /></a>

The 10-slide pitch (problem, solution, tech, compliance, benchmark, live flow, roadmap) lives in its own repo: **[ALFA117/presentacionde-Monglipool](https://github.com/ALFA117/presentacionde-Monglipool)** · [open the deck](https://presentacionde-monglipool.vercel.app).

## ⛓️ Contracts (Stellar testnet)

| Contract | Testnet ID |
|----------|-----------|
| Privacy Pool | [`CAPKM3CC...YFI7`](https://stellar.expert/explorer/testnet/contract/CAPKM3CCICBB3FMTUWX6KQFG5NF3D4XOF2MAV7PKTRI4HMQSJ2H4YFI7) |
| ASP Registry | [`CCVH3IBN...QIHX`](https://stellar.expert/explorer/testnet/contract/CCVH3IBNL7TJHWTG4DC2F6ZPLHK4J2UZGUT3VCJRQGKCZTWXHTMOQIHX) |
| Groth16 Verifier | [`CAXRVY3I...U5LZ`](https://stellar.expert/explorer/testnet/contract/CAXRVY3IUC2WEKOCHWVJBYMARKHCULKY77WL3E3UJIAGY3G6SHNFU5LZ) |

## 🛠️ Stack

| Layer | Technology |
|-------|-----------|
| ZK circuit | Circom 2.1.6 — Groth16 / BN254, 21,781 constraints |
| Proof generation | snarkjs WASM (browser, ~30 s single-thread) |
| Smart contracts | Soroban (Rust) — `soroban_sdk::crypto::bn254` native pairing |
| View key | NaCl box (Curve25519, `tweetnacl`) — ephemeral keypair per deposit |
| Hash | Poseidon (`poseidon-lite`) — Merkle tree depth 20 |
| Frontend | React 18 · Vite · TypeScript · Tailwind CSS · ES/EN · light/dark |
| Wallet | Freighter via `@creit.tech/stellar-wallets-kit`, or a temporary Friendbot account |
| Deploy | Vercel (frontend) · Stellar testnet (contracts) |

## 🚀 Try it / run it

**In the browser:** open [mongli-pool.vercel.app](https://mongli-pool.vercel.app) → *Deposit* → use a temporary testnet account (or [Freighter](https://freighter.app) on testnet with XLM from [friendbot](https://friendbot.stellar.org)) → deposit 1–1000 XLM and **save your receipt** → *Withdraw* → paste the receipt → wait ~30 s for the proof → confirm.

<details>
<summary><b>Local development</b></summary>

```bash
git clone https://github.com/ALFA117/MongliPool
cd MongliPool

# Frontend
cd frontend && npm install && npm run dev

# Contracts
cargo test                                        # 18 tests
cargo build --target wasm32v1-none --release      # 3 WASM contracts

# Circuit (only if modifying withdraw.circom)
cd circuits && circom withdraw.circom --r1cs --wasm --sym
```

</details>

Frontend design notes: [docs/DESIGN_NOTES.md](docs/DESIGN_NOTES.md).

## 🙏 Credits

Built by **ALFA / Mongli DAO** for **Stellar Hacks: ZK** (2025).

Inspired by [Privacy Pools](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4563364) (Buterin et al., 2023) — combining privacy with ASP compliance comes directly from that paper.

- [Stellar Foundation](https://stellar.org) — Soroban SDK with native BN254 pairing
- [iden3](https://iden3.io) — Circom and snarkjs
- [PSE](https://pse.dev) — privacy pool design references

## 📄 License

[MIT](LICENSE)

---

<div align="center">

<img src="frontend/public/logo.svg" alt="" width="48" />

**Privacy for contributors. Transparency for the council.**

[Live demo](https://mongli-pool.vercel.app) · [Pitch deck](https://presentacionde-monglipool.vercel.app) · [Video](https://youtu.be/Me4MJGTcKgA)

</div>
