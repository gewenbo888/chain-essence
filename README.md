# Chain Essence · 链之本质

A first-principles system for understanding blockchain and trustless systems. 9 modules from "the trust problem" to a deep dive on Psy Protocol's ZK approach to trust-minimized cross-chain bridges.

## Modules

1. **Problem Layer** — 4 problems blockchain solves (trust, double-spending, centralized failure, coordination costs)
2. **Blockchain Fundamentals** — blocks, hashes, consensus + a live SVG of a 5-block chain
3. **Smart Contract Evolution** — Bitcoin Script → Mastercoin → Ethereum/EVM → DeFi → L2/ZK rollups, with a working Solidity example
4. **The Trade-off Layer** — the trilemma (decentralization × scalability × security) and two related trade-offs
5. **Trust Spectrum** — 8 systems plotted on a trust gradient from internal database → ZK trustless bridge
6. **Cross-Chain Problem** — why bridges fail (3 approaches), the $2.5B+ losses, and what trustless bridges look like
7. **Psy Protocol Deep Dive** — full architecture, deposit/withdrawal flow SVG, comparison with multisig bridges, links to public PsyProtocol GitHub repos
8. **Evolution Timeline** — 7 anchor events from 2008 Bitcoin whitepaper to 2024+ trustless bridges
9. **Trust Simulator** — 5-slider interactive model: committee size, threshold, ZK %, TVL, attacker resourcefulness → trust score, attack EV, failure mode, latency

## Features

- **Bilingual EN ↔ 中文** instant toggle, localStorage-persisted
- **Live SVG diagrams**: chain visualization, trust spectrum gradient, Psy Protocol flow
- **Real Psy Protocol references** — only public PsyProtocol GitHub repos linked (psy-doge-solana-bridge, doge-light-client, sp1-dogecoin-scrypt-hash, doge-on-solana, psy-prover/compiler/sdk)
- **Honest framing** — disclaimer notes architecture is summarized from public sources; canonical specs deferred to repos

## Stack

Plain HTML + CSS + vanilla JS — single-file, zero build, Vercel static hosting. IBM Plex Serif/Sans + JetBrains Mono on a teal/gold/rose technical palette.

## Links

- **Live:** [chain.psyverse.fun](https://chain.psyverse.fun)
- **Vercel:** [chain-essence.vercel.app](https://chain-essence.vercel.app)
- **GitHub:** [github.com/gewenbo888/chain-essence](https://github.com/gewenbo888/chain-essence)

## About

Part of the [Psyverse](https://psyverse.fun) portfolio by [Gewenbo](https://psyverse.fun) (戈文波).
