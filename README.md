# CenterShop API

The API currently provides `GET /api/health`. Authentication is not implemented;
`POST /api/login` and `POST /api/signup` return `501 Not Implemented` rather
than accepting arbitrary credentials.

Run the API locally with:

```bash
bun install
bun run dev
```

For production, set `WEB_ORIGIN` to the exact storefront origin and optionally
set `PORT` (defaults to `3000`):

```bash
WEB_ORIGIN=https://shop.example PORT=3000 bun run start
```

The storefront still needs a real authentication provider, a persistent
catalog/order backend, and a payment integration before it can accept orders.
# WeppDesign
# WeppDesign-api
# WeppDesign-api
