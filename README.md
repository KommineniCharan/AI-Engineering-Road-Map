# Python and AI Project Workspace

This directory is a multi-project workspace containing AI tutorials, application examples, data science projects, templates, system prompts, and supporting assets. It is not a single installable application or monorepo: projects have independent dependencies and must be run from their own folders.

## Project Index

### AI and LLM Applications

| Folder | Description |
| --- | --- |
| [`ai-cookbook/`](ai-cookbook/) | Copy-and-paste examples for agents, RAG, MCP servers, model integrations, workflow patterns, and AI tools. |
| [`document-copilot/`](document-copilot/) | Full-stack document chatbot that queries a document corpus and returns sourced answers. |
| [`e2e-invoice-review/`](e2e-invoice-review/) | End-to-end invoice and receipt review app using document extraction, finance rules, SQLite, and a human review interface. |
| [`fastapi-tutorial/`](fastapi-tutorial/) | FastAPI examples for building AI applications. |
| [`langchain-experiments/`](langchain-experiments/) | LangChain experiments covering YouTube transcripts, embeddings, FAISS, search, OpenAI functions, PostgreSQL/pgvector, Slack, and LangSmith. |
| [`local-chat/`](local-chat/) | Tauri desktop chat application for Ollama with chat and coding-agent modes. |
| [`openai-python-tutorial/`](openai-python-tutorial/) | OpenAI Python SDK examples covering endpoints, Assistants, embeddings, function calling, and structured output. |
| [`pgvectorscale-rag-solution/`](pgvectorscale-rag-solution/) | Docker and Python RAG tutorial using PostgreSQL, pgvectorscale, embeddings, hybrid search, and OpenAI. |
| [`pydantic-ai-tutorial/`](pydantic-ai-tutorial/) | Examples and explanations for building typed agents with PydanticAI. |
| [`pydantic-crash-course/`](pydantic-crash-course/) | Pydantic crash course with data models, validation, nested models, settings, and structured LLM output. |
| [`python-whatsapp-bot/`](python-whatsapp-bot/) | Flask webhook application for Meta WhatsApp Cloud API messaging with optional OpenAI Assistant integration. |
| [`streamlit-chatbot-interface/`](streamlit-chatbot-interface/) | Minimal Streamlit chatbot interface. |

### AI Learning and Reference Material

| Folder | Description |
| --- | --- |
| [`ai-fundamentals/`](ai-fundamentals/) | Python foundations for building AI solutions, including NumPy, pandas, and matplotlib examples. |
| [`python-course/`](python-course/) | Python learning material organized by language basics, control flow, data structures, functions, and libraries/APIs. |
| [`pydantic-crash-course/`](pydantic-crash-course/) | Concise Pydantic course and source examples. |
| [`single-file-ai-agent-tutorial/`](single-file-ai-agent-tutorial/) | Single-file AI agent tutorial using a small Python implementation and tool-calling patterns. |
| [`system-prompts-and-models-of-ai-tools/`](system-prompts-and-models-of-ai-tools/) | Reference collection of publicly available AI coding-agent prompts and tool specifications. |
| [`glaido-skills/`](glaido-skills/) | Agent skills and templates for creating Glaido MCP servers and voice-oriented workflows. |

### Data Science and Machine Learning

| Folder | Description |
| --- | --- |
| [`daily-bike-shares/`](daily-bike-shares/) | Bike-sharing demand exploration and modeling project. |
| [`data-science-datasets/`](data-science-datasets/) | Shared datasets used in data science examples, including sensor and motion data. |
| [`data-science-template/`](data-science-template/) | Cookiecutter-style Python data science project template with data, notebooks, reports, models, and source directories. |
| [`df-data-science-template/`](df-data-science-template/) | Datalumina data science project template with the standard data science directory layout. |
| [`df-general-project-template/`](df-general-project-template/) | General Datalumina project template for scripts, reports, documentation, images, and source files. |
| [`data-science-tutorials/`](data-science-tutorials/) | General data science tutorial notebooks and Python examples. |
| [`matplotlib-tutorials/`](matplotlib-tutorials/) | Matplotlib tutorials and visualization examples. |
| [`pandas-tutorials/`](pandas-tutorials/) | Pandas tutorials with datasets and source notebooks/scripts. |
| [`tracking-barbell-exercises/`](tracking-barbell-exercises/) | Barbell exercise sensor data processing, feature engineering, clustering, and classification project. |

### Templates and Tooling

| Folder | Description |
| --- | --- |
| [`ai-project-template/`](ai-project-template/) | Modern Python/uv boilerplate for AI and GenAI applications. |
| [`bama/`](bama/) | Claude-style Mac app and agent skill templates, scripts, specifications, and UI workflows. |
| [`bawa/`](bawa/) | Windows app and agent skill templates, scripts, specifications, and C#/.NET/WinUI workflows. |
| [`alfred-ai-spellfixer/`](alfred-ai-spellfixer/) | Alfred workflows that use Claude or OpenAI to correct and improve text. |

### Websites and Infrastructure

| Folder | Description |
| --- | --- |
| [`daveebbelaar.github.io/`](daveebbelaar.github.io/) | Static portfolio website with HTML, CSS, JavaScript, and image assets. |
| [`langfuse-self-hosted/`](langfuse-self-hosted/) | Docker Compose setup for running Langfuse locally or on a server. |

### Placeholder or Minimal Projects

| Folder | Description |
| --- | --- |
| [`ai-experiments/`](ai-experiments/) | Starter area for experiments, with source, images, and documentation directories. |

## Recommended Entry Points

- Start from [`python-whatsapp-bot/`](python-whatsapp-bot/) for a runnable Flask and WhatsApp webhook example.
- Start from [`ai-project-template/`](ai-project-template/) for a modern Python AI application scaffold.
- Start from [`document-copilot/`](document-copilot/) or [`e2e-invoice-review/`](e2e-invoice-review/) for complete full-stack AI applications.
- Start from [`fastapi-tutorial/`](fastapi-tutorial/) or [`pydantic-ai-tutorial/`](pydantic-ai-tutorial/) for API and agent development.
- Start from [`data-science-template/`](data-science-template/) for a structured data science project.
- Start from [`local-chat/`](local-chat/) for a desktop application built with Tauri, React, Rust, and Ollama.
- Start from [`ai-cookbook/`](ai-cookbook/) for topic-based, copyable AI examples.

## Python WhatsApp Bot

The [`python-whatsapp-bot/`](python-whatsapp-bot/) project is a Flask application that:

- verifies Meta WhatsApp webhook challenges;
- validates HMAC-SHA256 webhook signatures;
- processes text message payloads;
- sends replies through the Meta Graph API;
- returns text in uppercase by default;
- optionally integrates OpenAI Assistants with per-user thread storage.

From the project directory:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item example.env .env
python run.py
```

Configure `.env` with Meta access token, app secret, phone number ID, recipient WA ID, Graph API version, webhook verification token, and optional OpenAI credentials. The server listens on port `8000`, and Meta should call `POST /webhook`. A static HTTPS URL or local tunnel is required for webhook delivery.

See the project's source files for implementation details:

- [`run.py`](python-whatsapp-bot/run.py)
- [`app/views.py`](python-whatsapp-bot/app/views.py)
- [`app/utils/whatsapp_utils.py`](python-whatsapp-bot/app/utils/whatsapp_utils.py)
- [`app/decorators/security.py`](python-whatsapp-bot/app/decorators/security.py)
- [`app/services/openai_service.py`](python-whatsapp-bot/app/services/openai_service.py)
- [`requirements.txt`](python-whatsapp-bot/requirements.txt)
- [`example.env`](python-whatsapp-bot/example.env)

## Environment and Tooling

Different projects use different runtimes and package managers:

- Python projects commonly use `pip`, `requirements.txt`, `uv`, `pyproject.toml`, or Conda `environment.yml`.
- JavaScript/TypeScript projects may use `pnpm` or npm.
- [`local-chat/`](local-chat/) additionally requires Rust and Tauri.
- [`langfuse-self-hosted/`](langfuse-self-hosted/) requires Docker and Docker Compose.
- [`pgvectorscale-rag-solution/`](pgvectorscale-rag-solution/) requires Docker and PostgreSQL/pgvectorscale.
- [`bama/`](bama/) and [`bawa/`](bawa/) contain platform-specific app skill and build tooling.

Before running a project, enter its directory and inspect its README or setup documentation. Environment variables are usually stored in `.env` or `.env.example` files and must not be committed.

## General Setup

For a Python project with `requirements.txt`:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

For a Python project with `pyproject.toml` and `uv.lock`:

```powershell
uv sync
uv run python main.py
```

For the Tauri desktop project:

```powershell
cd local-chat
pnpm install
pnpm tauri dev
```

For self-hosted Langfuse:

```powershell
cd langfuse-self-hosted
docker compose up
```

## Project Structure

The workspace combines:

- runnable applications;
- tutorial repositories;
- reusable project templates;
- Jupyter notebooks and Python scripts;
- datasets and trained models;
- Docker-based infrastructure examples;
- static websites and frontend projects;
- desktop app templates;
- internal documentation and system-prompt references.

There is no shared root dependency file. Install dependencies per project and use separate virtual environments or package managers as required.

## Security

- Never commit API keys, access tokens, app secrets, database credentials, or private `.env` files.
- Review generated credentials and rotate leaked tokens.
- Restrict WhatsApp and OpenAI credentials to the minimum required permissions.
- Treat collected system prompts and external tool specifications as reference material, not as secrets or guarantees.
- Use HTTPS for public webhooks and production deployments.

## License

License terms vary by project. Check each project folder for `LICENSE`, `LICENCE.txt`, or another licensing file before reuse or redistribution.

## AI Engineer Roadmap (2026)

This is [the roadmap I would personally follow](https://youtu.be/O2UmHpNlwUw) if I wanted to become an AI Engineer and get hired fast in 2026.

The focus here is applied AI, which means building and deploying systems that use pre-trained AI models, not training or fine-tuning models from scratch.

### About Me

I have been working in the field of AI 10+ years. I started in 2013, completed both my bachelor’s and master’s degrees in artificial intelligence, and spent four years working as a data scientist. For the past three years, I’ve gone all-in on GenAI, running my own [AI development company](https://www.datalumina.com/) where we’ve completed over 50 full client builds. Everything in this roadmap comes directly from that real-world experience.

### Introduction

The term [AI Engineer](https://www.latent.space/p/ai-engineer) has evolved. Nowadays, an AI Engineer typically means:

> A software engineer who builds production-ready systems using pre-trained AI models and APIs.

They integrate models form companies like OpenAI or Anthropic into real products — chatbots, document processors, assistants, and automation systems. They work on the [right side](https://www.latent.space/p/ai-engineer) of the API layer. On the left side, you’ll find Machine Learning Engineers and Data Scientists who train and optimize models.

While you can technically do AI engineering in almost any programming language, Python completely dominates the field. Every major LLM SDK, framework, and production stack in AI is built around Python. If you are serious about becoming an AI Engineer, learning Python is a *must* in my opinion.

### Step 1: Learn the Foundations of AI Engineering

Build your base as a software engineer who can write clean, maintainable Python code.

- Learn the [Python](https://youtu.be/ygXn5nV5qFc) programming language properly — syntax, functions, classes, and error handling.
- Set up your [development environment](https://youtu.be/mpk4Q5feWaw) (VS Code, PyCharm, etc.).
- Manage dependencies and virtual environments using tools like [uv](https://youtu.be/5rTwOt9Qgik) or `pip`.
- Practice version control with Git and GitHub (clone, branch, commit, merge, PR).
- Understand project structure in Python (modules, imports, `__init__.py`).
- Learn basic testing, debugging, and logging.
- Understand how to configure environment variables with `.env` files.
- Go through the entire [OpenAI API](https://youtu.be/0pGxoubWI6s) documentation and Python SDK. Learn how to authenticate, send requests, handle responses, and work with structured outputs.
- Understand the fundamental concepts and techniques around prompt engineering

**Goal**: you can build and run small Python projects locally with clean code and structure.

### Step 2: Design AI Systems That Actually Work

Understand how to think about and design AI systems before writing code.

- Learn what kinds of systems can be built with LLMs:
  document processing, personal assistants, content generation, backend automation, and multi-agent workflows.
- Understand that [effective AI systems](https://youtu.be/tx5OapbK-8A) use as little AI as possible — combine deterministic logic with LLMs.
- Study the [core building blocks](https://youtu.be/T1Lowy1mnEg) of LLM-based systems: inputs, prompts, context windows, outputs, and feedback loops.
- Learn key software design patterns:
  - Chain of Responsibility, Facade, Strategy
- Explore agent frameworks like LangChain/LangGraph and [PydanticAI](https://youtu.be/zcYtSckecD8) to understand orchestration patterns.
- Re-implement [simplified versions](https://youtu.be/bZzyPscbtI8) of these frameworks in your own projects to learn how they work.
- Learn to sketch cognitive architectures which are simple block diagrams showing how data flows through your system.

**Goal**: you can design an AI system end-to-end and explain each step clearly.

### Step 3: Build Production-Ready AI Backends

Turn your local prototypes into scalable backend services.

- Build APIs using [FastAPI](https://youtu.be/-IaCV5-mlSk) and Pydantic for input/output validation.
- Learn asynchronous programming and background workers with Celery.
- Containerize your application with Docker.
- Work with PostgreSQL for data storage.
- Manage database migrations using Alembic.
- Understand event-driven architecture: how jobs, queues, and APIs communicate.
- Learn to manage configuration and secrets safely using environment variables.
- Understand [MCP servers](https://youtu.be/5xqFjh56AwM) and how they can extend your AI applications.

**Goal**: you can run a small backend locally or in Docker that connects to a database and exposes clean API routes.

### Step 4: Connect AI to Your Data with RAG

Teach your AI systems to access and use external information.

- Understand what RAG is and why it improves LLM reliability.
- Learn how to chunk documents and create embeddings.
- Use a vector database such as Chroma, LanceDB, Weaviate, or [pgvector](https://youtu.be/hAdEuDBN57g).
- Build an [ingestion pipeline](https://youtu.be/9lBTS5dM27c) to embed and store documents.
- Implement similarity search and [hybrid search](https://youtu.be/TbtBhbLh0cc).
- Learn techniques to improve retrieval quality: contextual retrieval, query expansion, self-query, re-ranking.
- Understand how to evaluate retrieval performance and identify failure cases.

**Goal**: you can connect your AI system to custom data sources and retrieve relevant context at runtime.

### Step 5: Monitor and Optimize Your AI Systems

Measure quality, cost, and reliability of your AI systems.

- Learn observability concepts and tools — start with [Langfuse](https://youtu.be/epnPfe5am3I) for tracing and prompt management.
- Capture traces for all LLM calls including inputs, outputs, latencies, and token costs.
- Create [evaluations](https://youtu.be/a3SMraZWNNs) to test your system regularly:
  - Unit tests for LLM outputs
  - Human-annotated datasets
  - LLM-as-a-judge comparisons
- Learn how to store and version datasets for regression testing.
- Implement guardrails for safety and security (prompt injection, PII filtering, output validation).
- Track application errors and exceptions using tools like Sentry.

**Goal**: you can quantify performance, catch regressions early, and continuously improve your AI applications.

### Step 6: Ship AI Applications to Production

Get your systems online, stable, and maintainable.

- Pick one cloud provider (AWS, Azure, GCP, Hetzner, or DigitalOcean) and learn the basics.
- Set up a virtual machine or container service.
- Deploy your application via Docker.
- Configure HTTPS (Caddy), logs, and monitoring.
- Manage environment variables and secrets securely.
- Set up health checks and alerts.
- Track performance, cost, and reliability post-deployment.
- Understand CI/CD basics using GitHub Actions.

**Goal**: you can deploy, monitor, and maintain your AI applications in a production-like environment.

### Conclusion

If you follow this roadmap step by step:

- Learn Python properly
- Master LLM APIs, prompt engineering, agent patterns
- Understand system design and backend architecture
- Implement RAG + monitoring
- Deploy a few real projects end-to-end

You’ll have everything you need to land your first AI Engineer role in 2026.

Focus on building, not theorizing. Ship small, iterate fast, document everything, and showcase at least three complete projects that prove you can build and deploy real AI systems.

Everything I’ve covered here you can absolutely learn on your own but if you want the shortcuts, templates, and full roadmap done for you, you’ll find it all inside the [GenAI Accelerator](https://go.datalumina.com/nVjixnJ).

## From Data Science / ML to AI Engineering (2026)

This is the roadmap I'd follow if I were a data scientist or ML engineer today and wanted to move into AI engineering. It's the transition I made myself.

It's the companion to my [AI Engineer Roadmap](ai-engineer-2026.md), tuned for people coming from data science and ML. You can follow this one on its own.

### About Me

I have been working in the field of AI 10+ years. I started in 2013, completed both my bachelor’s and master’s degrees in artificial intelligence, and spent four years working as a data scientist. For the past three years, I’ve gone all-in on GenAI, running my own [AI development company](https://www.datalumina.com/) where we’ve completed over 50 full client builds. Everything in this roadmap comes directly from that real-world experience.

### Why Now

- AI Engineer is the fastest-growing job in the market, with postings and salaries climbing year over year ([365 Data Science](https://365datascience.com/career-advice/career-guides/ai-engineer-job-outlook-2025/), [HeroHunt](https://www.herohunt.ai/blog/fastest-growing-ai-roles-in-2026-data-and-rankings/)).
- Enterprise LLM spend roughly doubled to ~$8.4B in 2025 ([source](https://www.typedef.ai/resources/llm-adoption-statistics)) and moved from innovation budgets into core operating budgets ([source](https://orcas-group.com/blog/ai-spend-2026-what-actually-shifted)). Core budgets pay for systems that have to work.
- Most AI roles today sit on the applied side, building products with pre-trained models instead of training them.

### Why You're Well Positioned

Software engineers come from deterministic systems and struggle when LLMs don't behave like functions. You already think in distributions, test sets, and error analysis. Evaluation and reliability are the #1 problem in production AI right now, and evals are applied data science. The SWE has to learn a new way of thinking. You just have to learn new tools.

### Step 1: Close the Software Engineering Gap

The notebook-to-production gap is what actually stands between you and this role.

- Move out of notebooks and write real Python projects with modules, imports, classes, and a clean [project structure](https://youtu.be/mpk4Q5feWaw).
- Manage dependencies and virtual environments with [uv](https://youtu.be/5rTwOt9Qgik).
- Use Git and GitHub as a daily workflow (branch, commit, merge, PR).
- Learn basic testing, debugging, logging, and configuration with `.env` files.

**Goal**: you can turn a notebook prototype into a small, structured project that someone else could run.

### Step 2: Learn the LLM-Specific Layer

- Go through the entire [OpenAI API](https://youtu.be/0pGxoubWI6s) documentation and Python SDK (authentication, requests, structured outputs, tool calling).
- Learn prompt engineering fundamentals and the [core building blocks](https://youtu.be/T1Lowy1mnEg) of LLM systems.
- Understand that [effective AI systems](https://youtu.be/tx5OapbK-8A) use as little AI as possible. Deterministic logic first, LLMs where they earn their place.
- Build [agents from scratch](https://youtu.be/bZzyPscbtI8) before reaching for frameworks, and learn the [5 levels of AI agents](https://youtu.be/BaXTos7B1vY).
- Learn [context engineering](https://youtu.be/nkJXADeI62c) to understand why agents fail and how to feed them the right information.

**Goal**: you can design and build an LLM-powered system and explain why each part exists.

### Step 3: Build Production-Ready AI Backends

- Build APIs with [FastAPI](https://youtu.be/-IaCV5-mlSk) and validate everything with [Pydantic](https://youtu.be/PkQIREapb9o).
- Containerize with Docker and work with PostgreSQL for storage.
- Manage configuration and secrets safely with environment variables.
- Understand [MCP servers](https://youtu.be/5xqFjh56AwM) and how they extend your AI applications.

**Goal**: you can run a small backend locally or in Docker that connects to a database and exposes clean API routes.

### Step 4: Connect AI to Your Data with RAG

- Learn how to chunk documents and create embeddings.
- Use a vector database such as [pgvector](https://youtu.be/hAdEuDBN57g).
- Build an [ingestion pipeline](https://youtu.be/9lBTS5dM27c) to embed and store documents.
- Implement similarity search and [hybrid search](https://youtu.be/TbtBhbLh0cc).
- Learn to evaluate retrieval quality and identify failure cases.

**Goal**: you can connect your AI system to custom data sources and retrieve relevant context at runtime.

### Step 5: Lean Into Evals and Observability

This is where your data science background becomes an unfair advantage.

- Set up [tracing with Langfuse](https://youtu.be/epnPfe5am3I) to capture inputs, outputs, latencies, and token costs.
- Start [building evaluations](https://youtu.be/a3SMraZWNNs) with test datasets, LLM-as-a-judge, and regression testing.
- Implement guardrails for safety and security (prompt injection, PII filtering, output validation).

**Goal**: you can quantify performance, catch regressions early, and continuously improve your AI applications.

### Step 6: Ship Projects, Not Tutorials

At some point you have to close the tutorial and build something end-to-end.

- Build along with [a complete end-to-end GenAI project in 3 hours](https://youtu.be/E8zpgNPx8jE) (FastAPI, Postgres, Docker, a real AI pipeline).
- Then a [full-stack GenAI project in 4 hours](https://youtu.be/qF5il_9IwME) (FastAPI, React, Supabase).
- Pick one cloud provider (AWS, Azure, GCP, Hetzner, or DigitalOcean) and deploy your application via Docker.
- Pick up a small LLM project inside your current company. A document that gets summarized manually, a support inbox that needs triage. Real requirements, real users, real production pressure, no job change needed. This is [how real client AI solutions get built](https://youtu.be/Q679gH7oszg), just at a smaller scale.

**Goal**: two to three completed projects you can demo and explain, at least one with real users.

### Conclusion

- **Keep**: Python, data skills, statistical thinking, the evaluation mindset.
- **Drop**: model training, fine-tuning, theory-chasing (unless you're headed for research).
- **Close the gap**: software engineering, from notebooks to running systems.
- **Add the layer**: LLM APIs, agents, RAG, context engineering, evals.
- **Prove it**: end-to-end projects, ideally one inside your own company.

Everything here you can learn on your own. If you want the structure, templates, and production patterns done for you, that's what I built the [GenAI Accelerator](https://go.datalumina.com/nVjixnJ) for.
