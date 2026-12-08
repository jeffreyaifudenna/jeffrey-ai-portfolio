# Portfolio (jeffrey-ai-portfolio)

Live: https://jeffrey-ai-portfolio.vercel.app/

## Stack
Plain HTML, CSS and JS, no build step. Shared styles in `theme.css`, shared behavior in `theme.js`.
Server code: `api/contact.js` and `api/subscribe.js` (Vercel functions, use nodemailer), plus the bot counter (`middleware.js`, `api/bots.js`).

## Bot counter
`middleware.js` counts self-identified bots (GPTBot, ClaudeBot, Googlebot...), `api/bots.js` serves the counts, and
`bots/index.html` is an UNLISTED page showing them (/bots/, noindex; don't link it or add it to the sitemap).
Counts live in the KaizenLabAI Upstash store (connected to this project as KV_REST_API_URL / KV_REST_API_TOKEN) under
this site's own prefix "portfolio:", separate from KaizenLabAI's. All three files are GENERATED: edit
`kaizenlabai-site/lib/bots.js` or `tools/make-satellite.mjs` there, then `node tools/make-satellite.mjs portfolio ../jeffrey-ai-portfolio`.
People's visits are never logged.

## Deploy
Vercel deploys automatically on every push to `main`. A push is a live release.
Pushes do not prompt for approval (removed from user settings on 2026-10-31), so run the check first.

## Before pushing
1. `python scripts/check.py` (broken local links, secret scan).
2. One-time per clone: `sh scripts/install-hooks.sh` makes git run that check before every push.
3. Look at the page at 390px and 1280px, light and dark.

## Daily AI news
Moved to KaizenLabAI (https://www.kaizenlabai.com/news/, repo `kaizenlabai-site`). `vercel.json` redirects the old
`news.html`, feed and JSON addresses there; keep those redirects.

## Notes
- `jeffrey-ai-portfolio/` (nested folder) is a stray separate repo; ignore it and never commit it.
- `r.out` and `.claude/` are local only.
- Contact info is decided per site; ask before adding any.
