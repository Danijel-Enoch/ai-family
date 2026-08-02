# API Endpoints

## Overview

All API endpoints are served from the backend at `http://localhost:3000`. The API uses REST conventions with JSON request/response bodies.

**Base URL**: `http://localhost:3000`

**Authentication**:
- Admin routes: JWT cookie (`auth` cookie)
- Proxy routes: `x-api-key` header

---

## Routes Overview

| Prefix | Module | Purpose |
|--------|--------|---------|
| `/auth` | auth.ts | Authentication endpoints |
| `/admin` | admin.ts | Admin management (protected) |
| `/proxy` | proxy.ts | AI API proxy endpoints |
| `/` | index.ts | Health check |

---

## Authentication Routes

**File**: `apps/api/src/routes/auth.ts`

### POST /auth/login

**Purpose**: Authenticate user and create session.

**Request Body**:
```json
{
  "email": "admin@ai-family.com",
  "password": "admin123"
}
```

**Response (Success)**:
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "admin@ai-family.com",
    "role": "ADMIN"
  }
}
```

**Response (Failure)**:
```json
{
  "success": false,
  "error": "Invalid credentials"
}
```

**Side Effects**:
- Sets `auth` httpOnly cookie with JWT
- JWT expires in 7 days

**Code Location**: `apps/api/src/routes/auth.ts:24-56`

---

### POST /auth/logout

**Purpose**: Clear session cookie.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Deletes `auth` cookie

**Code Location**: `apps/api/src/routes/auth.ts:57-60`

---

### GET /auth/me

**Purpose**: Get current authenticated user.

**Response (Authenticated)**:
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "admin@ai-family.com",
    "role": "ADMIN"
  }
}
```

**Response (Not Authenticated)**:
```json
{
  "success": false,
  "user": null
}
```

**Code Location**: `apps/api/src/routes/auth.ts:61-64`

---

## Admin Routes

**File**: `apps/api/src/routes/admin.ts`

**Authorization**: Requires `role: ADMIN` (checked via guard middleware at line 11-15)

---

### Provider Config Endpoints

#### GET /admin/configs

**Purpose**: List all provider configurations.

**Response**:
```json
{
  "success": true,
  "configs": [
    {
      "id": "uuid",
      "name": "My OpenAI Key",
      "provider": "OPENAI",
      "apiKey": "***",
      "isActive": true,
      "userId": "uuid",
      "user": { "id": "uuid", "email": "admin@ai-family.com" },
      "_count": { "proxyKeys": 3 },
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

**Code Location**: `apps/api/src/routes/admin.ts:17-26`

---

#### GET /admin/configs/:id

**Purpose**: Get single provider config details.

**Response**:
```json
{
  "success": true,
  "config": {
    "id": "uuid",
    "name": "My OpenAI Key",
    "provider": "OPENAI",
    "apiKey": "***",
    "isActive": true,
    "user": { "id": "uuid", "email": "admin@ai-family.com" },
    "proxyKeys": [
      { "id": "uuid", "key": "ak_xxx", "name": "Family Key" }
    ]
  }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:27-37`

---

#### POST /admin/configs

**Purpose**: Create new provider configuration.

**Request Body**:
```json
{
  "name": "My OpenAI Key",
  "provider": "OPENAI",
  "apiKey": "sk-xxxxxxxxxxxx"
}
```

**Response**:
```json
{
  "success": true,
  "config": {
    "id": "uuid",
    "name": "My OpenAI Key",
    "provider": "OPENAI",
    "apiKey": "***",
    "isActive": true,
    "userId": "uuid",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:38-63`

---

#### PATCH /admin/configs/:id

**Purpose**: Update provider configuration.

**Request Body** (all fields optional):
```json
{
  "name": "Updated Name",
  "apiKey": "sk-newkey",
  "isActive": false
}
```

**Response**:
```json
{
  "success": true,
  "config": { /* updated config with apiKey: "***" */ }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:64-85`

---

#### DELETE /admin/configs/:id

**Purpose**: Delete provider configuration.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Deletes config
- Related ApiKeys have `providerConfigId` set to NULL (not deleted)

**Code Location**: `apps/api/src/routes/admin.ts:86-89`

---

### API Key Endpoints

#### GET /admin/keys

**Purpose**: List all proxy keys.

**Response**:
```json
{
  "success": true,
  "keys": [
    {
      "id": "uuid",
      "key": "ak_xxxxxxxxxx",
      "name": "Family Key",
      "provider": "OPENAI",
      "isActive": true,
      "rateLimit": 60,
      "userId": "uuid",
      "user": { "id": "uuid", "email": "admin@ai-family.com" },
      "providerConfig": { 
        "id": "uuid", 
        "name": "My OpenAI Key", 
        "provider": "OPENAI" 
      },
      "_count": { "usages": 150 },
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z",
      "revokedAt": null
    }
  ]
}
```

**Code Location**: `apps/api/src/routes/admin.ts:90-100`

---

#### GET /admin/keys/:id

**Purpose**: Get single proxy key details.

**Response**:
```json
{
  "success": true,
  "key": { /* key details */ }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:101-111`

---

#### POST /admin/keys

**Purpose**: Create new proxy key.

**Request Body**:
```json
{
  "name": "Family Key",
  "provider": "OPENAI",
  "providerConfigId": "uuid",  // optional
  "rateLimit": 60              // optional, default 60
}
```

**Behavior**:
- If `providerConfigId` not provided, uses first active config for that provider
- Generates key in format `ak_xxxxx` (using UUID)

**Response**:
```json
{
  "success": true,
  "key": {
    "id": "uuid",
    "key": "ak_xxxxxxxxxx",
    "name": "Family Key",
    "provider": "OPENAI",
    "isActive": true,
    "rateLimit": 60,
    "userId": "uuid",
    "providerConfigId": "uuid",
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:112-157`

---

#### PATCH /admin/keys/:id

**Purpose**: Update proxy key settings.

**Request Body** (all fields optional):
```json
{
  "name": "Updated Name",
  "isActive": false,
  "rateLimit": 30
}
```

**Response**:
```json
{
  "success": true,
  "key": { /* updated key */ }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:158-186`

---

#### DELETE /admin/keys/:id

**Purpose**: Soft delete (revoke) a proxy key.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Sets `isActive = false`
- Sets `revokedAt = now()`

**Code Location**: `apps/api/src/routes/admin.ts:187-193`

---

#### POST /admin/keys/:id/revoke

**Purpose**: Revoke a proxy key.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Same as DELETE

**Code Location**: `apps/api/src/routes/admin.ts:194-200`

---

#### POST /admin/keys/:id/pause

**Purpose**: Temporarily disable a key.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Sets `isActive = false`
- Does NOT set `revokedAt`

**Code Location**: `apps/api/src/routes/admin.ts:201-207`

---

#### POST /admin/keys/:id/resume

**Purpose**: Re-enable a paused key.

**Response**:
```json
{
  "success": true
}
```

**Side Effects**:
- Sets `isActive = true`

**Code Location**: `apps/api/src/routes/admin.ts:208-214`

---

### Usage & Stats Endpoints

#### GET /admin/usage

**Purpose**: Get usage logs with optional filters.

**Query Parameters**:
- `startDate` (optional): ISO date string
- `endDate` (optional): ISO date string
- `apiKeyId` (optional): Filter by specific key

**Response**:
```json
{
  "success": true,
  "usages": [
    {
      "id": "uuid",
      "apiKeyId": "uuid",
      "apiKey": { 
        "id": "uuid", 
        "name": "Family Key", 
        "provider": "OPENAI" 
      },
      "provider": "OPENAI",
      "endpoint": "/v1/chat/completions",
      "tokensUsed": 1500,
      "latencyMs": 850,
      "statusCode": 200,
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "stats": [
    {
      "apiKeyId": "uuid",
      "_count": { "id": 150 },
      "_sum": { "tokensUsed": 50000 }
    }
  ]
}
```

**Code Location**: `apps/api/src/routes/admin.ts:215-245`

---

#### GET /admin/stats

**Purpose**: Get overall statistics.

**Response**:
```json
{
  "success": true,
  "stats": {
    "totalKeys": 10,
    "activeKeys": 8,
    "totalRequests": 1500,
    "totalTokens": 500000
  }
}
```

**Code Location**: `apps/api/src/routes/admin.ts:246-261`

---

## Proxy Routes

**File**: `apps/api/src/routes/proxy.ts`

**Authentication**: `x-api-key` header with valid proxy key

**Validation**: Each endpoint validates:
1. Key exists
2. Key is active
3. Key is not revoked
4. Provider config exists
5. Provider config is active

**Validation Code**: `apps/api/src/routes/proxy.ts:35-43`

---

### POST /proxy/openai/chat

**Purpose**: Proxy OpenAI chat completions.

**Headers**:
```
x-api-key: ak_xxxxxxxxxx
Content-Type: application/json
```

**Request Body**: OpenAI chat completion format
```json
{
  "model": "gpt-4",
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
```

**Upstream Endpoint**: `https://api.openai.com/v1/chat/completions`

**Token Counting**: Uses `response.usage.total_tokens`

**Response**: Pass-through from OpenAI API

**Code Location**: `apps/api/src/routes/proxy.ts:46-82`

---

### POST /proxy/anthropic/messages

**Purpose**: Proxy Anthropic messages API.

**Headers**:
```
x-api-key: ak_xxxxxxxxxx
Content-Type: application/json
anthropic-version: 2023-06-01
```

**Request Body**: Anthropic messages format
```json
{
  "model": "claude-3-opus-20240229",
  "max_tokens": 1024,
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
```

**Upstream Endpoint**: `https://api.anthropic.com/v1/messages`

**Token Counting**: Uses `usage_metadata.input_tokens + output_tokens`

**Response**: Pass-through from Anthropic API

**Code Location**: `apps/api/src/routes/proxy.ts:83-121`

---

### POST /proxy/minimax/chat

**Purpose**: Proxy MiniMax chat completions.

**Headers**:
```
x-api-key: ak_xxxxxxxxxx
Content-Type: application/json
```

**Request Body**: MiniMax chat format
```json
{
  "model": "abab6.5s-chat",  // optional, defaults to abab6.5s-chat
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
```

**Upstream Endpoint**: `https://api.minimax.chat/v1/text/chatcompletion_v2`

**Token Counting**: Not implemented (returns 0)

**Response**: Pass-through from MiniMax API

**Code Location**: `apps/api/src/routes/proxy.ts:122-163`

---

## Health Check

### GET /

**Purpose**: Check if API is running.

**Response**:
```json
{
  "status": "ok",
  "message": "AI Family API Proxy"
}
```

**Code Location**: `apps/api/src/index.ts:61`

---

## Error Responses

### Unauthorized (401)
```json
{
  "success": false,
  "error": "Unauthorized"
}
```

### Invalid API Key (401)
```json
{
  "success": false,
  "error": "Invalid API key"
}
```

### API Key Inactive (401)
```json
{
  "success": false,
  "error": "API key is inactive"
}
```

### API Key Revoked (401)
```json
{
  "success": false,
  "error": "API key has been revoked"
}
```

### Proxy Failed (502)
```json
{
  "success": false,
  "error": "Failed to proxy request"
}
```

### Not Found (404)
```json
{
  "success": false,
  "error": "Config not found" // or "API key not found"
}
```

---

## Request/Response Flow

```
Client Request
      │
      ▼
┌──────────────┐
│ CORS Check   │
└──────────────┘
      │
      ▼
┌──────────────┐
│ Cookie Parse │
└──────────────┘
      │
      ▼
┌──────────────┐     ┌──────────────┐
│ JWT Verify   │────▶│ User Derive  │
└──────────────┘     └──────────────┘
      │
      ▼
┌──────────────┐     ┌──────────────┐
│ Header Parse │────▶│ API Key Derive│
└──────────────┘     └──────────────┘
      │
      ▼
┌──────────────┐
│ Route Handler│
└──────────────┘
      │
      ▼
   Response
```

---

## Frontend API Client

The dashboard uses a centralized API client defined in `apps/dashboard/src/App.tsx:32-115`.

### Methods:
- `api.login(email, password)`
- `api.logout()`
- `api.getConfigs()`
- `api.createConfig(data)`
- `api.updateConfig(id, data)`
- `api.deleteConfig(id)`
- `api.getKeys()`
- `api.createKey(data)`
- `api.updateKey(id, data)`
- `api.deleteKey(id)`
- `api.pauseKey(id)`
- `api.resumeKey(id)`
- `api.revokeKey(id)`
- `api.getUsage(params?)`
- `api.getStats()`
