### Nguyen Hong Nhat Long

**AI / LLM Engineer** in Ho Chi Minh City. B.Sc. Information Systems, UIT (VNU HCM), November 2026.

I build LLM agents and ML services that are measured, deployed and honest about what they cannot do.

Six months at HQSoft building MCP-based agent workflows that refactor T-SQL stored procedures
into PL/pgSQL across 10M+ row schemas, plus a four-layer data parity framework for the
MSSQL -> PostgreSQL migration.

**Working with** Python · FastAPI · PostgreSQL · Redis/RQ · Docker · React/TypeScript · MCP · C# · .NET · SQL Server · Azure Databricks

**Selected work**

- [agent-runtime-platform](https://github.com/nhatlong220804/agent-runtime-platform) -
  durable, sandboxed agent runtime (v0.1.0): FastAPI + PostgreSQL + Redis/RQ control plane,
  Docker sandbox per attempt, policy-gated MCP Tool Gateway with one-time approvals and
  token/cost budgets, version-diff evaluation and a React console streaming the live trace.
  4/4 CI jobs green; *not production-ready* (accepted risks are listed in the README)
- [rag-banking-assistant](https://github.com/nhatlong220804/rag-banking-assistant) -
  Vietnamese banking-policy Q&A (v0.7.0): hybrid BM25 + dense retrieval with metadata routing,
  page-level citations (precision 0.975), calibrated refusal and a CI-run evaluation gate over
  a 150-question golden set (synthetic 61-PDF corpus)
- [fraud-detection-platform](https://github.com/nhatlong220804/fraud-detection-platform) -
  real-time card-fraud scoring API with calibrated probabilities, cost-based thresholds,
  reason codes and drift monitoring; measured at 607 req/s, p95 118 ms
- [mcp-sql-agent](https://github.com/nhatlong220804/mcp-sql-agent) -
  read-only MCP server: five tools, two independent write guards (statement validation +
  `mode=ro` SQLite) and TF-IDF retrieval over policy documents (best MRR 0.91)
- [Real-time-ETL-System-with-Azure-Databricks](https://github.com/nhatlong220804/Real-time-ETL-System-with-Azure-Databricks) -
  streaming telemetry from Event Hubs through Delta Lake bronze/silver/gold into a Power BI dashboard
- [Hybrid-Machine-Learning-Model-for-Solar-Power-Forecasting](https://github.com/nhatlong220804/Hybrid-Machine-Learning-Model-for-Solar-Power-Forecasting) -
  BiGRU + XGBoost short-term solar output forecasting, 18 years of hourly Hanoi data

nhnl.r22@gmail.com · [LinkedIn](https://www.linkedin.com/in/longnhat/) · [Portfolio](https://github.com/nhatlong220804/ai-portfolio)
