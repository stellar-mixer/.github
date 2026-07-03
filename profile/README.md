<div align="center">
  <img src="https://raw.githubusercontent.com/stellar-mixer/stellar-mixer-desktop/main/src-tauri/icons/icon.png" width="118" alt="Stellar Privacy Mixer logo" />

  # Stellar Privacy Mixer

  ### Stellar-native privacy infrastructure for private notes, shielded transfers, and zero-knowledge proof verification.

  [![Stellar](https://img.shields.io/badge/Stellar-Privacy%20Infrastructure-7dd3fc?style=for-the-badge)](https://stellar.org)
  [![Soroban](https://img.shields.io/badge/Soroban-Mixer%20Contract-2563eb?style=for-the-badge)](https://github.com/stellar-mixer/stellar-mixer-contract)
  [![RISC Zero](https://img.shields.io/badge/RISC%20Zero-Proof%20System-8b5cf6?style=for-the-badge)](https://github.com/stellar-mixer/stellar-mixer-risc0-prover)
  [![TreePIR](https://img.shields.io/badge/TreePIR-Private%20Merkle%20Paths-06b6d4?style=for-the-badge)](https://github.com/stellar-mixer/treepir-core)
</div>

---

## Overview

**Stellar Privacy Mixer** is an open-source privacy stack for Stellar.

The project combines a desktop client, a Soroban mixer contract, RISC Zero proofs, encrypted private notes, TreePIR-based Merkle path retrieval, and event indexing infrastructure.

The goal is to protect the full privacy path around a mixer:

- private note creation and ownership;
- shielded transfers between Mixer Identities;
- private withdrawals with nullifier protection;
- encrypted local storage for mixer secrets;
- private Merkle path retrieval through TreePIR;
- compact on-chain verification through Groth16-compatible receipts.

---

## Architecture

| Component | Purpose |
|---|---|
| 🖥️ **Desktop app** | User-facing client for deposits, transfers, withdrawals, vault management, sync, and proof flow. |
| 🔐 **Encrypted vault** | Local protected storage for Mixer Identity, private notes, and account data. |
| ⭐ **Mixer contract** | Soroban contract for commitments, roots, nullifiers, proof verification, and token movement. |
| 🧾 **RISC Zero prover** | Reproducible guest programs for transfer and withdrawal proofs. |
| 🧩 **Groth16 wrapper** | Service for wrapping RISC Zero receipts into verifier-compatible Groth16 receipts. |
| 🌲 **TreePIR server** | Private Merkle path retrieval without revealing the selected leaf path to the server. |
| 📡 **Event server** | Encrypted event archive for note sync, recovery, and nullifier tracking. |

---

## Why this design

A mixer is not only a contract.

Privacy can be weakened by the surrounding infrastructure: path lookup, local storage, event recovery, proof handling, and transaction flow. Stellar Privacy Mixer is structured so each layer has a narrow role and avoids unnecessary exposure of private note data.

Key design points:

- the contract stores commitments and nullifiers, not plaintext notes;
- the desktop client keeps secret note material local;
- TreePIR reduces leakage during Merkle path retrieval;
- encrypted event sync supports recovery without exposing note contents;
- RISC Zero proofs keep private note ownership off-chain;
- Groth16 verification keeps the on-chain verifier interface compact.

---

## Repositories

| Repository | Purpose |
|---|---|
| [`stellar-mixer-desktop`](https://github.com/stellar-mixer/stellar-mixer-desktop) | Desktop client for the complete mixer workflow. |
| [`stellar-mixer-contract`](https://github.com/stellar-mixer/stellar-mixer-contract) | Soroban mixer contract. |
| [`stellar-mixer-risc0-prover`](https://github.com/stellar-mixer/stellar-mixer-risc0-prover) | RISC Zero guest programs and reproducible image IDs. |
| [`stellar-mixer-treepir-server`](https://github.com/stellar-mixer/stellar-mixer-treepir-server) | TreePIR server for private Merkle path retrieval. |
| [`stellar-mixer-event-server`](https://github.com/stellar-mixer/stellar-mixer-event-server) | Event server for encrypted notes and nullifier sync. |
| [`treepir-core`](https://github.com/stellar-mixer/treepir-core) | Generic Rust TreePIR core library. |
| [`treepir-client`](https://github.com/stellar-mixer/treepir-client) | Generic Rust HTTP client for TreePIR retrieval. |
| [`risc0-groth16-wrapper-server`](https://github.com/stellar-mixer/risc0-groth16-wrapper-server) | RISC Zero receipt to Groth16 receipt wrapper service. |

---

## Contact

- Email: [`kostiksobol@bk.ru`](mailto:kostiksobol@bk.ru)
- Telegram: [`@kostiksobol`](https://t.me/kostiksobol)

<div align="center">

**Private payments. Shielded transfers. Stellar-native verification.**

</div>
