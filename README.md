# Marginalia — Notes App

A simple notes app with email/password login, backed by Supabase (Postgres + Auth). Each user only ever sees their own notes, enforced by Postgres row-level security, not just app logic.

## 1. Set up the database

In your Supabase project dashboard, go to **SQL Editor → New query**, paste the contents of `supabase/schema.sql`, and run it. This creates the `notes` table and the row-level security policies that restrict each user to their own rows.

Email/password auth is enabled by default on every Supabase project, so no extra setup is needed there. (Optional: in **Authentication → Settings**, you can turn off "Confirm email" while testing, so new accounts can sign in immediately without clicking a confirmation link.)

## 2. Configure your credentials

Copy the example env file:

```bash
cp .env.example .env
```

Open `.env` and fill in your project's URL and anon public key, both found in **Project Settings → API** in the Supabase dashboard:

```
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

The anon key is safe to expose in frontend code — it only allows what your row-level security policies permit.

## 3. Run it locally

```bash
npm install
npm run dev
```

Visit the URL it prints (usually `http://localhost:5173`).

## 4. Deploy

**Vercel**
1. Push this project to a GitHub repo.
2. Import the repo in Vercel.
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables in the Vercel project settings.
4. Deploy — Vercel auto-detects the Vite build.

**Netlify**
1. Push to GitHub, then "Add new site → Import an existing project."
2. Build command: `npm run build`. Publish directory: `dist`.
3. Add the same two environment variables under **Site settings → Environment variables**.
4. Deploy.

## Project structure

```
src/
  lib/supabaseClient.js     Supabase client init
  context/AuthContext.jsx   session state, sign in/up/out
  components/AuthScreen.jsx login + signup form
  components/NotesWorkspace.jsx  note list, editor, autosave
  App.jsx                   switches between auth screen and workspace
  styles.css                styling
supabase/schema.sql         table + RLS policies to run in Supabase
```

## Notes on how it works

- **Auth**: handled entirely by `supabase.auth` — sign up, sign in, and session persistence are built in, no custom backend needed.
- **Storage**: notes are rows in the `notes` table, each tagged with `user_id`. Row-level security policies (in `schema.sql`) enforce that a user can only `select`/`insert`/`update`/`delete` rows where `user_id` matches their own auth id — this is enforced by Postgres itself, not just the app.
- **Autosave**: edits debounce for 500ms then save automatically; no save button needed.
