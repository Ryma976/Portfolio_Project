## Stage 4: MVP Development and Execution

**Maksab (مكسب)** is a B2B wholesale marketplace and smart pricing platform connecting wholesale suppliers with home businesses and micro-merchants in Riyadh. The MVP is deployed at <https://maksab.website>, with core workflows—including marketplace browsing, cart management, orders, pricing calculations, and payment processing—implemented and operational.

### Team and Roles

| Member | Stage 4 Role & Responsibilities |
|---|---|
| **Bayadir Aldossari** (`13222-crypto`) | Project Manager (PM), Front-End Developer (React), Meeting Documentation, and `README.md` Restructuring & Updates |
| **Shomokh Aldosari** (`shomukh01`) | Front-End Developer (React) and Presentation Slides |
| **Reem Alanazi** (`Ryma976`) | Back-End Developer (Flask/Python), Quality Assurance, and Source Control Management (QA & SCM) |
| **Shahad Alharbi** (`shahadeissaalharbi`) | Back-End Developer (Flask/Python), Database Management, Application Deployment & Hosting, GitHub Project Tracking, and QA & SCM |

### Sprint Plan and Progress

Sprint progress and completion metrics reflect the tracked issues on the GitHub Projects board.

| Sprint | Week | Goal | Issue | Progress |
|---|---|---|---|---|
| **1** | 1 | Auth Setup & Frontend Foundations | `#55` | 8/8 (100%) |
| **1** | 2 | Core Dashboards & API Integrations | `#64` | 14/14 (100%) |
| **2** | 3 | Core Marketplace Features (50% milestone) | `#79` | 12/12 (100%) |
| **2** | 4 | Core Marketplace Features (full completion and E2E) | `#80` | 8/8 (100%) |
| **3** | 5 | Secondary Features & Third-Party Integrations | `#110` | 2/2 (100%) |
| **3** | 6 | Quality Assurance & Optional Features | `#111` | 16/16 (100%) |

| Sprint | Completed Items | Completion |
|---|---|---|
| **Sprint 1** | 22 / 22 | 100% |
| **Sprint 2** | 20 / 20 | 100% |
| **Sprint 3** | 18 / 18 | 100% |
| **Total** | **60 / 60** | **100%** |

Related QA task: `#164` — *Evaluate and implement Pytest for API endpoints testing* (`Done`).

### Project Tracking: From Trello to GitHub Projects

1. **Initial Setup on Trello:** Task management initially started on Trello, where 18 early foundational tasks were completed (including `/signup` and `/login` routes, authentication UI forms, initial design assets, and email verification).
2. **Platform Constraint:** Trello's free-tier limits and subscription prompt constrained ongoing sprint tracking for the team.
3. **Migration to GitHub Projects:** The team migrated active sprint planning, issue tracking, and completion monitoring to **GitHub Projects (`مكسب`)** to maintain end-to-end visibility until project completion.
4. **Historical Reference:** The legacy Trello board is preserved as an archive of early work, with `Sprint 3: Payments, Maps & Polish (Weeks 5-6)` remaining on the historical board while active execution and tracking were managed on GitHub Projects.

### Sprint Deviations and Adaptability

| # | Planned | What Happened | Resolution & Handling |
|---|---|---|---|
| **D1** | Track all sprints on Trello | Trello hit subscription/plan limitations | Migrated active sprint tracking and issue management to GitHub Projects |
| **D2** | Deliver secondary features & third-party integrations in Week 5 (`#110`) | Core features and payment/notification integration (`#112`, `#113`) required sequential alignment after core flows | Sequenced dependent tasks after core marketplace foundations were stabilized; all `2/2` items in `#110` completed |
| **D3** | Complete QA, optional features, Moyasar UI, Cloudinary & CI/CD in Week 6 (`#111`) | Extensive integration, testing (`#114`, `#170`, `#171`), Moyasar frontend flow (`#157`), and Cloudinary setup (`#162`, `#165`) were grouped into the final sprint wave | Prioritized core stability and prerequisite tasks first before finalizing optional UI enhancements and CI/CD pipelines; all `16/16` items in `#111` completed |

### Collaboration, Git Workflow, and Code Review

**Team Coordination:** The team coordinated through the **Maksab (`مكسب | Maksab`) Discord server** across dedicated channels (`#important-links`, `#announcements`, `#tasks-and-todo`, `#meeting-notes`, `#backend-dev`, `#frontend-dev`, and `#api-integration`) alongside a **WhatsApp group** for rapid daily check-ins and blocker resolution. Meeting notes and repository documentation were maintained by **Bayadir Aldossari**, while sprint status and assignments were tracked in GitHub Projects.

**Git Workflow** (aligned with the Stage 3 SCM strategy):

1. Create a `feature/*` branch from `development`.
2. Commit incremental changes and push the branch to the remote repository.
3. Open a Pull Request (PR) targeting `development`.
4. Conduct peer review against database schemas and API specifications prior to merge.
5. Merge approved PRs and clean up merged feature branches.
6. Promote verified `development` milestones into `main` for release versions.

**Repository & Review Evidence**

| Evidence Type | Reference / Location |
|---|---|
| Reviewed Pull Requests | Tracked in GitHub Repository Pull Requests (`Ryma976/Portfolio_Project`) — merge history includes PR `#180` and sprint feature PRs |
| Commit History | Full commit log available at <https://github.com/Ryma976/Portfolio_Project/commits> |

### Quality Assurance

* **Automated & API Testing:** Endpoint verification with `Pytest` (`#164`, `#171`) alongside unit and integration test suites (`#114`, `#170`).
* **Test Coverage:** Approximately **67%** coverage reported in `docs/TESTING.md`, with real PostgreSQL environment testing noted as an ongoing verification step.
* **QA Documentation:** Refer to `docs/TESTING.md` in the repository for test scope, execution steps, and coverage details.

### Deliverables

| Deliverable | Link / Path |
|---|---|
| **Live MVP** | <https://maksab.website> |
| **GitHub Projects Board** | <https://github.com/users/shahadeissaalharbi/projects/4> |
| **Legacy Trello Board** | [Trello Board](https://trello.com/invite/b/6accfb87d9bf5b57e794af71/ATTIb75eff0098d4dca43d6d49a797d4af11353050F1/مَكْسَب-maksab) |
| **Source Repository** | <https://github.com/Ryma976/Portfolio_Project.git> |
| **Testing Documentation** | [docs/TESTING.md](docs/TESTING.md) |
| **Sprint Planning** | [docs/SPRINT_PLANNING.md](docs/SPRINT_PLANNING.md) |
| **Sprint Reviews** | [docs/SPRINT_REVIEWS.md](docs/SPRINT_REVIEWS.md) |
| **Retrospectives** | [docs/RETROSPECTIVE.md](docs/RETROSPECTIVE.md) |
| **Bug Tracking** | [docs/BUG_TRACKING.md](docs/BUG_TRACKING.md) |
```[cite: 2, 3, 4, 5, 6, 7, 8, 9, 10]

---


