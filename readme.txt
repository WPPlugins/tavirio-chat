=== Tavirio Chat ===
Contributors: tavirio
Tags: chat, live chat, ai chatbot, woocommerce, customer support
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 2.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

AI chat that answers customers' questions about products, delivery and orders from your own shop data — and hands over to your team when needed.

== Description ==

Tavirio Chat adds a chat window to every page of your WordPress site or WooCommerce shop. Customers ask questions and get an answer right away, day and night:

* **Products** – the chat recommends products from your catalogue, with photo, price, availability and a link, and asks about size, colour or capacity when several products fit.
* **Delivery, payments, returns** – answers come from your shop's own pages and settings, not from guesses. When the chat does not know something, it says so and offers contact with your team.
* **Orders** – a signed-in WooCommerce customer can ask about their orders without typing their e-mail again (optional).
* **Your team takes over** – every conversation is visible in the Tavirio Chat panel; an employee can join and answer in the same window.
* **Your language** – the chat answers in the language of the page (Polish, English, German, Czech, Slovak, Ukrainian and more).

The chat, its appearance, its answers and the conversations are managed in the Tavirio Chat panel (app.chat.tavirio.com). This plugin connects your site with your Tavirio Chat account and shows the chat window on the site. A Tavirio Chat account is required.

= How connecting works =

1. Go to **Settings → Tavirio Chat** and click **Connect with Tavirio Chat**.
2. Sign in to Tavirio Chat and choose the project for this site (or create a new one).
3. You come back to WordPress and the chat shows on every page. No keys to copy, no theme editing.

The plugin also tells common cache and optimisation plugins (LiteSpeed Cache, WP Rocket, Autoptimize, SiteGround Optimizer, Cloudflare Rocket Loader) not to merge or delay the chat script.

== External services ==

This plugin connects your site to **Tavirio Chat**, a service run by Tavirio Core sp. z o.o. (Poland). The service is needed for the chat to work: the answers are prepared on Tavirio's servers.

What is sent, when, and where:

* **Connecting (once, by the site administrator):** after clicking "Connect with Tavirio Chat" the administrator is sent to https://app.chat.tavirio.com/connect/wordpress with the site's address. After signing in, WordPress exchanges a one-time code (server to server, https://app.chat.tavirio.com/api/wordpress-plugin/exchange) for the chat ID and, for a connected WooCommerce shop, a key used to sign the customer confirmation described below. No WordPress passwords or user data are sent.
* **On every page of the site:** the visitor's browser loads the chat script from https://app.chat.tavirio.com/tavirio-chat.js. The chat window then talks to Tavirio Chat. Messages a visitor writes in the chat, and contact details the visitor chooses to leave in it, are sent to Tavirio Chat to answer them and are visible to the site owner in the Tavirio Chat panel.
* **Signed-in WooCommerce customers (optional, on by default when WooCommerce is connected in the Tavirio Chat panel; can be switched off in Settings → Tavirio Chat):** when the chat window opens for a signed-in customer, the site gives the chat a short-lived (2 minutes) signed confirmation with the customer's ID, e-mail address and order numbers, so the customer can ask about their orders without typing their e-mail.
* **Cookie:** after a visitor writes in the chat, the chat window saves the conversation number in a first-party cookie "tavirio_conversation" (14 days). When that visitor places a WooCommerce order, the conversation number is saved in the order, so the shop owner can see which orders followed a chat conversation. Nothing else is stored in the order.

Tavirio Chat terms of service: https://tavirio.com/pl/regulamin/
Tavirio Chat privacy policy: https://tavirio.com/pl/polityka-prywatnosci/

== Installation ==

1. In WordPress go to **Plugins → Add New**, search for "Tavirio Chat", click **Install Now** and **Activate**.
2. Go to **Settings → Tavirio Chat** and click **Connect with Tavirio Chat**.
3. Sign in to Tavirio Chat, choose the project and confirm. The chat shows on the site.
4. If you use a cache plugin, clear its cache once ("Purge all").

== Frequently Asked Questions ==

= Do I need a Tavirio Chat account? =

Yes. The chat's answers are prepared by the Tavirio Chat service. Write to hello@tavirio.com and we will create the account and help you set up the chat.

= Does it work without WooCommerce? =

Yes. On a website without a shop the chat answers questions from the site's pages and hands over to your team.

= I already use the Tavirio Chat plugin downloaded from the panel. =

That older plugin keeps working. To switch to this one: deactivate the older plugin, activate this one and click "Connect with Tavirio Chat". While the older plugin is active, this one does not add a second chat.

= The chat does not appear on one page. =

Some pages are built without the theme's footer (for example a custom home page). Turn on "Pages without a footer" in Settings → Tavirio Chat and clear the cache.

= Can I disconnect? =

Yes: Settings → Tavirio Chat → Disconnect. Deleting the plugin removes its settings.

== Screenshots ==

1. Settings → Tavirio Chat before connecting: one button connects the site with your Tavirio Chat account.
2. The connected site: status, chat ID, a link to the Tavirio Chat panel and the options.

== Changelog ==

= 2.0.1 =
* The chat script is always added with wp_enqueue_script; the "Pages without a footer" option now loads it in the page header.
* Translations come from translate.wordpress.org.

= 2.0.0 =
* One plugin for every site: connecting with the Tavirio Chat account in Settings → Tavirio Chat (no keys inside the plugin).
* Option to switch off order checks for signed-in WooCommerce customers.
* "Pages without a footer" is now an option (off by default).

= 1.3.0 =
* Orders placed after a chat conversation are marked in WooCommerce.

== Upgrade Notice ==

= 2.0.0 =
Connect the site once in Settings → Tavirio Chat.
