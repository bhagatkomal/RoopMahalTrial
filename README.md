# Roopmahal

Roopmahal now includes:

- a React storefront frontend
- a local SQLite database for `products` and `customers`
- a small Node API server that reads and writes store data

## Run the frontend

```bash
npm run dev
```

## Create the database

```bash
npm run db:init
```

This creates the database file at `data/roopmahal.sqlite`.

## Run the API server

```bash
npm run server
```

The API runs on `http://localhost:3001` and exposes:

- `GET /api/products`
- `GET /api/customers`
- `POST /api/customers`

## Run both locally

Open two terminals:

```bash
npm run server
```

```bash
npm run dev
```

Then open the Vite app URL, usually `http://localhost:5173`.
