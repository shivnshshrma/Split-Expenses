# Split-Expenses Roadmap

A backend service for splitting shared bills in a group. It handles itemized bills, where each item has its own participants and its own tax. It keeps a shared, persistent record of group balances and settlements.

**Target:** a finished, tested and deployed v1 backend by **February 2027**.

---

## Scope

### In scope for v1
- Itemized bills: each item has its own participants and its own tax (for example, VAT on drinks and GST on food).
- Per-group balances and debt simplification.
- Recorded settlements.
- Natural-language bill input: Claude parses text into a structured bill. The split engine does all the math.
- Tests, Docker, CI and a deployment.

### Out of scope for v1 (future work)
These items are deferred. They stay here as design notes for later work and for system design discussions.
- Mobile app (Expo React Native is the likely choice).
- Offline-first storage and end-to-end encrypted sync.
- UPI deep links (`upi://pay`) and push notifications.
- Personal lending and borrower insights.
- Receipt image extraction.

### Design rules
- The FastAPI + PostgreSQL backend is the source of truth.
- Store money as `Decimal` or integer paise. Never use `float` for money.
- Claude only extracts data. Deterministic, tested code does all calculations.

---

## Phase 0: Foundation ✅

- [x] Auth: signup, login (JWT), and `GET /me`. Passwords are hashed with bcrypt.
- [x] Users: update profile, search users.
- [x] Groups: create, list, get, add member, remove member.
- [x] Local PostgreSQL database (moved from Supabase).
- [x] Alembic migrations (replaced `create_all`).
- [x] Basic equal, exact and percentage split function, with unit tests.

## Phase 1: Itemized Bill Engine (current focus)

- [ ] Design the bill model: payer(s), items, item participants, tax per item, and group link.
- [ ] Add the Alembic migration for the new tables.
- [ ] Change money fields from `float` to `Decimal` in schemas and services.
- [ ] Implement the split engine for itemized bills, including tax per item and rounding remainders.
- [ ] Keep equal, exact and percentage splits as options for each item.
- [ ] Unit tests: rounding, tax, one person paying for their own items, invalid input.

## Phase 2: Balances, Debt Simplification and Settlements

- [ ] Calculate the net balance for each member of a group.
- [ ] Implement debt simplification to minimize the number of payments.
- [ ] Record settlements and apply them to balances.
- [ ] Unit tests for groups with several people.

## Phase 3: API

- [ ] Endpoints to create, list, edit and delete bills in a group.
- [ ] Endpoints for group balances, suggested settlements and recording a settlement.
- [ ] Authorization checks: only group members can read or change group data.
- [ ] Consistent request and response schemas and error responses.
- [ ] Fix the known security issues (`fix/security-bugs`).
- [ ] Integration tests against a test database.

## Phase 4: Natural-Language Bill Input (Claude)

- [ ] Endpoint that takes text such as "Pizza 800 for me, Rahul and Priya. Beer 600 for Rahul and me. 18% GST on food."
- [ ] Claude returns structured output that is validated with Pydantic against the bill schema.
- [ ] Handle bad or incomplete model output: return a clear error or ask for clarification.
- [ ] Build an eval set of example inputs with expected bills, and measure accuracy.

## Phase 5: Production Readiness

- [ ] Dockerfile and `docker-compose` (API + PostgreSQL).
- [ ] CI: run tests and lint on each pull request.
- [ ] Structured logging and CORS configuration.
- [ ] Deploy the API to a public host.
- [ ] README: setup steps, environment variables, an architecture diagram and API examples.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| API | FastAPI (Python) |
| Database | PostgreSQL + SQLAlchemy |
| Migrations | Alembic |
| Auth | JWT (`python-jose`) + bcrypt |
| AI parsing | Claude API with structured output |
| Testing | pytest |
| Packaging | uv, Docker |
