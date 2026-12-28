# Carinderia POS: project showcase

A point-of-sale and stock system for a small Filipino food business (*carinderia*) with one central kitchen (HQ) and several branches. The kitchen cooks and sends dishes out. Each branch sells them along with drinks and snacks, sometimes on credit (*utang*). The app tracks what was sold, what is left, what is on its way, and who still owes money.

The working app was built for a client in 2025, so its code isn't here. This page shows the architecture, data model, main flows, wireframes and screens. All names, branches and figures are made up.

**My part:** most of the architecture, the database connections and the backend.

> Retrospective documentation — written 2026-12-28 against commit `f816b5b` of the private code.

## Architecture

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart LR
    hq["HQ admin"]
    branch["Branch cashier<br/>or supervisor"]

    subgraph next["Next.js app"]
        ui["Pages<br/>sales, stock, transfers,<br/>credit, reports"]
        api["API routes<br/>rules and SQL"]
    end

    db[("MySQL 8<br/>stock, sales,<br/>transfers, credit")]

    hq --> ui
    branch --> ui
    ui -->|"JSON over HTTP"| api
    api -->|"SQL"| db
```

Built with Next.js 16, React 19, TypeScript and MySQL 8.

## Data model

The core tables, read from the database structure. Supporting tables such as categories, units, logs, stock audits and refunds are left out.

### Stock

```mermaid
erDiagram
    ingredients ||--o{ dish_ingredients : "used in"
    dishes ||--o{ dish_ingredients : "made from"
    dishes ||--o{ branch_dish_inventory : "stocked as"
    dishes ||--o{ dish_transfers : "moved in"
    branches ||--o{ branch_dish_inventory : stocks
    branches ||--o{ dish_transfers : "sends or receives"
    branches ||--o{ branch_retail_inventory : stocks
    retail_items ||--o{ branch_retail_inventory : "stocked as"
```

### Sales and credit

```mermaid
erDiagram
    branches ||--o{ sales : records
    users ||--o{ sales : "rung up by"
    payment_methods ||--o{ sales : "paid with"
    sales ||--o{ sale_items : contains
    sales ||--o{ credit_payments : "repaid by"
    dishes |o--o{ sale_items : "sold as"
    retail_items |o--o{ sale_items : "sold as"
```

HQ is a row in `branches` like any other, so HQ and branch stock use the same tables. Raw ingredients are kept only at HQ.

## How the main flows work

### A sale

```mermaid
sequenceDiagram
    actor C as Cashier
    participant P as POS page
    participant A as API
    participant D as MySQL
    C->>P: Add items, choose payment
    P->>A: Send the sale
    A->>D: Start a transaction
    A->>D: Save the sale and its lines
    D->>D: Trigger lowers branch stock
    D->>D: Log a warning if stock is low
    A->>D: Commit
    A-->>P: Sale saved
    P-->>C: Show the receipt
```

### A dish transfer

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Pending: HQ creates it
    Pending --> InTransit: HQ sends it
    InTransit --> Received: Branch receives it
    Received --> [*]
    InTransit: In transit
    note right of Pending: HQ stock drops here
    note right of Received: Branch stock rises here
```

## Design decisions

1. **The database lowers stock, not the API.** Saving a sale line for a dish or drink triggers the stock change in the same transaction, so if the sale fails, the stock change is undone too. The cost is that an important rule is hidden from anyone reading only the TypeScript code.
2. **A transfer moves stock in stages.** HQ stock drops when a transfer is created, and the branch gains stock only when the dishes are marked as received. That shows what is on the road. The cost is that every delivery adds another copy of the dish to the catalog.
3. **Credit is a sale plus payments.** A credit sale is stored like any other sale, and each repayment is its own record. The balance is always calculated, so there is no second number to drift out of step.

## Wireframes

Drawn on 2026-12-28 from the finished screens. They are not the original planning sketches.

### Point of sale

![Wireframe of the point of sale screen](wireframes/pos.svg)

1. Each item shows its stock and price, with a half-price button beside the normal one.
2. The cart stays on screen while the cashier adds items.
3. Credit is chosen as a payment method, like cash or GCash.

### Dashboard

![Wireframe of the dashboard](wireframes/dashboard.svg)

1. Today's totals across the branches.
2. Sales compared by branch.
3. Transfers that haven't been received yet.

### Dish transfers

![Wireframe of the dish transfers screen](wireframes/transfers.svg)

1. Tabs follow the stages of a delivery.
2. Only HQ can create a transfer.
3. One button moves a transfer to its next stage.

### Inventory

![Wireframe of the inventory screen](wireframes/inventory.svg)

1. Counts of low and missing stock come first.
2. An audit compares the system's stock with a physical count.
3. The status column flags items below their minimum.

### Credit

![Wireframe of the credit screen](wireframes/credit.svg)

1. Totals still owed.
2. The balance is calculated from the payments.
3. Payments are recorded from the row.

## Screens

Taken from a demo build on 2026-12-28, running on made-up data.

| | |
|---|---|
| ![Sign in, with a branch](screenshots/login.jpg)<br>Sign in, with a branch | ![HQ dashboard](screenshots/dashboard.jpg)<br>HQ dashboard |
| ![Point of sale](screenshots/pos.jpg)<br>Point of sale | ![Cash payment, with change worked out](screenshots/cash-payment.jpg)<br>Cash payment, with change worked out |
| ![Receipt](screenshots/receipt.jpg)<br>Receipt | ![Credit](screenshots/credit.jpg)<br>Credit |
| ![Dishes, with cost and profit](screenshots/dishes.jpg)<br>Dishes, with cost and profit | ![Dish transfers](screenshots/transfers.jpg)<br>Dish transfers |
| ![New transfer](screenshots/create-transfer.jpg)<br>New transfer | ![HQ inventory](screenshots/inventory.jpg)<br>HQ inventory |
| ![Stock audit](screenshots/audit.jpg)<br>Stock audit | ![Daily sales report](screenshots/reports.jpg)<br>Daily sales report |
| ![Sales trends](screenshots/analytics.jpg)<br>Sales trends | ![Users and roles](screenshots/users.jpg)<br>Users and roles |

## Later addition: sales assistant

I later added this to my own demo build. It isn't part of the client's app.

An admin can ask a question like "Which branch sold the most in the last 7 days?" in English or Tagalog, and gets an English answer with the data behind it.

![Sales assistant answering a question, with the data it used](screenshots/sales-assistant.jpg)

- **It never writes SQL.** A language model on the same computer (Qwen2.5 7B through Ollama) picks one of three read-only reports, and the server runs the query.
- **It can't reach another branch.** The branch limit comes from the login, not from the model.
- **It has to read the data first.** Otherwise the answer is replaced with a refusal, and any number that isn't in the data is flagged.

It answered 13 of 13 test questions as expected. The set is small, and the wording was adjusted on those same questions, so expect some misses on new ones. It was built by directing AI coding agents.

## What I'd do differently

- **Add automated tests.** The original app has none, so mistakes only show up when someone uses the app.
- **Keep one source of truth for the database.** Some code and the database structure drifted apart as features changed. In this demo build, combo sales and cancelling a transfer fail because of it.

## Use

Shown for portfolio purposes. The images and text aren't licensed for reuse.
