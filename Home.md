# Axigraph API

Welcome to the **Axigraph API** documentation. Axigraph is a collaborative OWL ontology curation platform with real-time editing and Git integration.

## Overview

The Axigraph API is a FastAPI-based backend service that provides:

- **RESTful API** for managing ontologies, classes, properties, and individuals
- **Project management** with public/private visibility and team collaboration
- **Authentication** via Zitadel (OpenID Connect)
- **Real-time collaboration** support via WebSockets
- **Object storage** integration with MinIO for ontology files

## Quick Links

- [[Prerequisites]] - What you need before starting
- [[Installation]] - Step-by-step setup guide
- [[Configuration]] - Environment variables reference
- [[Development]] - Running the development server
- [[Database]] - Database setup and migrations
- [[Authentication]] - Zitadel OIDC setup
- [[API Reference]] - API endpoints documentation
- [[Project Structure]] - Codebase organization
- [[Troubleshooting]] - Common issues and solutions

## Tech Stack

| Component | Technology |
|-----------|------------|
| Framework | FastAPI (Python 3.11+) |
| Database | PostgreSQL 17 + SQLAlchemy 2.0 (async) |
| Migrations | Alembic |
| Cache | Redis |
| Object Storage | MinIO (S3-compatible) |
| Authentication | Zitadel (OIDC) |
| Ontology Processing | RDFLib, OWLReady2 |

## Deployment Modes

Axigraph supports two deployment configurations:

| Mode | Compose File | Best For |
|------|--------------|----------|
| **Full Docker** | `compose.yaml` | Quick start, CI/CD, testing |
| **Hybrid** | `compose.prod.yaml` | Development with IDE debugging, production |

## Quick Start (Full Docker)

Everything runs in Docker containers:

```bash
# 1. Clone the repository
git clone https://github.com/your-org/axigraph-api.git
cd axigraph-api

# 2. Start all services (including API)
docker compose up -d

# 3. Run database migrations
docker compose exec api alembic upgrade head

# 4. Configure Zitadel authentication
python -m venv .venv && source .venv/bin/activate
pip install httpx
python scripts/setup-zitadel.py
# Copy output credentials to .env, then restart
docker compose restart api
```

The API is available at http://localhost:8000 with interactive docs at http://localhost:8000/docs.

## Quick Start (Hybrid Mode)

Infrastructure in Docker, API on host for development:

```bash
# 1. Clone the repository
git clone https://github.com/your-org/axigraph-api.git
cd axigraph-api

# 2. Start infrastructure services
docker compose -f compose.prod.yaml up -d

# 3. Create Python virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 4. Install dependencies
pip install -e ".[dev]"

# 5. Configure environment
cp .env.example .env

# 6. Configure Zitadel authentication
python scripts/setup-zitadel.py
# Copy output credentials to .env

# 7. Run database migrations
alembic upgrade head

# 8. Start the development server
uvicorn app.main:app --reload
```

## Service URLs

| Service | URL |
|---------|-----|
| Axigraph API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| API Docs (ReDoc) | http://localhost:8000/redoc |
| Zitadel Console | http://localhost:8080 |
| Zitadel Login | http://localhost:8081 |
| MinIO Console | http://localhost:9001 |

**Default Zitadel Admin**: `admin` / `Admin123!`

## Related Projects

- **axigraph-web** - Next.js frontend application
- **axigraph-deploy** - Production deployment configuration
