# Hi, I'm Farnaz 👋

### Backend & AI Systems Engineer | Python · FastAPI · LLMs

[LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

I build products end to end: fast, accessible React interfaces, secure Python APIs, PostgreSQL data models, and AI features that are grounded, tested and measured.

---

## Featured projects

### 🧠 [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform): applied AI
Multi-tenant RAG API with **hybrid pgvector + full-text retrieval**, citation validation and layered guardrails, plus a developer agent whose tool use is **enforced by policy outside the model**. Every PR must pass RAG, adversarial, agent-context and latency **evaluation gates**. Tenant isolation is enforced twice: in every query and in the database with **PostgreSQL Row-Level Security**, verified by cross-tenant integration tests. Hardened for multi-replica deployment: rate limits and cache shared through Redis/Valkey, a **hash-chained, tamper-evident audit trail** of who saw which documents (query text never logged), strict JWT validation, security headers, and CodeQL and Bandit in CI. Includes a tested **Terraform** reference architecture for AWS (ECS Fargate, RDS, ALB, Secrets Manager, autoscaling). The live demo traces each question through the whole pipeline: guardrails, hybrid search, rank fusion, grounding and output checks.
`Python` `FastAPI` `PostgreSQL/pgvector` `Row-Level Security` `Redis/Valkey` `React` `TypeScript` `Anthropic/OpenAI` `Terraform` `CI eval gates`
**Harness evidence:** [Claude Code setup](https://github.com/FarnazNK/grounded-agent-platform/blob/HEAD/CLAUDE.md) · [skills and hooks](https://github.com/FarnazNK/grounded-agent-platform/tree/HEAD/.claude) · [planner/coder/reviewer](https://github.com/FarnazNK/grounded-agent-platform/blob/HEAD/src/rag_agent/agent/team.py).

**[Live demo](https://grounded-agent-web.vercel.app)** · [API docs](https://grounded-agent-api.vercel.app/docs) · [Code](https://github.com/FarnazNK/grounded-agent-platform)

### 📊 [FinVision](https://github.com/FarnazNK/finvision): full-stack + AI
Portfolio tracker whose AI assistant **can't make up numbers**: it calls 5 deterministic analytics tools, and code checks every figure in the answer against the tool output and cites it. Advice, off-topic and prompt-injection requests are refused before the model runs, failures fall back to computed answers, and a **20-case eval set** runs in CI. **Customer figures never reach the model provider**: balances, weights and transactions are replaced with placeholders before the model sees them, and the server inserts the real values afterwards (a leak test checks every request: 38 values sent before, 0 now). Figures the user types are masked too, and identifiers such as emails, card and account numbers are removed from questions. The demo's market data comes from a **correlated price model** (geometric Brownian motion with Cholesky-correlated returns and mean-reverting intraday ticks), with statistical tests checking that realized volatilities and correlations match their targets. The same tools are exposed to Claude Code and Cursor through an **MCP server**. A **quant module** adds sample, EWMA and Ledoit-Wolf covariance, Markowitz optimization (minimum-variance, target-return, max-Sharpe and the efficient frontier with per-asset and group limits), walk-forward backtests without look-ahead, VaR backtesting (Kupiec, Christoffersen, Basel traffic light) and multi-currency valuation, each validated against closed-form or reference results.
`React` `TypeScript` `Zustand` `Zod` `three.js` `FastAPI` `SciPy` `Anthropic tool use` `Privacy by design` `MCP` `Evals`
**Harness, billing and quant evidence:** [Claude Code setup](https://github.com/FarnazNK/finvision/blob/main/CLAUDE.md) · [skills, hooks and reviewers](https://github.com/FarnazNK/finvision/tree/main/.claude) · [MCP server](https://github.com/FarnazNK/finvision/blob/main/ai-service/app/mcp_server.py) · [Stripe subscription tests](https://github.com/FarnazNK/finvision/blob/main/ai-service/tests/test_billing.py) · [risk engine](https://github.com/FarnazNK/finvision/blob/main/ai-service/app/risk_engine.py) · [optimizer](https://github.com/FarnazNK/finvision/blob/main/ai-service/app/portfolio_optimizer.py) · [risk backtesting](https://github.com/FarnazNK/finvision/blob/main/ai-service/app/risk_backtesting.py).

**[Live website](https://farnaznk.github.io/finvision/)** · [Dashboard](https://farnaznk.github.io/finvision/app) · [Code](https://github.com/FarnazNK/finvision)

### 🔐 [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce): security-first e-commerce
React storefront and FastAPI backend built around the OWASP Top 10: **refresh-token rotation with theft detection**, constant-time login, RBAC and rate limiting. Checkout runs through **Stripe Checkout with a signature-verified webhook**, idempotent orders and race-safe stock that never oversells, tested under k6 load.
`React` `TypeScript` `Tailwind` `FastAPI` `PostgreSQL` `Stripe`
**[Live storefront](https://secureshop-storefront.vercel.app)** · [API reference](https://secureshop-api.vercel.app/api/reference) · [Code](https://github.com/FarnazNK/secureshop-ecommerce)

### More projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [**TxnIntel**](https://github.com/FarnazNK/txn-intel) | Financial-transaction ML: anomaly detection (Keras autoencoder + classifier), churn prediction (PyTorch MLP), two-tower recommendations, a point-in-time feature store with a Redis online cache, a champion/challenger model registry and PSI/KS drift monitoring. Results are measured on a chronological holdout in CI, with the small sample size stated alongside them. | `Python` `PyTorch` `TensorFlow/Keras` `scikit-learn` `FastAPI` `PostgreSQL` `Redis` |
| [**FlowState**](https://github.com/FarnazNK/FlowState) | Workflow automation with human-in-the-loop AI document intake: an explicit run state machine, schema-validated LLM extraction, and audit events written in the same transaction as each state change, with stale concurrent updates rejected. [Live demo](https://flowstate-steel-psi.vercel.app) | `TypeScript` `React` `tRPC` `Effect` `Zod` `PostgreSQL` `Vitest` |
| [**cpp-thread-pool**](https://github.com/FarnazNK/cpp-thread-pool) | Dependency-free C++17 thread pool: `submit()` any callable and get a `std::future`, exceptions propagate to the caller, tasks run outside the queue lock, plus `wait_idle()` and safe shutdown. | `C++17` `Concurrency` |

---

## Tech I use

| Area | Technologies |
| --- | --- |
| **Frontend** | TypeScript, React, Vite, Zustand, Zod, React Query, tRPC, Tailwind CSS, styled-components, Recharts, three.js / WebGL |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, REST, GraphQL, Redis, Effect (TypeScript), Django REST Framework, C++17 |
| **AI coding harnesses** | Claude Code, MCP (Model Context Protocol), project instructions, skills, pre/post-edit hooks, read-only reviewer subagents, policy-controlled planner/coder/reviewer workflows |
| **Applied AI** | Anthropic and OpenAI APIs, tool calling, RAG, hybrid search, pgvector, guardrails, evaluation pipelines, keeping sensitive data away from model providers |
| **Machine learning** | PyTorch, TensorFlow/Keras, scikit-learn, anomaly detection, recommender systems, feature stores, model registries, drift monitoring (PSI/KS) |
| **Quant & simulation** | Geometric Brownian motion, correlated returns (Cholesky), Ornstein–Uhlenbeck processes, seeded reproducible simulation, covariance estimation (EWMA, Ledoit-Wolf), Markowitz optimization, VaR/CVaR and VaR backtesting, statistical testing |
| **Security** | OWASP Top 10, JWT and refresh-token rotation, rate limiting, audit logging, input validation, CodeQL, Bandit, dependency audits |
| **Quality & delivery** | Jest, React Testing Library, Vitest, Playwright, pytest, GitHub Actions, Docker, Kubernetes, AWS, Azure DevOps |


> All demos run on synthetic or simulated data. Each project's README explains exactly what's live and what isn't.
