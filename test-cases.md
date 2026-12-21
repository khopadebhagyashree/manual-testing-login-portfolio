# Test Cases: Login Page

| Item | Details |
|------|---------|
| **Application URL** | https://the-internet.herokuapp.com/login |
| **Prepared and executed by** | Bhagyashree Khopade |
| **Date prepared** | 20-12-2026 |
| **Browser** | Google Chrome 159.0.8154.108 |
| **Operating system** | Windows 11 (version 26H2) |
| **Valid credentials** | `tomsmith` / `SuperSecretPassword!` |
| **Total test cases** | 18 (Positive: 4, Negative: 10, Boundary: 4) |
| **Result** | 18 Passed, 0 Failed, 0 Blocked, 0 Not Executed |

All dates in this document use the format **DD-MM-YYYY**.

---

## Contents

- [Test Case Overview](#test-case-overview)
- [Status Definitions](#status-definitions)
- [Positive Testing](#positive-testing) (TC-001 to TC-004)
- [Negative Testing](#negative-testing) (TC-005 to TC-014)
- [Boundary Testing](#boundary-testing) (TC-015 to TC-018)
- [Test Data: 256-Character Text](#test-data-256-character-text)
- [Execution Notes](#execution-notes)

---

## Test Case Overview

| ID | Test Scenario | Type | Status |
|----|---------------|------|--------|
| [TC-001](#tc-001) | Login with valid username and password | Positive | Pass |
| [TC-002](#tc-002) | Login using the Enter key | Positive | Pass |
| [TC-003](#tc-003) | Password is hidden while typing | Positive | Pass |
| [TC-004](#tc-004) | Logout after successful login | Positive | Pass |
| [TC-005](#tc-005) | Valid username with wrong password | Negative | Pass |
| [TC-006](#tc-006) | Unknown username | Negative | Pass |
| [TC-007](#tc-007) | Both fields empty | Negative | Pass |
| [TC-008](#tc-008) | Username empty | Negative | Pass |
| [TC-009](#tc-009) | Password empty | Negative | Pass |
| [TC-010](#tc-010) | Username with wrong letter case | Negative | Pass |
| [TC-011](#tc-011) | Username with quote characters | Negative | Pass |
| [TC-012](#tc-012) | Username with an HTML script tag | Negative | Pass |
| [TC-013](#tc-013) | Open Secure Area without login | Negative | Pass |
| [TC-014](#tc-014) | Back button after logout | Negative | Pass |
| [TC-015](#tc-015) | Single-character username and password | Boundary | Pass |
| [TC-016](#tc-016) | 256-character username | Boundary | Pass |
| [TC-017](#tc-017) | 256-character password | Boundary | Pass |
| [TC-018](#tc-018) | Space before and after username | Boundary | Pass |

**Notes:**

- **TC-001:** The execution date needs to be confirmed.
- **TC-014:** The Secure Area page was shown again after pressing Back. The test passed because the expected result after refreshing the page was met.
- **TC-018:** The expected result is based on an assumption, not an official requirement.

---

## Status Definitions

| Status | Meaning |
|--------|---------|
| Pass | The actual result matched the expected result |
| Fail | The actual result was different from the expected result |
| Blocked | The test could not be run (for example, the site was down) |
| Not Executed | The test has not been run yet |

---

## Positive Testing

### TC-001

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login with valid username and password |
| **Test Type** | Positive |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Enter the username.
2. Enter the password.
3. Click **Login**.

**Expected Result**

- The page address changes to `/secure`.
- The green message "You logged into a secure area!" is shown.
- The **Logout** button is visible.

**Actual Result**

- The page address changed to `/secure`.
- The green message "You logged into a secure area!" was shown.
- The **Logout** button was visible.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-2-2026 | Pass |



---

### TC-002

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login using the Enter key |
| **Test Type** | Positive |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Enter the username.
2. Enter the password.
3. Press **Enter** while the cursor is in the Password field.

**Expected Result**

- The page address changes to `/secure`.
- The green message "You logged into a secure area!" is shown.
- The **Logout** button is visible.

**Actual Result**

- The page address changed to `/secure`.
- The green message "You logged into a secure area!" was shown.
- The **Logout** button was visible.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-003

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify the password is hidden while typing |
| **Test Type** | Positive |
| **Preconditions** | The login page is open |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Click the Password field.
2. Type the password.

**Expected Result**

- Each typed character is shown as a dot (•) or an asterisk (*).
- The password text is not readable on screen.

**Actual Result**

- Each typed character was hidden by a masking symbol (dot or asterisk).
- The password text was not readable on screen.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-004

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify logout after successful login |
| **Test Type** | Positive |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Log in with the valid username and password (as in TC-001).
2. Click **Logout**.

**Expected Result**

- The page address changes to `/login`.
- The green message "You logged out of the secure area!" is shown.

**Actual Result**

- After clicking Logout, the page address changed to `/login`.
- The green message "You logged out of the secure area!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

## Negative Testing

### TC-005

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails with a valid username and a wrong password |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | `WrongPassword123` |

**Test Steps**

1. Enter the valid username.
2. Enter the wrong password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your password is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your password is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-006

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails with an unknown username |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `nouser` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Enter the unknown username.
2. Enter the valid password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-007

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails when both fields are empty |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and both fields are empty |
| **Username** | (empty) |
| **Password** | (empty) |

**Test Steps**

1. Leave Username empty.
2. Leave Password empty.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-008

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails when the username is empty |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | (empty) |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Leave Username empty.
2. Enter the valid password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-009

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails when the password is empty |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | (empty) |

**Test Steps**

1. Enter the valid username.
2. Leave Password empty.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your password is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your password is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-010

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify the username is case-sensitive |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `TomSmith` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Enter the username with capital letters.
2. Enter the valid password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-011

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails when the username contains quote characters |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `' OR '1'='1` |
| **Password** | `anything` |

**Test Steps**

1. Enter the special-character text in Username.
2. Enter any password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.
- No technical or database error text is shown on the page.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.
- No technical or database error text appeared on the page.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-012

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails when the username contains an HTML script tag |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `<script>alert(1)</script>` |
| **Password** | `anything` |

**Test Steps**

1. Enter the script tag text in Username.
2. Enter any password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.
- No pop-up (alert) box appears.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.
- No pop-up (alert) box appeared.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-013

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify the Secure Area cannot be opened without logging in |
| **Test Type** | Negative |
| **Preconditions** | No user is logged in |
| **URL** | https://the-internet.herokuapp.com/secure |

**Test Steps**

1. Type the Secure Area URL in the browser address bar.
2. Press **Enter**.

**Expected Result**

- The page address changes to `/login`.
- The red error message "You must login to view the secure area!" is shown.

**Actual Result**

- The page address changed to `/login`.
- The red error message "You must login to view the secure area!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-014

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify the Secure Area cannot be opened with the Back button after logout |
| **Test Type** | Negative |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Log in with the valid username and password.
2. Click **Logout**.
3. Click the browser **Back** button.
4. Refresh the page (press **F5**).

**Expected Result (checked after step 4)**

- The page address is `/login`.
- The red error message "You must login to view the secure area!" is shown.

**Actual Result**

- **After step 3 (Back button):** The browser showed the `/secure` page again, with the green message "You logged into a secure area!".
- **After step 4 (refresh):** The page address changed to `/login`.
- **After step 4 (refresh):** The red error message "You must login to view the secure area!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

> **Why Pass:** The expected result for this test is checked after the page is refreshed (step 4). After refreshing, the user was sent to `/login` with the correct error message, so the expected result was met.
>
> **Observation:** After logout, pressing Back temporarily displayed the Secure Area page. After refreshing, the user was returned to the login page. This is recorded as an observation, not as a defect.

---

## Boundary Testing

### TC-015

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails with a single-character username and password |
| **Test Type** | Boundary |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `a` |
| **Password** | `b` |

**Test Steps**

1. Enter 1 character in Username.
2. Enter 1 character in Password.
3. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.
- The page does not crash or show a server error.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.
- The page did not crash or show a server error.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-016

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails with a 256-character username |
| **Test Type** | Boundary |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | 256 × `a` ([copy text](#test-data-256-character-text)) |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. Copy the text from the [256-character test data](#test-data-256-character-text) section.
2. Paste it into Username.
3. Enter the valid password.
4. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.
- The page does not crash, freeze or show a server error.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.
- The page did not crash, freeze or show a server error.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-017

| Field | Details |
|-------|---------|
| **Test Scenario** | Verify login fails with a 256-character password |
| **Test Type** | Boundary |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | `tomsmith` |
| **Password** | 256 × `a` ([copy text](#test-data-256-character-text)) |

**Test Steps**

1. Enter the valid username.
2. Copy the text from the [256-character test data](#test-data-256-character-text) section.
3. Paste it into Password.
4. Click **Login**.

**Expected Result**

- The user stays on `/login`.
- The red error message "Your password is invalid!" is shown.
- The page does not crash, freeze or show a server error.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your password is invalid!" was shown.
- The page did not crash, freeze or show a server error.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

---

### TC-018

| Field | Details |
|-------|---------|
| **Test Scenario** | Check how the login page handles a username with a space before and after it |
| **Test Type** | Boundary (exploratory) |
| **Preconditions** | The login page is open and no user is logged in |
| **Username** | ` tomsmith ` (1 space before and 1 space after) |
| **Password** | `SuperSecretPassword!` |

**Test Steps**

1. In Username, type one space, then `tomsmith`, then one space.
2. Enter the valid password.
3. Click **Login**.

**Expected Result (assumed)**

- The user stays on `/login`.
- The red error message "Your username is invalid!" is shown.

> **Assumption:** The application does not document how spaces in the username should be handled. This expected result is the tester's assumption that the username must match exactly. It is **not** an official application requirement.

**Actual Result**

- The user stayed on `/login`.
- The red error message "Your username is invalid!" was shown.

| Browser | Execution Date | Status |
|---------|----------------|--------|
| Google Chrome | 21-12-2026 | Pass |

> **Why Pass:** The observed behaviour matched the assumed expected result. Because there is no official rule, this result records how the application behaves; it does not confirm a requirement.

---

## Test Data: 256-Character Text

Used in TC-016 and TC-017. It contains the letter `a` exactly 256 times.

```
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

---

## Execution Notes

- All 18 test cases were executed in Google Chrome 159.0.8154.108 on Windows 11 (version 26H2).
- 17 test cases were executed on 21-12-2026. The date for TC-001 needs to be confirmed.
- No defects were found. See [bug-reports.md](bug-reports.md).
- Screenshots are saved in the [screenshots](screenshots/) folder.
- The overall results are in [test-summary.md](test-summary.md).
