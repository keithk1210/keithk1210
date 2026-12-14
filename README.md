# Hi, I'm Keith 👋

I'm an **IT Specialist at Brandshopper**. I build the integrations and data pipelines behind our e-commerce stores, and I test our **Odoo** ERP. Most recently I helped move our three-storefront Magento 1.9 / OpenMage operation to **BigCommerce**, a migration that finished in November 2026. Odoo stays the system of record.

I have a degree in Computer Science from **Lehigh University**.

## 🔧 What I've been working on

**Magento → BigCommerce migration (finished November 2026)**

A teammate laid the groundwork for the customer and order pipeline. I built most of it from there, and it moved our stores (Cigar Page, Field Supply, and Wing Supply) off Magento and onto one BigCommerce store with three storefront channels.

- **Customer migration:** moved more than 690,000 customer accounts and their address books from Magento to BigCommerce. The full run had zero failed records. It mapped Magento stores and customer groups to BigCommerce channels and groups, and it stored Magento-to-BigCommerce ID mappings in SQLite.
- **Order history:** moved about 2.7 million orders (2,725,408) to BigCommerce with their line items, addresses, payment details, and order status. Magento's order statuses were mapped to BigCommerce's, and each registered customer's order was linked to their migrated account.
- **Built to resume after a crash:** the migration works in batches and saves a checkpoint after each one, so a stopped run picks up where it left off. It retries with exponential backoff on dropped connections and opens a new session after SSL errors. I also fixed edge cases where the checkpoint logic could loop forever or stop a run early.
- **Daily delta sync:** Magento kept taking orders for months while we built the new stores, so I wrote a daily sync for those months. Each night a cron job copies new customers and then new orders into BigCommerce. If an order's customer has not been synced yet, the job syncs that customer first. A lock keeps two runs from overlapping, a configurable lookback window catches up after a missed night, and failures send a push alert through ntfy.
- **Messy legacy data:** ten-plus years of Magento data meant handling illegal XML characters in API responses, emails BigCommerce rejects, international and multi-line addresses, incomplete billing addresses, duplicate and fraudulent accounts, and $0.00 orders that BigCommerce does not accept.
- **Reconciliation and cleanup:** wrote tools to find and fix mismatches between Magento and BigCommerce (products, tax classes, custom URLs, customer emails, order channels, order status), plus cleanup scripts for variant SKUs, orphaned products, test orders, and metafields.
- **Storefront:** customized a BigCommerce Cornerstone theme and wrote GraphQL tools to fix search and pricing.

**Shipping: Harvey → Shippo**
- Helped move our warehouse shipping off Harvey and onto a Shippo-based shipping station (Flask). A packer scans a box, and the station checks the address, gets a rate, buys the label, and prints it on the Zebra printer at that bench. It then writes tracking and charges back to the warehouse database. It follows the signature, insurance, and ship-method choices Odoo made for the order, and closes out each carrier at the end of the day.

**Odoo testing**
- Most of my Odoo 15 work is testing, and testing it well takes deep knowledge of how Odoo works.

**Internal tools**
- **Flask apps:** a mobile label generator and a mobile Odoo front end.

## 🛠️ Tools I use day to day

**Languages:** Python · TypeScript / JavaScript · PHP · Java · SQL
**Platforms:** BigCommerce (REST & GraphQL) · Odoo 15 · Magento 1.9 / OpenMage
**Frameworks & tools:** Flask · Selenium · Playwright · pytest · jsPsych · Docker · Git

## 🔗 Connect

- [LinkedIn](https://www.linkedin.com/in/keith-kreschollek/)

---

<sub>Most of my day-to-day work lives in private organization repos, so my public activity graph shows only part of it.</sub>
