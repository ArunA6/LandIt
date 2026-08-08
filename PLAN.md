# LandIt — Property Portfolio Manager

## 1. Purpose

A simple, functional web app for a small group of landlord-owners to manage their
rental property portfolio in one place: property details, cash flow, current
leaser info, payment schedules, maintenance/damage tracking, and real email
communication with leasers.

Not a multi-tenant SaaS product — a small number of named collaborators (owners)
share access to one portfolio (or a few). Built to be usable from a phone from
day one, without committing to a native app before it's needed.

## 2. Architecture

| Concern | Choice | Why |
|---|---|---|
| Frontend + backend | Next.js (App Router, TypeScript) | One codebase, Server Actions cover the backend needs, PWA-capable |
| Database | Supabase Postgres | Real concurrent multi-user access; generous free tier |
| App login | Supabase Auth (email/password or magic link) | Simple, built-in, no separate service to run |
| File storage | Supabase Storage | Needed for maintenance/damage photos; same project as the DB, nothing extra to provision |
| ORM | Prisma | Type-safe schema/migrations against the Supabase Postgres connection string |
| Email integration | Direct OAuth via `googleapis` (Gmail) and Microsoft Graph SDK — **separate from app login** | Gmail/Outlook access is a distinct, opt-in, per-person grant with its own scopes (`gmail.send`, `gmail.readonly`); conflating it with login auth breaks the model for anyone who logs in but doesn't connect email |
| Business logic | Plain functions in `lib/services/*`, called from Server Actions | Keeps logic reachable by a future thin REST layer for a native mobile app, without building that API layer now |
| Hosting | Vercel (app) + Supabase Cloud (DB/auth/storage) | Both have free tiers sufficient at this scale; zero server ops |
| Mobile path | PWA now (installable, responsive); native (Expo/React Native) later calls the same `lib/services` functions through thin route handlers, if ever needed | Doesn't preclude native, doesn't build for it prematurely |

**Authorization model:** Prisma connects directly to Postgres, bypassing
Supabase's row-level-security-enforced API — so there is no database-level
backstop on who can see what. Every `lib/services/*` function is responsible
for scoping its own queries to the caller's portfolio membership; this is a
hard rule from Phase 1 onward, not just a nice-to-have, and gets explicitly
audited in Phase 7. Supabase Storage (file attachments) is accessed through
Supabase's own client, so *that* piece does need real bucket access policies
written (Phase 4) — the two data stores are secured differently.

**Local dev workflow note:** this machine can't sustain a live connection to
Supabase Postgres from the CLI (TCP connects, but the Postgres protocol
handshake hangs indefinitely — confirmed persistent, not a one-off). Schema
changes are generated as SQL locally (no live connection needed) and applied
by hand via the Supabase SQL Editor, which is confirmed reliable. The deployed
app on Vercel connects normally over its own network.

**Explicitly rejected / deferred:**
- tRPC or a full API-first layer for v1 — premature given no mobile client exists yet.
- Full multi-tenant access control (per-property permissions) — not required; portfolio-level membership is enough.
- Lease history — only the current lease per unit is tracked for now (see §4 note).
- Using one OAuth flow for both app login and Gmail/Outlook access — kept as two separate concerns.

## 3. Google/Microsoft OAuth feasibility note

Gmail (`gmail.send`/`gmail.readonly`) and Microsoft Graph mail scopes normally
require app verification for public use. Since this app only serves a handful of
named collaborators, both platforms allow this without going through review:

- **Google:** keep the OAuth consent screen in "Testing" mode and add each
  collaborator's Google account as a test user. No verification needed — **but**
  Google expires refresh tokens after 7 days for apps in Testing status,
  regardless of user count. Decision: accept this for now — the app prompts
  "reconnect your Gmail" periodically rather than pursuing verification
  (privacy policy page + review turnaround) up front. Revisit if it's too
  annoying in practice.
- **Microsoft:** register a single-tenant Azure AD app scoped to the specific
  accounts in use. No equivalent short-lived-token issue.

This only becomes a real obstacle if the app is ever opened to the public —
worth knowing now, irrelevant to build today.

## 4. Data model

```
profiles (id = supabase auth user id, name, email)

portfolios (id, name)
portfolio_members (portfolio_id, user_id, role: owner | collaborator)

properties (id, portfolio_id, address, sqft, lot_size, purchase_price, purchase_date, notes)
recurring_costs (id, property_id, label, amount, frequency: monthly | annual,
                  category: mortgage | tax | insurance | hoa | maintenance | other)
  -- genuinely recurring costs only; one-off costs belong in maintenance_items,
     not here (avoids two places to record the same kind of expense)

units (id, property_id, label, sqft NULLABLE)

leases (id, unit_id UNIQUE WHERE end_date IS NULL, leaser_name, occupant_count,
         occupation, description, contact_email, contact_phone,
         rent_amount, start_date, end_date NULLABLE)

payments (id, lease_id, due_date, amount, status: paid | unpaid, paid_date NULLABLE, notes)

maintenance_items (id, property_id, unit_id NULLABLE, type: renovation | request | damage,
                     title, description, status: open | in_progress | resolved,
                     cost NULLABLE, opened_date, resolved_date NULLABLE)
maintenance_attachments (id, maintenance_item_id, storage_path, uploaded_at)

email_connections (id, user_id, provider: google | microsoft, email_address,
                     encrypted_refresh_token, scopes, connected_at)
communication_threads (id, unit_id, provider, provider_thread_id, subject, last_message_at)
communication_messages (id, thread_id, provider_message_id, direction: inbound | outbound,
                          sender, snippet, sent_at)
  -- subject/snippet cached locally for fast list rendering; full body fetched
     from the provider API on open, not stored
```

`leases` keeps a unique constraint on `unit_id` where `end_date IS NULL`, i.e.
"at most one active lease per unit" — enforces "current only" today while
staying a normal table, so lease history is just "stop deleting old rows" later,
not a migration. Prisma's schema language can't express a *partial* unique index,
so this one gets added by hand to the generated migration SQL.

Cash flow is **computed, not stored**:
`cash_flow(property, period) = Σ(rent of active leases in its units) − Σ(recurring costs normalized to period)`,
rolled up further for the portfolio dashboard.

## 5. Feature → viewing level

| Feature | Primary level | Rollup |
|---|---|---|
| Property info | Property | Portfolio property list |
| Cash flow | Property | Portfolio dashboard aggregate |
| Leaser info | Unit | Property page lists its units' leasers |
| Payment schedule | Unit/Lease | Property-wide + portfolio-wide "what's due" view |
| Email/messages | Unit (thread tied to leaser) | Portfolio-wide unified inbox, filterable by property |
| Renovations/requests/damages | Property or Unit (nullable `unit_id`) | Property page shows its own + its units' items |

## 6. Implementation plan — vertical slices

Each phase ships something usable end-to-end and gets deployed/tested in the
browser before moving on — no phase is "just backend" or "just frontend," so
nothing is discovered broken only at the very end.

**Phase 0 — Foundations**
`git init` + first commit, Next.js + TS + Tailwind scaffold, Supabase project
(DB/Auth/Storage), Prisma pointed at Supabase Postgres, lint/typecheck script,
deploy the empty skeleton to Vercel to prove the full pipeline works on day one.

**Phase 1 — Auth + Portfolio + Property**
Supabase Auth login, `profiles` sync, `portfolio_members` roles. A new user
auto-gets a portfolio on first login (becomes its owner) — no separate
"create portfolio" onboarding step. Adding a collaborator means entering their
email into the portfolio's members list; they must have already signed up
first (no invite-before-signup flow) — acceptable for a small known group,
worth remembering if that changes. CRUD for Portfolio and Property (address,
sqft, lot size). Portfolio dashboard listing properties. *Usable output: log
in, see and manage your properties.*

**Phase 2 — Units + current Lease**
CRUD for Units under a property; CRUD for the current Lease per unit (leaser
name, occupant count, occupation, description, contact info). Property page
lists units; unit page shows leaser info. *Usable output: full property/unit/leaser
picture.*

**Phase 3 — Payments + cash flow**
RecurringCost CRUD per property. Payment CRUD per lease (due date, amount,
paid/unpaid, paid date). Cash-flow service (property + portfolio rollup).
Portfolio-wide "what's due / overdue" view. *Usable output: the core financial
picture landlords actually check daily.*

**Phase 4 — Maintenance / renovations / damages**
MaintenanceItem CRUD (property- or unit-scoped) with status workflow and cost.
Photo attachments via Supabase Storage, including writing the bucket access
policies (private by default — policies scope access to the owning
portfolio's members, not automatic).

**Phase 5 — Email integration**
Separate "Connect Gmail" / "Connect Outlook" OAuth flow (test-user mode per
§3), encrypted token storage. Thread list per unit's leaser (cached
subject/snippet, full body fetched on demand). Compose/send from within the
app via the provider's send API. Portfolio-wide unified inbox view.

**Phase 6 — PWA + mobile readiness**
Manifest + service worker, installable on phone home screen, responsive pass
on every screen built so far. Confirm `lib/services` is clean enough that a
future native app would only need thin route-handler wrappers around it — no
rewrite.

**Phase 7 — Hardening**
Input validation on all forms, empty/error states, targeted tests on the two
places bugs are expensive (cash-flow calc, payment status transitions),
confirm Supabase automatic backups are enabled.

## 7. Explicit non-goals (for now)

- Lease history beyond the current lease
- Per-property (vs. per-portfolio) access control
- Native mobile app
- Public/multi-tenant onboarding, billing, Google/Microsoft app verification
