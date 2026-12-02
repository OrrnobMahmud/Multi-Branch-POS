# Multi-Branch Shop POS: Build Spec v1

Source of truth: the Claude Doc "Multi-Branch Shop POS: Build Spec v1". This file is the repo copy for coding agents. Update both when the spec changes.

## Overview

We are building a local-first POS and inventory app for a multi-branch Bangladeshi retail shop (grocery or stationery). Each branch keeps selling offline, and data syncs to a central store so the owner can check every branch from his phone.

**What makes this shop different from a standard POS:**

- **No fixed prices.** Prices are negotiated, so the seller types the final price on every line at the moment of sale.
- **Many ways stock leaves without a sale:** damage, expiry, rats, items the distributor takes back, items the distributor refuses to take back.
- **Several branches,** each with its own stock and its own sellers.
- **Bangla first.** Bangla UI, Bangla numerals, ৳.

**Client decisions so far:** live data is not required. A few scheduled syncs a day plus checking from mobile is enough. Hosting should stay on free tiers wherever possible.

## Architecture and stack

One TypeScript codebase: a PWA on every device that works offline, plus a small sync API on Cloudflare's free tier. The device does the work. The server stores events and serves the owner dashboard.

```mermaid
flowchart LR
  subgraph Branch["Each branch (works offline)"]
    C[Counter tablet + scanner]
    M[Manager PC + label printer]
    L[(Local event log<br/>Dexie / IndexedDB)]
  end
  Branch <-- "push events / pull products" --> API[Sync API<br/>Cloudflare Workers + Hono]
  API --> D1[(Central database<br/>Cloudflare D1)]
  D1 -- daily export --> R2[(Backups, 30 days<br/>Cloudflare R2)]
  API <-- read dashboard --> O[Owner phone<br/>dashboard and reports]
```

| Layer | Choice | Why |
| --- | --- | --- |
| Device app | Vue 3 or React PWA, TypeScript, Vite | One app for counter, staff and owner; installs like an app on Android, iOS and PC |
| Local storage | Dexie (IndexedDB) | Works offline; holds the branch's full event log |
| Styling | Tailwind, Noto Sans Bengali or Hind Siliguri | Fast to build a clean Bangla UI |
| Sync API | Cloudflare Workers with Hono | Free tier covers 100,000 requests a day |
| Central database | Cloudflare D1 (SQLite) | Free tier: 5 GB storage, 100,000 rows written a day |
| Backups | Daily D1 export to Cloudflare R2 | Free tier: 10 GB |
| Barcodes | JsBarcode for labels, scanner in keyboard (HID) mode | No drivers, no native app |
| Auth | Seller PIN on device, owner login for the dashboard | Fast at the counter, safe for the owner |

**Not chosen:** ERPNext (needs an always-on server), Laravel (needs PHP hosting), Rust or Go (no performance problem to solve at this scale).

**Core rule:** every change is an append-only event with a UUIDv7 ID. Stock is never edited directly; it is calculated from events. That keeps branch syncs conflict-free.

## Roles and devices

| Role | Device | Can do | Cannot do |
| --- | --- | --- | --- |
| Seller | Counter tablet or phone + Bluetooth scanner | Open and close own shift, sell, take customer returns | Write off stock, change products, see other sellers' totals |
| Branch manager | Branch tablet or PC | Everything a seller can, plus stock-in, write-offs, distributor returns, transfers, print labels | Change other branches, manage users |
| Owner | His phone (any device) | Everything, all branches: dashboard, reports, products, users, minimum prices | Nothing restricted |

Every event records who did it, on which device, at which branch, and when.

## Core flows

1. **Shift.** Seller enters a PIN, opens a shift with the cash in the drawer, and closes it with the counted cash. The app shows expected cash and the difference.
2. **Sale.** Scan the barcode, then type the agreed price (the cursor moves straight to the price box). Repeat per item, take payment (cash, bKash, Nagad, or due), finish. The listed price shows as a hint only.
   - A price below the item's minimum needs owner approval (pending client answer, see open questions).
3. **Customer return.** Find the sale by receipt or date, pick items, refund at the price actually paid. The item goes back to stock or straight to write-off if damaged.
4. **Stock-in.** Pick the distributor, scan or search items, enter quantity, buying price and expiry date (if any). Optional: print labels right away.
5. **Write-off.** Scan the item, enter quantity, pick a reason: damaged, expired, rats or pests, lost, other (with a note).
6. **Distributor return.** Pick the distributor and items. Record whether they took it back for credit, swapped it, or refused. A refused return becomes a write-off.
7. **Branch transfer.** The sending branch records the transfer out; the receiving branch confirms the transfer in. Stock sits "in transit" until confirmed.

## Data model

Two kinds of data: master records that change rarely, and events that are only ever added. Stock per branch = the sum of event quantities for that item and branch.

**Master records** (owner edits, synced to all devices):

| Record | Key fields |
| --- | --- |
| Branch | id, name, address |
| User | id, name, role, branch_id, PIN hash |
| Product | id, name_bn, name_en, barcode, unit, category, list_price, min_price, active |
| Distributor | id, name, phone |
| Device | id, branch_id, label |

**Events** (append-only). Every event has: id (UUIDv7), type, branch_id, user_id, device_id, created_at, synced_at.

| Event type | Extra fields | Stock effect |
| --- | --- | --- |
| shift_open / shift_close | opening_cash or counted_cash | none |
| sale | sale_id, product_id, qty, unit_price, payment_method, customer (optional) | minus qty |
| sale_return | original sale_id, product_id, qty, refund_price, restock (yes or no) | plus qty if restocked |
| stock_in | distributor_id, product_id, qty, cost_price, expiry_date | plus qty |
| write_off | product_id, qty, reason, note | minus qty |
| distributor_return | distributor_id, product_id, qty, outcome (credit, swap, refused) | minus qty, except refused (logged as a write_off) |
| transfer_out / transfer_in | transfer_id, product_id, qty, other branch | minus at sender, plus at receiver |
| correction | references event_id, reason | reverses that event; events are never deleted |

Mistakes are fixed with a correction event, never by editing or deleting, so the history always adds up.

## Sync and backup

Sync whenever online, with scheduled syncs as a safety net, so a dead tablet loses minutes of sales, not hours.

- **Push:** each new event goes to the server right away when online. Offline events queue in Dexie and push on reconnect.
- **Scheduled sync:** at least twice a day (for example 2 pm and closing time), plus a manual "Sync now" button. A sync status chip always shows the last successful sync time.
- **Pull:** devices pull master records (products, prices, users) and incoming transfers.
- **Idempotent:** the server ignores an event ID it already has, so retries are safe.
- **Server-side rules:** the server re-checks that a user belongs to the branch and role they claim.
- **Backups:** a daily scheduled Worker exports D1 to R2 and keeps 30 days of copies. Check once a month that a backup restores.
- **Device loss:** a new device logs in, pulls the branch's events, and carries on.

## Screens

Design the first two screens in full detail; the rest can be plain forms built from the same components.

| Priority | Screen | Main device | Notes |
| --- | --- | --- | --- |
| 1 | Sale | Tablet, landscape | Scan field always focused; large price input; running total; one-tap payment buttons |
| 2 | Owner dashboard | Phone, portrait | Today's sales per branch, top sellers, low stock, write-offs, last sync time per branch |
| 3 | Seller login and shift | Tablet | PIN pad; open and close shift with cash count |
| 4 | Stock-in | Tablet or PC | Distributor, items, qty, cost, expiry, print labels |
| 5 | Write-off and distributor return | Tablet | Big reason buttons, no typing needed |
| 6 | Products | PC or phone | List, add, edit, min price |
| 7 | Branch transfer | Tablet | Send and confirm |
| 8 | Reports | Phone | Daily sales, stock by branch, seller performance, write-off totals |

**Bangla UI rules:**

- All labels in Bangla; product names show the Bangla name first.
- Numbers in Bangla digits via `Intl.NumberFormat('bn-BD')`, prices with ৳.
- Font: Noto Sans Bengali or Hind Siliguri, at least 16 px for body text, 28 px or more for the price and total.
- Touch targets at least 48 px; buttons, not dropdowns, wherever there are five options or fewer.
- `inputmode="none"` on the barcode field so the on-screen keyboard stays hidden.
- Clear colours: green for done, red only for errors and write-offs.

## Hardware

Per counter: an Android tablet on a stand plus a Bluetooth scanner. Per branch: one device that can print labels.

| Item | Requirement | Per |
| --- | --- | --- |
| Tablet or phone | Android, Chrome, stand, charger | Counter |
| Barcode scanner | Bluetooth, HID (keyboard) mode, works on Android and iOS, charging cradle; 2D if budget allows | Counter |
| Label printer | Works from a browser on a PC, or a Bluetooth label printer that supports Android | Branch |
| Receipt printer | Optional for v1 | Counter |

## Scope, open questions and phases

**Out of scope for v1:** full accounting, VAT, supplier payments and dues, purchase orders, customer loyalty, online store, SMS, receipt printer layouts, multi-company.

**Open questions for the client:**

- [ ] How many branches now, and in 2 years?
- [ ] How many sellers per branch, and do they work shifts?
- [ ] Can a seller sell below the minimum price, or does that need owner approval?
- [ ] Do they sell on credit (due), and do they need customer due tracking?
- [ ] Roughly how many products (SKUs)? Do most already have barcodes, or do we print all labels?
- [ ] Which payment methods: cash, bKash, Nagad, card?
- [ ] Do goods move between branches regularly?

**Build phases:**

- [ ] 1. Spec approved
- [x] 2. Repo created
- [ ] 3. Claude Design mockups: Sale screen and Owner dashboard first
- [ ] 4. Client approval of the mockups
- [ ] 5. Data layer: Dexie schema, event log, stock calculation, tests with fake data
- [ ] 6. Sync API: Workers + Hono + D1, push, pull, idempotency
- [ ] 7. Screens wired to the data layer, in priority order
- [ ] 8. Pilot in one branch for one week, then roll out
