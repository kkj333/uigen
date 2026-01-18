# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview built on Next.js 15 and Claude AI. Users can describe components in natural language, and the AI generates React/Tailwind code in real-time with a virtual filesystem (no files written to disk).

**Tech Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS v4, Prisma with SQLite, Anthropic Claude AI, Vercel AI SDK

## Common Commands

```bash
# Setup (install dependencies, generate Prisma client, run migrations)
npm run setup

# Development
npm run dev                              # Run with Turbopack
npm run dev:daemon                       # Run as daemon, logs to logs.txt

# Building and running
npm run build                            # Production build
npm start                                # Start production server

# Code quality
npm run lint                             # Run ESLint

# Testing
npm test                                 # Run all tests with Vitest
npm test -- src/lib/__tests__            # Run tests for specific directory
npm test -- src/lib/file-system.test.ts # Run tests for specific file
npm test -- --watch                      # Run tests in watch mode

# Database
npx prisma migrate dev                   # Create and apply migrations
npx prisma studio                        # Open Prisma Studio GUI (port 5555)
npm run db:reset                         # Reset database (destructive)

# Regenerate Prisma client (after schema changes)
npx prisma generate
```

## Architecture

### Core Components

1. **Virtual File System** (`src/lib/file-system.ts`)
   - In-memory representation of a file tree (not written to disk)
   - Supports file/directory creation, reading, writing, deletion
   - Serializable for persistence in database
   - Used by both the editor and AI code generation

2. **AI Chat & Generation** (`src/app/api/chat/route.ts`)
   - Streaming endpoint for chat with Claude
   - Uses Vercel AI SDK for streaming and tool integration
   - Two tools: `str_replace_editor` (edit files) and `file_manager` (create/delete files)
   - Prompt: `src/lib/prompts/generation.tsx`
   - Falls back to mock static code if no API key

3. **Projects & Persistence**
   - Projects stored in SQLite via Prisma (schema: `prisma/schema.prisma`)
   - Project contains: name, messages (chat history), data (serialized virtual filesystem)
   - Optional user ownership (userId nullable for anonymous sessions)
   - Saved on chat completion via `onFinish` callback in chat route

4. **Authentication**
   - JWT-based sessions (`src/lib/auth.ts`)
   - Stored in httpOnly cookies
   - Used for user sign-up, login, and project ownership
   - Anonymous users can create temporary projects without signing in

5. **UI Components**
   - Chat UI: `src/components/chat/`
   - Editor: `src/components/editor/` (Monaco editor for code viewing/editing)
   - Preview: `src/components/preview/` (renders generated React components)
   - Auth: `src/components/auth/` (login/signup forms)
   - UI components: `src/components/ui/` (Radix UI + Tailwind styled primitives)

### Data Flow

1. User enters prompt in chat interface
2. Client sends messages + current file system state to `/api/chat`
3. Claude processes with system prompt + tools
4. AI uses tools to modify virtual filesystem
5. Stream response back to client
6. Client updates UI with new files and preview
7. On completion, save project to database (if authenticated)

### Preview System

The preview uses an iframe sandbox with client-side JSX transformation:
- **Transformation** (`src/lib/transform/jsx-transformer.ts`): Uses Babel (via `@babel/standalone`) to compile JSX/TSX to browser-compatible code
- **Import Map**: Injects browser-compatible versions of dependencies (React, Tailwind, etc.)
- **CSS Handling**: Strips CSS imports and injects styles via `<style>` tags
- **Missing Imports**: Creates placeholder modules for missing components to prevent runtime errors
- **Entry Point Detection**: Searches for `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx` (in that order)
- **Frame Isolation**: Code runs in iframe sandbox, safe from XSS
- **Error Reporting**: Babel transform errors displayed to user in preview area

## Project Structure

```
src/
├── app/                      # Next.js App Router
│   ├── api/chat/            # Chat streaming endpoint
│   ├── [projectId]/         # Project editor page
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Home (auth redirect or main UI)
│   └── main-content.tsx     # Main editor layout
├── components/
│   ├── chat/                # Chat interface components
│   ├── editor/              # Monaco editor wrapper
│   ├── preview/             # React component preview renderer
│   ├── auth/                # Authentication components
│   ├── ui/                  # Radix UI + Tailwind components
│   └── HeaderActions.tsx    # Top bar controls
├── lib/
│   ├── file-system.ts       # Virtual filesystem class
│   ├── auth.ts              # JWT session management
│   ├── prisma.ts            # Prisma client singleton
│   ├── provider.ts          # Claude model instantiation
│   ├── prompts/             # System prompts
│   ├── tools/               # AI tool definitions
│   ├── contexts/            # React contexts (chat, filesystem)
│   └── transform/           # JSX transformation utilities
├── actions/                 # Server actions (getUser, getProjects, createProject)
├── hooks/                   # Custom React hooks
├── middleware.ts            # Next.js middleware
└── generated/               # Generated Prisma types
```

## Testing

Tests are located alongside source files in `__tests__` directories:
- `src/components/chat/__tests__/`
- `src/components/editor/__tests__/`
- `src/lib/__tests__/`
- `src/lib/contexts/__tests__/`
- `src/lib/transform/__tests__/`

Run tests with: `npm test` or `npm test -- --watch`
Testing stack: Vitest + React Testing Library + jsdom

## Key Implementation Details

### Virtual Filesystem Serialization
- Serialized as JSON for database storage: `fileSystem.serialize()`
- Deserialized on page load: `fileSystem.deserializeFromNodes(files)`
- Maps are not serializable, converted to objects

### Generated Code Requirements
- AI always creates `/App.jsx` as the entry point
- Uses Tailwind CSS for styling (not inline styles)
- Non-library imports use `@/` alias (e.g., `@/components/Button`)
- All generated components must be default exports

### Anonymous vs Authenticated Sessions
- Anonymous users get temporary projects that aren't persisted
- Authenticated users have persistent projects in database
- Project lookup/update checks user ownership via `userId` field

### Configuration Files
- `next.config.ts`: Minimal config, disables dev indicators
- `tsconfig.json`: Strict mode enabled, `@/*` path alias
- `vitest.config.mts`: jsdom environment for DOM testing
- `.eslintrc.json`: Extends Next.js ESLint config

## API Key & Environment

- `ANTHROPIC_API_KEY`: Optional. If missing, chat uses mock static code
- `JWT_SECRET`: Optional. Defaults to development secret if not set
- `.env` file in root (not committed)

## State Management

Two main contexts manage application state (both client-side):

1. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`)
   - Wraps the virtual filesystem instance
   - Methods: `createFile()`, `updateFile()`, `deleteFile()`, `renameFile()`, `getFileContent()`, `getAllFiles()`
   - `refreshTrigger` counter triggers iframe preview updates when files change
   - `handleToolCall()` processes AI tool responses (str_replace, file creation)

2. **ChatContext** (`src/lib/contexts/chat-context.tsx`)
   - Stores chat messages and manages chat state
   - Integrates with Vercel AI SDK's `useChat()` hook
   - Synchronizes messages with `/api/chat` endpoint

## Important Gotchas

1. **Virtual Filesystem State**: FileSystem is managed by the context, not React state. Use context methods to modify files. Direct mutations won't trigger re-renders or preview updates.

2. **Map Serialization**: VirtualFileSystem uses Maps internally but converts to/from plain objects for JSON serialization (database/API).

3. **Preview Entry Points**: The preview auto-detects the main component. If it can't find a standard entry point, it searches for any `.jsx` or `.tsx` file. Ensure generated components include a root file.

4. **CSS Import Handling**: CSS imports are stripped during JSX transformation. Inline Tailwind classes in JSX are preferred over CSS files.

5. **Anonymous Project Persistence**: Anonymous users' projects exist only in memory during the session. They're lost on page refresh. Only authenticated users have persistent projects.

6. **Tool Execution Order**: AI tools (str_replace, file_manager) execute sequentially. The file system state is shared across tool calls within a single message.

## Common Development Patterns

- **Server Actions**: `src/actions/` for database operations (getUser, createProject, etc.)
- **React Contexts**: `src/lib/contexts/` for global state (chat messages, file system)
- **Streaming Responses**: Use Vercel AI SDK's `streamText()` for streaming completions
- **Middleware**: `src/middleware.ts` protects routes and redirects based on authentication
