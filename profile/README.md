<div align="center">
  <img src="https://raw.githubusercontent.com/stellar-mixer/stellar-mixer-desktop/main/src-tauri/icons/icon.png" width="118" alt="Stellar Mixer logo" />

  # Stellar Mixer

  ### Private Stellar payments with ZK proofs, encrypted notes, and TreePIR infrastructure.

  [![Stellar](https://img.shields.io/badge/Stellar-Testnet-7dd3fc?style=for-the-badge)](https://stellar.org)
  [![Soroban](https://img.shields.io/badge/Soroban-Mixer%20Contract-2563eb?style=for-the-badge)](https://github.com/stellar-mixer/stellar-mixer-contract)
  [![RISC Zero](https://img.shields.io/badge/RISC%20Zero-ZK%20Proofs-8b5cf6?style=for-the-badge)](https://github.com/stellar-mixer/stellar-mixer-risc0-prover)
  [![TreePIR](https://img.shields.io/badge/TreePIR-Private%20Paths-06b6d4?style=for-the-badge)](https://github.com/stellar-mixer/treepir-core)
</div>

---

## ✨ What is this?

**Stellar Mixer** is an experimental privacy stack for Stellar.

It is designed to hide the link between deposits, private transfers, and withdrawals while keeping the user experience practical: a desktop app, encrypted local notes, private Merkle path retrieval, and a minimal Soroban mixer contract.

> Private payments should not require the user to understand every detail of zero-knowledge cryptography.

---

## 🛰️ System map

| Layer | Role |
|---|---|
| 🖥️ **Desktop app** | deposits, transfers, withdrawals, local vault, proof flow |
| 🔐 **Encrypted vault** | OS keyring-backed local storage for Mixer Identity and private notes |
| 🌲 **TreePIR server** | private Merkle path retrieval without revealing the selected note path |
| 📡 **Event server** | encrypted note and nullifier sync for recovery |
| 🧾 **RISC Zero prover** | local proof generation for private note ownership |
| 🧩 **Groth16 wrapper** | wraps RISC Zero receipts for on-chain verification |
| ⭐ **Soroban contract** | commitments, roots, nullifiers, verification, token movement |

---

## 🧠 Why it matters

Privacy can break outside the contract.

Stellar Mixer is built around the full privacy path:

- private notes instead of public wallet balances;
- TreePIR so Merkle path lookup does not reveal the note being spent;
- encrypted local storage instead of ordinary frontend state;
- encrypted event sync for note recovery;
- minimal on-chain logic for a smaller contract surface;
- payload-bound notes for private service payments and X-402-style flows.

---

## 💳 Private payments with context

A receiver should not know **who** paid.

But a service still needs to know **what** was paid for.

Stellar Mixer notes can carry encrypted payload data, allowing private payments for APIs, digital goods, infrastructure access, and future X-402-style service flows.

---

## 🚀 Repositories

| Repository | Purpose |
|---|---|
| [`stellar-mixer-desktop`](https://github.com/stellar-mixer/stellar-mixer-desktop) | Desktop client for the full mixer workflow |
| [`stellar-mixer-contract`](https://github.com/stellar-mixer/stellar-mixer-contract) | Soroban mixer contract |
| [`stellar-mixer-risc0-prover`](https://github.com/stellar-mixer/stellar-mixer-risc0-prover) | RISC Zero guest programs and image IDs |
| [`stellar-mixer-treepir-server`](https://github.com/stellar-mixer/stellar-mixer-treepir-server) | TreePIR server for private Merkle paths |
| [`stellar-mixer-event-server`](https://github.com/stellar-mixer/stellar-mixer-event-server) | Event server for encrypted notes and nullifiers |
| [`treepir-core`](https://github.com/stellar-mixer/treepir-core) | Generic TreePIR Rust core |
| [`treepir-client`](https://github.com/stellar-mixer/treepir-client) | Generic TreePIR HTTP client |
| [`risc0-groth16-wrapper-server`](https://github.com/stellar-mixer/risc0-groth16-wrapper-server) | RISC Zero receipt to Groth16 receipt wrapper |

---

## 🧪 Status

Stellar Mixer is currently a **testnet research prototype**.

It is not audited production infrastructure yet. Do not use it with real funds until the contract, prover flow, client storage, and server infrastructure have been independently reviewed.

---

## 📬 Contact

- Email: [`kostiksobol@bk.ru`](mailto:kostiksobol@bk.ru)
- Telegram: [`@kostiksobol`](https://t.me/kostiksobol)

<div align="center">

**Private payments. Public infrastructure. Stellar-native design.**

</div>
