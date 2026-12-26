<div align="center">

<a href="https://santhoshse7en.github.io/pracely-pages/"><img src="assets/pracely_og_image.png" width="600" alt="Pracely. Track simply. Stay private." /></a>

# Pracely Pages

**The website for Pracely, a local-first delivery tracker for India.**<br />
No account. No ads. Your shipment history stays on your phone.

[![Deploy GitHub Pages](https://github.com/santhoshse7en/pracely-pages/actions/workflows/pages.yml/badge.svg)](https://github.com/santhoshse7en/pracely-pages/actions/workflows/pages.yml)

[Website](https://santhoshse7en.github.io/pracely-pages/) ·
[Google Play](https://play.google.com/store/apps/details?id=com.pracely.android) ·
[Privacy policy](https://santhoshse7en.github.io/pracely-pages/privacy/) ·
[Licenses](https://santhoshse7en.github.io/pracely-pages/licenses/)

</div>

## About

Pracely is an independent Android app that tracks packages from Indian couriers in one place.
This repo holds its public site: the home page, privacy policy, and open-source notices.
The app's source code isn't here.

I'm [Santhosh](https://github.com/santhoshse7en), an indie developer and vibe coder. I build with AI
and keep the result small: plain HTML and one stylesheet, with no JavaScript, framework, or build step.

## Run locally

You need Git and Python 3.

```bash
git clone https://github.com/santhoshse7en/pracely-pages.git
cd pracely-pages
python3 -m http.server 8000 --directory ..
```

Open <http://localhost:8000/pracely-pages/>. Serving the parent folder makes the paths match the live
site, so keep the folder name `pracely-pages`.

## Project structure

```text
index.html             Home page
privacy/index.html     Privacy policy
licenses/index.html    Open-source notices
404.html               Not-found page
assets/site.css        Shared styles, light and dark
assets/                Logos, icons, and social preview image
.github/workflows/     GitHub Pages deployment
```

`logo.webp` and `symbol.webp` are the optimized images the pages use. Their originals are
`pracely_logo_light.png` and `pracely_symbol.png`.

## Deployment

Every push to `main` deploys through [GitHub Actions](.github/workflows/pages.yml). You can also run the
workflow by hand from the Actions tab. In a fork, first set **Settings → Pages → Source** to
**GitHub Actions**.

Before you change things:

- **Adding a page or top-level file?** Add it to the workflow's "Prepare site" step, or it won't be
  published. List new pages in `sitemap.xml` too.
- **Editing the privacy policy?** Update its effective date for any material change.
- **Moving the site?** Update the `/pracely-pages/` paths in `404.html`, the URLs in `robots.txt` and
  `sitemap.xml`, and each page's canonical and social tags. Then update the privacy policy URL in
  Google Play Console.

## Feedback

Found a typo or a broken link? [Open an issue](https://github.com/santhoshse7en/pracely-pages/issues).
For app support or privacy questions, use the contact in the
[privacy policy](https://santhoshse7en.github.io/pracely-pages/privacy/#contact).

---

<div align="center">

© 2026 Pracely · Independent software

</div>
