# nowtb.com Monthly Audit Report
**Date:** 2027-01-01
**Auditor:** Automated monthly audit (run against a local production build; nowtb.com is not reachable from the audit sandbox, so live-site curl checks were done on `next start`)

## Summary

| Check | Status | Notes |
|---|---|---|
| Build | ✅ PASS | `npm run build` succeeds. Only warning: >1000 custom routes (known) |
| Sitemap | ⚠️ FIXED | 6,598 URLs; 7 duplicate URLs found and removed via dedupe in `src/app/sitemap.ts` (now 6,591, 0 dupes) |
| Page spot-check (10) | ✅ PASS | 10/10 sitemap URLs return 200 (plus /, /robots.txt, /sitemap.xml, /llms.txt). Note non-slash URLs 308 to trailing slash (expected) |
| Schema (10 pages) | ✅ PASS | All JSON-LD blocks parse (4–8 per page) |
| Broken links | ⚠️ FLAG | 25-page sample: 16 internal link targets return 404 (listed below) |
| Blog freshness | ⚠️ FLAG | 1,764 posts in static JSON; latest dated 2026-12-14 (18 days ago, >7 day threshold). Cron posts in Supabase not verifiable without credentials |
| robots.txt | ✅ PASS | GPTBot, ClaudeBot, PerplexityBot, etc. allowed; Semrush/Ahrefs/MJ12/DotBot/BLEXBot/DataForSeo blocked. Note: Bytespider is in the *allow* list |
| Meta tags | ⚠️ FLAG | Canonical present on all. Titles >60: `/blog/brooksville-fl-waterfront-homes/` (67), `/blog/dundee-fl-waterfront-homes/` (64). Description >155: `/clarissa-desiree/` (248). Description <120: none |
| Forms | ⚠️ NOTE | `/api/lead` does not exist (lead endpoint is `/api/contact/`). POST `{}` to `/api/contact/` returned **200 `{"success":true}`** — empty submissions are accepted; should return 400 |
| Images | ✅ PASS | No `<img>` missing alt in sampled pages |
| Content freshness | ✅ PASS | 2025 references are historical award years (2016–2025) on agent pages. No 2026 awards listed yet — confirm with Barrett whether to add |
| Competitive intel | ✅ DONE | See below |

## Fixes applied
- `src/app/sitemap.ts`: de-duplicate entries by URL (7 duplicates, e.g. `/new-tampa-realtor/`, `/mango-homes-for-sale/`, `/boyette-homes-for-sale/`, `/fishhawk-housing-market/`, `/carrollwood-meadows-homes-for-sale/`, `/tarpon-springs-recently-sold/`, `/new-tampa-homes-for-sale/`). Build re-verified.

## Issues NOT fixed (need review)
1. **Broken internal links (404)** — target ← found on:
   - `/palm-harbor/luxury-homes/` ← `/palm-harbor-waterfront-homes/`
   - `/new-listings/` ← `/market-updates/wesley-chapel-housing-market-update/`
   - `/pinellas-park-horse-properties/` ← `/pinellas-park-east-realtor/`
   - `/remax-collective/`, `/arista-community/` ← `/original-buckhorn-estate-homes-for-sale/`
   - `/blog/brandon-fl-cost-of-living/`, `/blog/best-neighborhoods-brandon-fl/`, `/blog/brandon-fl-schools-guide/` ← `/blog/brandon-fl-luxury-homes-guide/`
   - `/sarasota-fl-homes-for-sale/`, `/manatee-county-fl-flood-zones/`, `/venice-fl-homes-for-sale/`, `/siesta-key-fl-real-estate/`, `/sarasota-fl-neighborhoods-guide/`, `/anna-maria-island-real-estate/`, `/longboat-key-fl-real-estate/` ← `/blog/sarasota-fl-flood-zones/`
   - `/tarpon-springs-best-neighborhoods/` ← `/market-updates/tarpon-springs-housing-market-update/`
   
   Likely more exist site-wide (only 25 pages sampled); a full crawl is recommended.
2. **/api/contact accepts empty body** with success — add validation (name/contact required).
3. **Blog cadence**: no post since 2026-12-14.
4. Two blog titles and one neighborhood description exceed length guidelines.

## Competitive intel ("tampa bay real estate")
Top results were mostly portals/brokerages: Homes.com (Tampa Bay area listings), Compass agent teams (Margliano Team, Mike + Michelle, Jim Henning), NestSeekers, Corcoran (Sarasota–St. Petersburg), Northrop Realty, BEX Realty, and Real Geeks-based agent sites. Results were thin/noisy; no authoritative ranking.
