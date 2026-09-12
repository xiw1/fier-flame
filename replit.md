# Video Quality Enhancer

Browser-first video enhancement studio for uploading, tuning, rendering, comparing, and downloading improved MP4 clips locally.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- `pnpm --filter @workspace/video-quality-enhancer run dev` — run the web app locally
- `pnpm --filter @workspace/video-quality-enhancer run typecheck` — typecheck the web app

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/video-quality-enhancer/src/pages/home.tsx` — primary enhancement workspace
- `artifacts/video-quality-enhancer/src/pages/settings.tsx` — locally persisted output preferences
- `artifacts/video-quality-enhancer/src/hooks/use-video-enhancer.ts` — file metadata, local rendering, progress, and download state
- `artifacts/video-quality-enhancer/src/lib/video.ts` — browser video metadata, canvas filters, and MediaRecorder helpers
- `artifacts/video-quality-enhancer/src/components/` — reusable uploader, controls, preview, progress, result, and shell components
- `artifacts/video-quality-enhancer/src/index.css` — application theme and layout utilities

## Architecture decisions

- Video bytes stay in the browser; the original `File` is preserved and never overwritten.
- Rendering uses canvas filters plus `MediaRecorder` so the first build works without an external service or API key.
- Enhancement presets map to the same manual controls, so preset selection remains editable and transparent.
- Settings are stored in `localStorage` because there is no account or server persistence in this first build.

## Product

Users can drag in a supported video, inspect its metadata, choose enhancement presets or tune nine image controls, select output resolution and quality, render a local enhanced preview, compare before and after, and download a meaningful MP4 filename. Unsupported formats, size limits, codec failures, and missing browser capabilities surface as explicit messages.

## User preferences

The product should remain professional, dark-mode oriented in spirit, responsive, and simple enough to use without video-editing expertise.

## Gotchas

- The web artifact workflow provides `PORT` and `BASE_PATH`; run the managed workflow or the documented local command rather than starting Vite from the workspace root.
- Local recording quality and codec availability vary by browser. The UI reports unsupported codec/rendering cases instead of fabricating a completed export.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
