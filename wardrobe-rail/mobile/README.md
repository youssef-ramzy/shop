# Mobile Store Prototype

A mobile-first interactive storefront concept for a general local clothing shop.

## Run locally

From the repository root:

```bash
python -m http.server 8000
```

Open:

```
http://localhost:8000/wardrobe-rail/mobile/
```

No build step or package installation is required. The prototype uses the existing product images in `wardrobe-rail/images/`.

## Included interactions

- Mobile storefront home with categories and a simplified interactive shop layout.
- Clothing rail using the existing front product images.
- Product detail sheet with front/side/back image switching, color and size selection.
- Category filtering and a working demo cart.

## Prototype notes

This is a front-end concept using sample product names, prices and options. It does not connect to a backend, inventory, payments or a merchant dashboard. Product images are reused from the existing `wardrobe-rail/images` directory. The original desktop rail files have been left unchanged.


> Before using the bundled garment images in a public or commercial release, verify that you have the right to redistribute them. The original desktop prototype files contain their own copyright notice.
