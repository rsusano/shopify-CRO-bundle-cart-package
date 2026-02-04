# Installation

Install the **Bundle Widget**, **Enhanced Add-to-Cart Button**, and **Cart Drawer** on any Shopify theme. This package is **add-on only**: it does not modify or replace your theme’s existing cart, forms, or app configurations. Theme- and app-friendly.

## 1. Copy files into your theme

Copy the contents of this repo into your theme root so paths match:

| Copy from this repo | To your theme |
|---------------------|----------------|
| `blocks/product-bundle-offers.liquid` | `blocks/` |
| `sections/cart-drawer.liquid` | `sections/` |
| `assets/bundle-offers-v2.js` | `assets/` |
| `assets/enhanced-add-to-cart.js` | `assets/` |
| `assets/cart-drawer-standalone.js` | `assets/` |
| `assets/section-cart-drawer.css` | `assets/` |
| `assets/cart-drawer-app-bridge.js` | `assets/` |
| `snippets/add-to-cart-button-enhanced.liquid` | `snippets/` |
| `snippets/bundle-cart-adapter.liquid` | `snippets/` (optional) |
| `snippets/cart-drawer-items.liquid` | `snippets/` |
| `snippets/cart-drawer-summary.liquid` | `snippets/` |

## 2. Add the Cart Drawer to your layout

In your theme layout (e.g. `layout/theme.liquid`), before `</body>` add:

```liquid
{% section 'cart-drawer' %}
<script src="{{ 'cart-drawer-app-bridge.js' | asset_url }}" defer></script>
</body>
```

The app bridge makes the drawer open after **any** add-to-cart (theme or app) without changing app settings. Omit the script line if you prefer to open the drawer only via your cart icon or custom events.

## 3. Add a cart opener (header / icon)

Add a button or link that opens the drawer. It listens for the `cart-drawer:open` event:

```liquid
<button type="button" aria-label="Open cart" onclick="document.dispatchEvent(new CustomEvent('cart-drawer:open'))">
  Cart ({{ cart.item_count }})
</button>
```

Or use your theme’s existing cart icon and have it dispatch `cart-drawer:open` on click (see [App integration](app-integration.md)).

## 4. Add the Bundle Offers block to your product template

1. In the theme editor go to **Product page** (or the template that shows the product).
2. In the section that contains the product form, click **Add block** and choose **Bundle Offers**.
3. Configure bundle tiers, pricing, free gifts, and badges in the block settings.

The bundle block only appears where you add it. It does not change other product sections or apps.

## 5. Add-to-cart button (bundle + enhanced price)

- **Minimum:** Ensure the product form has an **Add to cart** button (e.g. `name="add"` or `type="submit"`). The bundle script will intercept the form and add the selected quantity (and free gifts) to cart. The cart drawer will open after add (if you use the app bridge or the bundle’s `bundle:cart-added` event).
- **Optional – dynamic price on button:** To show the **selected bundle price** on the button, use the enhanced snippet in your product form:

```liquid
{% render 'add-to-cart-button-enhanced',
  can_add_to_cart: product.selected_or_first_available_variant.available,
  add_to_cart_text: 'Add to cart',
  product: product,
  show_price: true,
  show_compare_price: true,
  display_price: product.selected_or_first_available_variant.price,
  display_compare_price: product.selected_or_first_available_variant.compare_at_price
%}
```

Adjust parameters to match your theme’s product object and styling.

## 6. Optional: Cart display adapter (theme cart heading / count)

If you want the drawer script to update your theme’s cart heading or cart icon count when the cart changes, include the adapter once (e.g. in `layout/theme.liquid` or your cart drawer section):

```liquid
{% render 'bundle-cart-adapter' %}
```

If you don’t include it, the drawer still works and only uses events; no DOM updates are made to your theme’s header.

## Does this affect my existing theme or apps?

- **No.** The package only **adds** files and one section to the layout. It does not replace your theme’s cart or forms unless you choose to use the enhanced button snippet.
- **Apps:** Existing apps (bundle, subscription, etc.) keep working. The cart drawer opens when **any** add-to-cart succeeds (theme or app) if you use `cart-drawer-app-bridge.js`. No app configuration changes are required.
- **Theme settings:** Your theme’s existing settings and configurations are unchanged. Bundle and cart drawer options are only in the block/section settings you add.

For events and app integration details, see [App integration](app-integration.md).
