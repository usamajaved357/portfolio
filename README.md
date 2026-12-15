# Portfolio · Usama Javed

Products I've designed, built and shipped: AI SaaS, e-commerce, booking systems, and web and mobile apps.
Screenshots use demo or test data.

**Projects:** [SellingSquads](#sellingsquads) · [Canzey](#canzey) · [Shark Driving School](#shark-driving-school) · [Preppal](#preppal) · [Mualim Ul Furqan](#mualim-ul-furqan)

---

## SellingSquads

**AI SaaS for eBay dropshipping teams** · [sellingsquads.com](https://sellingsquads.com)

A multi-tenant platform that runs a whole eBay business from one workspace. Paste a competitor link and a supplier link, and AI writes the full listing (title, category, item specifics, description, price), then publishes it to eBay. Orders, sourcing, tracking, returns, cases, analytics and team activity all live in the same app.

**What I built**
- Express API with PostgreSQL (raw SQL, versioned migrations), JWT auth and per-account permissions for teams and agencies
- eBay REST and Trading API integration, including push notifications for orders and cases
- AliExpress Dropshipping API for supplier prices, variants and order placement
- AI listing generation with the Claude API, plus AI image editing for listing photos
- Next.js dashboard with live updates, Stripe subscriptions and a Chrome extension
- Deployed on Railway with Cloudflare R2 storage

`Node.js` `Express` `PostgreSQL` `Next.js` `TypeScript` `Claude API` `eBay APIs` `AliExpress API` `Stripe` `Cloudflare R2` `Railway`

| | |
|---|---|
| ![Home](sellingsquads/1-home.jpg) | ![Dashboard](sellingsquads/2-overview.jpg) |
| ![AI listings](sellingsquads/3-ai-listings.jpg) | ![Orders](sellingsquads/4-orders.jpg) |
| ![Analytics](sellingsquads/5-analytics.jpg) | ![Research](sellingsquads/6-research.jpg) |
| ![Listing from photos](sellingsquads/7-photos.jpg) | ![Teams](sellingsquads/8-teams.jpg) |

---

## Canzey

**E-commerce app with prize draws, built for a client in Iraq** · [Google Play](https://play.google.com/store/apps/details?id=com.canzey.app) · [Admin panel](https://admin.canzey.com)

Every T-shirt bought earns a ticket for a prize draw, and donating the shirt earns two. I built the whole product: the mobile app, the API behind it, and the admin panel the client uses to run products, campaigns, orders and draws.

**What I built**
- Flutter app for iOS and Android with BLoC, Firebase auth (email, Google, Apple, phone OTP) and push notification routing
- Express and MySQL API serving the app and the admin panel
- React admin panel for orders, products, prize campaigns, draws, winners, banners and notifications
- Draw logic: tickets per purchase, double tickets for donations, sell-out triggers and winner selection
- App Store and Google Play releases, managed with the client

`Flutter` `Dart` `Node.js` `Express` `MySQL` `React` `Vite` `Tailwind CSS` `Firebase`

**Mobile app**

| | | |
|---|---|---|
| ![Home](canzey/app-1-home.jpg) | ![Shop](canzey/app-2-shop.jpg) | ![Product](canzey/app-3-product.jpg) |
| ![Prizes](canzey/app-4-prizes.jpg) | ![Draws](canzey/app-5-draws.jpg) | ![Tickets](canzey/app-6-tickets.jpg) |

**Admin panel**

| | |
|---|---|
| ![Dashboard](canzey/admin-dashboard.jpg) | ![Orders](canzey/admin-orders.jpg) |
| ![Prize campaigns](canzey/admin-campaigns.jpg) | ![Draw winner](canzey/admin-draw-winner.jpg) |

---

## Shark Driving School

**Website and booking system for a Manchester driving school** · [sharkdrivingschools.com](https://www.sharkdrivingschools.com) · [Code](https://github.com/usamajaved357/sharkDrivingSchool)

A fast marketing site with a page for every area covered, plus a three-step online booking flow that sends each request to the school.

**What I built**
- Astro static site with TypeScript and a custom design system, built from the approved design
- Local SEO area pages generated from shared data
- Hono REST API that runs on Node locally and on Cloudflare Workers with D1 in production, from one codebase
- Shared Zod schemas between the site and the API, Vitest tests, and CI deploys through GitHub Actions

`Astro` `TypeScript` `Hono` `Cloudflare Pages` `Cloudflare Workers` `D1` `Zod` `Vitest`

| | |
|---|---|
| ![Home](shark/1-home.jpg) | ![Prices](shark/2-prices.jpg) |
| ![Area page](shark/3-area-page.jpg) | ![Booking step 1](shark/4-booking-1.jpg) |
| ![Booking step 2](shark/5-booking-2.jpg) | ![Booking step 3](shark/6-booking-3.jpg) |

<p align="center">
  <img src="shark/7-home-mobile.jpg" width="260" alt="Home on mobile">
  &nbsp;&nbsp;
  <img src="shark/8-booking-mobile.jpg" width="260" alt="Booking on mobile">
</p>

---

## Preppal

**Storefront and admin for a ready-to-cook food brand in Sahiwal** · [Code](https://github.com/usamajaved357/preppal)

Customers order fresh prep (pastes, masala bases, marinated meat) the night before and pay cash on delivery. The owner runs orders, riders, delivery areas and stock from a separate admin panel.

**What I built**
- pnpm and Turborepo monorepo with a shared package for Zod schemas, types and the order status machine
- Hono API on Cloudflare Workers with D1 (SQLite via Drizzle ORM) and R2 for product images
- React 19 storefront with TanStack Router and Query, a Zustand cart and an order cut-off timer
- Admin panel behind Cloudflare Access, with a delivery board, rider assignment and delivery areas

`TypeScript` `React` `Hono` `Cloudflare Workers` `D1` `R2` `Drizzle` `TanStack` `Tailwind CSS`

| | |
|---|---|
| ![Store home](preppal/1-store-home.jpg) | ![Product](preppal/2-product.jpg) |
| ![Checkout](preppal/3-checkout.jpg) | ![Admin delivery board](preppal/5-admin-orders.jpg) |

<p align="center">
  <img src="preppal/4-store-mobile.jpg" width="260" alt="Store on mobile">
</p>

---

## Mualim Ul Furqan

**Website and booking for online one-on-one Quran classes** · [Code](https://github.com/usamajaved357/mualim-ul-furqan)

A bilingual (English and Arabic) site for families in the UK, US and Europe, with a free-class booking flow.

**What I built**
- React 19 and Vite site with Tailwind CSS v4 and React Router
- Booking flow with time-zone-aware slots and a booking API
- Accessibility checks (jsx-a11y), unit and component tests with Vitest and Testing Library

`React` `TypeScript` `Vite` `Tailwind CSS` `Vitest`

![Home](mualim/1-home.jpg)

| | |
|---|---|
| ![Courses](mualim/2-courses.jpg) | ![Booking](mualim/3-booking.jpg) |

<p align="center">
  <img src="mualim/4-home-mobile.jpg" width="260" alt="Home on mobile">
</p>

---

### Work with me
[LinkedIn](https://www.linkedin.com/in/usamajaved357/) · [Upwork](https://www.upwork.com/freelancers/~015011562a5e20b980) · [GitHub](https://github.com/usamajaved357)
