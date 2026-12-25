# Collectible Display Store — WordPress + WooCommerce

A WooCommerce storefront for collectible display products and action figures, split into a custom **Astra child theme** (`actionfigures-child`) and a business-logic **plugin** (`collectors-display-core`). The plugin owns catalog and order behaviour so the theme stays a presentation layer.

## Repository layout

```
plugins/
  collectors-display-core/          # Business logic plugin (v0.1.2)
    collectors-display-core.php     # Bootstrap + module loading
    includes/
      class-cdc-taxonomies.php      # "Collectible Type" product taxonomy
      class-cdc-personalization.php # Per-product personalization fields + cart/order meta
      class-cdc-product-data.php    # Specs tab + demo disclaimer
      class-cdc-demo-importer.php   # Idempotent demo product importer (admin)
themes/
  actionfigures-child/              # Astra child theme
    functions.php                   # Theme setup, WooCommerce tweaks
    front-page.php / header.php / footer.php
    woocommerce/                    # Shop archive, product card, single product templates
    assets/cdc-theme.js
```

## What's inside

### Plugin — Collectors Display Core

- **Collectible types** — registers a `Collectible Type` taxonomy on WooCommerce products for catalog organisation.
- **Per-product personalization** — adds a personalization section to the WooCommerce product data panel (enable, required, label, placeholder). On the front end it validates the field server-side, stores it as cart item data, applies an optional fee, and saves it as order item meta (with internal meta hidden from display).
- **Product specs tab** — renders a specs tab on the single product page from product meta: dimensions, materials, what's included and care instructions; also prints a demo disclaimer under the short description.
- **Demo content importer** — idempotent importer with its own admin page under WooCommerce; re-importing skips products that already exist.

### Theme — Action Figures Child

- Astra child theme with custom front page, header and footer.
- WooCommerce template overrides: shop archive, product card (`content-product.php`) and single product (`content-single-product.php`).
- Shop toolbar adjustments (repositions result count and catalog ordering), price decimal formatting, AJAX cart fragments, font preconnect and accessibility/i18n fixes.

## Requirements

- WordPress 6.5+
- PHP 7.4+
- WooCommerce 9.0+ (declared tested up to 10.9)
- Astra parent theme (for the child theme)

## Setup

1. Copy `plugins/collectors-display-core` into `wp-content/plugins/` and activate **Collectors Display Core**.
2. Install the **Astra** parent theme, copy `themes/actionfigures-child` into `wp-content/themes/`, and activate **Action Figures Child**.
3. Configure WooCommerce (currency, shipping, pages) and import the demo catalog from the plugin's admin page under WooCommerce.
4. Assign **Collectible Types** and, where needed, enable personalization and specs meta on individual products.

## Status

Prototype / portfolio project (plugin v0.1.2). Not deployed to a public store.
