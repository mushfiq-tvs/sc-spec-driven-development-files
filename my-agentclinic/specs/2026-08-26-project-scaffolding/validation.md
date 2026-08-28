# Validation — Project scaffolding + hello-world server + home page

This phase is ready to merge when all of the following are true.

## Build & tooling

- [ ] `npm install` succeeds with `express` as a dependency and
      `@types/express` + `tsx` as devDependencies.
- [ ] `npm run build` runs `tsc` with zero type errors and produces
      `dist/index.js`.
- [ ] `npm run dev` starts the server via `tsx` without errors and stays
      running (doesn't exit immediately).
- [ ] `package.json` has `"type": "module"` and the code uses
      `import`/`export` syntax (no `require`/`module.exports`).

## Server behavior

- [ ] Starting the server with no `PORT` env var listens on port `3000`.
- [ ] Starting the server with `PORT=8080` listens on port `8080` instead.
- [ ] A console log on startup confirms the port the server is listening
      on.
- [ ] `curl http://localhost:<port>/health` returns HTTP `200` with a JSON
      body (e.g. `{ "status": "ok" }`) and
      `Content-Type: application/json`.
- [ ] Any other path (e.g. `GET /nonexistent`) returns Express's default
      404 — confirms no other routes were accidentally added.

## Home page

- [ ] `curl -i http://localhost:<port>/` returns HTTP `200` with
      `Content-Type: text/html`.
- [ ] The response body is the contents of `public/index.html` and
      includes `<title>AgentClinic</title>` and an `AgentClinic` heading.
- [ ] Opening `http://localhost:<port>/` in a browser shows the heading
      and the one-line description, with no console errors.
- [ ] `/` and `/health` don't shadow each other: `/health` still returns
      JSON after the static middleware is registered.
- [ ] `node dist/index.js` serves the same home page as `npm run dev` —
      confirms the `public/` path resolves identically in both modes.

## Scope discipline

- [ ] No agent/staff/ailment/therapy/appointment models or routes were
      added — that's Milestones 2–4.
- [ ] No frontend framework, bundler, or client-side JavaScript was added,
      and no dashboard was built — that's Milestone 5. The home page is
      one hand-written static `.html` file.
- [ ] The home page has no navigation, links into the app, or login form.
- [ ] No meaningful visual design work was done on the page — that's
      Milestone 6.
- [ ] No database/persistence layer was added.

## Manual smoke test

- [ ] Run `npm run build && node dist/index.js` from the project root, hit
      `GET /` and `GET /health` with curl or a browser, confirm the same
      responses `npm run dev` gives — proves dev and build paths are
      consistent.
