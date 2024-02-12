=== Enterprise Shipping for Pitney Bowes ===
Contributors: rermis
Tags: woocommerce, shipping, live rates, pitney bowes, package, postage, ship
License: GPLv3 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html
Requires at least: 4.6
Tested up to: 6.4
Stable tag: 4.0.0

A streamlined US shipping solution for WooCommerce and Pitney Bowes.

== Description ==
A streamlined US shipping solution for WooCommerce and Pitney Bowes.

= Special Features =
* Print US domestic labels by USPS, PB, FedEx or UPS
* Display live customizable rates in cart
* Print labels directly from WooCommerce orders
* Compatible with WooCommerce Shipment Tracking
* Includes options for US address validation and special services like insurance
* Email delivery notifications, plus support for SMS
* Free Pitney Bowes account required (Registered business, physical address, business bank account and NDA required)


== Installation ==
1. Upload the plugin files to the `/wp-content/plugins/pb-shipping` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the \'Plugins\' screen in WordPress
3. Go to the WooCommerce > Settings page for setup
4. Visit the WooCommerce > Orders page to begin shipping orders


== Changelog ==
= 4.0.0 = * Redesigned setup interface. Expanded notification options. Optional default to origin behavior.
= 3.3.4 = * Shipping reports improvements.
= 3.3.3 = * Minor bug fixes. Compatibility with WC 8.5.
= 3.3.2 = * Shipping reports improvements. Bug fix: weight calculation.
= 3.3.0 = * Update for WC unit measure conversions. Compatibility with WC 8.4 and WC HPOS.
= 3.2.16 = * Updates to available methods in live rate setup.
= 3.2.15 = * Compatibility with WP 6.4, WC 8.2.
= 3.2.14 = * Bug fixes to live cart rate and cart caching. Improvements to packing weight est.
= 3.2.12 = * Add menu shortcut to WooCommerce submenu. Update readme.
= 3.2.11 = * Compatibility improvements with MySQL <8.0
= 3.2.9 = * Shipping method setup refinements. Add button for setup when no US-zoned method exists.
= 3.2.8 = * Compatibility with WC 8.0. Notify admin of shipping exceptions in transit. Do not update last ship_date on purchase of return label. Allow ship_date meta update from reports. Define USPS rate acronyms on rollover.
= 3.2.6 = * Compatibility with WC 7.8.
= 3.2.5 = * Bug fixes to tracking fetch inside reports. Improvements to queue color coding.
= 3.2.4 = * Improvements to delivery date support in queue.
= 3.2.3 = * Minor bug fixes to setup.
= 3.2.2 = * Formula support using cart live rate. Bug fixes to completed email formatting.
= 3.2.1 = * Induction zip caching. Minor bug fixes.
= 3.2.0 = * Introduced tracking notifications for reships. Bug fix for table prefix in ship queue.
= 3.1.22 = * Compatibility with WP 6.2, WC 7.6.
= 3.1.20 = * Bug fix for PHP strict mode.
= 3.1.19 = * Report improvements. Default to manifest. Improve search interface.
= 3.1.18 = * History search improvements and bug fixes to pagination. Fix potential bugs in sms process.
= 3.1.16 = * Improved label history reports. Added tracking number search.
= 3.1.15 = * Improved storage efficiency of address validation cache.
= 3.1.14 = * Potential fix for wp-db deprecation bug for WP<6.1.1.
= 3.1.12 = * Minor bug fixes.
= 3.1.11 = * Allow printing of packing slip without label purchase.
= 3.1.8 = * Differentiate between display of retail and contract rates. Skip retail display when lower rate avail for identical service.
= 3.1.5 = * Ship date logging, input and caching.
= 3.1.4 = * Minor updates. Optional variation view for queue. WC tested up to: 7.0.
= 3.1.3 = * Added packing slip note and optional logo url. Bug fix for duplicate meta. WC tested up to: 6.8.
= 3.1.1 = * Improved caching of options by association. Use customer selected method for predicative selections.
= 3.1.0 = * Compatibility with WP 6.0. Various bug fixes for cart rate quotes, queue, and reporting.
= 3.0.23 = * Compatibility with WC 6.5. Minor improvements to queue and dim logic.
= 3.0.22 = * Update to use shipping company field, instead of billing co, if specified. Compatibility with WC 6.3.
= 3.0.21 = * Compatibility with WP 5.9, WC 6.2.
= 3.0.19 = * WC tested up to: 6.1. Minor improvements to ship notifications.
= 3.0.17 = * Opt out endpoint. Minor bug fixes.
= 3.0.16 = * Bug fixes to sms delivery status. Minor improvements to queue.
= 3.0.14 = * Bug fixes to queue and product list.
= 3.0.11 = * 2021 Holiday corrections. 
= 3.0.10 = * WC tested up to: 5.9. Other minor improvements to product ship list. 
= 3.0.9 = * DelCon default service for FCM & PM. Fix product qty bug after partial refund/return.
= 3.0.8 = * Compatibility with WC 5.8.
= 3.0.7 = * Remove transient on fetch setting update.
= 3.0.6 = * Add timing for fetch setting. Resubscribe to notifications feature.
= 3.0.5 = * Delete report bug fixes. Email queue optimization.
= 3.0.3 = * Email and sms delivery bug fixes. Email unsubscribe link. Email queue optimization.
= 3.0.2 = * Delivery notification functionality. Cron jobs and sms queue. Various minor bug fixes.
= 2.2.4 = * WC tested up to: 5.7. Evaluation and alert if system weight 20% or more outside of user input weight. Default to unvalidated address if validated address is blank.
= 2.2.3 = * Sys vs User dims on hover. Default to validated address.
= 2.2.2 = * USPS manifest bug fixes. Exclude return labels from manifest.
= 2.2.1 = * Compatibility check with WC 5.6. Ability to delete and rebatch USPS manifests.
= 2.2.0 = * USPS Scannable manifest. Color coding queue items. Reporting bug fixes.
= 2.1.11 = * Bug fixes to shipment weight product cache. Minor improvements to label data display on hover.
= 2.1.10 = * Minor bug fixes to induction zip defaults.
= 2.1.9 = * Minor bug fixes to cancel label functionality. Improvements to reports and induction zip for returns.
= 2.1.8 = * Delivery tracking status added to reports and meta data. Bug fixes to reports. New placeholder default in induction zip. Reduce font size on packing slip meta.
= 2.1.7 = * Add print date to packing slip. Option to specify induction zip manually or by facility. Turn on troubleshoot mode from admin URL. Update PB API URLs to FQDN.
= 2.1.3 = * Minor bug fixes. Ability to use custom tracking URL.
= 2.1.2 = * Bug fixes for FedEx/UPS.
= 2.1.1 = * Improved report regen logic.
= 2.1.0 = * Improved report CSS. Ability to bypass unvalidated addresses on purchase. Fix for return labels with validated address. Use max ship date for container and manifests post_date.
= 2.0.15 = * Added logic to carrier tracking links. Fixed carrier caps for compatibility w/WooCommerce Shipment Tracking. Fixed bearer token regen. Added report averages.
= 2.0.14 = * Report delete function. Bug fixes to report rendering.
= 2.0.12 = * Improvements to label cancellation records. Bug fixes for container labels. Bug fixes to live rate setup. Logic and visual improvements updates to reports.
= 2.0.11 = * Cache selection for email suppressing. Option to skip USPS pickup request when batching reports.
= 2.0.9 = * Bug fix for cancelling label. Ability to suppress email notification.
= 2.0.8 = * Option to add assisting employee initials to record. Padding adjustments to packing slip. Add cust note to comments.
= 2.0.6 = * Adjustments to DIM caching. Minor fixes to default selected rate.
= 2.0.5 = * Return label capability. Minor bug fixes.
= 2.0.3 = * Addition of DIM caching.  Improvements to UPS & FedEx linking. Fixes to queue logic.
= 2.0.2 = * Adjustments to white label branding. Improvements to labeling and completed order email trigger.
= 2.0.1 = * Refinements to live rate requirements. CSS improvements to mobile admin.
= 2.0.0 = * Restructuring of menu items. Reship process. Dedicated queue page. Tracking links.
= 1.0.14 = * Improvements to packing slip, mobile views and print view. Added help options.
= 1.0.12 = * Compatibility with WC 5.2.
= 1.0.11 = * Resolve PHP 8.0 warnings.
= 1.0.10 = * Prevent setup errors if WC not active.
= 1.0.8 = * Overhaul to meet WP publish req.
= 1.0.7 = * Refined setup and PB account requirements.
= 1.0.5 = * Support for FedEx and UPS accounts.
= 1.0.3 = * Container & manifest report generation.
= 1.0.2 = * Accept multiple origin facilites. Store PB facility Ids for each.
= 1.0.1 = * Bug fix add to cart error
= 1.0 = * Basic functionality created


== Frequently Asked Questions ==

= Where can I get support? =
Reach out to us anytime for [additional support](https://richardlerma.com/#contact).