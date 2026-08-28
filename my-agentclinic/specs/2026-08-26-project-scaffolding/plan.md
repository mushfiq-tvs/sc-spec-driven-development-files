# Plan — Project scaffolding + hello-world server + home page

## 1. Configure package for ESM + install dependencies

- Set `"type": "module"` in `package.json`.
- Add dependencies: `express`.
- Add devDependencies: `@types/express`, `tsx`.
- Keep existing `typescript` devDependency.

## 2. Configure TypeScript for ESM

- Update `tsconfig.json`: set `"module"` and `"moduleResolution"` for
  modern Node ESM (`"module": "NodeNext"`, `"moduleResolution": "NodeNext"`),
  `"target"` reasonably modern (e.g. `"ES2022"`), `"outDir": "dist"`,
  `"rootDir": "src"`.
- Confirm `tsc --noEmit` (or a full build) type-checks cleanly against the
  new config with the current placeholder `src/index.ts`.

## 3. Wire up `build` and `dev` scripts

- `build`: `tsc` (compiles `src/` to `dist/`).
- `dev`: `tsx watch src/index.ts` (fast local iteration with reload).
- Optionally a `start` script: `node dist/index.js` (runs the built
  output) — include if it's free, skip if it adds ambiguity before
  Milestone 1 is done.

## 4. Server entrypoint with no routes

- Replace the placeholder `console.log` in `src/index.ts` with an Express
  app that:
  - Reads `PORT` from `process.env`, falling back to `3000`.
  - Calls `app.listen(port, ...)` with a console log confirming it's
    listening (e.g. `AgentClinic server listening on port ${port}`).
  - Has no routes registered yet.
- Verify: `npm run dev` starts the process and it stays up without
  crashing.

## 5. Add `GET /health` route

- Register `app.get('/health', ...)` returning a JSON status object, e.g.
  `res.json({ status: 'ok' })`. This is the machine-readable liveness
  probe; `/` is reserved for the human-facing home page (task group 6).
- Verify: `curl http://localhost:3000/health` returns the expected JSON
  with a 200 status and `Content-Type: application/json`.

## 6. Add a minimal AgentClinic home page at `GET /`

- Create `public/index.html`: a single static HTML page, no build step, no
  framework, no JavaScript. Content is deliberately minimal:
  - `<title>AgentClinic</title>`.
  - An `<h1>AgentClinic</h1>` and one short line of description.
  - No navigation, no login form, no dashboard — those belong to
    Milestones 2 and 5.
- Serve it with `app.use(express.static(publicDir))`, which resolves `/`
  to `public/index.html` automatically.
- Resolve `publicDir` from the **project root** (e.g.
  `path.join(process.cwd(), 'public')`), not relative to the module file.
  Under ESM there is no `__dirname`, and a module-relative path would
  point at `src/` under `tsx` but `dist/` under `node dist/index.js`;
  resolving from the working directory keeps both paths identical.
  - `public/` sits outside `rootDir: "src"`, so `tsc` neither compiles nor
    copies it — that's intended, it's served from source in both modes.
- Register the static middleware *before* any catch-all handling, and keep
  `/health` as an explicit route so it isn't shadowed.
- Verify: `curl http://localhost:3000/` returns HTTP `200` with
  `Content-Type: text/html`, and the page renders in a browser with the
  AgentClinic heading.

## 7. Build verification

- Run `npm run build` and confirm `dist/index.js` is produced with no
  TypeScript errors.
- Run `node dist/index.js` from the project root (with `PORT` unset, then
  set) and confirm the built output behaves the same as `npm run dev`:
  `/` serves the home page, `/health` returns the JSON status object.
