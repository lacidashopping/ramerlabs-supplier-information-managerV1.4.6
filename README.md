# RamerLabs Supplier Info Manager 📦

[![WordPress Version](https://img.shields.io/badge/WordPress-6.0%20--%207.0-blue.svg)](https://wordpress.org)
[![PHP Version](https://img.shields.io/badge/PHP-7.4%20%2B-8892BF.svg)](https://php.net)
[![License](https://img.shields.io/badge/License-GPL2-green.svg)](LICENSE)

An enterprise-grade supply chain logistics management tool built for WordPress. **RamerLabs Supplier Info Manager** helps online store managers track wholesale supplier costs against active retail listings, maintain secure contact communication paths (via Telegram and WhatsApp), and automate matrix tasks with a secure filter-hook licensing engine.

<img width="1419" height="746" alt="f93f285b-09de-420f-898f-cdc0eb37dbb7" src="https://github.com/user-attachments/assets/449812be-557a-4711-8a74-9eeb69fc4984" />

---

## ✨ Features

### 🆓 Free Core Module
* **Vendor Database Ledger:** Track product names, target wholesale reference URLs, supplier information, and direct phone/email data channels.
* **Direct Chat Triggers:** Launch instant, single-click communication routes to your vendors via custom WhatsApp and Telegram bindings.
* **Native Global Framework Alignment:** Clean database actions protected completely with WordPress Nonces and Strict Capability checks (`manage_options`).

### 🚀 Premium Automation Suite (Pro Edition)
* **Profit Margin & ROI Calculator:** Dynamically computes active markup values and formats color-coded margin yield badges (`%`) directly inside backend listings.
* **Dynamic Localized Currency Support:** Toggle international display matrices seamlessly. Includes full support for **Philippine Peso (₱)**, USD ($), EUR (€), GBP (£), and JPY/CNY (¥).
* **Data Exchange Engine (CSV):** High-speed asynchronous file uploads. Import thousands of wholesale logs effortlessly or extract your database to spreadsheets using standard backup protocols.
* **Automated Decoupled Updates:** Integrates natively with the WordPress update cycle to check `keys.ramerlabs.com` and automatically update valid clients to the latest build version.

---

## 🛠️ Architecture Design (Security Matrix)

To maintain codebase compliance and execution safety, this plugin isolates UI operations from licensing permissions:

1. **`core-loader.php` (The Interceptor Firewall):** Handles remote licensing state evaluations and filters the permitted functionality matrices safely behind the scenes.
2. **`ramerlabs-supplier-info-manager.php` (The Interface Engine):** Renders views, handles nonces, processes direct input logic, and queries permission matrices only via isolated WordPress filter bindings.

---

## 📥 Installation & Setup

### Prerequisites
* WordPress `6.0` through `7.0`
* PHP `7.4` or higher
* `cURL` extension enabled on your web hosting environment

### Step-by-Step Deployment
1. Download the latest release `.zip` package: `ramerlabs-supplier-info-manager-v1.4.6.zip`.
2. Access your target WordPress Admin Panel and navigate to **Plugins** ➔ **Add New Plugin** ➔ **Upload Plugin**.
3. Upload the archive and click **Activate**.
4. Navigate to the new **Supplier Info** menu bar panel in the left sidebar dashboard.
5. In the **RamerLabs License Verification** panel, enter your active Pro License Key to unlock premium calculators, CSV tools, and automated updates.

---

## 📥 Using the CSV Import Module

When using the bulk data upload panel, your source data file **must include a header baseline on line 1**. The values across each row must match this exact sequence structure layout format:

| Column | Header Field Name | Input Format Example |
| :--- | :--- | :--- |
| **1** | `Product Name` | *Premium Mechanical Keyboard* |
| **2** | `Product URL` | *https://example.com/product* |
| **3** | `Supplier Name` | *Manila Logistics Hub* |
| **4** | `Phone` | *+639123456789* |
| **5** | `Email` | *vendor@ramerlabs.com* |
| **6** | `Supplier Price` | *1250.00* |
| **7** | `Retail Price` | *2499.00* |
| **8** | `Telegram` | *@ManilaDistro* |
| **9** | `WhatsApp` | *+639123456789* |

---
