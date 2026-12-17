# FreshMart Retail ERP — Supermart POS & Operations Web App

A comprehensive, browser-based **Supermart Retail ERP & Point-of-Sale (POS)** application built with **HTML5, CSS3 (Tailwind CSS), and Vanilla JavaScript**. Designed around real-world retail store workflows—combining multi-slab Indian GST billing, barcode SKU scanning, batch and expiry tracking, customer loyalty & store credit (Khata), supplier GRN receiving, and cash register shift reconciliation with `localStorage` persistence.

---

## Modules & Features

### 1. Store Operations Overview
- **Live Financial KPIs:** Tracks daily Gross Sales, Estimated Net Profit & Blended Margin %, Average Basket Value, Inventory Valuation, and Stock/Expiry Risk counts.
- **Interactive Analytics:** Chart.js visualizations for **7-Day Sales Revenue & Profit** and **Stock Value by Department**.
- **Priority Floor Alerts:** Surfaces low-stock items and near-expiry batches ($\le 14$ days) with one-click **20% Clearance Markdown** and **Quick PO** actions.
- **Recent Register Invoices:** Clickable invoice ledger that opens the full itemized tax receipt.

### 2. Pro POS & Checkout Terminal
- **Barcode / SKU Scanner Input:** Enter a 6-digit barcode or SKU code and press Enter to add items directly to the active bill.
- **Park / Hold & Resume Bills:** Park an active cart when a customer steps aside and resume it later without losing line items.
- **Multi-Slab GST Engine:** Computes itemized **CGST + SGST** automatically per product slab (`0%`, `5%`, `12%`, `18%`).
- **Loyalty & Store Credit (Khata):** Attach registered customers, earn reward points, redeem points (`1 pt = ₹1`), or bill to Khata credit.
- **Cash Tender Calculator & Thermal Receipt:** Computes exact cash change due and generates a print-ready 80mm-style tax invoice.

### 3. Inventory, Batches & Expiry Control
- Tracks SKU, barcode, department, GST slab, batch number, expiry date (`Expired`, `Exp in Xd`, or `Fresh`), cost vs. selling price, gross margin %, and stock levels.
- **Stock Shrinkage & Write-Off Ledger:** Records damaged, spoiled, or expired write-offs, automatically deducting stock and calculating total shrinkage loss.

### 4. Procurement & GRN Receiving
- Manages supplier purchase orders (`Ordered` → `Received`), automatically replenishing inventory and refreshing batch expiry dates upon Goods Received Note (GRN) confirmation.

### 5. Customer CRM, Loyalty & Khata
- Tracks member phone numbers, auto-upgrading loyalty tiers (`Bronze`, `Silver`, `Gold`), lifetime spend, points balance, and outstanding Khata dues with one-click settlement.

### 6. Shift & Cash Drawer Reconciliation (Z-Report)
- Tracks Opening Cash Float, Cash Sales, Digital Sales (UPI/Card), and Petty Cash Payouts/Expenses.
- Live EOD physical cash audit calculating exact drawer variance (Balanced / Overage / Shortage).

### 7. GST & Margin Reports
- Department-level cost vs. retail valuation and gross margin breakdown, with exports for **Invoices CSV**, **Inventory CSV**, and **Full Backup JSON**.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS (v3.4.17), Vanilla JavaScript (ES6+)
- **Data Visualization:** Chart.js (v4.4.1)
- **Icons:** Lucide Icons (v0.460.0)
- **Persistence:** Client-side `localStorage`

---

## License

Released under the [MIT License](LICENSE). All preloaded SKUs, invoices, customers, and vendor orders are sample demonstration data.
