# Mage2Expert Cancel Order – Hyvä Compatibility

Makes [Mage2Expert Cancel Order](https://magentoexpert.co.in/extensions/cancel-order.html) work on stores
that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, admin settings, cancellation rules and emails. Its
storefront uses RequireJS, jQuery and the Magento_Ui modal, which Hyvä does not load, and it adds its
buttons to Luma-only layout blocks. This module adds Hyvä (Alpine.js + Tailwind CSS) versions of the
storefront parts. They post to the base module's own controllers.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Cancel Order](https://magentoexpert.co.in/extensions/cancel-order.html)
  (`mage2expert/module-cancel-order`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-cancel-order
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's Tailwind classes are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Cancel Order**:

- **Cancel Order** button on the customer's order view page, next to Reorder and Print Order
- Cancel button for each cancellable order in **My Orders** and the account dashboard's **Recent Orders**
  (an extra "Cancel" action column in Hyvä's order tables)
- Confirmation popup with the order number, your popup notice and an optional reason
- Guest cancellation: button on the Orders and Returns order view, the "Cancel Your Order" form on the
  Orders and Returns page, and the module's **Cancel Order Request** search and order pages
- "Cancel Order" navigation link: in the Hyvä header customer menu (top links setting) and in the
  footer (footer links setting), with the same logged-in / guest visibility rules
- No RequireJS, jQuery or `x-magento-init` output from the module on Hyvä pages, and works with Hyvä's
  Content Security Policy (strict CSP) mode

## How it works

The module registers with Hyvä's compatibility module fallback, so on Hyvä themes its templates replace the
base module's templates with the same path. Layout files use Hyvä's `hyva_` prefixed layout handles, so they
only apply to Hyvä themes: they place the buttons in Hyvä's `sales.order.buttons` block, in Hyvä's order
list extra actions, and in the header customer menu and footer. Luma themes keep using the base module
unchanged.

The footer link is added as its own column because Hyvä's default footer has no links list. Move or restyle
it in your theme if you prefer a different place.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
