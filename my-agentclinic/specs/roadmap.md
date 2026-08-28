# Roadmap

High-level implementation order, broken into nano phases — each one a single, atomic step that can be built and verified in isolation before moving to the next. Grouped into milestones for orientation.

## Milestone 1 — Project scaffolding + hello-world server

1. Add Express + TypeScript dependencies.
2. Wire up `build` and `dev` scripts.
3. Create the server entrypoint with no routes (just starts and listens).
4. Add one `GET /health` route returning a JSON status object, confirming the server runs.
5. Add a minimal static home page at `GET /` (title, heading, one line of description).

## Milestone 2 — Agent & staff accounts

6. Add the agent data model (fields only, no persistence wiring).
7. Add the staff data model.
8. Add a basic login/identify route for agents.
9. Add a basic login/identify route for staff.
10. Add middleware to attribute a request to the logged-in agent or staff member.

## Milestone 3 — Ailments & therapies data model

11. Add the ailment data model.
12. Add the therapy data model.
13. Add the ailment-to-therapy mapping.
14. Add `GET /ailments` — list all ailments.
15. Add `GET /ailments/:id/therapies` — list therapies matching one ailment.

## Milestone 4 — Appointment booking

16. Add the appointment data model (agent, therapy, time slot).
17. Add `POST /appointments` — book an appointment.
18. Add `GET /appointments` — view appointments.
19. Add `DELETE /appointments/:id` — cancel an appointment.

## Milestone 5 — Dashboard UI (first pass)

20. Decide the frontend approach (see open question in `tech-stack.md`).
21. Build the dashboard shell (empty page/layout, reachable via login).
22. Dashboard: view ailments and their therapies.
23. Dashboard: view an agent's bookings.
24. Dashboard: cancel a booking from the dashboard.

## Milestone 6 — Polish

25. Visual design pass for an attractive, modern-browser-friendly site (per Steve's ask).
26. Usability pass on the dashboard for agent users.
27. Usability pass on the dashboard for staff users.
