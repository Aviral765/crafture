# CRAFTURE

Handmade home goods, ceramics, textiles, wellness and accessories for everyday rituals. CRAFTURE is a small shop from Pune, and this repository is its storefront.

The site is three pages and one stylesheet, with sixteen product images. There is no build step and no backend — just files you can open or serve.

## Pages

- **index.html** — the homepage: a hero, a few featured products, a short note on how things are made, and contact details.
- **products.html** — the full catalogue, all sixteen items grouped into Home & Living, Kitchen, Textiles, Wellness and Accessories. Each product has an anchor, so you can link directly to it.
- **cart.html** — the cart and checkout page. It shows three sample items, quantity controls, an order summary, and a four-step form for details, address, payment (UPI, card, net banking or cash on delivery) and review.

## Run it

The simplest way is to open `index.html` in a browser.

If you want a proper local URL, serve the folder:

```sh
cd crafture
python3 -m http.server 8000
```

Then open <http://localhost:8000>. On Windows, `py -m http.server 8000` does the same.

There is nothing to install and nothing to build.

## What's in the folder

```text
crafture/
├── index.html
├── products.html
├── cart.html
├── style.css
└── images/
    └── products/      16 SVG product images
```

## Status

The storefront is finished as a front end: the layout is responsive, the catalogue is complete, and the checkout form covers the full journey. The cart and checkout are still prototypes, though. The quantity and remove buttons don't do anything yet, and the place-order button doesn't send the form anywhere. There is no database, no user accounts and no payment gateway, so no order is saved and no payment is taken.

The next step is a backend: a database for products and orders, a real payment integration for UPI and cards, and an admin panel for managing both.

## Notes

- Every product image is an original SVG made for this project.
- Prices are in Indian rupees.
- The address example in the checkout form uses a Pune landmark. The footer address, phone number and email are placeholders; replace them with real details before the site goes live.