### Blockchain Engineer · Smart Contract Security · Decentralized Storage

**Founder** @ **[Guild Audits]((https://github.com/GuildAudits))** · EVM Smart Contracts (Solidity) · IPFS · Arweave · TypeScript & Python

I build and secure EVM systems that anchor data on-chain and verify it against decentralized storage. My work covers Solidity registries and escrows, content-addressed storage pipelines (IPFS, Arweave), and the TypeScript clients that verify everything trustlessly. I also review contracts for a living through **Guild Audits**, so security shapes how I design from day one.

---

### What I Work On

- **On-Chain Verification (Solidity / EVM)**
  Attestation registries, escrow mechanisms, and verifiable data pipelines in Solidity (`^0.8.24`) that anchor hashes and CIDs on-chain, with `viem` + TypeScript clients for trustless verification.
- **Decentralized Storage**
  Content-addressed architectures across **IPFS** and **Arweave**, with deterministic checksum verification and EVM pointer anchoring. Experience with Filecoin as well. *(Remove if untrue.)*
- **Smart Contract Security**
  Manual review, threat modeling, Slither static analysis, and stateful fuzz/invariant testing in Foundry. Focus areas: reentrancy, signature replay, access-control edge cases, and economic exploits.
- **Tooling & Automation**
  Python and TypeScript utilities, CLIs, and AI-assisted analysis workflows for auditing and off-chain automation. Rust for high-throughput execution systems.

---

### Selected Repositories & Research

| Project | Focus | Overview |
| :--- | :--- | :--- |
| **[`verif-chain-ipfs`](https://github.com/DavidErameh/verif-chain-ipfs)**| EVM + IPFS | On-chain file attestation registry on Sepolia anchoring SHA-256 digests and IPFS CIDs, with a `viem` + TypeScript trustless verification client. |
| **[`perma-archive-sdk`](https://github.com/DavidErameh/perma-archive-sdk)** | | Arweave | Provider-agnostic TypeScript storage adapter and CLI for permanent Arweave archiving (via Irys) with checksum verification and EVM pointer anchoring. |
| **[`evm-storage-audit`](https://github.com/DavidErameh/evm-storage-audit)** | Security | Guild Audits review of a decentralized storage payment escrow: Foundry exploit PoCs, Slither diagnostics, and an invariant-tested hardened implementation. |
|  **[`SOL-DEXs-ARBITRAGE`](https://github.com/DavidErameh/SOL-DEXs-ARBITRAGE)**| Rust / Solana | Cross-DEX liquidity scanner and atomic arbitrage bot built for high-throughput on-chain execution. |
| **[`attest-registry`](https://github.com/DavidErameh/attest-registry)** | Solidity · Python · TS | Trustless document attestation registry with Solidity `0.8.24` contracts, a FastAPI + PostgreSQL indexer & SIWE/IPFS proxy, and a Next.js + `viem` client for in-browser 4 MiB chunked SHA-256 verification. |

---

### How I Work

- **Least privilege:** I use only the access a project needs. No production servers, no private keys.
- **Security first:** Invariant tests, static analysis, and threat modeling before anything goes near mainnet.
- **Approval-gated deploys:** Testnet first, mainnet only with the client's sign-off.
- **Professional by default:** Git-based workflow, clear written communication, and comfortable under NDA and IP-assignment terms.

---

### Technical Stack

- **Smart Contracts & Security:** Solidity, Foundry (`forge`, `cast`, `anvil`), Hardhat, Slither, Echidna, EIP-712, OpenZeppelin
- **Decentralized Storage:** IPFS (Pinata / Kubo), Arweave (Irys), Filecoin
- **Languages & Backend:** TypeScript, Python, Rust, Node.js, Go, JSON-RPC, GraphQL
- **Web3 Clients & Frontend:** `viem`, `wagmi`, `ethers.js`, React, Next.js

---

### Connect
- **Security Audits & Advisory:** [Guild Audits](https://YOUR_GUILD_AUDITS_LINK)
- **X / Twitter:** [@YOUR_HANDLE](https://x.com/YOUR_HANDLE)
- **Contact:** `eramehdave@gmail.com` · Telegram: `@daviderameh`
