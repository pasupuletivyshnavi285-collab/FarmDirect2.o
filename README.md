# FarmDirect

A full-stack agricultural marketplace connecting farmers directly with customers.

## Run locally

```bash
npm install
npm run dev
```

Start the API in a second terminal:

```bash
cp .env.example .env
npm run server
```

Set `MONGODB_URI` to a local or hosted MongoDB connection string and `JWT_SECRET` to a strong random value.

The API starts without MongoDB and automatically uses temporary memory storage. When MongoDB becomes available, authentication, crops, and orders switch to database-backed storage.

## Included workflows

- English, Telugu, and Hindi interface
- Landing, login, and role registration
- Merchant, customer, and admin dashboards
- Crop search, cart, orders, market prices, and crop assistant
- MongoDB models for users, crops, and orders
- JWT authentication and bcrypt password hashing
