# Hi, I'm Farnaz 👋

### Backend & AI Systems Engineer | Python · FastAPI · LLMs

[LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

I build products end to end: fast, accessible React interfaces, secure Python APIs, PostgreSQL data models, and AI features that are grounded, tested and measured.

---

## Featured projects

### 🧠 [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform): applied AI
Multi-tenant RAG API with **hybrid pgvector + full-text retrieval**, citation validation and layered guardrails, plus a developer agent whose tool use is **enforced by policy outside the model**. Every PR must pass RAG, adversarial, agent-context and latency **evaluation gates**. Tenant isolation is enforced twice: in every query and in the database with **PostgreSQL Row-Level Security**, verified by cross-tenant integration tests. Hardened for multi-replica deployment: rate limits and cache shared through Redis/Valkey, a **hash-chained, tamper-evident audit trail** of who saw which documents (query text never logged), strict JWT validation, security headers, and CodeQL and Bandit in CI. Includes a tested **Terraform** reference architecture for AWS (ECS Fargate, RDS, ALB, Secrets Manager, autoscaling). The live demo traces each question through the whole pipeline: guardrails, hybrid search, rank fusion, grounding and output checks.
`Python` `FastAPI` `PostgreSQL/pgvector` `Row-Level Security` `Redis/Valkey` `React` `TypeScript` `Anthropic/OpenAI` `Terraform` `CI eval gates`
**Harness evidence:** [Claude Code setup](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/CLAUDE.md) · [skills and hooks](https://github.com/FarnazNK/grounded-agent-platform/tree/feature/react-workspace-ui/.claude) · [planner/coder/reviewer](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/src/rag_agent/agent/team.py).

**[Live demo](https://grounded-agent-web.vercel.app)** · [API docs](https://grounded-agent-api.vercel.app/docs) · [Code](https://github.com/FarnazNK/grounded-agent-platform)

### 📊 [FinVision](https://github.com/FarnazNK/finvision): full-stack + AI
Portfolio tracker whose AI assistant **can't make up numbers**: it calls 5 deterministic analytics tools, and code checks every figure in the answer against the tool output and cites it. Advice, off-topic and prompt-injection requests are refused before the model runs, failures fall back to computed answers, and a **20-case eval set** runs in CI. **Customer figures never reach the model provider**: balances, weights and transactions are replaced with placeholders before the model sees them, and the server inserts the real values afterwards (a leak test checks every request: 38 values sent before, 0 now). Figures the user types are masked too, and identifiers such as emails, card and account numbers are removed from questions. The demo's market data comes from a **correlated price model** (geometric Brownian motion with Cholesky-correlated returns and mean-reverting intraday ticks), with statistical tests checking that realized volatilities and correlations match their targets. The same tools are exposed to Claude Code and Cursor through an **MCP server**.
`React` `TypeScript` `Zustand` `Zod` `three.js` `FastAPI` `Anthropic tool use` `Privacy by design` `MCP` `Evals`
**Harness and billing evidence:** [Claude Code setup](https://github.com/FarnazNK/finvision/blob/main/CLAUDE.md) · [skills, hooks and reviewers](https://github.com/FarnazNK/finvision/tree/main/.claude) · [MCP server](https://github.com/FarnazNK/finvision/blob/main/ai-service/app/mcp_server.py) · [Stripe subscription tests](https://github.com/FarnazNK/finvision/blob/main/ai-service/tests/test_billing.py).

**[Live website](https://farnaznk.github.io/finvision/)** · [Dashboard](https://farnaznk.github.io/finvision/app) · [Code](https://github.com/FarnazNK/finvision)

### 🔐 [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce): security-first e-commerce
React storefront and FastAPI backend built around the OWASP Top 10: **refresh-token rotation with theft detection**, constant-time login, RBAC and rate limiting. Checkout runs through **Stripe Checkout with a signature-verified webhook**, idempotent orders and race-safe stock that never oversells, tested under k6 load.
`React` `TypeScript` `Tailwind` `FastAPI` `PostgreSQL` `Stripe`
**[Live storefront](https://secureshop-storefront.vercel.app)** · [API reference](https://secureshop-api.vercel.app/api/reference) · [Code](https://github.com/FarnazNK/secureshop-ecommerce)

---

## Tech I use

| Area | Technologies |
| --- | --- |
| **Frontend** | TypeScript, React, Vite, Zustand, Zod, React Query, Tailwind CSS, styled-components, Recharts, three.js / WebGL |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, REST, GraphQL, Redis, Django REST Framework |
| **AI coding harnesses** | Claude Code, MCP (Model Context Protocol), project instructions, skills, pre/post-edit hooks, read-only reviewer subagents, policy-controlled planner/coder/reviewer workflows |
| **Applied AI** | Anthropic and OpenAI APIs, tool calling, RAG, hybrid search, pgvector, guardrails, evaluation pipelines, keeping sensitive data away from model providers |
| **Quant & simulation** | Geometric Brownian motion, correlated returns (Cholesky), Ornstein–Uhlenbeck processes, seeded reproducible simulation, statistical testing |
| **Security** | OWASP Top 10, JWT and refresh-token rotation, rate limiting, audit logging, input validation, CodeQL, Bandit, dependency audits |
| **Quality & delivery** | Jest, React Testing Library, Vitest, Playwright, pytest, GitHub Actions, Docker, Kubernetes, AWS, Azure DevOps |


> All demos run on synthetic or simulated data. Each project's README explains exactly what's live and what isn't.
