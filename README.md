# ncg-immo — Immofer Investissements Inc.

Static, dependency-free bilingual (FR/EN) rebuild of **immofer.ca** (Immofer Investissements Inc., a Le Groupe GESTNORD division), migrated from the Kinsta WordPress/Elementor site on 2026-12-20.

Preview: https://adamnormand.github.io/ncg-immo/

## Files

| Path | Purpose |
|---|---|
| `index.html` | Redirects to `./fr/` (relative, works on github.io/ncg-immo/ and on immofer.ca) |
| `fr/index.html`, `en/index.html` | Enterprise (home) page in French / English |
| `fr/enterprise/`, `en/enterprise/` | Same Enterprise page at the original WordPress URL |
| `fr/services/`, `en/services/` | Residential & corporate rental solutions |
| `fr/news/`, `en/news/` | News (no posts were published on the source site) |
| `fr/careers/`, `en/careers/` | Careers at GESTNORD |
| `fr/contact-us/`, `en/contact-us/` | Contact details (static, no form backend) |
| `assets/site.css`, `assets/site.js` | Shared styles and mobile menu. No libraries |
| `assets/fonts/` | Self-hosted Manrope |
| `assets/images/` | Logos and photos downloaded from the original site |
| `404.html` | Not-found page |
| `.nojekyll` | Serve files as-is |

## Notes

- The source site's `/fr/` pages were served in English (TranslatePress translations were never filled in). The French text here is a translation of the original English copy.
- The source home page (`/fr/`, `/en/`) was a "maintenance" splash page; the Enterprise page is used as the home page instead.
- Hidden placeholder "Property 1–4 / Lorem ipsum" listings on the Services page were left out.
- Phone numbers were inconsistent on the source (footer 581-940-0112, contact link 840-0012); 581-840-0112 is used throughout.

## Publishing

Settings → Pages → Deploy from a branch → `main` / root.

## Moving to immofer.ca later

1. Add a `CNAME` file containing `immofer.ca`, and set the same domain in Settings → Pages.
2. In Cloudflare DNS, point `@` to GitHub Pages (A 185.199.108.153 – 185.199.111.153, AAAA 2606:50c0:8000::153 – 2606:50c0:8003::153) and `www` CNAME `adamnormand.github.io`. Remove the Kinsta A record on `@`. Do not touch MX, SPF/TXT or DKIM records (Zoho Mail).
3. Tick "Enforce HTTPS" once the certificate is issued.
