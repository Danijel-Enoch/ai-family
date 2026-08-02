# AI Family - Condensed Knowledge Base

> **Purpose**: This file provides a quick-reference for building and understanding the AI Family codebase. For detailed information, see the referenced files in the `context/` folder.

---

## Project Overview

**AI Family** is an API Proxy Management System that allows users to share their AI API keys (OpenAI, Anthropic, MiniMax) with friends and family via proxy keys, with full usage tracking and access control.

**Core Value Proposition**:
- Store real AI API keys securely on the server
- Generate proxy keys to share with others
- Track usage per key (tokens, latency, requests)
- Manage access (pause/resume/revoke)

**Detailed Architecture**: See [01-architecture.md](./01-architecture.md)

---

## Quick Start

```bash
bun install              # Install dependencies
cp .env.example .env     # Setup environment
bun run db:push          # Initialize database
bun run dev              # Start API + Dashboard
```

**Services**:
- API: http://localhost:3000
- Dashboard: http://localhost:5173
- Prisma Studio: `bun run db:studio` → http://localhost:5555

**Detailed Workflow**: See [08-development-workflow.md](./08-development-workflow.md)

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Bun 1.3.5 |
| Monorepo | Turborepo 2.3.3 |
| Language | TypeScript 5.7.2 |
| Backend | Elysia.js |
| Database | SQLite + Prisma 6.2.1 |
| Frontend | React 18 + Vite 6 |
| Styling | Tailwind CSS 4.2.1 |

**Detailed Technologies**: See [02-technologies.md](./02-technologies.md)

---

## Project Structure

```
ai-family/
├── apps/
│   ├── api/              # Backend (Elysia.js)
│   │   └── src/
│   │       ├── index.ts      # Server entry, middleware
│   │       └── routes/       # auth.ts, admin.ts, proxy.ts
│   │
│   └── dashboard/        # Frontend (React)
│       └── src/
│           ├── App.tsx       # Routes, API client, AuthContext
│           ├── pages/        # Dashboard, ApiKeys, ProviderConfigs, Usage
│           └── components/   # Layout, UI components
│
├── packages/
│   ├── database/         # Prisma ORM
│   │   └── prisma/schema.prisma
│   └── shared/           # Types & constants
│       └── src/index.ts
│
└── context/              # Knowledge base (this folder)
```

**Detailed Structure**: See [03-project-structure.md](./03-project-structure.md)

---

## Database Models

```
User (id, email, password, role)
  │
  ├──1:N──► ProviderConfig (id, name, provider, apiKey, isActive)
  │              │
  │              └──1:N──► ApiKey (id, key, name, provider, isActive, rateLimit, revokedAt)
  │                              │
  └──1:N──► ApiKey               └──1:N──► UsageLog (id, provider, endpoint, tokensUsed, latencyMs, statusCode)
```

**Enums**: `Role` (ADMIN, USER) | `Provider` (ANTHROPIC, OPENAI, MINIMAX)

**Detailed Schema**: See [04-database-schema.md](./04-database-schema.md)

---

## API Endpoints

### Auth (`/auth`)
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | /auth/login | Authenticate, set JWT cookie |
| POST | /auth/logout | Clear session |
| GET | /auth/me | Get current user |

### Admin (`/admin`) - Requires ADMIN role
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET/POST | /admin/configs | List/create provider configs |
| GET/PATCH/DELETE | /admin/configs/:id | CRUD provider config |
| GET/POST | /admin/keys | List/create proxy keys |
| GET/PATCH/DELETE | /admin/keys/:id | CRUD proxy key |
| POST | /admin/keys/:id/pause | Pause key |
| POST | /admin/keys/:id/resume | Resume key |
| POST | /admin/keys/:id/revoke | Revoke key |
| GET | /admin/usage | Get usage logs |
| GET | /admin/stats | Get statistics |

### Proxy (`/proxy`) - Requires x-api-key header
| Method | Endpoint | Provider |
|--------|----------|----------|
| POST | /proxy/openai/chat | OpenAI |
| POST | /proxy/anthropic/messages | Anthropic |
| POST | /proxy/minimax/chat | MiniMax |

**Detailed API**: See [05-api-endpoints.md](./05-api-endpoints.md)

---

## Key Implementation Details

### API Entry Point
**File**: `apps/api/src/index.ts`
- Elysia app with CORS, JWT, cookie middleware
- Derives `user` from JWT cookie (line 27-44)
- Derives `apiKeyData` from x-api-key header (line 45-60)
- Mounts routes: auth, admin, proxy

### Proxy Flow
1. User sends request with `x-api-key: ak_xxxxx`
2. Server validates key (active, not revoked)
3. Server validates provider config (exists, active)
4. Forwards to real AI provider with real API key
5. Logs usage (tokens, latency, status)
6. Returns response to user

**Code**: `apps/api/src/routes/proxy.ts`

### Frontend Structure
**File**: `apps/dashboard/src/App.tsx`
- `AuthContext`: Global auth state
- `api`: Centralized HTTP client
- Type definitions for API responses

**Detailed Frontend**: See [06-frontend-guide.md](./06-frontend-guide.md)

---

## Environment Variables

```env
DATABASE_URL="file:./dev.db"           # SQLite path
JWT_SECRET="your-secret-key"           # JWT signing secret
ADMIN_EMAIL="admin@ai-family.com"      # Default admin
ADMIN_PASSWORD="admin123"              # Default password
CORS_ORIGIN="http://localhost:5173"    # Frontend URL
```

**Detailed Configuration**: See [07-configuration.md](./07-configuration.md)

---

## Common Commands

```bash
# Development
bun run dev              # Start all services
bun run dev:api          # API only
bun run dev:dashboard    # Dashboard only

# Database
bun run db:push          # Apply schema changes
bun run db:studio        # Open Prisma Studio

# Build
bun run build            # Build all packages
```

---

## Provider API Configurations

```typescript
// packages/shared/src/index.ts
PROVIDER_CONFIG = {
  ANTHROPIC: { baseUrl: "https://api.anthropic.com", authHeader: "x-api-key" },
  OPENAI: { baseUrl: "https://api.openai.com", authHeader: "Authorization" },
  MINIMAX: { baseUrl: "https://api.minimax.chat/v1", authHeader: "Authorization" }
}
```

---

## Key Files Quick Reference

| Purpose | File |
|---------|------|
| API Entry | `apps/api/src/index.ts` |
| Auth Routes | `apps/api/src/routes/auth.ts` |
| Admin Routes | `apps/api/src/routes/admin.ts` |
| Proxy Routes | `apps/api/src/routes/proxy.ts` |
| Database Schema | `packages/database/prisma/schema.prisma` |
| Shared Types | `packages/shared/src/index.ts` |
| Frontend Entry | `apps/dashboard/src/App.tsx` |
| Dashboard Page | `apps/dashboard/src/pages/Dashboard.tsx` |
| Layout | `apps/dashboard/src/components/Layout.tsx` |

---

## Authentication Flow

1. POST `/auth/login` with email/password
2. Server sets `auth` httpOnly cookie (JWT, 7-day expiry)
3. Subsequent requests include cookie automatically
4. Server derives `user` from JWT on each request
5. Admin routes check `user.role === 'ADMIN'`

---

## Proxy Key Format

```typescript
// Generated in apps/api/src/routes/admin.ts:5-7
`ak_${crypto.randomUUID().replace(/-/g, "")}`
// Example: ak_1a2b3c4d5e6f7g8h9i0j
```

---

## Token Counting

- **OpenAI**: `response.usage.total_tokens`
- **Anthropic**: `input_tokens + output_tokens`
- **MiniMax**: Not implemented (returns 0)

**Code**: `apps/api/src/routes/proxy.ts:18-33`

---

## Security Notes

1. **JWT Cookies**: httpOnly, secure in production, sameSite=lax
2. **Passwords**: Currently plain text (should hash for production)
3. **API Keys**: Real keys stored server-side only
4. **CORS**: Restricted to configured origin

---

## File References for Specific Topics

| Topic | Detailed File |
|-------|--------------|
| Architecture & Data Flow | [01-architecture.md](./01-architecture.md) |
| Technologies & Dependencies | [02-technologies.md](./02-technologies.md) |
| Project Structure | [03-project-structure.md](./03-project-structure.md) |
| Database Schema | [04-database-schema.md](./04-database-schema.md) |
| API Endpoints | [05-api-endpoints.md](./05-api-endpoints.md) |
| Frontend Guide | [06-frontend-guide.md](./06-frontend-guide.md) |
| Configuration | [07-configuration.md](./07-configuration.md) |
| Development Workflow | [08-development-workflow.md](./08-development-workflow.md) |

---

## Missing Features / TODO

- [ ] Password hashing (currently plain text)
- [ ] Rate limiting enforcement (stored but not enforced)
- [ ] Test framework setup
- [ ] Proper migrations (using db:push instead)
- [ ] Environment variable for frontend API URL
- [ ] Pagination for usage logs

---

*Last updated: Based on codebase exploration*
