# kylebrosnan.com

A static artist website for Kyle Brosnan / Nail Archive. The site is plain HTML and CSS, so it does not need a build step.

## Local Preview

Open `index.html` directly in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

Note: YouTube embeds can behave differently when the site is opened from `file://`. A local static server or deployed URL is the more accurate preview.

## Production Checklist

- Main pages are listed in `sitemap.xml`.
- `blog.html` is intentionally hidden from navigation and marked `noindex`.
- Static host security/cache headers are included in `_headers`, `netlify.toml`, and `vercel.json`.
- The assumed production domain in metadata is `https://kylebrosnan.com`. If the final domain changes, update the canonical links, Open Graph URLs, `robots.txt`, and `sitemap.xml`.

## Deploy To Vercel

1. Push this folder to a GitHub, GitLab, or Bitbucket repository.
2. In Vercel, choose **Add New Project** and import the repository.
3. Use these project settings:
   - Framework Preset: `Other`
   - Build Command: leave blank
   - Output Directory: `.`
   - Install Command: leave blank
4. Deploy.
5. Add the custom domain `kylebrosnan.com` in **Project Settings > Domains**.
6. Follow Vercel's DNS instructions for your domain registrar.

The included `vercel.json` config adds production headers and long-lived caching for files in `assets/`.

## Deploy To Netlify

1. Push this folder to a GitHub, GitLab, or Bitbucket repository.
2. In Netlify, choose **Add new site > Import an existing project**.
3. Use these build settings:
   - Build command: leave blank
   - Publish directory: `.`
4. Deploy.
5. Add the custom domain `kylebrosnan.com` in **Site configuration > Domain management**.
6. Follow Netlify's DNS instructions for your domain registrar.

The included `netlify.toml` and `_headers` files add production headers and long-lived caching for files in `assets/`.

## Pages

- `index.html`
- `music.html`
- `video.html`
- `merch.html`
- `live.html`
- `biography.html`
- `contact.html`
