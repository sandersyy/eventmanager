# UC-005: Register for Event

> Authenticated users register to attend events and receive confirmation of their registration.

---

**Goal:** As an authenticated user, I want to register for an event so that I can attend it and receive confirmation.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Authenticated user (attendee)
- **Secondary actors:** None

---

## Preconditions

- User is logged in
- User is viewing an event detail page
- Event has available capacity
- User has not already registered for this event

---

## Trigger

User clicks the "Register" button on an event detail page.

---

## Main Flow

1. System displays the event details with a "Register" button.
2. User clicks the "Register" button.
3. System verifies the user is authenticated (already checked in preconditions).
4. System checks if the user is already registered for this event.
5. System checks if the event has available capacity.
6. System creates a registration record linking the user and event with status CONFIRMED.
7. System increments the attendee count for the event.
8. System displays a confirmation message: "You have successfully registered for this event."
9. System updates the event detail page to reflect the new attendee count and available slots.

---

## Alternative Flows

### AF-1: User already registered

**Branches from:** Main Flow step 4
**Condition:** User has already registered for this event.

1. System displays an error message: "You are already registered for this event."
2. User is shown their registration status and can view registered events.
3. Use case ends.

### AF-2: Event capacity reached

**Branches from:** Main Flow step 5
**Condition:** Event has reached maximum capacity.

1. System displays a message: "This event is full and cannot accept new registrations."
2. User is offered options to join a waitlist (if implemented) or view other events.
3. Use case ends.

### AF-3: User not authenticated

**Branches from:** Main Flow step 3
**Condition:** User is not logged in (should not occur due to precondition, but handled for safety).

1. System displays a prompt: "Log in to register for this event."
2. User is redirected to the login page.
3. After login, user is redirected back to the event detail page.
4. Returns to Main Flow step 2.

---

## Postconditions

- **On success:** Registration is persisted in the database with status CONFIRMED. Event attendee count is incremented. User can view the event in their registered events list.
- **On failure:** No registration is created. User receives an error message and remains on the event detail page.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | Only authenticated users can register for events. |
| BR-02 | A user can only register once per event. |
| BR-03 | Registrations are not allowed if the event capacity is full. |
| BR-04 | Registrations cannot be made for events with past dates. |
| BR-05 | Registration timestamp is recorded for audit purposes. |

---

## Tests

- [ ] Main Flow covered (steps 1–9)
- [ ] AF-1, AF-2, AF-3 covered
- [ ] BR-01, BR-02, BR-03, BR-04, BR-05 covered

---

## UI Surface

- **Event Detail Page:** Shows event title, description, date, time, location, organizer, capacity, current attendee count, available slots, and a "Register" button (or "Already Registered" message if applicable).

| Page | Access |
|------|--------|
| Event Details | Anonymous / Authenticated |
