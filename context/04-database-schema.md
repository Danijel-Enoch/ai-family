# Database Schema

## Overview

The database uses **SQLite** with **Prisma ORM** for type-safe data access. The schema is defined in `packages/database/prisma/schema.prisma`.

## Entity Relationship Diagram

```
┌──────────────────┐
│      User        │
├──────────────────┤
│ id (PK)          │──┐
│ email (unique)   │  │
│ password         │  │
│ role             │  │
│ createdAt        │  │
│ updatedAt        │  │
└──────────────────┘  │
                      │
                      │ 1:N
                      │
┌──────────────────┐  │  ┌──────────────────┐
│ ProviderConfig   │  │  │     ApiKey       │
├──────────────────┤  │  ├──────────────────┤
│ id (PK)          │  │  │ id (PK)          │
│ name             │  │  │ key (unique)     │
│ provider         │  │  │ name             │
│ apiKey           │  │  │ provider         │
│ isActive         │  │  │ isActive         │
│ userId (FK)──────│──┘  │ rateLimit        │
│ createdAt        │     │ userId (FK)──────│──┐
│ updatedAt        │     │ providerConfigId │  │
└──────────────────┘     │   (FK)           │  │
         │               │ createdAt        │  │
         │               │ updatedAt        │  │
         │ 1:N           │ revokedAt        │  │
         │               └──────────────────┘  │
         │                      │              │
         │                      │ 1:N         │
         ▼                      ▼              │
                ┌──────────────────┐           │
                │    UsageLog      │           │
                ├──────────────────┤           │
                │ id (PK)          │           │
                │ apiKeyId (FK)────│───────────┘
                │ provider         │
                │ endpoint         │
                │ tokensUsed       │
                │ latencyMs        │
                │ statusCode       │
                │ createdAt        │
                └──────────────────┘
```

## Models

### User

**Purpose**: Store user accounts with role-based access.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | String | @id @default(uuid()) | Unique identifier |
| email | String | @unique | User email address |
| password | String | - | Plain text password (should be hashed) |
| role | Role | @default(USER) | User role (ADMIN/USER) |
| createdAt | DateTime | @default(now()) | Creation timestamp |
| updatedAt | DateTime | @updatedAt | Last update timestamp |

**Relations**:
- `apiKeys`: ApiKey[] (one-to-many)
- `providerConfigs`: ProviderConfig[] (one-to-many)

**Code Location**: `packages/database/prisma/schema.prisma:10-19`

---

### ProviderConfig

**Purpose**: Store real AI provider API keys securely.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | String | @id @default(uuid()) | Unique identifier |
| name | String | - | Display name for this config |
| provider | Provider | - | AI provider (ANTHROPIC/OPENAI/MINIMAX) |
| apiKey | String | - | Real API key from provider |
| isActive | Boolean | @default(true) | Whether this config is active |
| userId | String | - | Owner user ID |
| createdAt | DateTime | @default(now()) | Creation timestamp |
| updatedAt | DateTime | @updatedAt | Last update timestamp |

**Relations**:
- `user`: User (many-to-one, onDelete: Cascade)
- `proxyKeys`: ApiKey[] (one-to-many)

**Code Location**: `packages/database/prisma/schema.prisma:21-32`

---

### ApiKey

**Purpose**: Proxy keys that users share with friends/family.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | String | @id @default(uuid()) | Unique identifier |
| key | String | @unique | Proxy key (format: ak_xxxxx) |
| name | String | - | Display name for this key |
| provider | Provider | - | AI provider this key accesses |
| isActive | Boolean | @default(true) | Whether key is usable |
| rateLimit | Int | @default(60) | Requests per minute limit |
| userId | String | - | Owner user ID |
| providerConfigId | String? | - | Linked provider config ID |
| createdAt | DateTime | @default(now()) | Creation timestamp |
| updatedAt | DateTime | @updatedAt | Last update timestamp |
| revokedAt | DateTime? | - | When key was revoked (null if active) |

**Relations**:
- `user`: User (many-to-one, onDelete: Cascade)
- `providerConfig`: ProviderConfig? (many-to-one, onDelete: SetNull)
- `usages`: UsageLog[] (one-to-many)

**Code Location**: `packages/database/prisma/schema.prisma:34-49`

**Key Generation**: `apps/api/src/routes/admin.ts:5-7`
```typescript
function generateApiKey(): string {
  return `ak_${crypto.randomUUID().replace(/-/g, "")}`;
}
```

---

### UsageLog

**Purpose**: Track API usage for each proxy key.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | String | @id @default(uuid()) | Unique identifier |
| apiKeyId | String | - | Proxy key ID |
| provider | Provider | - | AI provider used |
| endpoint | String | - | API endpoint called |
| tokensUsed | Int | @default(0) | Total tokens consumed |
| latencyMs | Int | @default(0) | Request latency in milliseconds |
| statusCode | Int | - | HTTP response status code |
| createdAt | DateTime | @default(now()) | Request timestamp |

**Relations**:
- `apiKey`: ApiKey (many-to-one, onDelete: Cascade)

**Code Location**: `packages/database/prisma/schema.prisma:51-61`

---

## Enums

### Role

**Values**: `ADMIN` | `USER`

**Usage**:
- ADMIN: Full access to all features, can manage configs and keys
- USER: (Future) Limited access, view own usage only

**Code Location**: `packages/database/prisma/schema.prisma:63-66`

---

### Provider

**Values**: `ANTHROPIC` | `OPENAI` | `MINIMAX`

**Usage**: Identifies which AI provider an API key or config belongs to.

**Code Location**: `packages/database/prisma/schema.prisma:68-72`

**Shared Export**: `packages/shared/src/index.ts:6-10`

---

## Provider Configuration Constants

Defined in `packages/shared/src/index.ts:40-59`:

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

## Indexes & Constraints

### Unique Constraints
- `User.email`: Ensures no duplicate emails
- `ApiKey.key`: Ensures no duplicate proxy keys

### Cascade Deletes
- When a User is deleted:
  - All related ProviderConfig records are deleted
  - All related ApiKey records are deleted
  
- When a ProviderConfig is deleted:
  - Related ApiKey records have `providerConfigId` set to NULL (not deleted)
  - This preserves usage history

- When an ApiKey is deleted:
  - All related UsageLog records are deleted

---

## Common Queries

### Get User with API Keys
```typescript
prisma.user.findUnique({
  where: { id },
  include: { 
    apiKeys: { 
      include: { providerConfig: true } 
    } 
  }
});
```

### Get Active Keys with Usage Count
```typescript
prisma.apiKey.findMany({
  where: { isActive: true },
  include: {
    _count: { select: { usages: true } }
  }
});
```

### Usage Stats by Key
```typescript
prisma.usageLog.groupBy({
  by: ["apiKeyId"],
  _count: { id: true },
  _sum: { tokensUsed: true },
});
```

### Usage in Date Range
```typescript
prisma.usageLog.findMany({
  where: {
    createdAt: {
      gte: new Date(startDate),
      lte: new Date(endDate)
    }
  }
});
```

---

## Migrations

### Apply Schema Changes
```bash
bun run db:push
```

This command pushes the Prisma schema to the database without creating migration files. For production, consider using `prisma migrate dev` for proper migrations.

### View Database
```bash
bun run db:studio
```

Opens Prisma Studio at `https://localhost:5555` for visual database inspection.

---

## Database File

- **Location**: `packages/database/prisma/dev.db`
- **Type**: SQLite
- **Connection**: `file:./dev.db` (configured via `DATABASE_URL` env var)

---

## TypeScript Interfaces

### CreateApiKeyInput
`packages/shared/src/index.ts:12-17`
```typescript
export interface CreateApiKeyInput {
  name: string;
  provider: Provider;
  rateLimit?: number;
  userId?: string;
}
```

### UpdateApiKeyInput
`packages/shared/src/index.ts:19-23`
```typescript
export interface UpdateApiKeyInput {
  name?: string;
  isActive?: boolean;
  rateLimit?: number;
}
```

### UsageStats
`packages/shared/src/index.ts:25-31`
```typescript
export interface UsageStats {
  totalRequests: number;
  totalTokens: number;
  avgLatencyMs: number;
  requestsByProvider: Record<Provider, number>;
  requestsByDay: { date: string; count: number }[];
}
```

---

## Future Considerations

1. **Password Hashing**: Currently stores plain text passwords. Should use bcrypt/argon2.

2. **Soft Deletes**: Consider adding `deletedAt` fields for audit trails.

3. **Indexes**: Add indexes on frequently queried fields:
   - `UsageLog.createdAt`
   - `ApiKey.provider`
   - `UsageLog.provider`

4. **Token Details**: Consider storing input/output tokens separately in UsageLog.

5. **Rate Limiting**: Add `RateLimitLog` table for per-minute tracking.
