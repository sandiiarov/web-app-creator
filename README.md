# web-app-creator

Generate single-file HTML landing pages from a prompt. A Vite + React client previews the page in a sandboxed iframe; a Node + [Mastra](https://mastra.ai) server streams a landing-page agent over [OpenRouter](https://openrouter.ai) and streams the result back as SSE.

## Requirements

- Node.js `>=22.19`
- pnpm `11.1.3`

## Workspace layout

```txt
apps/client               Vite + React client (iframe preview + prompt panel)
apps/server               Node HTTP server + Mastra landing-page agent
packages/ui               shadcn/ui components and Tailwind v4 globals
packages/prompt-panel     prompt-panel conversation model and React UI
packages/landing-preview  shared HTML sanitization/expansion for the preview iframe
packages/vite-config      shared Vite config factory
packages/typescript-config shared TypeScript 7 (tsc) configs
packages/oxlint-config    shared Oxlint config factory
packages/oxfmt-config     shared Oxfmt config factory
packages/vitest-preset    shared Vitest config
```

Root files are workspace/orchestration only. TS, Vite, Oxlint, and Oxfmt config lives in each app/package and imports the shared config packages.

## Architecture

**Client** (`apps/client`) renders generated HTML in a full-screen sandboxed `srcDoc` iframe. It pulls each project's HTML through `GET /api/projects/:id`, expands project image URLs to absolute server URLs, and feeds the HTML into the iframe. After every successful agent `edit` tool call it refetches the project HTML and replaces the iframe document. The prompt panel and message history are browser UI; project HTML, messages, and screenshots live in the server's file-backed store.

**Server** (`apps/server`) is a plain `node:http` server that owns projects on disk and streams the agent:

- `POST /agent` — accept a run. Body `{ prompt: string, projectId: string, turnId?: string, textModel?: string, imageModel?: string, visionModel?: string, attachments?: attachment[] }`. The first-party client supplies an idempotent `turnId`; the server durably commits the sanitized request and attachment references before acknowledging or starting provider work. Identical retries reuse the accepted run, while changed content under the same ID conflicts. Live subscribers receive `text`, `thinking`, `tool_call`, `tool_call_drop`, `html_update`, `stats`, `screenshot_request`, `retry`, `error`, and `done` events.
- `POST /api/screenshot-responses/:requestId` — browser POST-back that resolves a pending `screenshot_request` (bytes persisted once to disk; only metadata is logged).
- `GET /api/models` — slim per-1M-token pricing map (`{ ok, models: Record<id, { input, output, cacheRead?, image?, imageOutput?, inputModalities? }> }`) for the model picker; server-proxied OpenRouter `/models` catalog w/ in-process TTL cache (5 min, matches upstream), stale-on-error, `502` when no snapshot so the client falls back to bundled static pricing. `?ids=a/b,c/d` scopes the response to the app's supported models (client sends its picker option ids; capped at 64 ids, `400` beyond). Chat-model pricing comes from the catalog; image-only models (absent there) get per-image / per-image-token pricing enriched from OpenRouter's images-model endpoints, cached per id. `inputModalities` mirrors the upstream `architecture.input_modalities` (lowercased) so the picker can sync vision choices to live model capabilities.
- `GET /api/projects` — list projects with generated HTML.
- `POST /api/projects` — create a project. Body `{ textModel?: string, title?: string }`.
- `GET /api/projects/:id` — get a project (HTML + hydrated message turns).
- `GET /api/projects/:id/events?v=2` — validated SSE: a coherent full state snapshot followed by committed sequenced project events. Reconnects always begin with a fresh snapshot; the unversioned endpoint remains available for legacy clients.
- `GET /api/projects/events?v=2` — authoritative full project-list snapshots, including the empty list; the unversioned endpoint retains legacy status events.
- `POST /api/projects/:id/stop` — abort the active run. Once provider work drains, its SSE response receives terminal `stats`, stopped state, and `done`; unresolved local work leaves the project fenced and reports incomplete accounting.
- `PATCH /api/projects/:id` — update project models. Body `{ textModel: string, imageModel?: string, visionModel?: string }`.
- `DELETE /api/projects/:id` — durably tombstone a project, stop and drain its run, verify memory cleanup, then remove files; interrupted deletion is retryable and completed deletion is idempotent.
- `GET /api/projects/:id/images/:file` — serve a persisted project image.
- `GET /images/:id` — serve a live generated image by UUID identity; legacy numeric ids remain readable.

**The agent** is a Mastra agent backed by OpenRouter. It builds the page with these tools: `scrape` (Firecrawl a reference URL + OCR its images), `read`/`find` (inspect the current HTML as line-numbered, snapshot-tagged views), `edit` (apply a snapshot-verified line diff; stale tags and unbalanced HTML are rejected), `screenshot` (ask the browser to render the page, annotate interactive elements with numbered badges, and return visual-QA notes plus a Set-of-Marks element map), and `generate_image` (OpenRouter image model). A `design` skill is injected as system-prompt guidance. When the selected text model accepts image input, screenshot captures and prompt attachments are delivered to it directly as image parts (better output, no separate vision call); otherwise a vision model OCRs them into text transcripts. Image bytes are never written to JSON logs — only metadata is.

Non-streaming OpenRouter, Firecrawl, image-download, and screenshot-publish work is owned by the run that started it. The operation timeout covers response bodies and retry backoff; Stop propagates through these stages, and project writes check a run-owned lease immediately before mutation. Known provider-reported charges are retained even when later parsing, downloading, or persistence fails. If local work ignores cancellation past the drain grace period, the project remains unavailable to replacement runs and deletion rather than being reported complete.

**Per-project data** lives under `.data/projects/<id>/`: atomically replaced `project.json`, `html.json`, and rebuildable `run-state.json`; `client-messages.jsonl` with monotonic sequence numbers and flush-before-broadcast commits; immutable accepted uploads under `attachments/<sha256>.<ext>`; inspection-only agent/vision logs; screenshots; and immutable UUID-named generated images. The journal is run-lifecycle authority: one accepted request precedes provider work, one terminal record owns the outcome and final stats, and restart recovery interrupts accepted unfinished work without replaying paid generation. Minimal deletion markers live under `.data/project-tombstones/`, outside removed project directories. A partial trailing client-journal record is reported without mutation and requires explicit quarantine recovery before new appends. Invalid interior records surface corruption. Legacy unsequenced records, numeric image names, `index.html`, `messages.json`, and `raw-messages.json` remain readable.

## Commands

```bash
pnpm install
pnpm run dev            # client + server (HMR)
pnpm run typecheck
pnpm run lint
pnpm run format:check
pnpm run test
pnpm run build
pnpm run fallow:dead-code
pnpm run fallow:health
```

Focused checks: `pnpm --filter @workspace/server test -- --run`, etc.

## Environment

The server reads `apps/server/.env` (package-local; do not create a root `.env`). Copy the tracked `apps/server/.env.example` to `apps/server/.env` and fill in `OPENROUTER_API_KEY`. Nothing throws on a missing key — but `OPENROUTER_API_KEY` is required for real runs.

**Models (OpenRouter)** — all optional, sensible defaults:

| Var | Default |
|-----|---------|
| `OPENROUTER_API_KEY` | — (required for runs) |
| `OPENROUTER_API_URL` | `https://openrouter.ai/api/v1` |
| `OPENROUTER_CHAT_MODEL` | `z-ai/glm-5.2:nitro` |
| `OPENROUTER_IMAGE_MODEL` | `bytedance-seed/seedream-4.5` |
| `OPENROUTER_VISION_MODEL` | `bytedance-seed/seed-2.0-mini` |

**Other** — all optional:

| Var | Default | Purpose |
|-----|---------|---------|
| `FIRECRAWL_API_KEY` | — | required for the `scrape` and screenshot-capture tools |
| `FIRECRAWL_API_URL` | `https://api.firecrawl.dev` | Firecrawl API base URL |
| `FIRECRAWL_CREDIT_USD` | `0.002` | per-scrape cost for stats |
| `PROVIDER_OPERATION_TIMEOUT_MS` | `120000` | total deadline for each non-streaming provider operation |
| `PROVIDER_DRAIN_GRACE_MS` | `5000` | wait before unresolved local provider work fences a project |
| `PROVIDER_METADATA_TIMEOUT_MS` | `10000` | final Mastra usage/finish-reason deadline |
| `MASTRA_PROJECT_ID` / `MASTRA_PLATFORM_ACCESS_TOKEN` | — | optional Mastra platform telemetry |
| `CLIENT_ORIGIN` | `http://localhost:5173` | exact allowed browser origin; other `Origin` values receive `403` |
| `HOST` / `PORT` | `127.0.0.1` / `3001` | bind address |
| `SERVER_BASE_URL` | `http://${HOST}:${PORT}` | server origin used to build absolute image/screenshot URLs the agent embeds in HTML; override when behind a proxy |
| `AGENT_MODEL_MAX_RETRIES` | `0` | per-call model retries |
| `AGENT_RETRY_BASE_DELAY_MS` / `AGENT_RETRY_MAX_DELAY_MS` | `1000` / `10000` | retry backoff |
| `AGENT_STREAM_ERROR_MAX_RETRIES` | `10` | mid-stream error retries |
| `AGENT_MAX_COST_USD` | `5` | per-run USD cap (`0` disables; hard-aborts on exceed) |
| `AGENT_TEMPERATURE` / `AGENT_TOP_P` | `1` / — | GLM-5.2 sampling; set EITHER one, never both |

Requests without an `Origin` header remain available to CLI/server clients. Set `VITE_SERVER_URL` on the client (sample: `apps/client/.env.example`) if the server is not at `http://localhost:3001`, and set `CLIENT_ORIGIN` to that browser app's exact HTTP(S) origin. Binding `HOST` to a non-loopback address does not add authentication; expose it only behind an operator-controlled network boundary.

## shadcn/ui

Add components through the client app config so generated UI code lands in `packages/ui`:

```bash
pnpm dlx shadcn@latest add button -c apps/client
```

Import generated components from the UI package:

```tsx
import { Button } from '@workspace/ui/components/button'
```

---

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)
