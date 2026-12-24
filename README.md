# pracely-pages

Static site for **Pracely** legal pages — published with GitHub Pages.

## Live URLs (after you enable Pages)

If this repo is named `pracely-pages` under `santhoshse7en`:

| Page | URL |
|------|-----|
| Home | https://santhoshse7en.github.io/pracely-pages/ |
| Privacy | https://santhoshse7en.github.io/pracely-pages/privacy/ |
| Licenses | https://santhoshse7en.github.io/pracely-pages/licenses/ |
| GitHub | https://github.com/santhoshse7en |

## Publish

1. Create a new public GitHub repo (e.g. `pracely-pages`).
2. Push this folder:

```bash
git remote add origin https://github.com/santhoshse7en/pracely-pages.git
git branch -M main
git push -u origin main
```

3. Repo → **Settings** → **Pages**
   - Source: **GitHub Actions** (not “Deploy from a branch”)
4. The **Deploy GitHub Pages** workflow runs on every push to `main`
   (also available under Actions → Run workflow).
5. Wait for the green check, then open the Privacy URL (must return HTTP 200).
6. Paste the Privacy URL into Google Play Console → App content → Privacy policy.

## Layout

```text
index.html                 Home (full lockup logo)
privacy/index.html         Privacy policy
licenses/index.html        Open-source licenses
404.html                   Custom not-found page
assets/site.css                  Shared styles for every page (light + dark)
assets/logo.webp                 440x440 homepage logo
assets/symbol.webp               144x131 icon in the page header
assets/pracely_logo_light.png    Full lockup, original (source for logo.webp)
assets/pracely_symbol.png        Mark-only icon, original (source for symbol.webp)
assets/apple-touch-icon.png      180x180 square icon for iOS home screen
assets/pracely_og_image.png      1200x630 social share preview image
favicon.png                      Small square browser tab icon
robots.txt
sitemap.xml
.nojekyll
```

Links are relative, except in `404.html`: GitHub Pages serves that file at any missing URL,
so its paths start with `/pracely-pages/`. If the site moves, update those along with the
absolute URLs in `robots.txt`, `sitemap.xml` and each page's canonical and social tags.

## Preview locally

Serve the parent folder so the paths match the live site:

```bash
python3 -m http.server 8000 --directory ..
```

Then open http://localhost:8000/pracely-pages/.
