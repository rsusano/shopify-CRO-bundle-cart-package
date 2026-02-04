# Shopify CRO Package: Bundle Widget + Enhanced Add-to-Cart + Cart Drawer

One package for **bundle offers with dynamic pricing**, an **enhanced add-to-cart button**, and a **cart drawer**. Easy to install on any client theme. **Theme- and app-friendly** – does not affect existing apps or store configuration.

[![Shopify Compatible](https://img.shields.io/badge/Shopify-Compatible-96bf48?logo=shopify&logoColor=white&labelColor=414042)](https://www.shopify.com) [![Liquid Template](https://img.shields.io/badge/Liquid-Template-96bf48?labelColor=414042)](https://shopify.dev/docs/api/liquid) [![JavaScript ES6+](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black&labelColor=414042)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## What’s included

| Component | Description |
|-----------|-------------|
| **Bundle Offers block** | Multi-tier bundle (e.g. Buy 1, Buy 2 Get 1 Free) with dynamic pricing, free gifts, badges. Add only to product sections where you want it. |
| **Enhanced add-to-cart button** | Optional snippet that shows the **selected bundle price** on the button and updates when the customer changes tier. |
| **Cart drawer** | Slide-out cart that opens from a cart icon and after add-to-cart (theme or app). Uses native `<dialog>`; no theme-specific dependencies. |
| **Optional app bridge** | One script so the drawer opens after **any** add-to-cart (theme or any app) with no per-app configuration. |

---

## Easy install on any client theme

- **Copy** this repo’s `blocks/`, `sections/`, `assets/`, and `snippets/` into the theme.
- **Add** one section to the layout (`{% section 'cart-drawer' %}`) and one optional script for app compatibility.
- **Add** the Bundle Offers block only where you want it (e.g. product template).
- **Add** a cart icon that opens the drawer (one event: `cart-drawer:open`).

No changes to existing theme logic or app settings. Works with any Online Store 2.0 theme.

---

## Theme- and app-friendly

- **Does not affect existing apps** – Kaching, Recharge, or other bundle/subscription apps keep working. No app reconfiguration.
- **Does not replace theme cart** – Adds a drawer that opens via events; your theme’s cart link and behavior stay as you have them.
- **Add-on only** – Only adds files and one section; does not modify existing forms or checkout flow unless you choose to use the enhanced button snippet.
- **Works with any add-to-cart** – Theme forms, bundle block, or any app: the optional app bridge opens the drawer after any successful add-to-cart.

---

## 📦 Repo structure

```
shopify-CRO-bundle-cart-package/
├── blocks/
│   └── product-bundle-offers.liquid    # Bundle block (tiers, pricing, free gifts, badges)
├── sections/
│   └── cart-drawer.liquid              # Cart drawer section
├── assets/
│   ├── bundle-offers-v2.js            # Bundle logic + add-to-cart (cart-agnostic)
│   ├── enhanced-add-to-cart.js        # Dynamic price on add-to-cart button
│   ├── cart-drawer-standalone.js      # Drawer open/close + section refresh
│   ├── cart-drawer-app-bridge.js      # Optional: open drawer after any fetch add-to-cart
│   └── section-cart-drawer.css       # Cart drawer styles
├── snippets/
│   ├── add-to-cart-button-enhanced.liquid  # Optional: button with dynamic bundle price
│   ├── bundle-cart-adapter.liquid          # Optional: theme cart heading/count updates
│   ├── cart-drawer-items.liquid            # Drawer line items
│   └── cart-drawer-summary.liquid          # Drawer subtotal + checkout
├── docs/
│   ├── installation.md
│   └── app-integration.md
├── README.md
├── GETTING_STARTED.md
├── START_HERE.md
├── CHANGELOG.md
└── LICENSE
```

---

## 🚀 Quick start

1. Copy `blocks/`, `sections/`, `assets/`, and `snippets/` into the theme root.
2. In the layout, before `</body>`: `{% section 'cart-drawer' %}` and optionally load `cart-drawer-app-bridge.js`.
3. Add a cart icon that dispatches `cart-drawer:open` (see [Installation](docs/installation.md)).
4. In the theme editor, add the **Bundle Offers** block to the product section and configure tiers.
5. Ensure the product form has an Add to cart button (or use the enhanced snippet for dynamic price).

Full steps: [GETTING_STARTED.md](GETTING_STARTED.md) · [docs/installation.md](docs/installation.md)

---

## 🧩 Architecture flow

```mermaid
flowchart TD
    A[Customer on product page] --> B{Has Bundle Offers block?}
    B -->|No| C[Standard product + Add to cart]
    B -->|Yes| D[Bundle block + optional enhanced button]
    D --> E[Customer selects tier]
    E --> F[Price updates on block and button]
    F --> G[Customer clicks Add to cart]
    G --> H[Bundle or theme adds to cart]
    H --> I[cart-drawer:open / bundle:cart-added / app bridge]
    I --> J[Cart drawer opens and refreshes]
    J --> K[Customer sees cart; can checkout]
    C --> H
```

**Summary:** The bundle block (and optional enhanced button) only appear where you add them. Add-to-cart can come from the bundle, theme, or any app. The drawer opens when the cart icon is clicked or when an add-to-cart succeeds (via app bridge or events). No changes to existing theme or app configuration.

---

## Compatibility

| Scenario | Result |
|----------|--------|
| **Any theme** | Copy files, add section and block; works on any Online Store 2.0 theme. |
| **Existing bundle / subscription apps** | Unchanged. Optional app bridge opens this drawer after their add-to-cart. |
| **Theme add-to-cart** | Works as before; drawer opens after add if app bridge is used or you dispatch the event. |
| **No bundle on a product** | Product behaves as normal; only products with the Bundle block show bundle options. |

---

## Docs

- [Installation](docs/installation.md) – Copy files, layout, block, cart icon, optional snippet and bridge.
- [App integration](docs/app-integration.md) – Events, app-friendly behavior, no impact on existing config.

---

## 📄 License

MIT. See [LICENSE](LICENSE). Free for personal and commercial use.

---

## 💬 Support

- **Docs:** [GETTING_STARTED.md](GETTING_STARTED.md), [docs/](docs/)
- **Contact:** rsusano123s@gmail.com

---

**Theme- and app-friendly** – Easy install; no impact on existing apps or store configuration.  
⭐ Star this repo if you find it helpful.
