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
