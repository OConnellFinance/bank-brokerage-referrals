# Referral Hub

A personal, static one-page site listing referral bonuses (banking, cards, investing,
apps) to share with friends and family. Plain HTML/CSS/JS — no build step, no backend,
no dependencies.

## Before you publish

Open `index.html` and search for `EDIT:` — every card in there is a placeholder
(`[Bank Name]`, `$XXX`, `CODE1234`, `href="#"`). Replace those with your real offers,
amounts, terms, and links before sharing the URL with anyone.

## Deploying to GitHub Pages (free, HTTPS included)

1. **Create the repo** — on github.com, click *New repository*. Name it whatever you
   like (e.g. `referral-hub`). Keep it **public** (GitHub Pages' free tier requires
   this — don't put anything in the repo you wouldn't want public, which for this
   page just means: nothing beyond the referral info itself).
2. **Push this folder to it:**
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```
3. **Turn on Pages** — in the repo, go to *Settings → Pages*. Under "Build and
   deployment", set *Source* to "Deploy from a branch", branch `main`, folder `/`
   (root). Save.
4. Wait 1-2 minutes, then refresh that Settings → Pages screen. It'll show your live
   URL: `https://<your-username>.github.io/<repo-name>/`.
5. **Force HTTPS** — on the same Pages screen, once the certificate is issued, check
   **"Enforce HTTPS"**. GitHub auto-provisions the certificate; this checkbox just
   makes sure `http://` requests get redirected instead of served.

## Locking down the account that controls this site

The static files have almost no attack surface on their own (no login, no database,
no forms). The actual risk is someone taking over the **GitHub account** and editing
the page to swap in their own referral links. So:

- Turn on **two-factor authentication** on your GitHub account
  (Settings → Password and authentication → Two-factor authentication). GitHub has
  required 2FA for a while for many accounts, but confirm it's on.
- Use a unique password (a password manager, not something reused elsewhere).
- Don't add collaborators to the repo unless you mean to.

## If you outgrow GitHub Pages

GitHub Pages can't send custom HTTP response headers, so the CSP in this page is
delivered via a `<meta>` tag, which is weaker than a real header (can't set
`X-Frame-Options` or HSTS at all this way). If you want the stronger version later,
Cloudflare Pages or Netlify accept the same static files as-is, plus a `_headers`
file for real security headers — ask and I'll generate one.
