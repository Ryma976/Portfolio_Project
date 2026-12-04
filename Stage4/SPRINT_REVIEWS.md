# Maksab – Stage 4 Sprint Reviews

**Team:** Bayadir Aldossari, Reem Alanazi, Shomokh Aldosari, Shahad Alharbi  
**Project:** Maksab (مكسب) – <https://maksab.website>

---

## Sprint 1 Review (Weeks 1–2: Oct 4 – Oct 15, 2026)

- **Demo Scope:** Authentication flows (`/signup`, `/login`), React frontend structure and UI components (`#55`), core dashboards, and initial API integration (`#64`).
- **Review Notes & Feedback:** Foundational authentication and UI structure worked as planned; team confirmed API contract alignment before expanding marketplace flows.

## Sprint 2 Review (Weeks 3–4: Oct 18 – Oct 29, 2026)

- **Demo Scope:** Core B2B marketplace workflows including product catalog, cart, order placement, checkout, and end-to-end flow verification (`#79`, `#80`).
- **Review Notes & Feedback:** Core marketplace and order journeys functioned end-to-end; team noted payment gateway polish and testing coverage as key priorities for Sprint 3.

## Sprint 3 Review (Weeks 5–6: Nov 1 – Nov 19, 2026)

- **Demo Scope:** Secondary features (`#110`), Pytest API endpoint testing (`#164`), admin coming-soon pages (`#158`, `#159`), supplier product image upload (`#160`), recipe save action (`#161`), and live deployment at `https://maksab.website`.
- **Review Notes & Feedback:** Core MVP features and live hosting were validated; following the Week 6 review (Nov 15, 2026 sync on unit/integration testing and optional features), non-blocking/optional items were scoped clearly relative to core MVP readiness.

---

## Uncompleted / Pending Items Summary (5 Items)

| # | Item | Source Issue | Status | Decision / Handling |
|---|---|---|---|---|
| 1 | Unit & Integration Testing expansion | `#114` (under `#111`) | Open / Deferred | Core API testing completed via Pytest (`#164`); broader unit/integration expansion scheduled after core MVP stabilization |
| 2 | Review & implementation of remaining optional UX features | `#115` (under `#111`) | Open / Deferred | Deferred post-core MVP so required marketplace and checkout workflows remained priority |
| 3 | Moyasar payment gateway frontend integration | `#157` (under `#111`) | Open / Deferred | Core order/checkout flow verified; full frontend gateway integration scheduled for post-MVP iteration |
| 4 | Cloudinary setup & cloud media maintenance | `#165` (under `#111`) | Open / Deferred | Essential media/upload path handled for MVP; full cloud pipeline refinement deferred |
| 5 | Remaining secondary feature / third-party integration sub-item | `#110` (Week 5, 1/2) | Open / Deferred | Completed after finishing core foundational tasks; only started once prerequisite tasks were done |
