# Balaji-Super-Market
# Balaji Super Market

A supermarket ordering and store management application connecting a mobile-friendly customer app with a desktop admin dashboard, barcode-assisted inventory management, and a shared PostgreSQL database.

**Status: architecture and implementation plan.** This README describes the intended application. Application code, working integrations, screenshots, deployment, and test results are not yet included. Roadmap checkboxes represent planned work.

## The problem

Customers need a convenient way to order groceries from Balaji Super Market. Store staff need to maintain the product catalog, receive stock using a barcode scanner, process customer orders, and understand sales and inventory without maintaining disconnected spreadsheets.

The central engineering challenge is keeping inventory correct when online orders and store operations happen at the same time.

## Product scope

The first release targets one supermarket, one stock location, packaged products sold in whole units, and customer pickup with payment at collection. Prices use INR. Local delivery, online payments, weighed produce, and multiple branches are later extensions.

The customer application will initially be a responsive web app with a mobile-first interface. The admin application will run in a desktop browser; a native desktop installation is not required. A Progressive Web App installation experience can follow once the core workflows work.

| User | Intended capabilities |
| --- | --- |
| Customer | Register, browse products, search by name/category, manage a cart, place an order, view order status and history, cancel before picking starts |
| Staff | Scan products, receive stock, record counter sales, view orders, pick items, mark orders ready, complete pickup |
| Admin | Manage products, prices and staff permissions; make audited stock adjustments; view sales and inventory reports |

### Customer experience

1. Browse available products with images, unit sizes, prices, and availability.
2. Add quantities to a cart. Adding to a cart does not reserve inventory.
3. Sign in and submit an order with contact details and a pickup preference.
4. Receive a confirmed order number after the server checks prices and reserves stock.
5. Follow progress from confirmed to picking, ready, and completed.
6. Pay at collection and receive an order summary.

### Desktop admin experience

- Add and edit products, categories, images, barcodes, selling prices, and reorder thresholds.
- Scan products into a receiving draft, enter quantities, and confirm the stock receipt.
- Scan products into a counter-sale draft, then complete the sale to update inventory.
- Work through an order queue with customer details, quantities, totals, and allowed status transitions.
- Record a payment at pickup without treating every completed order as automatically paid.
- View low-stock products, daily sales, best-selling items, order counts, and stock movement history.
- Audit changes to prices, stock, permissions, and order status.

## System architecture

Start with a **modular monolith**: one backend application, one relational database, and clear internal modules. This keeps deployment and database transactions manageable while leaving room to extract services if real usage demands it.

```mermaid
flowchart TD
    Customer[Customer app - mobile-first web]
    Admin[Admin dashboard - desktop browser]
    Scanner[USB or Bluetooth barcode scanner]
    API[Backend REST API]
    Auth[Authentication and authorization]
    Catalog[Catalog and pricing]
    Inventory[Inventory and stock ledger]
    Orders[Orders and fulfillment]
    Reports[Sales and inventory reporting]
    DB[(PostgreSQL)]
    Images[Product image storage]

    Scanner -->|Keyboard input into scan field| Admin
    Customer -->|HTTPS| API
    Admin -->|HTTPS| API
    API --> Auth
    API --> Catalog
    API --> Inventory
    API --> Orders
    API --> Reports
    Auth --> DB
    Catalog --> DB
    Inventory --> DB
    Orders --> DB
    Reports --> DB
    Catalog --> Images
```

The boxes behind the API are modules within one backend, not separate deployed services. Both frontends use the API; neither connects directly to the database. PostgreSQL is the source of truth for stock, prices, orders, and permissions. Start with short polling for order updates; add server-sent events only if the user experience needs them.

### Proposed technology choices

| Layer | Proposed choice | Reason |
| --- | --- | --- |
| Customer and admin frontends | React and TypeScript with Vite | Share types and UI components while designing separate mobile and desktop workflows |
| Backend | Node.js, TypeScript, and Fastify | One language across the application with explicit request validation and module boundaries |
| Database | PostgreSQL | Transactions, constraints, and relational reporting for orders and inventory |
| Database access | Prisma with reviewed SQL migrations | Typed database access; use explicit SQL where locking requires it |
| Authentication | Server-side sessions in secure, HttpOnly cookies | Revocable sessions and server-enforced permissions |
| Product images | Local storage in development; object storage in deployment | Keep image files out of relational rows |
| Verification | Vitest, API integration tests against PostgreSQL, Playwright | Cover business rules, concurrency, and real user workflows |
| Local environment | Docker Compose | Reproducible database and application dependencies |
| Continuous integration | GitHub Actions | Run checks and tests on pull requests |

These are proposed choices, not installed dependencies. Select supported versions and commit a lockfile when scaffolding the application. Hosting remains undecided.

## Barcode scanning design

The initial admin scanner integration targets a USB or Bluetooth scanner configured in keyboard/HID mode. It should type the barcode into a focused scan field and submit with an Enter suffix. Confirm this behavior on the actual device before claiming compatibility.

```mermaid
flowchart LR
    Scan[Scan barcode] --> Lookup[Look up barcode in store catalog]
    Lookup --> Exists{Product found?}
    Exists -->|Yes| Draft[Add product to receiving or sale draft]
    Exists -->|No| New[Authorized staff enter product details]
    New --> Save[Save product and unique barcode]
    Save --> Draft
    Draft --> Confirm[Review quantity and confirm operation]
    Confirm --> Transaction[Commit stock changes and ledger entries]
```

- Store barcodes as strings so leading zeros remain intact; enforce uniqueness in the database.
- Support multiple barcodes for one product variant, while keeping different pack sizes as distinct variants.
- A barcode identifies a product. It does not inherently provide its name, image, selling price, or stock quantity. Unknown codes require catalog entry; external product lookup is optional future work.
- Scanning must not change stock immediately. Persist changes only when the user confirms a receipt or completes a sale.
- Distinguish repeated intentional scans from duplicate form submissions: each accepted scan adds a unit to the draft; an idempotency key protects the final write.
- Provide manual barcode entry when hardware is unavailable and an explicit scan mode to avoid typing into the wrong field.
- Webcam scanning is a later enhancement with a manual fallback. Browser-native barcode detection has limited availability and requires a secure context, so it cannot be the only scanning path. See [MDN Barcode Detection API](https://developer.mozilla.org/en-US/docs/Web/API/Barcode_Detection_API).

## Database design

The schema below is a proposed logical model, not an implemented migration.

| Table | Important fields and purpose |
| --- | --- |
| `users` | ID, name, unique login identifier, password hash, role, active flag |
| `sessions` | Hashed session token, user ID, expiry, revocation state |
| `categories` | ID, name, active flag |
| `products` | ID, category ID, unique SKU, name, brand, pack size, price in paise, image key, active flag |
| `product_barcodes` | Unique barcode string, product ID; many barcodes can reference one variant |
| `inventory` | Unique product ID, on-hand quantity, reserved quantity, reorder threshold |
| `stock_movements` | Product ID, signed on-hand delta, movement type, reason, actor, order/receipt reference, timestamp |
| `stock_receipts` / `stock_receipt_items` | Receiving document, supplier reference, product quantities, confirmation status |
| `carts` / `cart_items` | Customer cart and requested quantities; prices remain provisional |
| `orders` | Customer ID (nullable for counter sales), channel, fulfillment status, payment status, contact snapshot, total, timestamps |
| `order_items` | Order/product IDs, product name/SKU/pack-size snapshots, quantity, unit-price snapshot, line total |
| `inventory_reservations` | Order/item reference, product ID, quantity, active/consumed/released state |
| `order_status_history` | Order ID, previous/new status, actor, timestamp |
| `payment_records` | Order ID, amount, method, payment state, actor, timestamp; external reference reserved for future payments |
| `idempotency_keys` | Actor, operation, key, request hash, result reference; unique within actor/operation scope |
| `audit_logs` | Actor, action, entity reference, safe change details, timestamp |

### Data rules

- Use foreign keys, unique constraints, and check constraints rather than relying only on frontend validation.
- Keep `on_hand >= 0`, `reserved >= 0`, and `reserved <= on_hand`. Available quantity is `on_hand - reserved`.
- Use positive integer quantities for this release. Weighed goods require an explicit unit and decimal quantity design later.
- Store currency as integer paise, never binary floating-point values. Calculate totals on the server.
- Preserve order price and product snapshots so catalog edits do not rewrite purchase history.
- Make stock movements append-only; corrections create compensating entries. Update the ledger and inventory balances in the same transaction.
- Deactivate referenced products instead of deleting order history.
- Index barcode lookup, product/category search paths, order creation time/status, and customer order history. Confirm index choices against actual queries.

### Preventing overselling

1. The customer submits product IDs and quantities with an idempotency key.
2. The backend starts a database transaction, claims the idempotency key, and locks relevant inventory rows in a consistent product-ID order.
3. It validates active products, quantities, current server prices, and available inventory. If prices changed from the displayed quote, return the revised quote for customer confirmation.
4. If any item lacks stock, roll back the entire checkout and return an actionable conflict.
5. Otherwise create the order, item snapshots, and active reservations; increase reserved balances and commit together.
6. Completing pickup consumes active reservations, decreases both on-hand and reserved balances, and writes sale movements atomically. Cancelling releases reservations without reducing on-hand stock.

Stock receipts, counter sales, adjustments, cancellation, and completion use the same inventory locking convention. A counter sale can consume only unreserved units. A negative adjustment that would invalidate reservations must be rejected until affected orders are resolved.

Lock the order/reservation state before terminal transitions so repeated cancellation or completion cannot release or consume stock twice. Handle transaction deadlocks with bounded retries. PostgreSQL documents row-level locking behavior in [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html).

For the MVP, reservations remain until completion or cancellation. Staff must cancel abandoned orders to release stock. Automatic expiry is a later feature with explicit customer-facing rules.

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Confirmed: Stock reserved
    Confirmed --> Picking: Staff starts fulfillment
    Picking --> Ready: Items packed
    Ready --> Completed: Payment recorded and pickup confirmed
    Confirmed --> Cancelled: Customer or staff cancels
    Picking --> Cancelled: Staff resolves exception
    Ready --> Cancelled: Staff resolves abandoned pickup
    Completed --> [*]
    Cancelled --> [*]
```

The backend validates each transition and role. Payment state is separate from fulfillment state. For the first release, unavailable items require cancellation and a revised order; substitutions, partial fulfillment, returns, and refunds are deferred.

## Initial API surface

All routes below are planned. Mutating operations require authentication, authorization, validation, and CSRF protection where cookie sessions are used.

| Method and route | Purpose | Access |
| --- | --- | --- |
| `POST /api/v1/auth/register` | Create customer account | Public, rate limited |
| `POST /api/v1/auth/login` | Start session | Public, rate limited |
| `POST /api/v1/auth/logout` | Revoke session | Signed-in user |
| `GET /api/v1/products` | Search/filter paginated catalog | Public |
| `GET /api/v1/products/:id` | Product details and availability | Public |
| `GET /api/v1/me/cart` | Retrieve current cart | Customer |
| `PUT /api/v1/me/cart/items/:productId` | Set requested quantity | Customer |
| `DELETE /api/v1/me/cart/items/:productId` | Remove cart item | Customer |
| `POST /api/v1/orders` | Validate checkout and reserve stock | Customer; idempotent |
| `GET /api/v1/me/orders` | Own order history | Customer |
| `GET /api/v1/orders/:id` | Order details | Owner or authorized staff |
| `POST /api/v1/orders/:id/cancel` | Cancel eligible order | Owner or authorized staff; idempotent |
| `GET /api/v1/admin/products/by-barcode/:code` | Resolve scanned product | Staff/admin |
| `POST /api/v1/admin/products` | Create product and barcode mapping | Admin |
| `PATCH /api/v1/admin/products/:id` | Edit product or deactivate it | Admin |
| `POST /api/v1/admin/stock-receipts` | Confirm received stock | Staff/admin; idempotent |
| `POST /api/v1/admin/stock-adjustments` | Correct stock with a reason | Admin; idempotent |
| `POST /api/v1/admin/counter-sales` | Record an in-store sale | Staff/admin; idempotent |
| `GET /api/v1/admin/orders` | Filter order queue | Staff/admin |
| `PATCH /api/v1/admin/orders/:id/status` | Apply allowed fulfillment transition | Staff/admin; idempotent |
| `POST /api/v1/admin/orders/:id/payments` | Record collection payment | Staff/admin; idempotent |
| `GET /api/v1/admin/reports/sales` | Sales totals and product breakdown | Admin |
| `GET /api/v1/admin/reports/inventory` | Availability, low stock, movements | Admin |

Document request/response schemas in OpenAPI during implementation. Use a consistent error format, pagination limits, and request IDs. Reusing an idempotency key with a different payload must return a conflict.

## Dashboard statistics

- **Sales:** completed, paid orders, including counter sales; exclude cancellations and unpaid orders.
- **Order volume:** count orders by channel and fulfillment status; keep this separate from revenue.
- **Best-selling products:** aggregate quantities from completed, paid orders for the selected period.
- **Low stock:** products whose available quantity is at or below their reorder threshold.
- **Stock reconciliation:** compare opening stock plus movement deltas with current on-hand balances; compare active reservations with reserved balances.

Store timestamps in UTC and use Asia/Kolkata business-day boundaries for reports. Start with indexed SQL queries. Add materialized aggregates only when measured performance justifies them. Gross profit reporting is deferred until purchase costs and an inventory costing policy exist.

## Security and operational design

- Enforce role permissions and customer order ownership in the backend, including every order detail route.
- Hash passwords using a maintained Argon2id implementation; never store plaintext passwords.
- Use HTTPS, secure session cookies, session expiry/revocation, CSRF defenses, and login throttling.
- Keep secrets in environment configuration and publish only placeholder values in `.env.example`.
- Validate image type/size and generated storage paths; restrict catalog uploads to authorized users.
- Avoid logging passwords, session tokens, or unnecessary customer contact details.
- Run migrations deliberately, back up PostgreSQL, and test restoration before real store use.
- Collect structured logs, request IDs, checkout failure counts, stock-conflict counts, and health checks.
- In the MVP, ordering and inventory writes require connectivity. Offline stock reconciliation is outside scope.

## Planned repository layout

```text
balaji-super-market/
├── apps/
│   ├── customer/          # Mobile-first customer frontend
│   ├── admin/             # Desktop store dashboard
│   └── api/               # Auth, catalog, inventory, orders, reports
├── packages/
│   ├── contracts/         # Shared API schemas and types
│   └── ui/                # Shared UI primitives
├── prisma/                # Schema and reviewed migrations
├── tests/                 # Integration, concurrency, and end-to-end tests
├── docs/                  # Architecture decisions, API docs, demo evidence
├── compose.yaml
├── .env.example
└── README.md
```

Only this README currently exists in this project directory. Setup commands will be added after the workspace, scripts, database migrations, and seed data exist and have been verified.

## Implementation roadmap

- [ ] **Milestone 1 — Foundation:** initialize the Git repository and TypeScript workspace; add database migrations, seeded sample products, authentication, permissions, and CI.
- [ ] **Milestone 2 — Catalog and receiving:** build product/category management, barcode lookup, receiving drafts, stock balances, and the movement ledger.
- [ ] **Milestone 3 — Customer ordering:** implement catalog browsing, cart, server-side checkout, reservations, and order history.
- [ ] **Milestone 4 — Store fulfillment:** add order queue, status transitions, cancellation, counter sales, and pickup payment recording.
- [ ] **Milestone 5 — Reports and reliability:** add sales/stock dashboards, concurrency tests, audit history, logging, and a backup/restore drill.
- [ ] **Milestone 6 — Demonstration:** deploy a demo with synthetic data, record the scanner workflow, publish verified setup instructions, and document limitations.

Potential later work: local delivery, camera scanning, expiry/batch tracking, weighed goods, purchase orders, customer notifications, online payments with verified webhooks, returns/refunds, and multi-store inventory.

## Verification and demo scenarios

These are planned acceptance checks, not claims of passing tests:

| Scenario | Expected result |
| --- | --- |
| Two customers order the last unit concurrently | Exactly one succeeds; no negative availability |
| A counter sale races with online checkout | Only available stock can be consumed or reserved |
| Checkout is retried after a network timeout | Same order is returned without a second reservation |
| One item in a multi-item order is unavailable | No partial order or partial reservation remains |
| Cancel/complete requests are repeated | Stock changes occur once; illegal transitions fail |
| A product price changes after ordering | Existing order keeps its price snapshot |
| A barcode has leading zeros or is unknown | Exact code is preserved; unknown code opens catalog entry |
| A confirmed receiving form is submitted twice | Receipt and stock changes occur once |
| A customer requests another customer's order | Access is denied without leaking order details |
| A low-stock adjustment conflicts with reservations | Adjustment is rejected until reservations are resolved |
| Dashboard is compared with known seeded orders | Totals exclude cancelled/unpaid orders and respect date boundaries |

The primary demo should show: scan a product, receive stock, place a customer order, see the reservation in admin, prepare the order, record payment, complete pickup, and verify the resulting inventory and sales report.

## Presenting this project for Aligner AI

The supplied program description asks for a substantial project you own and are actively developing, along with sound engineering judgment. A README supports that evidence; a functioning implementation, meaningful Git history, and tests make the case stronger. Selection is determined by the program's reviewers.

Before submitting, replace plans with verifiable evidence:

- Publish the project in a GitHub repository you own, with working code and incremental commits.
- Complete at least one end-to-end workflow and the inventory race-condition test.
- Include real screenshots, a short demo, reproducible local setup, and actual test results.
- Explain decisions such as a modular monolith, PostgreSQL transactions, barcode lookup boundaries, and deliberately limited MVP scope.
- Show how you reviewed AI-assisted code, found mistakes, and validated the final behavior. Describe your own contribution accurately.
- Use synthetic customer data and keep credentials out of the repository.

**Project summary you can adapt after implementation:**

> Balaji Super Market connects a customer grocery-ordering app with a desktop store dashboard. My focus is inventory correctness across barcode-assisted receiving, counter sales, and online orders. The project uses a shared relational database, transactional stock reservations, an auditable stock ledger, and role-based access. I am developing it incrementally with an AI coding assistant and validating the workflows with integration and concurrency tests.

Use that summary only when it accurately reflects the repository's implementation. Until then, describe the project as being in the architecture/planning stage.