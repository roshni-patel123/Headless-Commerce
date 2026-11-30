# Setup guide

## Requirements

- Node.js 18+
- MySQL 8
- A BigCommerce store (optional for local demo)

## Backend

```bash
cd backend
copy .env.example .env
npm install
```

Fill in `.env`. Minimum for a local demo:

```env
PORT=5000
DATABASE_URL=mysql://root:password@localhost:3306/velora
JWT_SECRET=dev-secret
FRONTEND_URL=http://localhost:5173
```

Create tables:

```bash
npm run db:init
```

Start:

```bash
npm run dev
```

## BigCommerce

The storefront reads products and categories from the Catalog API.

1. BigCommerce admin → **Settings → API → Store-level API accounts → Create API account**
2. Token type: **V2/V3 API token**
3. OAuth scopes — set these to **read-only**:
   - Products
   - Product Images / Videos (if listed)
   - Categories
   - Brands
4. Save and copy:
   - **Access Token** → `BIGCOMMERCE_ACCESS_TOKEN` (long string)
   - Store hash → `BIGCOMMERCE_STORE_HASH`
   - Optional Client ID → `BIGCOMMERCE_CLIENT_ID`

Do **not** paste the Client ID into `BIGCOMMERCE_ACCESS_TOKEN`.

Check the connection:

```bash
cd backend
npm run bc:check
```

Or open http://localhost:5111/api/catalog/status

If this returns `connected: true`, restart the API. Home, shop, and category pages will show live BigCommerce data.

## Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## Guest session

The storefront stores a session id in `localStorage` and sends it as `X-Session-Id`. Cart and wishlist work before anyone signs in.

## Common issues

**MySQL connection refused**  
Catalog still works. Cart, account, wishlist, and newsletter need the database.

**Empty BigCommerce catalog**  
Check the token scopes and that products are visible on the channel.

**CORS errors**  
`FRONTEND_URL` must match the Vite origin, including the port.
