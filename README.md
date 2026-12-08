<p align="center"><img src="assets/logos/logo-dark.webp" width="112" alt="Karma Fire Protection LLP logo"></p>
<h1 align="center">Karma Fire Protection LLP</h1>
<p align="center"><strong>Business website · Enquiry management · Telegram integration</strong></p>
<p align="center"><a href="https://github.com/ns-matrix/karma-fire-protection">Source</a> · <a href="https://github.com/ns-matrix/karma-fire-protection/issues">Issues</a> · <a href="https://github.com/ns-matrix/karma-fire-protection/actions">Actions</a></p>

## Overview

Multi-page fire protection business website with modular HTML, CSS and JavaScript. The project documentation describes an Express backend for enquiry validation, SQLite persistence and Telegram notifications.

## Architecture

```text
Public website → Express lead API → SQLite
                              └─ Telegram notifications
```

## Local development

Serve the static frontend with `python -m http.server 8080` from the repository root. For backend setup, consult [project summary](PROJECT_SUMMARY.md) and [environment template](config/.env.example). Configure Telegram credentials locally, never in Git. The repository contains a PowerShell project runner, `run-project.ps1`.

## Structure

| Path | Purpose |
|---|---|
| index.html, about.html, services.html, projects.html, contact.html | Public pages |
| assets/ | Branding and media |
| css/ and js/ | Frontend modules |
| backend/telegram-leads/ | Lead backend |
| config/ | Environment template |
| robots.txt, sitemap.xml | Search indexing |

## Documentation

See [project summary](PROJECT_SUMMARY.md) and [GitHub push guide](GITHUB_PUSH_GUIDE.md). Backend behavior and deployment have not been verified in this documentation update.
