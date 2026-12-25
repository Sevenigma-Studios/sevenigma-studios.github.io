# Sevenigma Studios

Official website and portfolio for Sevenigma Studios.

**Live site:** [sevenigma-studios.github.io](https://sevenigma-studios.github.io/)

The site describes the studio's web design, front-end development and landing page services.

## Portfolio concepts

The portfolio includes fictional demonstrations, not client projects:

- **Basic:** [Blackline Barber Co.](samples/barber/index.html) — one page.
- **Standard:** [Gather & Grain](samples/cafe/index.html) — three pages.
- **Premium:** [Northline Construction](samples/construction/index.html) — four pages.

The sample businesses, menus, pricing, opening hours and project concepts are fictional. The samples do not accept bookings or enquiries.

## Built with

- HTML
- CSS
- JavaScript

This is a static site with no build step. GitHub Actions deploys the repository root to GitHub Pages whenever changes are pushed to `main`. The deployment workflow is in `.github/workflows/deploy.yml`.

## Local preview

Open `index.html` in a browser, or serve this folder with a local static file server.

The samples can also be opened from their individual `index.html` files. Google Fonts and the stock photographs require an internet connection; the layouts use fallback fonts and background colours if those resources are unavailable.

## Image credits

The sample sites and their screenshot previews use photographs from Unsplash under the [Unsplash License](https://unsplash.com/license):

- Barber: [barber cutting a customer's beard](https://unsplash.com/photos/grayscale-photography-of-person-holding-scissor-clipping-mans-beard-fE42nRlBcG8).
- Café: [cozy coffee shop interior](https://unsplash.com/photos/cozy-coffee-shop-interior-with-plants-and-seating-YzCnnBY3zAA) by Skyler Smith.
- Construction: [construction site with orange crane](https://unsplash.com/photos/construction-site-with-orange-crane-and-green-trees-yB8JyBR5CF8) by Alexis Neb.

The construction photograph illustrates the fictional concept; it is not a Northline project.

The portfolio previews in `assets/previews/` are screenshots of the sample home pages. Refresh them when those designs change.
