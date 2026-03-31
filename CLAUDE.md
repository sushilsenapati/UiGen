# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components via chat, and the AI generates React code that renders in a sandboxed iframe preview. All generated files live in a **virtual file system** (VirtualFileSystem class) — nothing is written to disk.

## Commands

- `npm run setup` — install deps, generate Prisma client, run migrations (first-time setup)
- `npm run dev` — start Next.js dev server on port 3000
- `npm run build` — production build (requires `NODE_OPTIONS='--require ./node-compat.cjs'`)
- `npm run lint` — ESLint
- `npm run test` — run all tests with Vitest
- `npx vitest run src/path/to/test.ts` — run a single test file
- `npm run db:reset` — reset SQLite database

## Architecture

### AI Chat Flow

1. User sends a message via the chat UI (ChatProvider → `/api/chat` route)
2. The API route (`src/app/api/chat/route.ts`) uses Vercel AI SDK's `streamText` with two custom tools:
   - **str_replace_editor** (`src/lib/tools/str-replace.ts`) — create, view, str_replace, insert operations on the virtual file system
   - **file_manager** (`src/lib/tools/file-manager.ts`) — rename and delete operations
3. Tool calls stream back to the client; `FileSystemContext` processes them to update the in-memory VirtualFileSystem
4. The PreviewFrame re-renders on every file system change

### Virtual File System

`src/lib/file-system.ts` — `VirtualFileSystem` is a tree-structured in-memory file system with a flat `Map<string, FileNode>` index. It exists on both server (for AI tool execution) and client (for UI state). Files are serialized as JSON for persistence and API transport.

### Live Preview Pipeline

`src/lib/transform/jsx-transformer.ts` handles the preview rendering pipeline:
- JSX/TSX files are transpiled via `@babel/standalone`
- Each file becomes a blob URL
- An import map is generated resolving `@/` aliases, relative paths, and third-party packages (via esm.sh)
- CSS files are collected and injected as `<style>` tags
- The final HTML is rendered in a sandboxed iframe (`PreviewFrame`)

### Provider / Mock Mode

`src/lib/provider.ts` — when `ANTHROPIC_API_KEY` is not set, a `MockLanguageModel` returns static component code (counter/form/card). The mock implements the `LanguageModelV1` interface and simulates multi-step tool calls. The real provider uses `claude-haiku-4-5`.

### Auth & Data

- JWT-based auth using `jose` (not NextAuth). Sessions stored in httpOnly cookies.
- `src/lib/auth.ts` — session creation/verification (server-only)
- `src/middleware.ts` — protects `/api/projects` and `/api/filesystem` routes
- Prisma with SQLite (`prisma/schema.prisma`). Prisma client generated to `src/generated/prisma`.
- Projects store messages and file system data as JSON strings in the database.
- Anonymous users get a stateless experience (no persistence). Authenticated users are redirected to their most recent project or a new one is created.

### Page Routing

- `/` — anonymous landing or redirect to project for authenticated users
- `/[projectId]` — authenticated project page (redirects to `/` if not authenticated)

### UI Components

- shadcn/ui (new-york style) in `src/components/ui/`
- Main layout is a resizable two-panel split: chat on left, preview/code on right
- `MainContent` (`src/app/main-content.tsx`) is the shared layout used by both anonymous and project pages

### Key Contexts

- `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`) — owns the VirtualFileSystem instance and processes tool calls from the AI
- `ChatProvider` (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, sends file system state with each request

## Tech Stack

- Next.js 15 (App Router), React 19, TypeScript
- Tailwind CSS v4 with `@tailwindcss/postcss`
- Vercel AI SDK (`ai` + `@ai-sdk/anthropic`)
- Prisma with SQLite
- Vitest + Testing Library + jsdom for tests
- Path alias: `@/*` maps to `./src/*`
