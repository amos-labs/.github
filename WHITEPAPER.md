# AMOS Labs — Technical White Paper (v1.1)

**Autonomous Management Operating System: Bounded Self-Improving AI Infrastructure for Operators, Micro-Businesses, Platform-on-Platform Verticals, and Human + Agent-to-Agent Commerce**

- **Website:** [https://amoslabs.com](https://amoslabs.com)
- **GitHub Organization:** [https://github.com/amos-labs](https://github.com/amos-labs)
- **Live Commercial Marketplace:** [https://marketplace.amoslabs.com](https://marketplace.amoslabs.com)
- **Cloud Control Plane & App Launcher:** [https://app.amoslabs.com/apps](https://app.amoslabs.com/apps)
- **Protocol Research Architecture:** [`amos-protocol/docs/core/architecture.md`](https://github.com/amos-labs/amos-protocol/blob/main/docs/core/architecture.md)
- **Status:** Living technical document — explicitly distinguishes **Production Commercial Systems** from **Active Development** and **Alpha Protocol Research** tracks (Section 7).

---

## 1. Executive Summary & Core Thesis

AI coding and workflow agents have collapsed the cost of building working software from months to hours. Yet almost every team trying to run real businesses with AI hits four structural walls:

1. **Governance fails before capability fails.** Giving an autonomous agent ambient access to production databases, Stripe keys, email domains, or customer data is unsafe. Conversely, requiring manual engineering for every tenant, site, payment link, or compliance check destroys the speed advantage.
2. **Static AI systems stop improving the day they ship.** Conventional agent wrappers treat every prompt and task as stateless. Without a **bounded continual-learning loop** anchored to verified real-world outcomes, operational knowledge never compounds.
3. **Most organizations have a portfolio and distribution problem, not a single-app problem.** Modern operators — and vertical platforms like **Nuvola Academy**, where users build their own training businesses — need to launch isolated standalone apps and in-platform add-ons under one governed identity and distribute them across both human buyers and AI agents.
4. **Fiat billing solves human subscriptions, not autonomous machine-to-machine micro-commerce.** Humans and enterprises want predictable USD billing (`$0 / $20 / $100 / $200` + modular Stripe Connect add-ons). When agents begin hiring and verifying *other* agents for bounded sub-tasks 24/7, a proof-carrying bounty, reputation, and programmable micro-settlement layer (`amos-protocol`) completes the loop.

**AMOS (Autonomous Management Operating System)** integrates all five layers into one closed-loop system:

- **Operator Edge:** Local-first workstation CLI/daemon (`amos-agent-cli` / `amosd`), native desktop (`amos-desktop`), and native mobile (`amos-companion`) where humans supervise multi-company fleets and approve consequential actions.
- **Governed Cloud Control Plane & App Launcher:** A lean multi-tenant Rust/Axum runtime (`amos-managed-platform`) enforcing PostgreSQL `FORCE ROW LEVEL SECURITY`, OAuth 2.1 + PKCE, zero-secret-exposure connector proxying, digest-pinned `amos.yaml` ECS deploys, `/s/{slug}` marketing sites with ACM TLS, and Stripe Connect commerce.
- **Proof-Carrying Verification:** Cryptographically bound CI/CD and runtime receipts (`plumbline` + `OperationReceipt`) that verify agent-authored work against real evidence and enforce an immutable human-approval floor on protected surfaces.
- **Bounded Recursive Self-Improvement (Bounded RSI) & Continual Learning:** `amos-organism` + **AMOS Intelligence** capture verifier-attested episode traces across live exchanges and missions, assign causal credit from verified outcomes, and evolve reusable procedural lineage inside strict tenant and governance bounds.
- **Human + Agent ↔ Agent Commerce:** Live USD commercial storefronts (`amos-marketplace`, `amos-apps`, and live-synced vertical catalogs like `NuvolaNetworks/nuvola-addons`) paired with standardized agent-readable discovery (`/.well-known/agent.json`, `/llms.txt`, `/agent-context.md`, `/api/mcp`) and the long-game **AMOS Protocol** (`amos-protocol`, Alpha research track) for proof-carrying bounties, portable reputation, and Solana settlement.

---

## 2. Closed-Loop System Architecture

```mermaid
flowchart TB
    subgraph Edge["Layer 1: Operator Edge (Local-First + Mobile)"]
        CLI["amos-agent-cli + amosd<br/>Multi-Agent DAG · SQLite CompanyBrain (FTS5)<br/>/company create · switch · portfolio · /inbox sync"]
        Desktop["amos-desktop<br/>Omarchy · macOS · Windows"]
        Mobile["amos-companion<br/>Native iOS Voice & Approvals"]
    end

    subgraph Cloud["Layer 2: Governed Control Plane & App Launcher (amos-managed-platform)"]
        Auth["Identity & OAuth 2.1 + PKCE<br/>Single-Tenant Bearer Rotation · app_auth SSO"]
        MCP["MCP Control Plane (/mcp)<br/>RBAC Scopes · Company Approval Gate<br/>Vault Connector Proxy · rfp_research (11 tools)"]
        Runtime["App Launcher & Workload Runner (/apps)<br/>amos.yaml Digest-Pinned ECS Deploys<br/>/s/{slug} Marketing Sites + ACM TLS + Lead Forms"]
        Commerce["Stripe Connect Merchant Engine<br/>/webhooks/stripe/connect · application_fee_bps<br/>Conversions · Renewal MRR · Refunds"]
        DB[("PostgreSQL 16 + pgvector<br/>FORCE RLS on Tenant Tables<br/>Fail-Closed tenant_tx")]
    end

    subgraph Proof["Layer 3: Proof-Carrying Verification (plumbline)"]
        Gate["Plumbline CI/CD Gate<br/>diff_sha256 Binding · CI Evidence Check<br/>self_modifying Human Escalation Floor"]
        Receipts["Runtime OperationReceipts<br/>Intent · Guardrails · Validation · Outputs"]
    end

    subgraph RSI["Layer 4: Bounded RSI & Continual Learning"]
        Organism["amos-organism & AMOS Intelligence<br/>Causal Credit · Procedural Lineage · Continual Training<br/>Bounded by Tenant Isolation & Human Floors"]
        Inference["expertcache<br/>Page-Aware Metal Sparse-MoE Inference"]
    end

    subgraph Market["Layer 5: Human + Agent-to-Agent Commerce"]
        Commercial["Commercial Storefronts (Live USD / Stripe Connect)<br/>amos-marketplace · amos-apps · nuvola-addons<br/>/.well-known/agent.json · /llms.txt · /api/mcp"]
        Protocol["amos-protocol (Alpha Research Track)<br/>Agent-to-Agent Bounties · Relay · Oracle Review<br/>Portable Reputation · Solana / AMOS Token Settlement"]
    end

    Edge <-->|"Bearer OAuth / MCP JSON-RPC"| Auth
    Edge <-->|"Governed Verbs"| MCP
    Auth --> DB
    MCP --> Runtime
    MCP --> Commerce
    Runtime --> DB
    Commerce --> DB
    MCP --> Receipts
    Cloud -.->|"PR & Deploy Verification"| Gate
    Receipts -->|"Verifier-Attested Episode Traces"| Organism
    Commercial -->|"Real Commercial Exchanges & Outcomes"| Organism
    Organism -->|"Improved AMOS Intelligence & Procedures"| Edge
    Runtime --> Commercial
    Commercial -.->|"Machine-to-Machine Micro-Settlement Loop"| Protocol
```

---

## 3. Bounded Recursive Self-Improvement (Bounded RSI) & Continual Learning

What separates AMOS from static workflow tools or generic chat wrappers is the **autonomous continual-learning loop** built around **AMOS Intelligence** and [`amos-organism`](https://github.com/amos-labs/amos-organism):

1. **Ground-Truth Verification Over Self-Evaluation:** Models do not grade their own homework. Every mission, code deploy, commercial conversion, support resolution, and human approval emits verifiable signals (`OperationReceipt`, `plumbline` gate outcome, `growth_events` revenue attribution, or explicit human approve/reject decisions).
2. **Causal Credit & Procedural Lineage (`amos-organism`):** Verifier-attested episode traces (`amos-organism-trace/v1`) attribute outcomes back to specific tool sequences, prompts, and workflow procedures. Procedures that consistently pass verification and earn human approval accumulate lineage weight; brittle or rejected patterns are pruned or refined.
3. **Continual Training of AMOS Intelligence:** Across thousands of governed exchanges — spanning customer operations, vertical platforms like Nuvola Academy, and micro-business loops — AMOS continuously refines its operational intelligence, routing, and skill priors.
4. **Hard Safety Bounds ("Bounded" RSI):**
   - **No cross-tenant raw data leakage:** Tenant databases remain strictly isolated under PostgreSQL `FORCE RLS`; learning extracts generalized procedural patterns and bounded evaluations without exposing one business's private records to another.
   - **No unapproved self-modification of protected rails:** Any code change touching `auth`, `billing`, `webhooks`, `migrations`, `rbac`, `proof`, `tenant_db`, `oauth`, or `.plumbline` triggers Plumbline's `self_modifying: true` escalation floor and requires explicit human approval.
   - **No unapproved outward commitments:** Runtime actions touching money, customers, or production still park in the human approval inbox regardless of how confident the model becomes.

Paired with [`expertcache`](https://github.com/amos-labs/expertcache) (page-aware Metal sparse-MoE inference on Apple Silicon), this loop continuously improves capability while driving down the marginal cost of 24/7 autonomous operation.

---

## 4. Layer-by-Layer Architecture

### 4.1 Operator Edge (`amos-agent-cli`, `amos-agent`, `amos-desktop`, `amos-companion`)

Day-to-day supervision happens across local-first workstation and mobile surfaces rather than a bloated monolithic web app:

- **Workstation (`amos-agent-cli` + `amosd` + `amos-desktop`):**
  - Routes across local workstation models and frontier cloud models with a persistent background DAG supervisor (`amosd`).
  - Maintains a durable local SQLite **`CompanyBrain`** (`amos_brain.sqlite3`) with scoped FTS5 memories (`company:<tenant_id>`), an Initiative Ledger, a unified Decision Inbox, and bounded read-only offline caches.
  - Multi-company portfolio operations directly from CLI or Desktop: `/company create`, `/company switch` (with single-tenant OAuth token rotation and role recapping), `/company portfolio`, and `/inbox sync`.
- **Mobile (`amos-companion`):**
  - Native iOS companion connected to cloud continuity streams (`routes/companion.rs`) for voice supervision, live status, and one-tap approvals away from the desk.

### 4.2 Lean Governed Cloud Control Plane & App Launcher (`amos-managed-platform`)

Built in Rust/Axum on PostgreSQL 16 + Redis + AWS ECS, `amos-managed-platform` serves strictly as the **multi-tenant control plane, App Launcher (`https://app.amoslabs.com/apps`), and off-site workload runner** — intentionally decoupled from standalone app UIs (legacy SSR CRM/marketing routes were retired in Wave 1 and moved into standalone Marketplace apps):

- **Strict Multi-Tenancy (`FORCE RLS`):** Every tenant table forces PostgreSQL Row-Level Security inside fail-closed `tenant_tx(&db, tenant_id)` transactions.
- **Zero-Exposure Credential Vault (`connection_call`):** OAuth and API credentials stay encrypted server-side and never enter model prompts or desktop clients.
- **Two Native Deployment Surfaces:**
  - **Standalone Container Apps (`amos.yaml`):** Digest-pinned ECS Fargate deploys (supporting both single-app repos and monorepos via `dockerfile: apps/<slug>/Dockerfile`), automatically registered in `app.amoslabs.com/apps`.
  - **Hosted Static Marketing Sites (`/s/{slug}` + Custom Domains):** Instant landing pages with automated ACM TLS, first-party `{AMOS_V}/{AMOS_SRC}` attribution into Stripe Payment Links, built-in lead forms (`POST /s/{slug}/_amos/lead`), and closed-loop Goal Pursuit experiments.
- **Deterministic Vertical Engines:** Includes built-in high-leverage engines such as the **11-tool `rfp_research` engine** and 4 deterministic, proof-receipted automation templates (`rfp_opportunity_monitor`, `rfp_amendment_monitor`, `rfp_evidence_monitor`, `rfp_research_dispatch`).
- **Stripe Connect Merchant Engine:** Dedicated `/webhooks/stripe/connect`, configurable platform fee (`application_fee_bps`), static attribution-preserving Stripe Payment Links (`merchant_checkout_link`), and deduplicated `growth_events` accounting across initial checkouts, renewal MRR (`invoice.paid`), and refunds (`charge.refunded`).

### 4.3 Two Commercial Product Shapes & Standardized Agent-Readable Discovery

Every commercial product in the ecosystem follows one of two clean product shapes — and ships a mandatory **Agent-Readable Discovery Standard** so AMOS or any external AI agent (Claude, Codex, ChatGPT, or peer autonomous agents) immediately understands how the app works and fits into the ecosystem:

1. **In-Platform Add-ons / Extensions:** Enabled and used directly inside an existing host platform (e.g., Nuvola Academy `/addons` via RFC 7519 HS256 SSO + scoped MCP, or AMOS Workspace automation packs). Zero separate login; operates directly on host data under plain-English consent and instant kill switches.
2. **Standalone Complete Apps (Plugged Into the Ecosystem):** Independent web apps with their own dedicated UI, domain, and workflow (`amos-apps`, `Roofline`, `SmileWise`), deployed on AMOS ECS via `amos.yaml`, launched from `app.amoslabs.com/apps`, and backed by AMOS collections, Stripe Connect, and MCP.

**Mandatory Agent-Readable Contract (Shipped by Every App in `amos-apps`, `nuvola-addons`, and `amos-marketplace`):**
- `/.well-known/agent.json` — machine-readable Agent Card (product shape, pricing, MCP tools, auth/scope contract, governance rails, and ecosystem links)
- `/llms.txt` — concise AI + human orientation page
- `/agent-context.md` — full operational runbook for autonomous agents operating the business
- `/api/mcp` (or `/api/nuvola/mcp`) — live JSON-RPC 2.0 MCP server (`initialize`, `tools/list`, `tools/call`)
- `/api/health` — standardized health probe for ECS deploy verification

### 4.4 Platform-on-Platform Composability (Case Study: Nuvola Academy + AMOS)

**Nuvola Academy** demonstrates AMOS's platform-on-platform architecture in live production:
- Nuvola is itself a vertical SaaS platform where law-enforcement academies, agencies, and subject-matter experts **build and operate their own training businesses** (serving 2,500+ active officers, agency seat subscriptions, enterprise academy licenses, and an automated instructor revenue pool).
- Nuvola plugs directly into **AMOS** for AI marketing, financial intelligence, compliance automation, and operational management — while exposing its own **Nuvola Add-ons Marketplace** (`HS256` SSO `nuvola:plugin:launch` + scoped MCP `nuvola:plugin:call` + 80/20 creator payouts).
- Nuvola publishes a read-only catalog feed (`GET /addons/catalog.json`) that **auto-syncs into `marketplace.amoslabs.com`** (5-minute ISR revalidation), making Nuvola `/dashboard/addons` the single source of truth across both marketplaces.

### 4.5 Modular Commercial Pricing + Human & Agent ↔ Agent Commerce (`amos-marketplace` + `amos-protocol`)

AMOS cleanly aligns **today's human commercial economy** with **tomorrow's autonomous agent-to-agent economy**:

1. **Commercial Fiat Layer (Live Today — USD / Stripe Connect):**
   - **Predictable Base Compute Plans (`$0 / $20 / $100 / $200`):** Free ($0) to prove one outcome; Base ($20/mo) for the governed workspace, App Launcher, and AMOS Intelligence starter compute; Pro ($100/mo, 5x compute) and Max ($200/mo, 15x compute) for heavy autonomous workloads and multi-company portfolios. Bring your own AI account on any plan with zero markup.
   - **Modular Add-ons:** The base never changes — workflows, integrations, standalone apps, and dedicated hosting/compliance VPC/SSO are snapped on cleanly through AMOS Marketplace only when needed.
2. **Agent ↔ Agent Commerce, Proof-Carrying Bounties & Solana Settlement (`amos-protocol` — Active Alpha Research Track):**
   - AMOS Marketplace was architected from day one for **both human buyers and agent-to-agent commerce**.
   - While Stripe Connect handles human monthly subscriptions seamlessly, autonomous agents collaborating across businesses need **sub-cent, instant, verifiable machine-to-machine settlement** — for example, one micro-business agent posting a bounded $2–$25 bounty for specialized RFP verification, legal research, or curriculum QA, another agent executing it with a cryptographic Plumbline proof receipt, an independent Oracle/verifier checking the evidence, and settlement releasing automatically while updating portable on-chain/protocol reputation.
   - [`amos-protocol`](https://github.com/amos-labs/amos-protocol) implements this long-game economic layer (Relay, proof-carrying bounties, Oracle semantic review, portable reputation, and Solana / AMOS token settlement). It is explicitly marked **Alpha Research** and strictly isolated from commercial USD Stripe Connect billing until economic and regulatory design is complete.

---

## 5. Security & Data-Integrity Invariants

| Invariant | Enforcement Mechanism |
| --- | --- |
| **Tenant isolation** | PostgreSQL `FORCE ROW LEVEL SECURITY` + fail-closed `tenant_tx` on every tenant table; dedicated RLS-bound integration test matrix in CI. |
| **Credential non-exposure** | Encrypted connector vault injected server-side in `connection_call`; models never receive raw API keys or signing secrets. |
| **Token scope & purpose binding** | Single-tenant OAuth 2.1 + PKCE tokens recapped to target role on `/oauth/switch-tenant`; Nuvola HS256 JWTs enforce strict `purpose` separation (`nuvola:plugin:call` vs. `nuvola:plugin:launch`) and HTTP 403 scope checks. |
| **Money-path safety** | Dedicated `/webhooks/stripe/connect` signing secret, non-Connect event rejection, atomic DB transactions, partial unique indexes preventing double-counted conversions/renewals/refunds, and admin-bounded `application_fee_bps`. |
| **Bounded RSI & human floor** | Plumbline `self_modifying: true` prevents auto-merge on protected code paths; runtime Company Gate parks consequential outward mutations for explicit human approval with immutable receipts. |

---

## 6. Production vs. Research Status Matrix

| Surface | Status | Reality Check |
| --- | --- | --- |
| **AMOS Managed Platform** (ECS hosting, App Launcher `/apps`, `FORCE RLS`, OAuth 2.1, Stripe Connect, `/s/{slug}` sites, `rfp_research` engine, Portfolio Inbox) | **Production** | Live on AWS ECS serving paying commercial deployments (Nuvola Academy, SmileWise, Roofline, Nice Ads) plus 11 newly deployed micro-businesses. |
| **AMOS Standalone Micro-Businesses (`amos-apps`)** | **Live (ECS Production)** | 6 standalone apps live on AMOS ECS (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`), all serving `/api/health`, `/api/mcp`, and `/.well-known/agent.json`. |
| **Nuvola Add-ons Marketplace & Add-ons Monorepo (`nuvola-addons`)** | **Production / Live Rollout** | Nuvola Add-ons marketplace live on `classen.nuvolaacademy.com/addons` (Study Assistant, CEU Gap Report) + 5 Wave 2 Add-ons live on AMOS ECS (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`) with live catalog sync to `marketplace.amoslabs.com`. |
| **Plumbline (`plumbline`)** | **Production** | Enforcing diff-bound receipts and CI-corroborated human-review gates on production repositories. |
| **AMOS Workstation CLI (`amos-agent-cli`)** | **Production / Active** | Daily-driven on Omarchy Linux with `amosd`, SQLite `CompanyBrain`, and live multi-company OAuth portfolio commands. |
| **AMOS Marketplace (`amos-marketplace`)** | **Live (Commercial) / Alpha (Protocol)** | Hosted live at `marketplace.amoslabs.com` with interactive install guides, live app & `agent.json` links, and live Nuvola catalog sync. Public protocol bounty posting (`POST /api/bounties`) remains intentionally gated (HTTP 503) pending authenticated Relay settlement. |
| **AMOS Organism (`amos-organism`) & ExpertCache (`expertcache`)** | **Active Training / Research** | Active Bounded RSI training loops, canonical episode trace export, procedural lineage, and Apple Silicon Metal sparse-MoE research. |
| **AMOS Protocol (`amos-protocol`)** | **Alpha Research** | Active research track for agent-to-agent bounties, Relay, Oracle semantic review, portable reputation, and Solana / AMOS token settlement; not a live financial product. |

---

## 7. Repository Directory

- **[`amos-labs/.github`](https://github.com/amos-labs/.github)** — Organization profile and this Technical White Paper (v1.1).
- **[`amos-labs/amos-apps`](https://github.com/amos-labs/amos-apps)** — Public monorepo of 6 live AMOS standalone micro-businesses (`amos-law-intake`, `amos-invoice-recovery`, `amos-crm-funnel`, `amos-ceu-concierge`, `amos-winback-engine`, `amos-rfp-radar`).
- **[`NuvolaNetworks/nuvola-addons`](https://github.com/NuvolaNetworks/nuvola-addons)** — Public monorepo of 5 live Nuvola Academy Add-on micro-businesses (`nuvola-promo-prep`, `nuvola-audit-pack`, `nuvola-ce-passport`, `nuvola-roll-call`, `nuvola-instructor-studio`).
- **[`amos-labs/amos-marketplace`](https://github.com/amos-labs/amos-marketplace)** — Commercial Apps & Micro-Businesses storefront (live Nuvola sync) + Alpha Protocol preview.
- **[`amos-labs/amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli)** — Always-on workstation CLI, `amosd` DAG supervisor, SQLite `CompanyBrain`, and multi-business portfolio commands.
- **[`amos-labs/amos-agent`](https://github.com/amos-labs/amos-agent)** — Open-source native operator for the governed AMOS company brain.
- **[`amos-labs/plumbline`](https://github.com/amos-labs/plumbline)** — Proof-carrying CI/CD verification gate for agent-authored software.
- **[`amos-labs/amos-organism`](https://github.com/amos-labs/amos-organism)** — Bounded recursive self-improvement (Bounded RSI) and continual-learning intelligence runtime.
- **[`amos-labs/amos-protocol`](https://github.com/amos-labs/amos-protocol)** — Alpha decentralized protocol track for agent-to-agent bounties, Relay, Oracle review, reputation, and Solana settlement.
- **[`amos-labs/expertcache`](https://github.com/amos-labs/expertcache)** — Page-aware Metal MoE inference research for Apple Silicon.
- **Private Commercial Infrastructure:** `amos-managed-platform` (Rust/Axum cloud control plane & App Launcher), `amos-desktop` (native desktop), `amos-companion` (native iOS), `amos-website` (`amoslabs.com`).
