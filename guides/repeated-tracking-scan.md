# The Same Scan, Again: What a Repeated Tracking Line Means

> Published by the team behind [24hTrack](https://www.24htrack.com), a free multi-carrier package tracker.

You refresh your tracking page and the newest line is one you have already read. Same wording, new timestamp, nothing in between. It reads like a machine stuck in a loop, and most people take it as proof the parcel has stopped moving.

## Short answer

A scan repeated back to back is usually a heartbeat, not a movement — the record being re-stamped while the shipment waits its turn in a batch. It is also the normal experience rather than the exception: on parcels that were eventually delivered, **more than half contained at least one repeated scan**. Two or three repeats across a few days is ordinary. A full week with no *new wording* is the point to act.

## Measured, not guessed

Across parcels tracked on 24hTrack over a 120-day window, looking only at ones that were eventually **delivered** and that carried a real history (four scans or more), and taking the longest run of back-to-back identical scan text on each:

| Longest run of identical scans | Share of delivered parcels |
|---|---|
| 1 (never repeats) | 43.1% |
| 2 in a row | 42.9% |
| 3 in a row | 13.0% |
| 4 in a row | 0.6% |
| 5 in a row | 0.2% |
| 6 or more in a row | 0.2% |

Median longest run: **2**. Nine in ten parcels never exceed **3**.

Read that the other way round: **56.9% of parcels that arrived perfectly well had repeated at least one line on the way.** If a repeat meant failure, most successful deliveries would be failures.

## Why it happens

- **Batch processing.** On consolidated cross-border services your parcel does not clear customs or get loaded on its own. It moves inside a container or an air pallet handled as a single unit. Until that unit is released there is nothing parcel-specific to record, so the last known status is re-stamped.
- **Status, not event.** Some carriers publish the parcel's current *state* on a schedule rather than only publishing discrete *events*. Each poll writes a line whether or not anything changed.
- **Multiple systems writing the same thing.** A forwarder and a destination carrier can both describe the same step, in near-identical words, minutes apart.
- **Re-scans at one site.** A parcel can genuinely be scanned twice at one facility — arriving, then again when it is sorted or re-palletised.

A note on customs specifically: it is the stage people most associate with this, and on consolidated lanes it is common. Across all parcels whose history mentions customs at all, though, only about **2.5%** show a *repeated customs line* — so a stuck-looking customs page is a trait of certain budget lanes, not a universal rule.

## What to watch instead

Stop reading the timestamp and start reading the words.

1. **Is today's line *different*, not just newer?** That is the only thing that signals progress.
2. **Expect the next meaningful line to come from a different company.** On an international order the step after the quiet stretch is usually your own national carrier booking the item in, under its own wording.
3. **Count calendar days of unchanged wording, not refreshes.** Two or three identical lines across a few days is inside the normal range above.
4. **At about a week of no new wording, ask the seller.** They are the shipping company's customer; you are not. A tracking page — ours included — cannot open a case or chase a customs queue.

## What a repeat does *not* mean

- It does not mean the number was reused or reassigned.
- It does not mean the parcel is lost. A lost parcel stops producing timestamps entirely.
- It does not mean the tracking site is broken. Every site reading the same carrier feed will show the same repetition.

## Related

- [Why Is My Tracking Not Updating?](tracking-not-updating.md) — for the opposite problem: no new line at all.
- [Your Parcel Arrived in Your Country — Who Delivers It Now?](parcel-arrived-in-your-country.md) — the handover that usually ends a repeated stretch.
- [Why Two Tracking Sites Disagree About the Same Parcel](tracking-sites-disagree.md)

---

*Figures measured on parcels tracked at [24htrack.com](https://www.24htrack.com) over a 120-day window; shares only, no absolute volumes. Text CC BY 4.0.*
