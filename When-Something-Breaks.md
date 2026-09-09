# When something legitimate is blocked

Six million domains from 42 sources will eventually block something you wanted. This is the workflow, in the order you actually need it.

## First, confirm it is the list

```bash
grep -x "the-domain.example" blacklist.txt
```

Or query your resolver directly and see whether it returns the sinkhole. Two minutes here saves an hour of blaming the wrong thing: an expired certificate and a blocked domain look identical in a browser.

Check the **exact** name that failed. A page often breaks because a CDN or an API subdomain is blocked while the main domain resolves fine, and the browser console tells you which.

### The name that failed may not be the name that is listed

Ask the search box on <https://fabriziosalmi.github.io/blacklists/> rather than
guessing: it answers for the exact domain **and** tells you if a parent is listed
instead.

That distinction decides how bad the problem is, because the formats do not agree:

| Format | A listed `example.com` blocks |
| --- | --- |
| **Pi-hole** (gravity) | `example.com` only |
| **AdGuard Home**, **uBlock Origin** | typically subdomains too |
| **Unbound** (`local-zone ... static`) | the entire subtree |
| **BIND / PowerDNS RPZ** | the exact name |

So a blocked **apex of a shared-hosting suffix** — `pages.dev`, `webflow.io`,
`web.core.windows.net` — is invisible on Pi-hole and takes down every site under
it on Unbound. This is not hypothetical: a parser bug published exactly those
apexes until September 2026
([announcement](https://github.com/fabriziosalmi/blacklists/discussions/44)).
Those names are now in `sources/protected.txt`, which fails the build rather than
shipping, but the asymmetry between formats is permanent and worth knowing when
you diagnose.

## Then unblock it locally, now

Fix your own network first, then report. The report takes a day; you probably need the site in a minute.

| Consumer | How |
| --- | --- |
| **Pi-hole** | Domain management, add to the allowlist, then `pihole -g` |
| **AdGuard Home** | Filters, Custom filtering rules, `@@||domain.example^` |
| **Unbound** | `local-zone: "domain.example." transparent` before the block file, then reload |
| **BIND or PowerDNS, RPZ** | Add a `CNAME rpz-passthru.` entry for the name in a zone evaluated first |
| **uBlock Origin** | `@@||domain.example^` in My filters |
| **Squid** | Put the domain in an allow ACL evaluated before the deny |

The pattern is the same everywhere: **an explicit allow, evaluated before the block.** A local override survives the next daily update, which an edit to the downloaded list does not.

## Then report it, in the right place

Two different destinations, and picking the right one matters:

**Report here** if the domain should be whitelisted for everyone: [open an issue](https://github.com/fabriziosalmi/blacklists/issues/new/choose). The project maintains a whitelist, currently around 2,080 entries, applied on every build.

**Report upstream** if the domain is genuinely mis-categorised at the source. This aggregate redistributes what its sources publish, so a fix upstream fixes it for everyone who uses that source, not only for users here. `SOURCES.md` and the credits tell you which source to approach.

A good report names the domain, what it is, and why blocking it is wrong. "Blocks my bank's CDN" is actionable; "false positive" is not.

## The whitelist has a detail worth knowing

Entries may carry a comment, both as a whole line and trailing:

```
domain.example      # why this is here
```

That is handled deliberately, and the code comment explains why: without it, an annotated entry reads as the literal string `"domain  # why"`, matches nothing, and silently stops protecting anything. **A whitelist that quietly does nothing looks exactly like a whitelist with nothing to do.**

So when you contribute an entry, write the reason. It is supported, and it is what makes the list reviewable later.

## If a whole category is wrong for you

If you find yourself whitelisting repeatedly in one area, streaming or gambling for instance, the list is not misbehaving: it is doing what it says, and it is the wrong list for your network. See [Is this list right for you](Is-It-Right-For-You).
