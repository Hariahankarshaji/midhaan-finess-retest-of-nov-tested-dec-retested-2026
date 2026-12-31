# QA Report — Finesse Market (Nov Tested, Dec Retested 2026)

- **Project:** Finesse Market Link Pvt Ltd (Export / Shipping Operations)
- **Domains Tested:**
  - `https://emak.finesstvm.test.ekatra.in/`
  - `https://finesseproject.e-mak.in/`
- **Account / Branch:** `admin@example.com` (`FINESSE MARKET LINK PVT LTD - FINESSE BRANCH`)
- **Testing Period:** `24/12/2026` – `31/12/2026`
- **Method:** Black-box functional, boundary, volume/stress, print-output, and regression QA

---

## 1. Executive Summary

End-to-end testing covered core order-to-invoice workflows, pricing rules, master data configurations, bulk Approval Matrix stress tests (up to `3,600` cells), and targeted regression retests of previously logged bugs.

- **Core Order-to-Invoice Flows:** **PASSED** across Perishable (`12` items), Non-Perishable (`12` items), Mixed `P`+`NP`+`NF` (`12` items), Multiple Packings (`CT`, `AIR`, standard), Secondary Packings (`3` modes across all `4` PDF prints), and `45 customers × 41 products = 1,845` matrix edits.
- **Major Open Issues:** Confirmed **critical/major** defects in multi-order-per-customer matrix confirmation (`saved_count: 1`), Emergency PO stock splitting (`200 → 300 KG` inflation), GRN Purchase Bill `Round Off` (static non-functional cell), Emergency PO `DRAFT` order visibility mismatch, Purchase Planning stale pricing in `Auto-Assign Lowest Rates` and `PO Planned` → `Flat List`, DataTables HTTP 500 on Product Margin Mapping (`All`), and recurring UI/layout overlaps across narrower viewports (`1280×800`).
- **Confirmed Fixes:** Both PHP `HTTP 500` blockers (`/orders/confirmed/{id}/edit` Blade `ParseError` and `/order/create` `Undefined array key "master_packing"`) were verified fixed during live retests, along with the 4-vendor add/remove/re-add bug and `PO Planned` inline price editing.

---

## 2. Environment Comparison

| Feature / Aspect | `emak.finesstvm.test.ekatra.in` | `finesseproject.e-mak.in` |
| :--- | :--- | :--- |
| Top-level sidebar modules | 14 (`Schedule` & `Purchase & GRN` present) | 13 (`Schedule` & `Purchase & GRN` absent in Market login; `HR` present) |
| Other login branch | `LOGISTICS 123 - FINESSE MARKET LINK PVT LTD` | `FINESSE SHIPPING LINES PVT LTD - LOGISTICS BRANCH` |
| `/login` unauthenticated XHR | Clean | 4× `HTTP 401` on expiring document notification endpoints |
| `/mobile/orders/list` | Not retested | `HTTP 500` on `/mobile/orders/filter` (`Builder::values()`) |
| Sidebar overlap at `1280×800` | Present | Present (also at `1440×900` and `/order/create` at `1600×900`) |

---

## 3. Detailed Findings by Module

### 3.1 Customer Master & Product Margin Mapping
- **Verified Working:** `JOS TRADERS PVT LTD` (`product-mapping/22`) restricted `Beetroot | SO-21 | P` (`Margin = 10.0000`, `Customer Specific = Checked`) from appearing before customer selection (`63 → 64` options). After Base Price Update (`100.00000`), `Unit Price` updated cleanly to `110.00000` (`Total = 1,650.00` for `15 KG`).
- **Open Bug:** Selecting `All` in **"Show entries"** (or toggling perishable filter while `All` is selected) triggers a **DataTables Ajax HTTP 500** error popup.

### 3.2 Expense Master & Quotation
- **Verified Working:** Created `QA Packing Head` (`QAPK`) → `QA Packing Group` (`Cost = 25`, `GST = 0`, `Per Kg = 5`) → assigned to `Tomato | SO -7 | P`. Quotation `QO-2026-0172` accurately displayed `Other Charges = 5.00000` (`From Master` breakdown). Margin `%` ↔ `Amt` toggling recalculated cleanly with no `NaN`.
- **Clarified (Not a Bug):** The `+12,000.00` offset on `JOS TRADERS PVT LTD` came from `Default Margin (Amount) = 12000.0000` in Customer Master (`edit/22`). The `0.00000` on `/proforma-list` was the `Freight Charge` column (freight was set to `0`).
- **Open Bugs:**
  - Initial `Unit Price *` defaults to `1.00000` (ignoring `Other Charges`), and resetting `Purchase Price` from `100 → 0` leaves `Unit Price *` stuck at `12,105.00000`.
  - When `FOB` is selected, `Freight Charge*` remains required and blank, blocking quotation submission.

### 3.3 Order Creation, 4-Case Rules & Stress Testing
- **Verified Working:**
  - Perishable only (no price / no quotation) → placed & confirmed cleanly (`SO-2026-12-0019`).
  - Perishable only (with `Request Purchase Rate` checked + PP rate `80`) → badge updated to `Rate Planned (₹80.00)` / `Rate Ready (1/1)`, placed & confirmed (`SO-2026-12-0020`).
  - Non-Perishable only → blocked without Quotation/Proforma (`"Orders with non-perishable items require a finalized Quotation and a generated Proforma before placing."`), placed & confirmed after `QO-2026-0176` (`SO-2026-12-0021`).
  - Mixed `P` + `NP` → enforced NP Quotation/Proforma gate, displayed `PNP` / `PNPNF`, placed & confirmed together (`SO-2026-12-0022`, `SO-2026-12-0032`).
  - 12-item Perishable (`SO-2026-12-0027`), 12-item Non-Perishable (`SO-2026-12-0030`), and 12-item Mixed (`SO-2026-12-0032`) all carried through to Invoice `0177`, `0178`, `0179` with zero dropped items.
  - **Multiple Packings (`CT`, `AIR`, standard):** `Cucumber | SO 12 | P` (`SO-2026-12-0034` / Invoice `0180`) carried all 3 packings across dropdowns and all 4 prints.
  - **Secondary Packings (3 modes):** `Cucumber` ID `100` (`SO-2026-12-0035` / Invoice `0182`) printed primary only, primary + secondary, and **only secondary** (`QA ONLY SECONDARY`) across all 4 PDFs.
- **Open Bugs:**
  - **Confirmed Order Info Modal repeats Row 3's Qty & Total** across all 5 rows when the same product (`Orange | SO-3`) appears multiple times (`SO-2026-12-0037` / Order `#530`).
  - **Confirmed Edit (`edit/{id}`)** still shows primary text alongside `Show Only Secondary Packing` description (unlike the Info modal and 4 PDFs).
  - **Staging `Add` button** is not disabled while `Master Packing` shows `Loading...`, enabling a race condition that adds `0 Kg` empty-packing rows which silently fail on `Place Order`.
  - **Pressing `Enter` inside `Qty in Base Unit`** still triggers premature form submission.
  - **Ship AJAX** resets an already-selected `Customer*` back to `Select` if chosen before refresh finishes.

### 3.4 Approval Matrix (`Product List`) Stress Tests (`finesseproject.e-mak.in`)
- **45 Different Customers × 41 Products (`1,845` cells):** `MSV MARIA FATIMA JEFFREY CLR 171 - 12` (`SO-2026-12-0004` to `0048`). Edited all `1,845` cells (`633 → 602 Pkgs` each). **`Confirm` succeeded (`HTTP 200` in `1.98s`, `saved_count: 45`)**, and **100% (`45/45` orders, `1,845/1,845` items)** matched on `/orders/confirmed/{id}/edit`.
- **1 Customer (`3S TRADING`) × 60 Orders × 60 Products (`3,600` cells, `77` matrix columns):**
  - **`Save`** succeeded (`HTTP 200`, `3.28s`, `281 KB` JSON payload), persisting `49,294 Pkgs | 700,429.250 KG / 1,469.981 CBM`.
  - **`Confirm` CRITICAL BUG:** Returned `HTTP 200` (`"Orders confirmed successfully."`), **but `saved_count: 1`**, confirming only **1 of 60 orders** (`-820 Pkgs`) and leaving **59 orders (`48,474 Pkgs`) unconfirmed**!
- **Additional Matrix Issues:** Missing pre-submit confirmation dialog on `Confirm`; `0.0050 CBM/order` discrepancy (`18.350` vs `18.3550`); sticky columns and `<thead>` overlapping product inputs, sidebar, and navbar at `1280×800`.

### 3.5 Purchase Planning, Emergency PO & GRN (`emak.finesstvm.test.ekatra.in`)
- **Emergency PO `DRAFT` Orders Missing:** `#emergencyPoModal` (`+ New Emergency / Direct PR`) omits `DRAFT` orders (`#542`, `#539`, `#538`) that *are* listed in `/purchase/orders/{id}` → **`Map`** and **`Add Item`**. Same on `finesseproject.e-mak.in`.
- **Emergency PO Stock Split Bug (`PR-EMG-202612-0004`):** Splitting `200.00 KG` into `100 + 100` via `Map` leaves Line 1's `quantity`/packs at `200.00 KG` while updating `Line Total` to `₹1,000.00`, inflating **PO Detail**, **PO Print**, and **Supplier Packing List** totals to **`300.00 KG` (`3 Pks | 21 Units`)**. Single unsplit line (`PR-EMG-202612-0006`) is exact.
- **GRN Purchase Bill `Round Off` (`GRN-202612-0001`):** `#displayRoundOff` is hardcoded static text (`+₹0.00`) with no input field, no auto-round toggle, and no update inside `calculateTotals()`.
- **Auto-Assign Lowest Rates:** Updating a vendor's price in-session leaves inline `onchange="onSupplierSelected(..., OLD_RATE)"` stale, causing Auto-Assign to select the wrong vendor until page reload.
- **`PO Planned` → `Flat List` Price Mismatch:** Re-adding/re-selecting the Draft PO's original vendor (`LIBIN` / `NIKHIL`) overwrites `PO Rate` with the vendor's **Latest Master Price** (`5` / `2`) instead of the PO's **Locked Price** (`0` / `25`).

---

## 4. Recommended Fix Priority
1. **P0 (Critical):** Fix Approval Matrix **`Confirm`** so all orders for a customer are confirmed (not `saved_count: 1`).
2. **P0 (Critical):** Fix Emergency PO **`Map`** stock split to decrement Line 1's `quantity`, master packs, and inner packs.
3. **P1 (High):** Implement functional **`Round Off`** calculation/input in `New Purchase Bill Entry` (`GRN`).
4. **P1 (High):** Align `#emergencyPoModal` order query with `Map` / `Add Item` so `DRAFT` orders appear consistently.
5. **P1 (High):** Sync inline `onchange` vendor prices in Purchase Planning (`Auto-Assign Lowest Rates`) and preserve locked PO rates in `PO Planned` → `Flat List`.
6. **P1 (High):** Fix DataTables HTTP 500 on Product Margin Mapping (`All`), `perish_count` SQL error on Perishable Confirmation List, and `Builder::values()` error on Mobile Order List filter.
7. **P2 (Medium):** Fix Quotation initial `Unit Price *` (`1.00000`) & `Purchase Price = 0` recalculation, `FOB` required freight validation, and repeated-product Info modal totals (`Order #530`).
8. **P2 (Medium):** Fix sticky sidebar/table overlaps at `1280×800`, add confirmation prompt to Matrix `Confirm`, and disable staging `Add` during `Loading...`.
