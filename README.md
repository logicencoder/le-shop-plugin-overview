# LE Shop

![LE Shop, Items: 24 products with price, version, size, status, file number and edit links in the WordPress administration (lab copy, invented data)](assets/le-shop-items-table.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs on logicencoder.com and feeds the Crypto App Store.

LE Shop is a WordPress plugin that keeps the product pages of a software shop in step with the shop itself. Every application has a page with its description, price, version, status and size, the plugin tells the store when a page changes, and a dashboard shows which products have no file to deliver or a version that does not match. It was built for the [Logic Encoder Crypto App Store](https://logicencoder.com/app/), where the purchase itself runs in Telegram.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP, WordPress |
| Interface | HTML, CSS, JavaScript |

## Product pages

Applications are a dedicated content type in WordPress, listed under an **Applications** menu with Add New and All Applications screens. Each application has a title, a rich description in the normal editor, a featured image and an excerpt, and the catalogue has a public archive page, so every product gets a consistent address and the whole range can be browsed in one place. Other parts of the site can list the same products too.

Editing stays in the familiar WordPress workflow: draft a product, preview it, publish it, and unpublish it when it is withdrawn. The page says what the tool does and who it is for, with screenshots, and the sales details are next to it.

## Product details

Below the editor a product details box holds the facts a buyer and the store both need:

- **Price** in dollars.
- **Version** and **Last update date**, so a release is visible to buyers.
- **Status**: active, beta, live, unstable or old, which tells buyers how mature the build is.
- **Size**, for example 2.4 MB, shown before downloading.
- **Badge**: Hot, New, Sad or Old, a one-word label on the product card.
- **Requirements**, in plain text.
- **File ID**: the number of the downloadable archive in the warehouse (for example 530 for `530.zip`), which links the page to the deliverable.

![LE Shop product editor: description above, and below it the box with price, version, status, size, badge, requirements, update date and file number (lab copy, invented data)](assets/le-shop-product-editor.png)

When a new version comes out, only a few of these fields are changed.

## Catalogue check

The dashboard shows how many products are published or in draft, whether the store is online, and how many download files are on its disk or missing. The item and warehouse views compare what is published on the website with what the connected store can actually deliver. A product whose file ID has no matching archive, or whose status or version disagrees with the warehouse, is visible before it is announced. The current state can be loaded from the store at any moment.

![LE Shop backend warehouse: 22 products as the store sees them, with price, version, file and status, two of them with a missing file (lab copy, invented data)](assets/le-shop-backend-warehouse.png)

## Connection to the shop

When an application is published or changed, the store learns about it by itself and nothing has to be typed in twice. The dashboard shows whether everything has arrived. Links on the website open the right product directly in Telegram.

The plugin's role is the catalogue: it holds product information and publishes it. Payment, order handling and file delivery belong to the connected store.

## Settings

The settings hold the connection to the store and the link and name of the Telegram bot. **Send Test Ping** tries the connection and says whether the store answered.

![LE Shop settings: backend address, a successful connection test, and the Telegram bot link and name (lab copy, invented data)](assets/le-shop-settings.png)

---

Private code: [le-shop-plugin](https://github.com/logicencoder/le-shop-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
