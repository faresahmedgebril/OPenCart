# OpenCart Demo Store — QA Graduation Project

**Project type:** DEPI team graduation project  
**Target:** [OpenCart Demo Store](https://demo.opencart.com/)  
**Team:** 4 members · **Project period:** 25 October – 3 December 2026

## Overview

A multi-discipline QA project covering the end-to-end testing lifecycle of an e-commerce demo store. The work combines requirements analysis, test design, manual execution, Jira defect tracking, Selenium UI automation, API testing, and database validation.

The project scope covered **16 functional modules** and **10 testing activities**, with requirements-to-test-case traceability.

## Project results

The figures below are the results recorded in the project presentation and supporting workbook. They represent the project deliverables, not an individual-only claim.

| Workstream | Recorded result |
|---|---:|
| Manual test cases | **615** |
| Manual execution | **508 Passed · 107 Failed · 0 Blocked** |
| Requirements | **187** |
| Requirements covered | **186 / 187 · 99.47%** |
| Jira defect reports | **120** |
| Defect severity distribution | **64 Medium · 32 High · 24 Low** |
| Selenium automation | **80 executions · 76 Passed · 4 Failed** |
| API testing | **27 requests · 120 assertions · 119 Passed · 1 Failed** |
| Database testing | **103 cases · 98 Passed · 5 Failed** |
| Database schema coverage | **24 tables** |

### Manual testing scope

The 615 manual cases cover 16 modules. The largest areas in the workbook are:

| Module | Test cases |
|---|---:|
| Login | 68 |
| Validation | 63 |
| Checkout | 55 |
| Password recovery | 53 |
| Security | 53 |
| Registration | 51 |
| Product details | 50 |
| Cart | 48 |

Other covered areas include wishlist, product listing, home page, search, contact, currency, session handling, and product comparison.

### Automation

The UI automation artifact uses **Java, Selenium WebDriver 4.52, TestNG 7.11, Maven, and the Page Object Model**.

- 4 automated areas: Cart, Login, Register, and Search.
- 62 `@Test` methods.
- 80 recorded executions: 76 passed and 4 failed.
- Test data is maintained separately from the test code.

### API testing

The project presentation documents a DummyJSON practice API collection used to exercise store-like backend workflows.

- 27 requests across 5 folders: Auth, Products, CRUD Operations, Carts Workflow, and Edge Cases.
- 120 assertions: 119 passed and 1 failed.
- Assertions cover status codes, response shape, field types, sorting, paging, cart totals, and negative authentication cases.
- One recorded issue: a malformed token with three dot-separated segments returned HTTP 500 instead of the expected 401.

### Database testing

Database testing was performed against the OpenCart demo store schema.

- 103 test cases: 98 passed and 5 failed.
- 24 database tables across cart, order, inventory, coupon, product, category, review, and account-related areas.
- The presentation highlights issues involving cross-account order access, concurrent checkout stock handling, payment replay, guest-cart merging, and a missing product timestamp.

### Testing activities

1. Manual functional testing.
2. Positive and negative testing.
3. UI and usability testing.
4. Browser compatibility testing.
5. Test case design and execution.
6. Defect reporting and tracking.
7. Selenium UI automation.
8. API testing with Postman.
9. SQL database testing.
10. Security-oriented testing.

Security-oriented checks were included in scope. Full penetration testing, real payments, production data, destructive tests, performance/load testing, and white-box testing were out of scope.

## My contribution

The team presentation identifies my role (**Fares Gebril**) as:

- Manual and database testing.
- Jira bug reporting and defect triage.
- User-story preparation.

The project was completed by a four-person team. The aggregate metrics above describe the shared project output.

## Tools and technologies

**Jira · Microsoft Excel · Java · Selenium WebDriver · TestNG · Maven · Postman · SQL · phpMyAdmin**

## Project artifacts

- [Test plan infographic](test-plan/opencart-test-plan-infographic.pdf)
- [Test management workbook — requirements, user stories, SIQs, test cases, traceability, and bug reports](test-management/opencart-test-management-and-execution.xlsx)
- [Graduation project presentation](presentation/opencart-qa-graduation-presentation.pptx)
- [DummyJSON API testing documentation](api-testing/dummyjson-api-testing-documentation.pdf)
- [Selenium automation documentation](automation/selenium-automation-documentation.pdf)
- [OpenCart Selenium automation project](automation/opencart-selenium-automation-project.zip)

## Important scope note

This is an educational project performed against a demo store. It should not be read as a production certification, a penetration-test report, or a claim that the demo store was owned or operated by the project team.
