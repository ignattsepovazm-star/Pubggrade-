# PUBGGRADE starter

Responsive Next.js starter for the PUBGGRADE concept.

## Stack
- Next.js 14 / React / TypeScript
- Supabase Auth + PostgreSQL
- Vercel deployment target

## Run locally
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Create a Supabase project and fill in the project URL and anon key.
5. In Supabase SQL Editor, run `supabase/schema.sql`.
6. Run `npm run dev` and open http://localhost:3000.

## Deploy
1. Push this folder to a private GitHub repository.
2. Import the repository in Vercel.
3. Add the two environment variables from `.env.example` in Vercel.
4. Deploy.

## Current scope
This is a starter scaffold, not a finished production service. Pages are responsive and the initial database schema is included. Real upgrade resolution, balance mutation RPCs, admin authorization, withdrawal fulfillment, and prize-code storage are deliberately not implemented. Do not add real-money deposits or real prize redemption until legal, platform-policy, security, and operational checks are complete.

## Security notes
- Keep the Supabase service-role key server-only.
- Never trust a balance or win result sent by the browser.
- Implement balance changes only through audited server-side database functions/transactions.
- Add admin role checks before building admin actions.
- Add rate limiting, email verification, abuse monitoring, and backups before public launch.
