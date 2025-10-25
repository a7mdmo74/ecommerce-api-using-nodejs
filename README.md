# NodeJS E-Commerce API (v1)

Minimal RESTful e-commerce API built with Node.js, Express and MongoDB.

## Requirements

- Node.js >= 16.13.0
- MongoDB (local or hosted)
- Optional: Stripe account for payments, SMTP for email

## Install

Open a terminal in the project root (Windows):

```powershell
npm install
```

## Run

Development (auto-reload):

```powershell
npm run start:dev
```

Production:

- If using PowerShell / CMD on Windows, set NODE_ENV before running:

```powershell
$env:NODE_ENV="production"; node server.js
# or
set NODE_ENV=production&& node server.js
```

- Or run the script:

```powershell
npm run start
```

Note: package.json uses `NODE_ENV=production node server.js` which may require a Unix-like shell or cross-env on Windows.

## Available scripts

- start:dev — nodemon server.js (development)
- start — NODE_ENV=production node server.js (production)

(See `package.json` for exact scripts and versions.)

## Environment variables

Create a `.env` file with at least:

- PORT
- MONGO_URI
- JWT_SECRET
- STRIPE_SECRET_KEY (if using Stripe)
- EMAIL_USER, EMAIL_PASS (if sending email)
- NODE_ENV

## Main files & structure (high level)

- server.js — application entry
- config/ — database and config helpers
- routes/ — express routes (auth, product, order, cart, etc.)
- models/ — Mongoose models (user, product, order, ...)
- middlewares/ — auth, error handling, file upload, validators
- services/ / utils/ — business and helper logic
- uploads/ — stored uploads

## Key dependencies (high level)

- express, mongoose, dotenv
- jsonwebtoken, bcryptjs (auth)
- multer, sharp (file upload & processing)
- stripe (payments), nodemailer (email)
- express-rate-limit, hpp, compression, cors (security/performance)
