# Bhakti Kankrej — Portfolio & CV Site

A single-page architecture portfolio & CV site built in `index.html`, backed by optimized project assets in `assets/works/` and downloadable Portfolio + CV PDFs in `assets/`, plus SEO files.

## Publish on GitHub Pages

1. Create a repository (for example `bkt-cv`) and push these files to `main`.
2. In the repository: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
3. Your URL will be one of:
   - `https://<username>.github.io/bkt-cv/` for a project site
   - `https://<username>.github.io/` if the repository is named `<username>.github.io`

## Replace before publishing

### 1. The site URL

Search for `YOUR-USERNAME` in:

- `index.html` — canonical, Open Graph, Twitter Card, and JSON-LD
- `robots.txt` — `Sitemap:`
- `sitemap.xml` — `<loc>`
- `README.md` — the examples above

If your repository is not called `bkt-cv`, also replace `bkt-cv` in those URLs and in the file name references above.

### 2. The Portfolio & CV downloads

- **Primary CTA** (header, hero, footer): points at `assets/bhakti-kankrej-architecture-portfolio.pdf` (16-page A3 Architecture Portfolio + CV) and saves as `Bhakti-Kankrej-Architecture-Portfolio-CV.pdf`.
- **Summary CV link** (hero, footer): points at `assets/bhakti-kankrej-cv.pdf` (1-page CV + Selected Works Index synced from Page 2 of the portfolio) and saves as `Bhakti-Kankrej-CV.pdf`.

To update either PDF, replace the file in `assets/` using the same filename — no HTML changes needed.

## SEO checklist

- [ ] Absolute URL set in the canonical, `og:url`, `og:image`, Twitter, and JSON-LD tags
- [ ] `sitemap.xml` submitted in Google Search Console
- [ ] Page verified in Search Console (HTML tag or DNS)
- [ ] Structured data tested: <https://search.google.com/test/rich-results>
- [ ] Social card previewed: <https://www.opengraph.xyz/>
- [ ] If using a custom domain, add a `CNAME` file and update the absolute URLs

### Project-site note

GitHub project sites live at `https://<username>.github.io/<repo>/`. Google reads `robots.txt` only from the domain root, so `/bkt-cv/robots.txt` is not authoritative. The page-level `meta robots` and canonical still work; submit the sitemap directly in Search Console. With a custom domain or a `<username>.github.io` user site, the root `robots.txt` is used normally.

## Files

- `index.html` — single-page portfolio & CV with typology filter and multi-plate lightbox viewer (`Render` / `CAD GFC` / `Site` / `Built`)
- `assets/bhakti-kankrej-architecture-portfolio.pdf` — 16-page A3 Architecture Portfolio + CV PDF
- `assets/bhakti-kankrej-cv.pdf` — 1-page CV & Selected Works Index PDF (synced from Portfolio Page 2)
- `assets/portrait.jpg` — `860×1075` portrait
- `assets/og-image.png` — `1200×630` social preview
- `assets/works/` — 20 optimized web JPEGs (`01`–`07` across renders, CAD/GFC sheets, site execution, and completed photos)
- `robots.txt`
- `sitemap.xml`
- `.nojekyll` — keeps GitHub Pages from running Jekyll
