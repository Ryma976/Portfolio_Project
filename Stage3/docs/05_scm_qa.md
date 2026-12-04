# 5. SCM and QA Strategies

## 5.1 Source Control Management (SCM)

The team of four members uses Git and GitHub to manage the code.

### Branching Strategy
A simple branching strategy protects the core code. It uses four types of branches.

**`main`**
*Purpose:* The final, stable version of Maksab that will be presented to evaluators and visitors.
*Rules:*
1. Direct pushes are not allowed.
2. Code enters only through a merge, after it has been tested.

**`development`**
*Purpose:* The integration branch where the four members combine their finished work.
*Rules:*
1. Every completed feature branch is merged into `development`.
2. After the version in `development` is tested, it is merged into `main`.

**`feature/*`**
*Purpose:* A separate branch for each part of the project, so that work in progress does not disrupt others.
*Rules:*
1. A finished feature is merged into `development`.
2. The branch is deleted after merging.

**`hotfix/*`**
*Purpose:* An exceptional branch used only for urgent fixes.

## 5.2 Pull Requests and Code Review

1. **Open a feature branch:** The member creates a branch from `development` and works on her part.
2. **Open a Pull Request:** When finished, she pushes the branch to GitHub and requests a merge into `development`.
3. **Code Review:** Another team member checks that the code works correctly and matches the database design and APIs.
4. **Merge and clean up:** After approval, the work is merged and the feature branch is deleted.
5. **Release to `main`:** Merging `development` into `main` is done only for complete versions and requires approval from the team leaders.

## 5.3 Quality Assurance Strategy

### Testing Levels

| Level | What it tests | Tool | Examples |
|---|---|---|---|
| Unit testing | A single function or method in isolation | PyTest | Pricing formulas, `meets_moq`, `calculate_total`, `is_within_riyadh` |
| Integration testing | API, business logic, and database working together | PyTest with the Flask test client and a test database | Register then log in; add to cart then check out; webhook updates payment, checkout, and orders |
| API testing | Requests, responses, and status codes | Postman | Success and error cases for each endpoint |
| Manual testing | Complete user journeys in the browser | Manual | Merchant purchase flow and supplier product listing |

External services (Moyasar and TomTom) are mocked in automated tests. The payment flow is also tested manually in the Moyasar sandbox.

### Code Quality Tools
**Flake8** (Python) and **ESLint** (React) check the code for errors and style problems.

### Main Test Cases

| Test case | Expected result |
|---|---|
| Merchant or supplier logs in with correct credentials | A token is returned and the dashboard opens |
| Login with a wrong password | `401` error |
| Registration with an existing email | `409` error |
| Calculator with valid numbers | Correct cost, price, and profit |
| Calculator with invalid numbers | `400` error |
| Adding a quantity below the MOQ | `400` error |
| Checkout with a location outside Riyadh | Checkout is rejected |
| Successful sandbox payment | Orders are marked as paid and the cart is cleared |
| Failed sandbox payment | Checkout is marked as failed and the cart is kept |

## 5.4 Deployment Pipeline

Code moves from the team members' devices to the live website through three environments:

* **Local (personal devices):** Each member develops and tests her own feature.
* **Staging (`development` branch):** The combined code is deployed to a testing environment.
* **Production (`main` branch):** The fully approved version used for the final presentation.

**Continuous Integration (GitHub Actions):** When code is pushed to GitHub, the code quality checks and automated tests run. Merging is allowed only if they pass.

