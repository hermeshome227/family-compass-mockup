# 家庭引路 / Family Compass — html mockup (EN + 繁中)

A clickable mockup of the **ADHD/ASD parent-support** proposition: the funnel that runs from
"a parent notices something" through to a paid group programme during the diagnostic wait.

Static HTML + CSS only. **Zero JavaScript**, so it opens from `file://` and renders in a
preview pane. Two complete language versions, with a switcher on every page.

## Open it

```
open index.html          # Traditional Chinese (default — the audience is HK parents)
open index-en.html       # English
```

Or serve it locally:

```
python3 -m http.server 8080
# → http://localhost:8080                (中文)
# → http://localhost:8080/index-en.html  (English)
```

## Pages

Every page exists twice: `X.html` (繁體中文) and `X-en.html` (English). Each carries a 中文/EN
switcher in the nav that links to its exact counterpart.

| Page | Funnel stage | What it does |
|---|---|---|
| `index` | Entry | Three doors: "I've noticed something" / "the school told me" / "already diagnosed" |
| `screening` | 1 — Recognise | Free 5-minute observation checklist. Ends in three named next steps |
| `pathway` | 2 — Navigate | Government vs private assessment: HK$135 ↔ HK$5,000–9,000, wait times, disclosure of referral fees |
| `programme` | 3 — The wait | The 8-session parent group, HK$5,000, facilitator credentials |
| `book` | 3 — Convert | Cohort picker (radio) + registration form |
| `professionals` | 5 — Institutional | Schools/social workers: referral, teacher workshops, parent talks, procurement |
| `about` | Trust | Verification standard, what we are not, data sources |

## Design decisions worth knowing

- **Warm palette, not clinical.** The existing `because-platform-mockup` is a dense B2B app
  shell — wrong register for a stressed parent on a phone. This uses a separate `styles.css`.
- **Zero JS is deliberate.** The checklist is a *tick-and-take-to-the-doctor* tool, not a
  scored quiz. A fake score would cross the "not a clinical provider" line that the whole
  proposition depends on. Same reason the site never says "you may have X".
- **Only CSS `:checked` and `:has()`** provide interactivity. Both are supported in current
  Safari/Chrome. No scripts.
- **No external images or fonts.** All visuals are CSS gradients and inline SVG, so nothing
  breaks offline and there are no CDN dependencies.
- **Chinese is the default** at `index.html` because the audience is Hong Kong parents. English
  is a full parallel version at `index-en.html`, not a summary page.
- **Register: standard written Chinese (書面語), not colloquial Cantonese.** An earlier draft was
  written in spoken Cantonese (嘅／唔／咗／喺／佢). That reads warm but marks it as informal
  marketing. It was converted sentence by sentence to 書面語 while keeping the plain, direct
  tone — 「等待評估的日子，不必獨自面對。」 rather than 「等評估嘅日子，唔需要一個人撐。」
  Do not reintroduce Cantonese particles; use `search_files` for 嘅／唔／咗／哋／喺／佢 to check.
- **Prices are researched, not invented.** Assessment HK$4,800–13,000, CAC HK$135 first visit,
  ASD HK$7,500–8,000, private psychiatrist HK$1,500–6,000. Group pricing (HK$5,000) is our
  own assumption.
- **Header containers match content containers.** On the wide-layout pages (`pathway`,
  `programme`, `professionals`) the header sits in `wrap`, not `narrow` — otherwise the heading
  is offset 160–184px from the content beneath it.
- **Nav CTA hides below 720px.** With brand + switcher + button on a 390px phone, the button
  wrapped to three lines. The hero CTA does the same job.

## Honesty guardrails built into the copy

These are the boundaries the strategy depends on, so they appear on the site itself — in both
languages:

- "我哋唔會為孩子診斷 / 唔會處方 / 唔會提供治療" / "We don't diagnose / prescribe / provide
  treatment" — repeated on every relevant page.
- The pathway page **discloses the referral fee** rather than hiding it.
- The professionals page states plainly that **outcome reporting is impossible** because of
  confidentiality — rather than implying a dashboard exists.
- Footer disclaimer on every page: this is a prototype, not a medical service.
- Emergency numbers (999) surfaced on the about page.

## Placeholders — illustrative, not real

- **The name.** 家庭引路 / Family Compass. The umbrella "BeCause" is not trademark-cleared and
  collides with Because Market; "Place2Be" is a UK children's mental-health charity in the same
  sector, which is why the umbrella is kept off these pages. No register search has been run.
- **The facilitator.** "陳姑娘 / Ms Chan" is a placeholder illustration of a verified profile,
  not a real person.
- **Prices, cohort dates, phone numbers and emails** are illustrative.

## Verified

- 14 pages; every internal link resolves; all 14 language switchers point to the correct counterpart
- 0 pages contain a `<script>` tag; 0 external references
- No horizontal overflow at 1280px, 390px or 360px
- Headers align with content on all 14 pages
- Chinese text scanned for Simplified characters — clean

## Deploying

Static assets on Cloudflare Workers — no build step, every file published as-is.

```bash
npx wrangler@4 deploy
```

**Use wrangler, not `cf deploy`.** The `cf` CLI reads `cloudflare.config.ts`, which has no
`assets.directory` field, so it ignores this `wrangler.jsonc` — the Worker gets named after the
directory and `html_handling` reverts to the default (a 307 hop on every internal link).

`html_handling: "none"` serves exact paths, so `/pathway.html` is not rewritten to `/pathway`.
The side effect is that `/` stops auto-resolving to `index.html`, which `_redirects` handles.

Live: https://family-compass.hermeshome227.workers.dev

## Files

```
styles.css          consumer design system (separate from the B2B app shell)
*.html              7 pages × 2 languages
wrangler.jsonc      Cloudflare Worker config (assets-only, html_handling none)
_redirects          /  ->  /index.html  (needed because html_handling is none)
screenshots/        reference renders — excluded from this repo (stale, pre-rebrand)
```
