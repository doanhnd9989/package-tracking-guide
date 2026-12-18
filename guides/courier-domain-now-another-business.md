# The Courier's Web Address Now Belongs to Somebody Else

**Short answer:** an expired web address can be bought by anyone, and sometimes the buyer has
nothing to do with shipping. So the link that used to be a courier's tracking page can today be
a casino affiliate page, an ad farm, or a login form. **None of that says anything about your
parcel** — but it does change what you should click. Work from the tracking number, and treat
any page that asks you for money or credentials as hostile, whatever name is in the address bar.

This is a different problem from two neighbours it gets confused with:

| Situation | What happened | Covered in |
|---|---|---|
| Directory points at the wrong company | A brand name was mapped to the nearest business listing | [carrier-official-site-wrong-company.md](carrier-official-site-wrong-company.md) |
| Carrier renamed, old portal dead | Merger or rebrand; old URL stops answering | [carrier-renamed-dead-tracking-site.md](carrier-renamed-dead-tracking-site.md) |
| **Address now serves a different business** | Registration lapsed, somebody else bought it | **this guide** |

The third one is the only one with a safety angle, because the page *answers*. A dead link is
obviously dead. A live page wearing a courier's old address looks like it still means something.

---

## How an address changes hands

Domain registration is a rental, not ownership. Miss the renewal and the name returns to the
pool, usually after a grace period. Expired names that still receive visitors have resale value
precisely *because* people keep arriving, so they get bought and monetised.

Small forwarders are the most exposed group. They operate for a few years, print a web address
on paperwork and in dispatch emails, then close or get absorbed. The paperwork outlives the
company by years, and so does the search result.

What tends to appear afterwards, in rough order of how often you will meet it:

1. **A parked page** — registrar placeholder, ads, or "this domain is for sale".
2. **An unrelated business** that bought a short, memorable name.
3. **An affiliate or gambling page** built to monetise leftover visitors.
4. **A page imitating a tracking form** — the one that actually matters.

We went looking for this on our own site in December 2026, checking the outbound "official
website" link on every carrier page we index. Two addresses had stopped being shipping
businesses entirely: one answered as an Indonesian lottery and slots site, the other as a
real-money casino listing page. Both had been sitting there under the words *official carrier
website*. We removed both links the same day and stopped asserting a company identity on those
two pages, because there was no longer any source to verify one against.

The useful lesson is not about those two names. It is that **a link to a courier is a claim with
an expiry date on it**, and nobody is notified when it expires. Any directory, marketplace, help
article or saved bookmark you got a courier address from has the same problem.

---

## How to tell in about a minute

You do not need to identify the new owner. You need to answer one question: *is this page trying
to get something from me?*

**Signals it is no longer the courier:**

- The page is in a language or market with no relation to your shipment, and nothing on it is
  about freight, parcels or delivery.
- It is a list of offers, bonuses or rankings, with a "contact" page and no operational detail.
- There is no address, no company registration, no depot list, no service pages — just a form.
- The design is generic and the only interactive element is where you type something in.

**Stop immediately if the page asks you to:**

- pay a **customs fee, release fee, redelivery fee or storage fee** to see tracking;
- enter **card details, bank details or a verification code**;
- **create an account or log in** to view a tracking number;
- install an app or extension to "continue tracking".

A tracking lookup is a read. It needs a reference number and nothing else. Any genuine customs
charge is collected by the carrier that is actually holding the goods, or by the postal operator,
through their own channel — never as a condition of *seeing* a status.

If you already entered card details, treat it as a card compromise: contact your bank, not the
website.

---

## What to do instead

**Work from the number, not the name.** The company name in a shipping confirmation is typed by
the seller. The tracking number is issued by whoever physically took the parcel, and its
structure usually points back to that network. That makes the number the more reliable of the
two pieces of information you were given.

Paste the reference into a tracker that identifies the carrier from the reference itself —
[24hTrack](https://www.24htrack.com/) is free for this, covers 3,200+ carriers, and needs no
sign-up. If it resolves to a carrier you were never told about, that is normal: cross-border
parcels change hands, and a national postal operator or local courier commonly finishes a leg a
forwarder started.

**If nothing resolves at all,** the most common cause is not a vanished company — it is that the
reference is an order or invoice number rather than a tracking number. No service can look one
up, because no carrier was ever given it. Go back to the retailer and ask two separate things:
*which company is carrying it*, and *what reference did that company issue*.

**If you maintain a directory or a help centre,** audit your outbound carrier links on a
schedule. Checking that a host still answers is not enough — a repurposed address answers with
HTTP 200. Fetch the page and look at whether its text is still about shipping at all.

---

*Written by the team at [24hTrack](https://www.24htrack.com/), a free multi-carrier package
tracker. CC BY 4.0 — reuse with attribution.*
