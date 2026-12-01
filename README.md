# Vigía — Landing Page

Static website of **Vigía**, the construction materials traceability platform by **Trazza Labs** (course 1ASI0730 Web Applications, UPC, 2026-20).

- Published site: https://upc-pre-202620-1asi0730-8084-developers.github.io/vigia-website/
- Web Application: https://vigia-frontend-8084.web.app

## Technology

HTML5, CSS3 and JavaScript, without build step or dependencies. GitHub Pages serves the `docs/` folder of the `main` branch.

| Path | Content |
|---|---|
| `docs/index.html` | Landing page: value proposition, solutions by segment, benefits, plans, team, videos and subscription contact form |
| `docs/terminos-y-condiciones.html` | Terms and conditions of service (ACM/IEEE and CIP ethical framework) |
| `docs/politica-de-privacidad.html` | Privacy and security policy (Peruvian Law No. 29733) |
| `docs/assets/js/i18n.js` | Latin American Spanish texts |
| `docs/assets/js/script.js` | Language switch, menu, scroll helpers and contact form |
| `docs/assets/css/styles.css` | Design tokens and responsive styles |
| `docs/assets/images/` | Favicon, social preview image and team photos (`team/`) |

## Project structure

```text
docs/
├── index.html
├── terminos-y-condiciones.html
├── politica-de-privacidad.html
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   ├── i18n.js
    │   └── script.js
    └── images/
        ├── favicon.svg
        ├── og-image.png
        └── team/
```

## Run locally

```bash
python3 -m http.server 4321 --directory docs
```

Open http://localhost:4321.

## Internationalization

English (`en`) is the default language and is written directly in the HTML. Latin American Spanish (`es-419`) lives in `docs/assets/js/i18n.js`. Visitors switch with the EN / ES control; `?lang=es` links to the Spanish version.

To add a text, write it in English in the HTML with a `data-i18n` key (or `data-i18n-aria-label`, `-alt`, `-content`, `-placeholder`, `-title` for attributes) and add the same key to the `es` dictionary.

## Accessibility

Skip link, `main` landmark, visible keyboard focus, ARIA attributes in the menu, language switch and form, Escape to close the menu, text alternatives and support for reduced motion.

## Contact form (LP-04 / TS-06)

The form posts to `POST /api/v1/contact-requests` of the Vigía RESTful API. The base URL is the `data-api-base` attribute of the form. For a local API, add `?apiBase=http://localhost:5125/api/v1` (the API must allow the page origin through CORS).

The API accepts the plan codes `STARTER`, `PRO`, `ENTERPRISE` and `CUSTOM`. The monthly and annual plans shown on the page are sent as a line at the end of the message.

## Workflow

GitFlow with `main`, `develop`, `feature/*`, `fix/*` and `release/*` branches, Conventional Commits and Semantic Versioning. See [CHANGELOG.md](CHANGELOG.md).
