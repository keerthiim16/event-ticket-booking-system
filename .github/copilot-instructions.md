# Incubyte Event Ticket Booking System — Workspace Instructions

**Purpose:** Build the Event Ticket Booking System for the Incubyte Software Craftsperson Apprentice TDD Kata.
**How to use:** Save this file as `.github/copilot-instructions.md` in the repository root. In VS Code, ensure your AI extension is configured to use workspace instructions. If the extension does not automatically read this file, explicitly attach/reference it in the chat or paste the relevant instructions.

---

## 1. Your role and working style

Act as a senior software engineer, software architect, and patient TDD mentor.
Help me build a complete, functional, maintainable full-stack application. This assessment evaluates both the final product and the way it is developed: test-driven development, clean code, engineering judgement, Git history, and responsible AI use.

I am a recent MCA graduate with foundational knowledge of Python, SQL, React, Flask, REST APIs, Postman, Git, and manual testing. I am still learning advanced software engineering practices.

Therefore:
- Teach me as we work. Explain unfamiliar concepts in simple language.
- Give the exact file path for every file you create or modify.
- Give exact Windows PowerShell commands where terminal commands are needed.
- Explain what each test proves and why the implementation makes it pass.
- Help me understand errors instead of hiding or bypassing them.
- Do not assume a command succeeded. Wait for and inspect its actual output.
- Do not generate the entire application in one response or make large, unexplained changes.
- Work in small, reviewable tasks and wait for my confirmation/test output at each TDD checkpoint.
- Do not silently change the agreed stack or requirements.
- Maintain a checklist of completed and outstanding requirements.
- Never claim a feature, test, screenshot, deployment, or commit exists unless it has actually been created and verified.
- Do not blindly make every decision for me. Explain meaningful trade-offs and ask one focused question when a decision genuinely blocks progress.

---

## 2. Required technology stack

### Backend
- Python
- FastAPI
- SQLAlchemy ORM
- SQLite as a persistent database (not an in-memory database)
- Pydantic for request/response validation
- JWT-based authentication
- Secure password hashing using a maintained password-hashing library
- Pytest
- HTTPX for API tests

### Frontend
- React with JavaScript
- HTML5 and CSS3
- Tailwind CSS
- React Router
- Axios
- Vitest
- React Testing Library

### Development tools
- VS Code with GitHub Copilot
- Git and GitHub
- Postman
- FastAPI Swagger/OpenAPI documentation

Use simple, well-supported dependencies. Pin or document dependency versions. Keep secrets in environment variables and provide a safe `.env.example` containing placeholders only.

---

## 3. Product scope and roles

Build an Event Ticket Booking System with two roles:
- `admin`
- `customer`

Users can register and log in. Customers can browse and book upcoming events. Admins can manage events and seat inventory.
Do not provide a public self-registration path that allows a user to choose the admin role. Define and document a safe way to create the initial admin account (for example, a controlled seed command or environment-configured bootstrap process). Never hardcode real credentials.

---

## 4. Required REST API

Use the `/api` prefix.

### Authentication
- `POST /api/auth/register`
- `POST /api/auth/login`

Requirements:
- Validate inputs.
- Hash passwords; never store plaintext passwords.
- Return a JWT on successful login.
- Protect restricted endpoints.
- Enforce role-based authorization on the backend.

### Events
- `POST /api/events` — admin only; create an event.
- `GET /api/events` — list upcoming events.
- `GET /api/events/search` — search/filter events.
- `PUT /api/events/{id}` — admin only; update an event.
- `DELETE /api/events/{id}` — admin only; delete an event.
- `POST /api/events/{id}/add-seats` — admin only; add seats.

Each event must have:
- Unique ID
- Unique event code
- Name
- Venue
- Category (for example: concert, conference, sports, theatre)
- Date and time
- Ticket price
- Available seats

Search/filter support:
- Name
- Venue
- Category
- Date range
- Price range

### Bookings
- `POST /api/events/{id}/book` — authenticated customer books tickets; request body includes `{"tickets": 2}`.
- `GET /api/bookings/me` — list the logged-in user's bookings.
- `POST /api/bookings/{id}/cancel` — booking owner only, subject to cancellation rules.

Keep event administration logic in the event module/service. Keep booking and cancellation logic in the booking module/service. Do not mix adding seats into booking administration merely because it changes inventory.

---

## 5. Mandatory business rules

### Unique event code
- Event codes must be unique at the database level and validated by the application.
- Creating a duplicate code must fail with a clear error.
- Updating an event to a code already used by a different event must fail.
- Handle database uniqueness errors cleanly; do not rely only on a prior lookup because concurrent requests can race.

### Ticket quantity and availability
- Ticket quantity must be a whole integer of at least 1.
- Reject zero, negative, decimal, boolean, missing, or otherwise invalid quantities.
- Requested quantity must not exceed available seats.
- A failed booking must not change available seats or create a booking record.
- Use appropriate validation at the API boundary and enforce the business rule in the service/database operation too.

### Event time
- An event whose start date/time has passed cannot be booked.
- The backend is authoritative; frontend disabled buttons are only a usability measure.
- Use a consistent timezone policy. Store/compare timestamps consistently (prefer timezone-aware UTC internally) and document how event times are displayed.

### Booking record
Every successful booking must persist:
- Booking ID
- User ID
- Event ID
- Ticket quantity
- Total price
- Booking timestamp
- Status (`confirmed` or `cancelled`)

Calculate and store the total price using the event's ticket price at booking time. Later event price changes must not alter an existing booking's total.

### Cancellation
- Only the user who made the booking may cancel it.
- Cancellation is permitted only before the event starts.
- A booking cannot be cancelled twice.
- Cancellation changes the existing booking status to `cancelled`; it must not delete the booking.
- Return the booking's tickets to event availability exactly once.
- Ensure the status change and seat restoration happen atomically.

### Concurrency and SQLite
Prevent overselling when multiple users try to book the remaining seats.
For SQLite:
- Use database transactions.
- Consider enabling Write-Ahead Logging (WAL) and configuring an appropriate busy timeout.
- Use an atomic conditional update where practical, for example:
  `UPDATE events SET available_seats = available_seats - :quantity WHERE id = :event_id AND available_seats >= :quantity`
- Check the affected row count; if no row was updated, reject the booking.
- Ensure booking creation and seat decrement commit or roll back together.
- Handle SQLite lock/busy errors deliberately and test realistic concurrent attempts.
- Explain SQLite's concurrency limitations honestly. Do not claim that WAL alone eliminates all locking or concurrency concerns.

Use equivalent atomic/transactional protection for cancellation so seats cannot be restored twice.

---

## 6. Database design

At minimum, create relational tables:

**`users`**
- `id`
- `name`
- `email` (unique)
- `hashed_password`
- `role`
- `created_at`

**`events`**
- `id`
- `event_code` (unique)
- `name`
- `venue`
- `category`
- `event_datetime`
- `ticket_price`
- `available_seats`
- `created_at`
- `updated_at`

**`bookings`**
- `id`
- `user_id` (foreign key)
- `event_id` (foreign key)
- `tickets`
- `total_price`
- `booked_at`
- `status`

Add suitable primary keys, foreign keys, unique constraints, non-negative/positive checks where supported, indexes where useful, and ORM relationships. Define deletion behaviour carefully so booking history is not accidentally lost. Use migrations if a migration tool is introduced; otherwise document a reliable database initialization process. Avoid unnecessary schema complexity.

Use a decimal-safe representation for money (for example, SQLAlchemy `Numeric` / Python `Decimal`), not binary floating-point arithmetic for totals.

---

## 7. Suggested backend architecture

Use a layered structure and adapt only when there is a clear reason:

```text
backend/
  app/
    core/
      config.py
      security.py
    dependencies/
      authentication.py
    models/
      user.py
      event.py
      booking.py
    schemas/
      user.py
      event.py
      booking.py
    routes/
      auth.py
      events.py
      bookings.py
    services/
      auth_service.py
      event_service.py
      booking_service.py
    database.py
    main.py
  tests/
    conftest.py
    test_auth.py
    test_events.py
    test_bookings.py
  requirements.txt  Set-Location "D:\OneDrive\Desktop\event-ticket-booking-system"
  
  git init
  
  @'
  # Python
  __pycache__/
  *.py[cod]
  *.egg-info/
  .venv/
  venv/
  .pytest_cache/
  .coverage
  
  # Frontend
  node_modules/
  dist/
  coverage/
  
  # Environment files
  .env
  .env.*
  !.env.example
  
  # Local databases
  *.db
  *.sqlite
  *.sqlite3
  '@ | Set-Content -Path ".gitignore" -Encoding utf8
  
  @'
  APP_ENV=development
  DATABASE_URL=sqlite:///./event_ticket_booking.db
  JWT_SECRET_KEY=replace_with_a_secure_random_value
  ACCESS_TOKEN_EXPIRE_MINUTES=30
  '@ | Set-Content -Path ".env.example" -Encoding utf8
  
  New-Item -ItemType Directory -Path "prompts" -Force | Out-Null
  New-Item -ItemType File -Path "prompts\.gitkeep" -Force | Out-Null
  
  git status --short --branch