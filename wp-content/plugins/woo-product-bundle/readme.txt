=== WPC Product Bundles for WooCommerce ===
Contributors: wpclever
Donate link: https://wpclever.net
Tags: woocommerce, wpc, bundle, bundles, kits
Tested up to: 7.1
Stable tag: 8.8.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

WPC Product Bundles is a plugin that helps you bundle a few products, offer them at a discount, and watch the sales go up!

== Description ==

**WPC Product Bundles for WooCommerce** is built for shop owners to create amazing deals that combine several products to put for sale together. This is such a powerful plugin for boosting sales of different product types and at the same time offering customers with some reasonable benefits. It’s a smart tool for enhancing cross-selling strategies on your online WooCommerce shop. It is also optimized for search engines, increases site ranking, and ensures a higher conversion rate.

= Live demo =

Visit our [live demo](https://demo.wpclever.net/woosb/ "live demo") here to see how this plugin works.

= Document =

Catch the live preview, bundle samples, and everything else in the super comprehensive [Online Documentation](https://doc.wpclever.net/woosb/) now.

= Basics to create a smart product bundle =

https://www.youtube.com/watch?v=_CULYbTT0k0

= Features =

- General: choose a universal displaying style of prices on your site
- Drag & drop to rearrange bundled product order
- Set a default quantity for each item in a bundle
- Customizable bundled items’ quantity
- Set discount by percentage or by numbers
- Set the min/max quantity for each item or the whole bundle
- Configure total limits: required min/max amount of the bundle total (NEW)
- Auto-calculated options for regular & sale prices
- Create virtual or downloadable product bundles
- Bundled products are inventory-managed just like standalone sales
- Enable/disable stock management at bundle level
- Product bundle details: configure the information display of bundled products, such as position, thumbnail, price, image, quantity, and short descriptions
- Bundles: change the position of bundle list (above/ below Add to Cart button, hide or open in a new tab)
- Add to Cart & Checkout button texts
- Advanced Search: adjust search product limit, search items by SKU, exact keyword, phrase search, and repeated products
- Add a **variable product** or a **specific variation** to a bundle ([Premium Version](https://wpclever.net/downloads/product-bundles/ "WPC Product Bundles"))

= Not what you needed? =

Please try other plugins from us:

- [WPC Composite Products](https://wordpress.org/plugins/wpc-composite-products/ "WPC Composite Products")
- [WPC Grouped Product](https://wordpress.org/plugins/wpc-grouped-product/ "WPC Grouped Product")
- [WPC Frequently Bought Together](https://wordpress.org/plugins/woo-bought-together/ "WPC Frequently Bought Together")
- [WPC Force Sells](https://wordpress.org/plugins/wpc-force-sells/ "WPC Force Sells")
- [WPC Linked Variation](https://wordpress.org/plugins/wpc-linked-variation/ "WPC Linked Variation")

== Installation ==

1. Please make sure that you installed WooCommerce
2. Go to plugins in your dashboard and select "Add New"
3. Search for "WPC Product Bundles," Install & Activate it
4. Now when you create/edit a product, you can choose a product type is "Smart Bundle," then add products as you want
5. Almost done! Click Save and see the result

== Changelog ==

= 8.8.1 =
* Fixed: Bundles restored from the cart session (e.g. persistent cart) or re-added via "Order again" are now validated against the current bundle configuration, outdated bundles are removed with a notice

= 8.8.0 =
* Added: Filters woosb_round_display_price, woosb_round_mode, woosb_discount_decimals & woosb_discount_round_mode to round prices and percentage discounts the same way in PHP and JS
* Fixed: Stored bundle price (_regular_price, _sale_price, _price) when prices are entered excluding tax but displayed including tax
* Fixed: Fixed discount amount is now applied on the displayed price when calculating the stored bundle sale price
* Fixed: Security issue - server-side validation of the bundled products could be bypassed (order_again parameter, custom request data)
* Fixed: Bundles with all quantities set to 0 could be added to the cart
* Fixed: Fractional quantities were accepted for optional bundled products
* Fixed: Incorrect "From" price of bundles with optional or variable products when using a percentage discount
* Fixed: Bundle removed from the cart when using WPML cart synchronization
* Fixed: Bundles were not sorted correctly by price (product lookup table was not updated when the bundle price changed)

= 8.7.9 =
* Fixed: Validation to prevent adding an empty bundle to the cart

= 8.7.8 =
* Fixed: Variations cache
* Fixed: Incorrect on-backorder status

= 8.7.7 =
* Fixed: Merge identical items in the cart

= 8.7.6 =
* Fixed: Missing bundled sub-products when using import/export

= 8.7.5 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.1 & Woo 11.2

= 8.7.4 =
* Fixed: Quantity updater for bundles

= 8.7.3 =
* Fixed: Security issue - bundle ids from request, cart session, and order item meta are now sanitized and rebuilt from whitelisted components only, preventing stored XSS.

= 8.7.2 =
* Fixed: Fatal out-of-memory error (infinite recursion) on pages rendering a bundle whose stored stock status differs from the computed one. get_stock_status(), get_backorders(), and get_stock_quantity() no longer call wc_update_product_stock_status() — which fires woocommerce_before_product_object_save and re-enters the getter — and instead write directly via update_post_meta() protected by a per-product re-entrancy guard. Resolves compatibility issue with WP Activity Log, Avada, and any third-party code that reads stock status inside a product-save hook.

= 8.7.1 =
* Fixed: Bundle price calculation when adding products to an order

= 8.7.0 =
* Updated: New UI for the Settings page
* Fixed: Edit link on the Cart page

= 8.6.8 =
* Fixed: Inventory issues regarding optional bundles

= 8.6.7 =
* Fixed: Vulnerability reported by lhking from Wordfence

= 8.6.6 =
* Fixed: Minor CSS/JS issues in the backend
* Updated: Compatible with WP 7.1 & Woo 11.1

= 8.6.5 =
* Updated: WPML compatibility

= 8.6.4 =
* Added: Filter hook 'woosb_stock_quantity_mode' physical/hard_limit

= 8.6.3 =
* Fixed: Incorrect stock status

= 8.6.2 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.0 & Woo 11.0

= 8.6.1 =
* Fixed: Stock quantity calculating for the bundle

= 8.6.0 =
* Fixed: Update the bundle price whenever there are price changes for individual products

= 8.5.9 =
* Fixed: Discount amount doesn't work with the default qty as zero

= 8.5.8 =
* Updated: Optimized the code
* Updated: Compatible with WP 7.0 & Woo 10.9

= 8.5.7 =
* Fixed: Search settings (SKU, exact, sentence)

= 8.5.6 =
* Fixed: Error on the Blocks class

= 8.5.5 =
* Added: Import/export selected products

= 8.5.4 =
* Fixed: Vulnerability reported by Jakub Herman

= 8.5.3 =
* Updated: Compatible with WPC Multi Currency
* Updated: Compatible with WPC Price by Quantity

= 8.5.2 =
* Updated: Optimized the code for better performance

= 8.5.1 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.9 & Woo 10.7

= 8.5.0 =
* Updated: Optimized the code for better performance

= 8.4.9 =
* Fixed: Minor CSS/JS issues in the backend
* Updated: Compatible with WP 6.9 & Woo 10.6

= 8.4.8 =
* Updated: Compatible with WPC Add Product to Order

= 8.4.7 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.9 & Woo 10.5

= 8.4.6 =
* Fixed: Security vulnerability reported by hhhai

= 8.4.5 =
* Fixed: Only show the edit link for optional bundles

= 8.4.4 =
* Added: Edit link for bundles on the cart page
* Updated: Optimized the code

= 8.4.3 =
* Fixed: Minor CSS/JS issues

= 8.4.2 =
* Updated: Optimized the code

= 8.4.1 =
* Updated: Compatible with WP 6.9 & Woo 10.3

= 8.4.0 =
* Fixed: Minor CSS/JS issues

= 8.3.9 =
* Updated: Optimized the code

= 8.3.8 =
* Added: Import/export settings
* Updated: Compatible with WP 6.8 & Woo 10.3

= 8.3.7 =
* Updated: Optimized the code

= 8.3.6 =
* Fixed: Minor CSS/JS issues in the backend

= 8.3.5 =
* Fixed: Missing heading/paragraph

= 8.3.4 =
* Fixed: Prevent an infinite loop when adding a bundle to itself
* Updated: Compatible with WP 6.8 & Woo 10.2

= 8.3.3 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.8 & Woo 10.1

= 8.3.2 =
* Fixed: Minor CSS/JS issues in the backend

= 8.3.1 =
* Fixed: Cart/Checkout Blocks

= 8.3.0 =
* Fixed: Minor CSS/JS issues in the backend

= 8.2.9 =
* Fixed: Minor CSS/JS issues in the backend
* Updated: Compatible with WP 6.8 & Woo 9.9

= 8.2.8 =
* Updated: Optimized the code
* Fixed: Minor CSS/JS issues

= 8.2.7 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.8 & Woo 9.8

= 8.2.6 =
* Fixed: Missing heading/paragraph

= 8.2.5 =
* Fixed: Strange product inserted into a bundle when adding to cart (Thanks to WP-Wartung24.de)

= 8.2.4 =
* Fixed: Hide bundled sub-products on WC Checkout Blocks

= 8.2.3 =
* Fixed: PHP error with non-exists products

= 8.2.2 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.7 & Woo 9.7

= 8.2.1 =
* Fixed: Minor CSS/JS issues

= 8.2.0 =
* Fixed: Compatible with WooCommerce's Cart Block

= 8.1.8 =
* Fixed: Minor CSS/JS issues
* Updated: Compatible with WP 6.7 & Woo 9.6

= 8.1.7 =
* Updated: Optimized the code

= 8.1.6 =
* Fixed: Minor CSS/JS issues
* Updated: Compatible with WP 6.7 & Woo 9.5

= 8.1.5 =
* Updated: Optimized the code

= 8.1.4 =
* Fixed: Stock status issue
* Updated: Compatible with WP 6.7 & Woo 9.4

= 8.1.3 =
* Fixed: Minor CSS/JS issues in the backend

= 8.1.2 =
* Updated: Optimized the code

= 8.1.1 =
* Updated: Optimized the code
* Updated: Compatible with WP 6.6 & Woo 9.3

= 8.1.0 =
* Fixed: Minor JS issue
* Updated: Compatible with WP 6.6 & Woo 9.1

= 8.0.9 =
* Fixed: Calculate total from regular prices

= 8.0.8 =
* Fixed: Stock quantity issue with variable product

= 8.0.7 =
* Fixed: Minor CSS/JS issues in the backend
* Fixed: Set bundle is out-of-stock when all sub-products are out-of-stock

= 8.0.6 =
* Fixed: Import & Export
* Updated: Compatible with WP 6.5 & Woo 8.9

= 8.0.5 =
* Updated: Optimized the code

= 8.0.4 =
* Updated: Compatible with WP 6.5 & Woo 8.8

= 8.0.3 =
* Fixed: Auto calculate price for the bundle

= 8.0.2 =
* Updated: Optimized the code

= 8.0.1 =
* Updated: Compatible with WP 6.4 & Woo 8.7

= 8.0.0 - BIG UPDATE =
* Updated: Enable/disable "Custom quantity" for each bundled sub-product
* Remember to clear the cache after updating this version!

= 7.3.9 =
* Fixed: Broken Access Control

= 7.3.8 =
* Fixed: Minor CSS/JS issues

= 7.3.7 =
* Updated: Optimized the code

= 7.3.6 =
* Updated: Compatible with WP 6.4 & Woo 8.5

= 7.3.5 =
* Fixed: Bundles or bundled text in order details

= 7.3.4 =
* Fixed: Minor CSS/JS issues in the backend

= 7.3.3 =
* Updated: Optimized the code

= 7.3.2 =
* Fixed: Minor vulnerability issue
* Updated: Optimized the code

= 7.3.1 =
* Fixed: Minor CSS/JS issues in the backend

= 7.3.0 =
* Updated: Optimized the code

= 7.2.9 =
* Updated: Compatible with WP 6.3 & Woo 8.0

= 7.2.8 =
* Updated: Optimized the code

= 7.2.7 =
* Added: Option "Exclude un-purchasable" for each bundle

= 7.2.6 =
* Added: Option to hide bundled products on the order details (order confirmation or emails)

= 7.2.5 =
* Updated: Optimized the code

= 7.2.4 =
* Updated: Optimized the code

= 7.2.3 =
* Fixed: Minor CSS/JS issues in the backend

= 7.2.2 =
* Updated: Optimized the code

= 7.2.1 =
* Updated: Compatible with WPC Variations Radio Buttons

= 7.2.0 =
* Added: Configure terms for variable product

= 7.1.3 =
* Fixed: Validation before adding the bundle to cart

= 7.1.2 =
* Updated: Optimized the code

= 7.1.1 =
* Fixed: Validation to prevent adding empty bundle to the cart

= 7.1.0 =
* Added: Grid layout

= 7.0.9 =
* Added: New option "Yes, but list bundled sub-product names under the main bundle in separate lines"

= 7.0.8 =
* Updated: Optimized the code

= 7.0.7 =
* Fixed: Minor CSS/JS issues in the backend

= 7.0.6 =
* Added: Filter hook 'woosb_use_sku'

= 7.0.5 =
* Updated: Optimized the code

= 7.0.4 =
* Added: Filter hook 'woosb_get_price_html_min_only', 'woosb_get_price_html_min_max', 'woosb_get_price_html_from_min', 'woosb_get_price_html'

= 7.0.3 =
* Fixed: Wrong price for variation products

= 7.0.2 =
* Fixed: Menu icon on some browsers

= 7.0.1 =
* Fixed: Doesn't get the bundles list
* Added: Option to hide image when searching product

= 7.0.0 =
* Updated: Change the way to store bundled products in a bundle
* Updated: Optimized the code
* Added: Insert heading/paragraph into bundled products list (Premium)

...

= 1.0.0 =
* Released