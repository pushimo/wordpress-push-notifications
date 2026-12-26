<h1 align="center">WordPress Push Notifications Plugin</h1>

<p align="center">
<a href="https://wordpress.org/plugins/pushimo-push-notifications/">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="WordPress push notifications: WooCommerce orders, Wordfence attacks, form leads, logins and backups arrive on a phone" width="100%">
</picture>
</a>
</p>

<p align="center">
<b>Pushimo</b> is a free WordPress push notifications plugin for site owners.<br>
New orders, attacks, leads, logins and failed backups land on your phone the moment they happen.
</p>

<p align="center">
<a href="https://wordpress.org/plugins/pushimo-push-notifications/"><img src="assets/button-wordpress-org.svg" alt="Get the free Pushimo plugin on WordPress.org" width="460"></a>
</p>

<p align="center">
<a href="https://pushimo.com/wordpress/">Website</a> · <a href="#what-pushimo-sends-to-your-phone">All events</a> · <a href="#features">Features</a> · <a href="#install-in-2-minutes">Install</a> · <a href="#faq">FAQ</a> · <a href="#screenshots">Screenshots</a>
</p>

> [!NOTE]
> These alerts are for **you**, the person who runs the site. Pushimo does not send marketing messages to your visitors.

## Works with

**WordPress** · **WooCommerce** · **Easy Digital Downloads** · **Wordfence** · **Elementor Pro Forms** · **Contact Form 7** · **WPForms** · **UpdraftPlus** · **WP Mail SMTP**

There is nothing to set up inside those plugins. Pushimo finds the ones you use and shows their events.

## What Pushimo sends to your phone

Every event has its own on/off switch. A tap on the alert opens the right page: the order, the product, the scan.

### WooCommerce

- **New order:** the order number, total, number of items and payment method. Example: *New order #1042 · $86.00*
- **Failed or declined payment:** the order, the total and the payment method
- **Refund issued:** the order and the amount
- **Order status changed:** the old and the new status. Example: *Order #1042: Processing → Completed*
- **Order completed**, **order cancelled**, **order on hold:** the order and its total
- **Low stock:** the product and how many are left. Example: *Low stock: Leather Backpack (3 left)*
- **Out of stock:** the product that sold out
- **New customer:** a customer account was created

More: [WordPress order notification plugin](https://pushimo.com/wordpress-order-notification-plugin/) · [WooCommerce new order notifications, step by step](https://pushimo.com/woocommerce-new-order-notifications/)

### Easy Digital Downloads

- **New purchase**, **payment completed**, **failed payment:** the order number and total
- **Refund issued:** the order that was refunded
- **Payment dispute:** a dispute or chargeback, with the order and total
- **New customer:** a new customer record
- **Subscription created, renewed or cancelled:** the product name (needs EDD Recurring Payments)

More: [Easy Digital Downloads sale notifications](https://pushimo.com/easy-digital-downloads-sale-notifications/)

### Wordfence

- **Login lockout:** the IP address, the reason and how long it is blocked. Example: *Login lockout: 203.0.113.7*
- **Attacker blocked:** the IP address and the reason, one alert per address per hour
- **Attack rate increased:** how many attacks were just blocked
- **Scan found issues:** how many new problems, such as changed files, malware or vulnerable plugins
- **Protection turned off:** Wordfence or its firewall was switched off, and by whom

More: [WordPress security alerts on your phone](https://pushimo.com/wordpress-security-alerts/)

### WordPress security

No security plugin needed for these.

- **Administrator login:** the username and IP address
- **Repeated failed logins:** how many, the usernames tried and where they came from
- **New administrator account:** the new username and who created it
- **Administrator password changed:** which administrator
- **User role changed:** the user, the old role and the new one
- **Plugin installed or removed**, **theme installed or removed:** its name
- **Suspicious activity:** an administrator login from an IP address not seen in 90 days, or code edited in the dashboard editor

More: [WordPress login notification](https://pushimo.com/wordpress-login-notification/)

### WordPress users, comments and updates

- **New user registration:** the username and role
- **Comment awaiting moderation**, **new comment published:** the post and the start of the comment
- **WordPress update available:** the new version and the one you run
- **Plugin or theme update available:** the names
- **Automatic update completed or failed:** what was updated, or what went wrong
- **Critical Site Health issue:** how many issues were found

### Contact Form 7 and WPForms

- **Contact form submission:** the form name. Example: *New form submission: Get a quote*

### Elementor Pro Forms

- **Form submission:** the form name and the page it was sent from
- **Form email failed:** a lead came in, but its email was not delivered
- **Webhook or integration failed:** the form action that returned an error

You can mute any single form. What people type in your forms stays on your site and is never sent to Pushimo.

More: [WordPress contact form push notifications](https://pushimo.com/wordpress-contact-form-push-notifications/)

### UpdraftPlus

- **Backup finished:** what the backup contains, and a warning if there is one
- **Backup failed:** the first error, after UpdraftPlus has tried again

### WP Mail SMTP

- **Email failed to send:** the error message and the mailer. You learn that order emails or password resets are not going out before a customer tells you.

### Sales milestones

For WooCommerce and Easy Digital Downloads.

- **First sale of the day:** its total
- **Daily sales target reached:** today's sales, your target and the number of orders
- **Best sales day ever:** today's total and the record you just beat

### Daily and weekly summary

- **One alert with your key numbers:** orders, sales, new users, comments to moderate, security alerts and updates

### Your own events

Developers can send an alert from any theme or plugin with one line:

```php
pushimo_notify( 'Import finished', array(
    'message'  => '1,240 products updated.',
    'priority' => 'high',
) );
```

Not on WordPress? Any app can use the [push notification API](https://pushimo.com/push-notification-api-service/).

## Website Health Check

**Your site is down. A plugin on the same server cannot tell you, Pushimo can.** It opens your site from outside every 5 minutes.

- **Site down** and **back online** alerts
- **SSL certificate expiry:** reminders 14, 7, 3 and 1 days before
- **Domain name expiry:** reminders 30, 14, 7 and 1 days before

Health Check runs on Pushimo's servers and needs a [paid website plan](https://pushimo.com/pricing/#wordpress-plans). See how [website downtime monitoring](https://pushimo.com/website-downtime-monitoring/) works.

## Features

- **One-click connection:** no code and no key to copy
- **Quiet hours:** normal alerts wait until morning, urgent ones still ring
- **Minimum order total:** for example, only orders over $100
- **Choose who gets what:** pick the phones for each category, so sales go to one person and security to another
- **Priorities:** important alerts are marked High, so they stand out
- **No slow pages:** alerts are sent in the background, your visitors never wait
- **No doubles:** the same event is sent once, and a failed send is tried again
- **History and activity log:** see the last 500 notifications and what happened to them
- **Attention page:** if something needs fixing, it says what to do in plain words
- **Light and dark mode** in the plugin
- **Multisite:** each site of the network has its own connection and settings
- **Send a push** (version 1.5.0 and later): write a message in WordPress and send it to your phones, or send it as a [TODO](https://pushimo.com/todo-notifications/) that stays on top until you complete it

You also get your alerts on your computer with [Pushimo Desktop](https://pushimo.com/desktop/), and you can send any web page to your phone with the [Chrome extension](https://pushimo.com/chrome-extension/).

## Install in 2 minutes

1. In WordPress, open **Plugins → Add New** and search for **Pushimo**, or get it from [WordPress.org](https://wordpress.org/plugins/pushimo-push-notifications/). Install and activate it.
2. Open **Pushimo → Dashboard** and click **Connect to Pushimo**. Log in or [create a free account](https://pushimo.com/signup/).
3. Install the [Pushimo app](https://pushimo.com/app/) on your phone and link it with your User Key.
4. Open **Pushimo → Events**, switch on what matters and send a test. Your phone rings.

You need WordPress 6.3 or newer and PHP 7.4 or newer.

## Free and paid plans

**Free:** 1 website, 1 phone and 1,000 notifications a month, with every event on this page except Website Health Check. No card needed.

**Paid, from $29 a year:** more notifications, more phones and Website Health Check, for 1, 5 or 25 sites. Compare the [plans and prices](https://pushimo.com/pricing/#wordpress-plans).

## FAQ

### How do I get WordPress notifications on my phone?

Install the free Pushimo plugin, click **Connect to Pushimo** and link the Pushimo app on your phone. Then choose your events. New orders, logins, form submissions and security alerts arrive as push notifications.

### Is the plugin free?

Yes. The free plan covers one website with 1,000 notifications a month. Only Website Health Check needs a paid plan.

### Can I get a push notification for each new WooCommerce order?

Yes. You see the order number, the total, the number of items and the payment method. You can also set a minimum total, so only bigger orders ring.

### Will I know when someone logs in to my WordPress admin?

Yes. Switch on **Administrator login** and each login sends you the username and IP address. A login from an address that administrator has not used in 90 days can trigger its own alert.

### Does Pushimo replace Wordfence?

No. Wordfence protects your site, and Pushimo brings its important alerts to your phone. The two work together.

### Can it tell me when my website is down?

Yes, with [Website Health Check](https://pushimo.com/website-downtime-monitoring/) on a paid plan. Pushimo checks your site from its own servers every 5 minutes, so the alert arrives even when WordPress cannot answer.

### Will it slow down my website?

No. Alerts leave in the background, after your page has been handled. The plugin loads its styles and scripts only on its own admin screens, never on your site's pages.

### What data does Pushimo receive?

Your site's address, the plugin and WordPress versions, and the text of the alerts you switched on. Depending on the event, this can include an order total, a username, a comment excerpt or an IP address. Form answers are never sent. Nothing leaves your site before you connect it. Read the [privacy policy](https://pushimo.com/privacy/).

### Can I send push notifications to my visitors with it?

No. Pushimo sends alerts to your own devices and your team's, not to your visitors.

### Can several people receive the alerts?

Yes. Link more phones to your account and choose which ones receive each category. The number of phones depends on your [plan](https://pushimo.com/pricing/#wordpress-plans).

### What happens when I reach my monthly limit?

Pushimo pauses and tells you in WordPress. Sending starts again by itself when the month resets or when you upgrade.

### Can it warn me when a file changes on my site?

Yes, with the separate Pushimo Pro add-on and a paid plan. See [WordPress file change alerts](https://pushimo.com/wordpress-file-change-alerts/).

### Where is the plugin's code?

On [WordPress.org](https://wordpress.org/plugins/pushimo-push-notifications/), where you also get automatic updates. This repository is the guide. The plugin is open source under GPLv2 or later.

### The plugin I use is not on the list. Can you add it?

[Tell us which one](https://pushimo.com/contact/?topic=feature) or [post your idea](https://github.com/orgs/pushimo/discussions). For more answers, see the [Pushimo FAQ](https://pushimo.com/faq/).

## More from Pushimo

- **Other platforms:** [PrestaShop](https://pushimo.com/prestashop/), [Magento 2](https://pushimo.com/magento/), [Laravel](https://pushimo.com/laravel-notification-dashboard/)
- **Any other tool:** [all integrations](https://pushimo.com/integrations/), [email to push](https://pushimo.com/mail-to-push/)
- **Help:** [documentation](https://pushimo.com/docs/), [contact](https://pushimo.com/contact/)

## Screenshots

<p align="center">
<img src="assets/screenshots/screenshot-1.png" alt="WooCommerce order, Wordfence lockout and Elementor form alerts on a phone" width="49%">
<img src="assets/screenshots/screenshot-2.png" alt="WooCommerce push notifications: new order, failed payment and out of stock product" width="49%">
<img src="assets/screenshots/screenshot-3.png" alt="Wordfence push notifications: login lockout, attack rate increased and new scan issues" width="49%">
<img src="assets/screenshots/screenshot-4.png" alt="WordPress contact form notification from Contact Form 7, WPForms or Elementor Pro" width="49%">
<img src="assets/screenshots/screenshot-5.png" alt="Pushimo Events screen in WordPress with a switch for each WooCommerce event" width="49%">
<img src="assets/screenshots/screenshot-6.png" alt="Connect a WordPress site to Pushimo and link a phone in three steps" width="49%">
</p>

<p align="center">
<a href="https://wordpress.org/plugins/pushimo-push-notifications/"><b>Get the free plugin on WordPress.org</b></a>
</p>
