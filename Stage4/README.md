## Stage 4: MVP Development and Execution

Maksab (مكسب) is a B2B wholesale marketplace with a smart pricing calculator. The MVP is deployed at <https://maksab.website>, and its core features (marketplace, cart, orders, and payment) are working.

### Team and Roles

| Member | Stage 4 role |
|---|---|
| Bayadir Aldossari | Project Manager (PM), Frontend Developer (React), Meeting Documentation, and `README.md` Restructuring & Updates |
| Shomokh Aldosari | Frontend Developer (React) and Presentation Slides |
| Reem Alanazi | Backend Developer (Flask/Python) and Quality Assurance / Source Control Management (QA & SCM) |
| Shahad Alharbi | Backend Developer (Flask/Python), Database Management, Application Deployment & Hosting, GitHub Project Tracking, and Quality Assurance / Source Control Management (QA & SCM) |

### Sprint Plan and Progress

Progress figures are the item counts shown on the GitHub Projects board.

| Sprint | Week | Goal | Issue | Progress |
|---|---|---|---|---|
| 1 | 1 | Auth Setup & Frontend Foundations | #55 | 8/8 (100%) |
| 1 | 2 | Core Dashboards & API Integrations | #64 | 14/14 (100%) |
| 2 | 3 | Core Marketplace Features (50% milestone) | #79 | 12/12 (100%) |
| 2 | 4 | Core Marketplace Features (full completion and E2E) | #80 | 8/8 (100%) |
| 3 | 5 | Secondary Features & Third-Party Integrations | #110 | 1/2 (50%) |
| 3 | 6 | Quality Assurance & Optional Features | #111 | 12/16 (75%) |

| Sprint | Completed items | Completion |
|---|---|---|
| Sprint 1 | 22 / 22 | 100% |
| Sprint 2 | 20 / 20 | 100% |
| Sprint 3 | 13 / 18 | 72% |
| **Total** | **55 / 60** | **92%** |

Related testing task: `#164` – Evaluate and implement Pytest for API endpoint testing.

### Project Tracking: From Trello to GitHub Projects

1. **Start on Trello:** The team began task management on Trello. 18 early tasks reached `Done`, including the `/signup` and `/login` routes, UI forms, design work, and email activation.
2. **Constraint:** Trello requested a paid subscription.
3. **Move:** The team moved to GitHub Projects (`مكسب`) to follow sprints and completion rates until the end of the project.
4. **Record:** The Trello board is kept as the history of the early work. Its card `Sprint 3: Payments, Maps & Polish (Weeks 5-6)` remained in `To Do in 6 Weeks`.

### Sprint Deviations

| # | Planned | What happened | Handling |
|---|---|---|---|
| D1 | Track all sprints on Trello | Trello requested a paid subscription | Tracking moved to GitHub Projects |
| D2 | Complete 2 items in Week 5 (#110) | 1 of 2 completed | Open item: [Insert remaining item in #110]. Decision: Completed after finishing core foundational tasks; new tasks were only started once prerequisite tasks were completed |
| D3 | Complete 16 items in Week 6 (#111) | 12 of 16 completed | Open items: `#114` (Unit & Integration Testing), `#115` (Optional UX Features), `#157` (Moyasar Payment Gateway Frontend Integration), `#165` (Cloudinary Setup & Infrastructure Maintenance). Decision: Completed/addressed after finishing core foundational tasks; new tasks were only started once prerequisite tasks were completed |

Issues #110 and #111 appear in the `Done` column although some of their items are not complete. The table above records the remaining work.

### Collaboration, Git Workflow, and Code Review

**Coordination:** The team coordinated through the **Maksab (`مكسب | Maksab`) Discord server** (using dedicated channels such as `#important-links`, `#announcements`, `#tasks-and-todo`, `#meeting-notes`, `#backend-dev`, `#frontend-dev`, and `#api-integration`) alongside a **WhatsApp group** for fast daily check-ins and immediate blocker resolution. Meeting notes and documentation were maintained by Bayadir Aldossari, and sprint status was tracked via GitHub Projects.

**Git workflow** (as planned in the Stage 3 SCM strategy):

1. Create a `feature/*` branch from `development`.
2. Commit the work and push the branch.
3. Open a Pull Request into `development`.
4. Another team member reviews the code against the database design and API specifications.
5. Merge after approval and delete the feature branch.
6. Merge `development` into `main` for complete versions.

**Evidence**

| Evidence | Link |
|---|---|
| Pull Request with a code review | [Insert GitHub PR / Review Link] |
| Second reviewed Pull Request | [Insert GitHub PR / Review Link] |
| Commit history | [Insert Commit History Link] |

### Quality Assurance

- API endpoint testing with Pytest (`#164`).
- Test coverage of about 67%.
- Testing documentation: [Insert link to TESTING.md]

### Deliverables

| Deliverable | Link |
|---|---|
| Live MVP | <https://maksab.website> |
| GitHub Projects board | <https://github.com/users/shahadeissaalharbi/projects/4> |
| Previous Trello board | [Trello board](<https://trello.com/invite/b/6accfb87d9bf5b57e794af71/ATTIb75eff0098d4dca43d6d49a797d4af11353050F1/مَكْسَب-maksab>) |
| Source repository | <https://github.com/Ryma976/Portfolio_Project.git> |
| Testing documentation | [Insert link to TESTING.md] |
| Test coverage report | [Insert coverage report link or screenshot] |
| Sprint planning | [docs/SPRINT_PLANNING.md](docs/SPRINT_PLANNING.md) |
| Sprint reviews | [docs/SPRINT_REVIEWS.md](docs/SPRINT_REVIEWS.md) |
| Retrospectives | [docs/RETROSPECTIVE.md](docs/RETROSPECTIVE.md) |
| Bug tracking | [docs/BUG_TRACKING.md](docs/BUG_TRACKING.md) |
