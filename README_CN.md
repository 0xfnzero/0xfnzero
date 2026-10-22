<div align="center">
    <h1>Fnzero Community</h1>
    <h3><em>开源 SDK、基础设施与开发者工具</em></h3>
</div>

<p align="center">
    <strong>专注于 Solana、BSC 与 Robinhood Chain 交易基础设施、DEX 事件解析、实时数据流、钱包安全、AI 开发者工具和应用的开源团队。</strong>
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

## 重点方向

| 方向 | 我们在做什么 |
| --- | --- |
| Solana 交易 SDK | Rust、TypeScript、Go、Python SDK，覆盖 Pump.fun、PumpSwap、Bonk、Raydium、Meteora、Jito、SWQoS 和 Bot 执行链路。 |
| EVM 交易 SDK | BSC 与 Robinhood Chain 交易和解析 SDK，覆盖交易构建、签名、报价、交易提交和实时 Feed。 |
| 实时数据 | Yellowstone gRPC、Jito ShredStream、RPC 交易、账户数据和 DEX 事件的解析与流式工具。 |
| 钱包安全 | Solana 与 EVM 跨平台钱包、加密密钥库、dApp 浏览器、DeFi 和多签工具。 |
| 基础设施 | Solana RPC 安装脚本、ShredStream 部署、性能压测、IDL 目录、示例和运维指南。 |
| AI 开发者工具 | Codex、Claude Code、Cursor 相关教程与 Agent 技能，服务 Solana Bot 开发。 |

## 联系方式

- Website: [fnzero.dev](https://fnzero.dev/)
- Telegram 社区: [t.me/fnzero_group](https://t.me/fnzero_group)
- Discord: [discord.gg/vuazbGkqQE](https://discord.gg/vuazbGkqQE)
- 商务合作: [t.me/xyz_0xfnzero](https://t.me/xyz_0xfnzero)

## 公开项目

以下列出当前公开且未归档的原创项目，不包含 Fork 仓库和本主页仓库。

### Solana 交易 SDK 与 Bot

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [sol&#8209;trade&#8209;sdk](https://github.com/0xfnzero/sol-trade-sdk) | Rust | 低延迟 Solana DEX 交易 SDK，支持 Pump.fun、PumpSwap、Bonk、Raydium、Meteora、Jito 和 SWQoS 通道。 |
| [sol&#8209;trade&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/sol-trade-sdk-nodejs) | TypeScript | Solana DEX 交易 Bot TypeScript SDK，与 Rust SDK 保持能力对齐。 |
| [sol&#8209;trade&#8209;sdk&#8209;golang](https://github.com/0xfnzero/sol-trade-sdk-golang) | Go | Solana DEX 交易 Bot Go SDK，支持多协议执行链路。 |
| [sol&#8209;trade&#8209;sdk&#8209;python](https://github.com/0xfnzero/sol-trade-sdk-python) | Python | Solana DEX 异步交易 Python SDK，适合策略和 Bot 快速开发。 |
| [pumpfun&#8209;sdk](https://github.com/0xfnzero/pumpfun-sdk) | Rust | Pump.fun SDK，支持创建代币、买卖、日志、Yellowstone gRPC 订阅和多通道交易提交。 |
| [sol&#8209;trade&#8209;router&#8209;sdk](https://github.com/0xfnzero/sol-trade-router-sdk) | Rust | 基于 Pinocchio 的 Solana 链上多跳交易路由与 SDK，支持无需 RPC 的交易热路径。 |
| [trading&#8209;bot&#8209;proxy](https://github.com/0xfnzero/trading-bot-proxy) | Rust / TypeScript | 交易 Bot proxy，提供 Unix Socket + Protobuf 事件流、HTTP 交易命令和 TypeScript 参考 Bot。 |
| [trading&#8209;bot&#8209;ts](https://github.com/0xfnzero/trading-bot-ts) | TypeScript | PumpSwap 跟单 Bot，包含连续买入检测、止盈、止损和 proxy 集成。 |
| [fnzero&#8209;examples](https://github.com/0xfnzero/fnzero-examples) | Rust | Pump.fun、PumpSwap、Yellowstone gRPC、ShredStream、SWQoS 和 SafeKey 流程的可运行示例。 |

### Solana 流式数据、解析与数据资产

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [solana&#8209;streamer](https://github.com/0xfnzero/solana-streamer) | Rust | 基于 parser、Yellowstone gRPC、Jito ShredStream 和 RPC 解析的 DEX 事件流 SDK。 |
| [sol&#8209;parser&#8209;sdk](https://github.com/0xfnzero/sol-parser-sdk) | Rust | Solana DEX 事件解析核心，覆盖 Yellowstone gRPC、Jito ShredStream、RPC 交易和账户数据。 |
| [sol&#8209;parser&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/sol-parser-sdk-nodejs) | TypeScript | Solana DEX 事件和账户数据 TypeScript parser SDK。 |
| [sol&#8209;parser&#8209;sdk&#8209;golang](https://github.com/0xfnzero/sol-parser-sdk-golang) | Go | Solana DEX 事件 Go parser SDK。 |
| [sol&#8209;parser&#8209;sdk&#8209;python](https://github.com/0xfnzero/sol-parser-sdk-python) | Python | Solana DEX 事件 Python parser SDK。 |
| [sol&#8209;shred&#8209;sdk](https://github.com/0xfnzero/sol-shred-sdk) | Rust | 支持原始 shred 解码、ShredStream 接入，以及 PumpFun、PumpSwap、Raydium、Orca 和 Meteora 等 DEX 事件解析。 |
| [grpc&#8209;benchmark](https://github.com/0xfnzero/grpc-benchmark) | Rust | 延迟压测 CLI，支持 Yellowstone gRPC 与 gRPC、Shred 与 Shred、gRPC 与 Shred 对比。 |
| [solana&#8209;program&#8209;idls](https://github.com/0xfnzero/solana-program-idls) | IDLs | Pump.fun、PumpSwap、Raydium、Meteora、Orca 和 SDK 集成所需 Program IDL 目录。 |

### 钱包、基础设施与运维

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [FnzSafe](https://github.com/0xfnzero/FnzSafe) | Rust / TypeScript | 支持 macOS、Windows、iOS 和 Android 的 Solana 与 EVM 钱包，提供加密密钥库、dApp 浏览器、交易信号、DeFi 和 Squads 多签。 |
| [solana&#8209;rpc&#8209;install](https://github.com/0xfnzero/solana-rpc-install) | Shell | Ubuntu Solana RPC 节点安装脚本，覆盖 Jito Solana / Agave、Yellowstone gRPC、NVMe 调优、快照和监控。 |
| [jito&#8209;shredstream&#8209;install](https://github.com/0xfnzero/jito-shredstream-install) | Shell | 面向验证节点、RPC 节点、交易 Bot 和 parser 基础设施的 Jito ShredStream proxy 安装脚本。 |
| [ServerReport](https://github.com/0xfnzero/ServerReport) | Docs | 低成本 Solana RPC 裸金属服务器硬件、服务商、地区和稳定性取舍记录。 |
| [k8s&#8209;notes](https://github.com/0xfnzero/k8s-notes) | Shell | kubeadm、Docker、Flannel 网络和 Nginx 示例相关 Kubernetes 笔记与脚本。 |

### BSC 与 EVM 交易

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [four&#8209;trading&#8209;sdk](https://github.com/0xfnzero/four-trading-sdk) | TypeScript | FOUR.meme BNB Smart Chain 代币交易 SDK，支持创建、买卖、报价、滑点检查和事件监听。 |
| [pancakeswap&#8209;sdk](https://github.com/0xfnzero/pancakeswap-sdk) | TypeScript | PancakeSwap V2 SDK，支持 swap、流动性管理、价格报价、AMM 工具和事件监听。 |
| [bsc&#8209;trade&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/bsc-trade-sdk-nodejs) | TypeScript | 统一的 BSC FOUR.meme 与 PancakeSwap V2 交易 SDK，支持签名、私有交易提交和交易流。 |
| [bsc&#8209;trade&#8209;sdk&#8209;golang](https://github.com/0xfnzero/bsc-trade-sdk-golang) | Go | BSC 交易 SDK，支持离线构建交易、签名、nonce 管理和多中继提交。 |
| [bsc&#8209;parser&#8209;sdk&#8209;nodejs](https://github.com/0xfnzero/bsc-parser-sdk-nodejs) | TypeScript | 低延迟 BSC 解析 SDK，支持 calldata、日志、交易回执和实时交易流。 |
| [bsc&#8209;parser&#8209;sdk&#8209;golang](https://github.com/0xfnzero/bsc-parser-sdk-golang) | Go | 支持并发处理的低延迟 BSC calldata、日志和交易流解析 SDK。 |

### Robinhood Chain SDK 与基础设施

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [rbh&#8209;trade&#8209;sdk](https://github.com/0xfnzero/rbh-trade-sdk) | Go | Robinhood Chain 交易 SDK，支持发射平台与路由 calldata、v3/v4 swap、本地报价、费用校验和 Pons V2。 |
| [rbh&#8209;parser&#8209;sdk](https://github.com/0xfnzero/rbh-parser-sdk) | Go | Robinhood Chain 解析 SDK，支持 Sequencer Feed、BlockRazor Direct Feed、发射平台回执、calldata 意图和 Uniswap v4/V2 swap。 |
| [robinhood&#8209;feed&#8209;benchmark](https://github.com/0xfnzero/robinhood-feed-benchmark) | Go | Robinhood Chain Nitro Feed 压测工具，比较 WebSocket Feed 的首次到达延迟、覆盖率、胜率、延迟分位数和吞吐量。 |
| [robinhood&#8209;rpc&#8209;install](https://github.com/0xfnzero/robinhood-rpc-install) | Shell | Robinhood Chain RPC 安装脚本，支持 Nitro、快照初始化、WSS、Docker、NVMe 和 Linux 调优。 |

### AI 与开发者自动化

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [AI&#8209;Code&#8209;Tutorials](https://github.com/0xfnzero/AI-Code-Tutorials) | Docs | Claude Code 和 OpenAI Codex 双语教程，覆盖安装、CLI 工作流、MCP、Agent、代码审查和提示词。 |
| [solana&#8209;bot&#8209;dev&#8209;skills](https://github.com/0xfnzero/solana-bot-dev-skills) | Shell | 面向 Codex、Claude Code、Cursor 等 AI 编程 Agent 的 Solana 交易 Bot 开发技能。 |
| [YiSphere](https://github.com/0xfnzero/YiSphere) | Python | AI 易经、八字、六爻、黄历、取名和择日应用。 |

### 应用与生产力工具

| 项目 | 技术栈 | 简介 |
| --- | --- | --- |
| [glideframe](https://github.com/0xfnzero/glideframe) | Swift | 本地优先的 macOS 录屏与演示编辑器，基于 SwiftUI 和 ScreenCaptureKit，采用开放的项目格式。 |
| [gps&#8209;locator](https://github.com/0xfnzero/gps-locator) | Kotlin | 面向开发者与 QA 的 Android 模拟 GPS 和位置模拟工具，支持 GPX/KML 路线、加密同步和 ADB 多设备控制。 |
