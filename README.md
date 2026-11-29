# Online Store – React & Node.js

An online store web application with a **React + Redux Toolkit** client and a **Node.js / Express** REST API, deployed to **AWS EC2** through a **GitHub Actions** CI/CD pipeline.

Built independently as part of a development training program, following a written specification.

## Features

**Visitors**
- Browse the product catalog, shown as product cards.
- Sign up and log in.

**Logged-in users**
- Add products to a shopping cart, change quantities, remove items.
- The cart shows the price per row (price × quantity).
- Confirm the cart to place an order.

**Admin**
- Add, edit and delete products.
- See all orders in an expandable table. Each row opens to show the products in that order and their quantities.
- See all users.

## Tech stack

| Part | Technologies |
|---|---|
| Frontend (`front-end/buyonline`) | React 18, Redux Toolkit (slices + async thunks), React Router, Material UI, Axios |
| Backend (`back-end`) | Node.js, Express, CORS |
| Data storage | JSON files (`products.json`, `orders.json`, `users.json`) |
| CI/CD & hosting | GitHub Actions, AWS EC2, PM2 |

## Architecture

**Frontend:** the Redux store has three slices:
- `product`: catalog, add, update, delete
- `order`: current cart and the orders list
- `user`: current user, login status, users list

All HTTP calls live in one module, `src/comp/App/ProjectAPI.js`.

**Backend:** routers (`router/`) and controllers (`controller/`) for products, orders and users. Data is read from and written to JSON files. Every request is logged to `log.txt`, and unknown routes return a 404 page.

### API endpoints

| Resource | Endpoints |
|---|---|
| Products | `GET /api/product`, `GET /api/product/:id`, `POST /api/product`, `PUT /api/product/:id`, `DELETE /api/product/:id` |
| Orders | `GET /api/order`, `GET /api/order/:id`, `POST /api/order` |
| Users | `GET /api/user`, `GET /api/user/:id`, `POST /api/user`, `POST /api/user/login` |

## CI/CD

`.github/workflows/ci-cd.yml` runs on every push to `main`:

1. A path filter (`dorny/paths-filter`) checks whether the **backend**, the **frontend**, or both changed.
2. Only the part that changed is deployed, over SSH to an AWS EC2 server:
   - **Backend:** `git pull`, `npm install`, then `pm2 restart`.
   - **Frontend:** `git pull`, `npm install`, production build, then the build is copied to `/var/www/html`.

## Running locally

```bash
# Backend (listens on port 4000)
cd back-end
npm install
npm start

# Frontend
cd front-end/buyonline
npm install
npm start
```

The API base URL is set in `front-end/buyonline/src/comp/App/ProjectAPI.js` (`baseUrl`). To work against your local backend, change it to `http://localhost:4000/api/`.
