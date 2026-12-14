# Yaredo Café

Responsive React + Vite café storefront for Yaredo Café. Brand colors: coffee brown #3B2418, cream #F5EBDD, caramel #C58B45.

## Run locally

Requires Node.js 20+ and npm.

```bash
npm install
npm run dev
```

## Current functionality

- Home, menu, about, gallery, reservations, contact and cart views.
- Six menu categories, menu search, sample ETB prices and add-to-cart controls.
- Cart quantity changes and subtotal calculation.
- Reservation form validation; currently stores requests in this browser's localStorage only.
- Demo order request saves locally; **no payment provider is configured** and no payment is taken.

## Before accepting real customers

This is the first deployable storefront version, not yet a production ordering backend. Confirm café address, phone, opening hours, menu prices and imagery. Connect Supabase and implement authenticated admin and server-side order/reservation persistence before using it for live customer operations. Do not place a Supabase service-role key in frontend code.

## Build

```bash
npm run build
```

Vite outputs the static site to `dist`, suitable for Render Static Sites. Build command: `npm run build`; publish directory: `dist`.
