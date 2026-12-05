# Flamingo Homepage

A clean, customizable **academic homepage template**.

It packs a profile, news, publications, experience, awards, and projects into one responsive page — with one-click citation copy, interactive paper previews, a built-in PDF reader for the résumé, and an elegant serif typography system. All content is driven by JSON configuration, so you never need to touch the components.

## Features

- **Configuration-driven** — edit JSON files in `config/` to change all content; no React/CSS edits required.
- **Elegant typography** — self-hosted *Newsreader* serif for body and headings (no Google Fonts dependency), with a coral accent theme.
- **Responsive layout** — fixed glass header with active-section highlighting, adaptive navigation, publication cards, experience timeline, and project grid.
- **Publications** — paper links, tags, one-click citation copy, and optional Google Scholar citation counts.
- **Interactive previews & PDF reader** — paper preview modals and a built-in annotated PDF reader; the résumé opens inline.
- **Optional sections** — Education and Selected Awards (hidden by default), plus a live Daily Papers feed.
- **Validation & CI** — JSON-schema validation, ESLint, automated tests, and GitHub Pages deployment via GitHub Actions.

## Quick start

Node.js 22+ is recommended.

```bash
npm install
npm run dev
```

Other commands:

| Command                     | Purpose                                   |
| --------------------------- | ----------------------------------------- |
| `npm run build`             | Build the website for publishing          |
| `npm run preview`           | Preview the production build locally      |
| `npm run lint`              | Check source code style and common errors |
| `npm run validate:config`   | Validate configuration files              |
| `npm test`                  | Run automated tests                       |

## Customize

All site content lives in `config/*.json`. After editing, run `npm run validate:config` to check your changes.

| Content                       | File                                  |
| ----------------------------- | ------------------------------------- |
| Site title & description      | `config/site.json`                    |
| Profile, title, social links  | `config/hero.json`                    |
| Biography & quote             | `config/about.json`                   |
| News                          | `config/news.json`                    |
| Publications                  | `config/publications.json`            |
| Experience                    | `config/experience.json`              |
| Education (optional)          | `config/education.json`               |
| Awards (optional)             | `config/awards.json`                  |
| Projects                      | `config/projects.json`                |
| Paper recommendations         | `config/paper-recommendations.json`   |
| Theme colors                  | `config/theme.jsonc`                  |

### Images & résumé

Put your images, logo, and résumé in `src/assets/` and reference them with the `assets/...` path:

- `hero.json` → `profileImage` (avatar) and `brandLogo` (header logo).
- Add a résumé by dropping `CV.pdf` into `src/assets/` and keeping the **Resume** primary link in `hero.json` (it opens in the built-in PDF viewer).
- Publication and project cards reference `image` paths under `assets/publications/` and `assets/projects/`.

### Sections

- **Education** and **Awards** are hidden by default. Set `"enabled": true` and fill `items` to show them.
- **Daily Papers** (the "Trends" feed) is configured in `config/paper-recommendations.json`; set `daily.enabled` to `false` to hide it.

## Deploy (GitHub Pages)

The included workflow (`.github/workflows/deploy-pages.yml`) deploys `main` to GitHub Pages after lint, tests, and build pass.

1. Create a repository (e.g. `username.github.io` for a root site, or any name for a project site).
2. Push to `main`.
3. **Settings → Pages → Source → GitHub Actions**.

For a project URL such as `username.github.io/repo/`, set `base` in `vite.config.js` to `/repo/`. Keep `base: '/'` for a root `username.github.io` site or a custom domain.

## License

Website code is available under the [MIT License](LICENSE). Personal content and media are excluded; see [CONTENT-LICENSE.md](CONTENT-LICENSE.md).
