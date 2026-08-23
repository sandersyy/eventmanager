# Data Model

> Entity definitions and relationships. Evolves as features are added.

| Entity | Key Fields | Relationships |
|--------|-----------|------------------|
| User | id, username, email, password_hash, created_at, full_name | Has many Events (created), Has many Registrations, Has many Feedbacks |
| Event | id, title, description, date_time, location, organizer_id, capacity, created_at, updated_at | Belongs to User (organizer), Has many Registrations, Has many Feedbacks |
| Registration | id, user_id, event_id, registered_at, status | Belongs to User, Belongs to Event |
| Feedback | id, user_id, event_id, rating (1-5), comment, created_at | Belongs to User, Belongs to Event |
