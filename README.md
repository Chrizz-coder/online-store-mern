# E-Commerce API

[Azure API](https://ecom-api-a9crazb4eub0cbeq.centralindia-01.azurewebsites.net/) · [Health check](https://ecom-api-a9crazb4eub0cbeq.centralindia-01.azurewebsites.net/health) · In development

A Node.js and Express REST API for a store that sells products in different sizes and colours. MongoDB stores products, carts and orders. The API also handles addresses, reviews and wishlists.

## From cart to order

1. The [cart controller](backend/src/controllers/cartController.js) checks stock for the selected variant. If three blue shirts are available and two are already in the cart, adding two more fails.
2. The [order controller](backend/src/controllers/orderController.js) calculates the total from the cart and product data on the server.
3. For Razorpay checkout, the [payment controller](backend/src/controllers/paymentControllers.js) checks the HMAC-SHA256 signature over the order and payment IDs. The [order service](backend/src/services/orderService.js) saves the order, updates stock and clears the cart within a MongoDB transaction.

[Product routes](backend/src/routes/productRoutes.js) require authentication and administrator access for product creation, edits and deletion. See the [server entry point](backend/src/server.js) for the full list of route prefixes.

## Run the API locally

Use Node.js 22, npm and a MongoDB replica set or Atlas test cluster. Order transactions require a database that supports transactions.

```sh
git clone https://github.com/Chrizz-coder/online-store-mern.git
cd online-store-mern/backend
npm ci
cp .env.example .env
```

Set `MONGODB_URI` and a fresh `JWT_SECRET` in `backend/.env`. Supply Razorpay **test** values for `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` because the [payment client](backend/src/services/razorpayServices.js) is created when the module loads. Keep this file out of Git.

```sh
npm start
```

The default port is 5000. In a second terminal, run `curl http://localhost:5000/health` to check that the server responds.

## API reference

The [API design notes](docs/04-api-design.md) describe the intended request and response formats. Check the current [cart routes](backend/src/routes/cartRoutes.js) and [product routes](backend/src/routes/productRoutes.js) when wiring up a client.
