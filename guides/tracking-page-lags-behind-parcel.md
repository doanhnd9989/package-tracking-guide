# Your tracking page is behind your parcel

A tracking page is not a live view of your box. It is a list of messages that have
already been published, so it always trails the parcel by some amount. On delivery
day that gap is the single commonest reason people think a tracking service is
broken — the page still reads *out for delivery* while the parcel is already at
the door.

## Why the gap exists

Nothing on an ordinary parcel broadcasts its position. Every line in a tracking
history was produced by somebody scanning a barcode or typing an entry, and it
becomes visible to you only after three separate things have happened:

1. **The scan is taken.** A handheld, a depot sorter or a driver's app records it.
2. **The carrier publishes it.** The device has to reach the network, and many
   rounds upload in batches — when the driver returns to signal, finishes a block,
   or gets back to the depot. Until then the scan exists only on the device.
3. **Whatever page you are reading asks for it.** A carrier's own site reads its
   own database; any other tracking page re-reads the carrier on a schedule.

Step 1 happens at the parcel. Steps 2 and 3 happen afterwards. That ordering is
why the page is behind, and it cannot be engineered away by any tracking site.

## What that looks like on delivery day

- The page reads **out for delivery** all afternoon while the box is already on
  your step. The driver's scan happened; it has not been uploaded yet.
- The page then jumps **straight to delivered, with a time that has already
  passed**. That is normal: the delivered line usually carries the time the scan
  was *taken*, not the time it was published. Nothing was hidden from you — the
  record simply caught up with reality.
- Several parcels on the same round can all appear at once for the same reason.

## How far behind is normal — and why nobody can honestly give you a number

You will see tracking sites quote an average publication delay. Treat those with
suspicion, including from us. Any site that is not the carrier can only measure
*when it first saw a scan*, which is the carrier's publication delay **plus that
site's own refresh interval**, and the two cannot be separated from the outside.
A site that re-reads a carrier every few hours will "measure" a publication delay
of a few hours no matter how fast the carrier actually is.

So the useful rule is about shape, not minutes:

| what you see | how to read it |
|---|---|
| Page hours behind on delivery day | Ordinary. Check the doorstep, the porch, the mailroom, the neighbours before anything else. |
| Delivered line appears, nothing is there | Give it to the end of the next day — some networks scan delivered at the depot before the final drop — then contact the seller. |
| Several days of silence *after* the parcel reached your country | Worth raising. The parcel is in a local network that should be scanning. |
| Silence while the parcel is in customs or in the air | Expected. There is nothing to scan in a sealed container or a cargo hold. |

## What actually helps

- **Re-read, don't refresh.** Reloading the page does not ask the carrier again on
  most sites. Use the re-check or force-refresh control if the site offers one.
- **Judge by the last scan's type, not its age.** "Departed origin country" going
  quiet for four days means something very different from "arrived at local depot"
  going quiet for four days.
- **Ask the seller, not the carrier.** The seller holds the shipping contract and
  can open an investigation; most carriers will not open one for a recipient.

---

*Maintained by [24hTrack](https://www.24htrack.com), a free multi-carrier package
tracker covering 3,200+ carriers. Paste any tracking number and the carrier is
detected automatically — no account needed. CC BY 4.0.*
