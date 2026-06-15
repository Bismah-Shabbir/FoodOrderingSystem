# Foodie Hub — Pizza & Burger Ordering System

**Project:** Foodie Hub — Pizza & Burger Ordering System (Web Technologies Semester Project)
**Name:** Bismah Shabbir
**Roll No:** F24BDOCS1M01026

A simple food ordering website (Pizza & Burgers) with a customer side (menu, cart, buy now)
and an admin side (manage menu, view & update orders). No real backend — all data is
served by **JSON Server** from `db.json`.

## Project structure

```
food-ordering/
├── db.json          ← your "database" (menu items + orders)
├── package.json
├── index.html       ← customer page (menu, cart, place order)
├── admin.html       ← admin page (menu management + orders)
├── css/
│   └── style.css
└── js/
    ├── app.js       ← customer logic
    └── admin.js     ← admin logic
```

## How to run

You need [Node.js](https://nodejs.org) installed (it includes `npm`).

### 1. Install JSON Server (one time)

Open a terminal inside the `food-ordering` folder and run:

```bash
npm install -g json-server
```

(or, if you prefer a local install: `npm install`)

### 2. Start the JSON Server (the "database")

```bash
json-server --watch db.json --port 3000
```

Leave this terminal running. Your data lives at `http://localhost:3000`:
- `http://localhost:3000/menu`
- `http://localhost:3000/orders`

### 3. Open the website

Open `index.html` directly in your browser (double-click it), or serve the folder
with any static server, e.g.:

```bash
npx serve .
```

Then visit the page it gives you (e.g. `http://localhost:3000` for serve — note:
if json-server is already using port 3000, `serve` will pick another port like 3001).

## How it works

### Customer side (`index.html`)
- Browse Pizza / Burger menu, each item shows a picture, description and three sizes
  (Small / Medium / Large) with their own prices.
- Pick a size, adjust quantity, then:
  - **Add to Cart** – adds the item to your cart (cart icon shows item count).
  - **Buy Now** – adds the item to cart and opens the cart drawer immediately.
- Open the **Cart** (top right) to review your order — it's styled like a kitchen
  order ticket. Click **Place Order** to submit.
- On success you get an **Order Number** (e.g. `#1001`) — this is saved to
  `db.json` under `orders` via JSON Server.

### Admin side (`admin.html`)
- **Menu Management** tab:
  - Add a new pizza/burger (name, category, image URL, description, and Small/Medium/Large prices).
  - Edit or Delete any existing menu item.
- **Orders** tab:
  - See every order with its order number, items, sizes, quantities and total price.
  - Change order status: `Pending → Preparing → Completed`.
  - Delete an order once it's done.

## Notes
- Cart data is kept in the browser's `localStorage`, so it stays even if you refresh the page.
- All menu & order data is stored in `db.json` and updated live by JSON Server —
  open that file to see/edit the raw data directly if needed.
- Make sure JSON Server is running on **port 3000** before opening the site,
  otherwise you'll see a "could not connect" message on the menu/orders.
