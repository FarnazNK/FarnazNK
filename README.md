# Farnaz Nasehi

**AI Engineer & Software Engineer** · M.Sc. Physics (Data Analysis & Scientific Computing), University of Calgary · [LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

I build AI and backend systems designed to be trusted in production: multi-step agents whose quotes and numbers are verified by code, RAG APIs that cite sources or refuse, payment flows that never double-charge, CI/CD pipelines that verify signatures and stop bad releases automatically, and agent loops that fix broken builds under test.

---

## Selected work

### [FinVision](https://github.com/FarnazNK/finvision): verified multi-step AI agent
Full-stack applied AI app where the model investigates conflicting contracts and emails, quotes terms, and drafts a payment plan — while deterministic code enforces every rule, quote, and calculation.

- **Untrusted-LLM architecture:** verbatim quote checks, newer-signed-contract precedence enforced in code, zero LLM math, and human approval before any action is sent
- **Privacy & guardrails:** on-device invoice OCR (48/48 fields read or left blank on 12 test invoices), daily usage caps, circuit breaker, kill switch, and **38/40** live AI score
- **793 automated tests** (209 frontend, 584 backend), browser tests at six screen sizes, and **6/6** cross-check agreement with a second engine (**kdb+/q**)
- [Live demo](https://farnaznk.github.io/finvision/) · [API docs](https://finvision-api.vercel.app/docs)

### [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform): multi-tenant RAG API
Document Q&A service that answers only from a workspace's own documents, cites them, and refuses when evidence is missing.

- Hybrid search (`pgvector` + full-text) with reranking: correct-document citations **60% → 86%**, MRR **0.74 → 0.91** on a held-out set, for under 1 ms added p95 latency
- Structured extraction: 63/63 valid samples accepted, 11/11 invalid ones rejected
- PostgreSQL row-level security, prompt-injection filtering, PII redaction, hash-chained audit log, and a planner/coder/reviewer agent with code-enforced tool permissions
- [Live demo](https://grounded-agent-web.vercel.app)

### [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce): secure full-stack backend
FastAPI + React commerce backend with Stripe test-mode checkout, hardened around the OWASP Top 10.

- **182 req/s with 0% unexpected errors** in a local k6 load test (2 processes, 2-vCPU machine), [results](https://github.com/FarnazNK/secureshop-ecommerce/blob/main/load/README.md)
- Concurrency & idempotency: 200 buyers racing for 50 units → exactly 50 orders; ~3,600 retried checkouts all returned the original order
- Refresh-token rotation with reuse detection, RBAC, shared rate limiting, circuit breaker for Stripe outages; 71 backend tests

### [Production Engineering Platform](https://github.com/FarnazNK/production-engineering-platform): safe CI/CD & service delivery
Service generator, control plane, GitOps pipeline and an AI repair loop, built with SHA-pinned GitHub Actions, Kubernetes, and Argo Rollouts.

- Immutable release flow: Trivy HIGH/CRITICAL vuln & secret scans, SPDX 2.3 SBOM schema check, **Cosign signing & attestation** verified by digest, [public run](https://github.com/FarnazNK/production-engineering-platform#verified-results)
- Argo Rollouts canary (20% → 50%) with candidate-scoped Prometheus checks (>1% errors or >5% slow requests >0.5s stops rollout)
- **AI repair loop for broken dependency updates:** finds failing Dependabot PRs, has Gemini (free tier) propose a bounded fix (≤3 files, ≤200 lines), re-runs the tests, rejects fixes that delete tests or assertions, and hands verified fixes to a human; never merges. Logs are treated as untrusted, there is an off switch, and token, time and cost are recorded for every run
- [Model vs harness comparison](https://github.com/FarnazNK/production-engineering-platform/blob/main/docs/fix-loop.md#model-vs-harness-comparison): default model **6/6** with the full harness vs **5/6** with a bare prompt; the harness caught a model making tests pass by deleting a check
- Transactional idempotency keys (`FOR UPDATE` + SHA-256 payload fingerprint), bounded Postgres pool, non-root read-only containers; 73 tests + 6 PostgreSQL integration tests

### [AI Dev Toolkit](https://github.com/FarnazNK/ai-dev-toolkit): shared LLM tooling
Versioned, validated prompts with an eval harness, reusable GitHub Actions workflows (Python CI, prompt evals, AI PR review), and a Claude Code plugin.

---

## Skills

- **AI Engineering:** multi-step tool-calling agents, autonomous agent loops with human review, deterministic verification, RAG (`pgvector`), LLM evals, MCP, guardrails, prompt-injection defenses, Claude Code
- **Software Engineering:** Python, TypeScript, SQL, FastAPI, React, PostgreSQL, Redis, idempotency, concurrency, REST APIs, Stripe
- **Infrastructure & Delivery:** Docker, Kubernetes, Argo CD / Rollouts, GitHub Actions, Prometheus, Grafana, Trivy, Cosign, Playwright
- **Data & Scientific Computing:** NumPy, SciPy, scikit-learn, statistical testing, kdb+/q (learning)
