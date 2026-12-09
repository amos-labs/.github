# AMOS Labs — Technical White Paper (v1.0)

**Autonomous Management Operating System: Governed AI Infrastructure for Operators, Micro-Businesses, and Customer-Built Vertical Software**

- **Website:** [https://amoslabs.com](https://amoslabs.com)
- **GitHub Organization:** [https://github.com/amos-labs](https://github.com/amos-labs)
- **Live Commercial Marketplace:** [https://amos-labs-amos-marketplace.custom.amoslabs.com](https://amos-labs-amos-marketplace.custom.amoslabs.com)
- **Protocol Research Architecture:** [`amos-protocol/docs/core/architecture.md`](https://github.com/amos-labs/amos-protocol/blob/main/docs/core/architecture.md)
- **Status:** Living technical document — explicitly distinguishes **Production Commercial Systems** from **Beta** and **Alpha Research** tracks (Section 7).

---

## 1. Executive Summary & Core Thesis

AI coding and workflow agents have collapsed the cost of building working software from months to hours. Yet almost every team trying to operate real businesses with AI hits the same structural wall:

1. **Governance fails before capability fails.** Giving an autonomous agent ambient access to production databases, Stripe keys, email domains, or customer data is unsafe. Conversely, requiring manual engineering for every tenant, site, payment link, or compliance check destroys the speed advantage.
2. **Most organizations have a portfolio problem, not a single-app problem.** A modern operator—or a customer firm building internal tools it wants to sell to peers in its vertical—needs to run *multiple* isolated businesses, vertical apps, and micro-products under one operator identity without mixing data, credentials, or revenue ledgers.
3. **Vertical distribution beats generic "AI wrapper" distribution.** Software wins when it plugs directly into existing paying communities (such as continuing-education academies, healthcare practices, contractors, or law firms) with clean single sign-on, explicit scope consent, and automated revenue sharing.

**AMOS (Autonomous Management Operating System)** solves this as a single, vertically integrated system across four layers:

- **Operator Edge:** Local-first workstation CLI/daemon (`amos-agent-cli` / `amosd`), native desktop (`amos-desktop`), and native mobile (`amos-companion`) where humans supervise work, manage multi-company memory, and sign off on consequential actions.
- **Governed Cloud Control Plane:** A multi-tenant Rust/Axum runtime (`amos-managed-platform`) enforcing PostgreSQL `FORCE ROW LEVEL SECURITY`, OAuth 2.1 + PKCE, zero-secret-exposure connector proxying, digest-pinned container deploys, static site hosting with automated ACM TLS, and Stripe Connect commerce with configurable platform take-rates.
- **Proof-Carrying Verification:** Cryptographically bound CI/CD and runtime receipts (`plumbline` + `OperationReceipt`) that verify agent-authored work against real test evidence and enforce a hard human-approval floor on protected surfaces.
- **Intelligence, Marketplaces & Protocol Economics:** Self-improving procedural learning (`amos-organism`), local sparse-MoE inference research (`expertcache`), commercial storefronts (`amos-marketplace` + vertical marketplaces such as Nuvola Add-ons), and a clearly separated alpha research track for decentralized settlement (`amos-protocol`).

---

## 2. System Architecture

```mermaid
flowchart TB
    subgraph Edge["Layer 1: Operator Edge (Local-First + Mobile)"]
        CLI["amos-agent-cli + amosd<br/>Multi-Agent DAG · SQLite CompanyBrain (FTS5)<br/>/company create · switch · portfolio · /inbox sync"]
        Desktop["amos-desktop<br/>Omarchy · macOS · Windows"]
        Mobile["amos-companion<br/>Native iOS Voice & Approvals"]
    end

    subgraph Cloud["Layer 2: Governed Cloud Control Plane (amos-managed-platform)"]
        Auth["Identity & OAuth 2.1 + PKCE<br/>Multi-Company Login Identity<br/>Single-Tenant Bearer Rotation"]
        MCP["MCP Control Plane (/mcp)<br/>RBAC Scopes · Company Approval Gate<br/>Vault Connector Proxy (Zero Secret Exposure)"]
        Runtime["Off-Site Workload Runner<br/>amos.yaml Digest-Pinned ECS Deploys<br/>/s/{slug} Static Sites + ACM TLS<br/>Goal Pursuit Optimization"]
        Commerce["Stripe Connect Merchant Engine<br/>/webhooks/stripe/connect · application_fee_bps<br/>Conversions · Renewal MRR · Refunds"]
        DB[("PostgreSQL 16 + pgvector<br/>FORCE RLS on Tenant Tables<br/>Fail-Closed tenant_tx")]
    end

    subgraph Proof["Layer 3: Proof-Carrying Verification (plumbline)"]
        Gate["Plumbline CI/CD Gate<br/>diff_sha256 Binding · CI Evidence Check<br/>self_modifying Human Escalation Floor"]
        Receipts["Runtime OperationReceipts<br/>Intent · Guardrails · Validation · Outputs"]
    end

    subgraph Ecosystem["Layer 4: Intelligence, Marketplaces & Protocol Research"]
        Organism["amos-organism & expertcache<br/>Causal Credit · Procedural Lineage · Metal MoE"]
        Commercial["Commercial Marketplaces<br/>amos-marketplace (Apps & Micro-Biz)<br/>Vertical Storefronts (e.g. Nuvola Add-ons)"]
        Protocol["amos-protocol (Alpha Research Track)<br/>Relay · Oracle · Solana Settlement"]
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
    Edge -->|"Verifier-Attested Traces"| Organism
    Runtime --> Commercial
    Commercial -.->|"Future Protocol Bridge"| Protocol
```

---

## 3. Layer-by-Layer Design

### 3.1 Operator Edge (`amos-agent-cli`, `amos-agent`, `amos-desktop`, `amos-companion`)

The operator does not live inside a bloated monolithic web app. Day-to-day supervision happens across two tightly coupled surfaces:

- **Workstation (`amos-agent-cli` + `amosd` + `amos-desktop`):**
  - Runs local and cloud LLM routing (e.g., local Qwen models on workstation GPUs alongside frontier APIs) with a persistent background DAG supervisor (`amosd`).
  - Maintains a durable, local SQLite **`CompanyBrain`** (`amos_brain.sqlite3`) with scoped FTS5 memories (`company:<tenant_id>`), an Initiative Ledger, a unified Decision Inbox, and bounded read-only offline company caches (strict 15-minute to 24-hour TTL; never grants offline write or approval authority).
  - Supports multi-company portfolio operations directly from the terminal:
    - `/company create "Name" [slug]` → provisions a new isolated tenant under the operator's existing identity (`POST /api/v1/auth/tenants`) and rotates the live OAuth bearer token into it.
    - `/company switch <tenant_id>` → rotates the server-side single-tenant OAuth token (`POST /oauth/switch-tenant`) with automatic role/scope recapping and an `OperationReceipt`.
    - `/company portfolio` & `/inbox sync` → fetches cross-business pending approvals, 30-day Stripe Connect revenue, and published site counts (`GET /api/v1/auth/portfolio/inbox`) into the local Decision Inbox.
  - Exports canonical verifier-attested episode traces (`amos-organism-trace/v1`) for downstream procedural learning.
- **Mobile (`amos-companion`):**
  - Native iOS companion connected to the same cloud continuity streams (`routes/companion.rs`) for voice sessions, live status, and human approval ceremonies when away from the desk.

### 3.2 Governed Cloud Control Plane (`amos-managed-platform`)

Built in Rust/Axum on PostgreSQL 16 + Redis + AWS ECS, `amos-managed-platform` serves strictly as the **multi-tenant control plane, admin panel, and off-site workload runner** (actively shedding standalone web-app UIs like legacy SSR CRM/marketing pages into standalone Marketplace micro-apps):

- **Strict Multi-Tenancy (`FORCE RLS`):**
  - Every tenant-scoped table enables and forces PostgreSQL Row-Level Security (`ENABLE ROW LEVEL SECURITY` + `FORCE ROW LEVEL SECURITY`).
  - All tenant reads and writes execute inside `tenant_tx(&db, tenant_id)`, which sets `SET LOCAL amos.tenant_id = '<uuid>'`. Unset or empty contexts fold to `NULL` via `NULLIF(..., '')::uuid` and **fail closed** (zero rows visible, zero writes permitted).
  - Cross-business aggregation endpoints (such as `GET /api/v1/auth/portfolio/inbox`) iterate memberships and open a separate `tenant_tx` per tenant so `FORCE RLS` holds end-to-end across a portfolio.
- **Zero-Exposure Credential Vault (`connection_call`):**
  - Third-party OAuth and API credentials (Stripe, GitHub, Google/Gmail, QuickBooks, Meta, etc.) are encrypted at rest and injected strictly server-side by the platform proxy. AI models and prompts never see raw API keys or OAuth secrets.
- **Governed Workload Hosting:**
  - **Containerized Apps (`amos.yaml`):** `deploy` fetches pinned git SHAs via the tenant's GitHub connection, builds container images in CodeBuild, executes a gated `release` phase (e.g., `db:migrate`), digest-pins the resulting ECR SHA into a fresh ECS task definition, rolls services with health checks, and emits a proof receipt with per-phase timings.
  - **Static Micro-Business Sites (`/s/{slug}` + Custom Domains):** AI agents author and publish static storefronts (`put_site` / `publish_site`), attach custom domains with automated ACM TLS validation (`app_domain_status`), capture first-party attribution cookies (`amos_v` / `amos_src`), and run closed-loop **Goal Pursuit** experiments against real conversion measurements.
- **Stripe Connect Commerce & Configurable Take-Rate:**
  - Dedicated `/webhooks/stripe/connect` endpoint verified against `AMOS__STRIPE__CONNECT_WEBHOOK_SECRET`, rejecting non-Connect events cleanly.
  - Configurable platform fee (`AMOS__MERCHANT__DEFAULT_FEE_BPS` + audited admin override `POST /api/v1/admin/tenants/{id}/merchant-fee`).
  - Supports both full containerized SaaS apps (`app_deployments`) and lightweight static-site / standalone micro-business payment links (`merchant_payment_links.app_id` nullable + optional `site_id`).
  - Canonical `growth_events` ledger tracks initial checkouts (`checkout.session.completed`), renewal MRR (`invoice.paid` skipping initial `subscription_create`), and partial/full refunds (`charge.refunded` as negative `refund` rows with partial unique-index deduplication).

### 3.3 Proof-Carrying Verification & Governance (`plumbline`)

Autonomous engineering and autonomous business operations require **structural verification**, not prompt-level promises:

- **Code Delivery Gate (`plumbline`):**
  - Every agent-authored PR carries a receipt JSON declaring `intent`, `changed_files`, `validation_plan`, `execution_evidence`, `base_sha`, and a normalized `diff_sha256` hash.
  - Phase 1 verifies shape integrity, migration timestamp monotonicity (`plumb migration-guard`), and semantic alignment against the repository's `MISSION.md`.
  - Phase 2 corroborates actual GitHub Actions test conclusions (`ci_evidence_checks`)—never trusting self-reported test claims—and emits a terminal verdict: **`PASS`**, **`REWORK`** (agent-fixable defects), or **`REVIEW`** (pure human decision checklist).
  - **Self-Modifying Escalation Floor:** Any change touching protected paths (`auth`, `billing`, `webhooks`, `migrations`, `rbac`, `proof`, `tenant_db`, `oauth`, `.plumbline`) must declare `self_modifying: true` and **cannot auto-approve**; it always escalates to explicit human sign-off.
- **Runtime Governance (`OperationReceipt` + Company Gate):**
  - High-consequence MCP verbs (publishing sites, outward email sends, destructive operations, billing overrides, role grants) park in `pending_operations` for explicit human approval, and every governed mutation emits a structured `OperationReceipt`.

### 3.4 Intelligence, Inference & Learning (`amos-organism`, `expertcache`)

- **`amos-organism`:** Captures verifier-attested episode traces across tasks, assigns causal credit based on real verification outcomes rather than model self-assessment, and tracks procedural lineage so reusable workflows improve over time without degrading safety invariants.
- **`expertcache`:** Systems research on page-aware Metal inference for running oversized sparse Mixture-of-Experts models efficiently on Apple Silicon hardware, driving down the marginal cost of running 24/7 local agent fleets.

### 3.5 Commercial Marketplaces & The Long-Game Protocol (`amos-marketplace`, Vertical Storefronts, `amos-protocol`)

AMOS separates **live commercial distribution** from **early-stage decentralized protocol research**:

1. **Vertical Marketplaces (Example: Nuvola Add-ons):**
   - Existing SaaS verticals running on AMOS (such as Nuvola Academy serving law-enforcement and professional training academies) can embed a native Add-ons marketplace directly into their member and admin UIs.
   - Supports **both** MCP Assistant tools and standalone web workspaces via RFC 7519 **HS256 JWTs** with strict `purpose` separation (`nuvola:plugin:call` for server-to-server MCP vs. `nuvola:plugin:launch` for short-lived 120s browser SSO handoff).
   - Supports **both** organization-wide subscriptions and individual member subscriptions, plain-English scope consent with version-bump re-consent, instant kill switches, and an 80/20 creator earnings ledger integrated into unified Stripe Connect payouts.
2. **AMOS Commercial Marketplace (`amos-marketplace`):**
   - Public storefront for commercial AMOS apps, standalone micro-business modules (e.g., CRM & Marketing Funnel), vertical SaaS deployments, and turnkey industry templates (e.g., Law Firm Intake & Matter Kit).
3. **AMOS Protocol Research Track (`amos-protocol`):**
   - Long-game open economic layer coordinating proof-carrying bounties, portable agent reputation, Oracle semantic review, and Solana settlement across Layers L1–L5 (Agents → Harness → Relay → Oracle → Solana Programs). Explicitly marked **Alpha Research** and cleanly isolated from commercial Stripe Connect billing.

---

## 4. The Micro-Business & Customer-Commercialization Loop

AMOS enables two closely related commercial loops on the exact same technical primitives:

1. **Operator Portfolio of AI-Operated Micro-Businesses:**
   - One operator uses `amos-agent-cli` on their workstation to provision isolated businesses (`/company create`), publish landing pages or containerized apps, wire Stripe Connect payment links, optimize conversion via Goal Pursuit, and triage exceptions across dozens of micro-businesses from one unified `/company portfolio` + iPhone companion inbox.
2. **Customer-Built Vertical Commercialization:**
   - A commercial customer (e.g., a dental group, roofing company, training academy, or law firm) builds bespoke AI workflows and apps on AMOS for internal operations.
   - Because the app is already containerized (`amos.yaml`), tenant-isolated (`FORCE RLS`), approval-gated, and Stripe-Connect-ready, that customer can package and license the exact same solution to peer businesses in their vertical—with AMOS handling hosting, governance, and platform take-rate accounting.

---

## 5. Security & Data-Integrity Invariants

| Invariant | Enforcement Mechanism |
| --- | --- |
| **Tenant isolation** | PostgreSQL `FORCE ROW LEVEL SECURITY` + fail-closed `tenant_tx` on every tenant table; dedicated RLS-bound integration test matrix in CI. |
| **Credential non-exposure** | Encrypted connector vault injected server-side in `connection_call`; models never receive raw tokens or signing secrets. |
| **Token scope & purpose binding** | Single-tenant OAuth 2.1 + PKCE tokens recapped to target role on `/oauth/switch-tenant`; HS256 plugin JWTs enforce strict `purpose` separation (`call` vs. `launch`). |
| **Money-path safety** | Dedicated `/webhooks/stripe/connect` signing secret, non-Connect event rejection, atomic DB transactions, partial unique indexes preventing double-counted conversions/renewals/refunds, and admin-bounded `application_fee_bps`. |
| **Human-in-the-loop floor** | Plumbline `self_modifying: true` prevents auto-merge on protected code paths; runtime Company Gate parks consequential outward mutations for human approval. |

---

## 6. Production vs. Research Status Matrix

AMOS Labs maintains strict honesty between what is running in production today and what is active research:

| Surface | Status | Reality Check |
| --- | --- | --- |
| **AMOS Managed Platform** (ECS hosting, `FORCE RLS`, OAuth 2.1, Stripe Connect, `/s/{slug}` sites, Portfolio Inbox) | **Production** | Live on AWS ECS serving paying commercial deployments (Nuvola Academy, SmileWise, Roofline, Nice Ads). |
| **Nuvola Add-ons Marketplace & Study Assistant (`syllabus.`)** | **Production** | Deployed live on Nuvola Academy (`classen.nuvolaacademy.com/addons`, `/dashboard/addons`, HS256 SSO + MCP, creator payout ledger). |
| **Plumbline (`plumbline`)** | **Production** | Enforcing diff-bound receipts and CI-corroborated gates on live production repositories. |
| **AMOS Workstation CLI (`amos-agent-cli`)** | **Production / Active** | Daily-driven on Omarchy Linux with `amosd`, SQLite `CompanyBrain`, and live multi-company OAuth portfolio commands. |
| **AMOS Marketplace (`amos-marketplace`)** | **Live (Commercial Catalog) / Alpha (Protocol Track)** | Hosted live on AMOS; Commercial Apps & Micro-Businesses directory is live. Public protocol bounty posting (`POST /api/bounties`) remains intentionally disabled (HTTP 503) pending authenticated Relay settlement. |
| **AMOS Desktop (`amos-desktop`) & Companion (`amos-companion`)** | **Active Development** | Native cross-platform desktop (Omarchy → macOS/Windows) and native iOS companion in active rollout. |
| **AMOS Organism (`amos-organism`) & ExpertCache (`expertcache`)** | **Active Research / Early Runtime** | Canonical episode trace export and procedural learning runtime; Metal sparse-MoE inference research. |
| **AMOS Protocol (`amos-protocol`)** | **Alpha Research** | Early-stage Relay, Oracle, and Solana settlement research; not a live financial product. |

---

## 7. Repository Directory

- **[`amos-labs/.github`](https://github.com/amos-labs/.github)** — Organization profile and this Technical White Paper.
- **[`amos-labs/amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli)** — Always-on workstation CLI, `amosd` DAG supervisor, SQLite `CompanyBrain`, and multi-business portfolio commands.
- **[`amos-labs/amos-agent`](https://github.com/amos-labs/amos-agent)** — Open-source native operator for the governed AMOS company brain.
- **[`amos-labs/plumbline`](https://github.com/amos-labs/plumbline)** — Proof-carrying CI/CD verification gate for agent-authored software.
- **[`amos-labs/amos-marketplace`](https://github.com/amos-labs/amos-marketplace)** — Commercial Apps & Micro-Businesses storefront + Alpha Protocol preview.
- **[`amos-labs/amos-organism`](https://github.com/amos-labs/amos-organism)** — Governed self-improving intelligence runtime.
- **[`amos-labs/amos-protocol`](https://github.com/amos-labs/amos-protocol)** — Alpha decentralized protocol research track (Relay, Oracle, Solana programs).
- **[`amos-labs/expertcache`](https://github.com/amos-labs/expertcache)** — Page-aware Metal MoE inference research for Apple Silicon.
- **Private Commercial Infrastructure:** `amos-managed-platform` (Rust/Axum cloud control plane), `amos-desktop` (native desktop), `amos-companion` (native iOS), `amos-website` (`amoslabs.com`).
