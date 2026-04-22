# JSON Formatter & Validator

Free online JSON formatter, validator, beautifier, and JSONPath tester. Built as a single-file static site — no build tools, no dependencies, no server.

**Live site:** [jsonformat.tools](https://jsonformat.tools)

---

## Features

- **Instant formatting** — auto-formats as you type with full syntax highlighting
- **Plain-English error messages** — tells you exactly what's wrong and how to fix it
- **JSONPath tester** — query your JSON with `$.users[*].email` style expressions
- **JSON diff** — paste two JSON blobs and see a flattened key-by-key comparison
- **URL import** — fetch JSON directly from any public API endpoint
- **100% client-side** — your data never leaves your browser
- Sort keys, minify, indent toggle (2 / 4 / tab), download, copy

## Tech

Pure HTML, CSS, and vanilla JavaScript. No frameworks. No npm. No build step.

## Deployment

Hosted on [Cloudflare Pages](https://pages.cloudflare.com/) — free tier, global CDN, auto-deploys on every commit.

## File Structure

```
json-formatter/
├── index.html      ← entire site (HTML + CSS + JS)
├── sitemap.xml     ← for Google Search Console
└── README.md       ← this file
```

## License

MIT — free to use and adapt.
