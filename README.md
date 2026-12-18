<div align="center">

<img src="assets/logo.svg" alt="Portfoly" width="72" height="68">

# Portfoly Documentation

**The buyer manual and developer reference for Portfoly** — a technical editorial
portfolio, CV and staff Content Studio built with Django.

[![Live docs](https://img.shields.io/badge/docs-portfoly.dakidarts.com-2dd4a3?style=flat-square)](https://portfoly.dakidarts.com)
[![Demo](https://img.shields.io/badge/demo-demo--portfoly.dakidarts.com-007a55?style=flat-square)](https://demo-portfoly.dakidarts.com)
[![Django](https://img.shields.io/badge/Django-5.x-0C4B33?style=flat-square&logo=django&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](#)
[![License](https://img.shields.io/badge/license-Dakidarts%C2%AE-68d1a6?style=flat-square)](https://dakidarts.com)

[Documentation map](#documentation-map) · [Quick start](#quick-start) · [Screenshots](#screenshots) · [Publishing](#publishing)

</div>

![Portfoly preview](assets/preview.jpg)

## What is inside

- **Start here** — overview, installation and configuration of branding, email,
  storage, payments and analytics.
- **Product guides** — Content Studio (pages, sections, SEO, media) and Email
  Studio (visual blocks, transactional overrides, merge tags).
- **Operations** — deployment, backups, health checks, support, newsletter and
  commerce flows as they are actually wired.
- **Commercial** — editions, LicenseHub activation and the Dakidarts® /
  Codester packaging split.
- **Reference** — app map, models, endpoints, template tags and test commands.

Every page is generated from the application repository, so the manual and the
code cannot drift apart silently.

## Documentation map

| Section | Pages |
| --- | --- |
| Start here | `index.html`, `overview.html`, `installation.html`, `configuration.html` |
| Product | `features.html`, `content-studio.html`, `email-studio.html`, `newsletter.html`, `commerce.html` |
| Operations | `operations.html`, `deployment.html`, `testing.html` |
| Commercial | `licensing.html`, `distribution.html` |
| Reference | `reference.html`, `search-index.json` |

The site is plain HTML, CSS and JavaScript: it renders from `file://`, while the
client-side search needs any static HTTP server.

## Quick start

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py migrate
.venv/bin/python manage.py seed_portfoly
.venv/bin/python manage.py runserver 8012
```

Public site: <http://127.0.0.1:8012/> · Studio console: <http://127.0.0.1:8012/space/>

## Screenshots

| Studio console | Email Studio |
| --- | --- |
| ![Studio console](assets/screens/studio.jpg) | ![Email Studio](assets/screens/email-studio.jpg) |

| Account area | Analytics |
| --- | --- |
| ![Account area](assets/screens/account.jpg) | ![Analytics](assets/screens/analytics.jpg) |

| Commerce | Support inbox |
| --- | --- |
| ![Commerce](assets/screens/commerce.jpg) | ![Support](assets/screens/support.jpg) |

Screenshots are captured from the running application with
`tools/capture-docs-screenshots.mjs` and committed with each UI change. They are
never mockups.

## Publishing

This directory is its own Git repository, published as static files (Cloudflare
Pages or any static host):

- **Repository:** `git@github.com:dakidarts/portfoly-docs.git`
- **Build command:** none
- **Output directory:** repository root
- **Custom domain:** `portfoly.dakidarts.com`

Every push to `main` deploys.

## Regenerating

```bash
# from the main Portfoly checkout
.venv/bin/python scripts/build_documentation.py
# Codester edition
.venv/bin/python scripts/build_documentation.py --edition codester
```

Generated HTML is never hand-edited: change the generator or the source text in
the application repo, rebuild, then commit inside this directory and push.

---

<div align="center"><sub>Built by <a href="https://dakidarts.com">Dakidarts®</a> · Portfoly is a commercial Django application.</sub></div>