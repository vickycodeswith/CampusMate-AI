# CampusMate AI

> An AI-powered conversational interface for academic ERP systems. Ask questions about attendance, grades, timetables, courses, analytics, and institutional documents using natural language.

CampusMate AI is based on the **AI ERP Assistant** project. It brings together a conversational AI agent, a web interface, retrieval-augmented generation (RAG), voice features, and a provider architecture that supports local and AWS-based deployments.

> **Attribution:** This repository is based on work by the original AI ERP Assistant contributors. Please see [Acknowledgements](#acknowledgements) and retain this credit when using or adapting the project.

---

## Table of contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Run locally](#run-locally)
- [AWS mode](#aws-mode)
- [Tests](#tests)
- [API overview](#api-overview)
- [Documentation](#documentation)
- [Security notes](#security-notes)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## What it does

| Capability | Description |
|---|---|
| Conversational academic queries | Ask natural-language questions about attendance, grades, timetables, courses, and analytics. |
| Multi-turn conversations | Use conversation history to handle follow-up questions. |
| Compound reasoning | Answer questions that require calculations across academic data. |
| Document Q&A | Retrieve information from uploaded PDF and DOCX documents, with source references. |
| Voice interaction | Convert speech to text and generate spoken responses. |
| Streaming responses | Stream chat responses to the frontend using Server-Sent Events (SSE). |
| Tool transparency | Expose which backend tool was used to produce an answer. |
| Local and AWS providers | Switch provider implementations using the application mode configuration. |
| Service health | Expose health and system-status endpoints for diagnostics. |

## Architecture

The application is organized into a Next.js frontend and a FastAPI backend.

```text
                       Browser
                    (Next.js UI)
                         |
                  HTTP / SSE requests
                         |
                    FastAPI API
                         |
                 AI Agent / Router
                   /          \
          Academic tools      RAG pipeline
               |                   |
             MySQL               Qdrant
                   \          /
                Provider layer
             /                 \
       Local providers       AWS providers
       Ollama / local        Bedrock / S3 /
       services              Polly / Transcribe
```

The provider layer is designed to keep application logic separate from the selected infrastructure. The exact services available depend on the configured mode and the environment.

## Technology stack

- **Frontend:** Next.js, React, TypeScript
- **Backend:** Python, FastAPI
- **AI:** LLM-based agent and retrieval-augmented generation
- **Database:** MySQL
- **Vector database:** Qdrant
- **Local AI services:** Ollama and local speech providers
- **AWS integrations:** Amazon Bedrock, Amazon S3, Amazon Polly, and Amazon Transcribe

## Repository structure

```text
CampusMate-AI/
├── backend/
│   ├── ai/             # Agent, RAG pipeline, and academic tools
│   ├── db/             # Database connection, models, migration, and seed code
│   ├── middleware/     # Request middleware
│   ├── providers/      # Local and AWS provider implementations
│   ├── routes/         # FastAPI route handlers
│   ├── services/       # Supporting service integrations
│   ├── tests/          # Backend tests
│   ├── config.py       # Environment-based configuration
│   ├── main.py         # FastAPI application
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── app/        # Next.js pages and layouts
│   │   ├── components/ # UI components
│   │   └── lib/        # Frontend API and utility functions
│   └── package.json
├── docs/
│   ├── diagrams/       # Mermaid architecture diagrams
│   ├── phase-reports/  # Project development reports
│   └── presentation/   # Presentation material
├── docker-compose.yml
└── README.md
```

## Prerequisites

Install the tools required for the deployment mode you plan to use.

| Requirement | Purpose |
|---|---|
| Python 3.12 or later | Backend runtime (check dependency compatibility for your Python version). |
| Node.js 18 or later | Frontend runtime and build tools. |
| MySQL 8.0 | Academic ERP data storage. |
| Git | Source control. |
| Docker | Useful for running supporting services such as Qdrant. |

For **local AI mode**, you also need Ollama and a running Qdrant instance.

For **AWS mode**, you need an AWS account, access to the required Bedrock models, suitable IAM permissions, and the AWS resources configured by the application.

## Configuration

The backend reads settings from environment variables. Start by copying the sample file:

```bash
cp backend/.env.sample backend/.env
```

Open `backend/.env` and set the values required by your chosen mode. The sample configuration and `backend/config.py` are the source of truth for supported variable names.

Typical settings include:

| Variable | Purpose |
|---|---|
| `APP_MODE` | Selects `local` or `aws` provider mode. |
| `DB_HOST`, `DB_PORT` | MySQL connection details. |
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | MySQL credentials and database name. |
| `QDRANT_HOST`, `QDRANT_PORT` | Qdrant connection details. |
| `OLLAMA_BASE_URL` | Ollama endpoint for local mode. |
| `AWS_REGION` | AWS region for AWS integrations. |
| `BEDROCK_MODEL_ID` | Bedrock model identifier. |
| `S3_BUCKET_NAME` | S3 bucket used for document storage in AWS mode. |
| `JWT_SECRET` | Secret used for token signing, if authentication is enabled. |

Do not commit `.env` files, cloud credentials, database passwords, API keys, or other secrets.

## Run locally

The following is a starting point for a macOS/Linux development setup. Configure MySQL, Qdrant, and Ollama before starting the application.

### 1. Start supporting services

- Start MySQL and make sure the database expected by your configuration exists.
- Start Qdrant and confirm that it is reachable.
- Install and start Ollama if you are using local AI mode.
- Pull the model names configured in `backend/.env.sample` or `backend/config.py`.

### 2. Set up the backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start the API:

```bash
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

If the backend cannot find its modules, check the repository's expected Python import path and the instructions in `backend/README.md`.

### 3. Set up the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

The frontend may require an API base URL setting. Check `frontend/src/lib/api.ts` and the frontend configuration before changing it.

## AWS mode

The backend includes AWS provider implementations. To use them:

1. Set `APP_MODE=aws` in the backend environment.
2. Configure the AWS region and the model identifiers required by the provider code.
3. Enable access to the Bedrock models used by the application.
4. Configure the required S3 bucket and database/vector-store endpoints.
5. Use an IAM role or AWS credential provider with only the permissions the application needs.
6. Start the backend and verify the health/status endpoints before connecting the frontend.

AWS resource names, model availability, IAM actions, and deployment steps depend on your AWS account and region. Review the provider implementations under `backend/providers/` and the AWS service helpers under `backend/services/` before deploying.

**Never put AWS access keys in source code or commit them to Git.** Prefer IAM roles or a secure local credential profile.

## Tests

The repository includes backend tests under `backend/tests/`.

```bash
cd backend
source .venv/bin/activate
pytest tests/ -v
```

The original project README reported **107 passing tests** with external services mocked. Run the tests in your environment to verify the current result; test counts and results can change as the code is modified.

## API overview

The backend exposes route groups for chat, voice, documents, health, and academic data. The main route modules are in `backend/routes/`.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/chat` | Submit a chat message and receive a response. |
| `POST` | `/chat/stream` | Receive a streamed chat response (SSE). |
| `POST` | `/voice/transcribe` | Submit audio for transcription and processing. |
| `POST` | `/voice/speak` | Convert text to speech. |
| `POST` | `/documents/upload` | Upload a document for ingestion. |
| `GET` | `/documents` | List ingested documents. |
| `DELETE` | `/documents/{id}` | Delete an ingested document. |
| `GET` | `/health` | Basic health check. |
| `GET` | `/system-status` | Detailed dependency/service status. |

Academic data endpoints include attendance, grades, timetable, students, courses, and analytics. Refer to the route files in `backend/routes/` for the exact paths, authentication requirements, and request schemas.

## Documentation

- [Overall architecture](docs/diagrams/01-overall-architecture.mmd)
- [Dual-mode architecture](docs/diagrams/02-dual-mode-architecture.mmd)
- [Agent flow](docs/diagrams/03-agent-flow.mmd)
- [RAG pipeline](docs/diagrams/04-rag-pipeline.mmd)
- [Voice pipeline](docs/diagrams/05-voice-pipeline.mmd)
- [Presentation material](docs/presentation/presentation-content.md)
- [Development phase reports](docs/phase-reports/)

## Security notes

- Keep all secrets in environment variables or a secure secrets manager.
- Use least-privilege IAM permissions for AWS resources.
- Do not expose database ports or administrative endpoints publicly.
- Use HTTPS and secure authentication settings in production.
- Review document upload validation, access controls, and data retention before handling real student records.
- Use synthetic or properly authorized data during development and demonstrations.

## Acknowledgements

This repository is based on the **AI ERP Assistant** project and its collaborative work. Credit to the original contributors:

- [Hrithik (@Hrithik875)](https://github.com/Hrithik875)
- [Varsha Tolani (@Varshatolani14)](https://github.com/Varshatolani14)
- [Aadwi (@adwi-30)](https://github.com/adwi-30)
- [Ayush Narayan (@marvelayush)](https://github.com/marvelayush)

Please preserve this attribution and follow the original author's permission and any applicable licensing terms when redistributing or modifying the project.

## License

No license file was present in the supplied project files. Do not assume that the repository is MIT-licensed based only on a badge in the previous README. Confirm the licensing terms with the original author before redistributing this code.
