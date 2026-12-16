# Vihaan Kalidindi Portfolio

A static portfolio for Vihaan Kalidindi, a first-year Cybersecurity and Risk Management undergraduate at the University of Texas at Dallas.

## File structure

| Path | Purpose |
| --- | --- |
| `index.html` | Portfolio content, navigation, contact information, and sharing metadata |
| `styles.css` | Dark theme, responsive layout, and focus styles |
| `site.js` | Mobile navigation with keyboard and screen reader support |
| `assets/` | Hero artwork, favicon, and locally hosted Geist font with its license |
| `writing/nemesiis-business-risk-memo.pdf` | Published one-page memo linked from Writing |
| `404.html` | Custom page for missing URLs |
| `robots.txt` | Crawl guidance and sitemap location |
| `sitemap.xml` | Published URLs for the portfolio and memo |
| `.nojekyll` | Serves the static files directly on GitHub Pages |
| `README.md` | Local preview, deployment, and update instructions |

## Run locally

Run this from the parent directory of the `vihaan-portfolio` checkout to match the GitHub Pages project path.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

Visit [the portfolio](http://localhost:3000/vihaan-portfolio/) or [the custom error page](http://localhost:3000/vihaan-portfolio/404.html).

## Deploy on GitHub Pages

1. Push the site files to the `main` branch of the GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select **main** and **/ (root)**, then click **Save**.
5. Open the portfolio once deployment finishes. [GitHub Pages](https://vihaankalidindi.github.io/vihaan-portfolio/)
