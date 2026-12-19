# The first two letters of a postal tracking number — what they do and do not tell you

If your tracking number is thirteen characters shaped like `RR123456785GB`, it follows the Universal Postal Union's **S10** standard. Nearly every postal operator uses it for items they exchange with each other.

The structure is fixed:

```
R R   1 2 3 4 5 6 7 8   5    G B
└─┬─┘ └──────┬──────┘   │    └┬┘
service      serial     │   country that
indicator    number     │   issued the number
                        └── check digit
```

## What the service indicator ranges mean

These are the ranges the standard assigns:

| Range | Service |
|---|---|
| `CA–CZ` | Parcel post |
| `EA–EZ` | Express (EMS) |
| `FA–FZ` | Parcel post with proof of delivery |
| `LA–LZ` | Letter post, tracked |
| `MA–MZ` | Letter post, M bags |
| `RA–RZ` | Letter post, registered |
| `UA–UZ` | Letter post, non-tracked |
| `VA–VZ` | Letter post, insured |

## The mistake almost everyone makes with that table

You will see the `U` range described online as "untracked — you will never get updates". Treat that as unreliable.

The service indicator records **what the sending operator declared the item to be** when it generated the number. It is an assignment, not a promise about scanning. Operators routinely issue heavily scanned cross-border e-commerce items under letter-post ranges.

Measured across S10-shaped numbers looked up on [24hTrack](https://www.24htrack.com), the share of numbers in each range that ever produced at least one scan:

| Range | Share with ≥1 scan | Median scans |
|---|---|---|
| `U*` | 86% | 18 |
| `E*` | 84% | 16 |
| `C*` | 83% | 10 |
| `L*` | 81% | 14 |
| `R*` | 68% | 7 |
| `V*` | 35% | 0 |
| `M*` | 26% | 0 |

The range labelled "non-tracked" is the most scanned of all — above the range the standard actually reserves for *tracked* letter post. The ranges that genuinely go quiet are insured letter post and M bags (the sacks used to move bulk printed matter).

**So:** the first two letters tell you what service was bought — useful for knowing whether anything was signed for or insured. They do not tell you whether updates will appear.

## The part of the number that is reliable

Two things:

**1. The last two letters** are an ISO country code, and they identify the post that *issued* the number — which is often not the post that will deliver it.

**2. The ninth digit is a check digit**, computed from the eight before it. A mistyped number usually fails it:

```python
WEIGHTS = (8, 6, 4, 2, 3, 5, 9, 7)

def s10_check_digit(serial: str) -> int:
    total = sum(int(d) * w for d, w in zip(serial, WEIGHTS))
    c = 11 - (total % 11)
    return 0 if c == 10 else (5 if c == 11 else c)

# The standard's own worked example:
assert s10_check_digit("47312482") == 9
```

About one in twenty of the S10-shaped numbers people paste fails this check. Those that pass show a median of ten scans; those that fail show a median of **zero**, and fewer than half ever show anything. If a number fails its own check digit, re-read it off the receipt before waiting any longer — two digits were probably swapped in copying.

## When the two letters are *not* S10 at all

Everything above applies to a thirteen-character postal number. A great many tracking numbers are not that shape, and for those the leading letters are something else entirely: a prefix a private carrier or consolidator chose for itself.

There is no registry for those. Nobody allocates them, nobody polices collisions, and so **unrelated companies routinely issue references beginning with the same letters**.

How weak is a two-letter prefix as an identifier? We took one common two-letter prefix and looked at the references beginning with it — not the ones *labelled* with that carrier, but the ones whose text actually starts that way, which is the population somebody searching the letters is in. Normalising each into a shape (`9` for a digit, `A` for a letter):

| Shape | Share |
|---|---|
| `AAA99999999999` | ~52% |
| `AAAA9999999999999999` | ~12% |
| `AA9999999` | ~10% |
| `AA999999999AA` | ~6% |
| `AA999999999999` | ~6% |
| other shapes | the remainder |

And by the carrier the reference turned out to belong to:

- roughly **half** belonged to a *different* carrier whose name happens to share those first two letters
- a visible minority were **domestic UK postal and courier references**
- a chunk never resolved to any carrier
- the carrier the prefix is nominally named after was a rounding error

Two conclusions follow, and both are practical:

**Count the letters.** Two letters then digits and three letters then digits were two unrelated operators here. One extra character is frequently a different company, not a typo.

**A prefix is a hint, not an identity.** Searching the letters gives you somebody's guess. Pasting the whole reference into a multi-carrier tracker such as [24hTrack](https://www.24htrack.com) resolves it against the networks instead — free, no sign-up, and the carrier is detected from the number rather than from a name somebody typed into an order email.

### Why the letters so often do not match the company you bought from

On a cross-border order there are usually at least three companies involved: the seller, whoever arranged the shipment, and whoever physically carries it. Only the last of those issues a number that a tracking network can look up.

Sourcing agents and freight forwarders in particular arrange the movement and raise an invoice, but have no delivery network and no tracking feed. Their internal job reference looks like a tracking number and is not one. If a reference from such a company resolves to nothing anywhere, the question for the seller is not "where is my parcel" but **"which company is carrying it, and what reference did that company issue"** — two separate pieces of information, and you want both.

---

*Sources: UPU S10 standard for the structure, ranges and check-digit algorithm. Scan rates, prefix shape shares and carrier splits are medians and percentages measured on numbers looked up on 24hTrack. CC BY 4.0.*
