# WF — Mock Toast POS API

## What it does
A fake, self-contained version of the Toast POS API, built entirely in
n8n. It lets you test **WF2 (Toast POS to Daily Email Dashboard)** end to
end without needing a real Toast account, API keys, or a live restaurant.

## Why it exists
Toast POS access requires a paid account and partner approval, which is a
slow process. This mock server returns realistic, Toast-shaped JSON so you
can build, demo, and debug WF2 immediately.

## How it works
It's a single router pattern:

1. Several **Webhook** nodes each listen on a different path:
   - `GET /mock-toast/restaurants`
   - `GET /mock-toast/orders`
   - `GET /mock-toast/orders/v2/orders`
   - `GET /mock-toast/sales`
   - `GET /mock-toast/menus`
   - `GET /mock-toast/health`
   - `POST /mock-toast/authentication/v1/authentication/login`

2. All of them feed into one **Mock Toast Router** (Code node), which:
   - Reads the incoming request URL to figure out which endpoint was hit
   - Holds all the fake data in memory (one restaurant, 3 sample orders —
     2 approved, 1 voided — and a small menu)
   - Returns the right JSON shape for whichever endpoint matched

3. **Respond to Client** (Respond to Webhook) sends the JSON back with the
   correct HTTP status code.

## Included mock data
- **Restaurant:** "Demo Restaurant", Mumbai, INR currency
- **Orders:** 3 sample orders today (dine-in, take-out, delivery — one
  voided) with real Indian-restaurant menu items (Paneer Butter Masala,
  Chicken Biryani, Masala Dosa, etc.)
- **Menus:** Main Course, Breads, Beverages & Desserts
- **Auth:** returns a fake bearer token for any login request

## Endpoints reference

| Method | Path | Returns |
|---|---|---|
| POST | `/mock-toast/authentication/v1/authentication/login` | Fake access token |
| GET | `/mock-toast/orders` or `/mock-toast/orders/v2/orders` | List of sample orders |
| GET | `/mock-toast/restaurants?guid=demo-restaurant-001` | Restaurant details |
| GET | `/mock-toast/sales` | Daily sales totals |
| GET | `/mock-toast/menus` | Menu items |
| GET | `/mock-toast/health` | `{ "status": "ok" }` health check |

## How to use it with WF2
1. Import and activate this workflow in n8n first.
2. Copy its webhook base URL (n8n shows this on each Webhook node), e.g.
   `https://your-n8n-instance/webhook/mock-toast`
3. Paste that URL into WF2's **WF2 Configuration** node as
   `toastApiBaseUrl`.
4. Run WF2 — it will now "talk" to this mock API exactly like it would
   talk to the real Toast API.

## Customizing
- Edit `RESTAURANT`, `ORDERS`, and `MENUS` inside the **Mock Toast
  Router** code node to change the sample data returned.
- Add a new fake endpoint by creating another Webhook node with path
  `mock-toast/<name>`, wiring it into **Mock Toast Router**, and adding a
  matching `if (endpoint.indexOf('<name>') === 0)` branch.
