---
title: Product pages
nav_order: 6
---

# Product pages

A product page has three sections: **Product** (the media and everything needed to buy),
**Technical specs** and **Product recommendations**. In the theme editor, open a product from the
page selector at the top to edit them.

## Product section
The product section has the media gallery and, beside it on large screens or under it on phones
and tablets, a column of blocks. Add, remove and reorder blocks in the sidebar:

| Block | What it shows |
| --- | --- |
| **Product title** | The product's title. |
| **Price** | The price, the compare-at price struck through when the product is on sale, the [unit price](#unit-prices) and, when your prices include tax, a *Taxes included.* note. |
| **Description** | The product description from your admin. |
| **Buy buttons** | Variant options, quantity, **Add to cart**, dynamic checkout buttons, Shop Pay Installments and [pickup availability](#local-pickup). |
| **Stock status** | *Only 3 left* or *Out of stock* for the chosen variant. Not in the template at first: add it to use it. See [Stock status](#stock-status). |
| **Collapsible row** | A heading that opens to show text or a page's content: shipping, returns, warranty, care. |
| **Text** | A line of text. **Text style** makes it a **Title**, **Subtitle** or **Normal text**, and **Alignment** sets its side. |
| **Custom Liquid** | Code from an app's instructions. |
| **Apps** | Blocks from your apps, such as reviews or subscriptions. |

The section's **Length** and **Width** settings draw [dimension lines](#dimension-lines) around
the media.

### Media gallery
The gallery shows one item at a time on a large stage, with thumbnails below it when the product
has more than one. It shows images, videos (uploaded or from YouTube and Vimeo) and 3D models.

- **Variant images.** When a customer chooses a variant, the stage shows that variant's image.
  Assign an image to each variant in the product's **Variants** section in your admin.
- **Videos and 3D models** show their preview image with a play or **View in 3D** button. The
  player or 3D viewer loads only when the customer presses it, so the page stays fast.
- **Alt text.** Write alt text for each image in the product's **Media** section (click the image,
  then **Add alt text**). Screen readers read it, and search engines use it.

Product images look best as PNGs with a transparent background, or on a plain background close to
your theme's background color, so the product sits on the stage without a visible box.

### 3D models and AR
Add a 3D model to a product in its **Media** section, like an image. Shopify accepts GLB and USDZ
files and creates the other format, so the model works on Android and iPhone.

- On the stage, customers press **View in 3D**, then drag to turn the model and pinch or scroll to
  zoom.
- On phones that support augmented reality, a **View in your space** button, shown while the model
  is on the stage, places it in the customer's room at its real size. Model your product in meters (the GLB standard) so it
  appears at the right size.
- Keep model files small (Shopify recommends about 4 MB for GLB files) so they load quickly on
  phones.
- Shopify doesn't let you assign a 3D model to a variant; models show for every variant.

### Variant options and color swatches
Each option (Color, Switch type, Size…) shows its values as buttons, with the chosen value written
next to the option name.

To show colors as swatches:
1. In the product's **Category** field in your admin, choose the category that fits the product.
   Most categories come with a **Color** metafield.
2. In **Variants**, connect the **Color** option to that category metafield. Its values become
   color entries you can edit once and reuse across products.
3. Each entry has a color, or an image for patterns. The theme shows it as a dot beside the value's
   name, on the product page and in filters.

### Buy buttons
| Setting | What it does |
| --- | --- |
| **Show dynamic checkout buttons** | Adds Shopify's express checkout buttons (Shop Pay, Apple Pay, Google Pay, PayPal and others, depending on your payment settings) under **Add to cart**. While it shows, the express button is the filled one and **Add to cart** is outlined, so the page has one main button. |

**Add to cart** opens the [cart drawer](cart.md) with the new item. When the chosen variant is sold
out, the button says *Sold out* and can't be pressed.

**Shop Pay Installments** shows a line with the installment amount at the top of the buy buttons,
and above the **Checkout** button in the cart drawer and on the cart page, when your store uses
Shopify Payments with Shop Pay Installments and the product is eligible. Shopify decides when it
appears; there's nothing to set in the theme.

### Stock status
| Setting | What it does |
| --- | --- |
| **Low stock threshold** | From 1 to 20 (5 at first). *Only 3 left* appears when the variant's inventory is tracked, it's at or below this number, and the variant doesn't keep selling when out of stock. |
| **Say when a variant is out of stock** | Shows *Out of stock* for sold-out variants. |

The status always reflects your real inventory: the theme never shows invented scarcity.

When some variant of the product has a message, the block keeps its line for every variant (empty when the chosen one has nothing to say), so the page doesn't move as shoppers switch variants. When no variant has one, it takes no space.

## Technical specs
The **Technical specs** section shows a product's specs as groups that open and close, such as
*Sensor*, *Connectivity* and *Build*. Each value comes from a product metafield, so you set up the
groups once and every product shows its own values.

| Setting | What it does |
| --- | --- |
| **Eyebrow** | Optional short line above the heading. |
| **Heading** | Defaults to *Technical specs*. |

Each **Spec group** block has a **Title** and **Open by default**, and holds **Spec row** blocks.
Each **Spec row** has a **Spec name** (for example *Polling rate*) and a **Spec value**.

Rows without a value are hidden, groups without any value are hidden, and the section is hidden
when the product has no specs at all. The theme editor still shows empty rows, with a note, so you
can connect them.

### Set up your specs
1. **Create a metafield for each spec.** In your admin, go to **Settings > Metafields and
   metaobjects > Products** (called **Settings > Custom data** in some admins) and click **Add
   definition**. Give it a name, such as *Polling rate*, choose the type **Single line text**, and
   save. Repeat for every spec you want to show.
2. **Fill in the values.** On each product's page in your admin, the metafields appear near the
   bottom. Type the value as customers should read it, with its unit: *8,000 Hz*, *58 g*,
   *26,000 DPI*.
3. **Connect the rows.** In the theme editor, open a product and select a **Spec row**. Next to
   **Spec value**, click the **Connect dynamic source** icon and choose the metafield.
4. **Arrange the groups.** Rename the groups, add rows and groups, and drag them into order.

### A template for each kind of product
If you sell mice and keyboards, they need different specs. Make a product template for each kind:

1. In the theme editor, open the page selector, choose **Products**, then **Create template**.
   Name it, for example *keyboard*, and base it on the default product template.
2. Change that template's spec groups and rows: for a keyboard, *Switches*, *Layout*, *Keycaps*.
3. In your admin, open each keyboard and set **Theme template** to *keyboard*.

## Dimension lines
The product section's **Length** and **Width** settings draw measuring lines around the media: the
width above it and the length beside it. Connect each to a product metafield (a **Single line
text** metafield with values such as *125 mm*), the same way as the spec rows. Products without
values show no lines.

Dimension lines suit products photographed from above, where the image's edges match the product's
length and width, such as mice and mousepads. For products shot at an angle, leave them empty in
that product template.

## Local pickup
When at least one of your locations offers local pickup, the buy buttons show whether the chosen
variant can be picked up at the nearest location. When it can, or when you have more than one
pickup location, a link opens a list of every pickup location with its status, pickup time,
address and phone.

Turn pickup on in **Settings > Shipping and delivery > Local pickup**, for each location, and
stock the variant at that location. Gift cards don't show pickup.

## Subscriptions
To sell subscriptions, install a subscription app such as Shopify Subscriptions and create a plan
for the products. Then add the app's block to the product template: in the theme editor, select
the product section, click **Add block**, and choose the app's block under **Apps**. Place it
above the buy buttons. The cart shows the plan's name on each subscription item.

## Gift cards
Create gift card products in **Products > Gift cards**. On a gift card's product page, customers
can tick *Send as a gift to someone* and enter the recipient's email, name, a message of up to 200
characters and the day to send it. While that box is ticked, the express checkout buttons are
hidden and the gift goes through **Add to cart**. See [Gift card page](blog-and-pages.md#gift-card-page) for the
page the recipient opens.

## Unit prices
For products sold by measure (for example 250 ml of cleaner), set the unit price in the variant's
pricing in your admin. The theme shows it, such as *$2.50/100 ml*, under the price on the product
page and in product cards, the cart and the cart drawer.

## Product recommendations
| Setting | What it does |
| --- | --- |
| **Heading** | Defaults to *You may also like*. |
| **Recommendations** | **Related products** are picked by Shopify from sales and product data. **Complementary products** are the ones you choose for each product in the Search & Discovery app. |
| **Products to show** | From 2 to 8. |
