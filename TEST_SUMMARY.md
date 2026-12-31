# Test Summary — Finesse Market (Dec 24–31, 2026)

## 1. End-to-End & Stress Test Execution Matrix

| Date | Domain | Scenario / Module | Order / Invoice Ref | Scale | Result | Key Note |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Product Margin Mapping (`JOS TRADERS`, `Beetroot`) | `SO-2026-12-0016` (`509`) | 1 item | **PASS** | `100 + 10 = 110.00` (`Total = 1,650.00`); DataTables `All` throws HTTP 500 |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Expense Master → Create Quotation (`Tomato`) | `SO-2026-12-0017` (`510`), `QO-2026-0172` | 1 item | **PASS** | `Other Charges = 5.00/kg` accurate; `+12,000` confirmed from Customer Default Margin |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Purchase Planning → Save Rate Plan → Quotation | `SO-2026-12-0017`, `QO-2026-0172` | 1 item | **PASS** | `create-from-order/510` auto-updated to `150` |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Case A: Perishable ONLY (no price / no quotation) | `SO-2026-12-0019` (`512`) | 1 item | **PASS** | Allowed direct `Place Order` → `CONFIRMED` |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Case B: Perishable ONLY (PP rate `80`) | `SO-2026-12-0020` (`513`) | 1 item | **PASS** | Required `Request Purchase Rate` checkbox; updated to `Rate Ready (1/1)` |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Case C: Non-Perishable ONLY | `SO-2026-12-0021` (`514`), `QO-2026-0176` | 1 item | **PASS** | Blocked without quotation; placed & confirmed after quotation |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Case D: Mixed (`P` + `NP`) | `SO-2026-12-0022` (`515`), `QO-2026-0177` | 2 items | **PASS** | Enforced NP quotation gate; badged `PNP` → `CONFIRMED` |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | 12-item Perishable → Base Price → Invoice + 4 Prints | `SO-2026-12-0027` (`520`), Inv `0177` | 12 items | **PASS** | All 12 items & edits persisted across all 4 PDFs |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | 12-item Non-Perishable → Invoice + 4 Prints | `SO-2026-12-0030` (`523`), Inv `0178` | 12 items | **PASS** | HSN guard enforced cleanly (`Eastern Chicken Masala` `09109100`) |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | 12-item Mixed (`P`+`NP`+`NF`) → Invoice + 4 Prints | `SO-2026-12-0032` (`525`), Inv `0179` | 12 items | **PASS** | Badged `PNPNF`; all 12 items accurate on all 4 PDFs |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Multiple Packings (`CT`, `AIR`, standard) | `SO-2026-12-0034` (`527`), Inv `0180` | 3 rows | **PASS** | All 3 packings visible in dropdowns & accurate in all 4 PDFs |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Secondary Packing (3 modes) → 4 Prints | `SO-2026-12-0035` (`528`), Inv `0182` | 3 rows | **PASS** | Initial HTTP 500 fixed; all 4 PDFs hid primary for `Show Only Secondary` |
| 24/12/2026 | `emak.finesstvm.test.ekatra.in` | Repeated product (`Orange \| SO-3`) Info modal check | `SO-2026-12-0037` (`530`) | 5 rows | **FAIL** | Info modal repeated `25.000 KG` / `24,999,975.00` on all 5 rows |
| 26/12/2026 | `finesseproject.e-mak.in` | Bulk Order Creation (45 customers × 41 products) | `SO-2026-12-0004`–`0048` | 1,845 items | **PASS** | All 45 placed cleanly (`41/41` verified each) |
| 26/12/2026 | `finesseproject.e-mak.in` | Approval Matrix Bulk Edit & Confirm (45 customers) | IDs `1061`–`1105` | 1,845 cells | **PASS** | `saved_count: 45` (`1.98s`), `100%` reflected on `/orders/confirmed` |
| 28/12/2026 | `finesseproject.e-mak.in` | Bulk Order Creation (1 customer `3S TRADING` × 60 orders × 60 products) | `SO-2026-12-0056`–`0116` *(excl. `0086`)* | 3,600 items | **PASS** | All 60 placed cleanly (`60/60` verified each) |
| 28/12/2026 | `finesseproject.e-mak.in` | Approval Matrix Modal Edit (77 cols) → `Save` | Schedule `9` (`3S TRADING`) | 3,600 cells | **PASS** | `HTTP 200` (`3.28s`, `281 KB`), persisted `49,294 Pkgs` |
| 28/12/2026 | `finesseproject.e-mak.in` | Approval Matrix Modal Edit → `Confirm` | Schedule `9` (`3S TRADING`) | 60 orders | **FAIL** | **CRITICAL:** `saved_count: 1` — only `1/60` confirmed; `59` left pending |

---

## 2. Dec 28 & Dec 31, 2026 Regression Retest Scoreboard

| # | Bug Retested | Domain | Date | Status | Details |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | `/order/create` `HTTP 500` (`Undefined array key "master_packing"`) | `finesseproject.e-mak.in` | 28/12/2026 | **FIXED** | `Tab`×4 → `Enter` on `+ Add` now adds row cleanly (`Enter` in `Qty` still submits) |
| 2 | `/orders/confirmed/{id}/edit` `HTTP 500` (`edit.blade.php:414`) | `emak.finesstvm.test.ekatra.in` | 24/12/2026 | **FIXED** | Loaded `HTTP 200` & sent `SO-2026-12-0035` to invoice |
| 3 | Emergency PO latest `DRAFT` orders missing in `+ New Emergency / Direct PR` dropdown | Both domains | 31/12/2026 | **STILL BROKEN** | `#542`, `#539`, `#538` missing in create modal, visible in `Map` & `Add Item` |
| 4 | Emergency PO split/divide stock inflates PO & Supplier Packing List counts | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **STILL BROKEN** | `200 → 100 + 100` shows `300.00 KG`; unsplit `PR-EMG-202612-0006` is exact |
| 5 | `Round Off` in `New Purchase Bill Entry` (GRN) does not work | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **STILL BROKEN** | Hardcoded static `+₹0.00` text cell; never rounds `Net Payable Amount` |
| 6 | 4-vendor Add → Remove last → Add new → Save error popup | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | Tested on `Apple`, `order_id=200`, `order_id=238`, `Split` modal — zero errors |
| 7 | `Auto-Assign Lowest Rates` fails after changing vendor price | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **STILL BROKEN** | Stale inline `onchange` rate until full page reload |
| 8 | `PO Planned` → `Flat List` price mismatch after adding & re-adding vendor | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **STILL BROKEN** | Overwrites `PO Rate` with master price (`5`/`2`) instead of locked PO (`0`/`25`) |
| 9 | No edit option for vendor price on `PO Planned` → `Flat List` | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | Inline `PO Rate` input & save buttons enabled on `DRAFT`, `ISSUED`, `COMPLETED` |
| 10 | Customer Master **Product Margin Mapping → `All`** HTTP 500 | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | All `length=-1` calls returned `200 OK` (`63` / `130` rows) |
| 11 | Duplicate product option in **Expense Master → `Assign Products`** | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | `130` rows = `130` unique IDs (`Green Chilly` has 2 distinct Product Master records) |
| 12 | Quotation **`Reset to Master`** freezes screen / modal | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | `200 OK`, resets `6.00 → 5.00`, closes cleanly (`.modal-backdrop = 0`) |
| 13 | Quotation **`Purchase Price = 0`** stuck on previous total | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | Updates immediately to `0.00` (does not stay stuck at `1,211,550.00`) |
| 14 | **`Saved as Draft`** SweetAlert empty Select2 dropdown | `emak.finesstvm.test.ekatra.in` | 31/12/2026 | **FIXED** | Verified on `/order/543/edit` & `/order/519/edit` — clean modal with `OK` only |

---

## 3. Totals Snapshot
- **Total Orders Created & Verified:** `110+` orders (`~5,500+` line items across both domains)
- **Dec 31 Retests:** `12` checked → **`5` STILL BROKEN** | **`7` FIXED**
- **CSV Export:** See [bug-report.csv](./bug-report.csv) for Google Sheets / Excel ready rows.
