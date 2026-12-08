# Venu Mittapalli

Senior Software Engineer & Technical Lead. I build production LLM and agentic AI applications on the JVM and in the cloud, and I lead the team that ships them.

7 years building production systems: LLM/agentic AI applications, real-time data streaming, and OAuth2/OIDC security across large microservice estates.

---

## Open source

Three tools for the same problem: AI coding agents write code that is out of date, claim work they did not do, and forget context between sessions. Each one checks itself in CI, so the claims below can be verified in the repo.

**[modern-java-guidance](https://github.com/venumittapalli576/modern-java-guidance)** — Get your coding agent off 2014 Java. 117 version-aware guides, a zero-dependency scanner and a Claude Code hook for Java 25, Spring Boot 4, Spring AI 2 and LangChain4j. Also catches LLM model ids that providers have already shut down.
- A self-test proves every guide against its own examples (152 detectors, 270 examples), and CI runs the scanner on JDK 17, 21 and 25 and builds the "after" examples on Spring Boot 4.
- Tried on spring-petclinic, jhipster-sample-app and apache/kafka before release; the false positives found on Kafka were fixed, and the README says so.

**[veridict](https://github.com/venumittapalli576/veridict)** — AI agent verification tool. Independently re-runs tests, checks the filesystem, and asks git whether what your AI coding agent *claims* it did is actually true.
- CLI plus a GitHub Action, with a test suite and CI. The demo in the README is real output that a script in the repo regenerates.

**[anamne](https://github.com/venumittapalli576/anamne)** — Brain-inspired local-first memory layer for Claude, Cursor, and any MCP-compatible AI tool. Three memory tiers (episodic / scratchpad / working), ACT-R activation decay, 22 MCP tools, local SQLite + ChromaDB.
- Published on PyPI, with tests that include an MCP integration test of the same handshake Claude uses.

**How these are built:** with AI coding agents, under my direction. That is the point of all three: an agent's output is only as good as the checks around it, so each project carries its own tests, CI and sources for its claims.

---

## What I work on

| Area | Technologies |
|---|---|
| AI / LLM | LangGraph · LangChain · Spring AI · LangChain4j · RAG · pgvector · AWS Bedrock · GCP Vertex AI · Ollama · MCP |
| Backend | Java · Spring Boot · Node.js · Apache Kafka · REST APIs · Microservices · event-driven streaming |
| Cloud | GCP · AWS · Docker · Kubernetes · GitHub Actions |
| Data | PostgreSQL · BigQuery · Apache Spark · Apache Iceberg · dbt · DynamoDB · Redis |
| Security | OAuth 2.0 · OpenID Connect · JWT · RBAC · API gateways |

---

## What I build at work

Most of my production work is in private repositories. In general terms it covers:

- **RAG systems** with re-ranking, guardrails and hybrid vector + keyword search
- **Agentic workflows** with pluggable tools and vendor-neutral model access
- **Evaluation and hallucination checks** for LLM output in production
- **High-volume event streaming** between Kafka and cloud messaging services
- **OAuth 2.0 / OIDC** authorization servers and API security

---

[LinkedIn](https://www.linkedin.com/in/venu-mittapalli-088245136) · Farmington Hills, MI
