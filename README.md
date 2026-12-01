# Resume

Ethan McNaughton's resume, served at https://resume.mcnaughton.app.

A single static `index.html` with inline CSS and no JavaScript. It has print styles, so printing or saving as PDF gives a clean US Letter copy.

- `index.html`: the resume
- `_headers`: security and cache headers for Cloudflare Pages

## Deploy

Cloudflare Pages, project `resume`, no build step, output directory `/`:

```bash
npx wrangler pages deploy . --project-name resume --branch main
```
