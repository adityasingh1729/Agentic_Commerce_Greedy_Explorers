# Agentic_Commerce_Greedy_Explorers

**One chat. One plan. One checkout.**

Agentic Commerce is an AI-powered multi-retailer shopping flow: you describe what you need in natural language, get a structured plan, run real product search across retailers, refine by product, and complete checkout with **payment and address entered once** while the system **fans out** per retailer (sandbox). Built for HackNation 2026.

---

## Table of contents

- [The idea](#the-idea)
- [What we built](#what-we-built)
- [User flow](#user-flow)
- [Architecture overview](#architecture-overview)
- [Frontend: deep dive](#frontend-deep-dive)
- [Backend API contract](#backend-api-contract)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Troubleshooting](#troubleshooting)
- [Docs and references](#docs-and-references)

---

## The idea

### Problem

Shopping across multiple retailers is fragmented:

- You re-enter the same address and payment on every site.
- You juggle several carts and tabs with no single view of “what I’m buying and where.”
- There’s no way to describe a full order in one place, get real product results by budget and location, or run one checkout that applies everywhere.

That leads to drop-off, errors, and a poor experience when buying from several stores.

### Solution

**One conversation → one plan → one search → one cart → one checkout.**

- You tell the AI what you need (items, budget, pincode, deadline) in chat.
- The AI returns a structured shopping plan; the frontend merges it with your saved profile and triggers **real** multi-retailer search.
- Results show best picks and alternatives per category with real prices and links.
- You can **refine** any product with one line (e.g. “waterproof”) without starting over.
- One cart holds your selections; a review step shows items and retailers; you enter **payment and address once**.
- The system **fans out** and simulates checkout steps per retailer (Open link → Add to cart → Checkout sandbox) with **live progress** on screen. Safe demo only—no real payment.

### Who it’s for

- Shoppers who buy from multiple retailers and want one plan, one cart, one checkout.
- E-commerce and product teams looking for a demo of AI-driven planning and checkout orchestration.
- Hackathon and innovation audiences interested in agentic, conversational commerce.

---

## What we built

| Feature | Description |
|--------|-------------|
| **Conversational planning** | Chat with an AI assistant; it collects items, budget, pincode, deadline and returns a structured plan (FINAL_JSON). |
| **Profile** | Name, email, phone, address, city, state, pincode, country, currency stored in the browser (localStorage) and reused for chat, search, and checkout. |
| **Spec–profile merge** | When the AI returns a plan, the frontend merges it with profile so `/shop` always gets the user’s pincode and currency. |
| **Real multi-retailer search** | One `/shop` call runs product search (e.g. SerpAPI/Google Shopping) and ranking; results show best pick, runner-up, and budget pick per category. |
| **Search summary** | UI shows “Searched across **x** unique retailers and **y** products” at the top, derived from `raw_results` in the API response. |
| **Per-product refine** | “Refine” re-runs search for a single category (same plan, optional preference text) and merges the result into the current results. |
| **One cart** | Single cart across categories; add/remove/quantity; cart is formatted for the checkout API. |
| **Review step** | Before payment: list of items and retailers that will be used. |
| **Checkout: enter once, fan out** | Payment and address entered once (pre-filled from profile); backend simulates per-retailer steps; optional **SSE streaming** for live step-by-step UI. |
| **Sandbox only** | No real payment; checkout is simulated for demo and as a base for real browser automation (e.g. Playwright) later. |

---

## User flow

1. **Chat** — User types what they need (e.g. “hiking boots and backpack, budget ₹5000, deliver to 400076 by Feb 15”). AI replies and may ask follow-ups.
2. **Plan** — When the user confirms, the AI returns FINAL_JSON (delivery_pincode, delivery_deadline_date, total_budget, budget_currency, items with query and preferences).
3. **Merge** — Frontend merges this spec with profile (pincode, currency) and calls **POST /shop**.
4. **Search** — Backend runs the shopping agent (search + rank); returns `raw_results` and `final_results` (per-category recommendations).
5. **Results** — UI shows “Searched across x unique retailers and y products” and category blocks with best pick + alternatives; user can add to cart.
6. **Refine** — User can refine a category (e.g. “waterproof”); frontend calls **POST /shop** with a one-item spec and merges the response into current results.
7. **Cart** — User opens cart, proceeds to checkout.
8. **Review** — List of items and retailers; then “Continue to payment & simulate”.
9. **Checkout** — Form pre-filled from profile; user clicks “Run simulated checkout”; frontend calls **POST /checkout/execute?stream=1** (or non-streaming). Backend (if mounted) simulates steps per retailer and optionally streams SSE events; UI shows live progress. If the endpoint is missing, frontend falls back to a client-side simulation.

---

## Architecture overview

```
┌─────────────────────────────────────────────────────────────────┐
│  Frontend (React, Vite)                                          │
│  - ProfileContext (localStorage)                                 │
│  - SearchResultsContext (lastSpec, runShop, refine, normalizer)   │
│  - CartContext (cart, getCartForCheckout)                        │
│  - Chat → mergeSpecWithProfile → POST /shop                     │
│  - Checkout: POST /checkout/execute?stream=1 → SSE or JSON      │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Backend (FastAPI, deployed e.g. on Render)                      │
│  - POST /chat   (session + message → reply + optional json_output)│
│  - POST /shop   (shopping spec → raw_results + final_results)    │
│  - POST /checkout/execute (optional; cart + profile → simulate) │
└─────────────────────────────────────────────────────────────────┘
```

- **Frontend:** Single-page app; state in React Context; no backend required to run the UI (it talks to a deployed API via `VITE_API_URL`).
- **Backend:** Separate repo/service; implements `/chat` and `/shop`; optionally `/checkout/execute` (see `checkout_route.py` and [CHECKOUT_BACKEND.md](./CHECKOUT_BACKEND.md)).

---

## Frontend: deep dive

### Contexts and data flow

| Context | Role |
|--------|------|
| **ProfileProvider** | Holds `profile` (name, email, phone, address, city, state, pincode, country, currency). Loads/saves to `localStorage` under `agentic_profile`. Exposes `mergeSpecWithProfile(spec)` so the chat’s `json_output` is merged with profile before calling `/shop`. |
| **SearchResultsProvider** | Holds `searchResults` (normalized shape with `raw_results` and `final_results.items`), `lastSpec`, `shopLoading`, `shopError`, `refineLoadingCategory`. Exposes `runShop(spec)`, `refineForCategory(category, preferencesOverride)`, `clearSearchResults`. All `/shop` responses go through **normalizeShopResponse** so the rest of the app sees a single shape. |
| **CartProvider** | Holds `cartItems` (keyed by product id). Exposes add/remove/update quantity, `getCartProducts()`, `getTotalItems()`, `getTotalPrice()`, `getCartForCheckout()` (formatted for **POST /checkout/execute**), `clearCart()`. |

Provider order in `App.jsx`: `ProfileProvider` → `SearchResultsProvider` → `CartProvider` so profile and search results are available where needed.

### Normalizing the /shop response

The backend may return:

- **Legacy shape:** `{ raw_results, final_results: { items: { [category]: { recommendations } } } }`
- **Flat shape:** `{ budget_summary, [category]: { recommendations, ... }, ... }` (e.g. from combined_shopping_app-style backends)

`normalizeShopResponse(data)` in `SearchResultsContext.jsx`:

- If `data.final_results?.items` exists, uses it as-is (and keeps `raw_results`).
- Otherwise, walks top-level keys: collects `budget_summary` and any value that has `.recommendations` into a new `items` object, and returns `{ raw_results, final_results: { budget_summary?, items } }`.

So the rest of the app (e.g. `buildCategoryDataFromSearch`, `getSearchSummary`) always sees `searchResults.final_results.items` and `searchResults.raw_results`.

### Profile–spec merge

When the AI returns `json_output` (FINAL_JSON), the frontend does not send that JSON to `/chat` again. It:

1. Stores it in chat state and shows the “Your shopping plan” card.
2. Calls `runShop(mergeSpecWithProfile(data.json_output))`.

`mergeSpecWithProfile(spec, profile)` overwrites `spec.delivery_pincode` and `spec.budget_currency` with `profile.pincode` and `profile.currency` when present, so `/shop` always receives the user’s real pincode and currency.

### Search summary (x retailers, y products)

`getSearchSummary(searchResults)` in `SearchResultsContext.jsx`:

- Reads `searchResults.raw_results`.
- For each category: uses `total_products` or `all_products.length` for count; collects all `source` from `all_products` into a `Set` for unique retailers.
- Returns `{ uniqueRetailers, totalProducts }`.

The Index page shows: “Searched across **x** unique retailers and **y** products” when there are results and at least one of these counts is > 0.

### Refine flow

Refine uses the same `/shop` API with a **one-item spec**:

- Builds a spec from `lastSpec` (same delivery_pincode, deadline, total_budget, budget_currency) with `items: [refinedItem]` (query = category, preferences = user’s refine text or existing preferences).
- On success, merges the response into current `searchResults` via `mergeCategoryIntoResults(prev, normalized, category)` so only that category’s block updates.

### Cart and checkout

- **Cart:** Products from search results are added with `setProductQuantity(product, quantity)`; each item has `id`, `name`, `brand`, `price`, `url`, etc. `getCartForCheckout()` returns `{ items: [{ itemId, url, quantity, title, name, brand }] }` for items that have a `url`.
- **Checkout:** `CartModal` sends **POST /checkout/execute** with `cart`, `profile` (shippingAddress, contact, payment), and optional `?stream=1`. If the response is SSE, the frontend parses events (`retailer_start`, `step`, `retailer_done`, `done`) and updates the UI in real time. If the request fails or the endpoint is missing, the frontend runs a client-side simulation so the demo still completes.

### Key files

| Path | Purpose |
|------|--------|
| `src/App.jsx` | Provider tree, router, single route `/` → Index. |
| `src/pages/Index.jsx` | Main page: header, search summary, category list (from `buildCategoryDataFromSearch`), cart CTA, chat input, modals. |
| `src/components/ChatInput.jsx` | Chat thread, plan card, send to **POST /chat**; on `json_output`, calls `runShop(mergeSpecWithProfile(json_output))`; session id in sessionStorage. |
| `src/components/CategorySection.jsx` | Per-category block: best pick + alternatives (ProductCard), Refine input, calls `refineForCategory(category, preference)`. |
| `src/components/ProductCard.jsx` | Product display, add to cart / quantity, uses CartContext and profile currency. |
| `src/components/CartModal.jsx` | Steps: cart → review → checkout (form + “Run simulated checkout”) → done; calls **POST /checkout/execute** and optionally consumes SSE. |
| `src/context/ProfileContext.jsx` | Profile state, localStorage, `mergeSpecWithProfile`. |
| `src/context/SearchResultsContext.jsx` | `runShop`, `refineForCategory`, `normalizeShopResponse`, `buildCategoryDataFromSearch`, `getSearchSummary`, `mergeCategoryIntoResults`. |
| `src/context/CartContext.jsx` | Cart state, `getCartForCheckout`. |
| `src/lib/api.js` | `API_BASE` (from `VITE_API_URL` or default), endpoints: `chat`, `shop`, `checkoutExecute`. |
| `src/lib/currency.js` | `formatPrice(amount, currencyCode)`, symbol map (USD, INR, EUR, GBP). |

---

## Backend API contract

The frontend expects a deployed backend (e.g. `https://agentic-commerce-api-f1fx.onrender.com`) with at least:

### POST /chat

- **Request:** `{ session_id?: string, message: string }`
- **Response:** `{ session_id: string, reply: string, json_output?: object }`
- When the assistant returns a FINAL_JSON plan, the backend should set `json_output` to that parsed object; the frontend then merges with profile and calls `/shop`.

### POST /shop

- **Request:** `{ delivery_pincode: string, delivery_deadline_date?: string, total_budget?: number, budget_currency: string, items: [{ query: string, preferences?: string }] }`
- **Response:** Either:
  - `{ raw_results: object, final_results: { items: { [category]: { recommendations: { best_pick, runner_up, budget_pick }, ... } }, ... } }`, or
  - A flat shape with category keys and `recommendations` (and optionally `budget_summary`); the frontend normalizes it.
- `raw_results` is used for “Searched across x unique retailers and y products” (e.g. `raw_results[category].all_products`, `total_products`, `source`).

### POST /checkout/execute (optional)

- **Request:** `{ cart: { items: [{ itemId, url, quantity, title, name, brand }] }, profile?: { shippingAddress, contact, payment }, headless?: boolean }`
- **Query:** `?stream=1` for SSE.
- **Response (non-streaming):** `{ results: ItemResult[], summary: { total, success, failed } }`
- **Response (streaming):** `Content-Type: text/event-stream`; events: `retailer_start`, `step`, `retailer_done`, `done`. See `checkout_route.py` and [CHECKOUT_BACKEND.md](./CHECKOUT_BACKEND.md).

If this endpoint is not implemented, the frontend falls back to a client-side simulation.

---

## Tech stack

| Layer | Technologies |
|-------|--------------|
| **Frontend** | React 18, Vite 5, React Router 6, Tailwind CSS, shadcn/ui (Radix), TanStack Query, Lucide icons, TypeScript/JSX |
| **State** | React Context (Profile, SearchResults, Cart); sessionStorage (chat session id); localStorage (profile) |
| **Backend (reference)** | FastAPI, Pydantic, Uvicorn; OpenAI (e.g. gpt-4o-mini / gpt-4.1-mini); SerpAPI (Google Shopping); pgeocode; optional checkout_route with SSE |
| **Deploy** | Frontend: static build (`npm run build`), e.g. Vercel/Netlify. Backend: e.g. Render. Env: `VITE_API_URL`, `OPENAI_API_KEY`, `SERPAPI_KEY` (backend). |

---

## Project structure

```
HackNation/
├── README.md                    # This file
├── PROJECT_SUMMARY.md           # Elevator pitch (150–300 words)
├── PROJECT_SUBMISSION_FILLED.md # Submission form content
├── VIDEO_SCRIPT.md              # Demo script (<1 min)
├── TECH_VIDEO_SCRIPT.md         # Technical walkthrough
├── CHECKOUT_BACKEND.md          # How to add /checkout/execute to backend
├── BACKEND_FIX_CORS.md         # CORS fix for Vercel → Render
├── BACKEND_FIX_JSON_ERROR.md   # Fix "JSON object must be str... not dict"
├── report/
│   ├── report.tex               # 1-page LaTeX report
│   └── report.pdf
├── checkout_route.py           # FastAPI router for POST /checkout/execute (optional)
├── package.json                 # Root scripts (e.g. dev from frontend)
└── HackNation2026-frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tailwind.config.ts
    ├── src/
    │   ├── main.tsx
    │   ├── App.jsx
    │   ├── index.css
    │   ├── pages/               # Index, NotFound
    │   ├── components/           # Header, ChatInput, CategorySection, ProductCard, CartModal, ProfileModal, …
    │   ├── context/             # ProfileContext, SearchResultsContext, CartContext
    │   └── lib/                  # api.js, currency.js, utils.ts
    ├── public/
    └── dist/                    # Output of npm run build
```

---

## Getting started

### Prerequisites

- Node.js 18+ and npm (or bun)
- Backend deployed and reachable (or use default `VITE_API_URL`)

### Run the frontend locally

```bash
cd HackNation2026-frontend
npm install
npm run dev
```

Open the URL shown (e.g. http://localhost:5173). Set **Settings** (profile) with pincode and currency so search and plan use your location.

### Environment

- **Frontend:** Create `HackNation2026-frontend/.env` (see `.env.example` if present). Set `VITE_API_URL` to your backend base URL (e.g. `https://agentic-commerce-api-f1fx.onrender.com`). If unset, the app uses the default in `src/lib/api.js`.
- **Backend:** Needs `OPENAI_API_KEY`, `SERPAPI_KEY`; CORS must allow your frontend origin (see [BACKEND_FIX_CORS.md](./BACKEND_FIX_CORS.md)).

### Build and deploy frontend

```bash
cd HackNation2026-frontend
npm run build
```

Upload the `dist/` folder to Vercel, Netlify, or any static host. Configure `VITE_API_URL` in the build environment if your API URL differs from the default.

---

## Troubleshooting

| Issue | What to do |
|-------|------------|
| **CORS error** (“No 'Access-Control-Allow-Origin' header”) | Backend must send CORS headers for your frontend origin. See [BACKEND_FIX_CORS.md](./BACKEND_FIX_CORS.md). |
| **“The JSON object must be str, bytes or bytearray, not dict”** (on confirm order) | Backend’s `process_shopping_list` is calling `json.loads()` on a dict. See [BACKEND_FIX_JSON_ERROR.md](./BACKEND_FIX_JSON_ERROR.md). |
| **Checkout does nothing / fails** | If **POST /checkout/execute** is not implemented, the frontend falls back to a client-side simulation. To have the backend run it (and optionally stream), add `checkout_route.py` and mount it; see [CHECKOUT_BACKEND.md](./CHECKOUT_BACKEND.md). |

---

## Docs and references

- [PROJECT_SUMMARY.md](./PROJECT_SUMMARY.md) — Elevator pitch for jury/demo.
- [VIDEO_SCRIPT.md](./VIDEO_SCRIPT.md) — Sub-1-minute product demo script.
- [TECH_VIDEO_SCRIPT.md](./TECH_VIDEO_SCRIPT.md) — Technical walkthrough (stack, flows, deploy).
- [CHECKOUT_BACKEND.md](./CHECKOUT_BACKEND.md) — How to add and use **POST /checkout/execute** (simulation + SSE).
- [BACKEND_FIX_CORS.md](./BACKEND_FIX_CORS.md) — CORS setup for frontend (e.g. Vercel) calling backend (e.g. Render).
- [BACKEND_FIX_JSON_ERROR.md](./BACKEND_FIX_JSON_ERROR.md) — Fix for `json.loads(dict)` error in `process_shopping_list`.
- `report/report.tex` / `report/report.pdf` — 1-page structured report (problem, audience, solution, USP, tech, results).
