# Greenfeast Event POS (Plan B)

**Live:** https://jsamarth729-cell.github.io/greenfeast-event-pos/

A one-page billing app for a tab or laptop. Pick items, tap **Charge**, type the amount
into the Pine Labs Payments app, tap **Payment received · Save**, and the receipt prints.
Everything is saved on the device (localStorage), so a refresh or a closed tab loses nothing.

Files: `index.html` (the app), `sw.js` + `manifest.webmanifest` + `icon.svg` (offline cache and
"Add to Home screen"). `.claude/launch.json` is only for local testing.

## Getting it onto the Android tab

**Hosted (recommended):** put the four files on an https host such as GitHub Pages. Open the URL
once in Chrome on the tab with internet, then use ⋮ → *Add to Home screen*. After that it opens
with no internet at all.

**Without hosting:** copy the folder to the tab and open `index.html` in Chrome. Test tonight
that orders are still there after you close and reopen Chrome. If they aren't, use the hosted route.

**Laptop:** double-click `index.html`. Works offline. Set *Print using → System print dialog*.

> If you change `index.html` after hosting it, change `VERSION` in `sw.js` too (e.g. `gfpos-v2`),
> otherwise the tab keeps showing the old copy.

## Printer setup (58 mm Bluetooth, Android)

1. Pair the printer in Android Bluetooth settings.
2. Install **RawBT** from the Play Store. In RawBT, choose the printer and print its test page.
3. In the app: Settings → *Print using: RawBT app*, *Paper width: 58 mm*. Optionally tick
   *Print automatically when an order is saved* and *kitchen copy*.
4. The first time you print, Chrome may ask to open RawBT. Allow it.

Receipts use "Rs" rather than the ₹ sign, because most thermal printers can't print ₹.

## Tonight's checklist (27 Nov)

1. Settings: business name, address/event line, GSTIN and GST % (or 0), whether menu prices
   already include GST, order prefix, footer. Paste the event menu (`Name, Price`, `# Section`).
   Save, and check that no lines were skipped.
2. *Print price list*: this checks the printer, and it's your Plan C sheet.
3. Do a ₹1-style test order end to end: Charge → Pine Labs Payments app → Save → receipt prints.
4. Close Chrome completely, turn on aeroplane mode, reopen the app. The menu and test order must still be there.
5. Summary → *Items CSV* and *Orders CSV*: check that the files download and open.
6. Settings → **Clear all orders & restart numbering** so the event starts at order 1
   (it downloads a backup first).

## During the event

- **Charge** shows the amount in large text. Type it on the Pine Labs machine and wait for the success slip.
  Only then tap **Payment received · Save** (UPI is preselected; Card/Cash are one tap).
- A wrong bill? Orders → **Void** (it stays visible, marked VOID, and is left out of totals).
  Refund on the Pine Labs machine separately.
- Keep only **one** browser tab of the app open.
- Every few hours: Summary → **Backup (JSON)**.

## End of day

Summary shows order count, totals by UPI/Card/Cash, GST, and items sold.
*Items CSV* gives item-wise quantity and amount for entering into Petpooja. *Orders CSV* has every line of every order.
