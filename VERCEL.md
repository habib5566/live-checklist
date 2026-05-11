# Deploy Go-Live Audit on Vercel

This repo serves the checklist UI from `public/` (copied at build time from `go-live-audit/public`) and runs **`POST /api/scan`** as a serverless function (`api/scan.js`).

## Steps

1. Push this repo to GitHub (or use Vercel CLI with this folder).
2. In [Vercel](https://vercel.com) → **Add New Project** → import the repo.
3. Use defaults: **Build Command** `npm run build`, **Output** is automatic (static `public/` + `api/`).
4. Deploy. Your live URL will look like `https://<project>.vercel.app`.

## Environment variables (optional)

| Variable | When |
|----------|------|
| `GO_LIVE_AUDIT_TLS_INSECURE=1` | Only if outbound scans hit TLS verify errors you accept (MITM risk on untrusted networks). |

## After deploy

Open your Vercel URL, enter a **public** `https://…` site, and run **Run quick scan**.  
Same-origin `fetch('/api/scan')` works on Vercel.

## Note

We cannot create the link for you — it is tied to **your** Vercel account and project name. After the first successful deploy, copy the **Production** URL from the Vercel dashboard.
