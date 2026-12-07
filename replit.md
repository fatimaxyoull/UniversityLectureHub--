# مِداد — منصة المحاضرات الجامعية

منصة عربية للطلاب والمدرّسين لمشاهدة المحاضرات، حفظ التقدّم، إجراء الاختبارات، ومراجعة الحضور.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server
- `pnpm --filter @workspace/lecture-hub run dev` — run the web app
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required services: PostgreSQL and Clerk Auth; store credentials in Replit Secrets, never in source control.

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Web: React, Vite, Clerk, and Arabic right-to-left UI

## Where things live

- `artifacts/lecture-hub` — student and instructor web experience
- `artifacts/api-server` — authenticated API routes
- `lib/api-spec/openapi.yaml` — API contract source of truth
- `lib/db/src/schema` — PostgreSQL schema
- `artifacts/mockup-sandbox` — reusable UI mockup canvas

## Architecture decisions

- Browser API requests use Clerk session cookies; don't add bearer-token handling to the web client.
- Instructor access is checked from Clerk public metadata: `role` must be `admin` or `instructor`.

## Product

- Public overview, student lecture study, saved viewing progress, lecture quizzes, and attendance tracking.
- Instructor course and lecture management, attendance search, and course progress summary.

## User preferences

No additional user preferences are recorded.

## Gotchas

- Update `lib/api-spec/openapi.yaml` before regenerating API clients.
- Apply database schema changes to development with `pnpm --filter @workspace/db run push`.
- Do not commit `.env` files or service credentials.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
