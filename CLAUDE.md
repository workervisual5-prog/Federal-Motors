# Federal Motors website: handover for Claude

Read this first in any new session. Detailed guides live in `docs/`. Last updated: 2 December 2026.

## Who and what

- **Client:** Federal Motors, an owner-led car showroom in Karachi, Pakistan. Owners: **Zain Ahmed** and **Ali Osama** (childhood friends, **10 years** in the car trade; this was changed from 5 at the client's request).
- **The person you're working with** builds websites for clients. They are **non-technical**: explain in plain language, give numbered click-by-click steps for anything they must do themselves, and do the technical work yourself (edit, build, test, commit, push).
- **Live site:** https://www.federalmotors.net (`federalmotors.net` redirects to www).
- **GitHub repo:** `workervisual5-prog/Federal-Motors` (branch `main`). Every push to `main` deploys to production automatically.

## Business details (single source of truth: `src/data/business.ts`)

- Address: Plot No. 34/A, 1st Floor, Main Shahrah-e-Quaideen, Block 2, PECHS, near Tariq Road, Karachi
- Phones: 0313-2963858 · 0332-2848766 · **0322-7362525** (corrected from a wrong 0322-7382525; an old Instagram post still shows the wrong one, and the client will fix it)
- WhatsApp: +92 313 2963858 (all WhatsApp buttons use this) · Email: zaeymanofficial@gmail.com
- Hours: Mon–Sat 12 PM – 9 PM, Sunday closed · Instagram: @federalmotors110
- Brand: navy and gold from the round badge logo. Fonts Manrope (UI) and Cinzel (wordmark only).

## Tech stack and commands

- **Astro 7** static site, **React 19 islands** only for the inventory filter (`InventoryBrowser.tsx`) and photo gallery (`Gallery.tsx`), **Tailwind 4**, `motion` for animations. Node 22.
- `npm install` · `npm run build` (type check + inventory validation + build to `dist/`) · `npx astro preview --port 4321`
- Astro 7's preview runs as a **background daemon**: `npx astro preview stop` / `status`. If localhost:4321 stops answering, stop and start it again.
- Hosting: **Vercel**, configured by `vercel.json` (clean URLs, caching, headers). There's no backend or database.

## Accounts and services (all already set up)

| Service | Details |
|---|---|
| **Vercel** | Team "Worker Visual" (Hobby plan; its terms are for non-commercial use, so the user was told to check them), project `federal-motors`. The Vercel MCP connector in these sessions **cannot see or create this team's projects** (empty lists, 403 on create). Ask the user for dashboard screenshots instead, and verify the live site with Firecrawl. |
| **Domain** | `federalmotors.net` at **Namecheap**, registered 30 Oct 2026. On 14 Nov it was **suspended** because the registrant email was unverified (nameservers changed to `failed-whois-verification.namecheap.com`). The user verified it on 15 Nov and it was restored. Current DNS: `www` CNAME → `…vercel-dns-017.com`, apex A → `216.198.79.1`. If the site "refuses to connect" again, first check the nameservers via `https://dns.google/resolve?name=federalmotors.net&type=NS` and the registry record at `https://rdap.verisign.com/net/v1/domain/federalmotors.net`. |
| **EmailJS** | Public key `Mxg4xyKr6kadST5vs`, service `service_fptift8`, template `template_l3rxxmb`, set in `src/data/emailjs.ts`. All 6 forms send via the EmailJS REST API from the browser. Success shows only on HTTP 200; on failure the visitor gets a WhatsApp fallback, and the console logs `EmailJS rejected the … form (HTTP …): <reason>`. Troubleshooting table: `docs/DEPLOYMENT.md` §4. Real delivery has never been confirmed from inside the sandbox (EmailJS is blocked there), so ask the user to test from the live site. |
| **Google Analytics 4** | `G-1MRKTXTK2G`, built into production builds only (`BaseLayout.astro`). Consent Mode v2 with a consent banner. Events are listed in `docs/ANALYTICS-GA4.md`. Still to do in GA4: register custom dimensions and key events. |
| **Search Console** | URL-prefix property `https://www.federalmotors.net`, **verified** on 18 Nov with an HTML meta tag. Two tokens are kept in `BaseLayout.astro` (`gscTokens`). **Never remove them**, or verification is lost. `sitemap-index.xml` is submitted and read successfully. |
| **Google Business Profile** | Listing "Federal Motors" (share link `maps.app.goo.gl/iykk3DNTyjrUhYkL7`, CID `6426781252052442860`, place ID `ChIJpRg_kFY_sz4R7N65iX-DMFk`, coordinates 24.8653787, 67.0544209). Used for the directions buttons, the contact map, and the structured data's `hasMap`/`sameAs`. |
| **Indexing** | `src/lib/indexing.ts`: search engines are allowed only on Vercel **production** builds (`VERCEL_ENV=production`). Previews and local builds are `noindex`. `PUBLIC_ALLOW_INDEXING=true/false` overrides. The site URL defaults to `https://www.federalmotors.net` (`astro.config.mjs`). |

## Inventory (8 cars, all available)

| Ref | File (`src/content/vehicles/`) | Car | Price PKR | Notes |
|---|---|---|---|---|
| FM-001 | toyota-hilux-revo-v-2022 | 2022 Toyota Hilux Revo V 2.8 | 12,400,000 | Only 1 photo |
| FM-002 | chery-tiggo-9-pro-phev-2026 | 2026 Chery Tiggo 9 Pro AWD PHEV | 13,575,000 | "Best offer invited"; third-party decal pixelated |
| FM-003 | daihatsu-mira-l-sa-iii-2023 | 2023 Daihatsu Mira L SA III | 3,850,000 | Auction grade 3.5 |
| FM-004 | toyota-hilux-vigo-3-0d-2012 | 2012 Toyota Hilux Vigo 3.0D (Thailand) | 6,200,000 | Aftermarket trim disclosed |
| FM-005 | mercedes-benz-c63-amg-2008 | 2008 Mercedes C63 AMG (2012 P31 conversion) | Call for price | Listed 80,000 km (client's choice), but its dashboard photo shows 89,715 km |
| FM-006 | toyota-hilux-revo-v-2021 | 2021 Toyota Hilux Revo V 2.8 | 11,450,000 | Storage cab, BFGoodrich tyres |
| FM-007 | honda-civic-oriel-ug-1-8-2018 | 2018 Honda Civic Oriel UG 1.8 | 4,775,000 | |
| FM-008 | toyota-corolla-xli-1-3-2014 | 2014 Toyota Corolla XLi 1.3 Manual | 3,050,000 | Seller-stated touch-up on 3 side pieces shown as a disclosure; plates show "2015" while the listing says 2014 (unconfirmed) |

**Prices:** the client quotes "DEMAND" in **lakh**: 114.50 → `11450000`. This was confirmed by the client. The site shows both "PKR 11,450,000" and "114.5 lakh".

### Adding a car (the most common request)

The client sends a listing text plus a zip of photos. Then:
1. Extract the zip into a new folder in the scratchpad and view the photos (make contact sheets). Identify each view: front, front-three-quarter, rear, side, interior, dashboard, engine-bay.
2. Copy the originals to `originals/<slug>/<slug>-<view>.<ext>`. Slug format: `make-model-variant-year`, e.g. `toyota-corolla-xli-1-3-2014`.
3. If a **number plate** or a third-party name is readable, add a pixel box for that image to `PRIVACY` in `scripts/process-images.py`. Locate the box by drawing a grid over a crop and viewing it, then check the result.
4. Run `python3 -I scripts/process-images.py`, which writes graded JPEGs to `src/assets/vehicles/<slug>/` (existing cars are unchanged).
5. Create `src/content/vehicles/<slug>.json` by copying an existing one. Use the next `FM-` number. Field rules are in `docs/INVENTORY.md`. Unknown facts are `null`, never guessed. The first image is the card cover, usually front-three-quarter.
6. `npm run build`, then check the car's page and the inventory filters, add the photos to `docs/IMAGE-MANIFEST.md`, and commit and push.
7. Point out any discrepancies to the user (odometer vs listing, plate year, etc.) instead of silently choosing one.

The homepage shows the **6 newest** featured cars, so older ones drop off the homepage as new ones arrive. Mention this to the user.

## Content rules (agreed with the user, so keep them)

- **Never invent** reviews, ratings, statistics, bank partners, rates, guarantees or car specifications.
- **Kept off the site until the client confirms:** "authorized dealer", warranty or engine assurance, named banks, insurance help, home test drives, delivery. The full list is in `docs/CLIENT-APPROVALS.md`.
- **Car photos are real.** Only colour/exposure correction and pixelating plates or third-party decals are allowed. Never use AI on stock-car photos, and never hide damage.
- **Homepage hero:** the client-supplied studio image `src/assets/hero/hero-lexus-land-cruiser.webp` (black Lexus LX + white Land Cruiser). It's decorative, not linked to stock, and its edges are faded by the `.hero-feather` CSS mask in `global.css`.

## Gotchas learned the hard way

- **Mobile menu:** never put `backdrop-filter` on `<header>` itself. It becomes the containing block for the fixed mobile menu and collapses it to zero height once the page is scrolled. The blur lives on a separate background layer inside the header.
- **Lucide icons** in `.astro` files need `className`, not `class`.
- **Grids** that only define `sm:`/`lg:` columns need `grid-cols-1` too, or long content overflows on phones. Form fields have `[data-field]{min-width:0}`.
- **Large hero/headline elements:** use transform-only entrance animations (`anim-slide`), not opacity fades, or the page's speed score (LCP) suffers.
- **The sandbox can't reach** EmailJS, `wa.me`, `federalmotors.net` (via curl) or Google directly. Use the **Firecrawl** scrape tool to check the live site and DNS (including `location: {country: "PK"}` to test from Pakistan).
- **Pushing to GitHub** works (the Claude GitHub App has access to the repo). The `gh` CLI token in the sandbox is invalid, so use plain `git push origin main`.

## How quality was checked (recreate these if needed)

Earlier sessions used temporary Playwright scripts (Chromium is pre-installed; `require('playwright')` works) plus axe-core and Lighthouse. They weren't saved in the repo. What they covered:
- every page at 360/390/430/768/1024/1440px: no horizontal overflow, no broken images, no console errors, axe WCAG 2.2 AA with 0 violations;
- unique titles and descriptions; valid JSON-LD; internal links and anchors; WhatsApp links pointing to 923132963858;
- inventory filters, sorting and URL sync; the gallery; forms (validation, EmailJS request intercepted with `page.route`, success only on 200); the mobile menu after scrolling; reduced motion; no-JS.

The last Lighthouse run gave 90–100 performance on mobile and 100 on desktop, with 100 for accessibility and best practices. Results are recorded in `docs/QA-REPORT.md`.

## Open items and next steps

1. **Client confirmations pending:** see `docs/CLIENT-APPROVALS.md` (authorized dealer, warranty, banks, insurance, test drives, delivery).
2. **Photos:** more photos of the 2022 Revo (FM-001), daylight photos of the AMG (FM-005), and the registration cities for all cars.
3. **SEO (the user and client's side):** "Request indexing" in Search Console for the homepage and `/inventory`; add the website link to the Google Business Profile and the Instagram bio; collect Google reviews; list the business on PakWheels, OLX and directories with identical name, address and phone.
4. **Social locations:** Instagram tags come from a **Facebook Page** with an address (link it to the Instagram account); Snapchat via Snap Map → ⚙️ → "Suggest a Place". The user has the steps; only the client can do this.
5. **Possible next builds (offered, not started):** guide pages (car financing, auction sheets, Sindh transfer process), model landing pages ("Used Toyota Revo in Karachi"), and an Urdu version.

## Commit conventions

Short imperative subject and a brief body. End each commit message with the attribution lines the session's system prompt specifies. Never include model names in commits or the repo.
