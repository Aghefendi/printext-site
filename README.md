# printext-site

Public home page, privacy policy and support pages for the iOS app **Text Message Export: Printext**, served with GitHub Pages:

- https://aghefendi.github.io/printext-site/
- https://aghefendi.github.io/printext-site/privacy.html
- https://aghefendi.github.io/printext-site/support.html

The pages are plain static HTML with inline CSS: no analytics, no cookies, no external fonts or other third-party
resources. The only script is the home page's JSON-LD data block.

`privacy.html` and `support.html` are generated from `docs/site/privacy.md` and `docs/site/support.md` in the private
app repository. Change the Markdown there first, then regenerate these pages; do not edit the wording here by hand.

`index.html`, `img/`, `sitemap.xml` and `robots.txt` are copied from `docs/site/` in the private app repository. The
`CNAME` file for printext.me is kept there and is published only once the domain's DNS points to GitHub Pages.
