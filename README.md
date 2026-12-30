# My Church Portal
A Next.js starter for a multi-tenant church administration platform.

## Included
- Responsive public landing page and pricing overview
- Registration placeholder page
- Supabase browser/server client helpers
- Environment variable template

## Local development
1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local` and add your Supabase project URL and anon key.
4. Run `npm run dev` and open http://localhost:3000.

## Important
This is an application starter, not a production-ready church management system. Authentication, tenant onboarding, role-based access, financial workflows, payment provider adapters, webhook verification, reporting, and production security review must be completed before real church or financial data is entered.

Never commit secrets or service-role keys to GitHub. Configure secrets as environment variables in Vercel.