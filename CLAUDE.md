# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Turbopack) at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (run all tests)
npx vitest run path/to/file.test.ts  # Run a single test file
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database (destructive)
```

> Do NOT run `npm audit fix` — dependencies are pinned to specific compatible versions.

## Architecture

UIGen is a Next.js 15 App Router app where users describe React components in a chat interface and Claude generates them live with a preview.

### Request flow

1. User types in `ChatInterface` → POST to `/api/chat`
2. `/api/chat/route.ts` calls `getLanguageModel()` which returns either:
   - Real `anthropic("claude-haiku-4-5")` when `ANTHROPIC_API_KEY` is set
   - `MockLanguageModel` (canned responses) when key is missing/placeholder
3. Claude streams responses using two tools: `str_replace_editor` (create/edit files) and `file_manager` (delete/move)
4. All generated files live in `VirtualFileSystem` (in-memory, never written to disk) — serialized as JSON and sent back with each request
5. `PreviewFrame` renders the virtual FS in an iframe using Babel standalone to transpile JSX on the fly
6. For authenticated users, conversation + file state is persisted to SQLite via Prisma after each response

### Key files

- `src/app/api/chat/route.ts` — streaming AI endpoint, project persistence
- `src/lib/provider.ts` — model selection + `MockLanguageModel` implementation
- `src/lib/prompts/generation.tsx` — system prompt given to Claude (also exports `generationPrompt`)
- `src/lib/file-system.ts` — `VirtualFileSystem` class (CRUD for in-memory files)
- `src/lib/tools/str-replace.ts` — `str_replace_editor` tool implementation
- `src/lib/tools/file-manager.ts` — `file_manager` tool implementation
- `src/lib/auth.ts` — JWT sessions via `jose`, stored in httpOnly cookies
- `src/lib/contexts/file-system-context.tsx` — React context that holds VFS state client-side
- `src/lib/contexts/chat-context.tsx` — chat messages state and streaming logic
- `prisma/schema.prisma` — SQLite schema (`User`, `Project`); `Project.messages` and `Project.data` are JSON stored as strings

The database schema is defined in @prisma/schema.prisma. Reference it when working with data persistence.

### Generated component conventions

Claude is prompted to always:
- Create `/App.jsx` as the entry point
- Use Tailwind CSS for styling (no inline styles)
- Import local files with `@/` alias (e.g. `@/components/Button`)
- Generate `.jsx` files only (no HTML files)
