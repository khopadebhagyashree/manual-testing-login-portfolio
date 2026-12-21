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
