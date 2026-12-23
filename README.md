# Pristina Town

Website for Pristina Town, a Cebu Landmasters township in Bacayan, Cebu City. Marketed by Property Palette.

Plain HTML, CSS and JavaScript with no build step. Edit the files and publish them as they are.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Lumina (Tower 1) | `lumina/index.html` |
| Terra Tower (Tower 2) | `terra-tower/index.html` |
| Contact | `contact/index.html` |
| Not found | `404.html` |

Shared styles and the menu and form script are in `assets/site.css` and `assets/site.js`.

## Setting the domain

No domain is set yet. Canonical links, social images, the sitemap and the 404 page use the GitHub Pages address `https://janmikeee.github.io/PristinaTown/`. When the domain is ready, replace that address in every file:

```sh
grep -rl "https://janmikeee.github.io/PristinaTown/" --include=*.html --include=*.xml --include=robots.txt . \
  | xargs sed -i "s#https://janmikeee.github.io/PristinaTown/#https://your-domain.com/#g"
```

Then add a `CNAME` file with the domain name.

## Updating prices

Prices come from the October 10, 2026 price lists and the December 23, 2026 unit inventory. Starting prices are the lowest among units still open. When a new list comes out, update the home page, both tower pages (hero, cards, table, sample computation, FAQ and the matching FAQ data in the page head) and the menu on every page.
