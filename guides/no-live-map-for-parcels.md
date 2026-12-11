# Why there is no live map for your parcel

**Short answer:** an ordinary parcel carries a printed label, not a transmitter. Its position exists only at the moments somebody scanned it, so there is nothing to draw a moving dot from. Food delivery and ride apps can show one because a driver's phone is the tracker, the trip lasts minutes, and one company runs it end to end.

## What is actually recorded

Carriers publish a list of discrete events, not a position stream. Each row gives four facts:

| field | what it answers |
|---|---|
| location | where it was last read |
| time | when that happened |
| description | what was done to it |
| holder | who had it at that moment |

Between two rows there is no record at all — not a rough position, none. The gap is the normal state of a parcel, not a fault.

## Why the gaps are long

- **In the air.** A flight produces no scans for its whole duration. A long-haul leg plus the handling either side can be a couple of days with nothing.
- **On a ship.** Sea freight can be silent for weeks. The box is inside a container; nobody opens the container to scan it.
- **In a customs facility.** Clearance may produce one line at entry and one at release, days apart.
- **Between companies.** A cross-border parcel passes from an export agent to an airline to a customs facility to a destination post or a last-mile courier. Each one scans on its own schedule, and some issue a second number for the final leg.

## The one real exception

On the morning of delivery, some last-mile couriers show their own van on a map. At that moment a driver's phone genuinely is the tracker. It covers one leg, on one day, and only with the couriers that offer it. It is not a property of tracking in general.

## What to read instead of waiting for a dot

The last line of the scan list is the useful one: it tells you which country the parcel is in and who is holding it. Those two together are what actually predicts arrival — far better than a position would, because a parcel sitting in a destination-country facility is close to delivery whatever the map would have shown.

If a tracking site draws a map for you, check whether the markers are scan points or an interpolated line. A line drawn between two scans is a guess about a route the carrier never published.

## Related

- [How to track a package](how-to-track-a-package.md)
- [How many scans should a parcel get?](how-many-tracking-scans.md)
- [The international parcel journey explained](international-parcel-journey-explained.md)
