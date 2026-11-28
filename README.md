# B2B Cosmetics Order Management Platform

A multi-role ordering system for a simulated cosmetics wholesaler. Approved
business buyers browse products, fill a cart, place orders, and pay by bank
reference. The supplier's admin approves buyers, verifies payments, manages
stock and prices, and moves orders through fulfillment. Built for the Arrowstack
Full Stack Development internship (Project 1).

**Author:** Reyhana Hamza
**Live demo:** https://b2b-orders-website.onrender.com
(free hosting sleeps when idle, so the first request can take about a minute)

## Stakeholder and problem

The primary stakeholder is the owner or manager of a cosmetics wholesale
business. Without this system, stock is tracked by hand, orders can be accepted
for items that are out of stock, and similar products (shades, sizes) get
confused. The system reserves stock at checkout, models shades and sizes as
product variants, and records every important action in an audit log.

## Features

**Public:** landing page describing the platform, with Sign in and Create
account.

**Buyer:** register (then wait for approval), log in, browse products with
photos, search by name, shade, SKU or brand, filter by brand and in-stock,
sort by name or price, cart, checkout with pickup or delivery, submit a
payment reference (and resubmit if rejected), cancel an unpaid order, track
orders, view invoices.

**Admin:** approve or reject buyers, create products and variants, set product
and shade images, change price and stock, verify or reject payments, move
orders to ready for pickup, out for delivery, or completed.

## Tech stack

React (Vite), React Router and CSS Modules, Node.js with Express (ES modules),
PostgreSQL 16, JWT with bcrypt, Docker Compose, nginx for the frontend in
Docker, and the Node built-in test runner. The handbook's suggested NestJS was
replaced by Express (documented in `docs/decisions.md`).

## How to run locally

Requirements: Docker Desktop. (Node 20 or newer is only needed to run tests.)

1. Create the backend settings file from the template, then set your own
   `JWT_SECRET` to a long random string:
   ```bash
   cp backend/.env.example backend/.env
   ```
   Generate one with:
   ```bash
   node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
   ```
2. Start everything (database, API with automatic migrations, website):
   ```bash
   docker compose up --build
   ```
3. In a second terminal, seed the local database (demo users and products):
   ```bash
   docker compose exec api node src/seed-admin.js
   docker compose exec api node src/seed-catalog.js
   ```
4. Open http://localhost:5173

| Service | Address |
|---|---|
| Website | http://localhost:5173 |
| API | http://localhost:3000 (health check: `/health`) |
| PostgreSQL | localhost:5432 |

**Demo credentials (local only):**
- Admin: `admin@demo.com` / `demo1234` (or the "Demo Admin" button on the login page)
- Buyer: `buyer@demo.com` / `demo1234` (or the "Demo Buyer" button)

> **Warning:** these accounts have a publicly known password. Never run
> `seed-admin.js` or `seed-catalog.js` against a live server.

**Quick walkthrough:** log in as the demo buyer, add products to the cart,
check out, and submit a payment reference. Log in as the demo admin, verify it
under Payments, move the order on under Orders, then view the invoice as the
buyer under My orders. To try registration, register a new buyer and approve it
under Buyers.

Stop with `docker compose stop`. `docker compose down -v` deletes all data.

## Deployment

Live demo: https://b2b-orders-website.onrender.com

| Piece | Where |
|---|---|
| Website | Render Static Site (`frontend/`, build `npm ci && npm run build`, rewrite `/*` to `/index.html`) |
| API | Render Web Service, Docker (`backend/`), runs migrations on start |
| Database | Render PostgreSQL (Frankfurt) |

API environment variables: `DATABASE_URL`, `DATABASE_SSL`, `JWT_SECRET`,
`CORS_ORIGIN`. Website build variable: `VITE_API_URL`.

The live admin is created with `backend/src/seed-prod-admin.js`, which reads
`ADMIN_EMAIL` and `ADMIN_PASSWORD` (at least 12 characters) from the
environment. The demo seed scripts are for local use only. A custom domain was
attempted, but its certificate stayed pending, so the Render address is used.

## Project structure

```
backend/
  migrations/        numbered SQL files 001-004, applied once and recorded
  src/
    db/              connection pool (SSL optional via DATABASE_SSL)
    middleware/      requireAuth, requireRole
    modules/         auth, admin, products, cart, orders
                     (routes + controller [+ service] per feature)
    migrate.js       migration runner
    seed-admin.js    local demo users
    seed-catalog.js  local demo products
    seed-prod-admin.js  production admin from environment variables
  tests/             automated tests
frontend/            React app (pages, components, CSS Modules)
docs/                requirements, decisions, work log, test evidence, screenshots
docker-compose.yml   db + api + web
```

## Database

Ten tables: `users`, `products`, `product_variants`, `carts`, `cart_items`,
`orders`, `order_items`, `payments`, `invoices`, `audit_logs`.

Four migrations: initial schema (001), unique cart per buyer (002), `image_url`
on products (003), and `image_url` on variants (004). A variant's image falls
back to its product's image (`COALESCE`). The runner records applied files in
`schema_migrations` and skips them next time. Old migrations are never edited.

## Key rules

- **Stock reservation:** each variant has `stock_on_hand` and `stock_reserved`;
  available = on hand - reserved.

  | Event | on_hand | reserved |
  |---|---|---|
  | Checkout | no change | + quantity |
  | Payment verified | - quantity | - quantity |
  | Payment rejected | no change | no change (buyer may resubmit) |
  | Order cancelled | no change | - quantity |

- **No overselling:** checkout runs in one transaction and locks the variant
  rows (`SELECT ... FOR UPDATE`), so two buyers cannot take the last unit.
  The database also enforces `stock_reserved <= stock_on_hand`.
- **Price snapshot:** `order_items.unit_price` stores the price at order time,
  so later price changes never alter old orders or invoices.
- **Totals are calculated** from order items, not stored.
- **Unique payment reference:** one reference cannot be used on two orders.
- **Order status flow:** `pending_payment` -> `payment_submitted` ->
  `payment_verified` -> `ready_for_pickup` or `out_for_delivery` ->
  `completed`; also `payment_rejected` and `cancelled`. Invalid moves return 409.
- **Roles:** buyers must be approved by an admin before they can log in.
  Buyers see only their own orders; other buyers' orders return 404.
- **Audit log:** buyer approvals, product creation, variant and image updates,
  orders, payments and status changes record who did what and when.
- **Image links:** only http and https links up to 500 characters are accepted.

## API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login` |
| Products | `GET /api/products`; admin: `POST /api/products`, `PATCH /api/products/variants/:id`, `PATCH /api/products/:id/image`, `PATCH /api/products/variants/:id/image` |
| Cart (buyer) | `GET /api/cart`, `POST /api/cart/items`, `DELETE /api/cart/items/:variantId` |
| Orders (buyer) | `GET/POST /api/orders`, `POST /api/orders/:id/payment`, `POST /api/orders/:id/cancel`, `GET /api/orders/:id/invoice` |
| Admin | `GET/PATCH /api/admin/buyers`, `GET/PATCH /api/admin/payments`, `GET /api/admin/orders`, `PATCH /api/admin/orders/:id/status` |

## Tests

Tests run against a separate database (`orders_test`) through a second API
instance on port 3001, so they never touch the demo data.

```bash
# once: create and prepare the test database (Docker must be running)
docker compose exec db psql -U app -d orders -c "CREATE DATABASE orders_test;"
cd backend
npm install
npm run migrate:test
npm run seed:test

# window 1: test API (leave running)
npm run start:test

# window 2
npm test
```

24 tests cover registration and approval, role access, product images, stock
reservation (including two buyers checking out the last unit at the same
moment), payment verification, rejection and resubmission, duplicate
references, cancel, and admin stock updates. Output is saved in
`docs/test-evidence.txt`.

## Requirements and evidence

| Success metric | Evidence |
|---|---|
| Buyer cannot order more than available stock | `stock.test.js`: oversell returns 409; simultaneous checkout gives one 201 and one 409 |
| Unapproved buyers cannot buy | `auth.test.js`: login before approval returns 403 |
| Buyer cannot access another buyer's orders | `payments.test.js`: another buyer gets 404 on pay and cancel; order list is filtered by the logged-in buyer's id |
| Same payment reference cannot be reused | `payments.test.js`: second use returns 409 |
| Admin can verify or reject payments | `payments.test.js`: verify deducts stock, reject keeps the reservation and allows resubmission |
| Important actions are in the audit log | Manual check (see `docs/screenshots/`): query of `audit_logs`; not yet an automated test |
| Pickup or delivery is selectable | Checked manually in the browser, locally and on the live site (delivery without an address returns 400); not yet an automated test |
| Runs from a clean start | `docker compose down -v` then `docker compose up --build` rebuilds everything; migrations apply automatically |
| Works online | Full flow tested on the live site: register, approve, order, pay, verify, invoice |

## Limitations and next steps

- **Auto-cancel of unpaid orders after 24 hours is not built** (a buyer can
  cancel manually). Stock stays reserved until then. Next step: a scheduled job.
- Payments are verified manually; there is no real payment gateway.
- The create-product form adds one variant at a time.
- Product images are external links, with no file upload.
- Tokens last one hour with no refresh; the token is stored in `localStorage`.
- No notifications (email or SMS), ratings, or sales analytics.
- Demo accounts are for local use only; production uses its own admin with a
  strong password.
- Free hosting is not production-grade (the service sleeps, and the free
  database may expire).
- The test database must be created once by hand and is not reset between runs.
- Product search and filters run in the browser; with a large catalog they
  should move to the server with pagination.
- No rate limiting on the API.
- For 10x the users: add database indexes on order lookups, server-side search
  and pagination, a job queue for background work, and run several API
  instances behind a load balancer.

## Credits

Product and landing page photos: (your source, for example Unsplash or Pexels,
with photographer names if required). Icons: lucide-react.

## Documentation

`docs/requirements.md`, `docs/decisions.md` (design decisions with trade-offs),
`docs/work-log.md`, `docs/test-evidence.txt`, `docs/screenshots/`.