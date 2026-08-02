# AGENTS.md - AI Family Codebase Guide

Essential information for agentic coding agents working in this repository.

---

## Build, Lint, and Test Commands

```bash
# Development
bun run dev              # Start all services (API + Dashboard)
bun run dev:api          # Start API only (port 3000)
bun run dev:dashboard    # Start Dashboard only (port 5173)

# Build
bun run build            # Build all packages with Turborepo
cd apps/api && bun run build      # Build API only
cd apps/dashboard && bun run build # Build Dashboard only

# Lint & Format
bun run lint             # Lint all packages
bun run format           # Format all packages
cd apps/api && bun run lint       # ESLint on src/**/*.ts
cd apps/api && bun run format     # Prettier write src/**/*.ts

# Type Checking
cd packages/database && bun run typecheck

# Database
bun run db:push          # Push Prisma schema to SQLite
bun run db:studio        # Open Prisma Studio (port 5555)
cd packages/database && bun run db:push:force  # Force push (data loss)
```

**No test framework configured.** When adding tests, use Vitest: `bun add -d vitest @testing-library/react`

---

## Project Architecture

Monorepo using **Turborepo** with **Bun** as runtime. 
- `apps/api/` - Backend: Bun + Elysia.js (port 3000)
- `apps/dashboard/` - Frontend: React + Vite (port 5173)
- `packages/database/` - Prisma ORM + SQLite
- `packages/shared/` - Shared types and constants

**Key Concepts**: ProviderConfig (real API keys), ApiKey (proxy keys), UsageLog (request tracking)

---

## Code Style

### Imports (Order Matters)
```typescript
// 1. External packages
import { Elysia, t } from "elysia"
import { useState, useEffect } from 'react'

// 2. Internal workspace packages
import { prisma } from "@ai-family/database"
import { Provider, PROVIDER_CONFIG } from "@ai-family/shared"

// 3. Relative imports (use @ alias in dashboard)
import { authRoutes } from "./routes/auth"
import { Button } from "@/components/ui/button"
```

### Formatting
- No semicolons (Bun convention)
- Double quotes for strings
- 2-space indentation
- No comments unless requested

### TypeScript
- Use explicit interfaces for object shapes
- Avoid `any` - use `unknown` with type guards
- Export types from `packages/shared` for cross-package use
- Use `t.Object()` from Elysia/TypeBox for API validation

### Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `Dashboard.tsx` |
| Hooks | camelCase + use | `useAuth` |
| Functions | camelCase | `generateApiKey()` |
| Constants | UPPER_SNAKE | `PROVIDER_CONFIG` |
| Interfaces | PascalCase | `ApiKey` |
| Files | camelCase | `auth.ts` |
| API routes | kebab-case | `/api-keys` |

### Error Handling
```typescript
// API responses
return { success: true, data: result }
return { success: false, error: "Message" }
return error(401, { success: false, error: "Unauthorized" })

// Frontend
try {
  const res = await api.getKeys()
  if (!res.success) throw new Error(res.error)
  setKeys(res.keys)
} catch (err) {
  console.error(err)
}
```

---

## API Routes (Elysia.js)

Files: `apps/api/src/routes/` (auth.ts, admin.ts, proxy.ts)

```typescript
export const adminRoutes = new Elysia({ prefix: "/admin" })
  .guard({ as: "local" }, (app) =>
    app.onBeforeHandle(async ({ user, error }) => {
      if (!user || user.role !== Role.ADMIN) {
        return error(401, { success: false, error: "Unauthorized" })
      }
    })
  )
  .get("/configs", async () => { /* ... */ })
  .post("/configs", async ({ body }) => { /* ... */ }, {
    body: t.Object({ name: t.String(), provider: t.Union([...]) })
  })
```

---

## Frontend (React)

### Component Structure
```tsx
export default function ComponentName() {
  const [state, setState] = useState<Type>(initialValue)
  
  useEffect(() => { /* data fetching */ }, [])
  
  const handler = async () => { /* event handler */ }
  
  return <div className="space-y-6">{/* JSX */}</div>
}
```

### Styling (Tailwind)
- Use Tailwind utility classes exclusively
- Dark mode: `dark:` prefix
- Merge classes: `cn("base", conditional && "class")`

### API Client
```tsx
import { api } from '@/App'
const res = await api.getKeys()
const res = await api.createKey({ name, provider, rateLimit })
```

---

## Database (Prisma)

Schema: `packages/database/prisma/schema.prisma`

```typescript
import { prisma } from "@ai-family/database"

await prisma.user.findUnique({ where: { email } })
await prisma.apiKey.findMany({ include: { providerConfig: true } })
await prisma.apiKey.create({ data: { key, name, provider, userId } })
await prisma.apiKey.update({ where: { id }, data: { isActive: false } })
await prisma.apiKey.update({ where: { id }, data: { revokedAt: new Date() } })
await prisma.usageLog.groupBy({ by: ["apiKeyId"], _count: { id: true }, _sum: { tokensUsed: true } })
```

---

## Environment Variables

```
DATABASE_URL="file:./dev.db"
JWT_SECRET="your-secret-key"
ADMIN_EMAIL="admin@ai-family.com"
ADMIN_PASSWORD="admin123"
CORS_ORIGIN="http://localhost:5173"
```

---

## Key Files

| Purpose | File |
|---------|------|
| API Entry | `apps/api/src/index.ts` |
| Routes | `apps/api/src/routes/*.ts` |
| DB Schema | `packages/database/prisma/schema.prisma` |
| Shared Types | `packages/shared/src/index.ts` |
| Frontend Entry | `apps/dashboard/src/App.tsx` |
| Layout | `apps/dashboard/src/components/Layout.tsx` |
| UI Components | `apps/dashboard/src/components/ui/` |

---

## Before Committing

1. `bun run lint`
2. `bun run build`
3. `cd packages/database && bun run typecheck`
4. `bun run dev` (manual test)
