# TrustFree-Decentralized-Freelance-Escrow-Platform
Trustless freelance marketplace on Ethereum. Smart contract escrow, soulbound reputation tokens, on-chain dispute resolution. Built with Solidity, Hardhat, Node.js, MongoDB, React, and ethers.js.

## Tech Stack

- **Solidity 0.8.20** — FreelanceEscrow, RepToken (soulbound ERC-20), DisputeResolver
- **Hardhat** — local blockchain, testing, deployment
- **Node.js + Express** — REST API, JWT auth (SIWE), event listeners
- **MongoDB** — job listings, users, disputes
- **React + Vite** — marketplace UI
- **ethers.js v6** — wallet + contract interaction
- **MetaMask** — wallet authentication

## Features

- 🔒 **Escrow State Machine** — Created → Funded → Submitted → Released / Disputed / Refunded
- 🏅 **Soulbound Reputation** — Non-transferable REP tokens minted on job completion
- ⚖️ **On-chain Dispute Resolution** — Jury-based arbitration via DisputeResolver contract
- 🔐 **Sign-In with Ethereum (SIWE)** — Wallet-based auth, no passwords
- 📦 **IPFS Deliverables** — Work submitted as IPFS content hashes
- 💸 **2.5% Platform Fee** — Transparent, deducted on-chain at release

## Project Structure
