# Royal Dry Fruits

A responsive storefront and admin dashboard built as a dependency-free static web app. The demo uses browser local storage for its products, stock, wishlist, cart, coupon codes, customer profiles, and orders.

## Run locally

Open `index.html` in a browser. For a local web server, from this directory run:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`. No build step, package manager, API key, or admin password is needed for this demonstration.

## Explore the app

- Browse and filter the eight sample products, sort by price or rating, save favourites, and manage the shopping bag.
- Use `WELCOME10`, `ROYAL150`, or `GOODNESS5` on an eligible basket.
- Complete the demo checkout using UPI, card, or cash on delivery. Checkout validates the delivery information, adjusts product stock, creates a trackable order, and records the customer.
- Use the account icon to view order history; use an order's tracking link to see its progress.
- Open the admin dashboard using **The journal â†—** in the top navigation, or visit `/#admin`. Manage products, inventory, order status, customer records, coupons, sales analytics, and CSV exports.
- App data is held in the current browser's local storage. Each browser profile has its own demo data. Clear local storage to reset the demo to its original sample data.

## Deploy

### GitHub Pages

1. Push these files to the repository's `main` branch.
2. On GitHub, open **Settings â†’ Pages**.
3. Select **Deploy from a branch**, choose `main` and `/(root)`, then save.
4. Open the Pages URL shown in the settings. The project is static and needs no build command or environment variables.

### Netlify or Cloudflare Pages

Connect the repository and select the `main` branch. Set the publish directory to `.` and leave the build command empty. The deploy output is the repository root; no environment variables are required for the demo.

## Before accepting real customer orders

This repository starts as an empty, static GitHub repository, so this app is a frontend demonstration rather than a production commerce backend. Browser local storage does not synchronize between customers or devices, enforce authoritative stock, or securely protect admin actions. Checkout records an order locally; the UPI and card choices do not charge a payment method. Connect a secure server/database and an India-supported payment provider (such as Razorpay or Cashfree) before taking real payments. Verify provider webhooks server-side, store credentials only in server-side secrets, add authenticated admin/customer access, and configure shipping, tax, privacy, and order-notification policies for your business.

## External assets

Product and editorial photos load from Unsplash; Google Fonts provides DM Sans and Playfair Display. A live deployment therefore needs internet access for the hosted images and fonts. Product photo fallbacks use the image `alt` text if a hosted image is unavailable.

