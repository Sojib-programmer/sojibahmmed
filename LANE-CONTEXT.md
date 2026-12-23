# sojibahmmed.com — lane context (23 Dec 2026)

Personal site of Sojib Ahmmed, Founder & CEO, MarketSync Global.
One identity only; hints: cyber.bd + merchant.bd (Bangladesh Commerce OS).
No ecosystem grid, no traction stats, no invented numbers.

## Stack (proven)
- Source: this repo (GitHub = codebase truth). Vite + React + Tailwind.
- Hosting: Cloudflare Pages project `sojibahmmed` → sojibahmmed.pages.dev (live, 200).
- Blog: static data (`src/data/productPosts.ts` + vision essays), 30 posts.
  Old Lovable-managed Supabase `frmbwnhhxovzxvdecesn` deleted (NXDOMAIN, 25 Nov 2026).
- Deploy: build locally, wrangler via cf-wrangler-global.py with ABSOLUTE dist path.
- No AWS/cloud need in this lane; no provision without Sojib go + cost check.
- No "Powered by Replay" anywhere (verified 0, 20 Dec 2026). Replay = email
  partner only; press/partner mention maximum, never email footer.

## Blocked
- Domain sojibahmmed.com EXPIRED 12 Dec 2026 at Hostinger; NS = dns-expired,
  MX gone, mail@ dead. Apex serves nothing. www custom domain added to Pages,
  waiting on DNS. Contact/newsletter forms dead (no backend; fresh Supabase or
  Pages Function only on Sojib go).
- Repo visibility: public since creation 25 Nov 2026; private is the default
  rule (23 Dec). Flip blocked: GitHub PAT dead (401), MCP has no visibility
  tool. Needs Sojib one click (Settings → Danger Zone → Private) or fresh PAT.
- No Supabase connector for this lane (checked registry/POOL 19 Dec 2026).
- No official email route until domain recovered; then Replay tx identity
  queue (tx.sojibahmmed.com, root mail preserved, one internal test).

## Next one thing
Domain recovery: Hostinger renew/release (forced price to Sojib before payment)
→ Cloudflare zone + Email Routing → DNS switch to Pages → DKIM/SPF/DMARC →
Replay tx connection → verify live on apex.

## Superseded (explicit)
- DKIM-only fix plan (15 Nov 2026) — superseded by domain expiry; DKIM now
  part of domain-recovery sitting.
- Narrowing brief flagship list (25 Nov 2026) — superseded by cyber.bd +
  merchant.bd hint shape, already implemented.
- Lovable as host — superseded 25 Nov 2026; independent GitHub + Pages.
- Hostinger mail — superseded by Cloudflare Email Routing direction (12 Dec).

## Debugging plan (proposal-first)
If site breaks: check Pages deployment + bundle hash vs local build first,
then DNS/NS state, then form backend. No production change without named go.
