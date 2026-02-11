# Authentication

Axigraph uses [Zitadel](https://zitadel.com/) as its identity provider, implementing OpenID Connect (OIDC) for authentication.

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Browser   │────>│  Zitadel    │────>│ Axigraph    │
│   (Web App) │<────│  (OIDC)     │<────│    API      │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                    JWT Access Token
```

## Zitadel Setup

### 1. Start Zitadel

Zitadel is included in the Docker Compose setup:

```bash
docker compose up -d
```

Wait for Zitadel to be ready:

```bash
# Check health endpoint
curl http://localhost:8080/debug/ready
```

### 2. Access Zitadel Console

Open http://localhost:8080 in your browser.

**Default Admin Credentials:**
- Username: `admin`
- Password: `Admin123!`

### 3. Automatic Setup (Recommended)

Run the setup script to create the necessary applications:

```bash
# Activate virtual environment first (if using hybrid mode)
source .venv/bin/activate

# Run setup script
python scripts/setup-zitadel.py
```

The script will:
1. Create an "Axigraph" project
2. Create a web application (for the frontend)
3. Create a native application (for desktop clients/CLI)
4. Create an API application (for backend services)

**Example output:**

```
============================================================
Axigraph Zitadel Setup
============================================================
Waiting for Zitadel to be ready...
Zitadel is ready!
Getting admin token...
  Using PAT from Zitadel container
Creating Axigraph project...
  Created project: 359278488424808454
Creating web application...
  Created web app - Client ID: 359278488458428422
Creating native application for desktop clients...
  Created native app - Client ID: 359278488491982854
Creating API application...
  Created API app - Client ID: 359278488542314502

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

### 4. Update Environment Files

Copy the credentials from the script output to your environment files:

**axigraph-api/.env:**
```bash
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=<native-app-client-id>
```

**axigraph-web/.env.local:**
```bash
ZITADEL_ISSUER=http://localhost:8080
NEXT_PUBLIC_ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=<web-app-client-id>
NEXT_PUBLIC_ZITADEL_CLIENT_ID=<web-app-client-id>
ZITADEL_CLIENT_SECRET=<web-app-client-secret>
```

### 5. Restart Services

After updating environment files, restart the services:

```bash
# If using Full Docker mode
docker compose restart api

# If using Hybrid mode, restart your local uvicorn process
# Also restart the Next.js frontend
```

---

## Manual Setup

If the automatic setup doesn't work, follow these steps:

### Create a Project

1. Go to **Projects** > **Create Project**
2. Name: `Axigraph`
3. **Important:** Leave "Assert Roles on Authentication" and "Check User Grants" **disabled** (these are advanced features that require additional configuration)

### Create Web Application

1. In the Axigraph project, go to **Applications** > **New**
2. Select **Web Application**
3. Name: `Axigraph Web`
4. Configure:
   - **Redirect URIs**: `http://localhost:3000/api/auth/callback/zitadel`
   - **Post Logout URIs**: `http://localhost:3000`
   - **Auth Method**: `POST` (client secret sent in body)
   - **Dev Mode**: Enabled (allows http:// redirect URIs)
5. Note the **Client ID** and **Client Secret**

### Create Native Application (for Device Flow)

1. Create another application
2. Select **Native Application**
3. Name: `Axigraph Desktop`
4. Configure:
   - **Redirect URIs**: `http://localhost:8400/callback`
   - **Grant Types**: Authorization Code, Refresh Token, Device Code
   - **Auth Method**: None (public client)
5. Note the **Client ID**

---

## JWT Token Validation

The API validates JWT tokens from Zitadel using the JWKS endpoint.

### How It Works

1. Client sends request with `Authorization: Bearer <token>` header
2. API fetches JWKS from Zitadel (`/.well-known/openid-configuration`)
3. API validates the token signature using the public key
4. API extracts user information from token claims

### Token Claims

| Claim | Description |
|-------|-------------|
| `sub` | User ID (unique identifier) |
| `email` | User's email address |
| `name` | User's display name |
| `preferred_username` | Username |

## API Authentication

### Protected Endpoints

Endpoints that require authentication use the `RequiredUser` dependency:

```python
from app.core.auth import RequiredUser

@router.post("/projects")
async def create_project(user: RequiredUser):
    # user is guaranteed to be authenticated
    print(f"Creating project for user: {user.id}")
```

### Optional Authentication

For endpoints that work differently for authenticated vs anonymous users:

```python
from app.core.auth import OptionalUser

@router.get("/projects")
async def list_projects(user: OptionalUser):
    if user:
        # Show user's private projects too
        pass
    else:
        # Only show public projects
        pass
```

## Making Authenticated Requests

### From the Frontend

The frontend (Next.js) uses NextAuth.js to manage authentication:

```typescript
import { useSession } from "next-auth/react";

function MyComponent() {
  const { data: session } = useSession();

  const response = await fetch("/api/v1/projects", {
    headers: {
      Authorization: `Bearer ${session?.accessToken}`,
    },
  });
}
```

### From CLI/Scripts

Use the Device Authorization Grant flow:

```bash
# 1. Request device code
curl -X POST http://localhost:8000/api/v1/auth/device/code \
  -H "Content-Type: application/json" \
  -d '{"client_id": "your-client-id"}'

# Response includes device_code, user_code, and verification_uri

# 2. User visits verification_uri and enters user_code

# 3. Poll for token
curl -X POST http://localhost:8000/api/v1/auth/device/token \
  -H "Content-Type: application/json" \
  -d '{"client_id": "your-client-id", "device_code": "..."}'
```

## User Roles and Permissions

### Project Roles

| Role | Permissions |
|------|-------------|
| `owner` | Full control, can delete project, transfer ownership |
| `admin` | Manage members, update settings, cannot delete |
| `editor` | Edit ontology content |
| `viewer` | Read-only access |

### Authorization Logic

- **Public projects**: Anyone can view
- **Private projects**: Only members can view
- **Create project**: Any authenticated user
- **Update project**: Owner or admin
- **Delete project**: Owner only
- **Manage members**: Owner or admin

## Creating Test Users

### Via Zitadel Console

1. Go to **Users** > **Create User**
2. Fill in the user details
3. Set a password

### Via API (with admin token)

```bash
# Get admin PAT from the Zitadel container
docker cp axigraph-zitadel:/zitadel-data/admin.pat /tmp/admin.pat
PAT=$(cat /tmp/admin.pat)

# Create user
curl -X POST http://localhost:8080/management/v1/users/human \
  -H "Authorization: Bearer $PAT" \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "testuser",
    "profile": {
      "firstName": "Test",
      "lastName": "User"
    },
    "email": {
      "email": "test@example.com",
      "isEmailVerified": true
    },
    "password": {
      "password": "TestPassword123!"
    }
  }'
```

## Troubleshooting

### "App not found" or "invalid_request"

The OAuth application hasn't been created in Zitadel. Run the setup script:

```bash
python scripts/setup-zitadel.py
```

Then update your `.env` files with the new credentials.

### "Unknown error occurred" on Login

This usually means "User Grant Required". The Axigraph project has role checking enabled but users don't have grants. Fix by disabling role check:

```bash
# Get admin PAT
docker cp axigraph-zitadel:/zitadel-data/admin.pat /tmp/admin.pat
PAT=$(cat /tmp/admin.pat)

# Get project ID
PROJECT_ID=$(curl -s -H "Authorization: Bearer $PAT" \
  -X POST "http://localhost:8080/management/v1/projects/_search" \
  -H "Content-Type: application/json" \
  -d '{"queries":[{"nameQuery":{"name":"Axigraph","method":"TEXT_QUERY_METHOD_EQUALS"}}]}' \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['result'][0]['id'])")

# Disable role check
curl -X PUT "http://localhost:8080/management/v1/projects/$PROJECT_ID" \
  -H "Authorization: Bearer $PAT" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Axigraph",
    "projectRoleAssertion": false,
    "projectRoleCheck": false
  }'
```

### "Token validation failed"

- Check that `ZITADEL_ISSUER` matches the Zitadel URL
- Verify the token hasn't expired
- Ensure Zitadel is running: `curl http://localhost:8080/debug/ready`

### "Unable to find appropriate key"

The JWKS cache may be stale. Restart the API server.

### CORS Errors

Ensure `CORS_ORIGINS` includes your frontend URL:

```bash
CORS_ORIGINS=["http://localhost:3000"]
```

### Zitadel Login Loop

Clear cookies and try again. Check that redirect URIs match exactly.

### After Database Reset

If you reset the database with `docker compose down -v`, you need to reconfigure Zitadel:

1. Run `docker compose up -d` to start fresh
2. Wait for Zitadel to initialize
3. Run `python scripts/setup-zitadel.py` to create applications
4. Update `.env` files with new credentials
5. Restart services

## Next Steps

- [[API Reference]] - See all available endpoints
- [[Development]] - Development workflow
