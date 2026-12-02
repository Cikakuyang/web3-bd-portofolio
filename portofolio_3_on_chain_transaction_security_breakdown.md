# 🛡️ On-Chain Transaction & Security Breakdown (Operational Proof of Work)

**Author:** Fawwaz | Web3 Business Development & Hybrid Prototyper  
**Networks Analyzed:** Base Mainnet & Ethereum Sepolia Testnet  
**Purpose:** Demonstrate end-to-end understanding of on-chain execution, gas mechanics, smart contract state transitions, block explorer verification, and operational wallet hygiene.

---

## 🔍 Case Study 1: Live DEX Swap Execution on Base Mainnet (Aerodrome Finance)

To validate real-world automated market maker (AMM) fee structures and Layer 2 execution efficiency, a live swap transaction was executed and audited on Base Mainnet.

* **Network:** Base Mainnet (Chain ID: `8453`)
* **Protocol Interacted:** Aerodrome Finance Router (`aerodrome.finance`)
* **Wallet Address:** `0x89Cf57b8A7d9676050E5CBA609bdF76dEF0C3A6C`
* **Action Executed:** Swap `0.001 ETH` $\rightarrow$ `USDC`
* **Block Explorer Verification:** Verified via [Basescan](https://basescan.org/address/0x89Cf57b8A7d9676050E5CBA609bdF76dEF0C3A6C)

### Technical & Business Breakdown
1. **Transaction Lifecycle:**
   * **Wallet Signature (`eth_sendTransaction`):** Signed locally via MetaMask EOA; private keys never left the client environment.
   * **Router Contract Execution:** The Aerodrome Router contract routed `0.001 ETH` into the `WETH/USDC` liquidity pool, automatically deducting the protocol swap fee (`0.05%–0.30%`) before returning `USDC` to the sender.
   * **Layer 2 Gas Efficiency:** Total network gas fee settled at **<$0.03** (compared to $5–$20+ on Ethereum L1), proving Base's viability for high-frequency B2B and micro-settlement use cases.
2. **BD Takeaway:**
   * Automated smart contract fee collection eliminates manual invoicing and counterparty default risk—forming the exact economic blueprint applied in the **Broker Escrow dApp**.

---

## ⚙️ Case Study 2: Smart Contract Deployment & Escrow Settlement on Sepolia Testnet

To test B2B deal settlement without risking mainnet capital, a custom Solidity escrow contract (`MilestoneBrokerEscrow`) was compiled, deployed, and tested end-to-end on Sepolia Testnet.

* **Network:** Ethereum Sepolia Testnet (Chain ID: `11155111`)
* **Contract Address:** `0x2fac625d25c5F138E765a4C22CBD13DA32C1c578`
* **Block Explorer Verification:** [Sepolia Etherscan Contract Page](https://sepolia.etherscan.io/address/0x2fac625d25c5F138E765a4C22CBD13DA32C1c578)

### State Machine & Security Controls Verified
1. **State 1 — Locking Funds (`fundDeal`):**
   * Buyer deposits ETH into the contract vault; `totalAmount` is recorded on-chain and locked against double-funding (`require(totalAmount == 0)`).
2. **State 2 — Automated Commission Split (`releaseMilestone1` & `releaseMilestone2`):**
   * Upon milestone approval, the contract enforces a `noReentrant` mutex lock, calculates a **5% broker fee** and **95% seller payout**, and executes atomic transfers via low-level `.call{value: ...}("")` checks.
3. **State 3 — Immutability & Cancellation Guard (`refundRemaining`):**
   * Once cancelled (`isCancelled = true`) or fully settled (`milestone2Paid = true`), further state-changing calls revert automatically—preventing replay or unauthorized fund extraction.

---

## 🔐 Operational Security & Wallet Hygiene Protocol

In Web3 Business Development and brokerage operations, operational security (OpSec) protects both company treasuries and client trust. The following strict controls are practiced:

1. **Strict Wallet Segregation (3-Tier Architecture):**
   * **Tier 1 — Cold / Vault Wallet:** Long-term capital storage; never interacts with experimental dApps or unverified contracts.
   * **Tier 2 — Operational / Mainnet Research Wallet (`0x89Cf...3A6C`):** Funded strictly with small working capital (~$10–$20 ETH/USDC) for live protocol testing and fee verification.
   * **Tier 3 — Testnet / Dev Wallet (`0xE730...D767`):** Dedicated exclusively to Remix IDE deployments, Ethers.js frontend testing, and testnet faucets.
2. **Signature vs. Transaction Verification:**
   * Always distinguish between off-chain message signing (`personal_sign` / EIP-712 login) and on-chain state-mutating transactions (`approve`, `setApprovalForAll`, `transfer`).
   * Never grant unlimited (`MaxUint256`) ERC-20 token approvals to unverified frontends; regularly audit and revoke stale allowances via **Revoke.cash**.
3. **Phishing & Domain Verification:**
   * Bookmark official protocol URLs (DefiLlama, Basescan, Aerodrome) rather than clicking sponsored search links or unsolicited Telegram/X links.
   * Cross-check contract addresses against official protocol documentation and block explorer verification badges before executing transactions.