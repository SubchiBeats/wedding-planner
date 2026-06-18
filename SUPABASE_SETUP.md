# Optional cloud sync — Supabase setup

Bunny's Big Day is **local-first**: it works fully offline with no account, storing
everything in the browser. Cloud sync is **optional** — when a couple signs in, their
planner is backed up to a private row in your Supabase project and synced across devices.

Follow these 3 steps once, then send me your **Project URL** so I can switch it on.

---

## 1. Create the table + Row-Level Security

In the Supabase dashboard → **SQL Editor** → **New query**, paste this and run it:

```sql
-- one planner per user, keyed by their auth id
create table if not exists public.planners (
  user_id    uuid primary key references auth.users(id) on delete cascade,
  data       jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

-- lock the table down: each user can only see and write their own row
alter table public.planners enable row level security;

create policy "read own planner"   on public.planners
  for select using (auth.uid() = user_id);

create policy "insert own planner" on public.planners
  for insert with check (auth.uid() = user_id);

create policy "update own planner" on public.planners
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

RLS is what makes the **publishable key safe to ship in the browser** — even though the
key is public, no one can read or change another user's data.

## 2. Choose how sign-up works

Dashboard → **Authentication → Providers → Email**:

- **Easiest for a demo:** turn **"Confirm email" OFF**. New users are signed in instantly.
- **More secure:** leave it **ON**. New users get a confirmation email and sign in after
  clicking the link. (The app already handles both — it tells the user to check their email.)

## 3. Send me your Project URL

Dashboard → **Project Settings → Data API** (or **API**) → copy the **Project URL**, e.g.

```
https://abcdefghijklmnop.supabase.co
```

I'll drop it into the `SUPABASE.url` field in `index.html` (the publishable key is already
in there) and push. The **"☁ Sign in to sync"** button then appears in the app automatically.

---

### Notes
- The app only ever calls two Supabase services: **Auth** (`/auth/v1/...`) and the
  **REST API** (`/rest/v1/planners`). No SDK, no CDN — just `fetch`, so it stays dependency-free.
- Signing out or using a different browser without signing in always falls back to local-only.
- To remove cloud sync entirely, just blank out `SUPABASE.url` again.
