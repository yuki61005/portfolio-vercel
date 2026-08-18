# Deploying to Vercel

This is a **TanStack Start** app configured for **Vercel** (via the Nitro Vite plugin).
It is a portfolio-only build — the blog, Supabase auth, and admin editor have been removed,
so **no environment variables are required**.

## Option A — Deploy from the Vercel dashboard (easiest)

1. Push this folder to a new GitHub repository.
2. Go to https://vercel.com/new and import that repository.
3. Vercel auto-detects the **TanStack Start** framework preset — leave the build settings
   as detected (Build Command `vite build`, no extra config).
4. Click **Deploy**.

If the framework isn't auto-detected (rare), set it manually:
- `vercel.json` → `{ "framework": "tanstack-start" }`, or
- Project → Settings → Build & Deployment → Framework Preset → *TanStack Start*.

## Option B — Deploy with the Vercel CLI

```bash
npm i -g vercel
vercel        # first run links/creates the project
vercel --prod # production deploy
```

## Run locally

```bash
npm install
npm run dev      # dev server
npm run build    # production build -> .output/
npm run preview  # preview the production build
```

## Notes

- Deploy config lives in `vite.config.ts` (TanStack Start + Nitro). Nitro auto-detects
  Vercel at build time and emits the correct output — no Cloudflare/wrangler files remain.
- To change portfolio content (name, bio, skills, projects, experience, education),
  edit `src/lib/site-config.ts`.
- Your profile photo is at `public/profile.jpg` and shows on the About page.
