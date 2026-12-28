Software engineering, applied AI and quantitative computing.

M.Sc. Physics — Data Analysis & Scientific Computing, University of Calgary · [LinkedIn](https://www.linkedin.com/in/farnaz-nasehi/)

## Selected work

**[FinVision](https://github.com/FarnazNK/finvision)** — A cash-flow and currency-risk calculator. Checks foreign bills and invoices against a Canadian dollar budget, using real Bank of Canada rates. Shows which bill would leave you short, when and by how much, including if a customer pays late or exchange rates rise. AI only helps match a question to the right calculation or facts; code does the math, and invoices stay in the browser. Drop and volatility results are cross-checked in **kdb+/q**.

[Live site](https://farnaznk.github.io/finvision/) · [Cash-flow code](https://github.com/FarnazNK/finvision/blob/main/src/features/invoices/cashFlow.ts) · [Invoice question handling](https://github.com/FarnazNK/finvision/blob/main/src/features/invoices/agent.ts) · [q code](https://github.com/FarnazNK/finvision/blob/main/market_lab/q/fx_check.q) · [Quant methods](https://github.com/FarnazNK/finvision/blob/main/docs/quantitative-finance.md)

**[Grounded Agent Platform](https://github.com/FarnazNK/grounded-agent-platform)** — Multi-tenant AI infrastructure and agentic systems. Hybrid retrieval, structured extraction, policy-controlled agents, PostgreSQL row-level security, automated evaluations, optional LangSmith tracing and cloud-native architecture.

[Retrieval](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/src/rag_agent/retrieval.py) · [Agent harness](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/src/rag_agent/agent/harness.py) · [Tenant isolation tests](https://github.com/FarnazNK/grounded-agent-platform/blob/feature/react-workspace-ui/tests/test_row_level_security.py) · [Demo](https://grounded-agent-web.vercel.app)

**[SecureShop](https://github.com/FarnazNK/secureshop-ecommerce)** — Secure full-stack commerce and transactional backend architecture. Concurrent inventory management, idempotent payment processing, fault recovery, database-backed distributed rate limiting and read-only AWS Bedrock AgentCore integration.

[Payment implementation](https://github.com/FarnazNK/secureshop-ecommerce/blob/main/backend/app/services/payments.py) · [Recovery jobs](https://github.com/FarnazNK/secureshop-ecommerce/blob/main/backend/app/jobs/payments.py) · [AgentCore integration](https://github.com/FarnazNK/secureshop-ecommerce/blob/main/backend/app/agentcore_readonly.py) · [Demo](https://secureshop-storefront.vercel.app)

**[Production Engineering Platform](https://github.com/FarnazNK/production-engineering-platform)** — A Python software factory that creates, tests, packages and releases services. Includes security scans, Kubernetes canary releases, Argo CD and Prometheus monitoring.

[Source and architecture](https://github.com/FarnazNK/production-engineering-platform#architecture)

## Skills

- **Languages:** Python, TypeScript, SQL and q (learning)
- **Quant:** NumPy, SciPy, risk modeling, portfolio optimization, backtesting and kdb+
- **AI:** LLM applications, retrieval, evaluations, privacy masking, MCP and Cloudflare Workers AI
- **Backend and cloud:** FastAPI, PostgreSQL, Docker, Kubernetes and GitHub Actions
