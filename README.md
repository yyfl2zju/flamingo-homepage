# 🦩 Flamingo Homepage

A clean, customizable **academic homepage template** — React 19 + Vite 7.

Profile, news, publications, experience, and projects, all driven by JSON config — no code changes needed.

<table align="center">
  <tr>
    <td align="center"><img src="demo.png" alt="Desktop" height="340" /></td>
    <td align="center"><img src="demo-phone.png" alt="Mobile" height="340" /></td>
  </tr>
  <tr>
    <td align="center"><em>Desktop</em></td>
    <td align="center"><em>Mobile</em></td>
  </tr>
</table>

## ✨ Features

- **Config-driven** — edit `config/*.json` to change all content
- **Elegant typography** — Newsreader serif + coral accent theme
- **Responsive** — glass header, active-section highlight, adaptive layouts
- **Publications** — one-click citation copy, paper previews, built-in PDF reader
- **Optional sections** — Education, Awards, Daily Papers
- **CI-ready** — schema validation, ESLint, tests, GitHub Pages deploy

## 🚀 Quick start

```bash
npm install
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm run build` | Production build |
| `npm run validate:config` | Validate config |
| `npm test` | Run tests |

## 🛠 Customize

All content lives in `config/*.json`; images and résumé go in `src/assets/`. Run `npm run validate:config` after editing.

| Content | File |
| --- | --- |
| Site info | `config/site.json` |
| Profile & links | `config/hero.json` |
| Bio & quote | `config/about.json` |
| News | `config/news.json` |
| Publications | `config/publications.json` |
| Experience | `config/experience.json` |
| Education (optional) | `config/education.json` |
| Awards (optional) | `config/awards.json` |
| Projects | `config/projects.json` |
| Theme colors | `config/theme.jsonc` |

## 📦 Deploy (GitHub Pages)

1. Create a repo → 2. Push to `main` → 3. **Settings → Pages → GitHub Actions**.

For a project URL (`username.github.io/repo/`), set `base` to `/repo/` in `vite.config.js`.

## 📄 License

MIT for code; personal content excluded — see [CONTENT-LICENSE.md](CONTENT-LICENSE.md).
