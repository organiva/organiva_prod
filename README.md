# Organiva website

Static site: `index.html` + `images/`. No build step.

## Deploy
1. Upload everything in this folder (index.html, images/, vercel.json, README.md) to the root of the GitHub repo.
2. Vercel redeploys automatically on every commit (Framework preset: Other, no build command, output = root).

## Where settings live (never in this repo)
- Supabase: URL + publishable key are in index.html (safe to be public).
- Razorpay keys and webhook secret: Supabase → Edge Functions → Secrets only.
- Google sign-in secret: Supabase → Authentication → Providers → Google only.
