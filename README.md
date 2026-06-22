# Venu Mittapalli

Senior Software Engineer & Technical Lead at Volkswagen Group of America — Connected Services & AI org.

7 years building production systems at scale: LLM/agentic AI applications, connected-vehicle platforms, real-time data streaming, and OAuth2/OIDC security infrastructure across 50+ microservices.

---

## Open source

**[veridict](https://github.com/venumittapalli576/veridict)** — AI agent verification tool. Independently re-runs tests, checks the filesystem, and asks git whether what your AI coding agent *claims* it did is actually true. CLI + GitHub Action.

**[anamne](https://github.com/venumittapalli576/anamne)** — Brain-inspired local-first memory layer for Claude, Cursor, and any MCP-compatible AI tool. Three memory tiers (episodic / scratchpad / working), ACT-R activation decay, 21 MCP tools, local SQLite + ChromaDB.

---

## What I work on

| Area | Technologies |
|---|---|
| AI / LLM | LangGraph · LangChain · Spring AI · RAG · pgvector · AWS Bedrock (Claude) · GCP Vertex AI (Gemini) · Vertex AI Search · Ollama |
| Backend | Java · Spring Boot · Node.js (Fastify) · Apache Kafka · REST APIs · Microservices · event-driven streaming |
| Cloud | GCP · AWS · Docker · Kubernetes (GKE) · GitHub Actions · Cloud Build |
| Data | PostgreSQL · BigQuery · Apache Spark · Apache Iceberg · dbt · DynamoDB · Redis |
| Security | OAuth 2.0 · OpenID Connect · JWT · RBAC · API gateway (Kong) |

---

## At work (not on GitHub)

Most of my production work lives in private enterprise repos, but here's what it covers:

- **RAG pipeline** on Vertex AI Search with a semantic re-ranker agent and guardrail layers (Java, Spring AI, ~43K lines)
- **Agentic ticket routing** — plugin-based LLM system (Orchestrator + Plugin Registry, vendor-neutral LLM factory: Ollama / Claude / Gemini)
- **LangGraph pipeline** on AWS Bedrock (Claude) with hallucination checking and hybrid pgvector + BM25 RAG
- **EV charging platform** (eMSP) built from scratch — OCPI 2.1.1, Tesla connectors, multi-tenant, token auth
- **15 Kafka listener services** routing high-volume vehicle telematics between Apache Kafka and Google Cloud Pub/Sub
- **OAuth 2.0 / OIDC authorization server** with JWT issuance/validation/introspection and user consent

---

[LinkedIn](https://linkedin.com/in/venu-m-088245136) · venumittapalli7@gmail.com · Northville, MI
