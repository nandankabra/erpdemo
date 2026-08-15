# ERP Desktop

Accounting, inventory and GST billing for small Indian businesses — a desktop
application with real double-entry books underneath.

**[→ View the full walkthrough](https://nandankabra.github.io/erpdemo/)**

This repository is the product walkthrough. Every screenshot below is a live
capture of the running application, populated with a sample trading company.
The figures are demonstration data, not a real business.

---

## What it does

| | |
|---|---|
| **Double-entry accounting** | Every invoice, purchase, expense and payment posts a balanced journal entry. Reports are derived from those entries, never re-keyed. |
| **GST invoicing** | CGST/SGST for intrastate, IGST for interstate, decided from the GSTIN state codes. Tax rates come from the product master on the server, so totals cannot be altered by the client. |
| **Multi-company** | One installation, many businesses. Every query is scoped to the signed-in company. |
| **Role-based access** | View / create / edit / delete toggled per module per role, enforced server-side rather than hidden in the interface. |
| **Inventory** | Warehouses, stock movements and adjustments. Stock cannot go negative and overselling is blocked at the point of sale. |
| **Reports** | Trial balance, profit &amp; loss, balance sheet, trading account, GST summary, stock and outstanding receivables. |

---

## Screens

### Operations

**Operational dashboard** — revenue, purchases, customers and SKUs, with a monthly sales trend.

![Dashboard](screenshots/dashboard.jpg)

**GST sales invoice** — line items with per-line discount, HSN and unit.

![Sales invoice](screenshots/invoices.jpg)

**Point of sale** — barcode-driven counter billing, sharing the same stock and ledger as the invoice screen.

![Point of sale](screenshots/pos.jpg)

### Masters

**Customer master** — creating a customer opens its sub-ledger under Sundry Debtors automatically.

![Customers](screenshots/customers.jpg)

**Product master** — purchase and sales price, GST rate, HSN code, live stock and reorder level.

![Products](screenshots/products.jpg)

**Purchase entry** — supplier bills that raise stock and post to Purchase Account and the supplier's ledger in one transaction.

![Purchases](screenshots/purchases.jpg)

### Accounting

**Ledger master** — the chart of accounts, grouped Tally-style.

![Ledgers](screenshots/ledgers.jpg)

**Journal voucher** — manual double-entry posting; the voucher will not save unless debits equal credits.

![Journal voucher](screenshots/journal.jpg)

### Reports

**Trial balance** — every ledger with its closing balance and group, footing to equal totals.

![Trial balance](screenshots/trial-balance.jpg)

**Profit &amp; loss** — gross profit from the trading account, then indirect income and expenses to net profit.

![Profit and loss](screenshots/profit-loss.jpg)

**Balance sheet** — assets against liabilities and capital, including live inventory valuation.

![Balance sheet](screenshots/balance-sheet.jpg)

**GST report** — output tax split into CGST, SGST and IGST for the filing period.

![GST report](screenshots/gst-report.jpg)

<details>
<summary>More reports — stock and outstanding receivables</summary>

![Stock report](screenshots/stock-report.jpg)

![Outstanding](screenshots/outstanding.jpg)

</details>

### Administration

**Users and role permissions** — staff accounts scoped to the company, with a per-module permission matrix.

![Users](screenshots/users.jpg)

![Permissions](screenshots/permissions.jpg)

---

## Built with

**Front end** — React 19, Electron, Tailwind CSS, Vite
**Back end** — FastAPI, SQLAlchemy, PostgreSQL, Alembic

Money is stored as `NUMERIC(14,2)` rather than floating point, so balances stay
exact over thousands of postings — a trial balance that drifts by a few paise is
not a trial balance.

---

## Status

Feature-complete across sales, purchase, inventory, accounting, reporting and
administration, with the money paths verified against hand-calculated figures.

Still ahead: wider real-world testing, and review by practising accountants
before it handles anyone's filings.

---

## Author

**Nandan Kabra** — [nandankabra2@gmail.com](mailto:nandankabra2@gmail.com)
