# Karyn Murphy website concept

A static mockup of a simpler karynmurphy.com. Every button leads to booking a 30-minute call, or to calling or texting her.

## Pages

- `index.html` – homepage
- `selling.html` – how selling with Karyn works
- `buying.html` – how buying with Karyn works
- `investing.html` – how she works with investors
- `about.html` – her story, how she works, and a short book section
- `mokena.html` – town guide template, built from her current Mokena guide; copy it for the other 10 towns

## Other files

- `styles.css` – all styling (font: Libre Franklin from Google Fonts; colors: the Shades of Taupe palette, set at the top of the file)
- `script.js` – sticky header shadow, hamburger menu on phones
- `images/favicon.svg` – browser tab icon
- `images/headshot-placeholder.svg` – shown if her photo can't load

## Photos

Home photos come from Unsplash and are free under the Unsplash License. They load from Unsplash's image server, and each one carries a small photographer credit. To host them in this repo instead, download each one from its Unsplash page into `images/` and change the image address.

## Deploy

Vercel deploys from the `main` branch. Framework preset: **Other**, no build command, no output directory.

## Before showing Karyn

- **Photo:** the pages load the image from her current site. To use a new headshot, save it as `images/karyn.jpg` and change the image address in each page.
- **Placeholders** (marked on the page): the client reviews. Hide that section until she has real reviews.
- **Links to her current site:** the other 10 town guides, seller guides, buyer guides, investor calculators, community guides, common questions and the book page.
- **Links set to `#`:** client login and privacy policy.
- Remove the "Concept mockup" banner at the top of each page when it goes live.
