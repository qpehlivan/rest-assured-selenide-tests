# High-Level Design (HLD): API and UI Test Suite

*   **Author:** Atilla Pehlivan
*   **Status:** Approved
*   **Tier:** 1 (Summary, Scope and NFRs only)
*   **Date:** 2026-12-27
*   **Milestones:** API scenarios by 2026-12-31. UI scenarios from 2027-01-04.

---

## 1. Executive Summary

A small Java 21 test automation suite for two public demo applications: the Restful-booker API
(REST Assured) and the Sauce Demo web shop (Selenide). It shows readable, independent tests with
clear layers, and runs in GitHub Actions on every push and pull request.

---

## 3. Scope Boundary

### 3.1 In-Scope: API (Restful-booker)

*   **HLD-3.1:** Valid credentials return a non-empty auth token.
*   **HLD-3.2:** Creating a booking returns an id and the same booking data that was sent.
*   **HLD-3.3:** Reading a booking by id returns the stored data, and the response matches a JSON schema.
*   **HLD-3.4:** Updating a booking with a valid token changes it, and a new read shows the change.
*   **HLD-3.5:** Updating a booking without a token is rejected with status 403, and the booking stays unchanged.

### 3.2 In-Scope: UI (Sauce Demo)

*   **HLD-3.6:** A locked-out user cannot log in and sees an error message.
*   **HLD-3.7:** A user whose login responds slowly still reaches the product list, without fixed sleeps in the test.
*   **HLD-3.8:** Sorting products by price from low to high shows them in ascending price order.
*   **HLD-3.9:** Adding and removing products updates the cart badge and the cart contents.
*   **HLD-3.10:** A user can complete checkout, and the item total equals the sum of the product prices.

One smoke check of the API health endpoint (`GET /ping`) supports the suite and is not a scenario.

### 3.3 Out-of-Scope

*   Performance, security, accessibility, visual and mobile testing.
*   SQL and AI testing.
*   More scenarios, a second browser, or a reporting platform.

---

## 5. Non-Functional Requirements (NFRs)

*   **Independence:** each test creates the data it needs and passes alone and in any order.
*   **Stability:** no `Thread.sleep`. UI tests use Selenide's built-in waiting.
*   **Speed:** the whole suite finishes in under 5 minutes in GitHub Actions.
*   **Security:** no secrets in the repo. Only the public demo credentials that both sites publish.

---

## 6. Risks

*   Both sites are public demos that this project doesn't control. An outage or a data reset can fail
    a run, so tests never depend on existing data.
