# AMOS Platform & Commercial Ecosystem Architecture

This document covers the concrete runtime, deployment, agent-discovery, and commercial product architecture of the AMOS ecosystem. For the foundational alignment thesis, anti-Goodharting & anti-monopoly design (`protocol-math` + `amos-oracle`), threat model, and deterministic `adapterAutoPromotion.js` gates, read **[`WHITEPAPER.md` (v1.3)](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md)**.

- **Commercial Website & Pricing:** [https://amoslabs.com](https://amoslabs.com) · [https://amoslabs.com/pricing](https://amoslabs.com/pricing)
- **Strategy:** [https://amoslabs.com/strategy](https://amoslabs.com/strategy)
- **Live Marketplace & Organism Observatory:** [https://marketplace.amoslabs.com](https://marketplace.amoslabs.com) · [https://marketplace.amoslabs.com/organism](https://marketplace.amoslabs.com/organism)
- **Cloud App Launcher:** [https://app.amoslabs.com/apps](https://app.amoslabs.com/apps)

---

## 1. Operator Edge (`amos-agent-cli`, `amos-agent`, `amos-desktop`, `amos-companion`)

Day-to-day supervision happens across open-source (`Apache-2.0`), local-first workstation and mobile clients rather than a monolithic web dashboard:

- **Workstation (`amos-agent-cli` + `amosd` + `amos-desktop`):**
  - Routes across local workstation models and frontier cloud models (Claude, Codex, GPT, Qwen) with a persistent multi-agent DAG supervisor (`amosd`).
  - Maintains a durable local SQLite **`CompanyBrain`** (`amos_brain.sqlite3`) with tenant-scoped FTS5 memories (`company:<tenant_id>`), an Initiative Ledger, a unified Decision Inbox, and bounded offline caches.
  - Supports multi-company portfolio operations directly from CLI or Desktop (`/company create`, `/company switch` with single-tenant OAuth token rotation and role recapping, `/company portfolio`, and `/inbox sync`) plus hardware-bound `AMOS-DESKTOP-APPROVAL-V1` `Ed25519` approval signing inside a 2-pane split coding cockpit.
- **Mobile (`amos-companion`):**
  - Open-source native iOS companion connected to cloud continuity streams (`routes/companion.rs`) for voice supervision, Action Button invocation, Live Activities, FTS5 continuity search, and mobile approvals.

---

## 2. Lean Governed Cloud Control Plane & App Launcher (`amos-managed-platform`)

Built in Rust/Axum on PostgreSQL 16 + Redis + AWS ECS, `amos-managed-platform` serves strictly as the **multi-tenant control plane, App Launcher (`https://app.amoslabs.com/apps`), and off-site workload runner** — cleanly decoupled from standalone vertical app UIs:

- **Strict Multi-Tenancy (`FORCE RLS`):** Every tenant table enforces PostgreSQL Row-Level Security inside fail-closed `tenant_tx(&db, tenant_id)` transactions.
- **Zero-Exposure Credential Vault (`connection_call`):** OAuth and API credentials stay encrypted server-side and never enter model prompts or edge clients.
- **Two Native Deployment Surfaces:**
  - **Standalone Container Apps (`amos.yaml`):** Digest-pinned ECS Fargate deploys (supporting single-app repos and monorepos via `dockerfile: apps/<slug>/Dockerfile`), automatically registered in `app.amoslabs.com/apps`.
  - **Hosted Static Sites (`/s/{slug}` + Custom Domains):** Landing pages with automated ACM TLS, first-party `{AMOS_V}/{AMOS_SRC}` attribution into Stripe Payment Links, lead capture (`POST /s/{slug}/_amos/lead`), and closed-loop Goal Pursuit experiments.
- **Deterministic Vertical Engines:** Includes built-in high-leverage engines such as the **11-tool `rfp_research` engine** and 4 deterministic, proof-receipted automation templates (`rfp_opportunity_monitor`, `rfp_amendment_monitor`, `rfp_evidence_monitor`, `rfp_research_dispatch`).
- **Stripe Connect Merchant Engine:** Dedicated `/webhooks/stripe/connect`, bounded platform fee (`application_fee_bps`), attribution-preserving Payment Links (`merchant_checkout_link`), and deduplicated `growth_events` accounting across initial checkouts, renewal MRR (`invoice.paid`), and refunds (`charge.refunded`).
- **Organism Integration Endpoints:** Serves live signed Strategy Gene procedures (`GET /api/v1/apps/procedures`) and ingests consent-verified, KMS-signed operational episodes (`POST /api/v1/apps/episodes`).

---

## 3. Two Commercial Product Shapes & Mandatory Agent-Readable Discovery

Every commercial product in the ecosystem follows one of two product shapes and ships a standardized **Agent-Readable Discovery Contract** so AMOS or any external AI agent can inspect and operate it over MCP:

1. **In-Platform Add-ons / Extensions:** Enabled directly inside a host platform (e.g., Nuvola Academy `/addons` via RFC 7519 `HS256` SSO + scoped MCP, or AMOS Workspace automation packs) with zero separate login, explicit scope consent, and instant kill switches.
2. **Standalone Complete Apps:** Independent vertical web apps with their own UI, domain, and workflow ([`amos-apps`](https://github.com/amos-labs/amos-apps), Roofline, SmileWise), deployed on AMOS ECS via `amos.yaml`, launched from `app.amoslabs.com/apps`, and backed by AMOS collections, Stripe Connect, and MCP.

### Mandatory Agent-Readable Contract
Shipped by every micro-business in `amos-apps`, `nuvola-addons`, and `amos-marketplace`:
- `/.well-known/agent.json` — machine-readable Agent Card (product shape, pricing, MCP tools, auth/scope contract, governance rails, and ecosystem links)
- `/llms.txt` — concise AI + human orientation summary
- `/agent-context.md` — operational runbook for autonomous agents operating the app
- `/api/mcp` (or `/api/nuvola/mcp`) — live JSON-RPC 2.0 MCP server (`initialize`, `tools/list`, `tools/call`)
- `/api/health` — standardized health probe for ECS deploy verification and `/organism` live fleet checks

---

## 4. Platform-on-Platform Composability (Nuvola Academy + AMOS)

**Nuvola Academy** demonstrates platform-on-platform composability in regulated production:
- Nuvola is a vertical SaaS platform where law-enforcement academies, agencies, and instructors run training businesses (2,500+ active officers, agency seat subscriptions, enterprise academy licenses, TCOLE compliance cycles, and an automated 80/20 instructor revenue pool).
- Nuvola connects directly to **AMOS** for marketing, financial intelligence, compliance operations, and continual learning — while exposing its own **Nuvola Add-ons Marketplace** (`HS256` SSO `nuvola:plugin:launch` + scoped MCP `nuvola:plugin:call`).
- Nuvola publishes a canonical catalog feed (`GET /addons/catalog.json`) that **auto-syncs into `marketplace.amoslabs.com`** (5-minute ISR revalidation), keeping Nuvola `/dashboard/addons` and AMOS Marketplace synchronized from one source of truth.

---

## 5. Commercial Compute Plans vs. Protocol Research Track

AMOS maintains a strict boundary between live USD commercial software and the long-game decentralized protocol track:

- **Commercial USD Layer (Live Today — [`amoslabs.com/pricing`](https://amoslabs.com/pricing)):**
  - Predictable compute tiers (`$0` Free · `$20/mo` Base · `$100/mo` Pro · `$200/mo` Max) with zero-markup BYO-AI support on every tier, paired with modular Marketplace apps and vertical add-ons billed in USD via Stripe Connect.
- **Decentralized Bounty & Settlement Research Track ([`amos-protocol`](https://github.com/amos-labs/amos-protocol) — Alpha):**
  - Develops machine-to-machine bounty coordination (`amos-relay`), integer emission & anti-monopoly payout bounds (`protocol-math`), semantic & RSI-risk proof review (`amos-oracle`), and Anchor 0.31.1 Solana programs (`amos-solana`) under **"volume first, then rails"** — kept completely separate from USD subscription billing.
