# UC-006: Submit Feedback on Attended Event

> Registered attendees can provide feedback (rating and comments) on events they have attended.

---

**Goal:** As an authenticated user, I want to submit feedback on an event I attended so that I can share my experience with the community.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Authenticated user (event attendee)
- **Secondary actors:** None

---

## Preconditions

- User is logged in
- User has registered for and attended the event (event date has passed)
- User has not already submitted feedback for this event
- User is on the event feedback page or event detail page

---

## Trigger

User clicks the "Submit Feedback" or "Rate Event" button on an attended event.

---

## Main Flow

1. System displays the feedback form with fields: rating (1-5 stars) and optional comment.
2. User selects a rating (1-5 stars).
3. User optionally enters a comment (text field).
4. User clicks the "Submit Feedback" button.
5. System validates that a rating has been selected.
6. System creates a feedback record linking the user, event, rating, and comment.
7. System stores the feedback in the database.
8. System displays a confirmation message: "Thank you for your feedback!"
9. System redirects the user to the event detail page, which now displays the feedback along with other community feedback.

---

## Alternative Flows

### AF-1: No rating selected

**Branches from:** Main Flow step 5
**Condition:** User submits the form without selecting a rating.

1. System displays an error message: "Please select a rating."
2. User selects a rating.
3. Returns to Main Flow step 4.

### AF-2: User has already submitted feedback

**Branches from:** Main Flow step 4 (checked before processing)
**Condition:** User has previously submitted feedback for this event.

1. System displays a message: "You have already submitted feedback for this event."
2. System shows the user's existing feedback and option to edit or delete it.
3. Use case ends or branches to an edit flow.

### AF-3: Event not yet attended

**Branches from:** Main Flow step 1 (checked before displaying form)
**Condition:** Event date has not yet passed.

1. System displays a message: "You can only submit feedback after the event has ended."
2. User is redirected to the event detail page.
3. Use case ends.

---

## Postconditions

- **On success:** Feedback is persisted in the database. User's feedback is visible on the event detail page alongside other community feedback. User receives a confirmation message.
- **On failure:** No feedback is created. User remains on the feedback form with an error message or is redirected with a message.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | Only registered attendees can submit feedback for an event. |
| BR-02 | Feedback can only be submitted after the event date has passed. |
| BR-03 | A user can submit only one feedback per event. |
| BR-04 | Rating must be a number between 1 and 5 (inclusive). |
| BR-05 | Comments are optional but if provided, must be at least 10 characters long. |
| BR-06 | All feedback is publicly visible on the event detail page. |

---

## Tests

- [ ] Main Flow covered (steps 1–9)
- [ ] AF-1, AF-2, AF-3 covered
- [ ] BR-01, BR-02, BR-03, BR-04, BR-05, BR-06 covered

---

## UI Surface

- **Feedback Form:** Displays a star rating selector (1-5 stars) and an optional comment text area. Includes a "Submit Feedback" button and a "Cancel" link.
- **Event Detail Page:** Shows all submitted feedback from attendees, including username, rating, comment, and submission date. Feedback is sorted by submission date (newest first).

| Page | Access |
|------|--------|
| Feedback Form | Authenticated |
| Event Details (with Feedback) | Anonymous / Authenticated |
