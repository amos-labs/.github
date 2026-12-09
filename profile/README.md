# AMOS Labs

**Autonomous Management Operating System** — governed AI infrastructure for operators, AI-operated micro-businesses, and customer-built vertical software.

[**Website (`amoslabs.com`)**](https://amoslabs.com) · [**Technical White Paper**](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md) · [**Commercial Marketplace**](https://amos-labs-amos-marketplace.custom.amoslabs.com) · [**Cloud Dashboard**](https://app.amoslabs.com)

---

## One System, Not a Collection of Repos

AMOS Labs is designed as a single, end-to-end operating system so an individual operator, a small team, or a commercial business can **build, govern, deploy, monetize, and compound** AI-operated software without sacrificing tenant isolation, auditability, or human control.

```mermaid
flowchart LR
    Edge["Operator Edge<br/>amos-agent-cli (Omarchy)<br/>amos-desktop · amos-companion (iOS)"]
    Cloud["Governed Cloud Control Plane<br/>amos-managed-platform (Rust/Axum)<br/>FORCE RLS · OAuth 2.1 · Stripe Connect · ECS"]
    Proof["Proof-Carrying Verification<br/>plumbline (diff-bound receipts)<br/>OperationReceipts · Approval Gate"]
    Intel["Intelligence & Inference<br/>amos-organism · expertcache"]
    Dist["Distribution & Economics<br/>amos-marketplace · Nuvola Add-ons<br/>amos-protocol (Alpha Research Track)"]

    Edge <-->|"MCP + OAuth 2.1 + Portfolio Inbox"| Cloud
    Cloud <-->|"Proof Receipts & Escalation Floor"| Proof
    Edge <-->|"Episode Traces & Local Models"| Intel
    Cloud <-->|"Commercial Apps & Take-Rate"| Dist
```

---

## Architecture by Layer

### 1. Operator Edge (Workstation ↔ Mobile)
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-agent-cli`](https://github.com/amos-labs/amos-agent-cli) | Public | Always-on workstation CLI, `amosd` multi-agent DAG supervisor, local SQLite `CompanyBrain` (FTS5 memory, Initiative Ledger, Decision Inbox), multi-company portfolio commands (`/company create`, `/company switch`, `/company portfolio`, `/inbox sync`), and resilient local/cloud model routing. |
| [`amos-agent`](https://github.com/amos-labs/amos-agent) | Public | Open-source native operator for the governed AMOS company brain — model-independent, locally capable, and human-governed. |
| `amos-desktop` & `amos-companion` | Private | Native desktop (Omarchy → macOS/Windows) and native iPhone companion for voice supervision, approvals, and live session continuity. |

### 2. Cloud Control Plane & Off-Site Workload Runner
| Repository | Visibility | Role |
| --- | --- | --- |
| `amos-managed-platform` | Private | Multi-tenant Rust/Axum control plane & off-site runner: PostgreSQL `FORCE RLS` per tenant, OAuth 2.1 + PKCE with single-tenant token rotation, digest-pinned `amos.yaml` ECS deploys, static `/s/{slug}` sites with custom-domain ACM TLS, Stripe Connect merchant billing with configurable platform take-rate (`application_fee_bps`), Goal Pursuit optimization, and cross-business portfolio inbox. |

### 3. Proof-Carrying Verification & Governance
| Repository | Visibility | Role |
| --- | --- | --- |
| [`plumbline`](https://github.com/amos-labs/plumbline) | Public | Proof-carrying CI/CD gate for agent-authored changes. Binds every PR to a cryptographic `diff_sha256` receipt, corroborates real CI evidence, and enforces a `self_modifying: true` human-review floor on protected auth, billing, migration, and policy surfaces. |

### 4. Intelligence, Learning & Local Inference
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-organism`](https://github.com/amos-labs/amos-organism) | Public | Governed self-improving intelligence runtime with causal credit assignment, procedural lineage, verifier-attested episode traces, and shared world state. |
| [`expertcache`](https://github.com/amos-labs/expertcache) | Public | Page-aware Metal inference research for oversized sparse Mixture-of-Experts (MoE) models on Apple Silicon. |

### 5. Commercial Marketplaces & Long-Game Protocol Research
| Repository | Visibility | Role |
| --- | --- | --- |
| [`amos-marketplace`](https://github.com/amos-labs/amos-marketplace) | Public | Commercial Apps & Micro-Businesses storefront (hosted live on AMOS) alongside the clearly separated Alpha Protocol research preview. |
| [`amos-protocol`](https://github.com/amos-labs/amos-protocol) | Public | **Alpha research track** for the long-game economic layer: Relay, Oracle semantic review, portable reputation, and Solana settlement. Separate from AMOS commercial subscriptions and Stripe Connect billing. |

---

## Read the Full Technical White Paper

For the complete architecture, security & multi-tenancy invariants, Stripe Connect micro-business loop, customer-commercialization model, and honest Production vs. Alpha status matrix, read **[`WHITEPAPER.md`](https://github.com/amos-labs/.github/blob/main/WHITEPAPER.md)** or visit **[`amoslabs.com`](https://amoslabs.com)**.
