# Tech Stack

## Language

TypeScript, on both server and (once decided) client — matches Mary's request for a reliable, popular, TypeScript-based stack.

## Backend framework: Express

**Recommendation: Express**, with TypeScript via `tsx` (dev) / `tsc` (build) and `@types/express`.

Why Express over the alternatives:

- **Popularity/reliability** — the most widely used Node.js server framework, the largest ecosystem of middleware and examples, and the safest "popular stack" choice for Mary.
- **Simplicity** — minimal ceremony, which fits a small project built up in very small phases (see `roadmap.md`) and stays easy to demo or teach from.
- **Flexibility** — unopinionated about project structure, so it won't fight the domain model Susan's features need (agents, ailments, therapies, appointments).

Considered and rejected for now:

- *Fastify* — strong TypeScript-native option, faster than Express, but a smaller ecosystem and less name recognition; revisit if performance becomes a real constraint.
- *NestJS* — great structure/DI for larger teams, but too much ceremony for a project this size right now.

## Frontend / dashboard

**Not decided yet.** Mary wants a dashboard for agents and staff, and Steve wants an attractive, modern-browser-friendly site, but we haven't chosen how the UI will be built (server-rendered templates vs. SPA vs. a full-stack meta-framework). This will be decided in a later phase once the backend and data model exist.

## Data storage

Not yet decided — to be filled in as the roadmap reaches a phase that needs persistence.
