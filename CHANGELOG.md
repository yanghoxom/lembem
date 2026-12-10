# Changelog

All notable changes to the website are recorded here. Dates use YYYY-MM-DD.

## [1.0.2] - 2026-12-10

### Changed
- All pages now carry `noindex, nofollow, noarchive` robots meta tags so search engines do not index the site.
- Removed `sitemap.xml` and its reference in `robots.txt`.

## [1.0.1] - 2026-12-10

### Changed
- Canonical domain is now `https://lembem.com` (added `CNAME`; updated canonical tags, Open Graph URLs, sitemap, robots and structured data).
- Location shown as "Chi Lang, Bac Ninh Province, Vietnam".
- Standard English name "LEMBEM LAB (Laboratory for Emerging Media, Bio-informatics and Engineering Models)", with a note that it is the English operating designation of the registered Vietnamese institute (Viện Nghiên cứu).
- Metrics framed as the 2026-2027 Evaluation Framework & Target KPIs.
- Partnerships framed around field data partnerships with smallholder cooperatives and open-science infrastructure grants.

## [1.0.0] - 2026-12-10

### Added
- Funding & Partnership Brief (`funders.html`) and Data Management Plan (`data-management-plan.html`).
- Impact & roadmap section and VietBioNet v1.4 figures on the homepage.
- Custom 404 page, `robots.txt`, `sitemap.xml`, social-card metadata and Organization structured data.
- Repository documentation: `LICENSE`, `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`.

### Changed
- Replaced the runtime Tailwind CDN script with a pre-built, minified stylesheet (`assets/tailwind.css`) on every page.
- Replaced unexplained "100% / 0%" tiles with dataset figures, and clarified the "open by default, protected where needed" policy.
- Pillar labels now name their discipline instead of ambiguous abbreviations.
- Methods text updated to reflect work already completed.
- Fixed horizontal overflow of the governance cards on small screens.

### Removed
- Unused encoded image `images/lembem-hero-generated.avif.b64`.
