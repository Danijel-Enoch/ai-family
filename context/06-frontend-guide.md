# Frontend Guide

## Overview

The frontend is a React SPA built with Vite, using Tailwind CSS for styling and React Router for navigation. It provides a dashboard for managing proxy keys and viewing usage statistics.

---

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.3.1 | UI framework |
| React Router DOM | 7.1.1 | Client-side routing |
| Vite | 6.0.7 | Build tool |
| Tailwind CSS | 4.2.1 | Styling |
| Recharts | 2.15.0 | Charts (available) |
| Lucide React | 0.469.0 | Icons |
| clsx + tailwind-merge | latest | Class utilities |

---

## Application Structure

```
apps/dashboard/
├── index.html              # HTML entry point
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript config
├── vite.config.ts          # Vite configuration
└── src/
    ├── main.tsx            # React entry point
    ├── App.tsx             # Main app component
    ├── pages/              # Page components
    ├── components/         # Reusable components
    └── lib/                # Utilities
```

---

## Entry Points

### main.tsx

**Purpose**: React application bootstrap.

```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.tsx'
import './index.css'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

**Key Points**:
- Renders in StrictMode for development checks
- Imports global CSS (Tailwind)
- Mounts to `#root` element in index.html

---

### App.tsx

**Purpose**: Root component with routing, auth, and API client.

**Code Location**: `apps/dashboard/src/App.tsx`

**Structure**:
1. **AuthContext** (line 24): Global authentication state
2. **API Client** (line 32-115): Centralized API requests
3. **Type Definitions** (line 117-179): TypeScript interfaces
4. **App Component** (line 181-224): Route configuration

---

## State Management

### AuthContext

**Purpose**: Manage authentication state across the app.

```tsx
interface AuthContextType {
  user: User | null
  login: (email: string, password: string) => Promise<void>
  logout: () => void
  isLoading: boolean
}

const AuthContext = createContext<AuthContextType | null>(null)

export const useAuth = () => {
  const context = useContext(AuthContext)
  if (!context) throw new Error('useAuth must be used within AuthProvider')
  return context
}
```

**Usage**:
```tsx
const { user, logout } = useAuth()
```

---

## API Client

**Purpose**: Centralized HTTP client for backend communication.

**Base URL**: `http://localhost:3000`

**Methods**:

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `login(email, password)` | POST /auth/login | Authenticate user |
| `logout()` | POST /auth/logout | Clear session |
| `getConfigs()` | GET /admin/configs | List provider configs |
| `createConfig(data)` | POST /admin/configs | Create provider config |
| `updateConfig(id, data)` | PATCH /admin/configs/:id | Update provider config |
| `deleteConfig(id)` | DELETE /admin/configs/:id | Delete provider config |
| `getKeys()` | GET /admin/keys | List proxy keys |
| `createKey(data)` | POST /admin/keys | Create proxy key |
| `updateKey(id, data)` | PATCH /admin/keys/:id | Update proxy key |
| `deleteKey(id)` | DELETE /admin/keys/:id | Delete proxy key |
| `pauseKey(id)` | POST /admin/keys/:id/pause | Pause key |
| `resumeKey(id)` | POST /admin/keys/:id/resume | Resume key |
| `revokeKey(id)` | POST /admin/keys/:id/revoke | Revoke key |
| `getUsage(params?)` | GET /admin/usage | Get usage logs |
| `getStats()` | GET /admin/stats | Get statistics |

**Implementation**:
```tsx
export const api = {
  baseUrl: 'http://localhost:3000',
  
  async request<T>(endpoint: string, options: RequestInit = {}): Promise<T> {
    const res = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      credentials: 'include',  // Include cookies
      headers: {
        'Content-Type': 'application/json',
        ...options.headers,
      },
    })
    if (res.status === 401) {
      localStorage.removeItem('token')
      window.location.href = '/login'
    }
    return res.json()
  },
  // ... methods
}
```

---

## Pages

### Login.tsx

**Purpose**: User authentication page.

**Location**: `apps/dashboard/src/pages/Login.tsx`

**Features**:
- Email/password form
- Calls `api.login()` on submit
- Redirects to dashboard on success
- Error display for failed login

---

### Dashboard.tsx

**Purpose**: Main dashboard with statistics.

**Location**: `apps/dashboard/src/pages/Dashboard.tsx`

**Features**:
- Fetches stats and usage on mount
- Displays:
  - Total keys (active/total)
  - Total requests
  - Total tokens
  - Usage by day chart
  - Usage by provider chart
  - Usage by API key chart

**Custom Charts**:
- `SimpleLineChart`: Bar chart for time-series data
- `SimpleBarChart`: Horizontal bar chart for comparisons

---

### ApiKeys.tsx

**Purpose**: Proxy key management.

**Location**: `apps/dashboard/src/pages/ApiKeys.tsx`

**Features**:
- List all proxy keys
- Create new key modal
- Key actions:
  - Pause/Resume
  - Revoke
  - Delete
- Copy key to clipboard
- View usage count per key

---

### ProviderConfigs.tsx

**Purpose**: Provider configuration management.

**Location**: `apps/dashboard/src/pages/ProviderConfigs.tsx`

**Features**:
- List provider configs
- Create new config modal
- Show associated proxy keys count
- Toggle active status
- Delete config

---

### Usage.tsx

**Purpose**: Usage log viewer.

**Location**: `apps/dashboard/src/pages/Usage.tsx`

**Features**:
- Filter by:
  - Date range
  - API key
- Usage log table with:
  - Key name
  - Provider
  - Endpoint
  - Tokens used
  - Latency
  - Status code
  - Timestamp

---

## Components

### Layout.tsx

**Purpose**: Main layout wrapper with navigation.

**Location**: `apps/dashboard/src/components/Layout.tsx`

**Structure**:
```
┌─────────────────────────────────────────┐
│ Header                                  │
│ ┌─────────────────────────────────────┐ │
│ │ Logo  │ Nav Links │ Theme │ Logout │ │
│ └─────────────────────────────────────┘ │
├─────────────────────────────────────────┤
│ Main Content                            │
│ ┌─────────────────────────────────────┐ │
│ │                                     │ │
│ │  <Outlet /> (child routes)          │ │
│ │                                     │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**Navigation Items**:
- Dashboard (/)
- Providers (/configs)
- Proxy Keys (/keys)
- Usage (/usage)

---

### UI Components

**Location**: `apps/dashboard/src/components/ui/`

#### Button

**Variants**:
- `default`: Primary button (bg-blue-600)
- `outline`: Outlined button
- `ghost`: Transparent button

**Sizes**:
- `default`: Standard padding
- `sm`: Small padding
- `icon`: Square for icons

**Usage**:
```tsx
<Button variant="outline" size="sm">Click me</Button>
```

#### Card

**Components**:
- `Card`: Container
- `CardHeader`: Header section
- `CardTitle`: Title text
- `CardDescription`: Subtitle text
- `CardContent`: Main content

**Usage**:
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content here</CardContent>
</Card>
```

#### Input

**Usage**:
```tsx
<Input 
  type="text" 
  placeholder="Enter value" 
  value={value} 
  onChange={(e) => setValue(e.target.value)} 
/>
```

---

## Utilities

### lib/utils.ts

**Purpose**: Utility functions.

```tsx
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

**Usage**: Merge Tailwind classes safely
```tsx
<div className={cn('p-4', isActive && 'bg-blue-500', className)}>
```

---

### lib/theme.tsx

**Purpose**: Dark/light mode provider.

**Features**:
- Persists preference in localStorage
- Detects system preference
- Provides `toggleTheme` function

**Usage**:
```tsx
const { theme, toggleTheme } = useTheme()
// theme: 'light' | 'dark'
```

---

## Routing

**Configuration**: `apps/dashboard/src/App.tsx:205-217`

```tsx
<BrowserRouter>
  <Routes>
    <Route path="/login" element={user ? <Navigate to="/" /> : <Login />} />
    <Route path="/" element={user ? <Layout /> : <Navigate to="/login" />}>
      <Route index element={<Dashboard />} />
      <Route path="configs" element={<ProviderConfigs />} />
      <Route path="keys" element={<ApiKeys />} />
      <Route path="usage" element={<Usage />} />
    </Route>
  </Routes>
</BrowserRouter>
```

**Protected Routes**: Layout is only accessible when `user` exists, otherwise redirects to login.

---

## Styling

### Tailwind CSS

**Configuration**: Tailwind v4 with Vite plugin

**Dark Mode**:
- Uses `class` strategy
- Dark classes: `dark:bg-slate-900`
- Toggled by ThemeProvider

**Common Patterns**:
```tsx
// Card styling
<div className="bg-white dark:bg-slate-900 border dark:border-slate-800">

// Text styling
<span className="text-slate-600 dark:text-slate-400">

// Button styling
<button className="bg-blue-600 hover:bg-blue-700 text-white">
```

---

## Type Definitions

### API Response Types

```tsx
export interface ProviderConfig {
  id: string
  name: string
  provider: 'ANTHROPIC' | 'OPENAI' | 'MINIMAX'
  apiKey?: string
  isActive: boolean
  userId: string
  _count: { proxyKeys: number }
  createdAt: string
}

export interface ApiKey {
  id: string
  key: string
  name: string
  provider: 'ANTHROPIC' | 'OPENAI' | 'MINIMAX'
  isActive: boolean
  rateLimit: number
  userId: string
  user: { id: string; email: string }
  providerConfig?: { id: string; name: string; provider: string }
  _count: { usages: number }
  createdAt: string
  revokedAt: string | null
}

export interface UsageLog {
  id: string
  apiKeyId: string
  apiKey: { id: string; name: string; provider: string }
  provider: string
  endpoint: string
  tokensUsed: number
  latencyMs: number
  statusCode: number
  createdAt: string
}

export interface Stats {
  totalKeys: number
  activeKeys: number
  totalRequests: number
  totalTokens: number
}
```

---

## Development Commands

```bash
# Start dev server
bun run dev

# Build for production
bun run build

# Preview production build
bun run preview
```

---

## Build Output

**Directory**: `apps/dashboard/dist/`

**Contents**:
- `index.html`: Entry HTML
- `assets/`: JS and CSS bundles
- Hashed filenames for cache busting

---

## Environment Configuration

The API base URL is hardcoded in `App.tsx`:
```tsx
baseUrl: 'http://localhost:3000'
```

For production, this should be configurable via environment variables.

---

## Future Improvements

1. **Environment Variables**: Use Vite env vars for API URL
2. **Form Validation**: Add proper form validation
3. **Error Boundaries**: Catch rendering errors
4. **Loading States**: Better loading indicators
5. **Pagination**: For usage logs
6. **Real-time Updates**: WebSocket for live usage
7. **Testing**: Add component tests
