# Maksab – Stage 5: Project Closure Report

**Team:** Bayadir Aldossari, Reem Alanazi, Shomokh Aldosari, Shahad Alharbi  
**Live MVP:** <https://maksab.website>

---

## 1. Results Summary

**Maksab** is a B2B wholesale marketplace and smart pricing calculator for home businesses and micro-merchants in Riyadh.

### Core Functionality
* Merchant and supplier accounts
* Wholesale product browsing and search
* Shopping cart, checkout, and order management
* Smart pricing calculator
* Location validation and map integration (TomTom)
* Online payment integration (Moyasar)

### Outcomes Against the Project Charter

| Objective | Outcome |
|---|---|
| **B2B marketplace** | Delivered |
| **Smart pricing calculator** | Delivered |
| **Moyasar online payment** | Delivered as an external payment service integration |
| **TomTom maps and location** | Delivered; adopted via mentor Lean's recommendation after Google Maps API key constraints on the backend |
| **Better purchasing experience** | Core ordering and pricing workflows delivered; user feedback pending broader post-launch merchant/supplier evaluation |
| **Responsive web application** | Delivered and verified across browser/screen sizes |

### Key Metrics

| Metric | Value |
|---|---|
| **Sprint items completed** | 60 of 60 (100%) |
| **Sprint 1 / 2 / 3** | 22/22, 20/20, 18/18 |
| **Test coverage** | About 67% |

---

## 2. Lessons Learned

### What Went Well
* Building core features first and sequencing dependent tasks after prerequisites led to a working, deployed MVP.
* Establishing a structured Discord workspace managed by the Project Manager with clear task division, completion updates, personal research, prior technical familiarity, and fast learning helped the team stay aligned.
* Pytest provided a repeatable way to validate API endpoints and integrations.

### Challenges and How They Were Addressed

| Challenge | Response | Improvement |
|---|---|---|
| **Trello asked for a paid subscription** | Moved sprint and task tracking to GitHub Projects | Check tool plan limits and scalability before committing to a workflow |
| **Google Maps API key issues on the backend** | Switched to TomTom based on mentor Lean's recommendation | Validate external API key/quota requirements early and keep adaptable alternatives ready |
| **Database issues on Vercel & email authentication** | Debugged, refined, and stabilized database/auth flows during development | Test environment behavior and authentication edge cases early in staging |
| **Checking API endpoints and integrations** | Added Pytest tests and verified flows systematically | Write and run automated tests alongside each feature milestone |

---

## 3. Team Retrospective Highlights

**Meeting date:** December 2026 · **Attendees:** Bayadir Aldossari, Reem Alanazi, Shomokh Aldosari, Shahad Alharbi

| Question | Team Answer |
|---|---|
| **What worked well as a team?** | Structured team workflow led by the Project Manager through a well-organized Discord server with clear task division, consistent completion updates when tasks were finished, individual research, prior technical background, and fast learning. |
| **What challenges did we face, and how were they resolved?** | We faced database issues on Vercel, Google Maps key issues on the backend (resolved by switching to TomTom on mentor Lean's recommendation), email authentication work, and moving from Trello to GitHub Projects—all addressed through practical debugging, adaptation, and task tracking. |
| **How can we improve collaboration?** | Commit more strictly to the plan, avoid delays, and scope sprint plans realistically within the team's true capacity without overloading schedules. |

---

## 4. Future Recommendations
1. Expand unit, integration, and real-environment database test coverage beyond the current ~67% baseline.
2. Harden and polish media handling, notifications, and edge-case error flows across production.
3. Collect structured feedback from real merchants and suppliers after launch to measure purchasing experience improvements.
4. Plan optional enhancements (such as training resources or partner directories) in phased increments based on user demand.
5. Keep sprint scopes realistic and aligned with team capacity from day one.
