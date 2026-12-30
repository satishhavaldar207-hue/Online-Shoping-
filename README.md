# FashionHub

FashionHub is a responsive fashion storefront starter with a React/Vite frontend and Flask/SQLite API. Its shared `catalog.json` contains 81 products: 80 clothing pieces across women's, men's, and kids' collections, plus an accessory. The storefront includes category and price filters, sorting, product details and size selection, cart and wishlist persistence, coupon calculation, checkout, dark mode, and a product-aware styling chat. Server-side adapters are included for OpenAI chat, FASHN virtual try-on, and Razorpay orders.

The sample catalog uses Unsplash image URLs. User-uploaded try-on photos remain in the browser until the user generates a preview; the API forwards them to FASHN only on that explicit action and does not persist the photo.

## Requirements

- Node.js 18+
- Python 3.10+

## Install and run

From the project directory:

```powershell
python -m venv .venv
npm.cmd install
& .\.venv\Scripts\python.exe -m pip install -r server\requirements.txt
Copy-Item server\.env.example server\.env
$env:PATH = "$PWD\.venv\Scripts;$env:PATH"
npm.cmd run dev
```

The frontend is at `http://localhost:5173`; Flask API is at `http://localhost:5001`. The SQLite database is created and seeded automatically on first startup.

If `python` is not on PATH, use the path to your installed Python executable for the first command. You can run the API separately with `& .\.venv\Scripts\python.exe -m flask --app server.app run --port 5001`.

## Configuration

Copy `server\.env.example` to `server\.env` and set a unique `FLASK_SECRET_KEY`. Never commit `.env` or expose provider credentials in frontend code.

| Variable | Purpose |
| --- | --- |
| `FLASK_SECRET_KEY` | Signs short-lived (7-day) authentication tokens. Set a random secret before deployment. |
| `ADMIN_EMAIL` | Email address for the first administrator account. |
| `ADMIN_BOOTSTRAP_TOKEN` | One-time secret required in the registration request to create the administrator account. Remove it from the environment after registration. |
| `FRONTEND_ORIGIN` | Comma-separated allowed browser origins. |
| `OPENAI_API_KEY` | Enables the Fashion AI Assistant using the configured `OPENAI_MODEL`. |
| `FASHN_API_KEY` | Enables FASHN virtual try-on (`tryon-v1.6`). Photo processing is invoked only after the user presses Generate. |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Enables Razorpay orders and server-side payment-signature verification. Without these, cash on delivery remains available. |
| `DATABASE_PATH` | SQLite database path; default is `server\fashionhub.sqlite3`. |

Create a customer account from the sign-in panel or with `POST /api/auth/register` using JSON `{ "name": "Name", "email": "you@example.com", "password": "a-long-password" }`. To bootstrap the admin, configure `ADMIN_EMAIL` and a random `ADMIN_BOOTSTRAP_TOKEN` first and include `"admin_setup_token": "the-configured-token"` in that account's registration request. Remove the bootstrap token after creating the administrator. The storefront checkout supports cash on delivery and Razorpay checkout when credentials are configured. Never use live payment keys for local testing.

## Integrations and API

- `GET /api/health`, `GET /api/products`
- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/account`, `GET /api/orders`
- `POST /api/checkout`, `POST /api/payments/verify`
- `POST /api/assistant`, `POST /api/try-on`
- Protected admin routes: `GET /api/admin/summary`, `POST /api/admin/products`, `PATCH /api/admin/products/<id>`, `DELETE /api/admin/products/<id>`

Authentication uses salted Werkzeug password hashes and signed bearer tokens. Order prices and stock are revalidated on the server. Admin API access requires the signed-in email to match `ADMIN_EMAIL`. API endpoints have rate limits and request-size limits. Do not use Flask's development server in production.

For production, serve the built `dist` assets from a production web server, run Flask behind a WSGI server (for example Gunicorn), use HTTPS, set a persistent secret and database, restrict `FRONTEND_ORIGIN`, and configure provider credentials in the host's secret manager. For multi-instance deployments, replace SQLite and the in-memory rate-limit store with managed PostgreSQL and Redis. Online checkout uses the Razorpay browser widget and server-side order, amount, account, and signature verification; it returns an explicit setup message when credentials are absent.

## Build

```powershell
npm.cmd run build
```
