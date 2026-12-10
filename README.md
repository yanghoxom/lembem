# LEMBEM LAB

[![GitHub Pages](https://github.com/yanghoxom/lembem/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/yanghoxom/lembem/actions/workflows/pages/pages-build-deployment)
[![Code: MIT](https://img.shields.io/badge/code-MIT-126A87.svg)](LICENSE)
[![Content: CC BY-NC 4.0](https://img.shields.io/badge/content-CC%20BY--NC%204.0-126A87.svg)](CONTENT-LICENSE.md)

Official static research website for the Laboratory for Emerging Media, Bio-informatics and Engineering Models (LEMBEM), built with the visual design language of the [AgriSense project](https://github.com/yanghoxom/agrisense-ai).

**Site:** https://lembem.com  
**Repository:** `yanghoxom/lembem`  
**Technology:** static HTML, a pre-built Tailwind CSS stylesheet (`assets/tailwind.css`), Lexend and Material Symbols.
**Cite:** see [`CITATION.cff`](CITATION.cff) (use "Cite this repository" on GitHub).
**For funders and partners:** [Funding brief](https://lembem.com/funders.html) · [Data Management Plan](https://lembem.com/data-management-plan.html)

## Institutional information

The legal and team details below were provided by the repository owner for publication.

- **English name:** Laboratory for Emerging Media, Bio-informatics and Engineering Models (LEMBEM)
- **Vietnamese name:** Viện Nghiên cứu Mô hình Kỹ thuật, Tin sinh học và Truyền thông Mới
- **Status:** Registered Non-Profit Scientific and Technological Organization (Tổ chức Khoa học và Công nghệ ngoài công lập / Phi lợi nhuận)
- **Registration:** 254/QĐ-SKHCN
- **Tax ID:** 2301284126
- **Founded:** 2025-05-15
- **Headquarters:** Chi Lang, Bac Ninh Province, Vietnam
- **Legal representative:** Dao Van Hung (Hung Dao), Director of Research & Legal Representative
- **Email:** contact@lembem.com

## Research team

- [Dao Van Hung (Hung Dao)](team/hung-dao.html) — Director of Research & Principal Investigator (Engineering Models & Open AI); hungdao@lembem.com
- [Phung Thi Ha (Phung Ha)](team/phung-ha.html) — Secretary General & Head of Bio-informatics Research (Bio-informatics & Ecological Data); phungha@lembem.com
- [Nguyen Van Minh (Minh Nguyen)](team/minh-nguyen.html) — Lead Researcher (Emerging Media & Scientific Archiving); minhnguyen@lembem.com
- [Dao Dinh Cuong (Cuong Dao)](team/cuong-dao.html) — Research Fellow — Spatial Modeling & Field Observation Systems (3D Watershed Terrain & Botanical Morphometrics); cuongdao@lembem.com
- [Nguyen Van Ngoan (Nguyen Ngoan)](team/nguyen-ngoan.html) — Research Specialist — Open-Science Data Infrastructure & Telemetry (Environmental Telemetry & Ecological Data Repositories); ngoannguyen@lembem.com
- [Vu Thi Cham (Cham Vu)](team/cham-vu.html) — Research Fellow — Scientific Quality Assurance & Protocol Validation (Ecological Data Integrity, Sensor Calibration & Protocol Reproducibility); chamvu@lembem.com

## Research priorities

- Ecological archiving and open science dissemination.
- Agricultural genomics, biodiversity and crop pathology.
- Watershed hydrology, water quality and environmental modelling.

These research themes complement the existing institutional disciplines. Sampling to date spans the Red River Delta and Northern Midlands; the homepage distinguishes delivered work from planned work.

## Projects

- **AgriSense Open Initiative:** Early-stage research and development; https://agrisense.lembem.com
- **VietBioNet Dataset:** Open Access Dataset (CC BY-NC 4.0); https://lembem.com/datasets/vietbionet
- **EcoModel-VN:** In Development. No public software release is advertised.

The VietBioNet page has a **research access request form** and a conditional acknowledgement modal. It does not contain the actual dataset files. EcoModel-VN remains in development.

## Repo structure

- `index.html` — landing page: mission, dataset figures, pillars, initiatives, governance, team, publications, impact and roadmap, support and contact
- `funders.html` — funding and partnership brief (printable)
- `data-management-plan.html` — data management plan (FAIR, Darwin Core, access tiers, ethics)
- `governance.html` — registration details, roles and public-benefit commitments
- `team/*.html` — individual institutional researcher profiles; shared `team/profile.css`
- `datasets/vietbionet/index.html` — dataset overview and access request form
- `research/vietbionet-darwin-core-data-paper.html` — technical report on the Darwin Core data paper
- `privacy.html`, `terms.html`, `404.html` — policies and error page
- `assets/tailwind.css` — generated stylesheet; source config in `tailwind.config.js` and `src/tailwind.css`
- `brand.css`, `favicon.svg`, `images/` — brand assets (`images/lembem-mark.svg` is the original LEMBEM emblem)
- `robots.txt` — crawler rules (all pages carry a `noindex` robots meta tag; do not add `Disallow`, or crawlers cannot read the tag)
- `LICENSE`, `CONTENT-LICENSE.md`, `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md` — repository governance
- `CNAME` — GitHub Pages custom domain `lembem.com`
- `.nojekyll` — GitHub Pages static-content support

## Local preview and build

```bash
python3 -m http.server 8080   # open http://localhost:8080
npm install && npm run build:css   # only after adding new Tailwind classes
```

## Hosting

The site is already configured for GitHub Pages from `main` and uses the custom domain in `CNAME` (`lembem.com`). Static updates committed to `main` trigger Pages deployment. Only the stylesheet is generated; commit the rebuilt `assets/tailwind.css` with any change that adds new Tailwind classes.

## Licensing and third-party assets

Website source code is MIT-licensed (see `LICENSE`). Original website text is designated CC BY-NC 4.0 unless otherwise noted. VietBioNet is designated CC BY-NC 4.0. EcoModel-VN remains in development; its licence will be announced on release. These terms do **not** automatically extend to third-party images, fonts, logos, or source code that may be governed by different rights. The hero background has been retained from the site's current design. The LEMBEM emblem is an original vector mark combining a leaf, the letter L and a watercourse.
