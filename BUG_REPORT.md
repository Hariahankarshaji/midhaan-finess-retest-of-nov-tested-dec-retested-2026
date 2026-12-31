# Bug Report — Finesse Market (Dec 24–31, 2026)

## A. Open / Still Broken Bugs

### BUG-001 — Approval Matrix `Confirm` Only Confirms 1 of 60 Orders (`saved_count: 1`)
- **Severity / Priority:** Major (Critical) / HIGH
- **Domain / URL:** `https://finesseproject.e-mak.in/orders/confirmation-list` (`Product List` tab)
- **Steps to Reproduce:**
  1. Create 60 orders for the same customer (`3S TRADING`) and ship (`MSV MARIA FATIMA JEFFREY CLR 171 - 12`).
  2. Open **Confirmation List → `Product List`** tab and edit quantities across all 77 columns (`3,600` cells).
  3. Click **`Save`** (`HTTP 200`, `49,294 Pkgs` persisted).
  4. Click **`Confirm`**.
- **Expected:** All 60 orders are confirmed (`saved_count: 60`) and matrix clears empty.
- **Actual:** Returns `HTTP 200` `{"success":true,"message":"Orders confirmed successfully.","saved_count":1,"warnings":[]}` — only **1 order** (`-820 Pkgs`) is confirmed, leaving **59 orders (`48,474 Pkgs`)** unconfirmed (`Fresh Table Eggs` drops `120 → 118`).

### BUG-002 — Emergency PO Stock Split Inflates Counts in PO & Supplier Packing List
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/purchase/orders/159` (`PR-EMG-202612-0004`)
- **Steps to Reproduce:**
  1. Create an Emergency PO (`-- No Order (Buffer / Stock) --`) with `GAUWDA`, `Apple | SO-1 | P`, `200.00 KG` (`2 Master | 20 Packs`, `₹10/KG`).
  2. Click **`Map`** and map `100 KG` to `Order #537`.
  3. Click **`Map`** again and map remaining `100 KG` to `Order #536`.
  4. Open **PO Detail**, **Print Purchase Order** (`/print-po`), and **Supplier Packing List** (`/print-packing-list`).
- **Expected:** Two lines (`100 KG + 100 KG` = **`200.00 KG`** total).
- **Actual:** Line 1 reduces `Line Total` to `₹1,000.00` but leaves `quantity` at **`200.00 KG` (`2 Master | 20 Packs`)**. Summed totals show **`300.00 KG` (`3 Pks | 21 Units`)** across PO Detail, PO Print (`200 × ₹10 = ₹1,000`), and Supplier Packing List. *(Single unsplit line `PR-EMG-202612-0006` is accurate.)*

### BUG-003 — `Round Off` Does Not Work in `New Purchase Bill Entry` (GRN)
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/purchase/bills/create?goods_receipt_note_id=8` (`GRN-202612-0001`)
- **Steps to Reproduce:**
  1. Move a PO to GRN, verify it, and click **`+ Create Purchase Bill`**.
  2. Enter `0.40`, `0.60`, or `0.45` in **`Other Charges`** (or `0.40` in **`Discount`**).
- **Expected:** `Round Off` calculates/allows input and rounds `Net Payable Amount` to the nearest rupee.
- **Actual:** `Round Off` (`#displayRoundOff`) is static non-editable text (`<td>+₹0.00</td>`) with no auto-round logic. `Net Payable Amount` stays unrounded (`₹2,000.45`, `₹105.42`, etc.).

### BUG-004 — Latest `DRAFT` Orders Missing in Emergency PO Create Modal Dropdown
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/purchase/orders` *(also on `finesseproject.e-mak.in/purchase/orders`)*
- **Steps to Reproduce:**
  1. Note latest `DRAFT` orders on `/order` (`#542`, `#539`, `#538`).
  2. Click **`+ New Emergency / Direct PR`** and open **`2. Link Customer Order (Optional)`** — `#542`, `#539`, `#538` return `"No results found"`.
  3. Open an existing Emergency PO (`/purchase/orders/157`) and click **`Map`** or **`Add Item`** — `#542`, `#539`, `#538` are all visible at the top.
- **Root Cause:** `#emergencyPoModal` query excludes `DRAFT` orders, while `Map` / `Add Item` include them.

### BUG-005 — `Auto-Assign Lowest Rates` Uses Stale Prices After In-Session Vendor Price Update
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/purchase/requests`
- **Steps to Reproduce:**
  1. Filter `THE SEA QUEEN - 25`, set `Apple | SO-1 | P` (`#515`) via `Apply to All` (`RAHUL @ 100`) and save.
  2. Update another vendor's price in-session (e.g., `LIBIN: 10 → 20` vs `NIKHIL: 10`) using `Save as Latest Master Price`.
  3. Click **`Auto-Assign Lowest Rates`** without reloading the page.
- **Expected:** Picks `NIKHIL ₹10.00`.
- **Actual:** Picks `LIBIN ₹20.00`. **Root Cause:** Inline `onchange="onSupplierSelected(..., OLD_RATE)"` is not updated until full page reload.

### BUG-006 — `PO Planned` → `Flat List` Price Mismatch on Re-Adding Original Vendor
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/purchase/requests?cargo_type=all&fulfillment=fully_purchased&order_id=393`
- **Steps to Reproduce:**
  1. Open `All Types` → `PO Planned` → `Flat List` → `Apple | SO-1 | P` (`JAYADEV`, `Order #393`, `PO-202611-0031`, `LIBIN`, `PO Rate = 0`, `Locked: ₹0.00`).
  2. Add `RAHUL` (`PO Rate` switches to `100`).
  3. Re-add/re-select `LIBIN`.
- **Expected:** `PO Rate` restores to `0` (`Locked: ₹0.00`).
- **Actual:** `PO Rate` becomes `5` (`LIBIN`'s Latest Master Price). Same on `#399` (`NIKHIL`: `25 → 2`).

### BUG-007 — DataTables HTTP 500 on Product Margin Mapping (`All` Entries)
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/customer-master/product-mapping/22`
- **Steps to Reproduce:** Sales → Customer Master → `JOS TRADERS PVT LTD` → Product Margin Mapping → set **"Show entries"** to **`All`**.
- **Actual:** DataTables Ajax **HTTP 500** error popup. *(Workaround: keep `50` entries.)*

### BUG-008 — Quotation Initial `Unit Price *` Defaults to `1.00000` & `Purchase Price = 0` Fails to Recalculate
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/quotation/create-from-order/510`
- **Actual:** On initial load (empty `Purchase Price`, `Other Charges = 5.00000`), `Unit Price *` shows `1.00000`. After entering `100` (`Unit Price * = 12,105.00`) and resetting to `0`, `Unit Price *` remains stuck at `12,105.00000`.

### BUG-009 — Confirmed Order Info Modal Repeats Qty & Total Across Repeated Product Rows
- **Severity / Priority:** Major / HIGH
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/orders/confirmed` (`Order #530`, `SO-2026-12-0037`)
- **Actual:** With 5 rows of `Orange | SO-3` (`100`, `200`, `25`, `100`, `200 KG`), the Info modal prints **`25.000 KG` / `24,999,975.00`** on **all 5 rows**.

### BUG-010 — HTTP 500 on Perishable Confirmation List Filter Refresh
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/orders/confirmation-list?product_filter=perishable`
- **Actual:** `GET /orders/confirmation-filter-options` returns HTTP 500 (`SQLSTATE[42S22]: Unknown column 'perish_count'`), leaving `Ship Name` dropdown empty.

### BUG-011 — HTTP 500 on Mobile Order List Filter Endpoint
- **Severity / Priority:** Minor / LOW *(initial list still renders)*
- **Domain / URL:** `https://finesseproject.e-mak.in/mobile/orders/list`
- **Actual:** `GET /mobile/orders/filter?date_from=2026-12-01&date_to=2026-12-31&type=mobile` returns HTTP 500 (`BadMethodCallException: Call to undefined method Illuminate\Database\Eloquent\Builder::values()` at `MobileOrderController.php:88`).

### BUG-012 — `Freight Charge*` Required Even When `FOB` Selected on Quotation
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/quotation/create-from-order/517`
- **Actual:** `Freight Charge*` is left blank and blocks submission with `"The freight charge rate field is required."` even under `FOB`.

### BUG-013 — `0 Kg` Empty-Packing Row Race Condition Silently Blocks `Place Order`
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://finesseproject.e-mak.in/order/create`
- **Actual:** Staging `+ Add` stays enabled while `Master Packing` shows `Loading...`. Adding early creates a blank-packing `0 Kg` row; clicking `Place Order` → OK then silently aborts (`0` POSTs, zero error message) because Select2 hides the required `<select>`.

### BUG-014 — `Ship Name` AJAX Resets Already-Selected `Customer*`
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://finesseproject.e-mak.in/order/create`
- **Actual:** Selecting `Customer*` before the Ship dropdown's background refresh completes resets `Customer*` back to `Select`.

### BUG-015 — Missing Confirmation Prompt on Approval Matrix `Confirm`
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://finesseproject.e-mak.in/orders/confirmation-list` (`Product List` tab)
- **Actual:** Clicking `Confirm` immediately confirms orders with no `"Are you sure?"` dialog.

### BUG-016 — CBM Calculation Discrepancy (`Product List` vs `Confirmed Edit`)
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://finesseproject.e-mak.in/orders/confirmation-list` vs `/orders/confirmed/1061/edit`
- **Actual:** `Product List` shows `18.350 CBM/order` (`825.742` total across 45), while `Confirmed Edit` shows `18.3550 CBM/order` (`+0.0050 CBM/order`).

### BUG-017 — `Confirmed Edit` Still Shows Primary Text for `Show Only Secondary Packing`
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** `https://emak.finesstvm.test.ekatra.in/orders/confirmed/530/edit`
- **Actual:** Info modal and all 4 Print PDFs properly hide primary text, but `Confirmed Edit` shows `100 KG x 1 BAG packed in 1 CARTONS (TEST 10X 20 PACKING SECONDARY)`.

### BUG-018 — Sticky Matrix Columns, Sidebar & Header Overlaps (`1280×800`)
- **Severity / Priority:** Moderate / MEDIUM
- **Domain / URL:** Both domains (`/dashboard`, `/order/create`, `/orders/confirmation-list` `Product List`)
- **Actual:** Expanded sidebar overlaps main content; sticky `Customer Name` renders over the sidebar menu; sticky summary column clips product cells; `Add`/`Delete` clip off right edge of Product Staging at `1280×800`; `FINESSE BRANCH`/`admin` disappear after post-Confirm reload; recurring `sidebar.js:104` error.

### BUG-019 — Minor Print / UI Issues
- **Severity / Priority:** Minor / LOW
- **Details:** `Daily List` PDF prints `Page 1 of 1` on Page 2 (no footer on Page 1); typo `"Country of Orgin of Goods"` on `Invoice-cum-Packing List`; `Enter` inside `Qty in Base Unit` still prematurely submits `/order/create`; silent save on Base Price Update; alert banners overlap `Date Range` label; `4× HTTP 401` on `/login` (`finesseproject.e-mak.in`); signature box embeds placeholder screenshot.

---

## B. Fixed / Closed Bugs (Verified Live)
- **FIXED-001:** `/order/create` `HTTP 500` (`Undefined array key "master_packing"` at `create.blade.php:253`) — verified fixed 28/12/2026.
- **FIXED-002:** `/orders/confirmed/{id}/edit` `HTTP 500` (`ParseError` at `confirmed-orders/edit.blade.php:414`) — verified fixed 24/12/2026.
- **FIXED-003:** 4-vendor Add → Remove last → Add new → Save error popup in Purchase Planning — verified fixed 31/12/2026.
- **FIXED-004:** Inline vendor price edit option on `PO Planned` → `Flat List` — verified editable across `DRAFT`, `ISSUED`, `COMPLETED` on 31/12/2026.
- **FIXED-005 (was BUG-007):** Customer Master **Product Margin Mapping → `All`** DataTables `HTTP 500` — verified fixed 31/12/2026 (`200 OK`, `63` / `130` rows).
- **FIXED-006:** Duplicate product option in **Expense Master → `Assign Products`** — verified fixed 31/12/2026 (`130` unique IDs; `Green Chilly` exists as two distinct Product Master records `102` and `141`).
- **FIXED-007:** Quotation **`Reset to Master`** freezes screen / modal — verified fixed 31/12/2026 (`200 OK`, resets `6.00 → 5.00`, closes cleanly).
- **FIXED-008 (was BUG-008):** Quotation **`Purchase Price = 0`** stuck on previous total — verified fixed 31/12/2026 (updates immediately to `0.00`).
- **FIXED-009:** **`Saved as Draft`** SweetAlert empty Select2 dropdown (`"No results found"`) — verified fixed 31/12/2026 on `/order/543/edit` & `/order/519/edit`.

---

## C. Ruled Out (Not Bugs / Test Data)
- `+12,000.00` offset on `JOS TRADERS PVT LTD` quotation — came from `Default Margin (Amount) = 12000.0000` in Customer Master.
- `0.00000` on `/proforma-list` — column is `Freight Charge`, which was `0`.
- `Freight Charge: 30` on confirmed modal — came from ship schedule `THE SEA QUEEN - 25`.
- `Potato | SO - 8 | P` `Net Wt = 10 / Gross Wt = 10` — misconfigured packing weight (`1 kg` entered instead of `10 kg`) in `packing-edit/6`.
- `Country of Orgin: MALDIVES` — came from `Port Of Loading = Male' Seaport` in `schedule/74/edit` (typo `"Orgin"` remains valid).
- `Unit Price = 999999.00` on `Orange | SO-3` — saved in Product Master `Base Unit Price`.
- `Tomato | SO -7 | P` missing from Base Price Update — controlled by per-product `Base Rate Product` checkbox.
- Ship capacity over-allocation in Approval Matrix — marked as not a bug by tester.
