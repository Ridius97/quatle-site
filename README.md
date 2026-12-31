# quatle-site

Public web pages for the Quatle app (GitHub Pages). Only static pages:
no app code, no keys, no personal data.

- `delete-account.html`: account deletion (web link for Google Play)
- `index.html`: start page and contact

Contact: quatle.support@gmail.com

## Search and sharing
- Every page has a description, a canonical address, an icon and a preview
  picture (`preview.png`, 1200 x 630). `404.html` is shown for wrong links.
- `sitemap.xml` lists the pages: add a new page there too.
- `robots.txt` only works at the root of a domain, so it starts to count when
  the site has its own domain.
- **When the site moves to its own domain:** replace
  `https://ridius97.github.io/quatle-site/` in all `.html` files,
  `sitemap.xml` and `robots.txt`, and `/quatle-site/` in `404.html`. The app
  has the address in `lib/Core/utils/external_links.dart`.
