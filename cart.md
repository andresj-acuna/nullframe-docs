---
title: Cart
nav_order: 8
---

# Cart

Reticle has a cart drawer, which opens over the page, and a cart page at `/cart`.

## Cart drawer
The drawer opens when a customer adds a product to the cart or clicks the cart icon in the header.
After **Add to cart** it opens right away and its items appear as soon as the cart is updated. If
the product can't be added (for example, there's no more stock), the drawer closes and the reason
shows under the button.
It lists each item with its image, variant, subscription plan, gift card recipient and unit price,
with buttons to change the quantity or remove it. Under the items are the discounts, the subtotal,
a note about taxes and shipping, and the **Checkout** button.

Changes save right away, without reloading the page. The drawer has no settings.

## Cart page
The cart page shows the same items in more room, plus the order note and the express checkout
buttons (Shop Pay, Apple Pay and others, depending on your payment settings). Customers change
quantities or the note and press **Update cart**; **Checkout** saves them too.

| Setting | What it does |
| --- | --- |
| **Show order note** | A text field for instructions, such as a gift message or a delivery note. You see the note on the order in your admin. |

## Discounts
Automatic discounts, and discount codes applied through a discount link, show in the cart:

- **Discounts on an item** (for example 15% off mousepads) show on that item: the original price
  struck through, the new price, and the discount's name with the amount saved.
- **Discounts on the order** (for example $10 off orders over $150) show by name with the totals, above the
  total.

Customers enter discount codes at checkout. Create discounts in **Discounts** in your admin.

## Taxes and shipping note
Under the subtotal the cart says *Taxes and shipping are calculated at checkout.*, or *Taxes
included. Shipping is calculated at checkout.* when your prices include tax. Change whether prices
include tax in **Settings > Taxes and duties**.
