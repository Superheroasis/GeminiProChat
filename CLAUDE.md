# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies (uses pnpm)
pnpm install

# Dev server
pnpm dev

# Build (defaults to Node standalone adapter)
pnpm build
pnpm build:vercel   # Vercel Edge output
pnpm build:netlify  # Netlify Edge output

# Lint
pnpm lint
pnpm lint:fix
```

There are no tests in this project.

## Architecture

This is an **Astro SSR application** that wraps the Google Gemini Pro API with a minimal chat UI.

### Stack

- **Astro** (SSR mode, `output: 'server'`) with three adapter targets: Node (default), Vercel Edge, Netlify Edge — selected at build time via the `OUTPUT` env var.
- **SolidJS** for interactive client-side components (`client:load`).
- **UnoCSS** for styling with the attributify preset. Utility shortcuts are defined in `unocss.config.ts` (e.g. `fc`, `fcc`, `gen-slate-btn`).
- **`@fuyun/generative-ai`** — a fork of the Google Generative AI SDK that supports a custom `API_BASE_URL`.

### Request Flow

1. The user loads `/` (an Astro page). On mount, a `POST /api/auth` call checks whether the stored password is valid; if not, the browser redirects to `/password`.
2. `Generator.tsx` (SolidJS) holds all chat state. On send, it builds a message list, adds a HMAC-style signature (`generateSignature` in `src/utils/auth.ts`), and POSTs to `/api/generate`.
3. `src/pages/api/generate.ts` validates the password and signature (signature check is skipped in dev via `import.meta.env.PROD`), strips the last user message from history, and calls `startChatAndSendMessageStream` in `src/utils/openAI.ts`.
4. The Gemini SDK streams a `ReadableStream` back directly as the HTTP response body (`Content-Type: text/plain`). The client reads this stream chunk-by-chunk and appends to the in-progress assistant message signal.

### Key Type Conventions

`src/types.ts` defines the two core shapes:
- `ChatMessage` — `{ role: 'model' | 'user', parts: ChatPart[] }`. Note: the Gemini API uses `'model'` (not `'assistant'`), but internally the SolidJS component stores messages as `'assistant'` and maps to `'model'` only when building the API request.
- `ErrorMessage` — `{ code: string, message: string }`.

### Authentication / Signatures

`PUBLIC_SECRET_KEY` is a shared secret used to sign requests. `generateSignature` (runs in the browser) and `verifySignature` (runs on the server) both hash `"${timestamp}:${lastMessageText}:${secretKey}"` with SHA-256. The browser uses `crypto.subtle` when available, falling back to the `js-sha256` library.

### Environment Variables

Defined in `.env.example`; set them in `.env` locally:

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Required. Google Gemini API key. |
| `API_BASE_URL` | Optional. Override the Gemini API endpoint. |
| `PUBLIC_SECRET_KEY` | Shared secret for request signature HMAC. |
| `SITE_PASSWORD` | Optional. Comma-separated passwords to gate the UI. |
| `PUBLIC_MAX_HISTORY_MESSAGES` | Max number of messages sent as context (default 99). |
| `HEAD_SCRIPTS` | Raw HTML injected into `<head>` (analytics, etc.). |

### Vercel / Netlify Adapter Quirk

When `OUTPUT=vercel` or `OUTPUT=netlify`, the Vite plugin `plugins/disableBlocks.ts` strips code blocks in `src/pages/api/generate.ts` that are delimited by `#vercel-disable-blocks` / `#vercel-end` comments. This is the mechanism for removing Node-only code paths when targeting edge runtimes.

### Message Rendering

`MessageItem.tsx` renders all messages as Markdown using `markdown-it` with `markdown-it-katex` (LaTeX math) and `markdown-it-highlightjs` (syntax highlighting). Code blocks get an injected copy button whose click is handled via a delegated `useEventListener('click')` on the document. The rendered HTML is set via `innerHTML`.

### Chat History Deduplication

`convertReqMsgList` in `Generator.tsx` filters consecutive messages with the same role before sending to the API. This guards against Gemini's requirement that multi-turn requests must alternate between user and model roles.
