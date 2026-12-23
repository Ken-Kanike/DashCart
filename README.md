<div align="center">

<a href="https://mydashcart.vercel.app"><img src="assets/banner.png" alt="DashCart: from farm to fork, in four connected apps" width="100%"></a>

# DashCart

**A farm-to-fork marketplace in four connected apps, with AI agents that do the work, not only the talking.**

Buyers, street vendors, farmers, drivers and operators share one live system.<br>
A recipe becomes a paid order. A photo becomes a graded listing. A spoken sentence becomes a stock update.

[![Live showcase](https://img.shields.io/badge/Live_showcase-mydashcart.vercel.app-1f7a4d?style=for-the-badge)](https://mydashcart.vercel.app)
[![Source code](https://img.shields.io/badge/Source_code-private,_ask_for_access-13261c?style=for-the-badge)](#source-code-access)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232a?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-13261c?logo=mongodb)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285f4?logo=googlegemini&logoColor=white)
![Pusher](https://img.shields.io/badge/Pusher-300d4f?logo=pusher&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

[Try it](#try-it-live) · [Videos](#watch-the-videos) · [Problem](#the-problem) · [What is different](#what-makes-dashcart-different) · [AI](#agentic-ai) · [Apps](#the-four-apps) · [Architecture](#architecture) · [Get the code](#source-code-access)

</div>

> [!NOTE]
> **This is the public home of DashCart.** It holds the explanation, links, videos and screenshots. The source code is in a separate private repository, [Ken-Kanike/MyDashcart](https://github.com/Ken-Kanike/MyDashcart), which shows a 404 page until you have access. [Contact me](#source-code-access) if you want to read it.

## Try it live

Every app has a one-tap demo, so you can look around without an account.

| | App | For | How to enter the demo |
|---|---|---|---|
| <img src="assets/brand/brand-tile.svg" width="36" alt=""> | [**Showcase**](https://mydashcart.vercel.app) | Everyone | Open it. It links to all four apps |
| <img src="assets/brand/customer-tile.svg" width="36" alt=""> | [**Customer**](https://mydashcart-customer.vercel.app) | Buyers | Browse freely, or tap **Explore as demo shopper** on the sign-in page |
| <img src="assets/brand/vendor-tile.svg" width="36" alt=""> | [**Vendor**](https://mydashcart-vendor.vercel.app) | Shops and farmers | Tap **Explore as demo shop** or **Explore as demo farmer** |
| <img src="assets/brand/driver-tile.svg" width="36" alt=""> | [**Delivery**](https://mydashcart-driver.vercel.app) | Drivers | Tap **Try the demo driver** |
| <img src="assets/brand/admin-tile.svg" width="36" alt=""> | [**Admin**](https://mydashcart-admin.vercel.app) | Operators | Tap **Open the demo** |

**Best way to see it:** open the customer and vendor apps side by side. Order from Bandra Fresh Mart as the demo shopper, then accept the order as the demo shop. The tracking page updates by itself.

The first page can take a few seconds to load after a quiet period. Payments run in test mode and nothing is really delivered.

## Watch the videos

These recordings show the real apps on demo data, with captions and no sound. Click a picture to play the video.

| Customer (3:10) | Vendor (1:57) |
|---|---|
| [![Customer walkthrough](assets/videos/customer-poster.jpg)](assets/videos/customer.mp4) | [![Vendor walkthrough](assets/videos/vendor-poster.jpg)](assets/videos/vendor.mp4) |
| Search, cart, checkout, live tracking, and an assistant that turns a recipe into an order. | Live orders, freshness scan, the Digital Munshi, three languages, and a farm with soil sensors. |

| Delivery (1:42) | Admin (1:45) |
|---|---|
| [![Delivery walkthrough](assets/videos/driver-poster.jpg)](assets/videos/driver.mp4) | [![Admin walkthrough](assets/videos/admin-poster.jpg)](assets/videos/admin.mp4) |
| One order from offer to photo proof, with the driver and the buyer side by side. | The control room next to a buyer's phone: assign a driver, cancel an order, see both react. |

## The problem

Fresh produce in Indian cities passes through many hands, and most of the software serves only the person who pays at the end.

- **Street vendors and small shops** run on memory, paper and a phone. Typing a catalog in English does not fit a busy stall, and credit (udhaar) lives in a notebook.
- **Farmers** have few direct ways to reach restaurants and shops, and they often learn that the soil is dry only when the crop shows it.
- **Buyers** cannot judge freshness on a screen, cannot easily compare the shops around them, and have to turn a recipe into a shopping list by hand.
- **Drivers** often accept a job before they know the pay, the route or the load.
- **Operators** see problems late, because each group works in its own tool.

## The solution

DashCart gives each person an app made for their job and connects all of them to the same live order.

```mermaid
flowchart LR
    F["Farmer<br/>sensors, bulk lots"] -->|wholesale| B
    V["Vendor<br/>voice, camera"] -->|retail| B["Buyer<br/>AI assistant, tracking"]
    B -->|order| V
    V -->|ready| D["Driver<br/>route, photo proof"]
    F -->|ready| D
    D -->|delivery| B
    A["Admin<br/>live control room"] -.->|watches and steps in| D
    A -.-> V
    A -.-> B
```

| Problem | What DashCart does |
|---|---|
| Typing stock is slow at a stall | Say "Tomato 40 rupees, 20 kilo" in Hindi, Marathi or English |
| Credit is kept in a notebook | "Shanta Bai paid 200" updates a digital credit book |
| Freshness is hard to see online | One photo gives a score, a grade and a shelf life |
| Farmers lack direct buyers | Graded wholesale lots go straight to business buyers |
| Dry soil is noticed late | Soil sensor readings with low-moisture alerts |
| A recipe is not a shopping list | The assistant builds the cart from shops nearby and takes it to payment |
| Drivers accept jobs blind | Pay, route, items and cash are shown before they accept |
| Operators see problems late | One live pipeline with alerts, and actions that reach every app |

## What makes DashCart different

| | A typical shopping app | DashCart |
|---|---|---|
| **AI** | A chat box that answers questions | An agent that searches live stock, builds a cart and opens payment in the chat |
| **Seller tools** | Forms and dashboards to type into | Voice, camera and three languages, made for a phone at a stall |
| **Who can sell** | Registered stores | Shops, moving carts and farms |
| **Choice** | One store decides what you get | Move any item to another nearby shop, with price, distance and time |
| **Supply** | Starts at the warehouse | Starts at the farm, with soil sensors and wholesale lots |
| **Delivery** | Tracking for the buyer | One order seen live by buyer, vendor, driver and operator |
| **Retail and wholesale** | Usually separate products | One platform, with bulk loads matched to the right vehicle |

## Agentic AI

The AI in DashCart has tools. It reads live data, proposes an action, and the person confirms it.

### Ask DashCart: from a sentence to an order

![The assistant builds a cart from a recipe and opens Review and pay](assets/videos/assistant-preview.gif)

1. The buyer writes "I want to make pav bhaji tonight".
2. The assistant works out the ingredients and **searches the live catalog** near the buyer.
3. It **proposes a cart** of real products with real prices.
4. **Review and pay** opens in the chat. The buyer changes quantities, moves an item to another shop, applies a coupon and pays.
5. "Where is my order?" shows the order's status in the same chat.

### Digital Munshi: a bookkeeper that listens

A munshi is a traditional shop bookkeeper. This one takes typed or spoken instructions and picks one of 13 tools to run: update stock, record credit, total today's sales, check pending orders, read the soil sensors, plan irrigation, look up market prices and more.

### Every AI feature

| Feature | App | What it does |
|---|---|---|
| **Ask DashCart** | Customer | Finds products, builds carts, takes them to payment, reports order status |
| **Recipe helper** | Customer | Turns a dish into steps and a ready-to-buy ingredient list |
| **Fridge scanner** | Customer | Reads a photo of your fridge and suggests what to restock |
| **Price advisor** | Customer | Compares a shop's price with market prices found on the web |
| **Digital Munshi** | Vendor | Runs the shop's stock, sales and credit book by voice or text |
| **Freshness scan** | Vendor | Grades one item from a photo, with price, shelf life and storage tips |
| **Bulk scan** | Vendor | Finds up to 8 kinds of produce in one photo of the stall |
| **Operations briefing** | Admin | Sums up the week in three lines, without personal data |

**Built to be trusted.** The assistant never invents a product or a price: every item comes from the live catalog, and the server prices the order again before payment. Tools act only for the signed-in user. The buyer always presses the pay button.

## One order, live on every screen

![The driver's app and the buyer's tracking page move together](assets/videos/tracking-preview.gif)

The driver's app is on the left and the buyer's tracking page is on the right. When the driver accepts, rides and delivers, the buyer sees each step without a reload. The vendor and the admin follow the same order at the same time.

## The four apps

### <img src="assets/brand/customer-tile.svg" width="28" alt=""> Customer

[Open the app](https://mydashcart-customer.vercel.app) · [Video](assets/videos/customer.mp4) · [All screens](docs/SCREENSHOTS.md#customer)

| Home | AI assistant | Product | Wholesale |
|---|---|---|---|
| ![Home](assets/screens/customer.webp) | ![AI assistant](assets/screens/customer-assistant.webp) | ![Product](assets/screens/customer-product.webp) | ![Wholesale](assets/screens/customer-wholesale.webp) |

- Search that forgives typos and knows Hindi and Marathi names: `tamatar` finds tomato
- Shops and farms ranked by distance, price and rating
- Personal rows such as Buy again and Frequently bought together, computed from real orders
- Coupons, Razorpay (test mode) or cash on delivery, email receipt and PDF invoice
- Live map tracking and a delivery photo
- Wholesale lots straight from farms for business buyers

### <img src="assets/brand/vendor-tile.svg" width="28" alt=""> Vendor

[Open the app](https://mydashcart-vendor.vercel.app) · [Video](assets/videos/vendor.mp4) · [All screens](docs/SCREENSHOTS.md#vendor)

| Today | Orders | Stock | Farm |
|---|---|---|---|
| ![Today](assets/screens/vendor.webp) | ![Orders](assets/screens/vendor-orders.webp) | ![Stock](assets/screens/vendor-stock.webp) | ![Farm](assets/screens/vendor-farm.webp) |

- New orders arrive with a sound: accept, mark ready or cancel in one tap
- Voice and text bookkeeping with the Digital Munshi
- Freshness scan and bulk scan from the phone's camera
- English, हिंदी and मराठी, switched in one tap
- Sales by day, busy hours and a map of where orders go
- For farmers: soil moisture, temperature, weather and wholesale orders

### <img src="assets/brand/driver-tile.svg" width="28" alt=""> Delivery

[Open the app](https://mydashcart-driver.vercel.app) · [Video](assets/videos/driver.mp4) · [All screens](docs/SCREENSHOTS.md#delivery)

| Trips | Trip offer | On the way | Delivered |
|---|---|---|---|
| ![Trips](assets/screens/driver.webp) | ![Trip offer](assets/screens/driver-offer.webp) | ![On the way](assets/screens/driver-ride.webp) | ![Delivered](assets/screens/driver-delivered.webp) |

- Pay, distance, items and cash to collect shown before accepting
- Road routes on the map and live location for the buyer
- Photo proof, plus a cash check for cash orders
- Wholesale loads offered only to vehicles that can carry them
- Earnings by day and every finished trip
- Installs on a phone as a PWA

### <img src="assets/brand/admin-tile.svg" width="28" alt=""> Admin

[Open the app](https://mydashcart-admin.vercel.app) · [Video](assets/videos/admin.mp4) · [All screens](docs/SCREENSHOTS.md#admin)

| Overview | Live map |
|---|---|
| ![Overview](assets/screens/admin.webp) | ![Live map](assets/screens/admin-map.webp) |
| **Wallet** | **AI briefing** |
| ![Wallet](assets/screens/admin-wallet.webp) | ![AI briefing](assets/screens/admin-wide-briefing.webp) |

- A live pipeline of every retail and wholesale order, with alerts for late ones
- Assign a driver, send a trip back or cancel an order, and the other apps react at once
- Driver approval, shop verification and suspension, all in an audit log
- Wallet that shows what the shop, the driver and the platform get
- Price gaps between shops and soil readings from the farms

**[See all screenshots](docs/SCREENSHOTS.md)**

## Architecture

```mermaid
flowchart TB
    S["Showcase<br/>Vite, React"] --> C & V & D & A
    C["Customer<br/>Next.js, Clerk"]
    V["Vendor<br/>Next.js"]
    D["Delivery<br/>Next.js PWA"]
    A["Admin<br/>Next.js"]
    C & V & D & A <--> DB[("MongoDB Atlas<br/>one shared database")]
    C & V & D & A <--> P(["Pusher<br/>real-time events"])
    C & V & A --> AI["Gemini, with Groq fallback"]
    V --> VO["Vapi voice"]
    C --> R["Razorpay, Resend, Tavily"]
    V & D --> CL["Cloudinary"]
```

The four apps are independent deployments that never call each other. They share one database and react to each other's events, so one app can be changed or restarted without touching the rest.

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, Leaflet, Zustand |
| Backend | Next.js route handlers, 80+ API routes, serverless functions in Mumbai |
| Data | MongoDB Atlas, 16 collections, geospatial and time-series data |
| Real time | Pusher Channels, with polling as a backup |
| AI | Google Gemini (text and vision), Groq fallback, Vapi voice, Tavily web search |
| Search and recommendations | MiniSearch, market-basket analysis and collaborative filtering in the app |
| Sign-in and payments | Clerk, signed session cookies, Razorpay |
| Platform | Vercel, Vercel Cron, Cloudinary, Resend, Open-Meteo, OSRM |

### Engineering highlights

- **No double booking.** Each order step is one conditional update, so two drivers cannot take the same trip.
- **The server owns the price.** Prices, discounts and fees are recomputed from the database at checkout.
- **AI that survives quota limits.** Requests rotate across keys and models, and text falls back to a second provider.
- **Privacy by stage.** A driver sees the buyer's name, phone and street only after taking the trip.
- **Recommendations without an ML server.** They run in the app from real order history.

More detail, with sequence and state diagrams: **[How DashCart works](docs/ARCHITECTURE.md)**

## Project status

All five deployments are live as a portfolio demo. These parts are limited on purpose:

- Payments use Razorpay test mode, and refunds are flagged but not paid out.
- New vendor sign-up is closed until an SMS provider is connected. The demo shop and farm are open.
- The farm screen accepts readings from sensor kits, and the demo uses simulated ones.
- Voice calls depend on shared credits. The text Munshi works without them.

## Source code access

| Repository | Visibility | What it holds |
|---|---|---|
| [Ken-Kanike/DashCart](https://github.com/Ken-Kanike/DashCart) | Public | This page: documentation, videos, screenshots |
| [Ken-Kanike/MyDashcart](https://github.com/Ken-Kanike/MyDashcart) | Private | Source code of all five apps and the full technical docs |

Recruiters, reviewers and collaborators are welcome to ask for read access. Send your GitHub username and a line about why you would like to see it:

- **Email:** [junaidshaikh.coding@gmail.com](mailto:junaidshaikh.coding@gmail.com?subject=DashCart%20source%20code%20access)
- **LinkedIn:** [Junaid Shaikh](https://linkedin.com/in/junaid-shaikh-b52918271)
- **GitHub:** [@Ken-Kanike](https://github.com/Ken-Kanike)

## License

Copyright © 2026 the DashCart authors. All rights reserved. You may view and link to this repository and try the live demos. Any other use needs written permission. See [LICENSE](LICENSE).

Product photos come from Wikimedia Commons and keep their own licenses, listed in [CREDITS.md](CREDITS.md). Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

## Authors

**[Junaid Shaikh](https://github.com/Ken-Kanike)**

Swarnim Bane, Harsh Tandel, Rion Tuscano

<div align="center">
<br>

**[Open the live showcase](https://mydashcart.vercel.app)**

</div>
