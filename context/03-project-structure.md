# Project Structure

## Root Directory Layout

```
ai-family/
├── apps/                    # Application packages
│   ├── api/                 # Backend API server
│   └── dashboard/           # Frontend React app
├── packages/                # Shared packages
│   ├── database/            # Prisma ORM layer
│   └── shared/              # Shared types/constants
├── context/                 # Knowledge base (this folder)
├── docker-compose.yml       # Docker orchestration
├── Dockerfile               # Multi-stage build
├── package.json             # Root workspace config
├── turbo.json               # Turborepo config
├── tsconfig.json            # Base TypeScript config
├── .env.example             # Environment template
├── .gitignore               # Git ignore patterns
└── README.md                # Project documentation
```

## Apps Directory

### `/apps/api/` - Backend Server

```
apps/api/
├── src/
│   ├── index.ts             # Server entry point
│   │                        # - Elysia app setup
│   │                        # - Middleware chain
│   │                        # - Route mounting
│   │                        # - Server listen
│   │
│   └── routes/
│       ├── auth.ts          # Authentication routes
│       │                    # - POST /auth/login
│       │                    # - POST /auth/logout
│       │                    # - GET /auth/me
│       │
│       ├── admin.ts         # Admin management routes
│       │                    # - Provider configs CRUD
│       │                    # - API keys CRUD
│       │                    # - Usage logs
│       │                    # - Statistics
│       │
│       └── proxy.ts         # Proxy routes
│                            # - POST /proxy/openai/chat
│                            # - POST /proxy/anthropic/messages
│                            # - POST /proxy/minimax/chat
│
├── package.json             # API dependencies
├── tsconfig.json            # API TypeScript config
└── dist/                    # Compiled output (generated)
```

**Key Files**:

1. **`src/index.ts`** (69 lines):
   - Creates Elysia application
   - Configures middleware (CORS, JWT, cookie)
   - Derives user from JWT cookie
   - Derives apiKeyData from x-api-key header
   - Mounts route modules
   - Starts server on port 3000

2. **`src/routes/auth.ts`** (64 lines):
   - Admin auto-creation on startup
   - Login endpoint with JWT generation
   - Logout with cookie deletion
   - Current user endpoint

3. **`src/routes/admin.ts`** (261 lines):
   - All CRUD operations for configs/keys
   - Usage statistics endpoints
   - Key management (pause/resume/revoke)

4. **`src/routes/proxy.ts`** (163 lines):
   - OpenAI chat completions proxy
   - Anthropic messages proxy
   - MiniMax chat proxy
   - Token counting and usage logging

### `/apps/dashboard/` - Frontend Application

```
apps/dashboard/
├── src/
│   ├── main.tsx             # React entry point
│   │                        # - Renders App component
│   │                        # - Imports global CSS
│   │
│   ├── App.tsx              # Main application component
│   │                        # - Auth context provider
│   │                        # - API client
│   │                        # - Route definitions
│   │                        # - Type definitions
│   │
│   ├── pages/
│   │   ├── Login.tsx        # Login page
│   │   ├── Dashboard.tsx    # Main dashboard with stats
│   │   ├── ApiKeys.tsx      # Proxy key management
│   │   ├── ProviderConfigs.tsx # Provider config management
│   │   └── Usage.tsx        # Usage logs viewer
│   │
│   ├── components/
│   │   ├── Layout.tsx       # Main layout wrapper
│   │   │                    # - Header with nav
│   │   │                    # - Theme toggle
│   │   │                    # - Logout button
│   │   │
│   │   └── ui/              # Reusable UI components
│   │       ├── button.tsx   # Button component
│   │       ├── card.tsx     # Card component
│   │       └── input.tsx    # Input component
│   │
│   └── lib/
│       ├── utils.ts         # Utility functions
│       │                    # - cn() for class merging
│       │
│       └── theme.tsx        # Theme provider
│                            # - Dark/light mode
│                            # - localStorage persistence
│
├── index.html               # HTML template
├── package.json             # Dashboard dependencies
├── tsconfig.json            # TypeScript config
├── vite.config.ts           # Vite build config
└── dist/                    # Build output (generated)
```

**Key Files**:

1. **`src/App.tsx`** (224 lines):
   - AuthContext for global auth state
   - API client with all endpoints
   - Type definitions for API responses
   - Route configuration

2. **`src/pages/Dashboard.tsx`** (184 lines):
   - Stats display (keys, requests, tokens)
   - Custom chart components
   - Usage by day/provider/key visualization

3. **`src/components/Layout.tsx`** (78 lines):
   - Navigation bar
   - Theme toggle
   - Route links
   - Sign out button

## Packages Directory

### `/packages/database/` - Database Layer

```
packages/database/
├── prisma/
│   ├── schema.prisma        # Database schema
│   │                        # - Models: User, ProviderConfig, ApiKey, UsageLog
│   │                        # - Enums: Role, Provider
│   │
│   └── dev.db               # SQLite database file
│
├── src/
│   ├── client.ts            # Prisma client instance
│   └── index.ts             # Package exports
│
├── package.json             # Package config
└── tsconfig.json            # TypeScript config
```

**Key Files**:

1. **`prisma/schema.prisma`** (72 lines):
   - User model with role
   - ProviderConfig for storing real API keys
   - ApiKey for proxy keys
   - UsageLog for tracking
   - Relations and cascading deletes

2. **`src/client.ts`**:
   - Creates and exports PrismaClient instance
   - Used by API routes for all database operations

### `/packages/shared/` - Shared Types

```
packages/shared/
├── src/
│   └── index.ts             # All exports
│                            # - Role enum
│                            # - Provider enum
│                            # - Input interfaces
│                            # - PROVIDER_CONFIG
│
├── package.json
└── tsconfig.json
```

**Key Exports**:

1. **Enums**:
   - `Role`: ADMIN, USER
   - `Provider`: ANTHROPIC, OPENAI, MINIMAX

2. **Interfaces**:
   - `CreateApiKeyInput`
   - `UpdateApiKeyInput`
   - `UsageStats`
   - `ProxyConfig`

3. **Constants**:
   - `PROVIDER_CONFIG`: Base URLs and auth headers for each provider

## Configuration Files

### Root Level

| File | Purpose |
|------|---------|
| `package.json` | Workspace definition, shared scripts |
| `turbo.json` | Task pipelines, caching rules |
| `tsconfig.json` | Base TypeScript settings |
| `docker-compose.yml` | Multi-container setup |
| `Dockerfile` | Multi-stage build definition |
| `.env.example` | Environment variable template |

### App Level

| File | Location | Purpose |
|------|----------|---------|
| `package.json` | apps/api/ | API dependencies, scripts |
| `tsconfig.json` | apps/api/ | API TypeScript config |
| `package.json` | apps/dashboard/ | Dashboard dependencies, scripts |
| `tsconfig.json` | apps/dashboard/ | Dashboard TypeScript config |
| `vite.config.ts` | apps/dashboard/ | Vite build configuration |

## Import Paths

### Workspace Imports
```typescript
// From @ai-family/database
import { prisma } from "@ai-family/database"

// From @ai-family/shared
import { Role, Provider, PROVIDER_CONFIG } from "@ai-family/shared"
```

### Path Aliases (Dashboard)
```typescript
// @/ maps to src/
import { Button } from '@/components/ui/button'
import { api } from '@/App'
import { useTheme } from '@/lib/theme'
```

## File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `Layout.tsx`, `Dashboard.tsx` |
| Routes | camelCase | `auth.ts`, `proxy.ts`, `admin.ts` |
| Utilities | camelCase | `utils.ts`, `theme.tsx` |
| Config | lowercase | `tsconfig.json`, `vite.config.ts` |
| Database | snake_case | `schema.prisma`, `dev.db` |

## Generated/Build Directories

| Directory | Generated By | Contains |
|-----------|--------------|----------|
| `node_modules/` | bun install | Dependencies |
| `dist/` | TypeScript/Vite | Compiled code |
| `prisma/dev.db` | Prisma | SQLite database |
| `.turbo/` | Turborepo | Build cache |

## Ignore Patterns (`.gitignore`)

```
node_modules/
dist/
.env
*.db
.turbo/
```
