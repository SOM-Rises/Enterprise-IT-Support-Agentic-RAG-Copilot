# Enterprise IT Support – Agentic RAG Copilot

An end-to-end **Forward Deployed Engineer (FDE) project** that transforms a notebook-style Agentic RAG workflow into a deployable internal IT Support Copilot.

The application helps employees find reliable answers from private company documentation. When internal knowledge is insufficient, the agent can search the public web, evaluate the retrieved evidence, rewrite the query, and retry before generating an answer.

## Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Agentic RAG Workflow](#agentic-rag-workflow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Ingest Sample Knowledge](#ingest-sample-knowledge)
- [Run the Application](#run-the-application)
- [API Reference](#api-reference)
- [Demo Scenarios](#demo-scenarios)
- [Document Upload Workflow](#document-upload-workflow)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)

---

## Overview

This project demonstrates how to build an enterprise-style IT Support Copilot using **LangGraph, FastAPI, Pinecone, Groq, Tavily, and a web-based interface**.

The example customer is **NovaRetail**, a fictional retail company with approximately 3,000 employees. Its internal IT team maintains documentation covering:

- VPN setup and connectivity
- Password and MFA policies
- Software installation procedures
- Laptop troubleshooting
- Service-desk runbooks

Instead of searching through documents or raising repetitive support tickets, employees can ask questions in natural language and receive answers grounded in available evidence.

> **Important:** NovaRetail is a fictional company used for this project demonstration.

## Business Problem

Employees often create repetitive IT support tickets because:

- They do not know where the correct document is stored.
- Keyword-based search can return too many irrelevant results.
- A basic chatbot may generate unsupported or hallucinated answers.
- Internal documents may be incomplete or outdated.
- Some questions require up-to-date information from external vendors.

### Project Goals

The copilot is designed to:

1. Search trusted private company knowledge first.
2. Evaluate whether retrieved evidence is relevant and sufficient.
3. Use web search only when private knowledge is insufficient.
4. Rewrite weak queries and retry retrieval.
5. Generate answers grounded in retrieved evidence.
6. Show the decision path for transparency and debugging.
7. Allow authorized staff to add company documents without changing application code.

## Key Features

- **Question routing:** Distinguishes greetings and simple conversation from IT support questions.
- **Private knowledge retrieval:** Retrieves company documents from Pinecone.
- **Evidence grading:** Evaluates retrieved content before answer generation.
- **Web fallback:** Uses Tavily when private knowledge does not provide sufficient evidence.
- **Query rewriting:** Improves weak search queries and retries retrieval.
- **Grounded responses:** Generates answers using the selected evidence source.
- **Decision trace:** Exposes the workflow path to help users understand and debug agent decisions.
- **Document ingestion:** Supports uploading PDF, TXT, Markdown, and DOCX documents through a protected endpoint.
- **REST API:** Exposes chat, health-check, and document-ingestion endpoints.
- **Audit logging:** Uses SQLite for basic decision-path logging.

## Architecture

```text
                 Employee / User
                        |
                        v
              HTML / CSS / JavaScript
                     Web UI
                        |
                  POST /api/chat
                        |
                        v
                     FastAPI
                        |
                        v
                  LangGraph
              Agentic RAG Workflow
                        |
             +----------+----------+
             |                     |
             v                     v
       Private Knowledge       Tavily Web
          Pinecone              Search
             |                     |
             +----------+----------+
                        |
                        v
                    Groq LLM
             Grounded Answer Generation
                        |
                        v
                 Response + Trace
```

### Main Components

| Component | Responsibility |
|---|---|
| Frontend | Employee-facing chat interface |
| FastAPI | Backend application and REST API |
| LangGraph | Stateful agent workflow and conditional routing |
| Pinecone | Vector database for private company knowledge |
| HuggingFace | Local text embeddings using `all-MiniLM-L6-v2` |
| Tavily | External web search when private evidence is insufficient |
| Groq | LLM-powered routing, grading, rewriting, and answer generation |
| SQLite | Basic query and decision-path audit logging |

## Agentic RAG Workflow

The workflow goes beyond a traditional retrieve-and-generate RAG pipeline. It evaluates evidence and decides what to do next based on the current state.

```text
                       User Question
                             |
                             v
                      [1] Route Question
                             |
                 +-----------+-----------+
                 |                       |
             Greeting /              IT Support
             Simple Chat               Question
                 |                       |
                 v                       v
           Direct Answer          [2] Private KB Retrieval
                                         |
                                         v
                                  [3] Grade KB Evidence
                                         |
                              +----------+----------+
                              |                     |
                             GOOD                  WEAK
                              |                     |
                              v                     v
                       Generate from KB       [4] Tavily Search
                                                    |
                                                    v
                                           [5] Grade Web Evidence
                                                    |
                                         +----------+----------+
                                         |                     |
                                        GOOD                  WEAK
                                         |                     |
                                         v                     v
                                  Generate from Web     [6] Rewrite Query
                                                               |
                                                               v
                                                        Retry Private KB
                                                               |
                                                               v
                                                        Check Retry Limit
```

### Workflow Explanation

1. **Route question:** Decide whether the message is a greeting/simple conversation or an IT support question.
2. **Retrieve private knowledge:** Search the company's Pinecone knowledge base.
3. **Grade private evidence:** Evaluate whether the retrieved documents are sufficient to answer the question.
4. **Search the web:** If private evidence is weak, use Tavily to search for relevant external information.
5. **Grade web evidence:** Evaluate the external search results before using them.
6. **Rewrite and retry:** If evidence remains weak, rewrite the query and retry retrieval, subject to a retry limit.
7. **Generate answer:** Produce a response using the selected evidence source.

### Why Agentic RAG?

A traditional RAG pipeline generally follows:

```text
Question → Retrieve → Generate
```

This project introduces decision-making:

```text
Question
   → Route
   → Retrieve
   → Evaluate Evidence
   → Choose Knowledge Source
   → Rewrite if Needed
   → Retry
   → Generate Grounded Answer
```

The agent can change its next action based on retrieval quality instead of blindly generating an answer from the first retrieved results.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Agent workflow | LangGraph | Stateful routing and conditional decisions |
| LLM | Groq | Routing, evidence grading, query rewriting, and generation |
| Embeddings | HuggingFace `all-MiniLM-L6-v2` | Local 384-dimensional text embeddings |
| Vector database | Pinecone | Private enterprise knowledge base |
| External search | Tavily | Web fallback when internal knowledge is insufficient |
| Backend | FastAPI | REST API and application backend |
| Frontend | HTML, CSS, JavaScript | Employee-facing user interface |
| Audit | SQLite | Basic decision-path logging |
| Packaging | Docker | Reproducible deployment |

## Project Structure

```text
FDE_Agentic_RAG_IT_Copilot/
│
├── app/
│   ├── api/
│   │   └── routes.py              # Chat, health, and ingestion APIs
│   │
│   ├── core/
│   │   ├── config.py              # Environment configuration
│   │   └── logging.py             # Logging configuration
│   │
│   ├── rag/
│   │   ├── state.py               # LangGraph state and decisions
│   │   ├── vectorstore.py         # Pinecone and embeddings
│   │   └── workflow.py            # Agentic RAG graph
│   │
│   ├── services/
│   │   ├── audit.py               # SQLite query audit
│   │   └── ingestion.py           # Document loading and chunking
│   │
│   └── main.py                    # FastAPI application
│
├── data/
│   └── sample_kb/
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_ingestion.py
│
├── uploads/
├── .env.example
├── Dockerfile
├── ingest_sample_kb.py
├── requirements.txt
├── run.py
└── README.md
```

## Getting Started

### Prerequisites

Before running the project, make sure you have:

- Python installed (the project should be run with a Python version supported by its dependencies).
- [`uv`](https://docs.astral.sh/uv/) installed for Python package and virtual-environment management.
- A Groq API key.
- An OpenAI API key.
- A Tavily API key.
- A Pinecone account and API key.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd FDE_Agentic_RAG_IT_Copilot
```

Replace `<your-repository-url>` with your repository URL.

### 2. Create a Virtual Environment

```bash
uv venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

This project includes a `requirements.txt` file. Install all listed packages using `uv`:

```bash
uv add -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and add the required API keys and configuration. See [Environment Configuration](#environment-configuration).

## Environment Configuration

Create a `.env` file:

```env
# LLM API Keys
GROQ_API_KEY=your_groq_api_key_here
OPENAI_API_KEY=your_openai_api_key_here

# External Search
TAVILY_API_KEY=your_tavily_api_key_here

# Vector Database (Pinecone)
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

# LLM Models
GROQ_MODEL=openai/gpt-oss-20b
OPENAI_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small

# Security
ADMIN_API_KEY=replace-with-a-secure-secret

# Application Settings
APP_ENV=development
```

### Environment Variable Reference

| Variable | Description | Required |
|---|---|---|
| `OPENAI_API_KEY` | API key for OpenAI services configured by the project | Yes |
| `TAVILY_API_KEY` | API key for Tavily web search | Yes |
| `PINECONE_API_KEY` | API key for Pinecone | Yes |
| `PINECONE_INDEX_NAME` | Pinecone index name | Optional; default: `fde-it-support-rag` |
| `PINECONE_NAMESPACE` | Pinecone namespace | Optional; default: `company-it-kb` |
| `OPENAI_MODEL` | OpenAI model identifier | Optional; default: `gpt-4.1-mini` |
| `EMBEDDING_MODEL` | Embedding model identifier | Optional; default: `gemini-embedding-2` |
| `ADMIN_API_KEY` | Secret for protected document-ingestion endpoint | Optional; default: `change-me` |
| `APP_ENV` | Application environment | Optional; default: `development` |

## Ingest Sample Knowledge

After configuring your environment, load the sample company documents into Pinecone:

```bash
python ingest_sample_kb.py
```

The ingestion pipeline follows these steps:

```text
Company Documents
       |
       v
  Load Documents
       |
       v
   Split into Chunks
       |
       v
 Generate Embeddings
       |
       v
 Store Vectors in Pinecone
       |
       v
 Available for Retrieval
```

## Run the Application

Start the application:

```bash
python run.py
```

Once the server starts, open the following URLs:

| Resource | URL |
|---|---|
| Web application | http://127.0.0.1:8000 |
| FastAPI Swagger documentation | http://127.0.0.1:8000/docs |
| Health check | http://127.0.0.1:8000/api/health |

## API Reference

### 1. Health Check

**Endpoint:** `GET /api/health`

Checks the application's health.

### 2. Chat

**Endpoint:** `POST /api/chat`

Example request:

```json
{
  "question": "How do I reset my company password?"
}
```

Example response shape:

```json
{
  "answer": "Follow the password-reset instructions in the company IT handbook.",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval → 4 chunks",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": []
}
```

The response includes:

- `answer`: Generated response.
- `source_used`: Selected information source, such as `private_kb`.
- `trace`: Workflow decisions and execution path.
- `citations`: Citation information returned by the application.

The example above illustrates the documented response structure; actual answer text and trace entries depend on the question and retrieved evidence.

### 3. Document Ingestion

**Endpoint:** `POST /api/ingest`

Uploads a document and adds its chunks to Pinecone.

This endpoint is protected by the `X-Admin-Key` request header. Supply the configured `ADMIN_API_KEY` value.

Supported document formats:

- PDF (`.pdf`)
- Text (`.txt`)
- Markdown (`.md`)
- Word document (`.docx`)

## Demo Scenarios

Use the following scenarios to demonstrate the agent's decision-making.

### Demo A — Private Knowledge Base Success

**Question:**

> How do I connect to the company VPN from home?

**Expected workflow:**

```text
Router
  → Private KB Retrieval
  → KB Evidence Grade: GOOD
  → Generate Answer from Private KB
```

**Teaching point:** Trusted internal company knowledge is preferred. A public web search is unnecessary when the private knowledge base contains sufficient evidence.

### Demo B — Company Policy Question

**Question:**

> Can IT support ask me to share my MFA code?

The internal handbook states that employees must never share passwords or MFA codes with support personnel.

**Expected workflow:**

```text
Router
  → Private KB Retrieval
  → KB Evidence Grade: GOOD
  → Generate Private KB Answer
```

**Teaching point:** RAG allows the application to answer using company-specific information that may not be part of the LLM's training data.

### Demo C — External and Current Information

**Question:**

> What is the latest Microsoft Teams outage guidance?

When the internal documents do not contain sufficient information, the expected workflow is:

```text
Router
  → Private KB Retrieval
  → KB Evidence Grade: WEAK
  → Tavily Web Search
  → Web Evidence Grade: GOOD
  → Generate Web-Based Answer
```

**Teaching point:** The agent can select another information source instead of answering from irrelevant retrieved documents. External-source answers should be clearly identified.

### Demo D — Query Rewriting

**Question:**

> My work communication app is acting strange after the new update. What should I do?

If the initial private and external retrieval attempts are weak, the workflow can rewrite the query and retry, subject to its retry limit.

**Teaching point:** Retrieval failure does not have to end the process immediately. Query rewriting can improve search quality while a retry guard prevents endless loops.

### Demo E — Direct Conversation

**Question:**

> Hello!

**Expected workflow:**

```text
Router
  → DIRECT
  → Direct Answer
```

**Teaching point:** Simple messages should not trigger unnecessary vector retrieval or web search.

## Document Upload Workflow

The application interface includes an **Add Company Document** option for authorized staff.

Use the `ADMIN_API_KEY` configured in `.env` when calling the protected ingestion endpoint.

The supported upload formats are PDF, TXT, Markdown, and DOCX.

The ingestion process:

```text
Document Upload
      |
      v
 Validate File Type
      |
      v
   Load Text
      |
      v
 Recursive Chunking
      |
      v
 Generate Embeddings
      |
      v
 Pinecone Indexing
      |
      v
 Available for Retrieval
```

This allows the customer to add or update company knowledge without editing Python source code for every new document.

## Security Considerations

- Never commit `.env` or API keys to version control.
- Add `.env` to `.gitignore`.
- Replace the default `ADMIN_API_KEY` with a strong, unique secret.
- Keep API keys in environment variables rather than hardcoding them.
- Restrict API key access to only the services that need them.
- Protect the document-ingestion endpoint with the admin key.
- Apply appropriate access controls before using real company or employee documents.

## Future Improvements

Potential areas to extend this project include:

- Authentication and role-based access control for employees and administrators.
- More detailed audit trails and monitoring.
- Automated tests for routing, retrieval grading, retries, and API behavior.
- Document versioning and deletion from the knowledge base.
- Better source citations and document-level access controls.
- Production deployment with container orchestration.
- Evaluation of retrieval quality and answer faithfulness.

---

## Project Scope

This repository demonstrates an end-to-end FDE-style solution:

```text
Customer Problem
      ↓
Discovery & Requirements
      ↓
Solution Architecture
      ↓
Knowledge Integration
      ↓
Agentic RAG Development
      ↓
API Development
      ↓
User Interface
      ↓
Security, Audit & Testing
      ↓
Deployment
      ↓
Observe & Improve
```

The objective is to demonstrate how an AI workflow can be developed into a usable internal product that addresses a real business problem.

---

**Built as an enterprise-style Agentic RAG and Forward Deployed Engineering project.**
