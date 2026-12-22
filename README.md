# LE Shop

![LE Shop, Items: 24 products with price, version, size, status, file number and edit links in the WordPress administration (lab copy, invented data)](assets/le-shop-items-table.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs on logicencoder.com and feeds the Crypto App Store.

LE Shop is a WordPress plugin that keeps the product pages of a software shop in step with the shop itself. Every application has a page with its description, price, version, status and size, the plugin tells the store when a page changes, and a dashboard shows which products have no file to deliver or a version that does not match. It was built for the [Logic Encoder Crypto App Store](https://logicencoder.com/app/), where the purchase itself runs in Telegram.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP, WordPress |
| Supporting technologies | HTML, CSS, JavaScript |

## Publish applications as products

Applications are a dedicated content type in WordPress, listed under an **Applications** menu with Add New and All Applications screens. Each application has a title, a rich description in the normal editor, a featured image and an excerpt, and the catalogue has a public archive page, so every product gets a consistent address and the whole range can be browsed in one place. The content type is also available through the WordPress REST interface, which lets other parts of the site list products without copying them.

Editing stays in the familiar WordPress workflow: draft a product, preview it, publish it, and unpublish it when it is withdrawn. A product page is where the story belongs (what the tool does, who it is for, screenshots); the sales fields beside it carry the facts.

## Keep sales information together

Below the editor a product details box holds the facts a buyer and the store both need:

- **Price** in dollars.
- **Version** and **Last update date**, so a release is visible to buyers.
- **Status**: active, beta, live, unstable or old, which tells buyers how mature the build is.
- **Size**, for example 2.4 MB, shown before downloading.
- **Badge**: Hot, New, Sad or Old, a one-word label on the product card.
- **Requirements**, in plain text.
- **File ID**: the number of the downloadable archive in the warehouse (for example 530 for `530.zip`), which links the page to the deliverable.

![LE Shop product editor: description above, and below it the box with price, version, status, size, badge, requirements, update date and file number (lab copy, invented data)](assets/le-shop-product-editor.png)

Because everything lives with the page, a release is an edit of a few fields rather than a rebuild of the catalogue.

## Check catalogue readiness

The dashboard shows how many products are published or in draft, whether the store backend is online, and how many download files are on its disk or missing. The item and warehouse views compare what is published on the website with what the connected store can actually deliver. A product whose file ID has no matching archive, or whose status or version disagrees with the warehouse, is visible before it is announced. Live-fetch controls read the current state from the store on demand, so the check reflects the present moment rather than a stored copy.

![LE Shop backend warehouse: 22 products as the store sees them, with price, version, file and status, two of them with a missing file (lab copy, invented data)](assets/le-shop-backend-warehouse.png)

A practical routine: prepare the product page, set its file ID, open the dashboard, confirm that the file is available and the details match, then publish.

## Connect publishing and shopping

When an application is published, updated or changes status, the plugin notifies the store backend, so the buyer-facing shop reflects the change without a second round of editing. The notification is signed with a shared webhook secret that the store verifies. If the store does not answer, the update waits in a queue and is sent again until it is accepted, and the dashboard shows how many are waiting. Shop and item links open the right product directly in Telegram, through a bot deep link configured once for the site.

The plugin's role is the catalogue: it holds product information and publishes it. Payment, order handling and file delivery belong to the connected store.

## Maintain the integration

The settings screen, available to administrators, holds the store address, the webhook secret, an administrator API key for the store, the bot deep link and the bot username. A **Send Test Ping** button sends a test notification and reports whether the store answered, which is the first thing to try when a change does not appear in the shop. Saving settings is restricted to users who can manage the site's options.

![LE Shop settings: backend address, webhook secret, admin key, a successful connection test, and the Telegram bot link and name (lab copy, invented data)](assets/le-shop-settings.png)

When something looks wrong, work from the dashboard: compare the product page with its warehouse entry, send a test ping, then re-check the buyer-facing listing.

---

Private code: [le-shop-plugin](https://github.com/logicencoder/le-shop-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
