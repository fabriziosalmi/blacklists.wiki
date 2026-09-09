# Domains Blacklist Wiki

A daily-built aggregate of 42 curated upstream blocklists, published with per-source attribution and verified licences, in plain, Unbound and RPZ formats. Currently around **6 million domains**.

The repository documentation covers installation and operation: [user guide](https://github.com/fabriziosalmi/blacklists/blob/main/docs/USER_GUIDE.md), [troubleshooting](https://github.com/fabriziosalmi/blacklists/blob/main/docs/TROUBLESHOOTING.md), [performance](https://github.com/fabriziosalmi/blacklists/blob/main/docs/PERFORMANCE.md), [maintenance](https://github.com/fabriziosalmi/blacklists/blob/main/docs/MAINTENANCE.md), and [SOURCES.md](https://github.com/fabriziosalmi/blacklists/blob/main/SOURCES.md) for the licence and attribution map. This wiki covers the decisions around it.

## Pages

- **[Is this list right for you](Is-It-Right-For-You)**: it blocks more than security. The honest version, with numbers
- **[When something legitimate is blocked](When-Something-Breaks)**: what to do in the next five minutes, and what to do afterwards
- **[Watching the list](Watching-The-List)**: a six-million-entry aggregate is not a thing to trust blindly, and the daily stats are how you keep an eye on it
- **[Redistributing it](Redistributing-It)**: the licence split, which is not what most people assume
- **[FAQ](FAQ)**

## Downloads

```
https://github.com/fabriziosalmi/blacklists/releases/download/latest/blacklist.txt
https://github.com/fabriziosalmi/blacklists/releases/download/latest/unbound_blacklist.txt
https://github.com/fabriziosalmi/blacklists/releases/download/latest/rpz_blacklist.txt
```

Plain for Pi-hole, AdGuard, uBlock Origin and Squid; Unbound; RPZ for BIND and PowerDNS. For a local mirror, fetch the release asset on a schedule and serve it statically.

## The thing the README says and everyone should read twice

**This is a single list, not a menu.** Alongside advertising, tracking, malware and phishing it blocks **gambling, piracy, streaming and adult** domains, because some upstream lists cover them. About 6% comes from the gambling, piracy and streaming sources, and a further **2.7%, roughly 143,000 domains, is adult content**, measured against the Université Toulouse 1 Capitole reference.

If you want only the security categories, this is not the right list today. That sentence is in the README, written by the maintainer, and it is more useful than anything else on this page.
