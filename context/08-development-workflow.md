# Development Workflow

## Prerequisites

- **Bun**: v1.3.5 or later
- **Node.js**: Not required (Bun replaces it)
- **Git**: For version control

---

## Getting Started

### 1. Clone Repository

```bash
git clone <repository-url>
cd ai-family
```

### 2. Install Dependencies

```bash
bun install
```

This installs all workspace dependencies.

### 3. Setup Environment

```bash
cp .env.example .env
```

Edit `.env` with your values:
```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="your-secret-key"
ADMIN_EMAIL="your-email@example.com"
ADMIN_PASSWORD="your-password"
CORS_ORIGIN="http://localhost:5173"
```

### 4. Initialize Database

```bash
bun run db:push
```

This creates the SQLite database with the Prisma schema.

### 5. Start Development Servers

```bash
bun run dev
```

This starts:
- API server on http://localhost:3000
- Dashboard on http://localhost:5173

---

## Development Commands

### Run All Apps

```bash
# Start both API and dashboard
bun run dev
```

### Run Specific App

```bash
# API only
bun run dev:api

# Dashboard only
bun run dev:dashboard
```

### Database Management

```bash
# Push schema changes to database
bun run db:push

# Open Prisma Studio (database GUI)
bun run db:studio
```

### Build

```bash
# Build all packages
bun run build

# Build specific package
bun run build --filter=api
bun run build --filter=dashboard
```

### Linting & Formatting

```bash
# Lint all packages
bun run lint

# Format all packages
bun run format
```

---

## Project Structure

```
ai-family/
├── apps/
│   ├── api/              # Backend (Bun + Elysia)
│   └── dashboard/        # Frontend (React + Vite)
├── packages/
│   ├── database/         # Prisma ORM
│   └── shared/           # Shared types
└── context/              # Knowledge base
```

---

## Typical Development Flow

### Adding a New API Endpoint

1. **Define route in appropriate file**:
   - Auth routes → `apps/api/src/routes/auth.ts`
   - Admin routes → `apps/api/src/routes/admin.ts`
   - Proxy routes → `apps/api/src/routes/proxy.ts`

2. **Example**:
```typescript
// apps/api/src/routes/admin.ts
.get("/new-endpoint", async () => {
  const data = await prisma.model.findMany()
  return { success: true, data }
})
```

3. **Mount in index.ts** (if new route file):
```typescript
import { newRoutes } from "./routes/new"
app.use(newRoutes)
```

### Adding a New Frontend Page

1. **Create page component**:
```tsx
// apps/dashboard/src/pages/NewPage.tsx
export default function NewPage() {
  return <div>New Page</div>
}
```

2. **Add route in App.tsx**:
```tsx
import NewPage from './pages/NewPage'

// In routes
<Route path="new" element={<NewPage />} />
```

3. **Add navigation in Layout.tsx**:
```tsx
const navItems = [
  // ...
  { path: '/new', label: 'New Page' },
]
```

### Adding Database Model

1. **Edit Prisma schema**:
```prisma
// packages/database/prisma/schema.prisma
model NewModel {
  id        String   @id @default(uuid())
  name      String
  createdAt DateTime @default(now())
}
```

2. **Push changes**:
```bash
bun run db:push
```

3. **Use in API**:
```typescript
import { prisma } from "@ai-family/database"

const items = await prisma.newModel.findMany()
```

### Adding Shared Type

1. **Define in shared package**:
```typescript
// packages/shared/src/index.ts
export interface NewType {
  id: string
  name: string
}
```

2. **Use anywhere**:
```typescript
import { NewType } from "@ai-family/shared"
```

---

## Debugging

### API Debugging

1. **Console logs**:
```typescript
console.log("Debug:", data)
```

2. **Prisma Studio**:
```bash
bun run db:studio
```
Opens at http://localhost:5555

3. **Request logging**:
Add middleware in `apps/api/src/index.ts`:
```typescript
.onBeforeHandle(({ request }) => {
  console.log(`${request.method} ${request.url}`)
})
```

### Frontend Debugging

1. **React DevTools**: Browser extension
2. **Console logs**: `console.log()` in components
3. **Network tab**: Check API requests in browser DevTools

---

## Testing

Currently, there is no test framework set up. To add tests:

### Add Vitest

1. **Install**:
```bash
bun add -d vitest @testing-library/react
```

2. **Configure** (`vitest.config.ts`):
```typescript
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
  },
})
```

3. **Add script**:
```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

---

## Database Operations

### View Data

```bash
bun run db:studio
```

### Reset Database

```bash
# Delete database file
rm packages/database/prisma/dev.db

# Recreate
bun run db:push
```

### Manual Queries

```typescript
// In API route or script
import { prisma } from "@ai-family/database"

// Query
const users = await prisma.user.findMany()
console.log(users)
```

---

## Common Tasks

### Create New Admin User

The first admin is auto-created on API start. For additional users:

```typescript
import { prisma } from "@ai-family/database"
import { Role } from "@ai-family/shared"

await prisma.user.create({
  data: {
    email: "new-admin@example.com",
    password: "password", // Should hash in production
    role: Role.ADMIN,
  }
})
```

### Generate API Key

```typescript
// Already defined in apps/api/src/routes/admin.ts:5-7
function generateApiKey(): string {
  return `ak_${crypto.randomUUID().replace(/-/g, "")}`;
}

// Example output: ak_1a2b3c4d5e6f7g8h
```

### Check Token Count

```typescript
// For OpenAI
const tokens = response.usage?.total_tokens || 0

// For Anthropic
const tokens = (response.usage_metadata?.input_tokens || 0) + 
               (response.usage_metadata?.output_tokens || 0)
```

---

## Deployment

### Docker

1. **Build image**:
```bash
docker build -t ai-family .
```

2. **Run container**:
```bash
docker run -p 3000:3000 \
  -e JWT_SECRET=your-secret \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=secure-password \
  ai-family
```

### Docker Compose

```bash
docker-compose up -d
```

### Manual Deployment

1. **Build**:
```bash
bun run build
```

2. **Run API**:
```bash
cd apps/api
bun run start
```

3. **Serve Dashboard**:
```bash
cd apps/dashboard
bun run preview
# Or serve dist/ with nginx
```

---

## Troubleshooting

### Port Already in Use

```bash
# Find process on port 3000
lsof -i :3000

# Kill process
kill -9 <PID>
```

### Database Locked

SQLite doesn't handle concurrent writes well. If locked:
```bash
# Stop all processes using the database
bun run db:push
```

### Module Not Found

```bash
# Clear cache and reinstall
rm -rf node_modules
rm bun.lockb
bun install
```

### TypeScript Errors

```bash
# Check for type errors
bun run build
```

### CORS Errors

Ensure `CORS_ORIGIN` in `.env` matches your frontend URL exactly.

---

## Code Style

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `Dashboard.tsx` |
| Functions | camelCase | `generateApiKey()` |
| Constants | UPPER_SNAKE | `PROVIDER_CONFIG` |
| Interfaces | PascalCase | `ApiKey` |
| Routes | kebab-case | `/api-keys` |

### File Organization

```
src/
├── index.ts        # Entry point
├── routes/         # API routes
├── pages/          # Page components
├── components/     # Reusable components
└── lib/            # Utilities
```

### Import Order

```typescript
// 1. External packages
import { Elysia } from "elysia"
import { useState } from "react"

// 2. Internal packages
import { prisma } from "@ai-family/database"
import { Provider } from "@ai-family/shared"

// 3. Relative imports
import { authRoutes } from "./routes/auth"
import { Button } from "./components/ui/button"
```

---

## Useful Scripts

### Check Bun Version

```bash
bun --version
```

### Update Dependencies

```bash
bun update
```

### View Package Info

```bash
bun info <package-name>
```

### Run Single File

```bash
bun run src/script.ts
```
