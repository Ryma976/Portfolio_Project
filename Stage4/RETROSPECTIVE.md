# Maksab – Stage 4 Retrospective

**Team:** Bayadir Aldossari, Reem Alanazi, Shomokh Aldosari, Shahad Alharbi
**Date:** [Insert retrospective date]

## Summary

The team delivered a working MVP, deployed at <https://maksab.website>. Sprints 1 and 2 completed all of their items (42/42). Sprint 3 completed 13 of 18 items (72%), giving 55 of 60 items (92%) overall.

## Sprint Retrospectives

| Sprint | What went well | What did not | What to improve |
|---|---|---|---|
| 1 | [..] | [..] | [..] |
| 2 | [..] | [..] | [..] |
| 3 | [..] | [..] | [..] |

## Challenge 1: Moving from Trello to GitHub Projects

**What happened:** The team started on Trello, where 18 early tasks reached `Done`. Trello then requested a paid subscription.

**Impact:** The tracking tool had to change during the project, and the project history is now split between two boards. [Insert any other effect, such as time spent moving tasks]

**Solution:** The team moved to GitHub Projects and followed the sprints and completion rates there until the end of the project. The Trello board is kept as a record of the early work.

**Lesson learned:** Check the limits of a free plan before choosing a tool, and keep tasks close to the code where possible.

## Challenge 2: Testing the API and Integrations

**What happened:** The team needed a reliable way to check the API endpoints and features, and opened task `#164` to evaluate and implement Pytest. [Insert the specific problem faced, such as test database setup or mocking Moyasar]

**Impact:** [Insert the effect, such as bugs found late or time needed to set up tests]

**Solution:** API tests were handled with Pytest, testing was documented in `TESTING.md`, and coverage reached about 67%. [Insert how the specific problem was solved]

**Lesson learned:** Write tests together with each feature instead of leaving them to the last sprint. Next target: cover the untested parts, starting with payment and order flows if they are among them.

## Challenge 3: Finishing the Sprint 3 Scope

**What happened:** Week 5 (#110) completed 1 of 2 items, and Week 6 (#111) completed 12 of 16.

**Impact:** 5 items were not completed within Sprint 3. [Insert which features or quality tasks were affected]

**Solution:** [Insert how the team prioritized: what was finished first, what was deferred, and why]

**Lesson learned:** Estimate third-party integrations with extra time, separate optional features from required ones, and move unfinished items to a visible backlog instead of closing the parent issue.

## Actions for the Next Iteration

| Action | Owner | When |
|---|---|---|
| Review the 5 unfinished items and decide on each | [Owner] | [Date] |
| Increase test coverage above the current 67% | [Owner] | [Date] |
| Require one review before every merge | [Owner] | [Date] |
