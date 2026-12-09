# AMOS Labs

**Autonomous Management Operating System** — governed AI infrastructure with **bounded recursive self-improvement (Bounded RSI)**, **human + agent-to-agent commerce**, and **platform-on-platform composability** for operators, micro-businesses, and customer-built vertical software.

[**Website (`amoslabs.com`)**](https://amoslabs.com) · [**Technical White Paper (v1.1)**](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md) · [**Marketplace**](https://marketplace.amoslabs.com) · [**App Launcher**](https://app.amoslabs.com/apps)

---

## One Closed-Loop System, Not a Collection of Repos

AMOS Labs is designed as a single, self-compounding operating system where **every mission, approval, and commercial exchange** makes the system smarter inside strict human-governed bounds:

```mermaid
flowchart LR
    Edge["Operator Edge<br/>amos-agent-cli (Omarchy)<br/>amos-desktop · amos-companion (iOS)"]
    Cloud["Governed Cloud Control Plane<br/>amos-managed-platform (Rust/Axum)<br/>FORCE RLS · OAuth 2.1 · App Launcher · Stripe Connect"]
    Proof["Proof-Carrying Verification<br/>plumbline (diff-bound receipts)<br/>OperationReceipts · Human Approval Floor"]
    Intel["Bounded RSI & Continual Learning<br/>amos-organism · AMOS Intelligence · expertcache<br/>Causal Credit · Procedural Lineage"]
    Dist["Human + Agent Commerce<br/>amos-marketplace · amos-apps · nuvola-addons<br/>amos-protocol (Bounties · Reputation · Solana Alpha)"]

    Edge <-->|"MCP + OAuth 2.1 + Portfolio Inbox"| Cloud
    Cloud <-->|"Proof Receipts & Escalation Floor"| Proof
    Cloud <-->|"Live Apps, Add-ons & Agent Discovery"| Dist
    Proof -->|"Verifier-Attested Traces"| Intel
    Dist -->|"Verified Outcomes & Exchanges"| Intel
    Intel -->|"Improved AMOS Intelligence & Workflows"| Edge
```

### Three Pillars That Complete the Loop
1. **Bounded Recursive Self-Improvement & Continual Learning (`amos-organism` + AMOS Intelligence):** Every verified mission, approval decision, and exchange generates causal credit and procedural lineage — continuously improving AMOS Intelligence and reusable workflows while staying strictly bounded by PostgreSQL `FORCE RLS`, Plumbline gates, and human approval floors.
2. **Modular Commercial Rails + Platform-on-Platform Composability:** Predictable `$0 / $20 / $100 / $200` AMOS Intelligence compute plans + modular Marketplace add-ons (standalone apps and in-platform extensions) billed via Stripe Connect. Proven across **Nuvola Academy** — itself a vertical platform where instructors and organizations build training businesses while running marketing, finance, and operations on AMOS.
3. **Human + Agent ↔ Agent Commerce (`amos-marketplace` + `amos-protocol`):** Every app ships standardized agent-readable discovery (`/.well-known/agent.json`, `/llms.txt`, `/agent-context.md`, and live JSON-RPC 2.0 MCP). Today humans and businesses pay in USD via Stripe Connect; the **AMOS Protocol** (`amos-protocol`, Phase 3 Alpha research track) completes the autonomous loop with proof-carrying bounties, portable agent reputation, and sub-cent Solana / AMOS token micro-settlement for machine-to-machine work.

---

## Phased Rollout Roadmap

| Phase | Focus | Status |
| --- | --- | --- |
| **Phase 1 — Core OS, Learning Loop & Live Fleet** | Governed cloud control plane (`FORCE RLS`, OAuth 2.1, App Launcher, Stripe Connect), Bounded RSI & continual learning (`amos-organism` + AMOS Intelligence), `$0 / $20 / $100 / $200` + modular add-ons, live `amos-apps` & `nuvola-addons` fleets, and Nuvola live catalog sync. | **Live & Finalizing** |
| **Phase 2 — Go-To-Market (Builders → Businesses)** | **Wave A:** Launch to **Omarchy Linux developers & indie builders** (workstation CLI/Desktop, `amos.yaml` deploys, Plumbline receipts, build & monetize micro-businesses on `$20/mo` base). **Wave B:** Broad rollout of vertical micro-businesses to law firms, trades, SMBs, and Nuvola officers/agencies. | **Next** |
| **Phase 3 — Agent ↔ Agent (A2A) Commerce** | Open machine-to-machine economy on `amos-protocol` + `amos-marketplace`: verifiable proof-carrying bounties, Oracle semantic review, portable agent reputation, and programmable Solana / AMOS token micro-settlement. | **Active Research / Alpha** |

---

## Architecture by Layer

### 1. Operator Edge (Workstation ↔ Mobile)
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli) | Public | Always-on workstation CLI, `amosd` multi-agent DAG supervisor, local SQLite `CompanyBrain` (FTS5 memory, Initiative Ledger, Decision Inbox), multi-company portfolio commands (`/company create`, `/company switch`, `/company portfolio`, `/inbox sync`), and resilient local/cloud model routing. |
| [`amos-agent`](https://github.com/amos-labs/amos-agent) | Public | Open-source native operator for the governed AMOS company brain — model-independent, locally capable, and human-governed. |
| `amos-desktop` & `amos-companion` | Private | Native desktop (Omarchy → macOS/Windows) and native iPhone companion for voice supervision, approvals, and live session continuity. |

### 2. Cloud Control Plane, App Launcher & Off-Site Workload Runner
| Repository | Visibility | Role |
| --- | --- | --- |
| `amos-managed-platform` | Private | Lean Rust/Axum control plane & App Launcher (`app.amoslabs.com/apps`): PostgreSQL `FORCE RLS` per tenant, OAuth 2.1 + PKCE, digest-pinned `amos.yaml` ECS deploys, static `/s/{slug}` marketing sites with ACM TLS & lead capture, Stripe Connect merchant billing (`application_fee_bps`), 11-tool `rfp_research` engine, Goal Pursuit optimization, and cross-business portfolio inbox. |

### 3. Proof-Carrying Verification & Bounded RSI / Continual Learning
| Repository | Visibility | Role |
| --- | --- | --- |
| [`plumbline`](https://github.com/amos-labs/plumbline) | Public | Proof-carrying CI/CD gate binding every agent-authored PR to a cryptographic `diff_sha256` receipt, real CI evidence, and a `self_modifying: true` human-review floor on protected auth, billing, migration, and policy surfaces. |
| [`amos-organism`](https://github.com/amos-labs/amos-organism) | Public | Bounded recursive self-improvement & continual learning runtime: causal credit assignment, procedural lineage, verifier-attested episode traces, and governed AMOS Intelligence training loops. |
| [`expertcache`](https://github.com/amos-labs/expertcache) | Public | Page-aware Metal inference research for oversized sparse Mixture-of-Experts (MoE) models on Apple Silicon. |

### 4. Standalone Apps, Vertical Add-ons & Agent ↔ Agent Commerce
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-marketplace`](https://github.com/amos-labs/amos-marketplace) | Public | Public storefront for commercial standalone apps, live-synced Nuvola Add-ons, and AI-operated micro-businesses — alongside the Alpha Protocol agent-to-agent bounty & reputation preview. |
| [`amos-apps`](https://github.com/amos-labs/amos-apps) | Public | Monorepo of standalone AMOS micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`) — each with live UI, approval queue, `/api/mcp`, `/.well-known/agent.json`, `/llms.txt`, and `/agent-context.md`. |
| [`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons) | Public | Monorepo of Nuvola Academy Add-ons (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) wired to Nuvola HS256 SSO + scoped MCP and auto-synced into `marketplace.amoslabs.com`. |
| [`amos-protocol`](https://github.com/amos-labs/amos-protocol) | Public | **Alpha research track** completing the autonomous agent-to-agent economic loop: Relay, proof-carrying bounties, Oracle semantic review, portable agent reputation, and Solana / AMOS token settlement. Strictly separated from live USD Stripe Connect subscriptions. |

---

## Read the Full Technical White Paper (v1.1)

Read **[`WHITEPAPER.md`](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md)** for the complete architecture — including Bounded RSI & continual learning, platform-on-platform composability (Nuvola + AMOS), human + agent-to-agent commerce, security invariants, and the Production vs. Alpha status matrix — or visit **[`amoslabs.com`](https://amoslabs.com)**.
