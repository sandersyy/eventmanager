# UC-001: User Registration

> First-time users must register an account to create events, register for events, or submit feedback.

---

**Goal:** As an unregistered user, I want to create an account so that I can participate in the event management system.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Unregistered user
- **Secondary actors:** None

---

## Preconditions

- User is not logged in
- User is on the registration page

---

## Trigger

User clicks the "Sign Up" or "Create Account" button or navigates to the registration page.

---

## Main Flow

1. System displays the registration form with fields: username, email, password, confirm password, and full name.
2. User enters username, email, password, confirm password, and full name.
3. User clicks the "Register" button.
4. System validates all fields (required, format, password match).
5. System checks if username and email are unique.
6. System creates the user account with hashed password.
7. System confirms successful registration and prompts user to log in.
8. User is redirected to the login page.

---

## Alternative Flows

### AF-1: Required field missing

**Branches from:** Main Flow step 4
**Condition:** One or more required fields are empty.

1. System displays an error message indicating which fields are required.
2. User corrects the input.
3. Returns to Main Flow step 3.

### AF-2: Password mismatch

**Branches from:** Main Flow step 4
**Condition:** Password and confirm password fields do not match.

1. System displays an error message: "Passwords do not match."
2. User re-enters the password fields.
3. Returns to Main Flow step 3.

### AF-3: Username or email already exists

**Branches from:** Main Flow step 5
**Condition:** Username or email is already registered.

1. System displays an error message: "Username or email already in use."
2. User enters a different username or email.
3. Returns to Main Flow step 3.

### AF-4: Invalid email format

**Branches from:** Main Flow step 4
**Condition:** Email does not match standard email format.

1. System displays an error message: "Invalid email format."
2. User corrects the email.
3. Returns to Main Flow step 3.

---

## Postconditions

- **On success:** User account is created and stored in the database. User is prompted to log in.
- **On failure:** No account is created. User remains on the registration page with an error message.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | All fields (username, email, password, full name) are mandatory. |
| BR-02 | Password must be at least 6 characters long. |
| BR-03 | Username and email must be unique across all users. |
| BR-04 | Email must follow standard email format (e.g., user@example.com). |
| BR-05 | Passwords are stored as secure hashes, never in plain text. |

---

## Tests

- [ ] Main Flow covered (steps 1–8)
- [ ] AF-1, AF-2, AF-3, AF-4 covered
- [ ] BR-01, BR-02, BR-03, BR-04, BR-05 covered

---

## UI Surface

- **Registration Form Page:** Displays input fields for username, email, password, confirm password, and full name. Includes a "Register" button and a link to the login page.

| Page | Access |
|------|--------|
| Registration Form | Anonymous |
