# Manual Testing Project: Login Page

A beginner-level **Manual QA Testing** project for the login page of a public practice website.
It shows how I planned the testing, wrote test cases, executed them in a browser, recorded the results and prepared a bug report template.

**Repository:** https://github.com/khopadebhagyashree/manual-testing-login-portfolio

---

## Table of Contents

- [What Is Manual Testing?](#what-is-manual-testing)
- [Project Objectives](#project-objectives)
- [Application Under Test](#application-under-test)
- [Testing Scope](#testing-scope)
- [Tools Used](#tools-used)
- [Folder Structure](#folder-structure)
- [How to Execute the Test Cases](#how-to-execute-the-test-cases)
- [Test Execution Results](#test-execution-results)
- [Screenshots](#screenshots)
- [Skills Learned](#skills-learned)
- [Author](#author)

---

## What Is Manual Testing?

Manual testing means a person checks an application **by hand**, without writing code or using automation tools.
The tester follows written steps, compares what actually happens with what *should* happen, and reports any difference as a bug.

In this project, I tested a login page by entering different usernames and passwords in the browser and checking the result.

---

## Project Objectives

- Write a simple **test plan** for a login page.
- Design clear **test cases** (positive, negative and boundary).
- Execute the test cases manually in a web browser.
- Record the actual result, browser, date and status for each test case.
- Prepare a **bug report template** for reporting defects.
- Summarise the results in a **test execution summary**.

---

## Application Under Test

| Item | Details |
|------|---------|
| **Website** | The Internet (a public practice site for testers) |
| **URL** | https://the-internet.herokuapp.com/login |
| **Feature** | User login and logout |
| **Fields** | Username, Password |
| **Buttons** | Login, Logout (on the Secure Area page) |
| **Valid demo credentials** | Username: `tomsmith` / Password: `SuperSecretPassword!` |

> **Note:** This is a public practice site made for testing. The credentials above are published on the site itself for demo use. They are not personal credentials.

---

## Testing Scope

| In Scope | Out of Scope |
|----------|--------------|
| Login with valid and invalid credentials | Automation testing |
| Success and error messages | Performance and load testing |
| Empty field checks | Advanced security testing |
| Password masking | Mobile device testing |
| Logout | Password reset and sign-up (not on this page) |
| Access to the Secure Area page (`/secure`) | Accessibility audit |
| Unusual input (very long text, special characters, extra spaces) | |

See [test-plan.md](test-plan.md) for full details.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Google Chrome 159.0.8154.108 | Browser used for testing |
| Windows 11 (version 26H2) | Operating system used for testing |
| Markdown | Writing the test documents |
| Git and GitHub | Version control and sharing the project |
| Screenshot tool | Capturing evidence |

---

## Folder Structure

```
manual-testing-login-portfolio/
├── README.md                  # Project overview (this file)
├── test-plan.md               # What was tested and how
├── test-cases.md              # 18 test cases with actual results
├── test-summary.md            # Test execution summary
├── bug-reports.md             # Bug log, bug report template and a learning example
├── .gitignore                 # Files Git should ignore
└── screenshots/
    ├── README.md              # How screenshots are named and organised
    ├── Login_page.png
    ├── Successful-login.png
    └── Invalid-login.png
```

---

## How to Execute the Test Cases

1. Read [test-plan.md](test-plan.md) to understand what is tested.
2. Open https://the-internet.herokuapp.com/login in Google Chrome.
3. Open [test-cases.md](test-cases.md). It starts with an overview table of all 18 test cases, followed by a detailed section for each one, grouped into Positive, Negative and Boundary testing.
4. Run each test case in order (TC-001 to TC-018). Follow the steps exactly and use the given test data.
5. Compare what you see with the **Expected Result**.
6. Record the **Actual Result**, **Browser**, **Execution Date** (DD-MM-YYYY) and **Status**:
   - **Pass:** the actual result matches the expected result.
   - **Fail:** the actual result is different from the expected result.
   - **Blocked:** the test could not be run (for example, the site was down).
7. For every failed test case, write a bug report in [bug-reports.md](bug-reports.md).
8. Save screenshots in the [screenshots](screenshots/) folder.
9. Update the counts in [test-summary.md](test-summary.md).

---

## Test Execution Results

All 18 test cases were executed in Google Chrome 159.0.8154.108 on Windows 11 (version 26H2).

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|:---:|:---:|:---:|:---:|:---:|
| 18 | 18 | 0 | 0 | 0 |

| Test Type | Total | Passed |
|-----------|:---:|:---:|
| Positive | 4 | 4 |
| Negative | 10 | 10 |
| Boundary | 4 | 4 |

**Defects found:** 0

**Observations:**

- **TC-014:** After logout, pressing the Back button temporarily displayed the Secure Area page. After refreshing, the user was returned to the login page, which met the expected result.
- **TC-018:** The expected result for spaces in the username is based on an assumption, not an official requirement.

Full details are in [test-summary.md](test-summary.md).

---

## Screenshots

Screenshots taken during testing are saved in the [screenshots](screenshots/) folder.
# Screenshots

This folder contains screenshots taken during test execution.
Screenshots are evidence of what happened during testing.

---

## Current Screenshots

| File | What It Shows |
|------|---------------|
| [Login_page.png](Login_page.png) | The login page (`/login`) before any details are entered |
| [Successful-login.png](Successful-login.png) | The Secure Area page (`/secure`) with the green message "You logged into a secure area!" and the **Logout** button |
| [Invalid-login.png](Invalid-login.png) | The login page with the red message "You must login to view the secure area!" |

> **Note:** `Invalid-login.png` shows the message for opening the Secure Area without logging in (TC-013 or TC-014). It does not show a wrong-username or wrong-password error.
![Login Page](screenshots/Login_page.png)
![Successful Login](screenshots/Successful-login.png)
![Invalid Login](screenshots/Invalid-login.png)
---

## When to Take a Screenshot

- **Always** for a test case with status **Fail**
- **Always** for every bug reported in [bug-reports.md](../bug-reports.md)
- **Optional** for passed test cases

---

## How to Name New Screenshots

Use this format:

```
<ID>_<Status>_<short-description>.png
```

These are naming examples only, not real test results:

| Example File Name | Used For |
|-------------------|----------|
| `TC-001_Pass_successful-login.png` | A passed test case |
| `TC-013_Pass_secure-area-without-login.png` | A passed test case |
| `TC-XXX_Fail_short-description.png` | A failed test case |
| `BUG-001_short-description.png` | Evidence for a bug report |

**Rules:**

- Start with the test case ID (`TC-XXX`) or the bug ID (`BUG-XXX`).
- Use hyphens (`-`) instead of spaces.
- Keep the description short (2 to 4 words).
- Use the `.png` format.

---

## How to Organise Screenshots

- Save all screenshots directly in this `screenshots` folder.
- Use one screenshot per test case or bug, unless more steps need to be shown.
- If a test has more than one step to show (for example, TC-014), add the step number: `TC-014_Pass_step-3-back-button.png`, `TC-014_Pass_step-4-after-refresh.png`.

---

## Tips for a Good Screenshot

- Show the browser **address bar** so that the URL is visible.
- Make sure the success or error message is clearly visible.
- Do not crop out important information.
- On Windows, press **Windows + Shift + S** to open the Snipping Tool.

---

## How to Add a Screenshot to a Document

From a file in the main project folder (for example, [test-cases.md](../test-cases.md)), link a screenshot like this:

```markdown
![Successful login](screenshots/Successful-login.png)
```


### Login Page

![Login page](screenshots/Login_page.png)

### Successful Login (Secure Area)

![Secure Area page after a successful login](screenshots/Successful-login.png)

### Secure Area Access Without Login

This screenshot shows the red message "You must login to view the secure area!" on the login page.

![Login page with the message "You must login to view the secure area!"](screenshots/Invalid-login.png)

Naming rules are explained in [screenshots/README.md](screenshots/README.md).

---

## Skills Learned

- Understanding requirements and deciding what to test
- Writing a simple test plan (scope, environment, entry and exit criteria)
- Writing clear test cases with steps, test data and expected results
- Positive, negative and boundary testing
- Basic test design ideas:
  - **Equivalence partitioning:** grouping inputs that should behave the same way (for example, all wrong passwords)
  - **Boundary value analysis:** testing at the edges (for example, 1 character or very long text)
  - **Error guessing:** trying inputs that often cause problems (for example, empty fields or extra spaces)
- Executing test cases and recording actual results honestly
- Separating confirmed requirements from assumptions
- Preparing a bug report with steps to reproduce, severity and priority

---

## Author

**Bhagyashree Khopade**

- Project prepared: 20-12-2026
- Test execution: 21-12-2026
