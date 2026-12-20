# Prompt: Build the Sugarloop Smart Production Dashboard

Copy everything below this line into your AI coding assistant (Claude Code, Cursor, etc.).

---

## 1. Role and working style

You are a senior full-stack engineer. Build a complete, working, deployable web application, not a mockup. Before writing code, read this whole brief and reply with (a) a short architecture summary, (b) any assumptions you are making, and (c) at most five questions that would change the design. If I do not answer, proceed with your stated assumptions.

Then build in the phases listed in section 12. After each phase: run the tests, tell me what works, and tell me exactly how to run it locally. Do not skip ahead. Do not leave TODOs or placeholder functions in finished phases. Do not invent features outside this brief without asking.

## 2. Business context

Sugarloop is a donut business with several branches in Pakistan. Its core problem: it does not reliably track how many donuts it makes, sells, wastes or runs out of, so each day's production is decided without knowing what happened the day before. This causes both waste (overproduction) and lost sales (early sell-outs).

The app replaces guesswork with a daily, data-based loop:

1. **Record** – each branch logs opening stock, production, sales, wastage and the time each flavour sold out.
2. **Reconcile** – at closing, expected stock is compared with the physical count to expose missing or mis-recorded units.
3. **Check yield** – the kitchen compares dough planned with usable donuts produced, per batch.
4. **Forecast** – next day's production is planned from the sales of the previous six matching weekdays, adjusted for sell-outs and special events.
5. **Second finishing wave** – about 70% of planned quantity is finished in the morning; the remaining 30% is adjusted in the afternoon from actual sales pace.

Principle: AI or automation must never randomly decide quantities. Every recommendation must come from recorded data and the explicit formulas below, and the app must show how each number was calculated.

## 3. Users and roles

| Role | Who | Can do |
|---|---|---|
| `staff` | Branch employee | Enter and edit today's records for their own branch only |
| `manager` | Branch or area manager | View all data for their branches, correct past entries (with audit log), set event uplifts, approve the plan |
| `admin` | Owner / head office | Everything, plus manage branches, flavours, users and thresholds |

Staff use cheap Android phones at the counter, often on weak connections. Managers use phone or laptop.

## 4. Tech stack (use this unless you have a strong reason not to, and tell me why)

- **Frontend:** Next.js (App Router) + TypeScript, Tailwind CSS, a charting library (Recharts or similar), mobile-first and responsive. Installable as a PWA.
- **Backend:** FastAPI (Python 3.11+), SQLAlchemy 2 + Alembic migrations, Pydantic v2 validation.
- **Database:** PostgreSQL.
- **Auth:** email or phone + password with secure hashing (argon2 or bcrypt), JWT access tokens in httpOnly cookies, role-based access enforced on the server.
- **Deploy targets:** frontend on Vercel, backend on Render, database on Neon (all free tiers). Provide `.env.example`, a `docker-compose.yml` for local development, and a README with deployment steps.
- **Timezone:** store timestamps in UTC, display and compute "business day" in `Asia/Karachi`.
- **Tests:** pytest for all business-logic functions and API endpoints; Playwright (or similar) for the three main user flows.

If you propose Google Sheets + AppSheet instead, explain the tradeoffs first; do not switch without my approval.

## 5. Data model

Design normalized tables with UUID primary keys, `created_at`, `updated_at`, and soft deletion where noted. Minimum:

- `branches` (id, name, city, active, opening_time default 09:00, closing_time default 21:00)
- `users` (id, name, email/phone, password_hash, role, active)
- `user_branches` (user_id, branch_id) – which branches a user can access
- `flavours` (id, name, active, unit_cost_pkr nullable, unit_price_pkr nullable, sort_order)
- `daily_records` – one row per branch + business_date + flavour, unique on that triple:
  - `opening_stock`, `dough_planned`, `usable_made`, `sold`, `wasted`, `counted_closing`
  - `sold_out_at` (nullable time)
  - `sold_by_2pm` (nullable integer, entered around 2 pm)
  - `status` (`open`, `submitted`, `locked`)
  - `entered_by`, `submitted_at`
- `batches` (optional but supported) – id, branch, business_date, flavour, dough_planned, usable_made, notes; when batches exist, they sum into `dough_planned` and `usable_made`
- `events` (id, branch nullable = all branches, flavour nullable = all flavours, date_from, date_to, uplift_percent, label)
- `production_plans` (id, branch, plan_date, flavour, baseline, forecast, morning_target, afternoon_target, afternoon_adjusted, inputs_json, approved_by, approved_at)
- `settings` (key, value_json) – thresholds, see section 7
- `audit_log` (id, user_id, entity, entity_id, field, old_value, new_value, at)

Constraints: all quantity fields are integers ≥ 0. `counted_closing` may be entered only when the day is being closed. A `locked` day can be edited only by manager or admin and always writes to `audit_log`.

## 6. Business rules and formulas (implement exactly; put each in its own pure, unit-tested function)

**6.1 Reconciliation**
```
expected_closing = opening_stock + usable_made - sold - wasted
difference       = counted_closing - expected_closing
```
Status per flavour: `difference == 0` → matches; `|difference| == 1` → warning; `|difference| >= 2` → needs check. Show "N missing" when negative, "N extra" when positive. Thresholds come from `settings`.

**6.2 Wastage rate**
```
waste_rate = wasted / (opening_stock + usable_made)
```
Default thresholds: green < 10%, amber 10–15%, red > 15% (configurable).

**6.3 Batch yield**
```
yield = usable_made / dough_planned
```
Default target 95% (amber below 95%, red below 90%). Show units lost as `dough_planned - usable_made`.

**6.4 Demand served and lost-sales estimate**
For a flavour that sold out at time `t` (decimal hours) within trading hours `[open, close]`:
```
hourly_pace = sold / (t - open)
lost_units  = round(hourly_pace * late_day_factor * (close - t))
demand_served = sold / (sold + lost_units)
```
`late_day_factor` default 0.25 (late-day demand is slower). If not sold out, `lost_units = 0`. Branch-level demand served uses the sums.

**6.5 Demand forecast for a plan date D, branch B, flavour F**
1. Take the six most recent dates before D that fall on the same weekday as D, for branch B, that have a submitted record. If fewer than six exist, use what exists; if fewer than three, mark the forecast "low confidence" and show the reason.
2. For each of those days, `adjusted_sold = sold * (1 + sellout_correction)` if the flavour sold out that day, else `sold`. `sellout_correction` default 15%.
3. `baseline = mean(sold)` (unadjusted), `adjusted_baseline = mean(adjusted_sold)`.
4. Apply events overlapping D: `forecast = round(adjusted_baseline * (1 + sum_of_applicable_uplift_percent / 100))`. Cap total uplift at a configurable maximum (default 100%).
5. Exclude from the six any day flagged as an abnormal day (closure, power outage, holiday) by a manager, and take the next older matching weekday instead.

**6.6 Two-wave finishing**
```
morning_target  = round(forecast * 0.70)          # configurable morning share
afternoon_base  = forecast - morning_target
expected_by_2pm = forecast * 0.65                 # configurable
pace_ratio      = sold_by_2pm / expected_by_2pm
afternoon_adj   = clamp(round(afternoon_base * pace_ratio), 0, round(forecast * 0.5))
```
If `sold_by_2pm` is not yet entered, `afternoon_adj = afternoon_base`. Show the recommendation in plain words, e.g. "Finish 12 fewer Glazed this afternoon: sales are running 20% behind pace."

**6.7 Waste cost (optional, only if unit_cost_pkr is set)**
`waste_cost = wasted * unit_cost_pkr`; `lost_revenue = lost_units * unit_price_pkr`.

All parameters above live in `settings`, are editable by admin only, and every change is audit-logged.

## 7. Screens and behaviour

Build these screens. Every number shown must have a way to see how it was calculated (tooltip or "How is this calculated?" drawer showing the formula and the inputs).

1. **Login** – role-aware redirect.
2. **Today (staff home)** – one big mobile-friendly table or card list, one row per active flavour: opening, dough planned, usable made, sold, wasted, sold-out time. Large numeric steppers, autosave per row, works offline-tolerant (queue and retry; show "saved" or "waiting to sync" per row). A "Close day" step asks for counted closing stock per flavour, shows the reconciliation result, requires a note for any `needs check` row, then submits.
3. **Overview dashboard (manager/admin)** – branch selector (and "all branches"), date range. KPI tiles: wastage %, demand served %, batch yield %, absolute stock difference. Each tile has a status colour, and clicking it opens the underlying rows. Also: wastage trend over time, wastage by flavour, sell-out times by flavour, and an "Needs attention" list generated from the rules (stock difference ≥ 2, waste > red threshold, sold out before 3 pm, yield below amber).
4. **Reconciliation** – per day and branch: expected vs counted, difference, notes, who entered what, with filters for "only problems".
5. **Forecast and plan** – pick branch and plan date (default tomorrow). Table per flavour: mini history of the six matching weekdays (sell-out days highlighted), baseline, adjusted baseline, event uplift, forecast, morning target, afternoon recommendation. Manager can add/edit events with uplift %, preview the effect, and approve the plan (freezes it into `production_plans`). Printable one-page production sheet for the kitchen.
6. **Second-wave screen (afternoon)** – shows morning target vs sold by 2 pm and the recalculated afternoon quantity per flavour, with the plain-language recommendation.
7. **Waste and yield** – ranking of flavours by waste rate and by waste cost; batch yield table with units lost; filters by branch and date range.
8. **Admin** – branches, flavours, users and roles, branch assignment, thresholds and parameters, abnormal-day flags, audit log viewer.
9. **Export** – CSV export of daily records, reconciliation and plans for any date range.

UX requirements: mobile-first; touch targets ≥ 44px; clear empty states; loading and error states everywhere; no data loss on refresh; confirm before overwriting submitted data; accessible colours (status is never colour-only); light and dark mode.

## 8. API requirements

REST JSON API with OpenAPI docs at `/docs`. At minimum: auth (login, logout, me), CRUD for branches/flavours/users/events/settings (admin-gated as appropriate), `GET/PUT /branches/{id}/records/{date}` (bulk upsert of the day's rows), `POST /branches/{id}/records/{date}/submit`, `GET /branches/{id}/reconciliation?from&to`, `GET /branches/{id}/kpis?from&to`, `GET /branches/{id}/forecast?date`, `POST /branches/{id}/plans/{date}/approve`, `GET /branches/{id}/waste?from&to`, `GET /exports/records.csv`. Validate everything server-side, return clear error messages, paginate lists, and enforce role and branch access on every endpoint (a staff user must never read or write another branch's data).

## 9. Seed and demo data

Provide a seed script that creates: 3 branches, 8 flavours (Glazed, Chocolate Dip, Boston Cream, Strawberry Sprinkle, Oreo Crunch, Biscoff, Vanilla Sugar, Nutella), one user of each role with documented demo credentials (development only), and 8 weeks of realistic fake daily records with some sell-outs, some stock mismatches and some low-yield batches, so every screen and the forecast work on first run. Clearly mark demo data so it can be wiped with one command.

## 10. Security and quality

- Passwords hashed; no secrets in the repo; rate-limit login; CORS locked to the frontend origin; CSRF-safe cookie setup; parameterised queries only.
- Input validation on both client and server; integers only for quantities.
- Audit log for edits to submitted or locked records and for settings changes.
- Structured logging; a `/health` endpoint.
- Linting and type checks (ruff, mypy or pyright, eslint, tsc) pass in CI (GitHub Actions config included).
- Unit tests must cover every formula in section 6, including edge cases: zero division, fewer than six history days, sell-out on every day, opening stock only, negative differences, events overlapping, a `sold_by_2pm` of zero.

## 11. Explicitly out of scope for now

Point-of-sale integration, payments, an ERP, customer-facing features, and any machine-learning forecasting. Design the forecast code behind a `ForecastStrategy` interface so an AI-assisted strategy can be added later (Phase 3) without touching the rest of the app, and so the two strategies can be compared on past data.

## 12. Build phases (stop and report after each)

1. **Foundation** – repo structure, docker-compose, database models and migrations, auth and roles, seed script, CI.
2. **Recording** – staff Today screen, autosave, close-day flow, reconciliation logic and screen, audit log.
3. **Analytics** – KPI endpoints, Overview dashboard, waste and yield screens, needs-attention rules.
4. **Planning** – forecast engine, events, plan approval, second-wave screen, printable production sheet.
5. **Admin and export** – admin screens, settings, CSV export.
6. **Polish and deploy** – PWA install, offline-tolerant queue, accessibility pass, end-to-end tests, deployment guide for Vercel + Render + Neon.

## 13. Definition of done

- A new user can follow the README, run one command, and log in with demo credentials.
- A staff user can enter a full day for a branch on a phone, close the day, and see the reconciliation result.
- A manager can see accurate KPIs, review problems, add an event, and approve tomorrow's plan.
- Every formula in section 6 has passing unit tests, and the numbers on screen match a hand calculation on the seed data.
- Role and branch isolation is verified by automated tests.
- The app is deployed (or the deployment steps are verified in a clean environment) and the README documents environment variables, migrations, seeding and backup.

Begin with step 1 of section 1: your architecture summary, assumptions and questions.
