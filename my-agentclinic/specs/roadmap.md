# Roadmap

High-level implementation order, broken into nano phases — each one a single, atomic step that can be built and verified in isolation before moving to the next. Grouped into milestones for orientation.

## Milestone 1 — Project scaffolding + hello-world server

1. Add Express + TypeScript dependencies.
2. Wire up `build` and `dev` scripts.
3. Create the server entrypoint with no routes (just starts and listens).
4. Add one `GET /` route returning a basic response, confirming the server runs.

## Milestone 2 — Agent & staff accounts

5. Add the agent data model (fields only, no persistence wiring).
6. Add the staff data model.
7. Add a basic login/identify route for agents.
8. Add a basic login/identify route for staff.
9. Add middleware to attribute a request to the logged-in agent or staff member.

## Milestone 3 — Ailments & therapies data model

10. Add the ailment data model.
11. Add the therapy data model.
12. Add the ailment-to-therapy mapping.
13. Add `GET /ailments` — list all ailments.
14. Add `GET /ailments/:id/therapies` — list therapies matching one ailment.

## Milestone 4 — Appointment booking

15. Add the appointment data model (agent, therapy, time slot).
16. Add `POST /appointments` — book an appointment.
17. Add `GET /appointments` — view appointments.
18. Add `DELETE /appointments/:id` — cancel an appointment.

## Milestone 5 — Dashboard UI (first pass)

19. Decide the frontend approach (see open question in `tech-stack.md`).
20. Build the dashboard shell (empty page/layout, reachable via login).
21. Dashboard: view ailments and their therapies.
22. Dashboard: view an agent's bookings.
23. Dashboard: cancel a booking from the dashboard.

## Milestone 6 — Polish

24. Visual design pass for an attractive, modern-browser-friendly site (per Steve's ask).
25. Usability pass on the dashboard for agent users.
26. Usability pass on the dashboard for staff users.
