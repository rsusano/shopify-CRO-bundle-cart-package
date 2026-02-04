# App & theme integration

This package is **theme- and app-friendly**. It does not replace or override your theme’s cart or existing apps. It only **listens for events** and **adds** a cart drawer and bundle block where you install them.

## Safe for existing setups

- **Existing apps** (Kaching, Recharge, other bundle or subscription apps) continue to work. No app settings or code need to change.
- **Existing theme cart / checkout** are not modified. The package adds a **second** cart drawer that opens via events; your theme’s native cart link or behavior stays as is unless you change it.
- **Existing configurations** (discounts, shipping, etc.) are unaffected. The bundle block and cart drawer use standard Shopify cart and section APIs.

## How the cart drawer opens

The cart drawer opens when one of these happens:

1. **Customer clicks your cart icon** – Your icon dispatches `cart-drawer:open` (see [Installation](installation.md)).
2. **Any add-to-cart (theme or app)** – If you include `cart-drawer-app-bridge.js`, it listens for successful `fetch` requests to `/cart/add` or `/cart/add.js` and then dispatches `cart-drawer:open`. So add-to-cart from your theme, the bundle block, or **any app** (bundle, subscription, etc.) that uses fetch will open the drawer with no per-app code.
3. **Bundle block add-to-cart** – The bundle widget dispatches `bundle:cart-added`. The cart drawer listens for it and opens and refreshes. No extra step if both are installed.
4. **Custom** – Any script can dispatch `cart-drawer:open` or `cart:update` (see below).

## Events the drawer listens for

| Event | When to use | Effect |
|-------|-------------|--------|
| **`cart-drawer:open`** | Open drawer (e.g. cart icon click, or after add-to-cart) | Opens the drawer and refreshes content. |
| **`cart:update`** | Cart was updated and you have section HTML | Refreshes drawer content; optionally open as well. |
| **`bundle:cart-added`** | Fired by the bundle widget after add-to-cart | Opens the drawer and refreshes from payload if present. |
| **`cart-drawer:loaded`** | Fired by the drawer when refresh is done | Use to update cart icon count. |

## Optional: open drawer from your theme after add-to-cart

If you are **not** using `cart-drawer-app-bridge.js` and your theme adds to cart via fetch:

```javascript
fetch('/cart/add.js', { method: 'POST', ... })
  .then(function () {
    document.dispatchEvent(new CustomEvent('cart-drawer:open'));
  });
```

## Optional: open drawer from an app

If an app adds to cart and you want the drawer to open:

- **Easiest:** Use `cart-drawer-app-bridge.js` in the layout. Any app that uses fetch to add to cart will trigger the drawer with no app changes.
- **Or:** Have the app (or a small script) dispatch `cart-drawer:open` after a successful add-to-cart.

## Summary

- **Theme- and app-friendly:** Add-on only; does not affect existing theme or app configuration.
- **Cart drawer** opens via cart icon and/or after any add-to-cart when using the optional app bridge or events.
- **Bundle widget** works with the drawer out of the box (dispatches `bundle:cart-added`).
- **Other apps** work without changes when you use the app bridge; otherwise they can dispatch `cart-drawer:open` after add-to-cart.
