# How DashCart works

A technical overview for readers who want more than the [README](../README.md). The source code is in the private repository [Ken-Kanike/MyDashcart](https://github.com/Ken-Kanike/MyDashcart). [Ask for access](../README.md#source-code-access) if you want to read it.

## Contents

- [The big picture](#the-big-picture)
- [One order, four apps](#one-order-four-apps)
- [Order stages](#order-stages)
- [AI layer](#ai-layer)
- [Search and recommendations](#search-and-recommendations)
- [Money](#money)
- [Security and privacy](#security-and-privacy)
- [Deployment](#deployment)

## The big picture

DashCart is one monorepo with five independent deployments: a landing page and four Next.js apps. The apps never call each other's APIs. They share state in two ways:

1. **One database.** An order placed in the customer app is the same MongoDB document that the vendor accepts, the driver delivers and the admin sees. A written data model is the contract between the apps.
2. **Real-time events.** After each write, the app that made it publishes a Pusher event. The other apps update their screens without a reload, and a poll covers a lost connection.

| App | Users | Sign-in | Main work |
|---|---|---|---|
| Showcase | Everyone | None | Landing page, health checks, daily database keep-alive |
| Customer | Buyers | Clerk (email, Google, GitHub) | Search, AI assistant, checkout, tracking, wholesale |
| Vendor | Shops and farmers | Phone and code, signed session cookie | Orders, stock, photo grading, Digital Munshi, farm sensors |
| Delivery | Drivers | Email and password, signed session cookie | Trip offers, routes, live location, photo proof, earnings |
| Admin | Operators | PIN with owner and demo roles | Live pipeline, assignment, approvals, wallet, audit log |

## One order, four apps

```mermaid
sequenceDiagram
    actor B as Buyer
    actor V as Vendor
    actor D as Driver
    participant S as MongoDB and Pusher
    actor A as Admin
    B->>S: Pay or choose cash on delivery
    S-->>V: New order, with a sound
    S-->>A: Order enters the pipeline
    V->>S: Accept, pack, mark ready
    S-->>B: Tracking page updates
    S-->>D: Trip offer with pay and route
    D->>S: Accept the trip, pick up
    loop While riding
        D->>S: Live location
        S-->>B: Rider moves on the map
    end
    D->>S: Arrive, add photo proof, confirm cash
    S-->>B: Delivered, with the photo
    S-->>A: Money split between shop, driver and platform
```

A cart with items from several shops becomes one order per shop, grouped by one checkout.

## Order stages

```mermaid
stateDiagram-v2
    [*] --> Placed
    Placed --> Accepted: vendor accepts
    Accepted --> Ready: vendor packs
    Ready --> Assigned: driver accepts or admin assigns
    Assigned --> Ready: trip given back
    Assigned --> PickedUp: driver collects
    PickedUp --> Arrived: at the door
    Arrived --> Delivered: photo proof
    Placed --> Cancelled
    Accepted --> Cancelled
    Ready --> Cancelled
    Assigned --> Cancelled: admin only
    Delivered --> [*]
    Cancelled --> [*]
```

- Each change is one conditional database update that matches the expected stage. Two drivers can never take the same trip, and a double tap cannot apply a step twice.
- Stock goes down with a conditional decrement, so it never becomes negative. Cancelling puts it back.
- Wholesale orders use a similar flow and are matched to vehicles that can carry the load.

## AI layer

Google Gemini answers text and vision requests. Groq is the fallback for text. Keys stay on the server and rotate in pools: on a quota error or a timeout, the request moves to the next key or model.

| Feature | App | How it works |
|---|---|---|
| Ask DashCart | Customer | Function calling with three server tools: search products, propose a cart, read the buyer's own orders |
| Recipe helper | Customer | A dish name becomes a recipe and an ingredient list matched to live stock |
| Fridge scanner | Customer | Vision reads a fridge photo and suggests what to restock |
| Price advisor | Customer | Compares a shop price with market prices found by web search |
| Digital Munshi | Vendor | Text or voice picks one of 13 tools: stock, credit book, sales, pending orders, soil, weather, market prices and more |
| Freshness scan | Vendor | One photo gives a score, grade, suggested price, shelf life and storage tips |
| Bulk scan | Vendor | One photo of a stall finds up to 8 kinds of produce |
| Operations briefing | Admin | Turns the week's totals into three lines. No names, phones or addresses are sent |

**Guardrails**

- The model never sets a product, price or total in the cart. Every card comes from the live catalog, and the server prices the order again before payment.
- Tools act only for the signed-in user. The model cannot choose another account.
- The assistant proposes a cart. The buyer reviews it and presses the pay button.
- Every AI route has limits per IP, per user and per day.

## Search and recommendations

Both run inside the customer app, with no separate search or ML server.

- **Search:** BM25 ranking with prefix and typo matching, and a synonym table for Hindi and Marathi names. `tamatar` finds tomato and `kanda` finds onion.
- **Frequently bought together:** market-basket rules (support, confidence, lift) over past checkouts.
- **Customers also bought, Picked for you:** item-to-item collaborative filtering with cosine similarity.
- **Buy again:** the buyer's own items by frequency, with recent orders weighted higher.

## Money

- The server recomputes every price, discount and fee from the database. Prices sent by the browser are never trusted.
- Razorpay runs in test mode. The server verifies the payment signature before it places the orders, and a replayed payment places nothing.
- The admin wallet splits each delivered order between shop, driver and platform, with the formula on screen.

## Security and privacy

- Sessions are signed httpOnly cookies. Every private route reads the user from the session, never from the request.
- Buyers read only their own orders. Drivers see a buyer's name, phone and street only after they take the trip.
- The admin demo role gets phones, emails and family names already masked by the server.
- Uploads are checked by file content, not by file name.
- Inputs are validated against field lists, and sensitive routes are rate limited.
- Every admin action is written to an audit log with the state before and after.

## Deployment

Each app is its own Vercel project and builds from one folder of the monorepo. Functions run in Mumbai, next to the database. Each app answers a health check, which the [showcase](https://mydashcart.vercel.app) uses for its live badges. A daily cron job keeps the free database cluster awake.

[Back to the README](../README.md) · [All screenshots](SCREENSHOTS.md)
