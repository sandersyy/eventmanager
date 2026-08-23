# Project Context

> High-level context for the project: the problem being solved, who it's for, what's in scope, and what constraints apply.

## 1. Vision

The Event Management application enables users to create, discover, and participate in events within a community. Users can register for events, provide feedback on attended events, and stay connected with event organizers and other attendees. The app simplifies event discovery and management while building an engaged community around shared interests.

## 2. Users

- **Event Organizers:** Users who create and manage events, view attendee lists, and monitor feedback.
- **Attendees:** Users who search for events, register to attend, and provide feedback after attending an event.
- **Unauthenticated users:** Can browse public events but must sign up or log in to register or create events.

## 3. Constraints

- All data is stored within the application — no external integrations (payment, email, calendar, etc.).
- Authentication is application-based (no third-party OAuth).
- Simple, straightforward feedback model (no review moderation needed).
- Events are time-bound and associated with a single organizer.

> For technology stack and application structure details, see [`architecture.md`](architecture.md).

---

# Related Documents

- [Spec README](README.md) — process overview and workflow
- [Architecture](architecture.md) — technology stack and application structure
- [Design System](design-system.md) — theme, component usage, and visual standards
- [Use Case Template](use-cases/use-case-template.md) — template for feature specifications
