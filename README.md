# Farnaz Nasehi

**Backend, AI and quantitative software engineering** · M.Sc. Physics (Data Analysis & Scientific Computing), University of Calgary · [LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

I build systems that have to be right, not just run: payments that never charge twice, AI answers that cite their sources or refuse, finance figures computed by tested code instead of a language model, and releases that stop themselves when something looks wrong.

---

## Selected work

### [FinVision](https://github.com/FarnazNK/finvision): cash-flow and currency risk
Shows a Canadian business which foreign-currency bill would leave it short, on what date and by how much, using Bank of Canada rates. An AI agent answers questions and drafts a way out, but code does the maths and checks every quote and number before you see it.

- **790 automated tests** (208 frontend, 582 backend) plus browser tests at six screen sizes
- Python and **kdb+/q** produce the same currency figures in 6 of 6 cross-checks
- Invoice reader: 48 of 48 fields read correctly or left blank on test invoices; live AI currency answers scored 38 of 40
- MCP server, privacy masking and guardrails; [live demo](https://farnaznk.github.io/finvision/) · [API docs](https://finvision-api.vercel.app/docs)

### [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform): document Q&A with citations
Multi-tenant RAG API that answers only from a workspace's own documents, cites them, and refuses when the evidence isn't there.

- Hybrid search (pgvector + full-text) with reranking: correct-document citations **60% → 86%**, mean reciprocal rank **0.74 → 0.91** on a held-out set, for under 1 ms added p95 latency
- Structured extraction: 63/63 valid samples accepted, 11/11 invalid ones rejected
- PostgreSQL row-level security, prompt-injection filtering, PII redaction, hash-chained audit log
- Planner / coder / reviewer agent with code-enforced tool permissions; [demo](https://grounded-agent-web.vercel.app)

### [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce): secure commerce backend
FastAPI + React store with Stripe test-mode checkout, built around the OWASP Top 10.

- **182 req/s with 0% unexpected errors** in a local k6 load test (2 processes, 2-vCPU machine), [results](https://github.com/FarnazNK/secureshop-ecommerce/blob/main/load/README.md)
- Under every load level: 200 buyers racing for 50 units → exactly 50 orders; ~3,600 retried checkouts all returned the original order
- Refresh-token rotation with reuse detection, RBAC, shared rate limiting, circuit breaker for Stripe outages; 71 backend tests

### [Production Engineering Platform](https://github.com/FarnazNK/production-engineering-platform): safe service delivery
Generates a new service with tests, CI/CD, Kubernetes manifests and monitoring, then ships it in a way that catches bad releases.

- Each image is built once, scanned with Trivy, published by digest, **signed with Cosign** and given an SPDX SBOM, [verifiable publicly](https://github.com/FarnazNK/production-engineering-platform#verified-results)
- Argo Rollouts canary (20% → 50%) that stops on >1% errors or >5% slow requests, judged on the new version's own metrics
- 42 tests + 6 PostgreSQL integration tests, coverage floor enforced in CI; dependency updates merged only after green CI

### [AI Dev Toolkit](https://github.com/FarnazNK/ai-dev-toolkit): shared LLM engineering tooling
Versioned, validated prompts with an eval harness, reusable GitHub Actions workflows (Python CI, prompt evals, AI pull-request review) and a Claude Code plugin.

### Also
[TxnIntel](https://github.com/FarnazNK/txn-intel): transaction anomaly detection, churn and recommendation models (PyTorch, TensorFlow) with a model registry and drift monitoring · [cpp-thread-pool](https://github.com/FarnazNK/cpp-thread-pool): dependency-free C++17 thread pool

---

## Skills

- **Languages:** Python, TypeScript, SQL, C++, q (learning)
- **AI engineering:** RAG, LLM evals, agents and tool calling, MCP, Claude Code, guardrails, prompt-injection defenses
- **Backend:** FastAPI, PostgreSQL, Redis, idempotency, concurrency, payments (Stripe)
- **Platform:** Docker, Kubernetes, Argo CD / Rollouts, GitHub Actions, Prometheus, Grafana, Trivy, Cosign
- **Quant and ML:** NumPy, SciPy, risk modeling, volatility, backtesting, kdb+/q, PyTorch, scikit-learn
