# UC-004: Search Events

> Users can search and filter the event catalog to find events matching their interests.

---

**Goal:** As a user, I want to search for events so that I can find ones matching my interests.

**Status:** Pending
**Date:** [YYYY-MM-DD]

---

## Actors

- **Primary actor:** Any user (anonymous or authenticated)
- **Secondary actors:** None

---

## Preconditions

- User is on the events list/search page
- At least one event exists in the system

---

## Trigger

User enters a search query or applies filters to browse events.

---

## Main Flow

1. System displays the events search/listing page with a search bar and filter options.
2. User enters a search keyword (optional) and/or selects filter criteria (location, date range, organizer).
3. User clicks the "Search" button or filter criteria automatically trigger a search.
4. System retrieves events matching the search and filter criteria.
5. System displays the matching events in a list with title, date, location, organizer name, and available slots.
6. User clicks on an event to view its full details.
7. System displays the event detail page with description, all attendee count, and a "Register" button (if user is authenticated) or "Log In to Register" prompt.

---

## Alternative Flows

### AF-1: No results found

**Branches from:** Main Flow step 4
**Condition:** No events match the search or filter criteria.

1. System displays a message: "No events found matching your search."
2. User modifies the search or filters.
3. Returns to Main Flow step 3.

### AF-2: Empty search

**Branches from:** Main Flow step 3
**Condition:** User clicks search without entering a keyword or filter criteria.

1. System displays all upcoming events.
2. Returns to Main Flow step 5.

---

## Postconditions

- **On success:** User sees a filtered list of events or full event details based on their selection.
- **On failure:** User sees an error or "no results" message and can retry.

---

## Business Rules

| ID | Rule |
|----|------|
| BR-01 | Search is case-insensitive and matches keywords in title, description, and location. |
| BR-02 | Only upcoming events (date/time in the future) are displayed. |
| BR-03 | Events are sorted by date (earliest first) by default. |
| BR-04 | Anonymous users can search and view event details but cannot register. |
| BR-05 | Available slots are calculated as capacity minus current registration count. |

---

## Tests

- [ ] Main Flow covered (steps 1–7)
- [ ] AF-1, AF-2 covered
- [ ] BR-01, BR-02, BR-03, BR-04, BR-05 covered

---

## UI Surface

- **Events Search/List Page:** Displays a search bar, filter options (location, date range, organizer), and a list of events with summary information (title, date, location, organizer, available slots). Clicking an event shows its full details.

| Page | Access |
|------|--------|
| Events List | Anonymous / Authenticated |
| Event Details | Anonymous / Authenticated |
