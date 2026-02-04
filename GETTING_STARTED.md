# Getting Started – Bundle + Enhanced Button + Cart Drawer

One package: **bundle widget** (dynamic price), **enhanced add-to-cart button**, and **cart drawer**. Easy to install on any client theme; does not affect existing apps or theme configuration.

## 1. Copy files

Copy this repo’s `blocks/`, `sections/`, `assets/`, and `snippets/` into your theme root (same folder names).

## 2. Add cart drawer to layout

In `layout/theme.liquid` (or your main layout), before `</body>`:

```liquid
{% section 'cart-drawer' %}
<script src="{{ 'cart-drawer-app-bridge.js' | asset_url }}" defer></script>
</body>
```

(Omit the script line if you don’t want the drawer to open automatically after every add-to-cart.)

## 3. Add cart icon

Add a button or link that opens the drawer, e.g.:

```liquid
<button type="button" onclick="document.dispatchEvent(new CustomEvent('cart-drawer:open'))">
  Cart ({{ cart.item_count }})
</button>
```

## 4. Add Bundle Offers block

In the theme editor: **Product page** → product section → **Add block** → **Bundle Offers**. Configure tiers, pricing, free gifts, and badges.

## 5. Add-to-cart

Keep your product form’s Add to cart button. The bundle script will intercept the form when the block is present. For a button that shows the **dynamic bundle price**, use the `add-to-cart-button-enhanced` snippet (see [Installation](docs/installation.md)).

## Next steps

- [Full installation](docs/installation.md)
- [App integration](docs/app-integration.md)
- [README](README.md)
