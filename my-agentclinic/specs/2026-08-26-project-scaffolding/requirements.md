# Requirements — Project scaffolding + hello-world server + home page

Corresponds to **Milestone 1** in `specs/roadmap.md` (items 1–5).

## Scope

Stand up the minimal Express + TypeScript server skeleton with no domain
routes yet — just enough to prove the project builds, runs, responds to an
HTTP request, and serves something a human can look at in a browser. This
is the foundation that Milestone 2+ (agents, staff, ailments, therapies,
appointments) will be built on top of.

In scope:

- Add Express and its TypeScript types as dependencies.
- Add `tsx` for local dev (fast reload, no separate build step) and use
  `tsc` for production builds, per `specs/tech-stack.md`.
- `build` and `dev` npm scripts.
- A server entrypoint (`src/index.ts`) that starts and listens, with no
  routes wired up yet.
- One `GET /health` route returning a JSON status object, to confirm the
  server is alive and routable.
- A minimal static HTML home page served at `GET /` — a title, a heading,
  and one line of description, nothing more.

Out of scope (future milestones):

- Any agent/staff/ailment/therapy/appointment data models or routes.
- Persistence/database of any kind.
- The dashboard and the frontend framework decision (Milestone 5 —
  explicitly deferred in `specs/tech-stack.md`). The home page here is a
  single hand-written HTML file, deliberately *not* a frontend stack
  choice: no framework, no bundler, no client-side JavaScript.
- Any navigation, login form, or link into the app from the home page.
- Visual design (Milestone 6). The page should be plain and unstyled or
  near-unstyled; making it attractive is a later phase.
- Auth/login (Milestone 2).

## Decisions

Decided in this spec session (see also open questions resolved below):

1. **Port configuration** — Fixed default port with an environment
   variable override. Default port: `3000`. Override via `PORT` env var
   when set (e.g. `PORT=8080 npm run dev`).
2. **Status route** — the JSON status object lives at `GET /health`, not
   at `GET /`. `/` is the human-facing home page, so the liveness probe
   needs its own path. `/health` returns `{ "status": "ok" }`.
3. **API responses are JSON** — this sets the convention for future API
   routes: they return JSON rather than plain text. The home page at `/`
   is the one deliberate exception, because it is a page, not an API
   route.
4. **Home page delivery** — a static `public/index.html` served with
   `express.static`. Chosen over `res.send` with an inline HTML string so
   the markup lives in a real `.html` file, and over a templating engine
   because there is nothing dynamic to render yet. The static directory is
   resolved from the project root (`process.cwd()`), not relative to the
   module, so `npm run dev` (running from `src/`) and `node dist/index.js`
   (running from `dist/`) resolve to the same `public/`.
5. **Module system** — ESM (`"type": "module"` in `package.json`,
   `"module": "NodeNext"` / `"moduleResolution": "NodeNext"` in
   `tsconfig.json`, `import`/`export` syntax throughout). `tsx` runs ESM
   TypeScript directly in dev; `tsc` compiles to ESM-compatible output for
   `build`. Note that ESM has no `__dirname`, which is why decision 4
   resolves paths from the working directory.

## Context

- Backend framework and TypeScript choice were already locked in by
  `specs/tech-stack.md` — this phase just implements that decision, it
  doesn't re-litigate it.
- Frontend approach is explicitly not decided yet (Milestone 5). Serving
  one static HTML file does not decide it: no framework is introduced, and
  Milestone 5 remains free to replace the page with server-rendered
  templates, an SPA, or a meta-framework.
- Data storage approach is explicitly not decided yet and is not touched
  by this phase — the server has no persistence.
