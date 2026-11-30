# VELORA — Headless Commerce Store

A production-ready headless storefront for a premium jewelry house.

The shop talks to **BigCommerce** for catalog data and keeps carts, wishlists, accounts, and newsletter signups in **MySQL**. If BigCommerce credentials are empty, a small demo catalog still runs so you can design and browse locally.

**Stack:** Node.js · Express · MySQL · React (Vite) · BigCommerce Catalog API

---

## Project structure

```text
├── backend/                 Express MVC API
│   ├── server.js
│   ├── src/
│   │   ├── app.js
│   │   ├── config/          env, MySQL, BigCommerce client
│   │   ├── controllers/     thin HTTP handlers
│   │   ├── services/        BigCommerce + business logic
│   │   ├── repositories/    MySQL queries
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── validations/
│   │   ├── models/
│   │   └── database/schema.sql
│   └── .env.example
├── frontend/                React storefront
└── docs/                    API + deployment notes
```

---

## Quick start

### 1. MySQL

Create a local database (or let the init script do it):

```bash
cd backend
copy .env.example .env
```

Edit `DATABASE_URL`:

```env
DATABASE_URL=mysql://root:yourpassword@localhost:3306/velora
```

Then:

```bash
npm install
npm run db:init
```

### 2. BigCommerce (optional)

In `backend/.env`:

```env
BIGCOMMERCE_STORE_HASH=your_store_hash
BIGCOMMERCE_ACCESS_TOKEN=your_access_token
BIGCOMMERCE_CHANNEL_ID=1
```

Leave them blank to use the built-in demo catalog.

Create an API account in the BigCommerce admin with **read** access to Products, Categories, and Brands.

### 3. Backend

```bash
cd backend
npm run dev
```

API: [http://localhost:5000](http://localhost:5000)  
Health: [http://localhost:5000/health](http://localhost:5000/health)

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

Store: [http://localhost:5173](http://localhost:5173)

Vite proxies `/api` to the Express server, so you do not need a frontend `.env` for local work.

---

## What is built

**Catalog:** products, details, search, featured, new arrivals, best sellers, related products, categories, brands, homepage bundle.

**Commerce:** cart, wishlist, customer register/login/profile, newsletter.

**Storefront pages:** home, shop, product, category, brand, search, bag, saved, account.

**Security:** Helmet, CORS, rate limits, express-validator, JWT, centralized error handler.

---

## Docs

- [API reference](docs/API.md)
- [Deployment](docs/DEPLOYMENT.md)

---

## Design

VELORA is an original jewelry house — warm ivory, gold accents, Fraunces + Manrope. It is not based on a stock ecommerce theme.
