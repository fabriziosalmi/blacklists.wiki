# Redistributing it

**The published list is distributed under `GPL-3.0-only`.** Same licence as the
tooling. If you are shipping this list inside anything, read this page and then
[`LICENSING.md`](https://github.com/fabriziosalmi/blacklists/blob/main/LICENSING.md).

> **This page changed in September 2026.** It previously said the generated list
> was *not* covered by the GPL and that each source stayed under its own licence.
> That was wrong, and it is corrected below. If you built a redistribution on the
> earlier advice, this is the page to re-read.

## Why it is GPL-3.0-only

The list is a **combined work**, not a mere aggregation. `generate.sh`
concatenates every source, runs `sort -u`, then sanitises and whitelists. The
result is one file, deduplicated, from which no individual upstream list can be
extracted any more — so the licences of the inputs govern the whole rather than
surviving separately inside it.

`only`, not `or later`, because twelve of the sources are themselves
`GPL-3.0-only`, which withholds the later-version option.

The earlier position was also inconsistent with the project's own conduct: five
feeds were **excluded** because of non-commercial clauses, which only makes sense
if upstream licences govern the aggregate. If they did not reach the output, those
clauses would have been irrelevant.

## What that means in practice

**Using it yourself**: no issue, and nothing to think about. Loading the list into
Pi-hole, AdGuard Home, Unbound or BIND is not distribution.

**Redistributing it**, in a product, an appliance, a distribution or a mirror:
`GPL-3.0-only` applies. Keep the licence and copyright notices, pass on the same
licence, make the corresponding source available, and ship
[`NOTICES.txt`](https://github.com/fabriziosalmi/blacklists/blob/main/NOTICES.txt)
alongside it — that file is published with every release precisely so the upstream
attribution travels with the artifact.

**Building a commercial product on it**: GPL-3.0 does not forbid commercial use,
but it does mean the copyleft obligations follow the list into whatever you ship.
That is a different question from "is it allowed", and it is the one to take
advice on. There is currently no permissively-licensed variant; if that would be
useful, say so in
[the discussion about splitting the list](https://github.com/fabriziosalmi/blacklists/discussions/46).

## How each source reaches that licence

`LICENSING.md` sets it out per licence family, with the reasoning rather than an
assertion: Creative Commons' one-way BY-SA-4.0 compatibility declaration, MPL-2.0
§3.3, the FSF position on Apache-2.0, and which branch is elected for the
dual-licensed sources. It is generated from the source registry, so it cannot
drift away from what the pipeline actually fetches, and CI fails if it does.

A GPL-3.0-compatible SPDX allowlist is **enforced** in `validate_registry.py`: a
source whose licence does not fit cannot be added without the build failing.

## Derived work worth knowing about

The [fqdn-model](https://github.com/fabriziosalmi/fqdn-model) classifier is
trained on this blacklist — a legitimate use, and a good illustration: training on
an aggregate inherits whatever the aggregate contains, including the category mix
described in [Is this list right for you](Is-It-Right-For-You).

## If you are a rights holder

[Open an issue](https://github.com/fabriziosalmi/blacklists/issues/new/choose) if
you want a list changed or removed, and it will be removed. The project publishes
the per-source map rather than obscuring what it aggregates, which is what makes
such a request possible in the first place.

## The short version

| You are | Then |
| --- | --- |
| Using it on your own network | Nothing to think about |
| Mirroring it internally | Keep the header and `NOTICES.txt` |
| Shipping it in a product | GPL-3.0-only applies: notices, same licence, source available |
| Selling something built on it | Same, and take advice on what the copyleft reaches |

## Standing of this page

A summary, not legal advice. `LICENSING.md` is the compliance record and states
plainly that it has not been reviewed by counsel.
