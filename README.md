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

- **Discount** (in the cart, beside Coupon): % or ₹ off the total the customer sees, GST included. It shows on the receipt and in the summary.
- **Bill and Print** prints the bill and the **kitchen copy** (KOT) together, one after the other. Turn the kitchen copy off in Settings if not needed.
- The receipt and kitchen copy carry an **Order No** (the bill serial). Call orders out by that number.
- **Charge** shows the amount in large text. Type it on the Pine Labs machine and wait for the success slip.
  Only then tap **Payment received · Save** (UPI is preselected; Card/Cash are one tap).
- A wrong bill? Orders → **Void** (it stays visible, marked VOID, and is left out of totals).
  Refund on the Pine Labs machine separately.
- Keep only **one** browser tab of the app open.
- Every few hours: Summary → **Backup (JSON)**.

## Event setup (The Winter Flea)

The menu, bill prefix (WF1-), event line, 5% GST included in prices and kitchen copy are in `EVENT` at the top of the script in
`index.html`. They load once on each device when it gets app version 12, replacing the last event's. Old bills, the PIN and all
other settings stay. After that, change them in Settings. For the next event, change `EVENT` and give it a new `id`.

To start again at Order No 1 without deleting bills: Settings → **Restart numbering, keep bills**. It needs a bill prefix that has
no bills yet, because two bills must never share a number.

## Coupons (The Winter Flea)

- Offer: 10% of the total the customer sees (GST included), up to Rs 100. One coupon per bill, not combined with a discount.
- Setup: Settings → *Coupons* → type the staff key → **Test connection**. The key stays on that device only. It is not in
  backups, CSVs, receipts or the log, so type it again on every tablet. Never put it in this repository.
- Billing: **Coupon** → type the code → **Check** → **Apply**. The code is marked used only when the bill is saved, after the
  bill is safely on the device. Preview and Back use nothing up.
- No internet or no reply: check the code by hand. A manager applies it with the PIN (the button shows at once, or after 4 seconds on a slow connection). It is sent when the internet is back.
- Blue bar: a coupon is still waiting to be marked used. It retries by itself. Red bar: a coupon was refused after the bill
  was saved (for example, used on another bill). Tap *Show*, then *Mark seen* with the manager PIN.
- Voiding a bill does not give a used coupon back.
- More than one tablet: give each its own bill prefix (e.g. WF1- and WF2-). The same bill number on two tablets would hide a
  coupon used twice.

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
