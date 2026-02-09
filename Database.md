# Database

Axigraph uses PostgreSQL as its primary database with SQLAlchemy 2.0 (async) as the ORM and Alembic for migrations.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   FastAPI       │────>│   SQLAlchemy    │────>│   PostgreSQL    │
│   (async)       │     │   (asyncpg)     │     │   (port 5433)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Connection Setup

The database connection is configured in `app/core/database.py`:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine(
    str(settings.database_url),
    echo=settings.debug,  # Log SQL queries in debug mode
    pool_pre_ping=True,   # Verify connections before use
)
```

## Models

Models are defined in `app/models/` using SQLAlchemy 2.0's declarative style:

```python
# app/models/project.py
from sqlalchemy.orm import Mapped, mapped_column
from app.core.database import Base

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
from app.core.database import async_session_maker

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
from app.core.database import get_db

@router.get("/projects")
async def list_projects(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(Project))
    return result.scalars().all()
```

## Connecting to the Database

### Via psql

```bash
# Connect to the Docker container
docker exec -it axigraph-postgres psql -U axigraph -d axigraph

# Or connect directly (if psql is installed locally)
psql -h localhost -p 5433 -U axigraph -d axigraph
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
```

## Troubleshooting

### Connection Refused

Check that PostgreSQL is running:

```bash
docker compose ps postgres
docker compose logs postgres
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

# Re-run migrations
alembic upgrade head
```

## Next Steps

- [[Development]] - Development workflow
- [[API Reference]] - API endpoints
