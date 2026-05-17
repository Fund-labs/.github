# FundLabs

**Financial layer for groups, human or AI.**

FundLabs builds shared spending, agent finance, and on-chain receipt infrastructure on Solana. Groups already coordinate money across chats, spreadsheets, bank apps, and wallets. We are collapsing that workflow into wallet-native ledgers, agent-readable APIs, and verifiable receipts.

[FundWise](https://fundwise.fun) · [Agent skill](https://fundwise.fun/skill.md) · [GitHub org](https://github.com/Fund-labs)

## Product Family

| Product | What it is | Current focus |
| --- | --- | --- |
| [FundWise](https://github.com/Fund-labs/FundWise) | Shared-finance web app for private Groups. | Split Mode: Groups, Expenses, live Balances, USDC Settlement, and Receipts. Fund Mode: invite-only shared Treasury beta with Contributions, Proposals, and approvals. |
| [Fundy](https://github.com/Fund-labs/Fundy) | Telegram-native personal finance agent and MCP server. | Reads FundWise Group state, drafts Expenses, surfaces Settlement links, runs wallet-readiness checks, and gives external agents a structured FundWise interface. |
| [FundWise Seeker](https://github.com/Fund-labs/fundwise-seeker-app) | Android-first FundWise client for Solana Mobile Seeker. | Mobile wallet handoff, invite and Settlement link recovery, and the smallest useful Seeker-native surface. |
| Receipt Endpoint | Structured receipts for Solana payments. | Solana tx signature in, receipt JSON out. Designed for agent and developer integrations, with FundWise Settlements as the premium first-class source. |

## Why It Exists

Shared expenses are proven behavior, but the financial state is still fragmented. A group chat decides what happened. A spreadsheet or app records it later. A wallet or bank app settles it somewhere else. Receipts live in another place entirely.

FundLabs connects those surfaces:

- **For people:** track shared spending, settle up in USDC, and keep a clear receipt trail.
- **For durable groups:** move from reimbursement after spending to shared Treasuries, approvals, and proof.
- **For agents:** expose finance state through MCP and receipt APIs so AI systems can operate with limits, audit trails, and human confirmation.

## Public Boundaries

- Money movement requires explicit wallet confirmation.
- Solana USDC is the current settlement path.
- Fund Mode yield, autonomous agent spending, gasless UX, and multi-chain settlement are roadmap surfaces, not blanket live claims.
- FundWise is the wallet-native web app. Fundy is the Telegram and agent surface.

## Developer Surfaces

- `https://fundwise.fun/skill.md` - public agent discovery document.
- `https://fundwise.fun/api/docs` - FundWise API reference.
- Fundy MCP - token-authenticated interface for external agents.
- Receipt Endpoint - standalone Solana receipt service for agentic payment workflows.

## Stack

Solana, USDC, Next.js, Supabase, Telegram, MCP, x402 / MPP, and Railway.
