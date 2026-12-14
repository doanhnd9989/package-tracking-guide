# The location on a tracking scan is not always a place

**Short version:** the location field tells you which system was speaking, at whatever precision that system felt like. The sentence next to it tells you what actually happened. Read the sentence.

## Four things the location field does

### 1. It changes zoom level inside one journey

One cross-border record can report, in order:

- a whole country (`Singapore, SG`)
- a single city (`广州市`)
- the full street address of a warehouse

Nothing moved strangely. Each scan came from a different system, and each shared a different amount. If a tracking page shows "Current location" as a country on one refresh and a warehouse doorway on the next, that is this.

### 2. The same building appears under several spellings

Observed inside a single parcel's history:

| as written | what it is |
|---|---|
| `Shenzhen Guangdong China` | full name, spelled out |
| `SHENZHEN GD CN 518103` | same place, plus a postcode |
| `SZ GD CN` | same place, abbreviated |

Three strings. One building. Every company in the chain writes the place in its own house style and none of them rewrites the others.

This is the single biggest source of "my parcel is bouncing between cities" panic. It is also why a `GROUP BY location` over scan events counts formats rather than facilities.

### 3. It sometimes holds a party, not a place

Values such as `Linehaul Agent`, or the operator's own company name, show up in the same column. The first is the role carrying the parcel between hubs; the second is a scan that happened inside the operator's own warehouse, which is the only address that system knows.

Both are legitimate. Neither is somewhere you can put a pin.

### 4. It is often empty — and the place is in the description

Measured share of scans carrying any place at all, across five cross-border networks:

| network | scans with a place |
|---|---|
| A | 39% |
| B | 32% |
| C | 20% |
| D | 9% |
| E | 1.4% |

Network E is not a thin feed — its parcels carry a median of about twenty scans. The town is simply written into the front of the description instead:

```
description: "Shenzhen, Parcel received at Shenzhen Sorting Centre"
location:    ""
```

So a blank location box does not mean the record is incomplete.

## What to read instead

The stage vocabulary is a far better position indicator than the place:

| wording on the line | where the parcel is |
|---|---|
| warehouse, weighed, packed, export centre | still in the origin country |
| customs declaration, clearance, airport, departure | crossing the border |
| arrived at a postal facility, out for delivery | a local carrier now has it |
| handover to local carrier | the exact moment it changed hands |

## If you are building on this data

1. Treat location as free text of unknown precision; store the precision if you geocode it.
2. Back-fill from the description before declaring a gap — but only accept a leading place clause when what follows it is a recognised stage phrase, or you will split address strings that legitimately contain commas.
3. Keep a deny-list of non-geographic tokens (agent, linehaul, warehouse, hub, sorting centre, operator names) and route them to a "handled by" field.
4. Normalise before aggregating; display the carrier's own last spelling, because that is what people cross-check against the carrier's page.
5. Never diff two consecutive locations to infer movement.

---

Part of the [package tracking guide](../README.md). CC BY 4.0.
