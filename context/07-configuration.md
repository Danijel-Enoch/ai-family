# Configuration

## Environment Variables

### Required Variables

Copy `.env.example` to `.env` and configure:

```env
# Database
DATABASE_URL="file:./dev.db"

# Authentication
JWT_SECRET="super-secret-key-change-in-production"
ADMIN_EMAIL="admin@ai-family.com"
ADMIN_PASSWORD="admin123"

# CORS
CORS_ORIGIN="http://localhost:5173"
```

### Variable Details

| Variable | Purpose | Default | Required |
|----------|---------|---------|----------|
| `DATABASE_URL` | SQLite database path | `file:./dev.db` | Yes |
| `JWT_SECRET` | Secret for JWT signing | - | Yes |
| `ADMIN_EMAIL` | Default admin email | `admin@ai-family.com` | No |
| `ADMIN_PASSWORD` | Default admin password | `admin123` | No |
| `CORS_ORIGIN` | Allowed CORS origin | `http://localhost:5173` | No |

### Environment Files

| File | Purpose |
|------|---------|
| `.env.example` | Template (committed to git) |
| `.env` | Actual values (git-ignored) |

---

## TypeScript Configuration

### Root tsconfig.json

**Purpose**: Base TypeScript settings for all packages.

**Location**: `/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

### Package tsconfig.json

Each package extends the root config:

**API** (`apps/api/tsconfig.json`):
```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**Dashboard** (`apps/dashboard/tsconfig.json`):
```json
{
  "extends": "../../tsconfig.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## Vite Configuration

**Location**: `apps/dashboard/vite.config.ts`

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'
import path from 'path'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss()
  ],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src')
    }
  },
  server: {
    port: 5173
  }
})
```

**Key Settings**:
- React plugin for JSX support
- Tailwind CSS plugin
- `@/` alias for imports
- Dev server on port 5173

---

## Turborepo Configuration

**Location**: `/turbo.json`

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "format": {},
    "db:push": {
      "cache": false,
      "persistent": true
    },
    "db:studio": {
      "cache": false,
      "persistent": true
    }
  }
}
```

### Task Definitions

| Task | Depends On | Cache | Persistent |
|------|------------|-------|------------|
| `build` | `^build` (dependencies) | Yes | No |
| `dev` | - | No | Yes |
| `lint` | - | Yes | No |
| `format` | - | Yes | No |
| `db:push` | - | No | Yes |
| `db:studio` | - | No | Yes |

**Note**: `^build` means "build all dependencies first"

---

## Package.json Scripts

### Root Scripts

**Location**: `/package.json`

```json
{
  "scripts": {
    "dev": "turbo run dev",
    "dev:api": "turbo run dev --filter=api",
    "dev:dashboard": "turbo run dev --filter=dashboard",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "format": "turbo run format",
    "db:push": "turbo run db:push",
    "db:studio": "turbo run db:studio"
  }
}
```

### API Scripts

**Location**: `apps/api/package.json`

```json
{
  "scripts": {
    "dev": "bun run --watch src/index.ts",
    "build": "tsc",
    "start": "bun run dist/index.js"
  }
}
```

### Dashboard Scripts

**Location**: `apps/dashboard/package.json`

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

### Database Scripts

**Location**: `packages/database/package.json`

```json
{
  "scripts": {
    "db:push": "prisma db push",
    "db:studio": "prisma studio"
  }
}
```

---

## Docker Configuration

### Dockerfile

**Location**: `/Dockerfile`

**Multi-stage Build**:

```dockerfile
# Stage 1: Base
FROM oven/bun:1 AS base
WORKDIR /app

# Stage 2: Dependencies
FROM base AS deps
COPY package.json bun.lockb ./
COPY packages/database/package.json ./packages/database/
COPY packages/shared/package.json ./packages/shared/
COPY apps/api/package.json ./apps/api/
COPY apps/dashboard/package.json ./apps/dashboard/
RUN bun install --frozen-lockfile

# Stage 3: Build
FROM deps AS builder
COPY . .
RUN bun run build

# Stage 4: Production
FROM base AS production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages/database/prisma ./packages/database/prisma
CMD ["bun", "run", "dist/apps/api/index.js"]
```

### docker-compose.yml

**Location**: `/docker-compose.yml`

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=file:/app/data/dev.db
      - JWT_SECRET=${JWT_SECRET}
      - ADMIN_EMAIL=${ADMIN_EMAIL}
      - ADMIN_PASSWORD=${ADMIN_PASSWORD}
      - CORS_ORIGIN=${CORS_ORIGIN}
    volumes:
      - sqlite-data:/app/data

  dashboard:
    build:
      context: .
      dockerfile: Dockerfile.dashboard
    ports:
      - "5173:5173"
    environment:
      - VITE_API_URL=http://localhost:3000

volumes:
  sqlite-data:
```

---

## Prisma Configuration

### Schema

**Location**: `packages/database/prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}
```

### Client Export

**Location**: `packages/database/src/client.ts`

```typescript
import { PrismaClient } from '@prisma/client'

export const prisma = new PrismaClient()
```

---

## CORS Configuration

**Location**: `apps/api/src/index.ts:12-18`

```typescript
app.use(
  cors({
    origin: process.env.CORS_ORIGIN || "http://localhost:5173",
    credentials: true,  // Allow cookies
  })
)
```

---

## JWT Configuration

**Location**: `apps/api/src/index.ts:19-25`

```typescript
app.use(
  jwt({
    name: "jwt",
    secret: process.env.JWT_SECRET || "super-secret-key-change-in-production",
    exp: "7d",  // 7 days expiry
  })
)
```

---

## Provider Configuration

**Location**: `packages/shared/src/index.ts:40-59`

```typescript
export const PROVIDER_CONFIG: Record<Provider, ProxyConfig> = {
  [Provider.ANTHROPIC]: {
    provider: Provider.ANTHROPIC,
    baseUrl: "https://api.anthropic.com",
    authHeader: "x-api-key",
    authPrefix: "Bearer",
  },
  [Provider.OPENAI]: {
    provider: Provider.OPENAI,
    baseUrl: "https://api.openai.com",
    authHeader: "Authorization",
    authPrefix: "Bearer",
  },
  [Provider.MINIMAX]: {
    provider: Provider.MINIMAX,
    baseUrl: "https://api.minimax.chat/v1",
    authHeader: "Authorization",
    authPrefix: "Bearer",
  },
};
```

---

## Ports

| Service | Port | URL |
|---------|------|-----|
| API | 3000 | http://localhost:3000 |
| Dashboard | 5173 | http://localhost:5173 |
| Prisma Studio | 5555 | http://localhost:5555 |

---

## Workspaces

**Location**: `/package.json`

```json
{
  "workspaces": [
    "apps/*",
    "packages/*"
  ]
}
```

**Resolved Packages**:
- `@ai-family/database` → `packages/database`
- `@ai-family/shared` → `packages/shared`

---

## Git Ignore

**Location**: `/.gitignore`

```
# Dependencies
node_modules/

# Build outputs
dist/

# Environment
.env

# Database
*.db

# Turborepo
.turbo/
```

---

## Production Considerations

### Security

1. **Change JWT_SECRET**: Use a strong, random secret
2. **Change default credentials**: Update ADMIN_EMAIL/ADMIN_PASSWORD
3. **Enable HTTPS**: Configure reverse proxy
4. **Set secure cookie**: `secure: true` in production

### Performance

1. **Enable caching**: Use CDN for static files
2. **Database**: Consider PostgreSQL for scale
3. **Connection pooling**: Add Prisma connection pool

### Monitoring

1. **Add logging**: Use structured logging
2. **Health checks**: Add `/health` endpoint
3. **Error tracking**: Integrate Sentry or similar
