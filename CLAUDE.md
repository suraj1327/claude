# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps + Prisma generate + DB migrations (run first)
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run Vitest unit tests
npm run db:reset     # Reset database to initial state
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

Set `ANTHROPIC_API_KEY` in `.env` for real AI generation; if absent, the app falls back to a mock provider that returns static example components.

## Architecture

UIGen is a Next.js 15 (App Router) app where users describe React components in natural language and Claude generates them with live preview.

### Core Data Flow

1. **User input** → `ChatContext` (`lib/contexts/chat-context.tsx`) wraps Vercel AI SDK's `useChat()` hook
2. **POST /api/chat** (`app/api/chat/route.ts`) — streams Claude responses with two tools: `str_replace_editor` and `file_manager`
3. **Tool calls** → `FileSystemContext.handleToolCall()` updates the in-memory `VirtualFileSystem`
4. **PreviewFrame** (`components/preview/PreviewFrame.tsx`) picks up file changes, runs `jsx-transformer.ts` (Babel in-browser) to convert JSX → ES modules, and renders in a sandboxed iframe via `srcdoc` + import maps

### Key Abstractions

- **VirtualFileSystem** (`lib/file-system.ts`) — pure in-memory file store; no disk I/O. All generated code lives here during a session.
- **FileSystemContext** (`lib/contexts/file-system-context.tsx`) — React context wrapping the VFS; exposes file CRUD and `handleToolCall` for the AI tool results.
- **ChatContext** (`lib/contexts/chat-context.tsx`) — bridges Vercel AI SDK messages with FileSystemContext; also tracks anonymous user work in localStorage.
- **jsx-transformer.ts** (`lib/transform/`) — Babel standalone transforms JSX → blob-URL ES modules client-side; builds an import map resolving React/other deps from esm.sh.
- **provider.ts** (`lib/provider.ts`) — returns real `anthropic("claude-haiku-4-5")` or a `MockLanguageModel` depending on env.

### AI Tools

Defined in `lib/tools/`:
- `str_replace_editor` — create, str_replace, insert operations on files
- `file_manager` — rename, delete files

The system prompt in `lib/prompts/generation.tsx` constrains the AI: `/App.jsx` is the entry point, Tailwind CSS for styling, `@/` import alias for local files.

### Auth & Persistence

- JWT sessions (7-day, HttpOnly cookies) via `lib/auth.ts`
- Prisma + SQLite: `User` and `Project` models (`prisma/schema.prisma`)
- Projects store messages and VFS state as JSON blobs
- Middleware (`src/middleware.ts`) protects `/api` routes
- Server Actions in `actions/` handle auth and project CRUD

### Path Alias

`@/*` maps to `./src/*` (configured in `tsconfig.json`).
