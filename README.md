# Hi, I'm Farnaz 👋

### Backend & AI Systems Engineer | Python · FastAPI · LLMs

[LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

I build products end to end: fast, accessible React interfaces, secure Python APIs, PostgreSQL data models, and AI features that are grounded, tested and measured.

---

## Featured projects

### ⚙️ [FlowState](https://github.com/FarnazNK/FlowState): workflow automation + AI document intake
Full-stack TypeScript app with a React dashboard and a **tRPC API on Node.js**, built with Zod validation, Effect services and PostgreSQL. **Durable workflows** run on a PostgreSQL job worker: jobs are claimed with `SKIP LOCKED` leases and lease tokens, retried with exponential backoff, and marked failed with their error after a set number of attempts. Runs move through a **state machine with optimistic concurrency** (stale transitions are rejected), and every state change writes an **audit event in the same transaction**. **AI document intake**: Zod validates OpenAI-extracted fields before anything is saved, then the run moves to human approval. Keyset pagination and indexed full-text search.
`TypeScript` `Node.js` `tRPC` `Effect` `Zod` `PostgreSQL` `React` `OpenAI` `Vitest`
**[Live demo](https://flowstate-steel-psi.vercel.app)** · [API docs](https://flowstate-steel-psi.vercel.app/docs) · [Code](https://github.com/FarnazNK/FlowState)

### 📊 [FinVision](https://github.com/FarnazNK/finvision): full-stack + AI
Portfolio tracker whose AI assistant **can't make up numbers**: it calls 5 deterministic analytics tools, and code checks every figure in the answer against the tool output and cites it. Advice, off-topic and prompt-injection requests are refused before the model runs, failures fall back to computed answers, and a **20-case eval set** runs in CI. **Customer figures never reach the model provider**: balances, weights and transactions are replaced with placeholders before the model sees them, and the server inserts the real values afterwards (a leak test checks every request: 38 values sent before, 0 now). The demo's market data comes from a **correlated price model** (geometric Brownian motion with Cholesky-correlated returns and mean-reverting intraday ticks), with statistical tests checking that realized volatilities and correlations match their targets. The same tools are exposed to Claude Code and Cursor through an **MCP server**.
`React` `TypeScript` `Zustand` `Zod` `three.js` `FastAPI` `Anthropic tool use` `Privacy by design` `MCP` `Evals`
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
| **Applied AI** | Anthropic and OpenAI APIs, tool calling, RAG, hybrid search, pgvector, guardrails, evaluation pipelines, keeping sensitive data away from model providers |
| **Quant & simulation** | Geometric Brownian motion, correlated returns (Cholesky), Ornstein–Uhlenbeck processes, seeded reproducible simulation, statistical testing |
| **Security** | OWASP Top 10, JWT and refresh-token rotation, rate limiting, audit logging, input validation, CodeQL, Bandit, dependency audits |
| **Quality & delivery** | Jest, React Testing Library, Vitest, Playwright, pytest, GitHub Actions, Docker, Kubernetes, AWS, Azure DevOps |


> All demos run on synthetic or simulated data. Each project's README explains exactly what's live and what isn't.
