# Maksab – Stage 4 Retrospective

**Team:** Bayadir Aldossari, Reem Alanazi, Shomokh Aldosari, Shahad Alharbi
**Date:** November 30, 2026

## Summary

The team delivered a working MVP, deployed at <https://maksab.website>. Sprints 1 and 2 completed all of their items (42/42). Sprint 3 completed 13 of 18 items (72%), giving 55 of 60 items (92%) overall.

## Sprint Retrospectives

| Sprint | What went well | What did not | What to improve |
|---|---|---|---|
| 1 | Built authentication setup, React frontend foundations, core dashboards, and initial API integrations smoothly | Early code review habits and explicit PR guidelines were still forming | Enforce structured PR reviews and task dependency checks earlier in the sprint |
| 2 | Delivered core marketplace workflows (browsing, cart, orders, checkout) and reached a functional MVP | Balancing workload across sub-tasks near sprint milestones | Break larger tasks into smaller increments to avoid late-sprint pressure |
| 3 | Implemented Pytest API endpoint testing (`#164`), achieved ~67% test coverage, and deployed the live MVP to `https://maksab.website` | Trello requested a paid subscription mid-project, and 5 items across Week 5/6 remained incomplete in the `Done`-labeled parent issues | Handle tool transitions cleanly and keep unfinished items clearly tracked rather than closing parent issues prematurely |

## Challenge 1: Moving from Trello to GitHub Projects

**What happened:** The team started on Trello, where 18 early tasks reached `Done`. Trello then requested a paid subscription.

**Impact:** The tracking tool had to change during the project, and the project history is now split between two boards, requiring extra coordination to align task tracking with development.

**Solution:** The team moved to GitHub Projects and followed the sprints and completion rates there until the end of the project. The Trello board is kept as a record of the early work.

**Lesson learned:** Check the limits of a free plan before choosing a tool, and keep tasks close to the code where possible.

## Challenge 2: Testing the API and Integrations

**What happened:** The team needed a reliable way to check the API endpoints and features, and opened task `#164` to evaluate and implement Pytest for Flask endpoints (`suppliers`, products, payloads, 404/error responses, and permissions).

**Impact:** Ensuring consistent endpoint validation, error responses, and integration stability required dedicated test setup and verification time.

**Solution:** API tests were handled with Pytest (`#164`), testing was documented in `TESTING.md`, and coverage reached about 67%, validating core endpoints and error/permission behaviors.

**Lesson learned:** Write tests together with each feature instead of leaving them to the last sprint. Next target: cover the untested parts, starting with payment and order flows if they are among them.

## Challenge 3: Finishing the Sprint 3 Scope

**What happened:** Week 5 (#110) completed 1 of 2 items, and Week 6 (#111) completed 12 of 16.

**Impact:** 5 items were not completed within Sprint 3 (including `#114` Unit & Integration Testing, `#115` Optional UX Features, `#157` Moyasar Payment Gateway Frontend Integration, `#165` Cloudinary Setup & Infrastructure Maintenance, and the remaining item in `#110`).

**Solution:** Core foundational tasks were finished first, and new tasks were only started once prerequisite tasks were completed, while non-blocking or post-MVP items were scoped clearly relative to core MVP delivery.

**Lesson learned:** Estimate third-party integrations with extra time, separate optional features from required ones, and move unfinished items to a visible backlog instead of closing the parent issue.

## Actions for the Next Iteration

| Action | Owner | When |
|---|---|---|
| Review the 5 unfinished items and decide on each | Bayadir Aldossari (PM) & Team | December 5, 2026 |
| Increase test coverage above the current 67% | Reem Alanazi & Shahad Alharbi (QA) | December 5, 2026 |
| Require one review before every merge | Reem Alanazi & Shahad Alharbi (SCM) | December 5, 2026 |
