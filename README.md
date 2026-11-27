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

## Printer setup (3-inch / 80 mm thermal)

The app sends plain text. How it reaches the printer depends on the device.

**Android phone:** pair the printer in Bluetooth settings, install **RawBT** from the Play Store,
pick the printer and paper 80 mm in RawBT, print RawBT's test page. In the app: Settings →
*Print using: RawBT app*, *Paper width: 80 mm*. Allow Chrome to open RawBT the first time.

**Windows laptop:** Windows must see the printer as a printer. Easiest is a USB cable plus the
printer's Windows driver (often called "POS-80"). Over Bluetooth, pair it, install the driver and
point it at the Bluetooth COM port. Print a Windows test page first. In the app: *Print using:
System print dialog*, *80 mm*. In Chrome's print dialog choose the thermal printer, Margins: None,
Scale: Default, and untick Headers and footers.

Receipts use "Rs" rather than the ₹ sign, because most thermal printers can't print ₹.

## Tonight's checklist (27 Nov)

1. Settings: business name, address/event line, GSTIN and GST % (or 0), whether menu prices
   already include GST, bill prefix (EV2811-; change it for every future event), footer. Paste the event menu (`Name, Price`, `# Section`).
   Save, and check that no lines were skipped.
2. *Print price list*: this checks the printer, and it's your Plan C sheet.
3. Do a ₹1-style test order end to end: Charge → Pine Labs Payments app → Save → receipt prints.
4. Close Chrome completely, turn on aeroplane mode, reopen the app. The menu and test order must still be there.
5. Summary → *Items CSV* and *Orders CSV*: check that the files download and open.
6. Settings → **Clear all orders & restart numbering** so the event starts at order 1
   (it downloads a backup first).

## During the event

- **Discount** (in the cart): % or ₹ off this bill before GST. It shows on the receipt and in the summary.
- Every bill prints a **kitchen copy** (KOT) as a second slip. Turn it off in Settings if not needed.
- The receipt and kitchen copy carry an **Order No** (the bill serial). Call orders out by that number.
- **Charge** shows the amount in large text. Type it on the Pine Labs machine and wait for the success slip.
  Only then tap **Payment received · Save** (UPI is preselected; Card/Cash are one tap).
- A wrong bill? Orders → **Void** (it stays visible, marked VOID, and is left out of totals).
  Refund on the Pine Labs machine separately.
- Keep only **one** browser tab of the app open.
- Every few hours: Summary → **Backup (JSON)**.

## Manager PIN and records

- The first time you open **Settings**, the app asks you to create a 4-8 digit manager PIN. The PIN is needed to
  open Settings, void or restore a bill, restore a backup, and clear all orders.
- The PIN is stored scrambled on this device only. If you forget it, it cannot be reset from inside the app.
- Settings → *Activity log* lists every void, restore, clear, settings save, backup and wrong PIN, with the time.
- After every 25 bills, a yellow bar asks you to download a backup. Do it: it protects the bills if the browser data is cleared.
- If the app ever shows a red "Something went wrong" bar, tap **Download emergency backup**, then reload.
  Settings → Restore from backup accepts that file.

## End of day

Summary shows order count, totals by UPI/Card/Cash, GST, and items sold.
*Items CSV* gives item-wise quantity and amount for entering into Petpooja. *Orders CSV* has every line of every order.
