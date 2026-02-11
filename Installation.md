# Installation

This guide walks you through setting up the Axigraph API for local development. Choose between two deployment modes:

- **Full Docker Mode** - Everything runs in Docker containers (simpler setup)
- **Hybrid Mode** - Infrastructure in Docker, API on host (better for debugging)

## 1. Clone the Repository

```bash
git clone https://github.com/your-org/axigraph-api.git
cd axigraph-api
```

---

## Option A: Full Docker Mode (Recommended for Quick Start)

This mode runs everything in Docker, including the API. Best for trying things out quickly.

### Start All Services

```bash
docker compose up -d
```

This starts:
- **PostgreSQL** (port 5432) - Shared database for Zitadel and Axigraph
- **Redis** (port 6379) - Caching and pub/sub
- **MinIO** (port 9000/9001) - Object storage
- **Zitadel** (port 8080/8081) - Identity provider
- **Axigraph API** (port 8000) - FastAPI backend

Verify all services are running:

```bash
docker compose ps
```

All services should show as "healthy" or "running".

### Run Database Migrations

```bash
docker compose exec api alembic upgrade head
```

### Set Up Zitadel Authentication

Run the setup script to create OAuth applications in Zitadel:

```bash
# Activate virtual environment first
python -m venv .venv
source .venv/bin/activate
pip install httpx

# Run setup script
python scripts/setup-zitadel.py
```

Copy the output credentials to your `.env` file and restart the API:

```bash
docker compose restart api
```

See [[Authentication]] for detailed instructions and troubleshooting.

### Verify Installation

```bash
curl http://localhost:8000/health
# Expected: {"status": "healthy"}
```

**That's it!** The API is ready to use.

---

## Option B: Hybrid Mode (Recommended for Development)

This mode runs infrastructure in Docker while the API runs on your host machine. Best for active development with hot reload and IDE debugging.

### 2. Start Infrastructure Services

Use the production compose file which excludes the API service:

```bash
docker compose -f compose.prod.yaml up -d
```

This starts:
- **PostgreSQL** (port 5432) - Shared database for Zitadel and Axigraph
- **Redis** (port 6379) - Caching and pub/sub
- **MinIO** (port 9000/9001) - Object storage
- **Zitadel** (port 8080/8081) - Identity provider

Verify all services are running:

```bash
docker compose -f compose.prod.yaml ps
```

All services should show as "healthy" or "running".

### Wait for Zitadel

Zitadel takes a moment to initialize. Wait until it's ready:

```bash
# Check Zitadel health
curl http://localhost:8080/debug/ready
```

You should see a `200 OK` response.

### 3. Create Python Virtual Environment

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

### 4. Install Dependencies

```bash
# Install the package with development dependencies
pip install -e ".[dev]"
```

This installs:
- FastAPI, Uvicorn, Pydantic
- SQLAlchemy, asyncpg, Alembic
- RDFLib, OWLReady2
- Development tools (pytest, ruff, mypy)

### 5. Configure Environment

Copy the example environment file:

```bash
cp .env.example .env
```

The default `.env` works for hybrid mode (API on host, infrastructure in Docker):

```bash
# Database - connects to shared PostgreSQL container
DATABASE_URL=postgresql+asyncpg://axigraph:axigraph@localhost:5432/axigraph

# Redis
REDIS_URL=redis://localhost:6379/0

# MinIO
MINIO_ENDPOINT=localhost:9000

# Zitadel - you'll add client credentials after setup
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=
ZITADEL_CLIENT_SECRET=
```

See [[Configuration]] for all available options.

### 6. Set Up Zitadel (Authentication)

Zitadel needs to be configured with OAuth applications for the API and web frontend.

#### Option A: Automatic Setup (Recommended)

Run the setup script:

```bash
python scripts/setup-zitadel.py
```

The script will output credentials like:

```
============================================================
Setup Complete!
============================================================

Add these to your .env files:

# axigraph-api/.env
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=359278488491982854

# axigraph-web/.env.local
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=359278488458428422
ZITADEL_CLIENT_SECRET=trY6z1Azffw4FjOt2ZTNrAd2uvSOT0deFNKQeSr6XieHGsGGhepQpKjWgLNChjKl
```

Copy these credentials to your respective `.env` files.

> **Note:** If you reset the database with `docker compose down -v`, you'll need to run this script again to recreate the applications. See [[Authentication#Troubleshooting]] for common issues.

#### Option B: Manual Setup

See [[Authentication#Manual-Setup]] for detailed manual setup instructions.

### 7. Run Database Migrations

Create the database tables:

```bash
alembic upgrade head
```

You should see output like:

```
INFO  [alembic.runtime.migration] Running upgrade  -> abc123, Add projects and project_members tables
```

### 8. Start the Development Server

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Or simply:

```bash
uvicorn app.main:app --reload
```

The API is now running at http://localhost:8000

---

## Verify Installation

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

---

## Database Architecture

The stack uses a **single PostgreSQL instance** with multiple databases:

| Database | User | Purpose |
|----------|------|---------|
| `zitadel` | `zitadel` | Zitadel identity data |
| `axigraph` | `axigraph` | Application data (projects, ontologies, etc.) |

The `scripts/init-db.sh` script automatically creates both databases when the PostgreSQL container first starts.

---

## Summary

Your development environment is now ready:

| Service | URL |
|---------|-----|
| Axigraph API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| API Docs (ReDoc) | http://localhost:8000/redoc |
| Zitadel Console | http://localhost:8080 |
| Zitadel Login | http://localhost:8081 |
| MinIO Console | http://localhost:9001 |

**Default Zitadel Admin**: `admin` / `Admin123!`

## Troubleshooting

### "Connection refused" errors

Ensure Docker services are running:

```bash
docker compose ps  # or docker compose -f compose.prod.yaml ps
```

### Database migration fails

Check PostgreSQL is ready:

```bash
docker compose logs postgres
```

Ensure the `axigraph` database exists:

```bash
docker compose exec postgres psql -U postgres -c "\l"
```

### Zitadel login issues

See [[Authentication#Troubleshooting]] for common authentication problems including:
- "App not found" errors
- "Unknown error occurred" on login
- Token validation failures

### After resetting the database

If you ran `docker compose down -v`, you need to:

1. Start services: `docker compose up -d`
2. Wait for Zitadel to initialize (check `curl http://localhost:8080/debug/ready`)
3. Re-run the setup script: `python scripts/setup-zitadel.py`
4. Update `.env` files with new credentials
5. Restart services: `docker compose restart`

## Next Steps

- [[Configuration]] - Customize your environment
- [[Development]] - Learn the development workflow
- [[Authentication]] - Complete Zitadel setup for user authentication
