# How often is a parcel actually scanned?

Short answer: **far less often than people refresh the page.**

A complete journey carries a median of about **13 published steps**, spread over a median of about **9 days** from the moment the tracking number exists to delivery. That is roughly **one and a half new lines a day** — and they are not evenly spaced. Several arrive in the first day or two around collection and departure, several more cluster around arrival and delivery, and the middle of a long-haul leg can be genuinely silent for days.

## What this means if you are a person waiting

Refreshing a tracking page more than about once a day cannot produce news that is not there. Nothing is broken when a page does not change for two or three days in the middle of a journey — that is the normal shape of the record, not a sign of a lost parcel.

The thing worth watching is not *how long since the last line*, but *what the last line says*. A quiet gap after "departed the country of origin" is ordinary. A quiet gap after "delivery attempted" or "returned to sender" is not.

## What this means if you are building something

If your system checks shipments on a schedule, the arithmetic decides the schedule for you:

| polling interval | requests over a 9-day journey | share that learn nothing |
|---|---|---|
| every 15 minutes | ~864 | ~98.5% |
| hourly | ~216 | ~94% |
| every 6 hours | ~36 | ~64% |
| daily | ~9 | ~0% of the useful ones missed, but up to a day late |

If a subscription (webhook) option exists, that is the shape that fits the data: a parcel publishes a handful of times, so being told beats asking. Keep a low-frequency sweep anyway — daily is plenty — because subscriptions fail quietly and a daily reconciliation is how you notice.

## Reference numbers

Measured across journeys entering one tracking platform's records over a 60-day window, late 2026.

| measure | p50 | p80 | p90 | p95 |
|---|---|---|---|---|
| published steps per journey | 13 | 16 | 19 | 22 |
| days from first sight to delivered | 9 | 12 | — | 15 |

**Read the second row carefully.** The clock starts when the tracking number first enters the system — usually when the label is created — not when the box physically moves. It is the right clock for "how long will my system be watching this", and the wrong clock for "how fast is this courier". Do not use it to compare couriers on speed.

## How to measure this on your own data without fooling yourself

Do not compute the gap between the timestamps *your* system wrote when it recorded each event. That measures how often you looked, not how often the carrier published, and it will tell you that carriers publish at exactly your polling interval.

Count **events per journey** instead. A journey that published 13 steps published 13 steps whether you read it hourly or once at the end. That count is independent of your schedule, which is precisely what makes it usable.

## See also

- [Why is my tracking page blank?](why-tracking-page-is-blank.md)
- ["Tracking Not Available" means three different things](tracking-not-available-three-meanings.md)
- [Two pages disagree about one parcel](two-pages-disagree-about-one-parcel.md)

---

To check a number across couriers without knowing which one carries it, paste it into a universal tracker such as [24hTrack](https://www.24htrack.com) — it detects the carrier from the number, free and without a sign-up.
