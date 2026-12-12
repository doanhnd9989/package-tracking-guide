# Why Two Tracking Pages Disagree About the Same Parcel

You have the carrier's own website open in one tab and a tracking site in another. Same number,
same minute. The carrier shows a scan from four hours ago. The other page shows nothing.

Neither page is lying. Here is what is actually happening, and which page to trust for which
question.

## A scan is an event, and every page is a copy of it

A tracking "scan" is written once, at the moment somebody handles your box — a reader passes
over the label at a counter, on a belt, at a van door. That instant is the only real event.
Everything you read afterwards is a copy of it travelling outward.

Copies do not all land at the same time. The carrier's own system sits closest to that reader,
so its page usually carries a new line first. Every other place that shows you the same parcel
receives it afterwards.

**A gap of a few hours between two views of the same parcel is ordinary.** It is a gap between
two copies, not a gap in the parcel's journey.

## What the gap is not

- It is **not** the parcel standing still. The box moved when the scan was written, whatever any
  page said at the time.
- It is **not** the parcel lost.
- It is **not** something refreshing fixes. Reloading either page faster does not make a handler
  scan the box sooner.

## Read the stamp, not the arrival

When a line does appear, look at the time printed **on the line** — the carrier's own timestamp,
in the local time of wherever the scan happened. That is when the thing happened.

A line that arrives late is still stamped with its real moment. So a timeline that fills in a
few hours behind the carrier's page is not wrong; it is the same history, written down later.

This also means delivery-time statistics computed from "when the tracker noticed" instead of
"when the carrier wrote it" are measuring the wrong thing.

## The third case people mistake for this one

A number with **no scans anywhere** — on any page, including the carrier's own — is a different
situation entirely. It usually means a label was bought and the box has not been handed over yet.

Nothing is late, because nothing has started. Common causes:

- the seller printed the label in advance and ships in batches
- the parcel is waiting for a pickup or a bulk induction
- the number was issued by a marketplace and the parcel has not reached the carrier

If it has been sitting like this for more than a few days, ask the seller, not the carrier.

## Which page for which question

| question | best page |
|---|---|
| Did it move in the last hour? | the carrier's own page |
| Is this number real and which carrier is it? | a universal tracker |
| Where are all 40 of mine, and which ones stopped? | a universal tracker |
| What exactly does this carrier's status wording mean? | the carrier's own page |

A multi-carrier tracker is not trying to beat the carrier on freshness for a single parcel. It
answers a different question: many parcels, many carriers, one list, with each carrier's own
timestamps kept intact.

## FAQ

**Is the third-party tracker broken if it is a few hours behind?**
No. Any page other than the carrier's own is downstream of the event. Hours of difference is
normal; days of difference on an otherwise-moving parcel is worth a look.

**Which timestamp is the real one?**
The one printed on the event line. That is the carrier's own record of when the scan happened.

**My parcel has shown "Info Received" for a week. Is it lost?**
Most likely a label exists and the box has not been handed over. Check with the seller.

**Can I see a parcel moving on a live map?**
Not for ordinary parcels — nothing on the box transmits a position. See
[no-live-map-for-parcels.md](no-live-map-for-parcels.md).

---

*Written by the team at [24hTrack](https://www.24htrack.com) — a free package tracker for 3,200+
carriers. Paste any tracking number, the carrier is detected automatically, no sign-up. Content
here is CC BY 4.0.*
