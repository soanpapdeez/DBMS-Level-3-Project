# Digital Event Ticket Reservation & Anti-Scalping Engine

**DBMS Level 3 Project**  
**Team:** Sujay P Nayak and Sohan MR

A web-based event ticket reservation application with database-enforced ticketing rules and a behaviour-based anti-scalping engine. Users can discover events, select seats, hold seats temporarily, complete a simulated checkout, and manage tickets. The anti-scalping component records purchase attempts, calculates a risk score, and classifies booking attempts as **ALLOW**, **REVIEW**, or **BLOCK**.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Database Design](#database-design)
- [Anti-Scalping and Risk Scoring](#anti-scalping-and-risk-scoring)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup and Installation](#setup-and-installation)
- [Environment Variables](#environment-variables)
- [Database Initialization](#database-initialization)
- [Run the Application](#run-the-application)
- [Testing the Anti-Scalping Engine](#testing-the-anti-scalping-engine)
- [Important API Routes](#important-api-routes)
- [Database Concepts Demonstrated](#database-concepts-demonstrated)
- [Project Documentation and Diagrams](#project-documentation-and-diagrams)
- [Notes and Limitations](#notes-and-limitations)
- [Team Contributions](#team-contributions)

---

## Project Overview

Online ticketing platforms can be affected by bulk purchasing, automated booking attempts, unfair resale prices, and repeated ticket transfers. These behaviours can reduce the availability of tickets for genuine customers.

This project addresses the problem through two complementary parts:

1. **Ticket reservation system:** manages users, events, venues, seats, bookings, payments, and tickets.
2. **Anti-scalping engine:** applies purchase limits and resale/transfer restrictions, records purchase behaviour, and evaluates suspicious booking attempts.

The application uses **PostgreSQL** for structured transactional data and **MongoDB** for purchase-attempt telemetry. The Next.js backend connects the frontend to both databases.

## Features

### Ticket Reservation

- User registration, login, logout, and session-based authentication.
- Browse and search published events.
- View event details, venue information, and seat availability.
- Temporarily hold selected seats for five minutes.
- Complete a simulated checkout.
- Generate booking and ticket records after a successful simulated payment.
- View tickets belonging to the logged-in user.

### Anti-Scalping and Fair Resale

- Record ticket purchase attempts in MongoDB.
- Calculate risk using attempt frequency, shared device fingerprints, shared IP addresses, and rejected attempts.
- Classify attempts as ALLOW, REVIEW, or BLOCK.
- Send REVIEW bookings to an administrator review queue.
- Enforce a maximum number of tickets per user.
- Enforce resale price caps and resale cut-off times.
- Restrict the number and timing of ticket transfers.
- Record violations and automatically flag accounts after repeated violations.

### Other Functionality

- Event waitlist support.
- Admin APIs for pending booking reviews, flagged accounts, and suspicious fraud signals.
- SQL views for event availability, flagged users, and resale reporting.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 16 / React 19 | Web application, frontend pages, and API route handlers |
| TypeScript | Application implementation |
| PostgreSQL 17 | Relational data and transactional booking operations |
| MongoDB 8 / MongoDB Atlas | Purchase-attempt records and behavioural risk signals |
| Node.js | JavaScript runtime |
| `pg` | PostgreSQL client for Node.js |
| `mongodb` | MongoDB Node.js driver |
| `jose` | JWT/session token support |
| `bcryptjs` | Password hashing |
| Docker Compose | Optional local PostgreSQL and MongoDB services |
| Tailwind CSS 4 | Application styling |

---

## System Architecture

The application follows a three-layer request flow:

1. **Frontend:** the browser displays pages and collects user input.
2. **Next.js backend:** API route handlers validate requests, check sessions and permissions, execute application logic, and return JSON responses.
3. **Database/service layer:** backend helpers connect to PostgreSQL and MongoDB.

The browser communicates with the Next.js application; it does not connect directly to either database.

### Database responsibilities

**PostgreSQL** is the source of truth for relational and transactional records, including users, events, seats, bookings, tickets, payments, resale listings, transfers, violations, and flagged accounts.

**MongoDB** stores purchase-attempt telemetry used by the risk engine. The current `purchase_attempts` documents include fields such as `userId`, `eventId`, `ip`, `deviceFingerprint`, `timestamp`, `attemptsPerMinute`, and `outcome`.

---

## Database Design

### PostgreSQL

The relational schema is defined in `db/schema.sql`. It includes tables for:

- `roles`
- `users`
- `venues`
- `events`
- `seat_categories`
- `seats`
- `bookings`
- `tickets`
- `purchase_limits`
- `resale_listings`
- `ticket_transfers`
- `payments`
- `violations`
- `flagged_accounts`
- `waitlist`

The booking-review migration adds the `booking_reviews` table, which stores suspicious booking requests awaiting administrator action.

Primary keys, foreign keys, unique constraints, check constraints, indexes, and transactions help maintain data integrity.

### MongoDB

The anti-scalping engine uses the `purchase_attempts` collection. Indexes are created for:

- `userId` and `timestamp`
- `ip` and `timestamp`
- `deviceFingerprint` and `timestamp`
- `outcome` and `timestamp`
- `eventId` and `timestamp`

These indexes support queries over recent attempts and suspicious activity.

---

## Anti-Scalping and Risk Scoring

The risk calculation is implemented in `lib/antiScalping.ts`.

| Suspicious signal | Condition | Risk points |
|---|---|---:|
| High purchase-attempt frequency | 10 or more attempts by the same user in one minute | 40 |
| Shared device fingerprint | Same device fingerprint associated with 3 or more distinct accounts in 24 hours | 30 |
| Shared IP address | Same IP address associated with 5 or more distinct accounts in 24 hours | 25 |
| Repeated rejected attempts | 5 or more rejected attempts by the same user in 10 minutes | 15 |

The total score is capped at 100.

| Risk score | Decision | Booking behaviour |
|---:|---|---|
| 0–49 | **ALLOW** | The request proceeds to the normal booking operation. |
| 50–79 | **REVIEW** | The request is saved for administrator review; it is not immediately confirmed. |
| 80–100 | **BLOCK** | The booking request is rejected. |

### Risk-score storage

The risk score is calculated by the backend from MongoDB purchase-attempt records. The current `purchase_attempts` documents store the behavioural input data and attempt outcome; they do **not** store a separate `riskScore` field.

For a REVIEW decision, the score is saved in PostgreSQL in `booking_reviews.risk_score`. The booking API also returns the score in its JSON response.

### Booking API decision flow

1. The booking route authenticates the user and validates the booking request.
2. The backend records the purchase attempt in MongoDB.
3. The anti-scalping service calculates the risk score and decision.
4. **BLOCK:** the route returns HTTP `403`.
5. **REVIEW:** the request is inserted into PostgreSQL `booking_reviews` and the route returns HTTP `202`.
6. **ALLOW:** the route invokes the PostgreSQL `book_tickets()` procedure.
7. If the MongoDB risk-check path fails, the route returns a service-unavailable response rather than silently skipping the risk check.

---

## Project Structure

```text
ticket-engine/
├── app/
│   ├── api/
│   │   ├── admin/
│   │   │   ├── booking-reviews/route.ts
│   │   │   ├── flagged-accounts/route.ts
│   │   │   └── fraud-signals/route.ts
│   │   ├── anti-scalping/route.ts
│   │   ├── auth/
│   │   │   ├── login/route.ts
│   │   │   ├── logout/route.ts
│   │   │   ├── me/route.ts
│   │   │   └── register/route.ts
│   │   ├── bookings/route.ts
│   │   ├── events/
│   │   │   ├── [id]/route.ts
│   │   │   ├── [id]/hold/route.ts
│   │   │   ├── [id]/seats/route.ts
│   │   │   └── route.ts
│   │   ├── me/tickets/route.ts
│   │   ├── resale/route.ts
│   │   └── waitlist/route.ts
│   ├── checkout/page.tsx
│   ├── events/[id]/page.tsx
│   ├── login/page.tsx
│   ├── register/page.tsx
│   ├── resale/page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── db/
│   ├── migrations/
│   │   └── booking_reviews.sql
│   ├── procedures.sql
│   ├── queries.sql
│   ├── schema.sql
│   ├── seed-test-data.sql
│   ├── seed.sql
│   └── triggers.sql
├── docs/
│   ├── architecture.png
│   ├── booking-flow.png
│   ├── design.md
│   ├── Digital Ticket Reservation ER Diagram.png
│   └── relational schema.png
├── lib/
│   ├── antiScalping.ts
│   ├── auth.ts
│   ├── db.ts
│   ├── mongo.ts
│   └── session.ts
├── test-antiscalping.ts
├── test-block.ts
├── test-review-score.ts
├── test-review.ts
├── docker-compose.yml
├── .env.example
├── package.json
└── README.md
```

---

## Prerequisites

Install the following before running the project:

- Node.js 20.19 or later
- npm
- PostgreSQL 17, or Docker with Docker Compose
- MongoDB 8, MongoDB Atlas, or Docker with Docker Compose
- Git (recommended)

Check the installed versions:

```bash
node --version
npm --version
docker --version
docker compose version
```

Docker is optional if PostgreSQL and MongoDB are already running and accessible.

---

## Setup and Installation

### 1. Clone the repository

```bash
git clone <REPOSITORY_URL>
cd ticket-engine
```

Replace `<REPOSITORY_URL>` with the project's Git repository URL.

### 2. Install dependencies

```bash
npm install
```

### 3. Create the environment file

Copy the example environment file:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env.local
```

**macOS / Linux**
```bash
cp .env.example .env.local
```

Edit `.env.local` and configure the database connection strings and a secure JWT secret. See [Environment Variables](#environment-variables).

### 4. Start local databases with Docker Compose

If using the supplied local Docker configuration:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

This starts PostgreSQL on port `5432` and MongoDB on port `27017`.

---

## Environment Variables

The `.env.example` file contains:

```env
DATABASE_URL=postgres://ticket:ticket@localhost:5432/ticket_engine
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=ticket_engine
JWT_SECRET=replace-with-a-long-random-string
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `MONGODB_URI` | MongoDB connection string; use the Atlas connection URI when using MongoDB Atlas |
| `MONGODB_DB` | MongoDB database name; this project uses `ticket_engine` |
| `JWT_SECRET` | Long, random secret used by the authentication/session implementation |

For MongoDB Atlas, replace the local `MONGODB_URI` with the connection URI copied from your Atlas cluster. Keep the database name as `ticket_engine` unless the application is intentionally configured to use another database.

**Security:** Never commit `.env.local`, database passwords, Atlas credentials, or production secrets to Git. Do not share your connection URI publicly. In MongoDB Atlas, allow network access only from the IP addresses that need to connect.

---

## Database Initialization

Run the SQL files in the following order. The commands below assume the supplied Docker Compose service names and database credentials.

### 1. Create the relational schema

```bash
docker compose exec -T postgres psql -U ticket -d ticket_engine -v ON_ERROR_STOP=1 < db/schema.sql
```

### 2. Create stored procedures and functions

```bash
docker compose exec -T postgres psql -U ticket -d ticket_engine -v ON_ERROR_STOP=1 < db/procedures.sql
```

### 3. Create triggers

```bash
docker compose exec -T postgres psql -U ticket -d ticket_engine -v ON_ERROR_STOP=1 < db/triggers.sql
```

### 4. Insert sample data

```bash
docker compose exec -T postgres psql -U ticket -d ticket_engine -v ON_ERROR_STOP=1 < db/seed.sql
```

### 5. Add the booking-review table

```bash
docker compose exec -T postgres psql -U ticket -d ticket_engine -v ON_ERROR_STOP=1 < db/migrations/booking_reviews.sql
```

The booking-review migration depends on the `users`, `events`, and `bookings` tables, so apply it after `schema.sql`. It can be run after the other schema setup and seed steps.

### 6. Optional test data

`db/seed-test-data.sql` contains additional test data. Inspect it before running it in a shared or production database.

If you use an externally hosted PostgreSQL database rather than Docker, run these SQL files using `psql` or a PostgreSQL GUI client, in the same dependency order.

---

## Run the Application

Start the Next.js development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

For a production build:

```bash
npm run build
npm run start
```

Run ESLint:

```bash
npm run lint
```

---

## Testing the Anti-Scalping Engine

The repository contains scripts for targeted risk-scoring tests:

| Test file | Purpose |
|---|---|
| `test-antiscalping.ts` | Exercises the anti-scalping score calculation. |
| `test-review.ts` | Prepares a REVIEW test scenario. |
| `test-review-score.ts` | Exercises a controlled scenario that produces a REVIEW score. |
| `test-block.ts` | Exercises a high-risk BLOCK scenario. |

Run a script from the project root with `tsx` if it is available in your development environment. The repository's `package.json` does not currently define a `tsx` dependency or test scripts, so install/use `tsx` separately if needed:

```bash
npx tsx test-antiscalping.ts
npx tsx test-review-score.ts
npx tsx test-block.ts
```

The previously verified controlled scenarios produced:

- Risk score `70` → `REVIEW`
- Risk score `100` → `BLOCK`

These scripts can insert test records into MongoDB. Use a development/test database, not production data.

### Verify MongoDB connectivity

From the project root, the application's MongoDB helper can be tested with:

```bash
npx tsx -e "import { getMongoDb } from './lib/mongo'; (async () => { const db = await getMongoDb(); const result = await db.command({ ping: 1 }); console.log('MONGODB CONNECTED:', result); console.log('DATABASE:', db.databaseName); process.exit(0); })().catch(e => { console.error(e); process.exit(1); });"
```

Expected successful ping response:

```text
MONGODB CONNECTED: { ok: 1 }
DATABASE: ticket_engine
```

This command requires the environment variables from `.env.local` to be available to the process.

---

## Important API Routes

The following route handlers are present in the project:

| Route | Method(s) | Purpose |
|---|---|---|
| `/api/auth/register` | POST | Register a user |
| `/api/auth/login` | POST | Authenticate a user |
| `/api/auth/logout` | POST | End the current session |
| `/api/auth/me` | GET | Retrieve the current session user |
| `/api/events` | GET | Retrieve/search events |
| `/api/events/[id]` | GET | Retrieve an event |
| `/api/events/[id]/seats` | GET | Retrieve event seat information |
| `/api/events/[id]/hold` | POST | Hold selected seats |
| `/api/bookings` | POST | Submit a booking request and run anti-scalping checks |
| `/api/me/tickets` | GET | Retrieve the current user's tickets |
| `/api/resale` | GET, POST, DELETE | Retrieve, create, or cancel resale listings |
| `/api/waitlist` | Route handler | Waitlist operations |
| `/api/anti-scalping` | Route handler | Anti-scalping information/operations |
| `/api/admin/booking-reviews` | GET, PATCH | Admin-only pending review retrieval and review decisions |
| `/api/admin/flagged-accounts` | Route handler | Admin flagged-account operations |
| `/api/admin/fraud-signals` | Route handler | Retrieve suspicious IP/device signals |

The API route handlers perform their own session/role checks where required. Refer to the corresponding `route.ts` file for exact request and response formats.

---

## Database Concepts Demonstrated

This project demonstrates the following DBMS concepts:

- **DDL:** `CREATE TABLE`, `CREATE INDEX`, `CREATE UNIQUE INDEX`, and `CREATE VIEW`.
- **DML:** `INSERT` and `UPDATE` statements in seed scripts, procedures, and trigger functions.
- **JOIN:** combines related records across relational tables.
- **CROSS JOIN:** used in `db/seed.sql` to generate combinations for event, category, and seat seed data.
- **Stored procedure:** `book_tickets()`.
- **Functions:** `hold_seats()`, `buy_resale()`, `get_event_resale_listings()`, and `get_ticket_transfer_history()`.
- **Triggers:** purchase-limit enforcement, resale-rule enforcement, transfer-rule enforcement, and automatic account flagging after repeated violations.
- **Views:** `v_event_availability`, `v_flagged_users`, and `v_resale_report`.
- **Constraints:** primary keys, foreign keys, unique constraints, check constraints, and defaults.
- **Transactions and locking:** used to protect seat holding, booking, resale, and concurrent operations.
- **NoSQL document storage:** MongoDB purchase-attempt records and aggregation queries for suspicious sources.

### Main SQL files

| File | Contents |
|---|---|
| `db/schema.sql` | Tables, constraints, indexes, and views |
| `db/seed.sql` | Main development seed data |
| `db/seed-test-data.sql` | Additional test data |
| `db/queries.sql` | Important read queries |
| `db/procedures.sql` | Booking/resale procedures and functions |
| `db/triggers.sql` | Anti-scalping and resale trigger functions/triggers |
| `db/migrations/booking_reviews.sql` | Booking-review table and indexes |

---

## Project Documentation and Diagrams

The `docs/` directory contains:

- `design.md` – system design and database design details.
- `architecture.png` – system architecture diagram.
- `booking-flow.png` – booking workflow diagram.
- `Digital Ticket Reservation ER Diagram.png` – ER diagram.
- `relational schema.png` – relational schema diagram.

---

## Notes and Limitations

- Payment is simulated; the application is not connected to a live payment gateway.
- MongoDB stores purchase-attempt telemetry. The current implementation calculates the risk score in the backend and does not add a separate `riskScore` field to each `purchase_attempts` document.
- A REVIEW score is persisted in PostgreSQL in `booking_reviews.risk_score`.
- The anti-scalping thresholds are rule-based thresholds implemented in `lib/antiScalping.ts`; this is not a machine-learning model.
- The test scripts are intended for controlled development/testing and may create records in the configured MongoDB database.
- The local Docker Compose credentials are for development only. Use secure credentials and appropriate network restrictions outside local development.

---

## Team Contributions

The project design and SQL files identify the following areas of work:

### Sujay P Nayak

- Core ticket booking workflow and related relational schema.
- Event, venue, user, seat, booking, ticket, and payment functionality.
- Seat holding and booking operations.

### Sohan MR

- Anti-scalping and resale-related database design.
- Purchase limits, resale listings, ticket transfers, violations, flagged accounts, and waitlist-related schema components.
- Anti-scalping triggers and resale functions.
- MongoDB purchase-attempt logging and risk-scoring integration.
- ALLOW / REVIEW / BLOCK decision flow and administrator booking-review backend.

---

## License

This repository is an academic DBMS project. No separate open-source license is specified in the supplied project files.
