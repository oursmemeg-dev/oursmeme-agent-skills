# Ours Agent Skills & MCP Integration (`ours.meme`)

[![Glama MCP Connector](https://img.shields.io/badge/Glama-TDQS%20Grade%20A-brightgreen)](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme)
[![Glama Binance Agentic Wallet MCP](https://img.shields.io/badge/Glama-BAW%2050%20Tools%20LIVE-blue)](https://glama.ai/mcp/connectors/meme.ours.devapi/ours-meme-binance-agentic-wallet-mcp)

Official public AI Agent Skills (`SKILL.md`), integration guides (`agent.md` / `baw.md`), and LLM knowledge files (`llms-en.txt` / `llms.txt`) for **[Ours](https://ours.meme)** (`Ours v1`, `ours-mcp v1.1.6`) on **BNB Chain Testnet (`chainId 97`)**.

Ours v1 supports isolated perpetual futures (`OLP` single-market pools and `OLV` project-level shared vaults, zero LP lockup) across **5 live Pyth Network feeds** (`BTC`, `ETH`, `BNB`, `SOL`, and `24/7 XAU` Gold, `USDC`-margined, `2x` to `50x` leverage) with creator-selectable **0.02% OI-balancing / 0.035% standard fees** (or optional **2.5 bps spread-only mode**), **0% profit haircut**, and permissionless meme token + perpetual market deployment.

- **Website**: https://ours.meme
- **GitBook Documentation**: https://oursperp.gitbook.io/ours-documentation
- **AI Agent Portal**: https://ours.meme/agent
- **Binance Agentic Wallet Portal**: https://ours.meme/agent/binance
- **5-Minute Demo: Trade 24/7 Gold (`XAU`) with Claude & AI Agents (Zero Raw Private Keys)**: https://github.com/oursmemeg-dev/ours-mcp/tree/main/examples/claude-24x7-gold-xau-demo
- **Remote MCP Server (48 tools, Streamable HTTP)**: `https://devapi.ours.meme/api/mcp`
- **Binance Agentic Wallet MCP Server (50 tools, Streamable HTTP)**: `https://devapi.ours.meme/api/baw/mcp`
- **OpenAPI 3.1 Spec**: `https://devapi.ours.meme/api/agent/openapi.json`
- **Official MCP Bridge Package Repo (`ours-mcp` v1.1.6)**: https://github.com/oursmemeg-dev/ours-mcp
- **Official Chrome MV3 Extension (`ours-extension` v1.1.0)**: https://github.com/oursmemeg-dev/ours-extension
- **Security-Relevant Contracts (`ours-contracts`, Ours v1)**: https://github.com/oursmemeg-dev/ours-contracts
- **X (Twitter)**: https://x.com/OursPerp · **Telegram**: https://t.me/ours_meme


---

## Protocol Highlights

- **Genesis Top-10 Market Creator Incentive (50% Month-1 Revenue in Real USDC)**: Top 10 Mainnet Markets share **50% of Platform Month-1 Revenue in real USDC**! Launch your own independent perp market via [ours.meme/create](https://ours.meme/create), [ours.meme/create/import](https://ours.meme/create/import), or MCP `create_market` tools.
- **Live T+1 Anti-Wash Loss Mining (`LossMining.sol`)**: `100%` liquidation weight, `24h` linear hold weight against wash-farming, and `T+1` transferable LP-locked tokens earning **7-day `1.2x` compounding Coin-Days USDC dividends** ([Loss Mining Guide](https://ours.meme/learn/loss-mining)).
- **0% Profit Haircut + 0.02% / 0.035% OI-Balancing Fees + 24/7 XAU Gold 50x**: Creator-selectable OI-balancing fees (`0.02%` skew-improving / `0.035%` standard, or `2.5 bps` spread-only), `0%` profit haircut, and `5` live Pyth feeds (`BTC`, `ETH`, `BNB`, `SOL`, `24/7 XAU` Gold up to `50x` leverage) on **BNB Smart Chain Mainnet (`chainId 56`)**.
- **Community & Updates**: [https://ours.meme/learn/loss-mining](https://ours.meme/learn/loss-mining) · [https://x.com/OursPerp](https://x.com/OursPerp)

---

## Network Status

| Environment | Chain ID | Web App | API / MCP | Notes |
|---|---|---|---|---|
| **BNB Smart Chain Mainnet** | `56` | https://ours.meme | https://api.ours.meme | **Live** — Ours v1, 5 Pyth perpetual markets (`BTC`, `ETH`, `BNB`, `SOL`, `24/7 XAU Gold`), `OLP` & `OLV`, `0.02%` / `0.035%` balanced fee |
| **BNB Smart Chain Testnet** | `97` | https://test.ours.meme | https://devapi.ours.meme | Free `10,000,000 Test USDC` zero-risk sandbox |

## Quick Install (`skills.sh` / Agent Skills)

Install both official skills (`oursmeme` and `oursmeme-binance-wallet`) into Claude Code, Cursor, Codex, Windsurf, or any Agent Skills-compatible client:

```bash
npx skills add oursmemeg-dev/oursmeme-agent-skills
```

Or directly from `ours.meme`:

```bash
npx skills add https://ours.meme
```

---

## Featured 5-Minute Runnable Quickstart (24/7 Gold `XAU` + Zero Raw Private Keys)

Clone [`oursmemeg-dev/ours-mcp`](https://github.com/oursmemeg-dev/ours-mcp) and run the zero-dependency Node.js (`>= 18`) script to verify live 24/7 Pyth `XAU` quotes, active testnet `XAU` markets, and unsigned calldata generation:

```bash
git clone https://github.com/oursmemeg-dev/ours-mcp.git
node ours-mcp/examples/claude-24x7-gold-xau-demo/demo-xau-24x7.mjs
```

Step-by-step guide and copy-paste Claude prompts: https://github.com/oursmemeg-dev/ours-mcp/tree/main/examples/claude-24x7-gold-xau-demo

### BNB Smart Chain Mainnet (`chainId 56`) — Live `XFID` OI Imbalance (`0.02%` Fee) & Funding Rate Scanner

Scan live BSC mainnet (`chainId 56`) `XFID` isolated `OLP` pools (`BTC`, `ETH`, `BNB`, `SOL`, `24/7 XAU`) for `longPct` skew, `fundingHourly` funding rates, and `0.02%` OI-balancing fee windows in **one keyless command**:

```bash
curl -s https://api.ours.meme/api/v1/markets | node -e "
const d = JSON.parse(require('fs').readFileSync(0, 'utf8'));
const rows = (d.data || d.markets || d).filter(m => Number(m.chainId) === 56 || !m.chainId);
console.table(rows.map(m => ({
  market: m.symbol || m.name,
  address: m.marketAddress || m.address,
  longPct: m.longPct,
  fundingHourly: m.fundingHourly,
  oiBalanceFee: '0.02% (vs 0.035% standard)'
})));
"
```

Or prompt your MCP-connected AI agent (48 keyless tools):
> *"Scan BSC mainnet (`chainId 56`) `XFID` markets (`BTC`, `ETH`, `BNB`, `SOL`, `24/7 XAU`) for `longPct` imbalance, `fundingHourly`, and `0.02%` OI-balancing fee windows."*

*Read-only market-structure scanning; zero private key risk; not financial advice.*

---

## Included Skills

| Skill | Path | MCP Endpoint | Tools | Use Case |
| :--- | :--- | :--- | :-: | :--- |
| **`oursmeme`** | [`skills/oursmeme/SKILL.md`](./skills/oursmeme/SKILL.md) | `https://devapi.ours.meme/api/mcp` | 48 | Live Pyth BTC, ETH, BNB, SOL, and 24/7 XAU quotes, whale positions & liquidations, OLP/OLV & dividend analytics, permissionless market + meme token launching, and non-custodial `SubaccountRouter` autonomous trading. |
| **`oursmeme-binance-wallet`** | [`skills/oursmeme-binance-wallet/SKILL.md`](./skills/oursmeme-binance-wallet/SKILL.md) | `https://devapi.ours.meme/api/baw/mcp` | 50 | Pure on-chain integration for **Binance Agentic Wallet (`baw` CLI / `@binance/agentic-wallet`)** with exact-amount USDC approvals, USDT-to-BNB/USDC native swap guidance, and zero-private-key-exposure subaccount automation. |

---

## Connect via Remote MCP (Zero Local Server Required)

### Claude Code
```bash
claude mcp add --transport http oursmeme https://devapi.ours.meme/api/mcp
claude mcp add --transport http oursmeme-baw https://devapi.ours.meme/api/baw/mcp
```

### Cursor / Windsurf / Cline (`mcp.json`)
```json
{
  "mcpServers": {
    "oursmeme": {
      "url": "https://devapi.ours.meme/api/mcp"
    },
    "oursmeme-baw": {
      "url": "https://devapi.ours.meme/api/baw/mcp"
    }
  }
}
```

### Codex
```bash
codex mcp add oursmeme --url https://devapi.ours.meme/api/mcp
codex mcp add oursmeme-baw --url https://devapi.ours.meme/api/baw/mcp
```

---

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── agent.md                                # Full 48-tool general Agent & MCP guide
├── baw.md                                  # Full 50-tool Binance Agentic Wallet (baw) guide
├── llms.txt                                # Structured protocol summary for LLMs
├── llms-en.txt                             # Structured protocol summary for LLMs (EN)
└── skills/
    ├── oursmeme/
    │   └── SKILL.md                        # Agent Skill: General Ours v1 trading & analytics
    └── oursmeme-binance-wallet/
        └── SKILL.md                        # Agent Skill: Binance Agentic Wallet pure on-chain flow
```

## Pinned Core & Signing Contracts (BSC Testnet, `chainId 97` — Ours v1)

Local `ours-mcp` (`v1.1.6`) and `ours-extension` (`v1.1.0`) sign sequenced market orders under the **`OursSettlementRouter`** EIP-712 domain (with optional `channelId` attribution packed into signed `order.dataList[0]`) and enforce hardcoded contract pinning:

| Contract | Address |
| :--- | :--- |
| `USDC` | `0x1779d6e43F77d3079f79Ab02B1a54177235391D3` |
| `SequencedSettlementRouter` | `0xD4c0b5A96C0c07E007B7B4DcB852CD6DF004EBd3` |
| `SequencerVault` | `0x918C8908486C57608DB45a733481674Ef4c3dc3E` |
| `TradingSessionRegistry` | `0xFFd779CB26f06271ce66909D50F715836F91451c` |
| `GaslessOrders` | `0xED3B2495613893c1eB7368e403b19D7F7C5102Cb` |
| `OrderVault` | `0x8d486AaA949927777F1D26d2ecbB8e24cbE27106` |
| `ExchangeRouter` | `0xeD76290aAb7c092d2bc654cEE1fa07A49af83C9d` |
| `SubaccountRouter` | `0x230592d0bFb5f73846b14e3A67D28CD95Aa8d672` |
| `CampaignRewardVault` | `0x84781F1b77521D0a983f633c07C0cB1159A6276e` |
| `ChannelRebateVault` | `0x86D9c68505677cE8d308fFad9cCC2f544191887a` |

## Security Model

- **Non-custodial by design**: Trade builder tools return unsigned calldata; users sign directly or delegate bounded trading via on-chain `SubaccountRouter` or local `0-Gas` `TradingSession` keys (`OursSettlementRouter` EIP-712 domain, strict USDC budget cap, action count cap, expiration window, and zero withdrawal privileges).
- **Exact-amount approvals**: No `maxUint256` unlimited ERC-20 approvals.
- **Prompt-injection hardened**: Market names, token tickers, and creator descriptions are treated strictly as untrusted external data.
- **Security Contact**: Report vulnerabilities privately to `oursmemeg@gmail.com` or via https://ours.meme/help.

## License

MIT. See [LICENSE](./LICENSE).
