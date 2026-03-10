# Database

OntoKit uses PostgreSQL as its primary database with SQLAlchemy 2.0 (async) as the ORM and Alembic for migrations.

## Architecture

The stack uses a **single PostgreSQL instance** shared between Zitadel and OntoKit:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PostgreSQL (port 5432)                       │
├─────────────────────────────┬───────────────────────────────────┤
│   Database: zitadel         │     Database: ontokit            │
│   User: zitadel             │     User: ontokit                │
│   Purpose: Identity data    │     Purpose: Application data     │
└─────────────────────────────┴───────────────────────────────────┘
                                         │
                                         ▼
┌─────────────────┐     ┌─────────────────┐
│   FastAPI       │────>│   SQLAlchemy    │
│   (async)       │     │   (asyncpg)     │
└─────────────────┘     └─────────────────┘
```

The databases are created automatically by `scripts/init-db.sh` when the PostgreSQL container first starts.

## Connection Setup

The database connection is configured in `ontokit/core/database.py`:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine(
    str(settings.database_url),
    echo=settings.debug,  # Log SQL queries in debug mode
    pool_pre_ping=True,   # Verify connections before use
)
```

### Connection URLs by Mode

| Mode | Connection URL |
|------|---------------|
| Full Docker | `postgresql+asyncpg://ontokit:ontokit@postgres:5432/ontokit` |
| Hybrid | `postgresql+asyncpg://ontokit:ontokit@localhost:5432/ontokit` |

## Models

Models are defined in `ontokit/models/` using SQLAlchemy 2.0's declarative style:

```python
# ontokit/models/project.py
from sqlalchemy.orm import Mapped, mapped_column
from ontokit.core.database import Base

class Project(Base):
    __tablename__ = "projects"

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    name: Mapped[str] = mapped_column(String(255), nullable=False)
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    is_public: Mapped[bool] = mapped_column(Boolean, default=False)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
```

### Current Models

| Model | Table | Description |
|-------|-------|-------------|
| `Project` | `projects` | Project container for ontologies |
| `ProjectMember` | `project_members` | Project membership and roles |
| `GitHubIntegration` | `github_integrations` | GitHub App installation per project |
| `BranchMetadata` | `branch_metadata` | Git branch metadata and default branch tracking |
| `EntityChangeEvent` | `entity_change_events` | Entity-level change tracking for analytics |
| `EmbeddingJob` | `embedding_jobs` | Background embedding generation job status |
| `EntityEmbedding` | `entity_embeddings` | Vector embeddings for semantic search (pgvector) |
| `ProjectEmbeddingConfig` | `project_embedding_configs` | Per-project embedding provider configuration |
| `JoinRequest` | `join_requests` | Requests from users to join public projects |
| `LintRun` | `lint_runs` | Ontology linting run results |
| `LintIssue` | `lint_issues` | Individual issues found during lint runs |
| `Notification` | `notifications` | User notification system |
| `PullRequest` | `pull_requests` | Git-based pull request workflow |
| `PullRequestComment` | `pull_request_comments` | Comments on pull requests |
| `PullRequestReview` | `pull_request_reviews` | PR review decisions |
| `SuggestionSession` | `suggestion_sessions` | Suggestion editing sessions with dedicated branches |
| `UpstreamSyncConfig` | `upstream_sync_configs` | Configuration for syncing with upstream GitHub repos |
| `SyncEvent` | `sync_events` | History of upstream sync operations |
| `UserGitHubToken` | `user_github_tokens` | Encrypted GitHub PATs per user |

### PostgreSQL Extensions

OntoKit optionally uses the [pgvector](https://github.com/pgvector/pgvector) extension for vector similarity search (semantic search and duplicate detection). If pgvector is not installed, embedding-related features gracefully degrade.

## Alembic Migrations

### Generate a New Migration

After modifying models, generate a migration:

```bash
alembic revision --autogenerate -m "Description of changes"
```

This creates a new file in `alembic/versions/`.

### Review the Migration

Always review auto-generated migrations before applying:

```bash
# View the generated SQL without applying
alembic upgrade head --sql
```

### Apply Migrations

```bash
# Apply all pending migrations
alembic upgrade head

# Apply specific migration
alembic upgrade <revision_id>
```

### Running Migrations in Docker

If using Full Docker mode:

```bash
# Run migrations inside the API container
docker compose exec api alembic upgrade head

# Or generate a new migration
docker compose exec api alembic revision --autogenerate -m "Add new table"
```

### Rollback Migrations

```bash
# Rollback one migration
alembic downgrade -1

# Rollback to specific revision
alembic downgrade <revision_id>

# Rollback all migrations
alembic downgrade base
```

### View Migration History

```bash
# Show current revision
alembic current

# Show all revisions
alembic history

# Show pending migrations
alembic history --indicate-current
```

## Migration Best Practices

### 1. Always Review Auto-Generated Migrations

Auto-generate doesn't catch everything. Review for:
- Dropped columns (may need data migration)
- Index changes
- Constraint modifications

### 2. Add Indexes Manually

```python
# In your migration file
def upgrade():
    op.create_index('ix_projects_owner_id', 'projects', ['owner_id'])
```

### 3. Data Migrations

For data transformations, use `op.execute()`:

```python
def upgrade():
    # Add column
    op.add_column('projects', sa.Column('slug', sa.String(255)))

    # Populate existing rows
    op.execute("UPDATE projects SET slug = lower(replace(name, ' ', '-'))")

    # Make non-nullable
    op.alter_column('projects', 'slug', nullable=False)
```

### 4. Test Migrations

```bash
# Apply
alembic upgrade head

# Verify
alembic current

# Rollback
alembic downgrade -1

# Re-apply
alembic upgrade head
```

## Database Operations

### Using the Session

```python
from sqlalchemy import select
from ontokit.core.database import async_session_maker

async with async_session_maker() as session:
    # Query
    result = await session.execute(
        select(Project).where(Project.is_public == True)
    )
    projects = result.scalars().all()

    # Insert
    project = Project(name="New Project", is_public=True)
    session.add(project)
    await session.commit()
```

### In FastAPI Endpoints

Use dependency injection:

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession
from ontokit.core.database import get_db

@router.get("/projects")
async def list_projects(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(Project))
    return result.scalars().all()
```

## Connecting to the Database

### Via psql

```bash
# Connect to the Docker container
docker exec -it ontokit-postgres psql -U ontokit -d ontokit

# Or connect directly (if psql is installed locally)
psql -h localhost -p 5432 -U ontokit -d ontokit
```

### Connecting to Zitadel's Database

```bash
# For debugging Zitadel issues
docker exec -it ontokit-postgres psql -U zitadel -d zitadel
```

### Common psql Commands

```sql
-- List tables
\dt

-- Describe table
\d projects

-- List indexes
\di

-- Query data
SELECT * FROM projects LIMIT 10;

-- List all databases
\l

-- Switch database
\c ontokit
```

## Troubleshooting

### Connection Refused

Check that PostgreSQL is running:

```bash
docker compose ps postgres
docker compose logs postgres
```

Verify the database was initialized correctly:

```bash
# Check if both databases exist
docker exec ontokit-postgres psql -U postgres -c "\l"
```

### Database Not Initialized

If the databases aren't created, the init script may not have run. Check:

```bash
# View init script logs
docker compose logs postgres | grep init

# Manually run init (if needed)
docker exec ontokit-postgres psql -U postgres -f /docker-entrypoint-initdb.d/init-db.sh
```

### Migration Conflicts

If migrations are out of sync:

```bash
# Check current state
alembic current

# Stamp the database with a specific revision
alembic stamp <revision_id>
```

### Reset Database

To completely reset the database:

```bash
# Stop and remove the container with its volume
docker compose down -v

# Restart
docker compose up -d postgres

# Wait for it to be ready
docker compose logs -f postgres

# Re-run migrations (Hybrid mode)
alembic upgrade head

# Or in Full Docker mode
docker compose exec api alembic upgrade head
```

> **Warning:** This will also reset Zitadel's database. You'll need to reconfigure Zitadel applications.

### Reset Only OntoKit Data

To reset only the OntoKit database while keeping Zitadel:

```bash
# Connect and drop/recreate the database
docker exec ontokit-postgres psql -U postgres -c "DROP DATABASE ontokit;"
docker exec ontokit-postgres psql -U postgres -c "CREATE DATABASE ontokit OWNER ontokit;"

# Re-run migrations
alembic upgrade head
```

## Next Steps

- [[Development]] - Development workflow
- [[API Reference]] - API endpoints
