# Which way is your parcel going? The last two letters tell you

International post is one of the few places where the tracking number itself tells
you the direction of travel — and reading it wrong is why people wait for the
wrong thing to happen next.

## The format

Most international postal items use the UPU **S10** standard: two letters, nine
digits, two more letters, 13 characters in total — for example `EN123456789JP`.

The **last two letters are a country code, and they name the postal operator that
ISSUED the number** — in other words, where the item was posted. They do *not*
name the destination.

That single fact decides what the rest of the history will look like.

## Outbound: the number ends in the sending country's code

An item posted in Japan carries `…JP`. Its history reads:

1. Posted / collected, then sorted, in Japan.
2. **"Dispatch from outward office of exchange"** — the formal hand-off out of the
   country, naming a Japanese international office (Tokyo Int and Osaka Int are
   the usual ones).
3. A gap. The flight and the hand-over are not scan points, so several quiet days
   here are normal.
4. Lines written by the **receiving** side: arrival, that country's import
   customs, then its own delivery network.

The word to look for is **outward**. If you see it, the item has left — stop
waiting for more scans from the origin country and start watching for the
destination's first arrival line.

## Inbound: the number ends in someone else's code

An item posted in China and delivered in Japan carries `…CN`, not `…JP`. The
history opens in the sending operator's language (often Chinese), and switches to
standard postal English at **"Arrival at inward office of exchange"**, naming the
receiving country's office.

The word here is **inward**. Everything before that line was reported by the
country the item came from; everything after it belongs to the receiving post.

## Outward vs inward — the one-word test

| you see | the item is | next line comes from |
|---|---|---|
| Dispatch from **outward** office of exchange | leaving the origin country | the destination country, after a gap |
| Arrival at **inward** office of exchange | arriving in the destination country | the destination's own delivery network |

Both lines name an office in the country doing the handling, which is why they
look so similar at a glance. The direction is carried by that one word.

## Why this matters when you ask for help

The advice for the two directions is different, and the wrong half is useless:

- Waiting on an **outbound** item: the customs step that affects you is in **your**
  country, not the sender's. Japanese customs never touches a parcel leaving Japan.
- Waiting on an **inbound** item: *"Held by import Customs"* is the longest pause
  and is routine. It is followed by a line saying the item was returned from
  customs, then the delivery leg.

A prefix note, since it gets confused with the suffix: the **first** two letters
describe the *service*, not a place. `E…` is EMS and express classes, `L…` is
tracked parcels and packets, `R…` is registered mail, `C…` is parcel post.

## Checking one

Paste the number into a universal tracker such as
[24hTrack](https://www.24htrack.com) — it detects the carrier from the number, and
on international post it keeps both halves of the chain, the origin lines and the
destination country's lines, on the same number. Free, no sign-up.

Related: [customs is two lines](customs-is-two-lines.md) ·
[how many scans a parcel gets](how-many-tracking-scans.md)
