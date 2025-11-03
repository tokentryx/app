# Tokentry — Multi-chain Token Creator (BNB Smart Chain, Ethereum, Polygon, Arbitrum, Avalanche, Base)

Tokentry is a no-code ERC-20 token generator for **BNB Chain / BNB Smart Chain (BSC)** and five other EVM networks:
**Ethereum, Polygon, Arbitrum, Avalanche, and Base**. It supports wallet-based, non-custodial deployment and explorer
verification. Optional support for **opBNB** is available.

## Supported Networks
- **BNB Smart Chain (BSC)** — Mainnet `56`, Testnet `97`
- **Ethereum** — Mainnet `1`, Sepolia `11155111`
- **Polygon** — Mainnet `137`, Amoy `80002`
- **Arbitrum One** — `42161`, Arbitrum Sepolia `421614`
- **Avalanche C-Chain** — `43114`, Fuji `43113`
- **Base** — `8453`, Base Sepolia `84532`
- (Optional) **opBNB** — `204` (Mainnet), `5611` (Testnet)

> Note: Dapp supports multiple chains; **BNB Smart Chain (BSC)** is first-class and used in examples per BNB Chain listing requirements.

## Quick Start
1. `npm install`
2. Copy `.env.example` → `.env` and set RPC URLs + PRIVATE_KEY
3. Deploy: `npx hardhat run scripts/deploy.js --network bscTestnet` (or any network below)

## License
MIT
