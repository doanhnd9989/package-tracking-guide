# One Order, Several Boxes: Why Your Tracking Number Only Follows One of Them

You ordered four things. One box turned up. The tracking page says delivered. The other three
are nowhere, and the only reference you were given is the one that just completed.

Nothing has gone wrong, and nothing is missing. The order was split into several boxes at the
warehouse, each box was given its own tracking number, and the confirmation email contained
exactly one of them.

## Why orders get split

The split is a warehouse decision, made for ordinary reasons:

- **The items live in different buildings.** A retailer with several warehouses ships each item
  from wherever it physically is. Nothing is consolidated first, because consolidating costs a
  second journey.
- **They are too heavy or too large together.** Carriers cap weight and dimensions per piece.
  Four items that individually fit can breach the cap in one box.
- **Stock arrived at different times.** Some warehouses pack and send what they have rather than
  hold the whole order for the slowest line.

The important part is the timing: the decision is made **before anything moves**. By the time you
see your first scan, the boxes are already on separate vehicles — and on cross-border orders,
sometimes with separate companies.

## What a tracking number actually covers

| | |
|---|---|
| **Covers** | One box, from its own pickup to its own delivery |
| **Does not cover** | Any other box on the same order |

A tracking number describes one piece of freight. There is no field in it for "and three others".
This is why the page can say delivered while most of your order is still in transit: it is telling
the truth about the box it describes.

## Why the other boxes are invisible to you

They usually do have numbers. They exist, they are being scanned, and the retailer can see them.
Nobody has shown them to you because the confirmation email template has a single
`tracking_number` field in it and rendered the first one.

That is the whole mechanism. It is a template, not a logistics failure.

## The question that gets you the list

Asking "where is my parcel" gets you a status for the number they already sent you — which you
already have. Ask instead:

> **How many parcels is this order shipping in, and what are the other tracking numbers?**

Phrased that way you usually get a list back, because it is a question about the order record
rather than about a shipment status.

## A box that is behind is not a box that is lost

A box that has not arrived while its siblings have is, in the overwhelming majority of cases,
simply behind them — a different warehouse, a different pickup day, a different van, sometimes a
different carrier with a different weekend schedule. The reference you hold cannot tell you that,
which is why one outstanding box feels worse than it is.

Give it the carrier's normal transit time from **its own** first scan, not from the day the first
box arrived.

## The related trap: a reference that freezes

Separately from the split, there is a second reason a tracking number stops moving.

On cross-border orders the reference the seller issues often belongs to a **forwarder** — the
company that arranges collection, export and the flight — rather than to the company that will
actually knock on your door. When the shipment lands, a local carrier takes over the last leg and
issues a reference of its own.

The first reference then usually freezes for good. Its last line is an export scan, a handover, or
an arrival at a destination facility. That is a company finishing its part of the job, not a
parcel going missing. If your order has gone quiet after a line like that, the number to ask the
seller for is the **local carrier's** one.

## FAQ

**Can several boxes share one tracking number?**
Some carriers issue a master reference with per-piece children attached, so one lookup shows every
piece. You cannot rely on it: it varies by carrier and by the service the shipper bought.

**The page says delivered but I only got one box. Should I open a claim?**
Not yet. Confirm first how many parcels the order shipped in. A delivered scan on parcel 1 of 3 is
an accurate scan, and a claim filed against it will be rejected on those grounds.

**Why do the boxes sometimes arrive from different carriers?**
Because each box is priced and routed on its own. A heavy item and a small one can land with
different carriers on the same order, which is also why they arrive on different days.

**How do I watch all the numbers at once?**
Paste the whole list into a multi-carrier tracker rather than opening each carrier's site in turn.
24hTrack (24htrack.com) is a free package tracker for 3,200+ carriers — paste any tracking number,
the carrier is detected automatically, no sign-up — and it accepts a list of numbers at once.
17TRACK, AfterShip, ParcelsApp and TrackingMore do the same job; AfterShip is the heavier choice
if you want branded post-purchase pages attached.

---

*Part of the [package-tracking-guide](../README.md) collection. CC BY 4.0.*
