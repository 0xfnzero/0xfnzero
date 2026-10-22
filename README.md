<div align="center">
    <h1>Fnzero Community</h1>
    <h3><em>Open-source SDKs, infrastructure and developer tools</em></h3>
</div>

<p align="center">
    <strong>Open-source team building Solana, BSC, and Robinhood Chain trading infrastructure, DEX event parsers, real-time data streams, wallets, AI developer tools, and apps.</strong>
</p>

<p align="center">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
    <a href="https://github.com/0xfnzero/0xfnzero"><img src="https://img.shields.io/github/stars/0xfnzero/0xfnzero?style=social" alt="GitHub stars"></a>
    <a href="https://github.com/0xfnzero/0xfnzero/network"><img src="https://img.shields.io/github/forks/0xfnzero/0xfnzero?style=social" alt="GitHub forks"></a>
</p>

<p align="center">
    <img src="https://img.shields.io/badge/Open_Source-2EA44F?style=for-the-badge" alt="Open Source">
</p>

<p align="center">
    <a href="https://github.com/0xfnzero/0xfnzero/blob/main/README_CN.md">中文</a> |
    <a href="https://github.com/0xfnzero/0xfnzero/blob/main/README.md">English</a> |
    <a href="https://fnzero.dev/">Website</a> |
    <a href="https://t.me/fnzero_group">Telegram</a> |
    <a href="https://discord.gg/vuazbGkqQE">Discord</a>
</p>

## Focus Areas

| Area | What we build |
| --- | --- |
| Solana trading SDKs | Rust, TypeScript, Go, and Python SDKs for Pump.fun, PumpSwap, Bonk, Raydium, Meteora, Jito, SWQoS, and bot execution flows. |
| EVM trading SDKs | BSC and Robinhood Chain trading and parser SDKs for transaction building, signing, quotes, submission, and real-time feeds. |
| Real-time data | Parsers and streaming tools for Yellowstone gRPC, Jito ShredStream, RPC transactions, account data, and DEX events. |
| Wallet security | Cross-platform Solana and EVM wallets, encrypted keystores, dApp browsing, DeFi, and multisig tools. |
| Infrastructure | Solana RPC installers, ShredStream deployment scripts, benchmark tools, IDL catalogs, examples, and operational guides. |
| AI developer tooling | AI coding tutorials and agent skills for Codex, Claude Code, Cursor, and Solana bot development. |

## Contact

- Website: [fnzero.dev](https://fnzero.dev/)
- Telegram: [t.me/fnzero_group](https://t.me/fnzero_group)
- Discord: [discord.gg/vuazbGkqQE](https://discord.gg/vuazbGkqQE)
- Business: [t.me/xyz_0xfnzero](https://t.me/xyz_0xfnzero)

## Public Projects

The list below covers current public, non-archived original projects, excluding forks and this profile repository.

### Solana Trading SDKs and Bots

| Project | Stack | Description |
| --- | --- | --- |
| [sol&#8209;trade&#8209;sdk](https://github.com/0xfnzero/sol-trade-sdk) | Rust | Low-latency Solana DEX trading SDK for Pump.fun, PumpSwap, Bonk, Raydium, Meteora, Jito, and SWQoS lanes. |
| [sol&#8209;trade&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/sol-trade-sdk-nodejs) | TypeScript | TypeScript SDK for Solana DEX trading bots with Rust SDK parity. |
| [sol&#8209;trade&#8209;sdk&#8209;golang](https://github.com/0xfnzero/sol-trade-sdk-golang) | Go | Go SDK for Solana DEX trading bots and multi-protocol execution. |
| [sol&#8209;trade&#8209;sdk&#8209;python](https://github.com/0xfnzero/sol-trade-sdk-python) | Python | Async Python SDK for Solana DEX trading bots and strategy development. |
| [pumpfun&#8209;sdk](https://github.com/0xfnzero/pumpfun-sdk) | Rust | Pump.fun SDK with token create, buy/sell, logs, Yellowstone gRPC subscriptions, and transaction submission lanes. |
| [sol&#8209;trade&#8209;router&#8209;sdk](https://github.com/0xfnzero/sol-trade-router-sdk) | Rust | Pinocchio on-chain multi-hop Solana trade router and SDK with a zero-RPC hot path. |
| [trading&#8209;bot&#8209;proxy](https://github.com/0xfnzero/trading-bot-proxy) | Rust / TypeScript | Trading bot proxy with Unix Socket + Protobuf event streams, HTTP trade commands, and a TypeScript reference bot. |
| [trading&#8209;bot&#8209;ts](https://github.com/0xfnzero/trading-bot-ts) | TypeScript | PumpSwap follow-trading bot with consecutive-buy detection, take-profit, stop-loss, and proxy integration. |
| [fnzero&#8209;examples](https://github.com/0xfnzero/fnzero-examples) | Rust | Runnable examples for Pump.fun, PumpSwap, Yellowstone gRPC, ShredStream, SWQoS, and SafeKey flows. |

### Solana Streaming, Parsing, and Data

| Project | Stack | Description |
| --- | --- | --- |
| [solana&#8209;streamer](https://github.com/0xfnzero/solana-streamer) | Rust | DEX event streaming SDK over parser, Yellowstone gRPC, Jito ShredStream, RPC parsing, and bot-friendly filters. |
| [sol&#8209;parser&#8209;sdk](https://github.com/0xfnzero/sol-parser-sdk) | Rust | Parser core for Solana DEX events from Yellowstone gRPC, Jito ShredStream, RPC transactions, and account data. |
| [sol&#8209;parser&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/sol-parser-sdk-nodejs) | TypeScript | TypeScript parser SDK for Solana DEX events and account data. |
| [sol&#8209;parser&#8209;sdk&#8209;golang](https://github.com/0xfnzero/sol-parser-sdk-golang) | Go | Go parser SDK for Solana DEX events. |
| [sol&#8209;parser&#8209;sdk&#8209;python](https://github.com/0xfnzero/sol-parser-sdk-python) | Python | Python parser SDK for Solana DEX events. |
| [sol&#8209;shred&#8209;sdk](https://github.com/0xfnzero/sol-shred-sdk) | Rust | Raw shred decoding, ShredStream ingestion, and multi-DEX event parsing for PumpFun, PumpSwap, Raydium, Orca, and Meteora. |
| [grpc&#8209;benchmark](https://github.com/0xfnzero/grpc-benchmark) | Rust | Latency benchmark CLI for Yellowstone gRPC vs gRPC, Shred vs Shred, and gRPC vs Shred comparisons. |
| [solana&#8209;program&#8209;idls](https://github.com/0xfnzero/solana-program-idls) | IDLs | Program IDL catalog for Pump.fun, PumpSwap, Raydium, Meteora, Orca, and SDK integrations. |

### Wallet, Infrastructure, and Operations

| Project | Stack | Description |
| --- | --- | --- |
| [FnzSafe](https://github.com/0xfnzero/FnzSafe) | Rust / TypeScript | Solana and EVM wallet for macOS, Windows, iOS, and Android with encrypted keystores, a dApp browser, trading signals, DeFi, and Squads multisig. |
| [solana&#8209;rpc&#8209;install](https://github.com/0xfnzero/solana-rpc-install) | Shell | Solana RPC node installer for Ubuntu with Jito Solana / Agave, Yellowstone gRPC, NVMe tuning, snapshots, and monitoring. |
| [jito&#8209;shredstream&#8209;install](https://github.com/0xfnzero/jito-shredstream-install) | Shell | Jito ShredStream proxy installation scripts for validators, RPC nodes, trading bots, and parser infrastructure. |
| [ServerReport](https://github.com/0xfnzero/ServerReport) | Docs | Bare metal server notes for low-cost Solana RPC node hardware, providers, regions, and stability tradeoffs. |
| [k8s&#8209;notes](https://github.com/0xfnzero/k8s-notes) | Shell | Kubernetes notes and scripts for kubeadm setup, Docker install, Flannel networking, and Nginx examples. |

### BSC and EVM Trading

| Project | Stack | Description |
| --- | --- | --- |
| [four&#8209;trading&#8209;sdk](https://github.com/0xfnzero/four-trading-sdk) | TypeScript | SDK for FOUR.meme token trading on BNB Smart Chain: create, buy/sell, price quotes, slippage checks, and event monitoring. |
| [pancakeswap&#8209;sdk](https://github.com/0xfnzero/pancakeswap-sdk) | TypeScript | PancakeSwap V2 SDK with swaps, liquidity management, price quotes, AMM utilities, and event monitoring. |
| [bsc&#8209;trade&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/bsc-trade-sdk-nodejs) | TypeScript | Unified FOUR.meme and PancakeSwap V2 trading SDK with signing, private submission, and transaction streams on BSC. |
| [bsc&#8209;trade&#8209;sdk&#8209;golang](https://github.com/0xfnzero/bsc-trade-sdk-golang) | Go | BSC SDK for offline transaction building, signing, nonce management, and multi-relay submission. |
| [bsc&#8209;parser&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/bsc-parser-sdk-nodejs) | TypeScript | Low-latency BSC parser for calldata, logs, receipts, and real-time transaction streams. |
| [bsc&#8209;parser&#8209;sdk&#8209;golang](https://github.com/0xfnzero/bsc-parser-sdk-golang) | Go | Concurrent BSC parser for low-latency calldata, log, and transaction stream parsing. |

### Robinhood Chain SDKs and Infrastructure

| Project | Stack | Description |
| --- | --- | --- |
| [rbh&#8209;trade&#8209;sdk](https://github.com/0xfnzero/rbh-trade-sdk) | Go | Robinhood Chain trading SDK for launchpad and router calldata, v3/v4 swaps, local quotes, fee validation, and Pons V2. |
| [rbh&#8209;parser&#8209;sdk](https://github.com/0xfnzero/rbh-parser-sdk) | Go | Robinhood Chain parser for Sequencer Feed, BlockRazor Direct Feed, launchpad receipts, calldata intents, and Uniswap v4/V2 swaps. |
| [robinhood&#8209;feed&#8209;benchmark](https://github.com/0xfnzero/robinhood-feed-benchmark) | Go | Robinhood Chain Nitro Feed benchmark comparing WebSocket feeds by first-arrival latency, coverage, win rate, percentiles, and throughput. |
| [robinhood&#8209;rpc&#8209;install](https://github.com/0xfnzero/robinhood-rpc-install) | Shell | Robinhood Chain RPC installer with Nitro, snapshot bootstrap, WSS, Docker, NVMe, and Linux tuning. |

### AI and Developer Automation

| Project | Stack | Description |
| --- | --- | --- |
| [AI&#8209;Code&#8209;Tutorials](https://github.com/0xfnzero/AI-Code-Tutorials) | Docs | Bilingual AI coding tutorials for Claude Code and OpenAI Codex: setup, CLI workflows, MCP, agents, code review, and prompts. |
| [solana&#8209;bot&#8209;dev&#8209;skills](https://github.com/0xfnzero/solana-bot-dev-skills) | Shell | Agent skills for Codex, Claude Code, Cursor, and other AI coding agents building Solana trading bots. |
| [YiSphere](https://github.com/0xfnzero/YiSphere) | Python | AI I Ching, BaZi, Liu Yao, Huangli, naming, and date-selection application. |

### Apps and Productivity Tools

| Project | Stack | Description |
| --- | --- | --- |
| [glideframe](https://github.com/0xfnzero/glideframe) | Swift | Local-first macOS screen recorder and demo editor built with SwiftUI and ScreenCaptureKit, with an open project format. |
| [gps&#8209;locator](https://github.com/0xfnzero/gps-locator) | Kotlin | Android mock GPS and location simulator for developers and QA, with GPX/KML routes, encrypted sync, and ADB multi-device control. |
