# Modern Trading Company (MTC) Website

Corporate website of Modern Trading Company, a national FMCG wholesale distributor headquartered in Jeddah, Saudi Arabia.

**Live site:** https://www.foodmoderntrading.com

## Overview

- Bilingual: English and Arabic, with full right-to-left layout
- Responsive on phones, tablets and desktops
- Searchable product catalogue and brand directory
- Enquiries by WhatsApp or email, with no server or database
- Plain HTML, CSS and JavaScript, with no build step or dependencies

## Project structure

```
.
├── index.html              Home
├── about.html              About the company
├── products.html           Product catalogue
├── brands.html             Brands and partnerships
├── network.html            Branches and distribution network
├── services.html           Services
├── news.html               Company news
├── contact.html            Contact details and enquiry forms
├── 404.html                Error page
│
├── assets/
│   ├── css/
│   │   └── style.css           All styles, with a table of contents
│   ├── js/
│   │   ├── main.js             Language switch, menu, search, forms, animation
│   │   ├── brands-data.js      Brand directory
│   │   └── products-data.js    Product catalogue (generated)
│   └── img/
│       ├── brands/             Brand logos
│       ├── categories/         Product category photos
│       ├── hero/               Homepage background artwork
│       ├── logo/               MTC logo files
│       ├── photos/             Page photography
│       └── products/           Product photos
│
├── docs/
│   ├── CONTENT-GUIDE.md        How to update text, products, brands and news
│   └── MTC-Company-Profile.pdf Company profile (linked from the site)
│
├── CNAME                   Custom domain
├── robots.txt              Search engine rules
└── sitemap.xml             Page list for search engines
```

HTML pages stay in the root folder because their location defines the public page address.

## Run locally

Open `index.html` in a browser, or start a local server from this folder:

```bash
ruby -run -e httpd . -p 8080
```

Then visit http://localhost:8080. Add `?lang=ar` to any address to open it in Arabic.

## Deployment

The site is hosted on GitHub Pages. Every commit to `main` is published automatically within a few minutes.

After changing `style.css` or a JavaScript file, update the version number in the page links (for example `style.css?v=20261228c`) so that browsers load the new file.

## Credits

Some product photos are from [Open Food Facts](https://world.openfoodfacts.org), [Open Beauty Facts](https://world.openbeautyfacts.org) and [Open Products Facts](https://world.openproductsfacts.org) contributors, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Brand names and logos belong to their respective owners.

© Modern Trading Company. All rights reserved.
