---
name: Gradia marketing + portal
overview: Build a Next.js site that serves public Gradia marketing pages and a protected client portal showing Digital Employee performance, using mock data for the MVP with interfaces designed for a future real API.
todos:
  - id: scaffold
    content: Scaffold Next.js (App Router) + TypeScript + Tailwind; add Gradia theme tokens and fonts
    status: completed
  - id: marketing
    content: "Build public marketing layout: home, nav/footer, privacy/terms stubs, CTA to portal login"
    status: completed
  - id: auth
    content: Add Auth.js/NextAuth (or Clerk) with MVP login; middleware to protect /portal routes
    status: completed
  - id: portal-ui
    content: Implement portal layout + dashboard consuming typed mock data via lib/portal/data.ts abstraction
    status: completed
  - id: docs-env
    content: Add .env.example, README with demo credentials and notes for future API swap
    status: completed
isProject: false
---

# Gradia: marketing site + client portal (MVP)

## Goals

- **Marketing**: Credible, fast public pages (hero, product/value props, CTAs, legal/footer) aligned with existing Gradia visual direction (dark/light, **Inter** + **DM Sans**, accent **#1a3eff** — as in [gradia_carousel_v5.html](file:///Users/harryhatch/Downloads/gradia_carousel_v5.html)).
- **Client portal**: Authenticated area where clients see **how their Digital Employee performed** (dashboard-style metrics and activity), backed by **mock data** now and a **typed data layer** so swapping to a real backend is a contained change.

## Recommended stack


| Layer      | Choice                                                                                                                                               | Why                                                                                                                                           |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| App        | **Next.js (App Router)** + TypeScript                                                                                                                | One codebase for marketing + `/portal`, SSR/SEO for marketing, server components for portal data fetching later.                              |
| Styling    | **Tailwind CSS**                                                                                                                                     | Fast iteration; tokens for brand colors/typography.                                                                                           |
| Auth (MVP) | **NextAuth.js (Auth.js v5)** with a **Credentials** provider + **hardcoded demo users** *or* **Clerk** if you want real emails/password reset sooner | MVP needs a believable login without building user DB; both upgrade paths exist (Clerk → prod users; Credentials → replace with DB or OAuth). |
| Mock data  | **Server-only modules** + optional `**/api/portal/`* route handlers** returning JSON                                                                 | Mirrors future API shape; portal pages fetch via a single `getPortalMetrics(clientId)` (or similar) abstraction.                              |
| Hosting    | **Vercel** (typical)                                                                                                                                 | Fits Next.js; add env vars for auth secrets and future API URL.                                                                               |


**Workspace note:** Your Cursor workspace is currently unset. When you execute, create a dedicated project folder (e.g. `~/Projects/gradia-web`) and open it as the workspace so the repo stays isolated from your home directory.

## Information architecture

```mermaid
flowchart LR
  subgraph public [Public marketing]
    Home[Home]
    Product[Product or solutions]
    Legal[Privacy / terms]
  end
  subgraph portal [Authenticated portal]
    Login[Login]
    Dash[Performance dashboard]
    Detail[Optional detail views]
  end
  Home --> Login
  Login --> Dash
  Dash --> Detail
```



- **Public routes**: `/`, `/privacy`, `/terms` (and any extra landing sections you want).
- **Portal routes**: `/portal` (redirect or overview), `/portal/login`, `/portal/dashboard` (and later `/portal/reports/[id]` if needed).
- **Middleware**: Protect everything under `/portal/`* except `/portal/login` (and auth API routes).

## Mock data strategy (MVP)

- Define **TypeScript types** for entities you will eventually get from the API, e.g. `ClientAccount`, `DigitalEmployee`, `PerformanceSummary` (calls handled, bookings, resolution rate, period), `ActivityItem[]`.
- Implement `**lib/portal/mockData.ts`** (or `data/portal/mock.ts`) that returns deterministic sample data per demo `clientId`.
- Implement `**lib/portal/data.ts`** with `getPerformanceForClient(sessionUserId)` that **today** delegates to mock; **later** switches to `fetch(process.env.PORTAL_API_URL/...)` with the same return type.
- Optional: `**app/api/portal/summary/route.ts`** if you want the dashboard to use client-side charts hitting a JSON endpoint (structure matches future REST API).

## UI for the portal (MVP)

- **Layout**: Sidebar or top nav with “Dashboard”, account menu, logout.
- **Dashboard**: Cards for KPIs (e.g. period selector: last 7/30 days), simple table or list of recent interactions, empty/error states.
- **Accessibility & polish**: Focus states, responsive layout, loading skeletons (Suspense) where data is async.

## Security and tenancy (even for mocks)

- **Never** trust `clientId` from the client alone; derive allowed tenant from **session** server-side.
- When you add a real API, enforce **server-side** checks (JWT/session → backend scopes) and keep portal data fetching in **server components** or **server actions** where possible.

## Implementation order

1. **Scaffold** Next.js + Tailwind + basic Gradia theme (CSS variables for accent, fonts).
2. **Marketing pages** — layout, nav, footer, primary CTA to “Client login” or “Book a demo” (copy placeholders OK).
3. **Auth** — login page, session provider, middleware guard for `/portal`.
4. **Portal dashboard** — wired to `getPerformanceForClient`, charts/tables from mock data.
5. **Hardening** — env example (`AUTH_SECRET`, future `PORTAL_API_URL`), README with how to run and demo credentials.

## Future integration (not in MVP code path, but planned in types)

- Replace `lib/portal/data.ts` implementation with HTTP calls to your API.
- Add webhooks or polling if metrics are near-real-time; consider SWR/React Query only if you need heavy client-side refresh.

## Deliverables

- Runnable Next.js app with marketing + login + dashboard.
- Clear **seam** (`lib/portal/data.ts` + shared types) between UI and backend.
- Demo login documented for stakeholders.

