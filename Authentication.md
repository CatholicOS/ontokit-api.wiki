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
python scripts/setup-zitadel.py
```

The script will:
1. Create an "Axigraph" project
2. Create a web application (for the frontend)
3. Create a native application (for desktop clients/CLI)
4. Create an API application (for backend services)

Copy the output credentials to your `.env` file.

### 4. Manual Setup

If the automatic setup doesn't work, follow these steps:

#### Create a Project

1. Go to **Projects** > **Create Project**
2. Name: `Axigraph`
3. Enable "Assert Roles on Authentication"

#### Create Web Application

1. In the Axigraph project, go to **Applications** > **New**
2. Select **Web Application**
3. Name: `Axigraph Web`
4. Configure:
   - **Redirect URIs**: `http://localhost:3000/api/auth/callback/zitadel`
   - **Post Logout URIs**: `http://localhost:3000`
   - **Auth Method**: `POST` (client secret sent in body)
5. Note the **Client ID** and **Client Secret**

#### Create Native Application (for Device Flow)

1. Create another application
2. Select **Native Application**
3. Name: `Axigraph Desktop`
4. Configure:
   - **Redirect URIs**: `http://localhost:8400/callback`
   - **Grant Types**: Authorization Code, Refresh Token, Device Code
   - **Auth Method**: None (public client)
5. Note the **Client ID**

### 5. Update Environment Variables

Add the credentials to your `.env`:

```bash
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=<your-client-id>
ZITADEL_CLIENT_SECRET=<your-client-secret>
```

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
# Get admin PAT from /zitadel-data/admin.pat in the container
docker exec axigraph-zitadel cat /zitadel-data/admin.pat

# Create user
curl -X POST http://localhost:8080/management/v1/users/human \
  -H "Authorization: Bearer <admin-pat>" \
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

## Next Steps

- [[API Reference]] - See all available endpoints
- [[Development]] - Development workflow
