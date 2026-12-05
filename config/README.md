# Configuration

Edit the JSON files in this folder to change your site — no React/CSS edits needed.

| File | Controls |
| --- | --- |
| `site.json` | Title, description, language, footer name |
| `hero.json` | Profile, title, résumé, social links |
| `about.json` | Biography and quote |
| `news.json` | News timeline |
| `publications.json` | Publication cards |
| `publication-previews.json` | Custom paper previews (optional) |
| `paper-recommendations.json` | Related & Daily Papers (optional) |
| `experience.json` | Experience cards |
| `education.json` | Education section (optional) |
| `awards.json` | Awards section (optional) |
| `projects.json` | Project cards |
| `theme.jsonc` | Theme colors |

Image paths start with `assets/` and point to files in `src/assets/`.

## Tips

- Use double quotes, no trailing commas, no comments (except `theme.jsonc`).
- After editing, run `npm run validate:config` to check for errors.

## Résumé

Set `"preview": "pdf"` on a `hero.json` primary link to open it in the built-in PDF reader:

```json
{ "label": "Resume", "asset": "assets/CV.pdf", "preview": "pdf" }
```

## Education & Awards

Both are hidden by default. Set `"enabled": true` and fill `items` to show them.

## Paper recommendations

- `daily.enabled` — show or hide the Daily Papers feed.
- `daily.keywords` — up to five search phrases.

## Citation counts

Add a Google Scholar link (`"icon": "scholar"`) in `hero.json` to enable citation counts.
