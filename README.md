# Hi, I'm Farnaz 👋

### Software Engineer | Backend Engineering & Applied AI

**Python · FastAPI · PostgreSQL · React · TypeScript · LLMs**

[LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/) · [Featured projects](#featured-projects)

I build secure backend services, reliable AI-powered applications, and end-to-end software products. I focus on API architecture, data privacy, AI evaluation, automated testing, and cloud infrastructure.

## Featured projects

### [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform) — Reliable AI systems

Multi-tenant RAG and AI agent platform designed for grounded answers, secure document access, and controlled tool execution.

- Hybrid vector and full-text retrieval with citation validation.
- Tenant isolation enforced in application queries and PostgreSQL Row-Level Security, with cross-tenant integration tests.
- Policy-controlled agent tools, tamper-evident audit logs, and CI evaluation gates for retrieval, adversarial inputs, agent context, and latency.
- Redis-backed shared caching and rate limits, plus a tested AWS Terraform reference architecture.

**Stack:** Python, FastAPI, PostgreSQL/pgvector, Redis, React, TypeScript, Terraform

[Live demo](https://grounded-agent-web.vercel.app) · [Source code](https://github.com/FarnazNK/grounded-agent-platform) · [API docs](https://grounded-agent-api.vercel.app/docs)

### [FinVision](https://github.com/FarnazNK/finvision) — Financial analytics & applied AI

Full-stack portfolio analytics platform with a privacy-preserving AI assistant and statistically tested market simulation.

- Five deterministic analytics tools, with numerical answer validation and computed fallbacks.
- Sensitive financial values masked before model requests; a leak regression test checks the masking.
- 20-case AI evaluation suite in CI, plus MCP integration for developer tools.

**Stack:** React, TypeScript, FastAPI, Anthropic, MCP

[Live website](https://farnaznk.github.io/finvision/) · [Dashboard](https://farnaznk.github.io/finvision/app) · [Source code](https://github.com/FarnazNK/finvision)

### [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce) — Secure e-commerce

Security-first storefront and backend with authenticated APIs, payment processing, and concurrency-safe order management.

- Refresh-token rotation with theft detection, role-based access control, and rate limiting.
- Stripe Checkout with signature-verified webhooks and idempotent order processing.
- Race-safe inventory management tested under k6 load.

**Stack:** Python, FastAPI, PostgreSQL, React, TypeScript, Stripe

[Live storefront](https://secureshop-storefront.vercel.app) · [Source code](https://github.com/FarnazNK/secureshop-ecommerce) · [API reference](https://secureshop-api.vercel.app/api/reference)

## Engineering strengths

| Area | Focus |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, REST APIs |
| Applied AI | RAG, tool calling, hybrid retrieval, guardrails, MCP, evaluation pipelines |
| Frontend | React, TypeScript, Vite, Zustand, Tailwind CSS |
| Security | Tenant isolation, JWT, RBAC, data privacy, OWASP, audit logging |
| Quality & delivery | pytest, Playwright, Vitest, GitHub Actions, Docker, AWS, Terraform |

## Engineering workflow

I use automated tests, CI quality gates, security checks, and documented architectural decisions to make software easier to maintain and verify. My AI development workflows include project instructions, skills, hooks, reviewer agents, and policy-controlled tool use.

[Agent workflow examples](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/CLAUDE.md) · [FinVision development workflow](https://github.com/FarnazNK/finvision/blob/main/CLAUDE.md)

---

All demos use synthetic or simulated data. Project documentation explains what is live, what is tested, and what is a reference implementation.

**Connect:** [LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)
