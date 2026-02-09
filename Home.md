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
| Database | PostgreSQL 16 + SQLAlchemy 2.0 (async) |
| Migrations | Alembic |
| Cache | Redis |
| Object Storage | MinIO (S3-compatible) |
| Authentication | Zitadel (OIDC) |
| Ontology Processing | RDFLib, OWLReady2 |

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/your-org/axigraph-api.git
cd axigraph-api

# 2. Start infrastructure services
docker compose up -d

# 3. Create Python virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 4. Install dependencies
pip install -e ".[dev]"

# 5. Configure environment
cp .env.example .env
# Edit .env with your settings

# 6. Run database migrations
alembic upgrade head

# 7. Start the development server
uvicorn app.main:app --reload
```

The API will be available at http://localhost:8000 with interactive documentation at http://localhost:8000/docs.

## Related Projects

- **axigraph-web** - Next.js frontend application
- **axigraph-deploy** - Docker Compose deployment configuration
