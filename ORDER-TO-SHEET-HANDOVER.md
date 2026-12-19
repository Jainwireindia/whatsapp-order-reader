# Order to Sheet — handover (v6.3.6, 19-12-2026 · server v3)

## v6.3.6 (19-12-2026) — Read orders shows it is working (built in the Logistics Desk chat)
- Paul: after pressing Read orders nothing showed for 2 s+, so he pressed again.
- Cause: `parseOrder` set the button disabled + "Reading order..." and read straight away on the main thread, so the browser never drew it; clicks made meanwhile were queued and ran once the button came back, reading the order again (test: 60-order paste, 3 clicks → first painted frame already "Read orders", 23 s for three reads).
- Fix: `reading` guard; the button itself shows a spinner "Reading…" (`.oea-btn.busy`), `requestAnimationFrame` + 40 ms before reading so it is drawn, and the button comes back 400 ms after the end so a queued click lands on a disabled button. Same test: spinner in the first frame, one read (8.7 s).
- Note: this file's older history stops at v5.12; v5.13 = v6.3 (renamed 02-12), v6.3.1-v6.3.5 are in the Logistics Desk handover / other chats.


Single-file HTML tool `order-entry-tool.html` (Jain Wire Netting Corporation). Turns WhatsApp order text and photos into Google Sheet ledger rows, checked against the Master List.
- Deliver only as a plain .html file (sent in chat as `index.html`, or saved straight into the repo folder when the PC is connected: D:\Github Repository\whatsapp-order-reader on the laptop, E:\Github Repositories\whatsapp-order-reader on the home PC; Paul pushes with GitHub Desktop). Working copy + this note: D:\Claude Projects\Whatsapp Order Reader.
- Bump TOOL_VERSION each release (shown at the bottom of the ☰ menu, date as DD-MM-YYYY): fix → v5.12.1, feature → v5.13.
- Published on GitHub Pages: jainwireindia.github.io/whatsapp-order-reader/, served as `index.html`. Claude cannot read the raw HTML from GitHub or the Google Sheet; read the repo folder on the PC, or Paul attaches `index.html` and a Sheet export.

## v5.12 (2026-12-01) — routes shown with every party name
- Standing rule from Paul: wherever a party name is shown, its routes are shown with it, in smaller but noticeable letters.
- Read result table: under each known party name, "Routes: Tvm, Alpy" (`.oea-party-routes`, accent colour, 12px bold). A known party with no routes shows "No routes set - add them in Party Master" in orange. A party not in the list shows nothing (its "+ routes" picker is there). Updates when the name is changed and after any Master List change (`paintPartyRoutes`, `paintAllPartyRoutes` called from `renderMasterLists`).
- CHECK PARTY "fits more than one" lists each candidate with its routes (`partyWithRoutes`).
- Already showing routes: Party Master (route pills under the name), Duplicates page, delivery-location line.

## v5.11.1 (2026-11-26) — a name or variant ending like a quantity
- Paul's report: "Fair Traders Parathode / First MS wire-100kg" → "fits more than one product (First MS Wire / First MS Wire 25x1kg box)".
- Cause: the variant "first ms wire 1kg" (on First MS Wire 25x1kg box) went through `extractQty` like an order line → spelling "first ms wire" + qty 1 kg, the same as First MS Wire's own name, so matchSpec's exact step found two.
- Fix (createParser, `feats`): when extractQty finds a quantity in a name/variant, the full text is the product's own spelling and the shortened form is only `derived`. Now "First MS wire-100kg" → First MS Wire; "First ms wire 1kg - 2 box" → First MS Wire 25x1kg box (before: not found).
- Checks: 172 saved order lines, 0 changes; every name/variant read back as its own item: 40 → 39 misses (one more right, none worse).

## v5.11 (2026-11-26) — changed item names
Paul's report: an item name changed from GI ch to Tata ch still showed as GI on the day's loading list.
- Checked: Send to Logistics Desk and Copy this block take the boxes exactly as they are. Save flagged, Refresh routes, going to a Master page and back, reading more orders, and reloading all keep the typed name. Logistics Desk's tray/paste keeps the item text as sent. No variant turns a typed Tata name back into GI (the only cross-brand variants point GI → Tata). **Not reproduced.** Likely causes: the block was copied before the change (✓ Copied stayed on), it was sent from another device or by another person, or the GI line was an older order of the same party.
- Fixed loopholes found (`onItemNameChange`, `paintWas`, `headerOfRow`):
  - A changed name that is a Master List product or variant now brings that product's weight per unit. Before, it kept the old item's weight (e.g. GI 3ft 18.5 kg on a Tata 4ft line). A name not in the Master List keeps the old weight, with an orange note to check it.
  - The reader's name stays under the box as "changed · was: …" (`data-read-as`, kept through regroup and reload).
  - Changing anything in a block already copied clears ✓ Copied and warns to copy again and paste over the old lines.
  - Send first finishes a box still being typed in, and the Sent message lists the changed names ("party: old → new").

## v5.10 (2026-11-24) — photo of a printed bill → item / qty cells
- Photo mode, step 3: when the read text looks like a bill (≥ 2 lines ending in "number unit": NOS, ROL, KG, PCS, BDL, BOX, SHEET…), the text box is replaced by a grid **Item | Qty | Unit | Left out** (button "Arrange into item / qty cells" does it by hand; "Show the plain text instead" goes back). Read orders still reads the text box, which the grid keeps filled as "item - qty unit" lines.
- `splitBillLine()`: row number at the start and numbers after the quantity (rate, amount) go to **Left out**; heading lines ("# Particulars Qty") go to **Lines left out** at the bottom; each has **add back**. The last "number unit" is the quantity, so "18.500KG 10.000 ROL" keeps 18.500KG in the item. OCR fixes: "27%27%*2.2" → 27*27*2.2, "4°"/"5\"" → 4'/5'. Units mapped: ROL → roll, NOS → nos, PCS → pc, BDL → bundle.
- `billItemGuess()`: a bill line with the mm size in brackets ("WELD MESH GI HVY 1/2*1/2-5' (17*17*2MM)") is turned into the Master List wording ("17x17x2mm 5ft"; sheets "40x40x3.2mm 12x5"; chain link "gi chain link 65x65x2.5mm 5ft"; LT → lite) — used only when it reads as exactly one item and the bill wording does not. The bill wording stays in Left out with **use this instead**.
- Tested on Paul's 24-11 bill photo text: 7 of 8 lines read (the "WELD MESH LT (MS) 2*2 5' 18.500KG" line has no mm size and no matching item).

## v5.9 (2026-11-16) — brackets, families, Duplicates page, background Sheet sync, layout
**Reader**
- **Brackets in a product name / variant** (createParser, `names` → `feats` with `derived`):
  - `Tata Wire 2mm (14g)` — same size in the other unit: also read as "Tata Wire 2mm" and "Tata Wire 14g".
  - `(2.8kg)`, `(50kg roll)`, `(80gsm)` — packing note: also read without it.
  - Anything else — `(black)`, `(lite)`, `(heavy)`, `(3mm hole)`, `6mm (5.5mm)` — is part of the item.
  - A product's own plain variant always beats a derived spelling (`matchSpec` exact).
- **Bracket or words after the quantity** (`extractQty` returns `tail` + `baseSpec`): "…-2 (black)", "-1(6mm)", "- 5 heavy" join the item; a remark ("- 5 urgent", "(today)") is dropped.
- **Family** (`famWords`, `famHeading`): "Tata wire" / "14g-50kg" / "12g-50kg" → both Tata; under a heading a bare size is never read as another product.
- "- 5 sheets" is a count; "- 5." reads.
- Earlier fixes: v5.8.1 head tags; v5.8.2 chat word "new" in a shop name; v5.8.3 a wording on two parties stays orange; v5.8.4/5.8.6 sheet size carried to a bare "12×4"; v5.8.5 "…x3 H-3,4-3"; v5.8.7 "-1(6mm)".

**Duplicates page** (☰ menu → Duplicates): codes `alias`, `same`, `spelling`, `twin`; buttons Keep this + merge, Remove the variant, Open in Master, They are different — hide this (`oea-dup-hidden-v1`), Undo.

**Save**: background Sheet sync (`startSheetSync`, `syncRound`, `queueSync`, `rebaseOnSheet`, `quietMoment`); Save & back returns at once; pill shows progress, click to retry a failed sync; closing warns while unsaved or syncing.

**Layout**: every box has a heading; Search and Create new are separate in Item / Party Master, Create has optional variants (+ Bundle / possible routes); a variant used by another entry is refused; Remove has Undo; bulk add doesn't invent tabs; `normalize()` keeps decimals and fractions; "(2 of 2)" parts never learned; Send refuses qty 0 / no date.

**Open question for Paul**: "Diamond" heading + "2x2x12x5 -1(6mm)" reads as Diamond Sheet 2x2x12x5 6mm, not 65x65x4.8mmx12x5.

## CLT&KNR (12-11-2026)
- Paste files given: Tab + Possible routes for 881 parties (KNR/KSGD → Above CLT · Knr; WYD → Above CLT · Clt; Knr; north Calicut → Above CLT · Clt; Knr; other CLT → Below CLT · Clt; MLPM → Below CLT · Mlpm; PKD → Below CLT · Mlpm; Tsr; TSR → Below CLT · Tsr; 137 blank), Setup rows (routes Clt, Knr, Mlpm, Tsr), cleaned names, 23 duplicate rows. The Above/Below CLT split was a guess — not confirmed.

## v5.8 (2026-10-18) — Delivery words in Setup · server v3
- Setup → Reading words → **Delivery words** (`master.words.delivery`), reader builds `DELIVERY_AT`. Phrase entries; an entry ending in ":" or "-" needs that mark; longest first.
- Server v3: Words tab Kind "Delivery word"; `features` = ['locations','deliveryWords'].

## v5.7 (2026-10-18) — delivery locations (for Logistics Desk 3.0) · server v2
- Reader `deliveryOf()`; `party.locations = [{name, tab, possibleRoutes, aliases}]`; "Delivery - <place>" row under the party; complete location files the block under its tab; incomplete → orange; blocks merge only with the same date, party and location.
- Output: party row column B = location routes; flat copy puts "Delivery - Place" in an 8th column; Logistics Desk 3.0 reads `PARTY @ PLACE`.

## v5.6 (2026-10-12) — Logistics Desk tray
- Send to Logistics Desk → localStorage `jw-tray-v1` (receipts `jw-tray-receipts-v1`); working table kept in `oea-working-table-v1`.

## Google Sheet sync (order-to-sheet-server.gs v3, bound to the spreadsheet)
- Script Properties: `LOCATIONS = EKM=pass1; CLT&KNR=pass2`, `DAILY_LIMIT`.
- Tabs: Items, Words, Log, `Parties - <loc>`, `Setup - <loc>`.

## Paul's open items
- Push v5.12 with GitHub Desktop (footer shows v5.12 · 01-12-2026).
- Optional: the variant "first ms wire box" sits on First MS Wire (the 25 kg bundle), not on the 25x1kg box item — check it is meant that way.
- Decide the "Diamond" heading question.
- Item data: remove "5ft" from Gi Pvc 12mm Green 4ft; remove "SOUTH WIRE, KOLLAM" from SOUTH INDIA TRADING COMPANY KANJIRAPALLY (if still there); add "p sheet = perf sheet" to Item spellings; remove "packed" from Common item words.
- CLT&KNR: confirm the Above/Below CLT split, paste the files, delete the 23 duplicate rows.
