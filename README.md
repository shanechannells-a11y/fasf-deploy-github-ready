# findasuperfund.com.au — Deployment Guide

This is a Vite + React project. All 9 pages are wired into one app
using `react-router-dom`, so the whole site deploys as a single
project rather than 9 separate file uploads.

---

## What's in this folder

After extracting the zip, you should see these files and folders
directly (not nested inside another folder):

```
./
├── api/
│   └── claude.js              ← Vercel serverless function (Anthropic API proxy)
├── netlify/functions/
│   └── claude.js              ← same thing, Netlify's format (only used if you pick Netlify)
├── src/
│   ├── data/
│   │   ├── findasuperfund-products.js        ← 103 investment options dataset
│   │   └── findasuperfund-product-schema.js  ← schema + validators
│   ├── lib/
│   │   └── storage-shim.js    ← replaces window.storage with localStorage
│   ├── pages/
│   │   ├── HomePage.jsx                  ← was findasuperfund.html
│   │   ├── findasuperfund-app.jsx        ← /compare
│   │   ├── findasuperfund-products.jsx   ← /options
│   │   ├── findasuperfund-calculator.jsx ← /calculator
│   │   ├── findasuperfund-apra.jsx       ← /apra-stats
│   │   ├── findasuperfund-profiles.jsx   ← /profiles
│   │   ├── findasuperfund-news.jsx       ← /news
│   │   ├── findasuperfund-reviews.jsx    ← /reviews
│   │   ├── findasuperfund-pensions.jsx   ← /pensions
│   │   ├── findasuperfund-admin.jsx      ← /admin
│   │   └── NotFound.jsx                  ← any unmatched URL
│   ├── RouterApp.jsx           ← the route map — single source of truth for URLs
│   ├── main.jsx                ← entry point
│   └── index.css               ← minimal global reset
├── index.html                  ← Vite's HTML shell (not the old static homepage)
├── vite.config.js
├── vercel.json                 ← needed if deploying to Vercel
├── netlify.toml                ← needed if deploying to Netlify (pick one platform)
├── package.json
├── .env.example
└── .gitignore
```

**Important:** `index.html`, `package.json`, and `vercel.json` must end
up at the **root** of your GitHub repo — not inside a subfolder. This
is the single most common setup mistake (see Troubleshooting below for
exactly what error it causes and how to fix it).

**Pick Vercel or Netlify — you don't need both.** They each do the same
job (build the app, host it, run the serverless function). Vercel is
the slightly more common choice for Vite projects, so the steps below
default to Vercel, with the Netlify equivalent in parentheses where it
differs.

---

## Part 1 — Get the code into GitHub

If you've never used GitHub before, it's a free service that stores
your code online and is how Vercel/Netlify will know what to deploy.

1. Go to **github.com** and create a free account (if you don't have one)
2. Click the **+** in the top right → **New repository**
3. Name it something like `fasf-website` → set it to **Private** (recommended, since the data and admin code are internal) → **Create repository**
4. On the new repo's page, GitHub shows you setup commands. You'll need
   **Git** installed locally — if you don't have it, download from
   [git-scm.com](https://git-scm.com) first.
5. **Extract this zip first**, then open a terminal/Command Prompt
   **inside the extracted folder itself** — the one that directly
   contains `index.html`, `package.json`, and `vercel.json` (not a
   parent folder, and not one level too deep either). Run `ls` (Mac/
   Linux) or `dir` (Windows) to confirm you can see those three files
   right there before continuing.

   Then run, replacing the URL with the one GitHub showed you:

   ```bash
   git init
   git add .
   git commit -m "Initial commit — findasuperfund site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/fasf-website.git
   git push -u origin main
   ```

6. Refresh the GitHub page — you should see `index.html`,
   `package.json`, and `vercel.json` listed **directly** on the repo's
   main page. If instead you see a single folder (e.g. `fasf-deploy`)
   and have to click into it to find those files, the repo structure is
   wrong and the Vercel build will fail with a Rollup error about not
   finding `/src/main.jsx`. Fix it by deleting the repo on GitHub,
   re-extracting the zip, double-checking step 5's folder, and pushing
   again.

---

## Part 2 — Deploy to Vercel

1. Go to **vercel.com** → **Sign Up** → choose **Continue with GitHub**
   (this lets Vercel see your repos without a separate password)
2. On the Vercel dashboard, click **Add New...** → **Project**
3. Find `fasf-website` in the list → **Import**
4. Vercel auto-detects this as a Vite project. The defaults should already be:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build` (auto-filled)
   - **Output Directory:** `dist` (auto-filled)

   Leave these as-is.

5. **Before clicking Deploy**, expand **Environment Variables** and add:
   | Name | Value |
   |------|-------|
   | `ANTHROPIC_API_KEY` | your key from console.anthropic.com |

   This is required for the Admin dashboard's AI-refresh feature to
   work. If you don't need that feature yet, you can skip this and add
   it later (Settings → Environment Variables → redeploy).

6. Click **Deploy**. Takes about 60–90 seconds.
7. Vercel gives you a live URL immediately, something like
   `fasf-website-xyz123.vercel.app` — the whole site works at that URL
   right away, before you touch your domain at all.

### Point your domain at it

8. In the Vercel project → **Settings** → **Domains** → type
   `findasuperfund.com.au` → **Add**
9. Vercel shows you either:
   - **A record + CNAME values** to add, or
   - **Nameservers** to switch to Vercel's

   The simpler option (and the one that doesn't disturb your GoDaddy
   email if you have any) is the A record/CNAME route:
10. Log into **godaddy.com** → **My Products** → find your domain →
    **DNS** → **Manage DNS**
11. Add/edit the records Vercel showed you (typically an `A` record on
    `@` pointing to Vercel's IP, and a `CNAME` on `www` pointing to
    `cname.vercel-dns.com`)
12. Wait 10 minutes to a few hours for DNS to propagate. Vercel's
    domain settings page will show a green checkmark once it's live.

**That's it.** From now on, any time you push a change to the `main`
branch on GitHub, Vercel rebuilds and redeploys automatically — no
manual upload, ever again.

---

## Part 2 (alternative) — Deploy to Netlify instead

If you'd rather use Netlify:

1. **netlify.com** → **Sign up** → **GitHub**
2. **Add new site** → **Import an existing project** → pick `fasf-website`
3. Build settings should auto-fill from `netlify.toml`:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
4. Before deploying, go to **Site configuration** → **Environment
   variables** → add `ANTHROPIC_API_KEY`
5. **Deploy site**
6. Domain: **Domain management** → **Add a domain** → follow the same
   A record / CNAME pattern as above, entered into GoDaddy's DNS panel.

---

## Local development (optional, but useful before pushing changes)

If you want to preview changes on your own machine before pushing to
GitHub:

```bash
npm install        # only needed once, or after adding a new package
npm run dev         # starts a local server, usually at http://localhost:5173
```

To test the AI-refresh feature locally, copy `.env.example` to
`.env.local` and fill in a real API key — Vite automatically loads it.

To preview the actual production build (not just the dev server):

```bash
npm run build
npm run preview
```

---

## Making future changes

Whether you're editing code yourself or asking Claude to make changes
in a new chat:

1. Edit the relevant file inside `src/pages/`
2. Test locally with `npm run dev` if you can, or just push and let
   Vercel/Netlify build it for you (every push gets its own preview
   URL before it even touches the live site, if you push to a branch
   other than `main`)
3. Commit and push:
   ```bash
   git add .
   git commit -m "Describe what you changed"
   git push
   ```
4. Vercel/Netlify rebuilds automatically within ~1 minute. Check the
   dashboard for build status and logs if anything looks wrong.

---

## Important notes carried over from the original build

- **Admin dashboard password** is `fasf-admin-2025`, hardcoded in
  `findasuperfund-admin.jsx`. This is *not* real security — anyone who
  views the page source can see it. Treat `/admin` as "hidden by
  obscurity" only. If real access control matters, that needs a proper
  login system added later — flag this if you want help with that.

- **The AI-refresh feature** calls `/api/claude`, which is handled by
  the serverless function in `api/claude.js` (or
  `netlify/functions/claude.js`). The actual Anthropic API key lives
  only in your hosting platform's environment variables — it is never
  sent to the browser. This was changed from the original code, which
  called `api.anthropic.com` directly from the browser (a pattern that
  only works inside the Claude.ai sandbox, not on a real public site).

- **`window.storage`** (used for the admin audit log, products compare
  list, and reviews) is now backed by the browser's `localStorage` via
  `src/lib/storage-shim.js`. This means: data persists per-browser, per
  device — not shared across users or devices. If you later want a
  shared admin audit trail across your team, that requires a real
  backend database — ask if you want this built.

- **Data freshness:** the fund/product data embedded in each page
  component (returns, fees, APRA codes) was accurate as of the dates
  noted in each file's comments. It does not update automatically —
  refreshing it means either running the admin AI-refresh feature or
  manually editing the relevant `.jsx`/`.js` file and redeploying.

---

## Troubleshooting

**Build fails with `Rollup failed to resolve import "/src/main.jsx" from "/index.html"`**
→ This means Vercel can't find `index.html` at the repo root, or can't
find `src/main.jsx` relative to it. Two likely causes:
  1. **Nested folder in the repo.** If your GitHub repo looks like
     `your-repo/fasf-deploy/index.html` instead of
     `your-repo/index.html`, Vercel will fail exactly this way. Check
     your repo on github.com — `index.html`, `package.json`, and
     `vercel.json` should all be visible immediately on the repo's main
     page, not inside a subfolder. If they're nested, move everything
     up one level (`git mv fasf-deploy/* fasf-deploy/.* .` from the
     repo root, or just delete the repo and re-push from inside the
     correct folder) and push again.
  2. **Vercel's Root Directory setting** is pointed at a subfolder.
     Check Project → Settings → General → **Root Directory** — it
     should be blank/`./`, not `fasf-deploy` or anything else. If it's
     wrong, fix it and redeploy.

**Build fails on Vercel/Netlify with a missing module error**
→ Check `package.json` lists every package actually imported. Run
`npm install <package-name>` locally and commit the updated
`package.json` + `package-lock.json`.

**A route like `/options` 404s when visited directly (not via a link click)**
→ Check `vercel.json` (or `netlify.toml`) is present in the repo root
and wasn't accidentally excluded by `.gitignore`.

**AI-refresh button in admin does nothing / shows an API error**
→ Confirm `ANTHROPIC_API_KEY` is set in your hosting platform's
environment variables (not just in your local `.env.local`, which
never gets deployed). Redeploy after adding it.

**Site deploys but looks unstyled / broken**
→ Hard-refresh the browser (Ctrl+Shift+R) — sometimes an old cached
version of a file gets served. If it persists, check the browser's dev
console for a 404 on a CSS or JS file, which usually means the build
output path is misconfigured.
