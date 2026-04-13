---
name: backend-api-connections
description: Connects applications to HTTP and API backends with consistent base URLs, authentication, timeouts, errors, and env-specific configuration. Use when integrating REST or GraphQL clients, API wrappers, fetch/axios layers, webhooks, OpenAPI clients, or when the user mentions backend connections, API integration, or HTTP client setup.
---

# Backend API connections

## When to apply

Use for **wiring** an app to a backend: shared client, env config, auth, and error handling. Prefer the stack’s **existing** HTTP library and patterns before adding dependencies.

## Configuration

- **Base URL** from environment (`API_URL`, `NEXT_PUBLIC_*`, etc.); never hardcode production hosts in source.
- **Separate** dev/staging/prod values via env files or deployment config; document required vars in `.env.example` (never commit secrets).
- **Trailing slashes and paths**: normalize once in the client factory so callers use relative paths (`/users` not duplicated base).

## Client shape

- Expose **one configured client** (or small set by domain) injected into app code—avoid scattering raw `fetch` with duplicated options.
- Set **defaults**: `Content-Type` where relevant, **timeout**, acceptable **response size** limits if the runtime supports it.
- For browser apps, remember **CORS** is a server/header concern; fixing “blocked by CORS” is usually backend or proxy config, not disabling security in the client.

## Authentication

- **Bearer tokens**: read from secure storage appropriate to the app (server: env/secret manager; SPA: memory or httpOnly cookies per architecture—avoid localStorage for sensitive tokens when a cookie-based session is available).
- **API keys**: send in **headers** or query only as the API specifies; never log or echo keys in errors.
- **Per-request auth**: centralize in an interceptor/wrapper so new calls don’t forget headers.
- **Refresh flows**: if tokens expire, implement refresh **once** in the client layer with clear concurrency rules (avoid refresh stampedes).

## Requests and responses

- Use **typed** request/response shapes when possible (OpenAPI-generated types, zod/io-ts, or hand-written interfaces).
- **Query params**: use the runtime’s URL/params builder to encode safely.
- **Idempotency**: send idempotency keys for **retried** mutating operations when the API supports them.
- Parse **JSON errors** consistently; map known codes to user-visible messages without leaking internal details.

## Errors and HTTP status

- Treat **4xx** as client/input issues, **5xx** as server/retry candidates (with care).
- Surface a **single** application error type (code, message, optional details) upward from the API layer.
- **Don’t** treat non-JSON bodies or empty bodies as success; handle unexpected shapes explicitly.

## Retries

- Retry only when **safe**: network failures, specific 429/503 with backoff, respecting `Retry-After`.
- Avoid blind retries on **POST** unless idempotent or idempotency keys are used.
- Cap **attempts** and total **deadline**; use jitter for backoff.

## Versioning and contracts

- Prefer **explicit API version** in path or header if the backend provides it; avoid implicit breaking changes.
- When **OpenAPI/GraphQL schema** exists, align types and keep generated code in CI if the project uses codegen.

## Observability

- Add **correlation/request IDs** when the API accepts them (`X-Request-Id` or similar).
- Log **route, status, duration** on the server; on clients, log sparingly and never log bodies with secrets.

## Testing

- **Mock** at the HTTP boundary (MSW, nock, wiremock) or swap the client for fakes in unit tests.
- Contract tests: optional but valuable when the backend ships OpenAPI—validate critical paths against the schema.

## Quick checklist

- [ ] Base URL and secrets come from env
- [ ] One client entry point with timeouts and auth
- [ ] Errors normalized; no secret leakage in messages or logs
- [ ] Retries only where safe; backoff bounded
- [ ] Types or schema alignment for request/response bodies
