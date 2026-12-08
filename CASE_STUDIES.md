# Case Studies

LEO's 44 laws are not theoretical. Most of them exist because of a specific defect in one of the four systems below: an open-source reference build and three client products now in production.

All four were built with a coding agent operating under the LEO rule system as the sole author of the code — `@DEV` is the only role permitted to write code; every other role writes documents, specs and prompts. The author directed the process; the agent executed it.

The reference build is public. Client systems are under NDA: their figures were measured at handover, and the source stays with the client.

```bash
git clone https://github.com/alex-zaporozhan/medCore && cd medCore
git ls-files 'src/**/*.py' | tr '\n' '\0' | xargs -0 cat | wc -l   # application lines
grep -rh '^\s*\(async \)\?def test_' tests --include='*.py' | wc -l # test functions
grep -c 'postgresql' tests/conftest.py                             # real Postgres, not SQLite
grep -ric 'UniqueConstraint\|postgresql_where\|CheckConstraint' src alembic
```

---

## Case Study 1 — MedCore · multi-tenant clinic operating system

**Public: [github.com/alex-zaporozhan/medCore](https://github.com/alex-zaporozhan/medCore)**

A full clinic-operations platform — booking, CRM, ERP, omnichannel messaging, tasks, finance — as a modular monolith. Tenancy is `Organization → Clinic`, with a separate platform contour for the vendor side. Licensed PolyForm Shield 1.0.0.

MedCore was the first end-to-end run of this process and the open reference build of it: anyone can clone it and check the claims on this page against the code.

| | |
|---|---|
| **Status** | Open-source reference build, not a production deployment |
| **Scale** | ~180,000+ lines total — ~90,000+ application, ~29,000+ tests, ~59,000+ frontend |
| **History** | Built February → April 2026 (2 months); English UI and docs added later |
| **Tests** | 816 collected test cases in 189 modules · 140+ Alembic migrations · the suite runs against a live PostgreSQL |
| **Stack** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2 (async), PostgreSQL 16, Redis, Celery · React 18, TypeScript, Vite, Mantine, TanStack Query |
| **Integrity** | 120+ unique constraints, partial-unique indexes and check constraints in the schema; `SELECT … FOR UPDATE`, advisory locks and idempotency keys where two writers can collide |
| **Access control** | 49 permission codes mapped to base roles, with a CI test that diffs every router's declared permissions against the matrix — a permission added to a route without updating the matrix fails CI instead of shipping as a silent privilege gap |
| **Operations** | Jenkins → GHCR, GitHub Actions PR gates including a hard `critical_path` merge block; Prometheus metrics, Grafana dashboards, an on-demand backup-restore drill |

**Design note — where tenant isolation lives.** Every query carries its own `organization_id` filter in application code, backed by cross-tenant regression tests; PostgreSQL row-level security is used only in places like entitlements. Application-layer scoping guarantees *we tested that no query forgot the filter*; row-level security guarantees *a query cannot forget it*. The multi-tenant widget SaaS moved isolation into the database itself — see Case Study 3 below.

**What LEO's gates caught.** Law 32 (integrity under concurrency) exists largely because of this domain's signature failure — two staff booking the same slot at once. The fix is a database constraint plus row locking with a dedicated race test, not check-then-insert. Law 8 (no UUIDs in the UI) is a recurring `@QA_ARCH` finding class in multi-role admin panels. The Async Workers Canon governs the transactional outbox that delivers webhooks reliably even when a worker dies mid-delivery.

---

## Case Study 2 — AI sales-training platform · in production with a large enterprise

**Class:** a large B2B AI platform — RAG over each client's materials, agent graphs, real-time voice and a live AI avatar that talks to trainees and grades them.

*Client NDA · metrics measured at handover (October 2026). Withheld: source code, client identity, business logic and third-party provider names.*

| | |
|---|---|
| **Status** | Handover pack October 2026, delivered November 2026; in production with the client |
| **Scale** | 550,000+ lines of code · 500+ API operations |
| **Tests** | 7,036 backend tests on real PostgreSQL and Valkey · mutation testing on 13 key modules: the tests catch 89.6% of deliberately planted bugs (57.2% three weeks before handover) |
| **Latency** | Voice reply 2.7–3.1 s median on real providers; of a ~3 s turn the server spends ~0.12 s of CPU, the rest is waiting on speech and model providers |
| **Load** | 200 concurrent voice sessions at p95 3.59 s on one 8 vCPU / 16 GB machine, ceiling not reached (the requirement was 20–30); under overload, extra session starts are asked to retry, not failed |
| **History** | June → November 2026 · one engineer |
| **Stack** | Python, PostgreSQL with `pgvector`, RAG, LangGraph, LiveKit · React, TypeScript |
| **Acceptance** | Every feature checked by the client under parallel load on a deliberately weak machine, so that races and queue defects surfaced before sign-off rather than after |

**Why this system stressed LEO's canons hardest.** It is the reason `@AI_ENGINEER` routes separately from `@ARCH`: retrieval and agent-graph state have failure modes — stale embeddings after a corpus change, duplicate generation on a retried task, an external side effect produced twice — that a generic backend review does not catch. And real-time voice and video leave no room for a feature that only looks finished: a reply either arrives within its latency budget or it does not. One architecture decision made before any code: the avatar vendor renders only the face and lips, while speech, the agent, the knowledge base and the model stay in the platform — half the vendor's per-minute price, and full control over what the AI says.

---

## Case Study 3 — Embeddable widget SaaS · in production

**Class:** a multi-tenant SaaS — account cabinet, an embeddable widget served from a CDN, a landing site; booking, services, media and payments.

*Client NDA · metrics from the load and pentest reports at handover (November 2026).*

| | |
|---|---|
| **Status** | Delivered in November 2026; in production with the client |
| **Tenant isolation** | PostgreSQL row-level security forced on every request; `NOINHERIT`/`BYPASSRLS` roles; exactly 4 `SECURITY DEFINER` functions, pinned by a structural test; cross-tenant access returns a uniform 404 |
| **Security** | Internal pentest with a scenario matrix — OTP brute force, cross-tenant IDOR, XSS, SSRF, webhook signatures, rate limits, spoofed client IPs, admin isolation — ~400 attack tests kept as permanent regression tests |
| **Load** | The whole stack on one 2 vCPU / 4 GB VPS: 475 req/s through the API (p95 22 ms), 700+ req/s at the edge (p95 18 ms, ceiling not reached); past the limit a clean 503, never a 500. Two fixes found by profiling raised capacity 1.7–5× on the same hardware |
| **Testing** | 45 Playwright E2E specs over cabinet, widget, landing and billing; every UI action carries a test id enforced by a lint rule |
| **Supply chain** | Licence gate in CI writes a CycloneDX SBOM per release; GPL/AGPL/SSPL/BSL/unknown licences fail the build · `pip-audit`, `npm audit`, `gitleaks` |
| **Process** | 65 ADRs, 112 artifacts, multi-role audits per batch; a clean-context second pass found a missing licence gate, which was then built |
| **History** | August → November 2026 · one engineer |

**What this system demonstrates.** Law 32 and the tenancy canon ending in a machine: isolation the database enforces whatever the query asks for. And load testing as part of delivery: the first runs measured the load generator rather than the product, which was fixed before any number was reported.

---

## Case Study 4 — Continuing-education platform · public site + block-based CMS · in production

**Class:** public marketing site plus content-management platform, where search performance and regulatory disclosure are product requirements rather than afterthoughts.

The admin side is not a thin CMS form over a blob: it is a block-based page builder with schema-versioned block types, undo/redo, a version-history timeline, stale-draft conflict detection on concurrent edits, and a publish audit trail — 20 distinct block types, each schema-versioned with a frontend/backend default-parity test.

| | |
|---|---|
| **Status** | In production |
| **Scale** | ~93,000+ lines total — ~29,000+ application, ~24,000+ tests, ~39,000+ frontend and admin |
| **History** | July → August 2026 |
| **Tests** | 1,124 backend + 1,027 frontend tests · 20+ Alembic migrations · 17 Playwright visual-regression and accessibility specs |
| **Stack** | Python 3.12, FastAPI, SQLAlchemy 2 (async), PostgreSQL 16, Valkey · Next.js 15 (App Router, SSR/ISR) for the public site · Vite + React admin with React Hook Form, Zod, TipTap and `@dnd-kit` · S3-compatible object storage |
| **Access control** | 3 roles, 2 permission codes — intentionally sized to an actual small content-ops team rather than a speculative enterprise RBAC model nobody would use |
| **Governance** | 10 ADRs, an architecture spine, a stack manifest with a full license allowlist, a pentest meta-audit, and wave-by-wave QA and design-spec artifacts |

**What this system demonstrates.** Law 29 (search visibility by design) drove an explicit architecture decision — server-side rendering rather than a client-only SPA — *before* any admin or design work started, because an SPA on indexable pages is an SEO liability discovered too late to fix cheaply. Law 27 (license purity) is not decorative: the stack manifest denies Redis 7.4+ in favour of Valkey and CKEditor/TinyMCE/Quill in favour of TipTap, with the reasoning recorded per choice.

---

## What these four systems have in common

Four different *shapes* of software — a transactional multi-tenant SaaS, an AI and real-time platform, a security- and load-heavy widget SaaS, and a content-and-SEO-driven public site — and LEO ran the same process (`@LEAD` and 22 specialist roles, 44 laws) across all four without being rewritten per project. The **stack-specific canons** changed per project; the **process canons** — gates, laws, artifact contracts, the security and data-integrity disciplines — did not.

That is the claim: not "an AI wrote some code," but that a written engineering process, enforced by a rule system instead of a human reviewer's memory, produced systems whose invariants are enforced in the schema, whose tests run against real infrastructure and are themselves tested by mutation, and whose scale was reached in months rather than years.
