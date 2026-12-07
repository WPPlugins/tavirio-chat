=== Tavirio Chat ===
Contributors: tavirio
Tags: woocommerce, ai chat, live chat, customer support, ecommerce
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 2.0.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

AI sales and customer service for WooCommerce: recommends products, builds the cart, checks orders and hands harder cases to your team.

== Description ==

**More than a chat. Tavirio Chat sells, serves and shows you the results, 24/7.**

It knows every product in your shop. It advises, builds the cart, tells customers where their order is and guides returns. When a person is needed, your team takes over with the full history. You see what it sold and what customers were looking for.

The system works. You stay in charge.

**14 days free, no card required.** Plans from €23 / month, Tavirio AI included. [Start your free trial](https://tavirio.com/en/start/) · [Pricing](https://tavirio.com/en/pricing/) · [Case studies](https://tavirio.com/en/case-studies/)

= A typical chat answers questions. Tavirio Chat also: =

* recommends products and adds them to the WooCommerce cart,
* starts the conversation at the right moment,
* tells customers where their order is,
* guides returns and exchanges with photos,
* remembers why a cart was abandoned,
* shows sales from the chat in your dashboard,
* tells you what customers want that you don't sell yet.

= One conversation, from question to order =

A customer writes: "Road shoes for a half marathon, my foot is 27 cm." Tavirio Chat checks the size chart, recommends two models in size 43 as product cards and adds both to the cart on request. It suggests matching socks, gives the total and mentions that delivery is free. In your dashboard the conversation is marked "bought", next to the order value.

= Sells =

* **Shopping adviser.** Asks about size, colour or budget, only about features your products really have, and compares products by specification.
* **Cart through conversation.** "2 pairs of gloves size M and an oil" or simply "add those two": products, quantities and total go to the cart. Typed or spoken.
* **Discounts and free delivery.** Applies the discount tiers you allow and tells the customer how much is missing to free delivery.
* **Starts the conversation, without being pushy.** Offers help when a customer lingers on a product or in the cart. At most once per visit, and you set the timing.
* **Abandoned carts.** Records why the customer didn't buy and reminds them of the cart when they return. On request it emails the cart.
* **Chat sales in numbers.** Orders after a conversation are marked in WooCommerce. Every conversation has an outcome: bought, helped, handed over or not helped.

= Serves =

* **Order status.** Signed-in customers check status and tracking in the chat, and for InPost also where the parcel is.
* **Returns and complaints.** Order number, description and photos, step by step. The request lands in your dashboard.
* **Shipping, payments, returns.** Answers from your products, pages, terms and PDF documents. If it doesn't know, it says so instead of making things up.

= You stay in control =

* Harder cases go to your team with the full history. Take over a live conversation, with a phone notification.
* Correct an answer once and the chat uses the correction from then on.
* Test conversations and a readiness score before customers see the chat.
* Customers see that an AI chat is replying and can ask for a person.

= Learns from every conversation =

Knowledge gaps, products with incomplete data, demand outside your offer and contradictions in your documents, in one dashboard.

= Looks like your shop, speaks your customers' language =

Colours, logo, greeting, style, position, light or dark mode. It answers in the language of the page: Polish, English, German, Czech, Slovak, Ukrainian and more.

= Your data is safe =

Tavirio Chat runs on Tavirio AI, our own model on our own server in Poland. Your data is not passed to external AI providers. When you cancel, we delete your account data. [Security](https://tavirio.com/en/security/)

= Not only for shops =

On any WordPress site it answers from your pages and collects enquiries. It also works with Tavirio Mail and Tavirio Seller under one Tavirio One account.

== Installation ==

1. Install and activate the plugin.
2. Go to **Settings → Tavirio Chat** and click **Connect with Tavirio Chat**.
3. Sign in or [create a free account](https://tavirio.com/en/start/), choose a project and confirm.

No keys, no code, no developer.

== Frequently Asked Questions ==

= Do I need a Tavirio Chat account? =

Yes. [Create one in a few minutes](https://tavirio.com/en/start/). 14 days free, no card required.

= Is it just a chatbot that answers questions? =

No. It also recommends products, builds the cart, checks orders, guides returns, starts conversations and shows what it sold. Harder cases always go to your team.

= Does it work without WooCommerce? =

Yes. On a company website it answers from your pages and collects enquiries.

= Where is my data processed? =

On Tavirio's own server in Poland, by Tavirio AI. It is not passed to external AI providers.

= I used the older downloaded plugin. What now? =

Deactivate the old plugin first, then install this one and connect it.

= The chat doesn't show on a page. =

Use **Check the site** in Settings → Tavirio Chat or write to hello@tavirio.com.

= How do I disconnect? =

Settings → Tavirio Chat → Disconnect.

== External services ==

This plugin connects your site to **Tavirio Chat**, a service run by Tavirio Core sp. z o.o. (Poland). The service is needed for the chat to work: the answers are prepared on Tavirio's servers.

What is sent, when, and where:

* **Connecting (once, by the site administrator):** after clicking "Connect with Tavirio Chat" the administrator is sent to https://app.chat.tavirio.com/connect/wordpress with the site's address. After signing in, WordPress exchanges a one-time code (server to server, https://app.chat.tavirio.com/api/wordpress-plugin/exchange) for the chat ID and, for a connected WooCommerce shop, a key used to sign the customer confirmation described below. No WordPress passwords or user data are sent.
* **On every page of the site:** the visitor's browser loads the chat script from https://app.chat.tavirio.com/tavirio-chat.js. The chat window then talks to Tavirio Chat. Messages a visitor writes in the chat, and contact details the visitor chooses to leave in it, are sent to Tavirio Chat to answer them and are visible to the site owner in the Tavirio Chat panel.
* **Signed-in WooCommerce customers (optional, on by default when WooCommerce is connected in the Tavirio Chat panel; can be switched off in Settings → Tavirio Chat):** when the chat window opens for a signed-in customer, the site gives the chat a short-lived (2 minutes) signed confirmation with the customer's ID, e-mail address and order numbers, so the customer can ask about their orders without typing their e-mail.
* **Cookie:** after a visitor writes in the chat, the chat window saves the conversation number in a first-party cookie "tavirio_conversation" (14 days). When that visitor places a WooCommerce order, the conversation number is saved in the order, so the shop owner can see which orders followed a chat conversation. Nothing else is stored in the order.

Tavirio Chat terms of service: https://tavirio.com/pl/regulamin/
Tavirio Chat privacy policy: https://tavirio.com/pl/polityka-prywatnosci/

== Screenshots ==

1. Advises like your best salesperson: product cards with price, photo and stock.
2. Builds the cart in the conversation, with quantities, total and matching products.
3. Signed-in customers check order status and tracking in the chat.
4. Guides returns and exchanges, with photos from the customer's phone.
5. Dashboard: conversations, value added to the cart and cases solved on its own.
6. Sales settings: bundles, abandoned carts and a greeting at the right moment.
7. Chat knowledge: products with incomplete data and demand outside your offer.
8. Settings → Tavirio Chat before connecting: one button connects the site with your Tavirio Chat account.
9. The connected site: the chat is on the home page, a link to the Tavirio Chat panel and the options.

== Changelog ==

= 2.0.2 =
* The plugin checks your site by itself: right after connecting it opens your home page and tells you whether the chat is there ("Check the site" button in Settings → Tavirio Chat).
* Custom theme without the usual footer? The plugin notices it and switches on "Pages without a footer" for you.
* Visitors see the chat at once – the page cache of popular cache plugins (WP Rocket, LiteSpeed, W3 Total Cache, WP Super Cache, Autoptimize and more) is cleared after connecting.
* If a security setting of your site blocks the chat, the plugin shows exactly what to add.
* Cookie banners (Cookiebot, Complianz, Termly) no longer hold the chat back – it sets no tracking cookies before the customer writes.

= 2.0.1 =
* Works with more themes, page builders and caching plugins – the chat loads the standard WordPress way, so optimisation plugins do not hide it.
* Theme without a footer? Turn on "Pages without a footer" and the chat still appears on every page.
* The plugin screens show up in your language, and translations update by themselves.

= 2.0.0 =
* Ready in a minute: click "Connect with Tavirio Chat", sign in and choose your project – no keys to copy, no code to paste.
* One plugin for every site – company pages and WooCommerce shops alike.
* You decide whether signed-in WooCommerce customers can check their orders in the chat.

= 1.3.0 =
* See which sales the chat helped with – orders placed after a chat conversation are marked in WooCommerce.

== Upgrade Notice ==

= 2.0.0 =
Connect once in Settings → Tavirio Chat – after that the chat works on every page without any code.
