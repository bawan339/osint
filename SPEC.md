Build Spec: Department Ops System (LAN, Dark Pro UI)
Goal

Create a fast, secure LAN web application for a department to manage:

Requests (e.g., phone/IP information requests),

Tasks (admin-assigned, multi-assignee, with statuses),

Information (records about persons and groups).

The system supports three roles with strict permissions:

MAIN_ADMIN: full access to everything.

TEAM_ADMIN: restricted to their team scope for tasks/requests; can still view all Information entries; can run monthly reports.

USER: regular users; can submit Requests, create Information entries, and update the status of their assigned tasks only.

Must use FastAPI (Python) + PostgreSQL + Next.js/React with a Dark Pro UI theme consistent with the Face Recognition web app we built (dark, sleek, modern, responsive).

Non-Functional

On a local network for 20–50 concurrent users.

Low latency: indexed queries, efficient pagination, async I/O, connection pooling.

Security: Argon2id password hashing, server-side sessions, RBAC, audit logging, input validation.

Time zone: store timestamps as UTC in DB; display in Asia/Baghdad in UI.

Accessibility & UX: keyboard-navigable, clear focus states, instant feedback via optimistic UI where safe.

Deploy: Nginx → Gunicorn+Uvicorn (FastAPI) + Next.js next start. Optional pgbouncer. Backups + migrations (Alembic).

Tech Stack (fixed)

Backend: FastAPI (async), Python 3.11+, Pydantic v2, SQLAlchemy 2.x (async with asyncpg), Alembic migrations.

DB: PostgreSQL 15+ with extensions: pg_trgm, uuid-ossp, citext, unaccent.

Frontend: Next.js (App Router), React 18, TailwindCSS + shadcn/ui, TanStack Query, Zod for client schemas.

Auth: Server-side session stored in Postgres (sessions table) with a signed, HttpOnly, SameSite=Lax cookie (name sid).

Caching/Jobs: Start without Redis; if needed later, add Redis for short-TTL cache and background jobs. Reports use SQL/materialized views first.

Roles and Permission Model

MAIN_ADMIN

CRUD on users/teams.

Full CRUD on tasks, assignments, requests, information.

View all and export monthly reports for any/all users and teams.

TEAM_ADMIN

CRUD tasks scoped to own team (create tasks, assign to team members, edit task details).

Read/triage requests scoped to own team; can create requests for own team’s users.

View all Information entries (any author).

Run monthly reports for own team or any individual user (system-wide reports allowed).

USER

Create Requests and Information entries.

Update only their own task assignment status (no editing task title/description/assignees).

Read tasks assigned to them; read their own requests; view Information (all).

Data Model (DDL outline)

Implement with UUID PKs, created/updated audit columns, and indexes shown.

-- Enable extensions once:
-- CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
-- CREATE EXTENSION IF NOT EXISTS pg_trgm;
-- CREATE EXTENSION IF NOT EXISTS citext;
-- CREATE EXTENSION IF NOT EXISTS unaccent;

-- Users & Teams
CREATE TABLE teams (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name CITEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TYPE user_role AS ENUM ('MAIN_ADMIN','TEAM_ADMIN','USER');

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  username CITEXT UNIQUE NOT NULL,
  display_name TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  role user_role NOT NULL,
  team_id UUID REFERENCES teams(id) ON DELETE SET NULL,
  active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Session (server-side)
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_seen TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ NOT NULL,
  meta JSONB NOT NULL DEFAULT '{}'
);

-- Requests
CREATE TYPE request_type AS ENUM ('phone','ip');
CREATE TYPE request_reason AS ENUM (
  'Investigation','Fraud','Security','Compliance','Legal','Other'
);

CREATE TABLE request_recipients (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name CITEXT UNIQUE NOT NULL,       -- "to whom" dropdown source
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE requests (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  requester_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  team_id UUID REFERENCES teams(id) ON DELETE SET NULL,
  type request_type NOT NULL,
  reason request_reason NOT NULL,
  recipient_id UUID REFERENCES request_recipients(id) ON DELETE SET NULL, -- "to whom"
  phone_e164 TEXT,           -- required if type='phone'
  ip INET,                   -- required if type='ip'
  ip_time TIMESTAMPTZ,       -- required if type='ip'
  details JSONB NOT NULL DEFAULT '{}',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK ((type='phone' AND phone_e164 IS NOT NULL AND ip IS NULL AND ip_time IS NULL)
      OR (type='ip' AND ip IS NOT NULL AND ip_time IS NOT NULL AND phone_e164 IS NULL))
);
CREATE INDEX ix_requests_type ON requests(type);
CREATE INDEX ix_requests_phone ON requests(phone_e164);
CREATE INDEX ix_requests_ip ON requests(ip);
CREATE INDEX ix_requests_ip_time ON requests(ip_time);
CREATE INDEX ix_requests_team ON requests(team_id);
CREATE INDEX ix_requests_recipient ON requests(recipient_id);

-- Tasks
CREATE TYPE task_status AS ENUM ('working','no_info_yet','done');

CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  created_by UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  team_id UUID REFERENCES teams(id) ON DELETE SET NULL,
  priority_star BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_tasks_team ON tasks(team_id);
CREATE INDEX ix_tasks_star ON tasks(priority_star) WHERE priority_star = TRUE;
CREATE INDEX ix_tasks_title_trgm ON tasks USING GIN (title gin_trgm_ops);

-- A task can be assigned to many users; each assignee has their own status.
CREATE TABLE task_assignments (
  task_id UUID REFERENCES tasks(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  status task_status NOT NULL DEFAULT 'no_info_yet',
  assigned_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (task_id, user_id)
);
CREATE INDEX ix_task_assign_status ON task_assignments(status);
CREATE INDEX ix_task_assign_user ON task_assignments(user_id);

-- Task status history (per assignee)
CREATE TABLE task_status_history (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  task_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  old_status task_status,
  new_status task_status NOT NULL,
  changed_by UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  changed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Information (Person/Group)
CREATE TYPE info_type AS ENUM ('person','group');

CREATE TABLE information (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  author_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  info_type info_type NOT NULL,
  title TEXT NOT NULL,            -- person name or group/page name
  body TEXT NOT NULL DEFAULT '',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  search_tsv tsvector
);
-- FTS on title/body with unaccent
CREATE INDEX ix_information_tsv ON information USING GIN (search_tsv);
CREATE INDEX ix_information_title_trgm ON information USING GIN (title gin_trgm_ops);

-- Persons/Groups detail tables
CREATE TABLE info_person (
  info_id UUID PRIMARY KEY REFERENCES information(id) ON DELETE CASCADE,
  birthdate DATE,
  phones TEXT[] NOT NULL DEFAULT '{}',   -- also normalize below
  socials JSONB NOT NULL DEFAULT '{}',   -- {facebook:'id', instagram:'id', ...}
  friends JSONB NOT NULL DEFAULT '[]',   -- list of names/ids
  photos JSONB NOT NULL DEFAULT '[]'     -- file refs
);

CREATE TABLE info_group (
  info_id UUID PRIMARY KEY REFERENCES information(id) ON DELETE CASCADE,
  socials JSONB NOT NULL DEFAULT '{}',
  work TEXT,
  works_for TEXT,
  secret_groups TEXT[] NOT NULL DEFAULT '{}',
  photos JSONB NOT NULL DEFAULT '[]'
);

-- Normalized indexes for phone/social search
CREATE TABLE info_phones (
  info_id UUID NOT NULL REFERENCES information(id) ON DELETE CASCADE,
  phone_e164 TEXT NOT NULL,
  PRIMARY KEY (info_id, phone_e164)
);
CREATE INDEX ix_info_phones_phone ON info_phones(phone_e164);

CREATE TABLE info_socials (
  info_id UUID NOT NULL REFERENCES information(id) ON DELETE CASCADE,
  network TEXT NOT NULL,   -- 'facebook','instagram','telegram',...
  handle TEXT NOT NULL,
  PRIMARY KEY (info_id, network, handle)
);
CREATE INDEX ix_info_socials_net_handle ON info_socials(network, handle);

-- Attachments (for tasks/requests/information)
CREATE TYPE owner_type AS ENUM ('task','request','information');
CREATE TABLE attachments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  owner_type owner_type NOT NULL,
  owner_id UUID NOT NULL,
  file_path TEXT NOT NULL,
  mime TEXT,
  uploaded_by UUID REFERENCES users(id) ON DELETE SET NULL,
  uploaded_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  actor_id UUID REFERENCES users(id) ON DELETE SET NULL,
  action TEXT NOT NULL,         -- 'CREATE_TASK', 'UPDATE_STATUS', ...
  entity TEXT NOT NULL,         -- 'task','request','information','user', ...
  entity_id UUID,
  before JSONB,
  after JSONB,
  at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Materialized monthly summaries (generated by code/migration later if needed)
-- Consider a view that aggregates tasks/requests/information per user/month.


Computed columns & triggers

Maintain information.search_tsv using setweight(to_tsvector('simple', unaccent(title)), 'A') || setweight(to_tsvector('simple', unaccent(body)), 'B') on insert/update.

Update tasks.updated_at and task_assignments.updated_at on change.

Optionally, derive a task “overall_status” (not stored) as the worst across assignees: working > no_info_yet > done.

API (contract)

Use REST+JSON. All endpoints enforce RBAC. Pagination: ?page=&page_size=, default 25.

Auth

POST /auth/login → set session cookie.

POST /auth/logout

GET /auth/me

Users & Teams (MAIN_ADMIN)

GET /users, POST /users, PATCH /users/{id}, DELETE /users/{id}

GET /teams, POST /teams, PATCH /teams/{id}, DELETE /teams/{id}

Recipients (MAIN_ADMIN & TEAM_ADMIN read; MAIN_ADMIN create)

GET /recipients

POST /recipients (MAIN_ADMIN)

Requests

POST /requests (USER & admins). Validation:

type='phone' ⇒ phone_e164 required and normalized.

type='ip' ⇒ ip and ip_time required.

recipient_id required (dropdown “to whom”).

team_id set from requester’s team by default.

GET /requests (MAIN_ADMIN: all; TEAM_ADMIN: own team; USER: own)

Filters: type, reason, phone, ip, from, to, team_id, requester_id, recipient_id.

GET /requests/{id} (scope-aware)

PATCH /requests/{id} (MAIN_ADMIN; TEAM_ADMIN limited to team records)

(Optional) POST /requests/{id}/comment for internal notes.

Tasks

POST /tasks (MAIN_ADMIN; TEAM_ADMIN for own team)
Body: {title, description, team_id(default=admin team), priority_star, assignee_ids: UUID[]}
Create task_assignments for each user.

GET /tasks

MAIN_ADMIN: all; TEAM_ADMIN: own team; USER: tasks assigned to them.

Filters: team_id, assigned_to, status, priority_star, q (title fuzzy), from, to.

GET /tasks/{id} (scope-aware, includes assignees and their statuses)

PATCH /tasks/{id} (MAIN_ADMIN; TEAM_ADMIN for team tasks)

Can edit title, description, team_id, priority_star, assignees (add/remove).

PATCH /tasks/{id}/status (assignee or admin)

Body: {status} applies to the caller’s assignment unless admin specifies {user_id, status}.

GET /tasks/{id}/history (status history, scope-aware)

Information

POST /information Body: {info_type, title, body, person?: {...}, group?: {...}, phones?:[], socials?:{...}, photos?:[...]}
Also populate info_phones & info_socials.

GET /information (All roles can read; USER sees all too)
Filters: type, q (FTS), phone, network, handle, from, to.

GET /information/{id}

PATCH /information/{id} (author or admin)

Search: aliases through /search (see below).

Search (unified)

GET /search with query params:

q (text), entity in [task,request,information,all], user_id, team_id, status, type, phone, ip, from, to, reason, recipient_id, info_type.

Implementation details:

Tasks: fuzzy on title via trigram; filter by status via task_assignments.

Requests: exact on phone/ip (+ time range), by reason/recipient/team.

Information: FTS on search_tsv; by info_phones.phone_e164 and info_socials(network,handle).

Reports

GET /reports/monthly?month=YYYY-MM&team_id=...&user_id=...

MAIN_ADMIN: any team/user or all.

TEAM_ADMIN: own team or any user; can request system-wide as well.

Returns JSON with:

Tasks: counts per status, starred count, list of tasks with assignees and final statuses.

Requests: counts by type/reason; detailed list (requester, target, time).

Information: counts by type (person/group); basic list.

Optional format=csv|pdf to return downloadable files. (Generate on the fly or via cached materialized views.)

Validation Rules

Phone numbers must be normalized to E.164 at API boundary.

IP must be valid IPv4/IPv6 in INET. ip_time is TIMESTAMPTZ.

Strings trimmed; titles non-empty; enums enforced.

RBAC enforced per endpoint and field-level where needed (e.g., only status for USERS).

Indexing & Performance

GIN trigram on tasks.title; GIN FTS on information.search_tsv.

btree on common filters: team, status, assignee, created_at, ip_time, recipient.

Partial index on tasks(priority_star) where true.

Keep page_size capped (<=100). Use keyset pagination where sensible.

Use a pool size of ~10–20 connections; timeouts on long queries.

Materialized view (optional) for monthly summaries, refreshed nightly.

UI (Dark Pro)

Global: reuse FRWA Dark Pro tokens (neutral dark background, high-contrast text, subtle glass blur). Use Plus Jakarta Sans / Inter for readable weights (400/500/600).

Nav: app title + role badge + user menu. Global search input.

Requests:

Create form with: Type selector (Phone/IP), Reason dropdown, Recipient (“to whom”) dropdown, Phone or IP+Time fields (auto-show/hide), Notes.

Table with filters: type, reason, recipient, phone/ip, date range, team/user.

Tasks:

Create: title, description, team, multi-select assignees, priority star.

List with segmented filters: Working / No Info Yet / Done + Starred chip; quick per-assignee status dropdown for USERS.

Detail drawer: description, assignees list (with per-assignee statuses), history timeline.

Information:

Tabs: Person | Group.

Person form: name/title, birthdate, phones (chips with normalization), socials (network+handle), close friends (tags), photos upload.

Group form: name/title, socials, work, works_for, secret_groups (tags), photos.

Cards grid + facet sidebar (type, phone present, network).

Reports:

Month picker (YYYY-MM). Team and User pickers (multi allowed).

Summary tiles + detailed tables; export buttons (CSV/PDF).

Admin:

Users (create, disable, reset password, role, team).

Teams (CRUD).

Recipients (CRUD).

Audit viewer.

Security

Argon2id password hashing.

Server-side sessions in Postgres with sliding expiration (e.g., 12h). HttpOnly cookie.

CSRF: not required for pure JSON + same-origin + cookie; but include anti-CSRF token on mutating routes if you enable cross-page form posts.

Validate/escape user input everywhere. Apply unaccent for FTS but store raw text.

Audit log writes on all create/update/delete and status changes (who, when, before/after).

Implementation Notes

Stick to async across FastAPI + SQLAlchemy.

Use Alembic for all schema & enum changes.

On information insert/update:

Normalize and upsert into info_phones and info_socials.

Recompute search_tsv.

On tasks create: bulk insert task_assignments for provided assignee_ids.

On assignee status change: insert into task_status_history and bump task_assignments.updated_at.

Reports: compute via SQL with date_trunc('month', created_at); optionally back with materialized view for speed.

QA & Acceptance

Seed data: 2 teams, 1 MAIN_ADMIN, 2 TEAM_ADMIN (one per team), 8 USERS across teams, 10 recipients.

Verify:

TEAM_ADMIN cannot edit tasks outside own team; can view all Information.

USERS can change only their own assignment status.

Multi-assign works; each assignee’s status is independent.

Requests validation branches (phone vs ip+time) enforced.

Search returns correct scoped results in <200 ms on seeded data.

Monthly report for a chosen month returns accurate counts/details and exports CSV/PDF.

Deliverables

PostgreSQL schema (Alembic migration) exactly as above.

FastAPI project with routes & RBAC middleware, Argon2id auth, sessions, audit logging.

Next.js App Router UI with Dark Pro theme, pages as described, TanStack Query data layer, form validation (Zod).

Nginx sample config for LAN deployment; systemd service files for backend & frontend.

README with setup (env vars, migrations, admin bootstrap), and a short seed script.

Stretch (nice to have later)

Live toasts via SSE for task updates.

Row Level Security (RLS) in Postgres for extra defense-in-depth.

Attachments virus scan (ClamAV) if files are exchanged frequently.

Build it exactly to this spec. Do not change UI palette or navigation patterns f
