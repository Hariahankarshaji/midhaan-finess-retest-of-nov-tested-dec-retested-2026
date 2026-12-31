# Midhaan Finesse — QA Retest (Nov Tested, Dec Retested 2026)

Comprehensive black-box QA report, test execution summary, and verified bug tracker for the **Finesse Market** export/shipping web application across two staging domains.

## Environments Tested
- **Primary Test Environment:** `https://emak.finesstvm.test.ekatra.in/`
- **Secondary / New Domain:** `https://finesseproject.e-mak.in/`
- **Branch Tested:** `FINESSE MARKET LINK PVT LTD - FINESSE BRANCH` (`admin@example.com`)
- **Test Dates:** `24/12/2026`, `26/12/2026`, `28/12/2026`, `31/12/2026`
- **Tester:** Harishankar (assisted QA)

## Repository Contents
| File | Description |
| :--- | :--- |
| [QA_REPORT.md](./QA_REPORT.md) | Detailed narrative QA report, architecture differences, stress-test findings, root causes, and recommendations |
| [TEST_SUMMARY.md](./TEST_SUMMARY.md) | Scenario-by-scenario execution matrix, order/invoice references, and Dec 31 retest scoreboard |
| [BUG_REPORT.md](./BUG_REPORT.md) | Complete verified bug catalog grouped by Open / Fixed / Ruled Out (with steps to reproduce & dev fixes) |
| [bug-report.csv](./bug-report.csv) | Spreadsheet-ready 11-column CSV for Google Sheets / Excel import |

## Dec 31, 2026 Retest Snapshot
- **Total Retested:** `12` reported bugs (`5` **STILL BROKEN**, `7` **FIXED**)
- **Still Broken:**
  1. **Emergency PO `+ New Emergency / Direct PR` dropdown** excludes `DRAFT` orders that *are* visible in `Map` and `Add Item`.
  2. **Emergency PO split/divide stock** leaves Line 1's `quantity` unreduced, inflating **PO** and **Supplier Packing List** totals (`200 → 300 KG`).
  3. **Round Off** in `New Purchase Bill Entry` (GRN) is hardcoded static text (`+₹0.00`) and never rounds totals.
  4. **Auto-Assign Lowest Rates** uses stale inline `onchange` prices after in-session vendor price updates.
  5. **`PO Planned` → `Flat List`** overwrites `PO Rate` with master price instead of Draft PO's locked price when re-adding the original vendor.
- **Confirmed Fixed (Dec 24–31, 2026):**
  - `/order/create` `HTTP 500` crash (`Undefined array key "master_packing"`)
  - `/orders/confirmed/{id}/edit` `HTTP 500` crash (`confirmed-orders/edit.blade.php:414`)
  - 4-vendor Add → Remove last → Add new → Save error popup in Purchase Planning
  - Inline vendor price editing in `PO Planned` → `Flat List`
  - Customer Master **Product Margin Mapping → `All`** DataTables `HTTP 500`
  - Duplicate product option in **Expense Master → `Assign Products`**
  - Quotation **`Reset to Master`** freezing screen / modal
  - Quotation **`Purchase Price = 0`** leaving previous total stuck
  - **`Saved as Draft`** SweetAlert empty Select2 dropdown (`"No results found"`)
