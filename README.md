# Society Connect

> **Your Society. Your People. Your Community.**

Society Connect is a private, society-specific residential social networking platform built with **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, and **Supabase**.

## What's Inside

1. **Public Website**
   - `/` — Landing page with editorial imagery, problem/solution framing, people discovery preview, clubs/activities showcase, trust & privacy section, and FAQ
   - `/about`, `/features`, `/how-it-works`, `/contact`
   - `/login` & `/signup` (email/password, 18+ confirmation, invite codes, show/hide password toggles, password reset, Google OAuth ready)
   - `/privacy` & `/terms`
2. **Resident Application** (`/app`)
   - `/app` — Personalized Home Dashboard
   - `/app/discover` — **Flagship People Discovery** (search, multi-filter by interests/hobbies/age band/activity preferences, shared-interest matching, connect/accept/decline/cancel/remove/block/report)
   - `/app/communities` — Interest-based society clubs (join/leave/create)
   - `/app/activities` — Real-world common-area meetups with RSVPs and host creation modal
   - `/app/feed` — Calm, spam-free community feed (posts, likes, comments, reporting)
   - `/app/messages` — Consent-based direct messaging (connected neighbors only)
   - `/app/notifications` — Activity & connection inbox
   - `/app/profile` — Resident profile & shared-interest tag editor
   - `/app/settings` — Privacy, discovery visibility, notifications, blocked accounts
3. **Society Admin Console** (`/admin`)
   - Membership verification queue (approve/decline incoming residents)
   - Moderation reports queue (resolve/dismiss)
4. **Platform Admin Console** (`/platform`)
   - Multi-society directory, invite codes, and society active/paused toggles

## Running Locally (Zero Setup Demo Mode)

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Without Supabase credentials configured, Society Connect automatically runs in **Interactive Demo Mode** with local persistence so you can test every feature immediately across Resident, Society Admin, and Platform Admin views.

## Connecting Supabase (Live Backend)

1. Create a project at [supabase.com](https://supabase.com).
2. Run the SQL migration in [`supabase/migrations/0001_initial_schema.sql`](supabase/migrations/0001_initial_schema.sql) inside the Supabase SQL Editor. This creates:
   - Tables with strict PostgreSQL Row Level Security (RLS) isolating every society
   - Separate restricted `membership_verifications` table so flat numbers/addresses are never exposed on resident profiles
   - Storage buckets (`avatars`, `community-uploads`, private `verification-docs`)
   - Realtime publications for `messages` and `notifications`
3. Copy `.env.example` to `.env.local` and fill in:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_APP_URL`
4. Restart `npm run dev`.

## Deploying on Vercel

Push this repository to GitHub, import it in Vercel, add the environment variables from `.env.example`, and deploy.

## Key Privacy Principle

Discoverable profiles **never** include flat numbers, exact residential addresses, personal phone numbers, private emails, or exact birth dates. Verification details live strictly inside `membership_verifications`, protected by RLS for the owner and society/platform administrators only.

