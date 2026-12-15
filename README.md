# Bake N Rise

A complete full-stack e-commerce application for **Bake N Rise**, an online bakery targeting university students and Generation Z. Customers browse bread, add to cart, checkout, and pay online through a payment gateway; administrators manage products, orders, payments, stock, expenses and view live financial reports.

Built with **HTML5 / CSS3 / Vanilla JavaScript** on the frontend, **PHP 8+ (MVC)** on the backend, **MySQL** for storage and **Chart.js** for dashboard visualizations. Payment is handled by **Midtrans** (default) or **Xendit**, using sandbox mode during development.

---

## Table of contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Project structure](#project-structure)
4. [Requirements](#requirements)
5. [Quick start (local development)](#quick-start-local-development)
6. [Database setup](#database-setup)
7. [Payment gateway sandbox setup](#payment-gateway-sandbox-setup)
8. [Admin access](#admin-access)
9. [Security model](#security-model)
10. [Financial reporting](#financial-reporting)
11. [Production deployment](#production-deployment)
12. [Troubleshooting](#troubleshooting)

---

## Features

### Customer storefront
- Browse the daily bakery catalog (Saltbread, Croissant, Donut).
- Product detail pages with live stock and price.
- Session-based shopping cart with quantity updates.
- Guest checkout (name, email, phone, address, notes).
- Secure online payment through the gateway sandbox.
- Order confirmation page with auto-refresh while payment is pending.
- Unique order number per checkout (`BNR-YYYYMMDD-XXXXX`).

### Admin dashboard
- **Dashboard overview** — KPI cards (total sales, orders, expenses, gross/net profit), today's sales/orders, pending payments, low-stock list, and Chart.js widgets (6-month sales trend + best-selling products).
- **Product management** — full CRUD, active/inactive toggle, opening stock recorded as a purchase movement.
- **Product cost (COGS) management** — period-based cost history so historical COGS stays correct after a price change.
- **Order management** — paginated list with filters, order detail, status workflow (pending → processing → ready → completed / cancelled), cancel-with-stock-restore.
- **Payment monitoring** — paginated list, detail view with raw gateway payload, manual refund (admin only).
- **Stock management** — adjustment form (purchase / adjustment in / out) + immutable movement ledger with filters.
- **Expense management** — full CRUD with categories, paid/unpaid flag (drives cash flow), date filtering.
- **Financial reports** — Sales report (daily/weekly/monthly + by product), Income statement, Cash flow report, all date-ranged and computed live from real records.

### Payment & security
- Transactions are created **server-side**; the frontend only receives a Snap token / redirect URL.
- **Secret API keys never reach the browser** — only the public client key is exposed.
- Webhook notifications are **signature-verified** (Midtrans `signature_key` SHA-512 or Xendit `X-Callback-Token`).
- **Idempotent** webhook processing via `idempotency_key` — duplicate notifications are ignored.
- Payment status and order status are **managed independently** and only changed by the backend.
- A customer **cannot** mark an order as paid by editing browser data or hitting a frontend URL.
- Password hashing (bcrypt), session-based auth, CSRF protection on every state-changing form, prepared statements everywhere, admin route guards.

---

## Tech stack

| Layer        | Technology |
|--------------|------------|
| Frontend     | HTML5, CSS3, Vanilla JavaScript (ES6 modules, no build step) |
| Charts       | Chart.js 4 (CDN) |
| Backend      | PHP 8+ (custom lightweight MVC, no framework) |
| Database     | MySQL 8 / MariaDB 10.4+ |
| Payments     | Midtrans Snap (default) or Xendit Invoices |
| Autoloading  | PSR-4-style `spl_autoload_register` (no Composer required) |

---

## Project structure

```
bake-n-rise/
├── public/                     # document root (point your web server here)
│   ├── index.php               # front controller (all requests route through here)
│   ├── index_router.php        # PHP built-in dev server router
│   ├── .htaccess               # Apache rewrite + hardening
│   ├── css/                    # app.css (storefront), admin.css
│   ├── js/                     # app.js, payment.js, admin.js
│   ├── images/                 # product images (placeholder)
│   └── favicon.svg
├── config/
│   ├── Config.php              # env loader + config accessors
│   └── routes.php              # route table
├── core/                       # framework: Database, Router, Session, Controller, Model, Validator, Html, Logger, helpers
├── controllers/
│   ├── HomeController, ProductController, CartController, CheckoutController, PaymentController, WebhookController, AuthController
│   └── admin/                  # DashboardController, ProductController, OrderController, PaymentController, StockController, ExpenseController, ReportController
├── models/                     # User, Customer, Product, ProductCost, Order, OrderDetail, Payment, Expense, StockMovement
├── lib/
│   ├── Cart.php                # session cart helper
│   ├── OrderService.php        # checkout orchestration (1 transaction)
│   ├── StockService.php        # stock adjustments
│   ├── PaymentService.php      # idempotent webhook application + refund
│   └── payments/               # PaymentGateway interface + MidtransGateway, XenditGateway
├── views/
│   ├── layouts/                # app.php (storefront), blank.php (auth), admin.php
│   ├── customer/               # home, products, product, cart, checkout, payment, order
│   ├── auth/login.php
│   ├── admin/                  # dashboard, products/, orders/, payments/, stock/, expenses/, reports/
│   └── errors/                 # 403, 404
├── database/
│   ├── schema.sql              # 9 tables (users, customers, products, product_costs, orders, order_details, payments, expenses, stock_movements)
│   └── seed.sql                # admin user, initial catalog + costs + opening stock + sample expenses
├── storage/
│   ├── logs/                   # application, payment and error logs
│   └── uploads/                # (reserved for future image uploads)
├── .env.example
├── .gitignore
├── .htaccess                   # root rewrite (for hosts that can't set DocumentRoot to public/)
└── README.md
```

---

## Requirements

- PHP **8.0+** with `pdo_mysql`, `curl`, `mbstring` extensions.
- MySQL **8.0+** or MariaDB **10.4+**.
- Apache with `mod_rewrite` **or** Nginx with `try_files`, **or** the PHP built-in server for local dev.
- A Midtrans **or** Xendit sandbox account (free).

---

## Quick start (local development)

The fastest way to run the app is with PHP's built-in server.

```bash
# 1. Clone or unzip the project
cd bake-n-rise

# 2. Copy the env file and edit DB + payment credentials
cp .env.example .env
#   - set DB_HOST / DB_NAME / DB_USER / DB_PASS
#   - set APP_URL to http://localhost:8000
#   - set APP_ENV=development and APP_DEBUG=true
#   - paste your Midtrans sandbox Server Key + Client Key

# 3. Create the database and load schema + seed
mysql -u root -p -e "CREATE DATABASE bake_n_rise CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -u root -p bake_n_rise < database/schema.sql
mysql -u root -p bake_n_rise < database/seed.sql

# 4. Start the PHP built-in server from the project root
php -S localhost:8000 -t public public/index_router.php
```

Open <http://localhost:8000> for the storefront and <http://localhost:8000/admin> for the dashboard.

---

## Database setup

The schema creates **9 relational tables** with primary keys, foreign keys, indexes and appropriate data types:

| Table | Purpose |
|-------|---------|
| `users` | admin/staff accounts (bcrypt hashes) |
| `customers` | one row per checkout customer (guest checkout allowed) |
| `products` | bakery catalog; `unit_price` and `stock_quantity` are live values |
| `product_costs` | period-based COGS so historical reports stay correct |
| `orders` | one per checkout; `order_status` and `payment_status` are independent |
| `order_details` | line items with **snapshotted** `unit_price` and `unit_cost` |
| `payments` | one per payment attempt; stores gateway refs, signature, idempotency key |
| `expenses` | operating expenses; `expense_date` (income stmt) vs `paid_at` (cash flow) |
| `stock_movements` | immutable append-only ledger; sum(qty) = `products.stock_quantity` |

All monetary amounts are stored as **integer Rupiah** (no floating point). Historical prices are stored in `order_details` so reports stay accurate even after a product's current price changes.

To (re)initialize:

```bash
mysql -u root -p bake_n_rise < database/schema.sql
mysql -u root -p bake_n_rise < database/seed.sql
```

---

## Payment gateway sandbox setup

The app defaults to **Midtrans** in sandbox mode. To switch to **Xendit**, set `PAYMENT_GATEWAY=xendit` in `.env`.

### Midtrans sandbox

1. Register at <https://dashboard.midtrans.com> and create a **Sandbox** account.
2. Open **Settings → Access Keys** and copy:
   - **Server Key** (server-side, secret) → `MIDTRANS_SERVER_KEY` in `.env`
   - **Client Key** (browser-side, public) → `MIDTRANS_CLIENT_KEY` in `.env`
   - **Merchant ID** → `MIDTRANS_MERCHANT_ID` in `.env`
3. Open **Settings → Configuration → Notification** (or the Snap preferences) and set the **Payment Notification URL** to:
   ```
   https://YOUR-PUBLIC-URL/webhooks/midtrans
   ```
   For local development use a tunnel such as `ngrok http 8000` and put the tunnel URL here.
4. Test cards and payment methods are listed at <https://docs.midtrans.com/en/technical-reference/sandbox-test>.

The webhook is verified with `signature_key = sha512(order_id + status_code + gross_amount + server_key)` as documented by Midtrans. The signature is checked server-side in `lib/payments/MidtransGateway.php`; an invalid signature returns HTTP 401 and is logged.

### Xendit sandbox

1. Register at <https://dashboard.xendit.co> and select **Development** mode.
2. Copy the **Secret key** → `XENDIT_SECRET_KEY` in `.env`.
3. Open **Settings → Webhooks** and add a new webhook for **Invoice paid** (and the other invoice events) pointing to:
   ```
   https://YOUR-PUBLIC-URL/webhooks/xendit
   ```
4. Copy the **Webhook Verification Token** shown on that page → `XENDIT_WEBHOOK_TOKEN` in `.env`. Every Xendit notification is signed with this token in the `X-Callback-Token` header, verified server-side in `lib/payments/XenditGateway.php`.

> **Important:** the sandbox never moves real money. Do **not** simulate successful real-world payments in production by editing browser data — only the verified webhook can mark an order paid.

---

## Admin access

After loading the seed data, sign in at <http://localhost:8000/admin/login>:

| Email | Password | Role |
|-------|----------|------|
| `admin@bakenrise.test` | `admin12345` | admin (full access, incl. refunds & deletes) |
| `staff@bakenrise.test` | `staff12345` | staff |

**Change these credentials immediately in production** (see [Production deployment](#production-deployment)).

---

## Security model

- **Password hashing** — `password_hash()` / bcrypt via `password_verify()`.
- **Session auth** — `Session::login()` regenerates the session id to prevent fixation; cookies are `HttpOnly` + `SameSite=Lax` (+ `Secure` under HTTPS).
- **CSRF protection** — every state-changing form includes a `_csrf` token; `Controller::requireCsrf()` validates it. Webhooks are exempt (they use gateway signatures instead).
- **Prepared statements** — every query goes through `Database::query()` / `insert()` / `update()` which use bound parameters. No string-concatenated SQL.
- **Input validation** — `Validator` validates and trims every backend input before it touches the database.
- **Admin route guard** — `AdminController` enforces a logged-in user on every admin route; `requireAdminRole()` further restricts refunds and deletes.
- **Webhook verification** — signatures are checked server-side; invalid signatures are rejected with HTTP 401.
- **Idempotent processing** — each notification is keyed on `gateway:txn_id:status`; duplicates are short-circuited.
- **No client-side payment status** — the order's `payment_status` is only ever changed by `PaymentService` (after webhook verification or an admin action), never by a frontend request.
- **Secrets in env only** — Server Keys / Xendit secrets live in `.env` and are read via `Config::paymentConfig()`; only the public Client Key is sent to the browser.
- **Hardened `.htaccess`** — blocks dotfiles, `.env`, `.sql`, `.log` and direct access to `/storage`.

### Payment status vs order status

They are **independent** columns on `orders`:

- `payment_status`: `pending`, `paid`, `failed`, `expired`, `refunded`
- `order_status`: `pending`, `processing`, `ready`, `completed`, `cancelled`

A successful payment auto-advances `pending → processing`, but the admin can move an order through `processing → ready → completed` regardless of payment timing. Cancelling an order restores stock and flips a `paid` payment to `refunded`.

---

## Financial reporting

All reports are computed **live** from real database records — nothing is fabricated.

### Sales report (`/admin/reports/sales`)
- Daily, weekly and monthly aggregates of **recognized revenue** (orders with `payment_status='paid'` and `revenue_at` set).
- Sales by product (quantity, revenue, COGS, gross profit per product) using the **snapshotted** `order_details` price/cost.
- Total quantities sold and total recognized revenue.

### Income statement (`/admin/reports/income`)
- **Net sales** = sum of paid order totals in the period.
- **COGS** = sum of `unit_cost × quantity` from order lines (snapshotted at sale time).
- **Gross profit** = net sales − COGS.
- **Operating expenses** broken down by category.
- **Net profit** = gross profit − total operating expenses.
- A clear warning is shown if any sold product has a zero unit cost (i.e. COGS data is incomplete), because gross/net profit would be understated.

### Cash flow report (`/admin/reports/cashflow`)
- **Cash in:** customer payment receipts (by `payments.paid_at`, when money actually arrived).
- **Cash out:** refunds paid back, operating cash payments (by `expenses.paid_at`), gateway fees.
- **Net cash flow**, **opening balance** (all cash movements before the period) and **ending balance**.

### Revenue recognition vs cash receipt
Revenue is recognized on `orders.revenue_at` (set when a payment is marked paid, cleared on refund/cancel). Cash is recognized on the actual receipt/payment date. So the income statement and cash flow report can differ — by design — and refunds/cancellations are excluded from revenue and reflected as cash out.

### Data completeness indicators
The dashboard and income statement surface explicit warnings when:
- any product has no current cost record (`productsMissingCost()`), or
- any sold order line has `unit_cost = 0`.

---

## Production deployment

GitHub Pages **cannot** host this application — it is a full PHP backend, not a static site. Deploy to any PHP-compatible host (shared hosting, VPS, Docker, etc.).

### Option A — shared hosting (cPanel / DirectAdmin)

1. Zip the project contents and upload via the file manager or FTP.
2. Extract so that `public/` is inside `public_html/` (or set your domain's document root to the `public/` folder).
3. Create a MySQL database and user, then import `database/schema.sql` and `database/seed.sql` via phpMyAdmin.
4. Copy `.env.example` to `.env` and fill in production values:
   - `APP_ENV=production`, `APP_DEBUG=false`
   - `APP_URL=https://yourdomain.com` (and `APP_BASE_PATH` if installed in a subfolder)
   - real `DB_*` credentials
   - real (production) Midtrans/Xendit keys
   - a strong random `APP_KEY`
5. **Change the admin password**: in phpMyAdmin run
   ```sql
   UPDATE users SET password_hash = '<bcrypt hash>' WHERE email = 'admin@bakenrise.test';
   ```
   Generate the hash with `php -r "echo password_hash('YourNewPassword', PASSWORD_BCRYPT);"`.
6. Set the webhook URL in your Midtrans/Xendit dashboard to `https://yourdomain.com/webhooks/midtrans` (or `/webhooks/xendit`).
7. Make `storage/logs/` and `storage/uploads/` writable by the web server (`chmod 775`).

### Option B — VPS (Nginx + PHP-FPM)

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/bake-n-rise/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;  # adjust version
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ /\.(env|git) { deny all; }
    location ^~ /storage/  { deny all; }
}
```

### Option C — Apache (mod_rewrite)

If you cannot set `DocumentRoot` to `public/`, the root `.htaccess` rewrites requests to `public/index.php`. Otherwise use the `public/.htaccess` rewrite rules.

### Production checklist

- [ ] `APP_ENV=production` and `APP_DEBUG=false`
- [ ] `.env` is **not** web-accessible (blocked by `.htaccess` / Nginx rule)
- [ ] HTTPS enabled (so session cookies are `Secure`)
- [ ] Admin password changed; default seed admin disabled or removed
- [ ] `storage/logs` and `storage/uploads` writable, not web-served
- [ ] Webhook URL set to the production HTTPS URL in the gateway dashboard
- [ ] **Production** (not sandbox) gateway keys in `.env`
- [ ] Regular database backups configured

---

## Troubleshooting

**"Payment gateway not ready" on the payment page**
The Midtrans Server Key is empty in `.env`. Set `MIDTRANS_SERVER_KEY` (and `MIDTRANS_CLIENT_KEY`) and retry.

**Payments stay "pending" after paying in the sandbox**
The webhook hasn't reached the app. For local dev use a tunnel (`ngrok http 8000`) and set the Midtrans notification URL to the tunnel URL. You can also trigger a status refresh from the admin Payments page, or use the Midtrans dashboard "Re-send notification" button.

**404 on every route**
The web server isn't routing through `public/index.php`. Check the `.htaccess` / Nginx `try_files` rule, and that `DocumentRoot` points to `public/` (or the root `.htaccess` rewrite is active).

**"Database connection failed"**
Check `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` in `.env`, and that the MySQL user has `SELECT/INSERT/UPDATE/DELETE` on the `bake_n_rise` database.

**Charts don't load**
The dashboard fetches JSON from `/admin/api/charts`. Open your browser console — a 403 means your session expired; a 500 means a DB query failed (check `storage/logs/`).

**CSRF errors on admin forms**
Your session expired. Reload the page (which generates a fresh token) and resubmit.

---

## License

This project is delivered as coursework for Bake N Rise. All payment integration uses official sandbox environments — no real money is moved during development.
