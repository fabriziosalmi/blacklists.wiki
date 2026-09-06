# Redistributing it

The licence situation is not what most people assume from the GPL-3.0 badge, and the README is careful about it. If you are shipping this list inside anything, read this page and then read [`SOURCES.md`](https://github.com/fabriziosalmi/blacklists/blob/main/SOURCES.md).

## Two different things, two different licences

**The tooling is GPL-3.0.** `generate.sh`, `sanitize.py`, `whitelist.py` and the scripts under `scripts/` are this project's own code, under the licence in `LICENSE`.

**The generated list is not.** `blacklist.txt`, and the derived `rpz_blacklist.txt` and `unbound_blacklist.txt`, are an **aggregate that redistributes third-party domain lists, each under its own licence and terms**.

So "this repository is GPL-3.0" is true about the code and misleading about the output. The output is somebody else's work, forty-six times over.

## What that means in practice

**Using it yourself**: no issue. Point your resolver at it.

**Redistributing it**, in a product, an appliance, a distribution or a mirror: you are redistributing every upstream list, and each one's terms apply to you. The published file carries an attribution header and points at `SOURCES.md`, which maps every source to its licence and the attribution it requires. **Keep that header.** It is the mechanism by which the redistribution is legitimate.

**Building a commercial product on it**: some upstream lists permit that and some do not. This is exactly the case where you read `SOURCES.md` line by line rather than assuming, and where "it was on GitHub" is not a position.

## Derived work worth knowing about

The [fqdn-model](https://github.com/fabriziosalmi/fqdn-model) classifier is trained on this blacklist, which is a legitimate use and also a good illustration: training on an aggregate inherits whatever the aggregate contains, including the category mix described in [Is this list right for you](Is-It-Right-For-You).

## If you are a rights holder

The README invites you to [open an issue](https://github.com/fabriziosalmi/blacklists/issues/new/choose) if you want a list changed or removed. That is the right posture for an aggregator, and it is worth noting that the project publishes the per-source map rather than obscuring what it aggregates, which is what makes such a request possible.

## The short version

| You are | Then |
| --- | --- |
| Using it on your own network | Nothing to think about |
| Mirroring it internally | Keep the attribution header |
| Shipping it in a product | Read `SOURCES.md` per source, and check each licence |
| Selling something built on it | Read `SOURCES.md` per source, and take advice |
