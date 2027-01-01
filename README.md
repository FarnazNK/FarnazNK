# Farnaz Nasehi

**AI Engineer** · M.Sc. Physics (Data Analysis & Scientific Computing), University of Calgary · [LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

**I build AI systems whose answers and actions are checked by code.** The model proposes, code verifies, and a person approves anything that matters.

## Selected work

### [FinVision](https://github.com/FarnazNK/finvision) · [Demo](https://farnaznk.github.io/finvision/)
AI agent that searches conflicting contracts for a way to cover a bill, then drafts the email.
- Code rejects any plan with a wrong quote, an outdated contract or a balance that still falls short
- Scored **27 of 30** on a live agent test with conflicting contracts and trick questions
- An audit trail records every step, every rejection and who approved the plan
- Invoice photos are read in the browser and never uploaded

### [Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform) · [Demo](https://grounded-agent-web.vercel.app)
Multi-tenant document Q&A that cites its sources, or refuses when evidence is missing.
- Reranking raised correct-document citations from **60% to 86%** on a held-out set
- Row-level security, prompt-injection filtering and a tamper-evident audit log

### [Production Engineering Platform](https://github.com/FarnazNK/production-engineering-platform)
Service generator and release pipeline with scanned, signed container images.
- AI loop repairs broken dependency updates, re-runs the tests and hands the fix to a person
- Caught a model passing tests by deleting a check, and now rejects such fixes

### [SecureShop](https://github.com/FarnazNK/secureshop-ecommerce) · [Demo](https://secureshop-storefront.vercel.app)
FastAPI and React store with Stripe test-mode checkout.
- 200 buyers racing for 50 units produced exactly **50 orders**
- About 3,600 retried checkouts created no duplicate orders

## Skills

**AI:** agents, RAG, LLM evals, guardrails, MCP<br>
**Backend:** Python, FastAPI, PostgreSQL, Redis, TypeScript, React<br>
**Delivery:** Docker, Docker Compose, Kubernetes, GitHub Actions, Argo CD, Prometheus
