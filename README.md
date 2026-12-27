# Software Engineering Portfolio

Python · Backend Development · Applied AI · Containerization · Continuous Integration

A collection of educational engineering projects demonstrating authenticated APIs, interactive dashboards, semantic retrieval, local retrieval-augmented generation (RAG), and reproducible multi-container application deployments.

## Featured projects

| Project | Technical focus |
| --- | --- |
| [CourseAtlas — Containerized RAG Assistant](https://github.com/onunezjr45/module-08-courseatlas-rag) | End-to-end retrieval and local LLM generation with FastAPI, Streamlit, ChromaDB, Ollama, Docker Compose, source citations, retrieval guardrails, and passing [GitHub Actions CI](https://github.com/onunezjr45/module-08-courseatlas-rag/actions/runs/52056948046). |
| [CourseAtlas — Semantic Search Engine](https://github.com/onunezjr45/module-07-courseatlas-semantic-search) | Document ingestion, sentence-transformer embeddings, persistent ChromaDB, Streamlit search, configurable retrieval, and a measured chunking experiment over 10 course documents. |
| [SkyWatch — Weather Dashboard](https://github.com/onunezjr45/module-06-ai-weather-dashboard) | FastAPI and Streamlit integration, JWT authentication, SQLite favorites, live Open-Meteo forecasts, and a streaming assistant with demo and optional API modes. |
| [AI-Ready Task Manager](https://github.com/onunezjr45/module-05-ai-ready-task-manager) | Authenticated REST API with user-scoped CRUD, SQLAlchemy, Pydantic, bcrypt, JWT, and 14 documented passing automated tests. |
| [REST API Explorer](https://github.com/onunezjr45/module-04-rest-api-fundamentals) | HTTP clients, public API integration, status codes, error handling, API design, and offline tests. |
| [Study Task Dashboard](https://github.com/onunezjr45/module-06-web-essentials-streamlit-Copy) | Interactive task management, dashboard metrics, session-state authentication, and streaming chat. |

These are educational portfolio projects, not production services. See each repository for setup instructions, functionality, and known limitations.

## Technical toolbox

- **Languages:** Python, SQL, HTML, CSS, JavaScript fundamentals
- **Backend:** FastAPI, REST APIs, Pydantic, JWT, SQLAlchemy
- **Data:** SQLite, pandas, NumPy
- **Frontend:** Streamlit, HTML/CSS/JavaScript
- **Applied AI:** Retrieval-augmented generation (RAG), Ollama, local LLM inference, sentence-transformers, ChromaDB, semantic retrieval, prompt engineering, source-grounded answers, retrieval evaluation
- **Containers & deployment:** Docker, Dockerfiles, Docker Compose, container networking, persistent named volumes, environment-based configuration
- **Testing & CI:** pytest, unittest, FastAPI TestClient, mocked dependencies, GitHub Actions, automated Docker build verification
- **Version control:** Git, GitHub, pull-request workflows

## Engineering practices demonstrated

- Separate UI, API client, service, and data layers
- Request validation and authentication
- Clear setup instructions and reproducible local workflows
- Automated checks and documented limitations
- Measured retrieval quality using precision and recall
- Document ingestion, paragraph chunking, vector indexing, and retrieval with source metadata
- Grounded answer generation with configurable distance thresholds, insufficient-context fallbacks, and citation validation
- Three-service local deployment with service-name networking, health checks, and persistent model/vector storage
- Environment-based settings and secret hygiene using `.env.example`, `.gitignore`, and `.dockerignore`
- Docker layer caching, slim base images, and non-root application containers
- Continuous integration on pushes and pull requests: automated backend/frontend tests, Compose validation, and Docker image build checks
- Verified end-to-end local RAG deployment; 31 automated checks in the CI test job, with both CI jobs passing

[Browse all repositories](https://github.com/onunezjr45?tab=repositories)
