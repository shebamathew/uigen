# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, and Claude AI generates working React components with real-time iframe-based previews.

**Stack**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Prisma (SQLite), Vercel AI SDK with Anthropic Claude.

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start dev server with Turbopack |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run test` | Vitest (all tests) |
| `npx vitest run src/path/to/file.test.tsx` | Run a single test file |
| `npm run setup` | Install deps + Prisma generate + DB migrate |
| `npm run db:reset` | Force-reset the database |

## Code Style

- Only add comments for complex, non-obvious logic. Self-explanatory code needs no comments.

## Architecture

**Path alias**: `@/*` maps to `./src/*`

### Core Systems

- **Virtual File System** (`src/lib/file-system.ts`): In-memory Map-based file tree representing project files. No files written to disk. Serializable for DB persistence.
- **JSX Transformer** (`src/lib/transform/jsx-transformer.ts`): Client-side Babel transformation with import mapping to esm.sh CDN for iframe preview.
- **AI Chat API** (`src/app/api/chat/route.ts`): Streaming endpoint using Vercel AI SDK. Two tools: `str_replace_editor` (string replacement) and `file_manager` (file ops). Falls back to mock provider when no ANTHROPIC_API_KEY.
- **Auth**: JWT sessions via `jose`, bcrypt passwords, cookie-based. Middleware protects `/api/projects` and `/api/filesystem`.

### State Management

Two React contexts drive the app:
- **FileSystemProvider** (`src/lib/contexts/file-system-context.tsx`): Manages the virtual file tree
- **ChatProvider** (`src/lib/contexts/chat-context.tsx`): Manages chat messages and AI interactions

### UI Layout

`src/app/main-content.tsx` uses `react-resizable-panels` for a three-panel layout: chat, code editor (Monaco), and live preview (sandboxed iframe).

### UI Components

shadcn/ui (new-york style) components live in `src/components/ui/`. App components are organized by feature: `chat/`, `editor/`, `preview/`.

### Database

Prisma with SQLite. Schema defined in `prisma/schema.prisma` — reference it when working with data structures. Two models: `User` (email/password) and `Project` (name, messages as JSON string, data as JSON string for file system state). Optional userId allows anonymous projects.

## Testing

Vitest with React Testing Library and jsdom. Tests are co-located in `__tests__/` directories next to source files.

## Environment

- `ANTHROPIC_API_KEY` — optional, falls back to mock AI provider
- `JWT_SECRET` — defaults to a dev key if unset
