=== HDWebmobile Product Options & Add-ons ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: product options, product add-ons, extra options, gift wrap, engraving
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.3
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add paid text, dropdown and checkbox options to products, such as engraving, gift wrap or size upgrades, with flat prices checked on the server.

== Description ==

HDWebmobile Product Options & Add-ons lets you add paid customization options to any simple product: a text field for engraving, a dropdown for a size or material upgrade, or a checkbox for gift wrap. Each option can add a flat amount to the price, and shoppers see a live running total as they make their selections — before they even click Add to Cart.

= Key Features =
* Text, dropdown, and checkbox product options, each with an optional flat price adjustment
* A live price preview updates on the product page as customers fill in options, before adding to cart
* Works correctly everywhere in WooCommerce: the product page, cart, Mini-Cart, Checkout (classic and block-based), the order confirmation page, order emails, and the admin Edit Order screen -- all using WooCommerce's own standard cart/order mechanisms, not a separate parallel system
* Required options are enforced on the server, not just with a browser-side `required` attribute -- a request that skips a required option is rejected before it reaches the cart
* Every submitted option value is re-validated against the product's own current configuration before any price is applied, so a tampered request can't fabricate a discount or a fake option
* No formula evaluation of any kind -- every price is a flat, merchant-entered amount

= Technical & Security Highlights =
* **Simple, predictable prices.** Each option has a flat price you enter. Prices are looked up from the product whenever something is added to the cart, and there is no formula language.
* **Calculated on your server.** Nothing the shopper sends can change an option's price.
* **Block and classic Checkout.** Selected options and their prices show in the cart, Mini-Cart, block-based and classic Checkout, order emails and the order screen.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Simple products only -- variable, grouped, and external products aren't supported in this version
* Flat-amount pricing only -- there's no percentage-of-price option and no pricing formulas; this is a deliberate security boundary as well as a simplicity one (see Description)
* No conditional logic between options (e.g. showing one option only when another has a specific value)
* Options are configured per product -- there's no shared, reusable option set applied across multiple products in this version

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-product-options-add-ons/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-product-options-add-ons/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-product-options-add-ons` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit a simple product, open the new "Options & Add-ons" tab under Product Data, and add your options.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Selected options and their prices show in the cart, Mini-Cart, block-based and classic Checkout, order emails and the order screen.

= Will it work with my theme? =
The options form is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Open a simple product for editing =
Go to **Products** and open any *simple* product (the tab only appears for simple products in this version).

= 2. Add your options =
Click the new **Options & Add-ons** tab under Product Data (Screenshot 1). Click **+ Add Option** for each option you want: give it a label, choose Text field, Dropdown, or Checkbox, optionally mark it required, and set a price adjustment. For a Dropdown, click **+ Add Choice** to add each choice with its own price. Click **Update** to save.

= 3. What shoppers see =
On the product page, your options appear above the Add to Cart button (Screenshot 2), each showing its price adjustment. As shoppers fill them in, a live "Total with options" preview updates automatically.

= 4. Cart, Checkout, and orders =
The chosen options and their price adjustments show on the cart, Mini-Cart, and Checkout (Screenshot 3), on the order confirmation page and order emails, and on the admin Edit Order screen (Screenshot 4) -- all automatically, using WooCommerce's own standard display mechanisms.

== Screenshots ==

1. The "Options & Add-ons" tab in Product Data, adding text, dropdown, and checkbox options.
2. The options on a real product page, with the live price preview.
3. The selected options shown on Cart/Checkout with their price adjustments.
4. The selected options shown on the admin Edit Order screen.

== Changelog ==

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: text/dropdown/checkbox product options with flat price adjustments, live price preview, server-side required-option enforcement, server-side re-validation of every submitted option against the product's current configuration.
