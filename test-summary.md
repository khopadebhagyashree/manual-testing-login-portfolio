# Test Execution Summary: Login Page

All dates in this document use the format **DD-MM-YYYY**.

---

## 1. Project Information

| Item | Details |
|------|---------|
| **Project** | Manual Testing Project: Login Page |
| **Application URL** | https://the-internet.herokuapp.com/login |
| **Tester** | Bhagyashree Khopade |
| **Browser and version** | Google Chrome 159.0.8154.108 |
| **Operating system and version** | Windows 11 (version 26H2) |
| **Execution date** | 21-12-2026 (TC-001: [CONFIRM DATE]) |
| **Test cases document** | [test-cases.md](test-cases.md) |

---

## 2. Overall Result

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|:---:|:---:|:---:|:---:|:---:|
| 18 | 18 | 0 | 0 | 0 |

**Pass rate:** 100% (18 passed out of 18 executed)

---

## 3. Result by Test Type

| Test Type | Test Case IDs | Total | Passed | Failed | Blocked | Not Executed |
|-----------|---------------|:---:|:---:|:---:|:---:|:---:|
| Positive | TC-001 to TC-004 | 4 | 4 | 0 | 0 | 0 |
| Negative | TC-005 to TC-014 | 10 | 10 | 0 | 0 | 0 |
| Boundary | TC-015 to TC-018 | 4 | 4 | 0 | 0 | 0 |
| **Total** | | **18** | **18** | **0** | **0** | **0** |

---

## 4. Final Execution Result

**PASSED.** All 18 test cases were executed and all 18 passed.

---

## 5. Defect Summary

| Total Defects | Critical | High | Medium | Low |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 |

No defects were found during execution. The example in [bug-reports.md](bug-reports.md) is for learning only and is not counted here.

---

## 6. Notes and Observations

### TC-014: Back Button After Logout

- After logging out, pressing the browser **Back** button temporarily displayed the `/secure` page with the green message "You logged into a secure area!".
- After refreshing the page, the user was returned to `/login` and the red message "You must login to view the secure area!" was shown.
- The expected result is checked after the refresh, so the test passed. The temporary display of the Secure Area page is recorded as an observation, not as a defect.

### TC-018: Spaces in Username

- The expected result (login rejected with "Your username is invalid!") is based on the tester's assumption. The application does not document how spaces in the username should be handled.
- The observed behaviour matched this assumption.

### TC-001: Execution Date

- The execution date was recorded as `12-1-2026`, which is unclear. It is shown as [CONFIRM DATE] until it is confirmed.

---

## 7. Conclusion

The login page of https://the-internet.herokuapp.com/login behaved as expected in all 18 test cases in Google Chrome 159.0.8154.108 on Windows 11.

- Valid users could log in and log out.
- Wrong, empty and unusual inputs were rejected with clear error messages.
- The Secure Area could not be opened without logging in.
- No defects were found.

The observations for TC-014 and TC-018 are noted above for reference.
