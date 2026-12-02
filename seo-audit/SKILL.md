---
name: "seo-audit"
description: "Use when auditing or improving a website's SEO (technical, on-page, local) — especially Next.js sites targeting Uzbekistan in uz/ru/en — and producing a client-ready report or fixes."
---

# SEO Audit & Fix

Audit a website's SEO, rank the problems by impact, and either deliver a client-ready report or implement the fixes in code. Respond in the user's language (Uzbek by default if they write in Uzbek); write client reports in the language the user asks for.

## Step 0 — Clarify scope (ask only what is missing)
- Site URL and, if available, repo access (Next.js App Router / Pages Router / other)
- Goal: audit report only, code fixes, or both
- Target market and languages (e.g. Uzbekistan: uz Latin, uz Cyrillic, ru, en)
- Business type and 3–5 main services/products (these drive keywords)
- Is it local (has a physical address: hotel, clinic, auto service) or online-only?

If the user can't answer, assume: Uzbekistan, uz + ru, local business, report + fixes.

## Step 1 — Technical SEO
Check each item and record PASS / FAIL / N/A with evidence (URL, file, or snippet):
1. Indexability: robots.txt does not block important pages; no stray `noindex`; returns 200 for key pages.
2. sitemap.xml exists, lists all canonical public URLs per language, referenced in robots.txt.
3. Canonical tags on every page, self-referencing, absolute URLs, no duplicates (www vs non-www, http vs https, trailing slash).
4. Multilingual: each language on its own URL (`/uz`, `/ru`, `/en` or subdomains), never language switched only by cookie/JS. `hreflang` alternates on every page, including `x-default`. Codes: `uz`, `uz-Cyrl`, `ru`, `en`.
5. Rendering: main content and links present in server-rendered HTML (view-source), not only after client JS.
6. Core Web Vitals targets: LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1. Flag oversized images, missing `width/height`, render-blocking fonts/scripts.
7. Mobile: viewport meta, tap targets, no horizontal scroll.
8. HTTPS everywhere, 301 (not 302) redirects, no redirect chains, custom 404 page.
9. Structured data (JSON-LD) valid for the business type: `Organization`/`LocalBusiness` (or `Hotel`, `AutoRepair`, `MedicalClinic`), `BreadcrumbList`, `Product`/`Offer`, `FAQPage` where real FAQs exist.

## Step 2 — On-page SEO (per key page)
- `<title>`: unique, ~50–60 chars, primary keyword near the start, brand at the end.
- Meta description: unique, ~140–160 chars, includes a call to action.
- Exactly one `<h1>`; logical H2/H3 structure.
- Keyword in URL slug (Latin transliteration, hyphens, lowercase).
- Images: descriptive `alt` in the page's language, modern formats (WebP/AVIF), lazy-load below the fold.
- Internal links: every important page reachable within 3 clicks, descriptive anchor text.
- Open Graph + Twitter card tags with a 1200×630 image.
- Thin or duplicate content between language versions (machine-translated filler counts as thin).

## Step 3 — Keywords & content
- Build a keyword list per language: Uzbek users search in Latin, Cyrillic, and Russian — cover all three where relevant (e.g. "mehmonxona Samarqand", "меҳмонхона Самарқанд", "гостиница Самарканд").
- Map one primary keyword per page; no two pages targeting the same keyword.
- Suggest missing pages (service pages, city pages, FAQ, blog topics) with proposed title + H1.
- Never invent search volumes. If no data source is available, label estimates as estimates and suggest checking in Google Search Console, Yandex Wordstat, or Google Keyword Planner.

## Step 4 — Local SEO (if physical business)
- Google Business Profile and Yandex Business (Yandex Maps) listings exist, verified, correct categories, photos, hours.
- NAP (Name, Address, Phone) identical across site footer, maps, directories, social profiles.
- Embedded map and full address on the contact page; `LocalBusiness` JSON-LD with `geo`, `openingHours`, `telephone`.
- Reviews strategy: ask real customers; never write fake reviews.
- Register the site in both Google Search Console and Yandex Webmaster (Yandex matters for Russian-language traffic in Uzbekistan).

## Step 5 — Implement fixes (Next.js App Router)
When repo access is given, prefer these patterns:
- Metadata: `export const metadata` or `generateMetadata()` per route, with `alternates: { canonical, languages: { uz: ..., ru: ..., en: ..., 'x-default': ... } }` and `openGraph`.
- `app/sitemap.ts` returning all routes × locales with `alternates.languages`.
- `app/robots.ts` with `sitemap` URL; disallow only admin/api/private paths.
- `metadataBase` set in the root layout.
- JSON-LD via `<script type="application/ld+json">` rendered on the server.
- `next/image` with explicit sizes; `next/font` to avoid layout shift.
- `<html lang>` set per locale.
Make changes in small, reviewable commits; never change URLs without adding 301 redirects in `next.config` / middleware.

## Step 6 — Report format
Deliver:
1. **Summary** — overall score (0–100), top 3 problems, expected impact in plain language for a non-technical owner.
2. **Issues table** — Issue | Page/Location | Severity (Critical / High / Medium / Low) | Fix | Effort (hours).
3. **Quick wins** — fixes under 1 hour each.
4. **Roadmap** — Week 1 (technical), Weeks 2–4 (content + local), Ongoing (content, links, reviews).
5. **What to measure** — Search Console / Yandex Webmaster impressions, clicks, average position, indexed pages; re-check in 4–8 weeks.

Severity guide: Critical = pages not indexed or wrong language indexed; High = missing titles/canonicals/hreflang, broken mobile; Medium = weak content, missing schema; Low = cosmetic.

## Rules
- Base every finding on evidence you actually checked; say clearly when something could not be verified (e.g. no access to Search Console).
- Never promise specific rankings or "#1 on Google".
- No black-hat tactics: no keyword stuffing, hidden text, bought links, doorway pages, or fake reviews.
- If the user wants to sell this audit as a service, offer a short client-facing version of the report without code details.