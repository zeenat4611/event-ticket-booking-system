# Gatherly — Event ticket booking

Gatherly is a full-stack event discovery and ticket booking application built for the Incubyte technical assessment. People can discover upcoming events, filter by what matters to them, book tickets, and manage their bookings. Organizers can create and update events, add seats, and remove events from public listings.

## What it includes

- Email and password registration, secure Argon2 password hashing, and JWT sign-in.
- Regular-user and administrator roles. New public registrations always create regular users.
- Upcoming event listings with search by name, venue, category, date range, and ticket price.
- Organizer forms for adding, editing, removing, and adding seats to events.
- Multi-ticket booking with a database-side inventory check, price snapshot, booking history, and cancellation.
- A responsive React and Tailwind interface with loading placeholders, empty states, inline errors, and success notifications.
- PostgreSQL SQLAlchemy models, foreign keys, unique event codes, indexes, check constraints, and Alembic migration.
- Pytest coverage for authentication, permissions, event management, booking rules, cancellations, and concurrent booking attempts.

## Technology

**API:** Python 3.11+, FastAPI, Pydantic, SQLAlchemy 2, PostgreSQL, Alembic, PyJWT, Argon2, Pytest.  
**Web:** React, JavaScript, HTML5, CSS3, Tailwind CSS, Vite, React Router, Lucide icons, and Sonner notifications.

## Project structure

```text
backend/
  app/api/             HTTP routes and authentication dependencies
  app/core/            configuration, password hashing, and JWT helpers
  app/db/              SQLAlchemy base and database sessions
  app/models/          users, events, and bookings
  app/schemas/         request validation and response shapes
  app/services/        event and booking business rules
  alembic/             versioned database schema
  tests/               API and booking behavior tests
frontend/
  src/api/             API request helper
  src/components/      navigation and event discovery screens
  src/context/         signed-in user state
  src/pages/           login, registration, bookings, and organizer tools
prompts/               assessment conversation record
screenshots/           application screenshots for submission
```

## Run locally

### 1. Start PostgreSQL

Create a PostgreSQL database named `event_tickets`, then confirm that your local PostgreSQL server is running. For example, with `psql`:

```sql
CREATE DATABASE event_tickets;
```

### 2. Configure and start the API

From `backend/`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
```

Edit `backend/.env`: set `DATABASE_URL` to your PostgreSQL credentials and set `JWT_SECRET_KEY` to a fresh random value. Do not commit `.env`. One way to generate a key is:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

With the virtual environment active and the working directory still `backend/`, create the database tables and start the API:

```powershell
alembic upgrade head
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`; interactive API documentation is at `http://localhost:8000/docs`.

### 3. Create the first administrator

In a second terminal, activate the same backend virtual environment and run:

```powershell
python -m app.create_admin
```

The command asks for the organizer name, email, and password without placing credentials in source code. Registration through the website always creates a regular user.

### 4. Start the React app

From `frontend/`:

```powershell
npm install
Copy-Item .env.example .env
npm run dev
```

Open the local Vite address printed by the command (usually `http://localhost:5173`). `VITE_API_URL` defaults to `http://localhost:8000/api`; change it in `frontend/.env` if the API uses another address.

## Run the tests

From `backend/`, with the backend development dependencies installed:

```powershell
python -m pytest -q
```

The API tests use an isolated SQLite database to run quickly without requiring a local PostgreSQL server. The concurrency test launches simultaneous HTTP booking requests against a file-backed SQLite database; it exercises the same conditional SQL update used with PostgreSQL. PostgreSQL itself is the application's configured production database and should also be used for a final local integration run.

### Latest test report

See [backend/TEST_REPORT.md](backend/TEST_REPORT.md) for the most recent command and its actual result. The result there describes the code at the time the report was written; rerun the suite after any further changes.

## API overview

All routes use `/api`. Admin routes require a signed-in account with the `admin` role. User booking routes require the owner’s access token.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Create a regular user account |
| `POST` | `/auth/login` | Sign in and receive an access token |
| `GET` | `/auth/me` | Get the signed-in user's profile |
| `GET` | `/events` | List upcoming events |
| `GET` | `/events/search` | Search/filter upcoming events (`q`, `name`, `venue`, `category`, `date_from`, `date_to`, `min_price`, `max_price`) |
| `GET` | `/events/{id}` | View event details and seats remaining |
| `POST` | `/events` | Create an event (admin) |
| `PUT` | `/events/{id}` | Update event details (admin) |
| `DELETE` | `/events/{id}` | Remove an event from public listings while retaining bookings (admin) |
| `POST` | `/events/{id}/add-seats` | Increase event capacity (admin) |
| `POST` | `/events/{id}/book` | Book `{ "tickets": 2 }` for the signed-in user |
| `GET` | `/bookings` | List the signed-in user's booking history |
| `POST` | `/bookings/{id}/cancel` | Cancel the owner's eligible booking |

For multi-filter searches, use the query string, for example: `/api/events/search?q=festival&venue=Bengaluru&category=music&min_price=500&max_price=2000`.

## Data and booking decisions

- **Users:** email is unique. Passwords are one-way Argon2 hashes. The database constrains roles to `user` or `admin`.
- **Events:** `event_code` is unique. `available_seats` is constrained between zero and `total_seats`. Event deletion deactivates the event so a prior booking keeps a valid event reference.
- **Bookings:** a booking records the user, event, ticket count, booking time, status, and price at booking time. That price snapshot keeps existing booking totals correct if an organizer later changes the event price.
- **Concurrent bookings:** the service uses a conditional SQL update that decrements inventory only if the event is active, has not started, and still has enough seats. A failed update creates no booking. The seat change and booking insert commit in one transaction.
- **Cancellation:** a booking status update succeeds only from `confirmed`; returning seats is committed in the same transaction. Only the booking owner can cancel before the event begins.
- **Time:** event timestamps must include a timezone. Store and compare event times as UTC; the browser formats them for the visitor.

## TDD and Git workflow

The assessment expects Red–Green–Refactor. Tests are written before the behavior they specify, then run to show the failing case, followed by the smallest implementation and a passing run. Refactoring follows once the tests are green. Keep each stage visible with small, descriptive commits. For commits that used AI, include a co-author trailer after the commit description, with two blank lines before it. For this project, the configured trailer is:

```text
Co-authored-by: ChatGPT <AI@users.noreply.github.com>
```

The assessment requires a new repository whose first commit is dated after the assessment was received. Verify that timing before submitting. The repository was initialized fresh in this workspace.

## My AI Usage

I used ChatGPT through OpenAI Codex as a pair-programming assistant for this assessment. I used it to turn the assessment into an implementation plan, draft the initial API tests and project structure, work through the inventory race condition, and build the React page layout and styles. I also used it to explain the database and API design in beginner-friendly terms.

AI support helped me move from requirements to a working starting point and raised edge cases I needed to consider, such as duplicate event codes, safe seat restoration, and concurrent requests. I am responsible for reviewing the implementation, rerunning the tests, and being able to explain each design choice in my own words before I submit or discuss the project. The complete conversation record for this assessment is kept in `prompts/`.

## Assessment submission checklist

- [ ] Review the code and make sure you can explain the model relationships, JWT flow, and conditional seat update.
- [ ] Run the backend tests against the final code and save the actual output in `backend/TEST_REPORT.md`.
- [ ] Start PostgreSQL, migrate the database, create an admin, and exercise user and admin flows end to end.
- [ ] Capture clear screenshots of the home page, event details, bookings, and admin dashboard in `screenshots/`.
- [ ] Keep the complete, unedited Codex conversation history in `prompts/`; retain all sessions used for this assessment.
- [ ] Check AI co-author trailers and commit history.
- [ ] Submit a public Git repository or create and verify a Git bundle.

## License

This project was created for the Incubyte technical assessment. Add a license only if you choose to publish the repository under one.
