Telipluspinnacle - Production-ready Demo (Express + Postgres + Stripe)

Overview
--------
This project is a production-minded demonstration of Telipluspinnacle with:
- Secure authentication (bcrypt-hashed passwords, JWT in HttpOnly cookie)
- PostgreSQL storage for users and transactions
- Stripe Checkout (test mode) with webhook to credit user balance
- Basic protections: helmet, rate limiting, parameterized queries

IMPORTANT: This is a demo. Before going live:
- Use strong secrets (JWT_SECRET)
- Run under HTTPS
- Review Stripe production requirements and compliance for payments
- Do NOT collect SSN/National ID unless you are legally authorized and have strong protections

Local setup (quick)
-------------------
1. Install PostgreSQL and create a database. Ensure you can connect via DATABASE_URL.

2. Copy example env:
   cd server
   cp .env.example .env
   # edit .env with correct DATABASE_URL and Stripe test keys

3. Install dependencies:
   npm install

4. Run DB migration (option A: psql command)
   psql "$DATABASE_URL" -f migrations/001_init.sql

   Option B: use the included npm script (requires psql available in PATH):
   npm run migrate

5. Start server:
   npm start
   Server listens on http://localhost:4242

6. For Stripe webhook testing locally:
   - Start ngrok: ngrok http 4242
   - In Stripe Dashboard -> Developers -> Webhooks, add endpoint:
     https://<ngrok-id>.ngrok.io/webhook
     Subscribe to event: checkout.session.completed
   - Copy the webhook signing secret into STRIPE_WEBHOOK_SECRET in your .env

Deploying to Render (recommended)
--------------------------------
1. Create a new Web Service on Render, connect to your repo.
2. Set build command: `npm install`
3. Set start command: `npm start`
4. Add environment variables in Render dashboard:
   - DATABASE_URL
   - JWT_SECRET
   - STRIPE_SECRET_KEY
   - STRIPE_WEBHOOK_SECRET
   - NODE_ENV=production
   - SUCCESS_URL=https://your-site.onrender.com
   - CANCEL_URL=https://your-site.onrender.com
5. Configure a Render Background Worker or use the same service to receive webhooks (Render supports it).
6. In Stripe Dashboard, set webhook URL to: https://your-site.onrender.com/webhook

Security notes
--------------
- Cookies are HttpOnly and Secure in production.
- Validate and cap amounts server-side.
- Consider adding CSRF protection for non-GET state-changing endpoints.
- Use a managed database (Render Postgres, Neon, Supabase) in production.
- Use TLS (Render and Vercel provide TLS automatically).

If you'd like, I can:
- Generate a GitHub repository with this code.
- Walk you through connecting the repo to Render and setting env vars.
- Harden auth further (refresh tokens, rotation), role-based access, or KYC flows (legal-heavy).

