# Is this list right for you

## What you are actually installing

A single aggregate of 42 upstream lists, deduplicated daily. It is not category-selectable, and the categories go well beyond security:

| Category | Roughly |
| --- | --- |
| Advertising, tracking, malware, phishing | the bulk |
| Gambling, piracy, streaming | about 6%, from those sources |
| **Adult content** | **2.7%, around 143,000 domains** |

The adult figure was measured against the Université Toulouse 1 Capitole reference list, because **no upstream source here declares itself an adult blocklist**. That is worth understanding: the content is present as a side effect of aggregation, not as a stated feature, which is exactly the kind of thing that surprises people after deployment.

The live breakdown is published on the [site](https://fabriziosalmi.github.io/blacklists/#sources).

## Who it fits

**A household that wants broad filtering**, where blocking gambling, adult and piracy alongside ads is a feature rather than an accident. This is the best fit and the list is very good at it.

**A personal device or a lab**, where you can whitelist quickly when something breaks and nobody else is affected.

**A network where you can afford false positives.** Six million domains from 42 sources will occasionally block something you wanted.

## Who it does not fit

**An office or any shared professional network**, for two independent reasons. Blocking adult and gambling domains for adults at work is a policy decision that belongs to whoever owns that policy, not to a DNS list somebody installed. And a false positive that blocks a supplier's portal is an outage with your name on it.

**Anyone who needs only the security categories.** The README says this plainly. Use the security-focused upstreams directly: hagezi, malware-filter, phishfort, jarelllama, stamparm and others are all listed in the credits and can be consumed individually.

**Constrained hardware without checking first.** Six million entries is a different proposition from the few hundred thousand a default Pi-hole install carries. Read the [performance guide](https://github.com/fabriziosalmi/blacklists/blob/main/docs/PERFORMANCE.md) before pointing a Pi Zero at it.

## The middle path

Use this list on your own devices, and use a narrower selection where other people are affected. Nothing stops you consuming three of the upstream sources directly for the office and this aggregate at home.

The credits section is the map for that: every source is named and linked, which is what makes picking a subset possible.

## Before you deploy it to anyone else

Ask the two questions the list cannot answer for you:

1. **Is category filtering my decision to make** for the people on this network?
2. **What happens when it blocks something needed**, and who hears about it first? If the answer is "a colleague, tomorrow, angrily", read [When something legitimate is blocked](When-Something-Breaks) first and set up the whitelist path before you need it
