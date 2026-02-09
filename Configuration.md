# Configuration

The Axigraph API is configured via environment variables. These can be set in a `.env` file in the project root.

## Environment Variables Reference

### Application Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_ENV` | `development` | Environment: `development`, `staging`, `production` |
| `DEBUG` | `false` | Enable debug mode (verbose logging) |
| `SECRET_KEY` | (required) | Secret key for cryptographic operations. Use a random 32+ character string in production. |

### Server Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `HOST` | `0.0.0.0` | Host to bind the server to |
| `PORT` | `8000` | Port to bind the server to |

### Database (PostgreSQL)

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql+asyncpg://axigraph:axigraph@localhost:5432/axigraph` | PostgreSQL connection URL |

**Connection URL Format:**
```
postgresql+asyncpg://username:password@host:port/database
```

> **Note:** The default Docker Compose setup exposes PostgreSQL on port **5433** to avoid conflicts with Zitadel's internal PostgreSQL.

### Redis

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL |

### MinIO / S3 Object Storage

| Variable | Default | Description |
|----------|---------|-------------|
| `MINIO_ENDPOINT` | `localhost:9000` | MinIO server endpoint |
| `MINIO_ACCESS_KEY` | `minio` | Access key (username) |
| `MINIO_SECRET_KEY` | `minio123` | Secret key (password) |
| `MINIO_BUCKET` | `axigraph` | Default bucket name |
| `MINIO_SECURE` | `false` | Use HTTPS (`true`/`false`) |

### Zitadel Authentication

| Variable | Default | Description |
|----------|---------|-------------|
| `ZITADEL_ISSUER` | `http://localhost:8080` | Zitadel issuer URL |
| `ZITADEL_CLIENT_ID` | (empty) | OAuth2 client ID |
| `ZITADEL_CLIENT_SECRET` | (empty) | OAuth2 client secret (for confidential clients) |

### CORS (Cross-Origin Resource Sharing)

| Variable | Default | Description |
|----------|---------|-------------|
| `CORS_ORIGINS` | `["http://localhost:3000"]` | Allowed origins (JSON array format) |

Example:
```bash
CORS_ORIGINS=["http://localhost:3000","http://localhost:5173","https://app.axigraph.io"]
```

### GitHub Integration (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `GITHUB_APP_ID` | (empty) | GitHub App ID |
| `GITHUB_APP_PRIVATE_KEY` | (empty) | GitHub App private key (PEM format) |

## Example Configuration Files

### Development (.env)

```bash
# Application
APP_ENV=development
DEBUG=true
SECRET_KEY=dev-secret-key-change-in-production

# Server
HOST=0.0.0.0
PORT=8000

# Database (port 5433 for Docker Compose setup)
DATABASE_URL=postgresql+asyncpg://axigraph:axigraph@localhost:5433/axigraph

# Redis
REDIS_URL=redis://localhost:6379/0

# MinIO
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minio
MINIO_SECRET_KEY=minio123
MINIO_BUCKET=axigraph
MINIO_SECURE=false

# Zitadel
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=your-client-id
ZITADEL_CLIENT_SECRET=your-client-secret

# CORS
CORS_ORIGINS=["http://localhost:3000","http://localhost:3001"]
```

### Production (.env.production)

```bash
# Application
APP_ENV=production
DEBUG=false
SECRET_KEY=your-very-long-random-production-secret-key-here

# Server
HOST=0.0.0.0
PORT=8000

# Database
DATABASE_URL=postgresql+asyncpg://axigraph:secure-password@db.example.com:5432/axigraph

# Redis
REDIS_URL=redis://:redis-password@redis.example.com:6379/0

# MinIO / S3
MINIO_ENDPOINT=s3.example.com
MINIO_ACCESS_KEY=production-access-key
MINIO_SECRET_KEY=production-secret-key
MINIO_BUCKET=axigraph-prod
MINIO_SECURE=true

# Zitadel
ZITADEL_ISSUER=https://auth.example.com
ZITADEL_CLIENT_ID=production-client-id
ZITADEL_CLIENT_SECRET=production-client-secret

# CORS
CORS_ORIGINS=["https://app.example.com"]
```

## Generating a Secret Key

For production, generate a secure secret key:

```bash
# Python
python -c "import secrets; print(secrets.token_urlsafe(32))"

# OpenSSL
openssl rand -base64 32
```

## Configuration Validation

The application validates configuration on startup. If required variables are missing or invalid, you'll see an error message with details.

## Next Steps

- [[Database]] - Set up and manage database migrations
- [[Authentication]] - Configure Zitadel for user authentication
