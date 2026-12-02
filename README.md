# Mood Clothings — Backend API

The REST API behind the **Mood Clothings** online store. It handles customer accounts and authentication, the product catalogue, Paystack payments, order management, custom design briefs and transactional email.

- **Live storefront:** https://moodclothings.com
- **Health check:** `GET /api/health`

---

## Table of contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Tech stack](#tech-stack)
4. [API reference](#api-reference)
5. [Data models](#data-models)
6. [Project structure](#project-structure)
7. [Getting started](#getting-started)
8. [Environment variables](#environment-variables)
9. [Scripts](#scripts)
10. [Deployment](#deployment)
11. [Security](#security)
12. [Known limitations](#known-limitations)
13. [Contact](#contact)

---

## Features

- **Authentication:** email/password registration and login, Google Sign-In (ID token verified server-side), JWT sessions, password reset by emailed link.
- **Role-based access:** `customer` and `admin` roles enforced by middleware.
- **Product catalogue:** public read access; admin-only create, update and delete.
- **Payments with Paystack:** order totals are calculated on the server from database prices, never from client input. Payments are confirmed through both a verification endpoint and a signed webhook.
- **Order management:** customers see their paid order history; admins list, update (status, tracking) and delete orders.
- **Custom design briefs:** customers submit briefs with reference image links; admins review and update their status.
- **Transactional email** through Resend: welcome, order confirmation and password reset.
- **Rate limiting** on authentication endpoints to resist brute-force attempts.

---

## Architecture

```mermaid
flowchart LR
    FE[Frontend storefront<br/>and admin console] -->|HTTPS + Bearer JWT| API[Express API]
    API --> DB[(MongoDB<br/>via Mongoose)]
    API -->|Initialize / verify| PS[Paystack]
    PS -->|Signed webhook<br/>charge.success| API
    API -->|Verify ID token| G[Google OAuth]
    API -->|Send email| R[Resend]
```

### Payment flow

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Backend API
    participant DB as MongoDB
    participant PS as Paystack

    FE->>API: POST /api/payments/initialize (product IDs, qty, size, colour, customer)
    API->>DB: Look up current product prices
    API->>DB: Create order (paymentStatus: pending, trusted total)
    API->>PS: Initialize transaction (amount = trusted total in kobo)
    PS-->>API: authorization_url + reference
    API-->>FE: authorization_url
    FE->>PS: Customer pays on Paystack's hosted page
    par Browser return
        FE->>API: GET /api/payments/verify/:reference
        API->>PS: Verify transaction
    and Server notification
        PS->>API: POST /api/payments/webhook (HMAC-signed)
    end
    API->>DB: Mark order paid (idempotent, amount must match)
    API-->>FE: Confirmation, plus confirmation email to customer
```

Both the verification endpoint and the webhook call the same fulfilment function, so an order is confirmed once and the customer is emailed once, whichever path arrives first.

---

## Tech stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js (CommonJS) |
| Framework | Express 5 |
| Database | MongoDB with Mongoose 9 |
| Authentication | JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `google-auth-library` |
| Security middleware | `cors`, `express-rate-limit` |
| Payments | Paystack REST API |
| Email | Resend REST API |
| Configuration | `dotenv` |
| Development | `nodemon` |

---

## API reference

Base path: `/api`. Authenticated routes expect the header `Authorization: Bearer <token>`. Responses use the shape `{ "success": boolean, "data"?: ..., "message"?: ... }`.

### Authentication — `/api/auth`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/register` | Public | Create an account; sends a welcome email |
| POST | `/login` | Public | Log in with email and password |
| POST | `/google` | Public | Sign in or sign up with a Google credential |
| POST | `/forgot-password` | Public | Email a password reset link (valid 30 minutes) |
| POST | `/reset-password/:token` | Public | Set a new password using the emailed token |
| GET | `/users` | Admin | List all registered users |

### Products — `/api/products`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/` | Public | List all products, newest first |
| GET | `/:id` | Public | Get one product |
| POST | `/` | Admin | Create a product |
| PUT | `/:id` | Admin | Update a product |
| DELETE | `/:id` | Admin | Delete a product |

### Payments — `/api/payments`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/initialize` | Authenticated | Build a trusted order from product IDs and start a Paystack transaction |
| GET | `/verify/:reference` | Authenticated | Verify a transaction with Paystack and finalise the order |
| POST | `/webhook` | Paystack only | Receives Paystack events; verified by HMAC SHA-512 signature |

### Orders — `/api/orders`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/myorders` | Authenticated | The logged-in customer's paid orders |
| GET | `/` | Admin | All paid orders |
| PUT | `/:id` | Admin | Update an order (status, tracking) |
| DELETE | `/:id` | Admin | Delete an order |

### Custom designs — `/api/custom-designs`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/` | Authenticated | Submit a design brief |
| GET | `/` | Admin | List all briefs |
| PUT | `/:id` | Admin | Update a brief's status |
| DELETE | `/:id` | Admin | Delete a brief |

<!-- CONFIRM: GET/PUT/DELETE on /api/custom-designs use the `admin` middleware in customDesignRoutes.js before publishing this table. -->

### Utility

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Returns `{ status: "healthy", timestamp }` |

---

## Data models

| Model | Key fields |
| --- | --- |
| **User** | `name`, `email` (unique), `password` (hashed, optional for Google accounts), `googleId`, `role` (`customer` or `admin`), hashed reset token and expiry |
| **Product** | `name`, `description`, `price`, `category` (`men`, `women`, `kids`, `unisex`), `sub`, `images[]`, `colors[]`, `stockSizes[]`, `tags[]`, `sold` |
| **Order** | `customer` details, `items[]` (product, name, image, colour, size, qty, unit price), `total`, `reference` (Paystack), `paymentStatus` (`pending`, `paid`, `failed`), fulfilment `status`, `tracking` |
| **CustomDesign** | `customerName`, `userEmail`, `userPhone`, `files[]` (name and URL), `notes`, `status` |

All models include `createdAt` and `updatedAt` timestamps.

---

## Project structure

```text
.
├── server.js                  # App entry: middleware, rate limits, routes, error handler
├── config/
│   └── db.js                  # MongoDB connection
├── controllers/
│   ├── authController.js
│   ├── productController.js
│   ├── orderController.js
│   └── paymentController.js
├── middleware/
│   └── authMiddleware.js      # protect (JWT) and admin (role) guards
├── models/
│   ├── User.js
│   ├── Product.js
│   ├── Order.js
│   └── CustomDesign.js
├── routes/
│   ├── authRoutes.js
│   ├── productRoutes.js
│   ├── orderRoutes.js
│   ├── paymentRoutes.js
│   └── customDesignRoutes.js
├── utils/
│   └── sendEmail.js           # Resend email helper
└── package.json
```

---

## Getting started

### Prerequisites

- Node.js 20 or newer
- A MongoDB database (local or MongoDB Atlas)
- Accounts for Paystack, Resend and Google Cloud (OAuth client ID) if you want to exercise those features

### Installation

```bash
git clone <this-repository-url>
cd <repository-folder>
npm install
cp .env.example .env     # then fill in the values
npm run dev
```

The server starts on `PORT` (default `5000`). Check it with:

```bash
curl http://localhost:5000/api/health
```

---

## Environment variables

Created a `.env` file in the project root. **Never commit real values**; keep `.env` in `.gitignore`.

| Variable | Required | Description |
| --- | --- | --- |

---

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the server with Node |
| `npm run dev` | Start with `nodemon` (auto-restart on changes) |

---

## Deployment

The API is deployed on **Render** as a Node web service.

- **Build command:** `npm install`
- **Start command:** `npm start`
- **Environment:** set every variable from the table above in the Render dashboard.
- **Reverse proxy:** the app sets `trust proxy` so rate limiting uses each visitor's real IP behind Render's proxy.
- **CORS:** allowed origins are defined in `server.js` (production domains and local development). Update this list if the frontend domain changes.
- **Paystack webhook:** in the Paystack dashboard, set the webhook URL to `https://<your-api-domain>/api/payments/webhook`.

---

## Security

- **Passwords:** hashed with bcrypt (10 salt rounds); never returned by the API.
- **Sessions:** signed JWTs with a 30-day expiry, verified on every protected request.
- **Authorisation:** `protect` and `admin` middleware guard protected routes. Admin-only: product writes, all-orders listing, order updates and deletion, user listing, and custom design management.
- **Google Sign-In:** the ID token is verified against Google with the configured client ID before any account is created or linked.
- **Password reset:** a random token is emailed to the user and only its SHA-256 hash is stored. It expires after 30 minutes and is cleared once used.
- **Payment integrity:**
  - Prices are looked up in the database; client-submitted prices and totals are ignored.
  - The amount Paystack reports must exactly match the stored order total or the payment is rejected.
  - Order finalisation is idempotent, so retries and duplicate events cannot double-confirm or double-email.
  - The webhook verifies Paystack's HMAC SHA-512 signature against the raw request body.
- **Rate limiting:** 10 requests per IP per 15 minutes across authentication routes, and 6 attempts per IP per 15 minutes on login.
- **CORS:** restricted to an explicit allowlist of origins.
- **Secrets:** all keys are read from environment variables; none are committed.
- **Reporting a vulnerability:** please email **info@moodclothings.com** rather than opening a public issue.

---

## Known limitations

- Request bodies are not schema-validated or sanitised beyond Mongoose's own type checks; adding a validation layer (for example Zod) and security headers (`helmet`) is planned.
- JWTs cannot be revoked before expiry.
- List endpoints (products, orders, users, custom designs) are not paginated.
- Registration and password-reset responses reveal whether an email is registered, which is a deliberate usability trade-off.
- Email delivery depends on Resend; failures are logged and do not block the API response.

---

## Contact

**Mood Clothings**
48 Ogunlana Drive, Surulere, Lagos 100242, Nigeria
Email: info@moodclothings.com · Phone / WhatsApp: +234 906 562 3779

---

© Mood Clothings. All rights reserved. <!-- TODO: replace with a LICENSE file if the code is to be shared under specific terms. -->
