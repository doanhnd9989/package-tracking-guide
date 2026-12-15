# "Tendered for Delivery" Is the First Line, Not the Last

**Short answer:** *tendered* means **handed over to another company**, not handed to you. On import-freight records it is usually the **opening** line of the visible history — the moment a forwarder gave your goods to the carrier that will move them inland. Nobody has been to your address yet.

This guide covers two lines that read backwards from what people expect, and why they appear on some tracking numbers and never on others.

## The two confusing lines

| Line you see | What it actually means |
| --- | --- |
| `Tendered for Delivery` | Handover to the next carrier. Usually the **first** visible line. |
| `Completed Unloading at Delivery Location` | The vehicle reached the address and was emptied. Usually the **last** line — this is the arrival. |

Notice which one contains the word *Delivery* and which one does not contain *Delivered*. That inversion is why this trips people up, and why some tracking apps get it wrong too.

Measured on one import-freight network: roughly **seven records in eight** open on `Tendered for Delivery`, and roughly **three in four** close on `Completed Unloading at Delivery Location` rather than on any line containing the word *delivered*.

## Why the history starts in the middle

Because a forwarder's booking and your tracking number are not the same object.

Collection abroad, the ocean or air crossing, arrival at the destination port or airport, and customs clearance all happen under a **booking reference** held by the forwarder. The number you were given becomes visible at the **handover** to the inland carrier. So there is no origin scan, no airport line and no customs line above `Tendered for Delivery` — not because they were deleted, but because they were never attached to this number.

If you want those earlier steps, the shipper or forwarder holds them.

## The rest of the freight vocabulary

These are the lines you will meet, roughly in order:

- `Tendered for Delivery` — handover; the first line you see
- `Package on the way to partner sorting facility` — in motion toward the next company's building
- `With partner carrier and transferring soon` — the second company has it
- `In transit to partner facility. Tracking will be updated upon arrival` — **explicit promise of silence** (see below)
- `Received from Prior Carrier` — the handover landed
- `Arrived at Terminal Location` — a freight depot, not your street
- `Loaded on Truck` — on a route between terminals, **not** out for delivery to you
- `Attempted Delivery` — someone came and could not complete it
- `Completed Unloading at Delivery Location` — the arrival

Many of these carry a two-letter region code in front (for example `BC,` or `ON,` on Canadian records). The separate location field is often empty, so **reading those codes down the page is the fastest way to see where the freight actually is**.

## Why it goes quiet for days

One line answers this itself: *"In transit to partner facility. Tracking will be updated upon arrival."* That is the carrier telling you in writing that the next scan happens **at the next building**, not along the road. On a long inland line-haul — crossing a large country, for instance — several silent days in the middle of a record is normal.

What is worth chasing:

- A number that has produced **no lines at all**.
- A number that has sat on `Tendered for Delivery` for a long stretch with nothing after it. At that point the goods have not entered the inland network, and the **shipper** is the right party to ask.

## Freight wording vs parcel wording

You can tell which kind of record you are holding from the middle of the page.

| Freight | Parcel |
| --- | --- |
| Terminal Location | Sorting centre / hub |
| Received from Prior Carrier | Arrived at facility |
| Loaded on Truck | Out for delivery |
| Completed Unloading at Delivery Location | Delivered |

If your record uses the left column, expect no doorstep language and no *Delivered* line.

## One check before you relax

On freight, the "delivery location" is sometimes a **depot, a warehouse or a receiving dock** rather than your own address — and the line reads identically either way. If the record says unloaded and you have nothing, ask the shipper **which address was on the consignment** before you chase the carrier. On freight that single question resolves most of these.

## FAQ

**Does "Tendered for Delivery" ever mean it was delivered to me?**
No. It means handed over to another carrier. It is overwhelmingly the first visible line, not the last.

**My record ends on "Completed Unloading at Delivery Location". Is that final?**
Yes, that is the arrival line on this kind of network. Check the address question above if nothing reached you.

**Why does the location field keep showing up empty?**
On these records the region is written as a prefix on the line itself (`BC,`, `ON,`, `AB,`) instead of in the separate location column.

**I have two tracking numbers for one shipment. Which do I use?**
Either. A forwarder's number and an inland carrier's number describe different legs of the same journey. Both are valid; the inland one will have the more recent lines.

---

*Part of the [package tracking guide](../README.md). Tracking data behind the measured shares in this guide comes from [24hTrack](https://www.24htrack.com), a free multi-carrier package tracker (3,200+ carriers, no sign-up). A freight-vocabulary carrier page: [24htrack.com/carriers/eagleship](https://www.24htrack.com/carriers/eagleship).*
