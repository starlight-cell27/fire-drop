# Dropforge

Dropforge is an original, responsive virtual-item upgrade demo built with React, TypeScript, Tailwind CSS, Framer Motion, Express, and PostgreSQL. It uses original vector artwork and a distinct name; it is not affiliated with any game or third-party marketplace. All credits are virtual, and no real payments are supported.

## Requirements

- Node.js 20+
- PostgreSQL 14+

## Run locally

1. Create a PostgreSQL database named `dropforge`.
2. Copy `.env.example` to `.env` and set `DATABASE_URL`. Set a long, unique `ADMIN_PASSWORD` if you want to enable the administrator account.
3. Install dependencies with `npm install`.
4. Start the API and frontend in separate terminals with `npm run server` and `npm run dev`.
5. Open the Vite URL (usually `http://localhost:5173`). The server creates the schema and catalogue on startup.

For a production build, run `npm run build`, set `NODE_ENV=production` and `APP_ORIGIN` to the public site origin, then run `npm start`. The API serves the built frontend in production.

New accounts receive 2,500 virtual credits. An account can claim one additional 1,000-credit demo bonus. Item purchases, sales, upgrades, transaction history, and administrator adjustments are persisted in PostgreSQL. Upgrade outcomes and balances are decided on the server. An admin account is provisioned from `ADMIN_EMAIL` and `ADMIN_PASSWORD` during server startup; never use a default or shared password.

## Deploy to Render

Render deploys the Node.js service from a Git repository; push this project to GitHub first. In Render, create a PostgreSQL database and a Web Service from that GitHub repository. Place both services in the same Render region so the Web Service can use the database's **Internal Database URL**.

Set the Web Service commands:

- **Build Command:** `npm install && npm run build`
- **Start Command:** `npm start`
- **Health Check Path:** `/api/health`

In the service's **Environment** settings, add:

| Key | Value |
|---|---|
| `NODE_ENV` | `production` |
| `DATABASE_URL` | The PostgreSQL database's internal URL from Render |
| `ADMIN_EMAIL` | The email for your administrator account |
| `ADMIN_PASSWORD` | A unique password with at least 16 characters |
| `APP_ORIGIN` | Optional. The exact deployed site origin, such as `https://your-service.onrender.com` |

Save the variables and deploy. The server initializes the database schema automatically. The `APP_ORIGIN` setting is optional: the service checks same-origin requests and recognizes Render's HTTPS reverse proxy. If you add the variable, set it to your actual deployed URL, without a trailing slash.

Before creating resources, review the current Render pricing, sleep/availability limits, and PostgreSQL expiration/retention policy for the plans you choose. Free databases may expire and are not suitable for durable production data; take backups or select a suitable persistent plan. No payment-provider integration is included in this project.
