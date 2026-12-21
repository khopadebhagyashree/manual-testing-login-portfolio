# Test Plan: Login Page

| Item | Details |
|------|---------|
| **Project** | Manual Testing Project: Login Page |
| **Author** | Bhagyashree Khopade |
| **Date prepared** | 20-12-2026 |
| **Application URL** | https://the-internet.herokuapp.com/login |

All dates in this document use the format **DD-MM-YYYY**.

---

## 1. Objective

Check that the login page:

- lets a user log in with the correct username and password,
- shows a clear error message for wrong or missing details,
- handles unusual input without crashing, and
- does not show the Secure Area page to users who are not logged in.

---

## 2. Scope

### In Scope

- Username and Password fields
- Login using the **Login** button and the **Enter** key
- Success and error messages
- Password masking (the password is hidden while typing)
- Logout
- Access to the Secure Area page (`/secure`) with and without logging in
- Unusual input: empty fields, wrong letter case, extra spaces, very long text and special characters

### Out of Scope

- Automation testing
- Performance and load testing
- Advanced security testing
- Password reset and sign-up (this page does not have them)
- Mobile device testing
- Accessibility audit

---

## 3. Testing Approach

- **Manual testing:** every test case is run by hand in a web browser.
- **Black-box testing:** only what the user can see is tested. The application code is not checked.
- **Types of test cases:**

| Type | What It Checks | Test Cases |
|------|----------------|------------|
| Positive | The page works correctly with valid input | 4 (TC-001 to TC-004) |
| Negative | The page rejects wrong or missing input | 10 (TC-005 to TC-014) |
| Boundary | The page handles very short, very long or edge-case input | 4 (TC-015 to TC-018) |
| **Total** | | **18** |

- **How the test cases were designed:**
  - **Grouping similar inputs:** any wrong password should give the same error.
  - **Testing the edges:** for example, 1 character and 256 characters.
  - **Trying common mistakes:** for example, empty fields, extra spaces and wrong capital letters.
- **Exploratory check:** TC-018 (extra spaces in the username) checks behaviour that the application does not document. Its expected result is an assumption (see [Risks and Assumptions](#9-risks-and-assumptions)).

---

## 4. Test Environment

| Item | Details |
|------|---------|
| Application | https://the-internet.herokuapp.com/login |
| Browser | Google Chrome 159.0.8154.108 |
| Operating system | Windows 11 (version 26H2) |
| Device | Desktop or laptop |
| Network | Normal internet connection |

---

## 5. Test Data

| Purpose | Username | Password | Used In |
|---------|----------|----------|---------|
| Valid credentials | `tomsmith` | `SuperSecretPassword!` | TC-001, TC-002, TC-004, TC-014 |
| Password only | – | `SuperSecretPassword!` | TC-003 |
| Wrong password | `tomsmith` | `WrongPassword123` | TC-005 |
| Unknown username | `nouser` | `SuperSecretPassword!` | TC-006 |
| Empty fields | (empty) | (empty) | TC-007 |
| Empty username | (empty) | `SuperSecretPassword!` | TC-008 |
| Empty password | `tomsmith` | (empty) | TC-009 |
| Wrong letter case | `TomSmith` | `SuperSecretPassword!` | TC-010 |
| Quote characters | `' OR '1'='1` | `anything` | TC-011 |
| HTML script tag | `<script>alert(1)</script>` | `anything` | TC-012 |
| No login (direct URL) | – | – | TC-013 |
| Single character | `a` | `b` | TC-015 |
| Very long username | 256 × `a` | `SuperSecretPassword!` | TC-016 |
| Very long password | `tomsmith` | 256 × `a` | TC-017 |
| Extra spaces | ` tomsmith ` (1 space before and after) | `SuperSecretPassword!` | TC-018 |

The 256-character text is provided at the end of [test-cases.md](test-cases.md#test-data-256-character-text) so it can be copied and pasted.

---

## 6. Entry Criteria (When Testing Can Start)

- The login page opens successfully in the browser.
- The test cases and test data are ready.
- Google Chrome is installed.

---

## 7. Exit Criteria (When Testing Is Complete)

| Exit Criterion | Status |
|----------------|--------|
| All 18 test cases are executed at least once in Google Chrome | Met (18 of 18 executed) |
| Each test case has an Actual Result, Browser, Execution Date and Status | Met, except the TC-001 execution date, which needs confirmation |
| Every failed test case has a bug report in [bug-reports.md](bug-reports.md) | Met (no test cases failed) |
| Every Blocked test case has a written reason | Met (no test cases were blocked) |
| [test-summary.md](test-summary.md) is updated with the final counts | Met |

---

## 8. Severity and Priority

### Severity

Severity describes **how serious** a bug is.

| Severity | Meaning | Example |
|----------|---------|---------|
| Critical | The main feature does not work at all and there is no workaround | A user with correct details cannot log in |
| High | An important function does not work correctly | The Secure Area opens without logging in |
| Medium | The function works, but something is incorrect | The wrong error message is shown |
| Low | A small visual or text issue | A spelling mistake in a message |

### Priority

Priority describes **how soon** a bug should be fixed.

| Priority | Meaning |
|----------|---------|
| High | Fix first |
| Medium | Fix soon |
| Low | Fix when possible |

---

## 9. Risks and Assumptions

- The site is a public demo and may sometimes be slow or unavailable. If this happens, the test case is marked **Blocked**.
- The site does not publish rules for the maximum username or password length, so the long-text tests (TC-016 and TC-017) only check that the page handles the input without crashing.
- The site does not document how spaces in the username are handled. The expected result for TC-018 is the tester's assumption that the username must match exactly. It is not an official requirement.
- Expected results are based on the messages the site normally shows. They were confirmed during execution.

---

## 10. Deliverables

| File | Description |
|------|-------------|
| [test-plan.md](test-plan.md) | This test plan |
| [test-cases.md](test-cases.md) | 18 test cases with expected and actual results |
| [test-summary.md](test-summary.md) | Test execution summary |
| [bug-reports.md](bug-reports.md) | Bug log and bug report template |
| [screenshots/](screenshots/) | Screenshots taken during testing |
