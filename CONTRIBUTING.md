# Contributing

Thank you for helping improve the LEMBEM LAB website. This repository is a static site; there is no application server.

## Ways to contribute

- **Report a problem** (broken link, factual error, accessibility issue) by opening an issue, or email contact@lembem.com.
- **Suggest or submit a fix** with a pull request. Keep each pull request small and focused.

## Working locally

```bash
python3 -m http.server 8080      # preview at http://localhost:8080
npm install                      # only needed if you change styles
npm run build:css                # regenerates assets/tailwind.css
```

Commit the regenerated `assets/tailwind.css` together with any HTML change that introduces new Tailwind classes.

## Content rules

- Write formal academic English. Do not publish unreviewed claims, figures or partner names.
- Never commit unpublished field data, smallholder or cooperative coordinates, personal data, credentials or API keys.
- Institutional details (registration, names, legal representative) change only on the written instruction of the legal representative.
- Contributions to website text are licensed under CC BY-NC 4.0, and contributions to code under the MIT licence (see `CONTENT-LICENSE.md` and `LICENSE`).
