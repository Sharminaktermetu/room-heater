# Product Landing Page Template

A simple, reusable product showcase page. The layout and styling stay the same;
change the product data and images to create a page for another product.

## Customize the page

1. Replace the sample image in `public/images/` with your product image.
2. Edit `lib/product.config.js`. Update the brand, product name, description,
   image path, and any optional content.
3. Run `npm run dev` to preview the page.

The page reads all product content from `lib/product.config.js`:

- `productName`, `description`, `image`, and `imageAlt` set the main product.
- `price` is the numeric unit price in taka.
- `highlights` adds short points beside the product description.
- `gallery`, `features`, `trustPoints`, and `faq` add optional sections.
  Leave an array empty to hide its section.
- Gallery image paths should point to files inside `public/`, for example
  `/images/product-detail.jpg`.

The order form sends a demo request to `/api/orders`. The local demo API validates
the request but does not save or forward any order. Connect that route to your
own backend before using the page to receive real orders.

## Run

```bash
npm install
npm run dev
```
