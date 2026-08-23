# UC-003: Create Event

> Event organizers create and publish events for other users to discover and register.

---

**Goal:** As an authenticated user, I want to create an event so that others can discover and attend it.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Authenticated user (event organizer)
- **Secondary actors:** None

---

## Preconditions

- User is logged in
- User is on the "Create Event" page

---

## Trigger

User clicks the "Create Event" or "New Event" button.

---

## Main Flow

1. System displays the event creation form with fields: title, description, date/time, location, and capacity.
2. User enters the event details.
3. User clicks the "Create Event" button.
4. System validates all required fields.
5. System checks that the date/time is in the future.
6. System creates the event and associates it with the logged-in user as the organizer.
7. System stores the event in the database.
8. System confirms the event was created successfully.
9. System redirects the user to the event details page.

---

## Alternative Flows

### AF-1: Missing required field

**Branches from:** Main Flow step 4
**Condition:** One or more required fields are empty.

1. System displays an error message indicating which fields are required.
2. User fills in the missing information.
3. Returns to Main Flow step 3.

### AF-2: Invalid date/time

**Branches from:** Main Flow step 5
**Condition:** The event date/time is in the past or malformed.

1. System displays an error message: "Event date must be in the future."
2. User corrects the date/time.
3. Returns to Main Flow step 3.

### AF-3: Invalid capacity

**Branches from:** Main Flow step 4
**Condition:** Capacity is not a positive number.

1. System displays an error message: "Capacity must be a positive number."
2. User corrects the capacity.
3. Returns to Main Flow step 3.

---

## Postconditions

- **On success:** Event is created with the logged-in user as organizer. Event is visible in the event list and searchable. Event status is PUBLISHED.
- **On failure:** No event is created. User remains on the form with an error message.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | All fields (title, description, date/time, location, capacity) are mandatory. |
| BR-02 | Event date/time must be in the future at the time of creation. |
| BR-03 | Capacity must be a positive integer (greater than 0). |
| BR-04 | Title must be unique per organizer (same user cannot create two events with the same title). |
| BR-05 | The authenticated user is automatically assigned as the event organizer. |

---

## Tests

- [ ] Main Flow covered (steps 1–9)
- [ ] AF-1, AF-2, AF-3 covered
- [ ] BR-01, BR-02, BR-03, BR-04, BR-05 covered

---

## UI Surface

- **Create Event Form Page:** Displays input fields for title, description, date/time picker, location, and capacity. Includes a "Create Event" button and a "Cancel" link that returns to the home page.

| Page | Access |
|------|--------|
| Create Event Form | Authenticated |
