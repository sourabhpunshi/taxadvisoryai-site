# Royal Finance and Tax Advisors — Marketing Site

Static React/Vite SPA serving the `taxadvisoryai.com` apex domain.

## What this is

The marketing/landing site for **Royal Finance and Tax Advisors**, originally
hosted on Netlify (project `shiny-fenglisu-40d69f`) and migrated to Vercel
on 2026-05-25.

**Why migrated:** the Netlify custom-domain config was locked to a Netlify
team we couldn't access ("managed by Netlify DNS on another team" error). 
Rather than wait days for Netlify support to release it, we lifted the
already-built static bundle from `shiny-fenglisu-40d69f.netlify.app` and
deployed it to Vercel where we control DNS and SSL directly.

## Structure

```
.
├── index.html                     # HTML shell, 1.1 KB
├── assets/
│   ├── index-DTNR2oE-.css        # All CSS, 85 KB
│   └── index-D1BJuEBX.js         # All JS (app + assets inlined), 840 KB
├── favicon.ico                    # Browser tab icon
├── vercel.json                    # Vercel rewrites + cache headers
└── README.md                      # This file
```

The JS bundle has all images and icons inlined as base64 data URLs (typical
Vite default for small assets), so there are no extra files to fetch at
runtime besides the three above.

## Deployment

- **Host:** Vercel
- **URL (custom):** `https://taxadvisoryai.com` and `https://www.taxadvisoryai.com`
- **Auto-deploy:** every push to `main` triggers a Vercel rebuild

## Source code

The source React project lives elsewhere (we don't have it here — just the
built artefacts). If you want to edit content, either:

1. Rebuild the original source and replace the files in `assets/` and update
   `index.html` accordingly, OR
2. Edit `index.html` for shallow text changes (the JS bundle is minified
   and not practical to hand-edit), OR
3. Locate the original source repo on the Netlify dashboard for
   `shiny-fenglisu-40d69f` and migrate the source itself.

## Related projects

- **TaxPro** — the actual product, at `https://taxpro.taxadvisoryai.com`
  ([repo](https://github.com/sourabhpunshi/taxpro))
