# pocketruth.ai website

Static site served by GitHub Pages from `main` (root). Custom domain in `CNAME`. A push to `main` is live in 1-2 minutes.

## Editing workflow
1. Make the change on a branch or locally; show Ami a preview (screenshot at 1280px and 390px, or a private artifact) before anything goes live.
2. Push to `main` only after Ami approves. One commit per change, plain-English message.
3. Batch small copy tweaks into one push where possible.
4. Rollback = `git revert` of the relevant commit.

## Rules for content
- Voice: UK English, measured, Economist-style. Short sentences, no hype, no exclamation marks.
- Brand: PocketRuth design system (burgundy #5B1A2B, beige #EADFC8, turquoise #2FB3B8 / text-safe #0F6B71; Source Serif 4 + IBM Plex Sans). Logo files are the double-rule mark.
- No "S-Tier CFO 4 All" tagline.
- Never describe Ami as a qualified accountant (ACCA part-qualified until March 2027).
- Never name current clients, and never mention an unannounced raise or valuation. Case studies only with client consent.
- Keep the statutory footer: "PocketRuth is a trading name of JREMED Limited, registered in England and Wales, company 14998168. Registered office: Pilgrims, Mulberry Hill, Chilham, Canterbury CT4 8AH."
- Contact address: hello@pocketruth.ai.
- The site sets no cookies and collects no personal data; if that changes (analytics, forms), add a privacy notice first.
- Every page must work at 390px wide with no sideways scroll.

## Project context
Marketing record lives in the claude.ai project "CFO Office" at `claude/marketing-cmo.md`.
