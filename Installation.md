# Installation

This guide walks you through setting up the Axigraph API for local development.

## 1. Clone the Repository

```bash
git clone https://github.com/your-org/axigraph-api.git
cd axigraph-api
```

## 2. Start Infrastructure Services

The project includes a `compose.yaml` file that sets up all required infrastructure:

```bash
docker compose up -d
```

This starts:
- **PostgreSQL** (port 5433) - Application database
- **Redis** (port 6379) - Caching and pub/sub
- **MinIO** (port 9000/9001) - Object storage
- **Zitadel** (port 8080) - Identity provider

Verify all services are running:

```bash
docker compose ps
```

All services should show as "healthy" or "running".

### Wait for Zitadel

Zitadel takes a moment to initialize. Wait until it's ready:

```bash
# Check Zitadel health
curl http://localhost:8080/debug/ready
```

You should see a `200 OK` response.

## 3. Create Python Virtual Environment

```bash
# Create virtual environment
python -m venv .venv

# Activate it
# On Linux/macOS:
source .venv/bin/activate

# On Windows:
.venv\Scripts\activate
```

You should see `(.venv)` in your terminal prompt.

## 4. Install Dependencies

```bash
# Install the package with development dependencies
pip install -e ".[dev]"
```

This installs:
- FastAPI, Uvicorn, Pydantic
- SQLAlchemy, asyncpg, Alembic
- RDFLib, OWLReady2
- Development tools (pytest, ruff, mypy)

## 5. Configure Environment

Copy the example environment file:

```bash
cp .env.example .env
```

The default `.env` should work for local development. Key settings:

```bash
# Database - uses port 5433 to avoid conflict with Zitadel's PostgreSQL
DATABASE_URL=postgresql+asyncpg://axigraph:axigraph@localhost:5433/axigraph

# Zitadel - you'll add client credentials after setup
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=
ZITADEL_CLIENT_SECRET=
```

See [[Configuration]] for all available options.

## 6. Set Up Zitadel (Authentication)

Zitadel needs to be configured with an application for the API. You can do this automatically or manually.

### Option A: Automatic Setup (Recommended)

Run the setup script:

```bash
python scripts/setup-zitadel.py
```

This creates the necessary project and applications in Zitadel. Copy the output credentials to your `.env` file.

### Option B: Manual Setup

See [[Authentication]] for detailed manual setup instructions.

## 7. Run Database Migrations

Create the database tables:

```bash
alembic upgrade head
```

You should see output like:

```
INFO  [alembic.runtime.migration] Running upgrade  -> abc123, Add projects and project_members tables
```

## 8. Start the Development Server

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Or simply:

```bash
uvicorn app.main:app --reload
```

The API is now running at http://localhost:8000

## 9. Verify Installation

### Check API Health

```bash
curl http://localhost:8000/health
```

Expected response:
```json
{"status": "healthy"}
```

### View API Documentation

Open http://localhost:8000/docs in your browser to see the interactive Swagger UI.

### Test Projects Endpoint

```bash
curl http://localhost:8000/api/v1/projects
```

Expected response:
```json
{"items": [], "total": 0, "skip": 0, "limit": 20}
```

## Summary

Your development environment is now ready:

| Service | URL |
|---------|-----|
| Axigraph API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| API Docs (ReDoc) | http://localhost:8000/redoc |
| Zitadel Console | http://localhost:8080 |
| MinIO Console | http://localhost:9001 |

## Next Steps

- [[Configuration]] - Customize your environment
- [[Development]] - Learn the development workflow
- [[Authentication]] - Complete Zitadel setup for user authentication
