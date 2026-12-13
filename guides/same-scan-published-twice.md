# The Same Scan Published Twice (and Why an Export Line Is an Ending)

Two patterns on postal tracking records confuse almost everybody the first time they meet them. Both are normal. Neither means your parcel is in trouble.

## 1. One stop, two lines, two alphabets

Postal networks that do not write in the Latin alphabet frequently publish each event twice — once in their own script, once transliterated. The two lines sit next to each other, the wording looks different, and it reads like the parcel visited the same place twice.

Russian Post:

```
MR LC Vnukovo Workshop-2 MMPO (102972)
МР ЛЦ Внуково Цех-2 ММПО (102972)
```

Greek post (ELTA):

```
KDT ATHINAS
Κ.Δ.Τ. ΑΘΗΝΑΣ-ΔΙΑΛΟΓΗ
```

Greek post does it with the status text as well: *Shipment delivered* and *Αποστολή παραδόθηκε* are one delivery.

**How to check.** Compare the number in brackets after the place name. That facility code is numeric, so it survives the change of alphabet. Same code, same stop. Different code, genuinely different facilities and the parcel really did move.

**Why networks do it.** One record has to serve a courier scanning in the local alphabet and a customer abroad reading in Latin letters. The two lines are one event written for two audiences — which is why their times and their facility codes match.

## 2. "Released from the country" is an ending, not a stall

On cross-border mail, the most common *final* line on the sending network's record is an export line, ahead of any delivery line. That is the record working correctly: at export, the sending country's post hands the parcel to the destination country's postal service and stops recording. The parcel keeps moving; the reporting changed hands.

What to do, in order:

1. Wait a few days and look the same number up again. Universal postal numbers (two letters, nine digits, two letters, country code at the end) are designed to carry across networks, and the receiving country's post usually publishes against the same code.
2. If the seller gave you a second, destination-network number, switch to it once the export line appears.
3. Only then treat the silence as a problem — and judge it against the route, not a fixed number of days.

## 3. The five-day rule is wrong in both directions

"No update in five days" is tuned to whichever carrier the person writing the rule had in mind. Cross-border postal routes routinely go quiet for longer than that around the flight and customs legs, so the rule fires constantly on healthy parcels. Fast domestic networks are never quiet that long, so a parcel that is genuinely stuck never trips it.

Compare a shipment against how long its own carrier usually goes between scans instead.

## 4. There is no live position

Postal networks publish scans at fixed points — accepted, sorted, exchanged, exported, arrived, delivered — not a continuously updating location. Between the export line and the first arrival scan abroad, nothing is scanned, so there is nothing to publish. Any display showing a dot gliding across an ocean is interpolating, not reporting.

---

Related: [tracking-sites-disagree.md](tracking-sites-disagree.md) · [tracking-status-meanings.md](tracking-status-meanings.md) · [two-pages-disagree-about-one-parcel.md](two-pages-disagree-about-one-parcel.md)

Looking a number up: [24hTrack](https://www.24htrack.com/) is free and detects the carrier automatically. Per-network notes: [Hellenic Post](https://www.24htrack.com/carriers/elta) · [Russian Post](https://www.24htrack.com/carriers/russian-post).

*CC BY 4.0.*
