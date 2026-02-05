# Architecture

## Overview

This is an AI-powered writing application built with Next.js 15, React 19, and TypeScript. It provides a three-panel editor interface (document navigation, markdown editor, AI chat) with multi-LLM support, document management, versioning, and an optional Electron desktop wrapper.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router, Turbopack) |
| UI | React 19, Tailwind CSS 4, shadcn/ui (Radix UI) |
| State | Zustand 5, React Query 5 |
| API | tRPC 11 (type-safe RPC) |
| Auth | NextAuth 5 (GitHub, Google OAuth) |
| Editor | Monaco Editor |
| LLM | OpenAI, Anthropic, Google Gemini, OpenRouter, Groq |
| MCP | @modelcontextprotocol/sdk, Smithery SDK |
| Background Jobs | Inngest |
| Desktop | Electron |
| Testing | Jest 29, React Testing Library |

## Directory Structure

```
src/
├── app/                    # Next.js App Router (pages + API routes)
├── components/             # React components (~100 files)
│   ├── ui/                 # shadcn/ui primitives (button, dialog, card, etc.)
│   ├── auth/               # Authentication components
│   ├── settings/           # Settings panel
│   ├── schema-form/        # Dynamic form generation
│   └── magicui/            # Custom animated components
├── lib/                    # Core services and state
├── server/                 # Backend logic (tRPC routers)
├── hooks/                  # Custom React hooks
├── contexts/               # React Context providers
├── config/                 # App configuration
├── domain/                 # Domain models
├── types/                  # Shared TypeScript types
├── utils/                  # Utility functions
└── __tests__/              # Test suites

electron/                   # Electron main/preload scripts
vault/                      # Document storage (markdown files)
templates/                  # Prompt templates
scripts/                    # Build/utility scripts
```

## Application Layout

The main interface is a resizable three-panel layout:

```
┌──────────────┬─────────────────────┬──────────────┐
│  Left Panel  │   Center Panel      │  Right Panel │
│              │                     │              │
│  Document    │   Markdown Editor   │   AI Chat    │
│  Navigation  │   (Monaco)          │              │
│              │                     │   AI         │
│  Folder Tree │   Document Content  │   Composer   │
│  Doc List    │   Preview/Edit      │              │
│  Search      │                     │   Role       │
│              │                     │   Switcher   │
└──────────────┴─────────────────────┴──────────────┘
```

Panels are togglable via keyboard shortcuts (`Ctrl+B` left, `Ctrl+J` right).

## Pages & Routing

| Route | Purpose |
|---|---|
| `/` | Main editor (three-panel layout) |
| `/chat` | Standalone chat interface |
| `/documents` | Document management |
| `/history` | Version history browser |
| `/settings` | Application settings |
| `/admin` | Admin dashboard |
| `/protected/*` | Auth-gated routes |
| `/test-templates` | Template testing |

## API Layer

### tRPC Routers (`src/server/`)

Type-safe API endpoints accessed via `@tanstack/react-query`:

| Router | Responsibility |
|---|---|
| `llmRouter` | LLM text generation, streaming, model listing |
| `documentRouter` | Document CRUD, versioning |
| `templateRouter` | Template operations |
| `aiRolesRouter` | AI persona management |
| `kvCacheRouter` | Key-value cache operations |
| `jsxVmRouter` | JSX execution sandbox |
| `foldersRouter` | Folder management |
| `backlinksRouter` | Document link analysis |
| `patternsRouter` | Writing pattern detection |
| `adminRouter` | Admin operations |
| `configRouter` | Runtime configuration |

### REST API Routes (`src/app/api/`)

- `/api/documents/*` — Document CRUD
- `/api/templates/*` — Template list, save, process, preview
- `/api/ai-roles/*` — AI role configuration
- `/api/auth/[...nextauth]` — OAuth callbacks
- `/api/backlinks/` — Backlink analysis
- `/api/config/` — Configuration
- `/api/history/` — Document history
- `/api/sessions/` — Session management
- `/api/initialize/` — App bootstrap

## State Management

### Zustand Stores (`src/lib/`)

| Store | Contents |
|---|---|
| `store.ts` | Main store: documents, folders, compositions, annotations, versions, search/filter, selections |
| `session-store.ts` | User session state |
| `trpc-template-store.ts` | Template state |
| `trpc-config-store.ts` | Configuration state |
| `trpc-kv-cache-store.ts` | Key-value cache |
| `trpc-ai-roles-store.ts` | AI roles state |

Stores use Zustand's `persist` middleware for localStorage persistence and lodash `debounce` for batched server sync.

### React Context

- `ComparisonModeContext` — Document diff/comparison state

## Key Components

| Component | File | Purpose |
|---|---|---|
| DocumentNavigation | `document-navigation.tsx` | Folder tree, document list, file operations |
| MarkdownEditor | `markdown-editor.tsx` | Monaco-based markdown editing |
| AIChat | `ai-chat.tsx` | Chat with streaming, branching, context docs |
| AIComposer | `ai-composer.tsx` | AI writing assistant |
| DirectoryView | `directory-view.tsx` | File system browser |
| Compositions | `compositions.tsx` | Multi-document project management |
| HistoryViewer | `history-viewer.tsx` | Version history with diff view |
| LLMDialog | `llm-dialog.tsx` | Model selector and configuration |
| AIRoleEditor | `ai-role-editor.tsx` | AI persona customization |
| AIRoleSwitcher | `ai-role-switcher.tsx` | Active AI role selection |
| SessionManager | `session-manager.tsx` | Session persistence |
| AnnotationsNavigator | `annotations-navigator.tsx` | Document annotation management |
| ThemeToggle | `theme-toggle.tsx` | Dark/light mode toggle |

### Providers (wrapping the app root)

- **ThemeProvider** — next-themes dark/light mode
- **TRPCProvider** — tRPC client + React Query
- **AuthProvider** — NextAuth session
- **ConfigInitializer** — App bootstrap

## AI / LLM Integration

### Multi-Provider Architecture (`src/lib/llm-service.ts`)

Supports multiple LLM providers through a unified interface:

```
User Request
    │
    ▼
┌─────────────────┐
│  LLM Service    │
│  (unified API)  │
├─────────────────┤
│ Provider Router  │
├────┬────┬───────┤
│    │    │       │
▼    ▼    ▼       ▼
OpenAI  Anthropic  Gemini  OpenRouter/Groq
```

**Supported models include:**
- OpenAI: gpt-4o, gpt-4-turbo, gpt-4
- Anthropic: claude-3.7-sonnet, claude-3.5-sonnet, claude-3.5-haiku
- Google: gemini-2.0-flash variants
- OpenRouter: Optimus Alpha, Mistral, Llama, DeepSeek, and others
- Groq: QwQ, Llama, DeepSeek variants

**Default configuration:** OpenAI gpt-4o, temperature 0.7, max tokens 1000.

### MCP (Model Context Protocol)

- `mcp-service.ts` — Core MCP client service
- `mcp-server-manager.ts` — Server lifecycle management
- `mcp-server-files.ts` — Server config loading
- Adapter pattern bridges MCP tools to OpenAI, Anthropic, and Gemini formats

### AI Roles

Pre-configured AI personas (`src/lib/ai-roles.ts`) with custom system prompts that shape the assistant's behavior for different writing tasks.

### Prompt Enhancement

`prompt-enhancement.ts` provides automatic prompt optimization before sending to LLMs.

## Data Storage

### Vault (File System)

Documents are stored as Markdown/MDX files with YAML frontmatter (parsed by `gray-matter`):

```
vault/
├── system/           # System configuration files
├── templates/        # Prompt templates
├── compositions/     # Multi-document projects
├── comparing_ideas/  # Comparison snapshots
├── designs/          # Design documents
├── examples/         # Example content
└── output/           # Generated output
```

### Persistence Layers

| Layer | Mechanism | Use |
|---|---|---|
| File system | Vault directory (Markdown/MDX) | Documents, templates, compositions |
| localStorage | Zustand `persist` middleware | Client-side state |
| Vercel KV | Optional Redis-like store | Cache, sessions, config |
| In-memory | React state / Zustand | Chat history, temp state |

## Authentication

NextAuth 5 with OAuth providers:

- **GitHub** and **Google** sign-in
- JWT-based sessions with user ID injection
- Middleware protects `/protected/*` routes
- Sign-in and error pages redirect to `/`

## Background Jobs (Inngest)

Asynchronous tasks orchestrated via Inngest:

- Document analysis
- Writing improvement suggestions
- Template generation
- Narrative analysis
- Metaphor enhancement
- Knowledge graph creation

## Electron Desktop App

`electron/main.js` wraps the Next.js app in a native window:

- File system operations (open, save, export)
- Native menu bar with keyboard shortcuts
- DevTools toggle
- Default prompt templates bundled

Key shortcuts: `Ctrl+N` new doc, `Ctrl+O` open, `Ctrl+S` save, `Ctrl+Shift+D` dark mode.

## Styling

- **Tailwind CSS 4** with utility-first approach
- **CSS variables** (HSL) for theming in `globals.css`
- **Dark mode** via class strategy (next-themes)
- **shadcn/ui** components built on Radix UI primitives
- **Framer Motion** for animations
- **Tailwind Animate** plugin for additional animation utilities

## Testing

- **Jest 29** with `ts-jest` and `jsdom` environment
- **React Testing Library** for component tests
- Path alias support (`@/` mapped to `src/`)
- Test suites in `src/__tests__/lib/`:
  - `store.test.ts` — Core store operations
  - `store-document-operations.test.ts` — Document CRUD
  - `store-annotations.test.ts` — Annotation logic
  - `store-compositions.test.ts` — Composition management

## Configuration

| File | Purpose |
|---|---|
| `next.config.js` | Turbo, MD loaders, env vars, watched files |
| `tsconfig.json` | ES2017 target, bundler resolution, `@/*` alias, strict mode |
| `tailwind.config.ts` | Theme colors (HSL), animations, typography plugin |
| `jest.config.js` | ts-jest preset, jsdom, path mapping |
| `postcss.config.mjs` | Tailwind CSS integration |
| `eslint.config.mjs` | Linting rules |

## Request Flow

```
Browser
  │
  ├── tRPC Client ──► /api/trpc/[trpc] ──► tRPC Router ──► Service Layer
  │                                                             │
  ├── REST fetch ───► /api/<resource> ──────────────────────────┤
  │                                                             │
  │                                                    ┌────────┴────────┐
  │                                                    │                 │
  │                                                File System      LLM APIs
  │                                                (vault/)       (OpenAI, etc.)
  │                                                    │                 │
  │                                                    │           MCP Servers
  │                                                    │                 │
  └── Zustand Store ◄──────────────────────────────────┴─────────────────┘
        (localStorage persist)
```
