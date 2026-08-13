# Jesse Hughes

AI engineer and technical lead in Brisbane. I build agentic systems and the data platforms
underneath them — currently lead designer of an enterprise agentic platform where LLM agents answer
natural-language questions over a Kafka → Iceberg → Trino lakehouse.

Most of my work sits on the unglamorous half of AI engineering: evaluation, orchestration, tool
design, and getting systems to behave predictably enough to run unattended.

### Selected work

**[agent-factory](https://github.com/Jesse-Lee-Hughes/agent-factory)** — an agentic software
factory. Two loops — Intake (idea → agent-ready spec) and Execution (spec → merged, verified code) —
bounded by two deterministic checkpoints: an objective `make verify` gate and human merge. The
contract between them is *agent-ready*: a ticket whose acceptance criteria are expressible as tests.

**[equanimity](https://github.com/Jesse-Lee-Hughes/equanimity)** — a skill factory. AI-authored
capabilities are written acceptance-test-first, then proven against a throwaway app inside a
graduated sandbox (Dry → Sandbox → Contained-real → Production) before anything is trusted to use
them. TDD for AI-built capabilities, with a provider-agnostic execution harness underneath.

**[rag](https://github.com/Jesse-Lee-Hughes/rag)** — *Mook*, a full-stack RAG proof of concept.
FastAPI backend with document ingestion (PDF, Excel, URL) and vector search, React/Vite front end,
and pluggable LLM providers: Claude CLI, Azure OpenAI, OpenAI, or an offline mock.

**[codex_multi_agent_demo](https://github.com/Jesse-Lee-Hughes/codex_multi_agent_demo)** —
a minimal multi-agent system in Python: a routing agent dispatching to specialists, each wrapping a
Google ADK agent, over a shared registry and context layer.

**[personal_assistant](https://github.com/Jesse-Lee-Hughes/personal_assistant)** — composable agent
workflows on Google ADK. Reusable `AgentSpec` definitions, a `WorkflowBuilder` for chaining steps,
and real Google Workspace tool integrations.

### Tech

Python · TypeScript · FastAPI · React · PydanticAI · MCP · Kafka · Apache Iceberg · Trino ·
Dagster · Kubernetes · Docker · Terraform

[LinkedIn](https://linkedin.com/in/hughesjesse)
