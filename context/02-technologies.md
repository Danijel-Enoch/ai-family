# Technologies & Dependencies

## Runtime & Build Tools

### Bun.js (v1.3.5)
- **Role**: JavaScript runtime and package manager
- **Why**: Faster than Node.js, built-in TypeScript support
- **Usage**: 
  - Running API server
  - Package management (bun install, bun run)
  - Workspace management

### Turborepo (v2.3.3)
- **Role**: Monorepo build system
- **Why**: Efficient task orchestration, caching
- **Usage**:
  - Running tasks across packages (`bun run dev` runs both apps)
  - Build orchestration (`turbo.json` defines pipelines)
  - Task dependencies (database must build before API)

### TypeScript (v5.7.2)
- **Role**: Type-safe JavaScript
- **Why**: Catch errors at compile time, better IDE support
- **Usage**: All source files are `.ts`/`.tsx`

## Backend Technologies

### Elysia.js
- **Role**: Web framework for Bun
- **Why**: Fast, TypeScript-first, minimal overhead
- **Key Features Used**:
  - Route definition with type inference
  - Middleware chain (CORS, JWT, cookie)
  - Request validation with TypeBox (`t.Object`)
  - Plugin system (`.use()`)

```typescript
// Example pattern
new Elysia()
  .use(cors())
  .use(jwt({ secret: "..." }))
  .derive(({ cookie }) => { /* custom context */ })
  .get("/route", handler)
  .listen(3000)
```

### @elysiajs/cors
- **Role**: CORS middleware
- **Configuration**:
  - `origin`: Configured via CORS_ORIGIN env
  - `credentials: true`: Allow cookies

### @elysiajs/jwt
- **Role**: JWT authentication
- **Configuration**:
  - `secret`: From JWT_SECRET env
  - `exp: "7d"`: 7-day token expiry

### @elysiajs/cookie
- **Role**: Cookie parsing and setting
- **Usage**: httpOnly auth cookies for sessions

### Prisma (v6.2.1)
- **Role**: ORM for database access
- **Why**: Type-safe queries, migrations, relations
- **Database**: SQLite (via `prisma/client-js` generator)

```typescript
// Example queries
prisma.user.findUnique({ where: { email } })
prisma.apiKey.create({ data: { ... } })
prisma.usageLog.groupBy({ by: ["apiKeyId"], ... })
```

### Zod (v3.24.1)
- **Role**: Schema validation
- **Usage**: Input validation (though Elysia uses TypeBox internally)

## Frontend Technologies

### React (v18.3.1)
- **Role**: UI framework
- **Key Features Used**:
  - Functional components with hooks
  - Context API for auth state
  - useEffect for data fetching

### React Router DOM (v7.1.1)
- **Role**: Client-side routing
- **Usage**:
  - `BrowserRouter` for routing
  - `Routes`/`Route` for route definitions
  - `Link` for navigation
  - `useLocation` for active route detection

### Vite (v6.0.7)
- **Role**: Frontend build tool
- **Why**: Fast HMR, optimized builds
- **Configuration**:
  - React plugin (`@vitejs/plugin-react`)
  - Path aliases (`@/` → `src/`)
  - Tailwind CSS plugin

### Tailwind CSS (v4.2.1)
- **Role**: Utility-first CSS framework
- **Why**: Rapid UI development, no custom CSS needed
- **Features Used**:
  - Utility classes (`flex`, `gap-4`, `dark:bg-slate-900`)
  - Dark mode (`dark:` prefix)
  - Responsive design (`md:`, `lg:` prefixes)

### Recharts (v2.15.0)
- **Role**: Charting library
- **Usage**: (Available but simple custom charts used instead)
- **Note**: Project has custom SimpleLineChart/SimpleBarChart components

### Lucide React (v0.469.0)
- **Role**: Icon library
- **Usage**: SVG icons for UI

### clsx + tailwind-merge
- **Role**: Class name utilities
- **Usage**: `cn()` function to merge Tailwind classes

```typescript
// lib/utils.ts
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

## Database

### SQLite
- **Role**: Embedded SQL database
- **Why**: Zero-config, file-based, sufficient for this use case
- **File**: `packages/database/prisma/dev.db`
- **Migrations**: Managed by Prisma

## Containerization

### Docker
- **Role**: Container runtime
- **Dockerfile**: Multi-stage build
  - Base: `oven/bun` image
  - Deps: Install dependencies
  - Builder: Build TypeScript
  - Production: Minimal image with compiled code

### Docker Compose
- **Services**:
  - `api`: Port 3000, SQLite volume mount
  - `dashboard`: Port 5173, environment config

## Development Tools

### TypeScript Configurations

**Root (`tsconfig.json`)**:
- Base settings for all packages
- Module: ESNext
- Target: ES2020
- Strict mode enabled

**Package-specific**:
- Extend root config
- Custom include/exclude paths

## Dependency Graph

```
Root (turbo, typescript)
│
├── apps/api
│   ├── elysia (framework)
│   ├── @elysiajs/* (middleware)
│   ├── @ai-family/database → packages/database
│   ├── @ai-family/shared → packages/shared
│   └── zod (validation)
│
├── apps/dashboard
│   ├── react (UI)
│   ├── react-router-dom (routing)
│   ├── tailwindcss (styling)
│   ├── vite (build)
│   ├── recharts (charts)
│   └── lucide-react (icons)
│
├── packages/database
│   ├── @prisma/client (ORM)
│   └── prisma (CLI)
│
└── packages/shared
    └── (no external dependencies)
```

## Version Matrix

| Package | Version |
|---------|---------|
| bun | 1.3.5 |
| turbo | 2.3.3 |
| typescript | 5.7.2 |
| elysia | latest |
| prisma | 6.2.1 |
| react | 18.3.1 |
| vite | 6.0.7 |
| tailwindcss | 4.2.1 |
| react-router-dom | 7.1.1 |

## Package Scripts

### Root Scripts
```bash
bun run dev          # Start all apps in dev mode
bun run dev:api      # Start API only
bun run dev:dashboard # Start dashboard only
bun run build        # Build all packages
bun run db:push      # Push schema to database
bun run db:studio    # Open Prisma Studio
```

### API Scripts
```bash
bun run dev     # Watch mode with Bun
bun run build   # Compile TypeScript
bun run start   # Production run
```

### Dashboard Scripts
```bash
bun run dev     # Start Vite dev server
bun run build   # TypeScript check + Vite build
bun run preview # Preview production build
```

## Why These Technologies?

| Requirement | Technology | Reason |
|-------------|------------|--------|
| Fast runtime | Bun | Faster than Node, native TypeScript |
| Type safety | TypeScript | Catch errors early |
| Monorepo | Turborepo | Efficient builds, task orchestration |
| API framework | Elysia.js | Bun-native, fast, type-safe |
| Database | SQLite + Prisma | Simple setup, type-safe queries |
| Frontend | React + Vite | Modern, fast development |
| Styling | Tailwind CSS | Rapid UI development |
| Routing | React Router | De facto standard for React |
