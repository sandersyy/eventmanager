# UC-002: User Login

> Registered users must log in to access personalized features, create events, and register for events.

---

**Goal:** As a registered user, I want to log in so that I can access my account and participate in events.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Registered user
- **Secondary actors:** None

---

## Preconditions

- User account exists in the system
- User is not currently logged in
- User is on the login page

---

## Trigger

User clicks the "Log In" button or navigates to the login page.

---

## Main Flow

1. System displays the login form with fields: username (or email) and password.
2. User enters username/email and password.
3. User clicks the "Log In" button.
4. System validates that both fields are provided.
5. System checks if a user with the provided username/email exists.
6. System verifies the password hash matches the stored hash.
7. System creates a session and authenticates the user.
8. System redirects the user to the home or dashboard page.

---

## Alternative Flows

### AF-1: Missing credentials

**Branches from:** Main Flow step 4
**Condition:** Username/email or password field is empty.

1. System displays an error message: "Username/email and password are required."
2. User enters the missing information.
3. Returns to Main Flow step 3.

### AF-2: User not found

**Branches from:** Main Flow step 5
**Condition:** No user exists with the provided username/email.

1. System displays an error message: "Invalid username/email or password."
2. User corrects the input or registers if they do not have an account.
3. Returns to Main Flow step 2 or use case ends.

### AF-3: Incorrect password

**Branches from:** Main Flow step 6
**Condition:** Password hash does not match the stored hash.

1. System displays an error message: "Invalid username/email or password."
2. User re-enters the password.
3. Returns to Main Flow step 3.

---

## Postconditions

- **On success:** User session is created. User is authenticated and can access protected features. User is redirected to the home or dashboard page.
- **On failure:** No session is created. User remains on the login page with an error message.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | Both username/email and password are mandatory. |
| BR-02 | Error messages must not reveal whether the username exists (for security). |
| BR-03 | A session is valid for the duration of the user's browser session or until explicitly logged out. |

---

## Tests

- [ ] Main Flow covered (steps 1–8)
- [ ] AF-1, AF-2, AF-3 covered
- [ ] BR-01, BR-02, BR-03 covered

---

## UI Surface

- **Login Form Page:** Displays input fields for username/email and password. Includes a "Log In" button and a link to the registration page.

| Page | Access |
|------|--------|
| Login Form | Anonymous |
