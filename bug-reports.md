# Bug Reports: Login Page

This file is used to report bugs found while executing the test cases in [test-cases.md](test-cases.md).

| Item | Details |
|------|---------|
| **Application URL** | https://the-internet.herokuapp.com/login |
| **Tester** | Bhagyashree Khopade |
| **Test execution date** | 21-12-2026 |

---

## Bug Log

| Bug ID | Title | Related Test Case | Severity | Priority | Status |
|--------|-------|-------------------|----------|----------|--------|
| – | No defects were identified | – | – | – | – |

**No defects were identified.** All 18 test cases passed (see [test-summary.md](test-summary.md)).

---

## Bug Report Template

Copy this template for every new bug. Give each bug a new ID: `BUG-001`, `BUG-002`, and so on.

```markdown
### BUG-XXX: Short, clear title of the problem

| Field | Details |
|-------|---------|
| **Bug ID** | BUG-XXX |
| **Bug Title** | What is wrong, in one line |
| **Related Test Case** | TC-XXX |
| **Description** | One or two sentences explaining the problem |
| **Test Data** | Username: `value` / Password: `value` |
| **Expected Result** | What should happen (copy from the test case) |
| **Actual Result** | What actually happened |
| **Severity** | Critical / High / Medium / Low |
| **Priority** | High / Medium / Low |
| **Environment** | Browser and version, operating system and version, URL |
| **Screenshot / Evidence** | screenshots/BUG-XXX_short-description.png |
| **Reported By** | Bhagyashree Khopade |
| **Reported Date** | DD-MM-YYYY |
| **Status** | New / Open / Fixed / Closed |

**Steps to Reproduce**

1. Step one
2. Step two
3. Step three
```

### Field Guide

| Field | What to Write |
|-------|---------------|
| Bug Title | A short summary, for example "Error message not shown when password is empty" |
| Description | What the problem is and where it happens |
| Steps to Reproduce | Exact steps so that anyone can see the same problem |
| Expected Result | What should happen according to the test case |
| Actual Result | What really happened; copy the message text exactly |
| Severity | How serious the bug is (see the [severity guide](test-plan.md#8-severity-and-priority)) |
| Priority | How soon the bug should be fixed |
| Environment | Browser and version, operating system and version |
| Screenshot / Evidence | File name of the screenshot saved in the [screenshots](screenshots/) folder |
| Status | **New** (just reported), **Open** (accepted), **Fixed** (fixed by the developer), **Closed** (retested and confirmed) |

---

## Educational Example (Not a Real Defect)

> **Important:** This is a made-up example that shows how a bug report is written.
> It is **not** a real defect found in the application, and it is **not** counted in the Bug Log or the test summary.
> TC-009 actually **passed** during testing.

### BUG-EXAMPLE: No error message shown when the password field is empty

| Field | Details |
|-------|---------|
| **Bug ID** | BUG-EXAMPLE |
| **Bug Title** | No error message shown when the password field is empty |
| **Related Test Case** | TC-009 |
| **Description** | When the user enters a valid username, leaves the password empty and clicks Login, the page reloads without an error message. The user does not know what went wrong. |
| **Test Data** | Username: `tomsmith` / Password: (empty) |
| **Expected Result** | The user stays on `/login` and the red error message "Your password is invalid!" is shown |
| **Actual Result** | *(Example only)* The user stays on `/login`, but no error message is shown |
| **Severity** | Medium |
| **Priority** | Medium |
| **Environment** | Not applicable (example only) |
| **Screenshot / Evidence** | Not applicable (example only) |
| **Reported By** | Not applicable (example only) |
| **Reported Date** | Not applicable (example only) |
| **Status** | Not applicable (example only) |

**Steps to Reproduce**

1. Open https://the-internet.herokuapp.com/login.
2. Enter `tomsmith` in Username.
3. Leave Password empty.
4. Click **Login**.

**Why Medium severity?** Login is still blocked correctly, so it is not a security problem. However, the missing message confuses the user, so it is more than a cosmetic issue.

---

## Real Bug Reports

Real bugs found during testing are added below using the template above.

*No defects were identified during execution on 21-12-2026.*
