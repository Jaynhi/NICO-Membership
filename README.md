# NICO Website

Standalone React site for **Nabunturan Integrated Cooperative (NICO)**: a public website (home, membership guide, application demo, downloadable forms, online-payment guide, savings products) plus **member-portal placeholder pages** (login, dashboard, share capital, contribution, savings, transaction history) that show where real features will go.

Stack: React 19 · TypeScript · Vite · Tailwind CSS v4 · plain CSS design tokens (`src/styles/index.css`). It has no Figma Make dependency.

> **No real accounts or money.** Member login does not sign anyone in, the portal pages are placeholders with no data, and the application form and payment guide are demonstrations that send and charge nothing. See [Backend requirements](#backend-requirements).

## Prerequisites
- Node.js **20.19+** (or 22.12+) and npm

## Install
```bash
npm install
```

## Development
```bash
npm run dev        # http://localhost:5173
```

## Production build and preview
```bash
npm run build      # type-checks, then builds to dist/
npm run preview    # serves dist/ at http://localhost:4173
```
`npm run typecheck` runs the TypeScript check alone; `npm run format` runs oxfmt.

## Routes
Real URL paths are used (`/`, `/membership`, `/membership/apply`, `/forms`, `/online-payment`, `/online-payment/status`, `/savings`, `/member/login`, `/portal`, `/portal/share-capital`, `/portal/share-capital/contribute`, `/portal/savings`, `/portal/transactions`). The host must serve `index.html` for unknown paths; the config below does this.

## Deploy

**Vercel** — import the repo (framework preset *Vite*; build `npm run build`, output `dist`). `vercel.json` already rewrites all paths to `index.html`.

**Netlify** — import the repo. `netlify.toml` sets build `npm run build`, publish `dist`, and the SPA fallback redirect.

Or drag the contents of `dist/` onto any static host that supports a fallback to `index.html`.

### Search-engine indexing
The original Figma Make site was set to `noindex`. That is kept: `index.html` has a `noindex` meta tag and `public/robots.txt` disallows all. Remove both when you are ready to launch publicly.

## Adding the missing images
Place the two original files in `public/` with exactly these names:

| File | Used for |
|---|---|
| `public/nico-logo.png` | Header, footer and portal logo |
| `public/community.jpg` | Homepage hero photograph |

No code changes are needed. Until the files exist, `AssetImage` shows a maroon "N" monogram and a maroon hero panel (the browser console will log a 404 for each missing file until you add them).

## Project structure
```
public/                 favicon, robots.txt, (nico-logo.png, community.jpg)
src/
  App.tsx               path-based router (View -> URL) and page titles
  main.tsx              entry
  types.ts              View, IconName, SavingsProduct
  styles/index.css      design tokens + all styles
  components/{common,forms,layout,portal}/
  data/                 services, requirements, forms, savings, demo transactions
  pages/                public pages
  pages/portal/         member-portal placeholder page
```

## Supabase (database, login, staff area)
The site uses Supabase for member accounts (Auth), the member portal, the staff area and membership applications.

### Setup
1. **Create/update the database.** Supabase dashboard → SQL Editor → New query → paste the **entire contents** of `supabase/schema.sql` (not the file name) → Run. It is safe to re-run; existing data is kept.
2. **Authentication settings** (Authentication → Sign In / Providers → Email): turn **on** "Allow new users to sign up" and turn **off** "Confirm email" so people can create an account and use the portal straight away (suited to evaluation).
3. **Environment variables.** Locally, `.env` is already filled in. On Vercel/Netlify add `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` under Environment Variables before building. Use only the publishable key, never the secret/service_role key.
4. **Make the first staff account (one line).** In the SQL Editor, with the staff member's email:
   ```sql
   insert into public.staff_emails (email) values (lower('staff@example.com')) on conflict do nothing;
   ```
   Then that person creates an account on the website with this email (the "apply first" rule doesn't apply to staff emails). If they already have a login, they become staff immediately. After the first staff account exists, add or remove staff from the website: **Staff area → Staff Accounts**.

### What each role can do
- **Anyone:** submit a membership application. Creating an account requires an application with the same email (setting `signup_requires`: `submitted`, `approved` or `off`).
- **Member (any account):** read-only view of their own record and transactions. A member record is created automatically for every new account, with the next member number (NICO-000001, …).
- **Staff:** are not members (no member record, never listed as members) and see only the staff area: Members, Add Transaction, Applications and Staff Accounts. They can view all members, edit name/phone/status/share-capital target, add transactions (never edit or delete them), and set application status. These rules are enforced by database Row Level Security, not just hidden in the page.

### Sample data
New accounts start with a few clearly labelled **sample** transactions so every page shows something. Before real use, run:
```sql
update public.app_settings set value = 'false' where key = 'seed_sample_data';
delete from public.transactions where is_sample;
```

### Before launching for real members
- Turn **off** "Allow new users to sign up" in Supabase and set `VITE_ALLOW_SIGNUP=false` so the "Create account" option disappears. Then create member logins yourself (or build an approval/invite flow).
- Turn off sample data (above) and delete test members, test applications and test accounts.
- Add CAPTCHA/rate limiting to sign-up and the public application form.
- Enable two-factor sign-in on every Supabase dashboard account, and on staff accounts if you add it.
- Check NICO's Data Privacy Act obligations (applications include ID numbers).

### Code map
`src/lib/supabase.ts` (client), `auth.tsx` (sign-in/up, staff role), `memberData.tsx` (read-only member queries), `pages/portal/Staff.tsx` (staff area), `pages/Application.tsx` (inserts an application).

## Not built yet
- **Online payments / contributions** — needs a payment provider with server-side verification. The site only documents NICO’s published GCash steps.
- **Password reset** (the "Forgot password?" link shows a contact message).
- **File uploads** (statements, receipts, application documents) — would need Supabase Storage with its own policies.
- **Email notifications** and an application-approval flow that creates logins/invites automatically.
- **Official statements** — "Export CSV" is a plain data export.
