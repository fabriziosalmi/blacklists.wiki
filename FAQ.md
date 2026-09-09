# FAQ

### Does it block only ads and malware?

No. It also blocks gambling, piracy, streaming and adult domains, because some upstream sources cover them: about 6% from gambling, piracy and streaming, and a further 2.7%, roughly 143,000 domains, adult content. It is a single list, not a menu. See [Is this list right for you](Is-It-Right-For-You).

### Can I select categories?

Not from this list. If you want only the security categories, consume the security-focused upstreams directly: they are all named and linked in the credits.

### Which file do I want?

`blacklist.txt` for Pi-hole, AdGuard Home, uBlock Origin and Squid; `unbound_blacklist.txt` for Unbound; `rpz_blacklist.txt` for BIND and PowerDNS.

### How often is it updated?

Daily, at midnight UTC, with statistics published by the same build.

### Something I need is blocked

Allow it locally first, then report it. The local fix must be an explicit allow evaluated before the block, not an edit to the downloaded file, which the next update overwrites. Full workflow in [When something legitimate is blocked](When-Something-Breaks).

### Where do I report a false positive?

[Here](https://github.com/fabriziosalmi/blacklists/issues/new/choose) if it should be whitelisted for everyone. **Upstream** if the domain is mis-categorised at the source, since fixing it there fixes it for every consumer of that source. `SOURCES.md` tells you which source to approach.

### The list grew by 12% overnight. Is that normal?

It happens, and it is worth a look rather than a shrug: a new source, an upstream that merged another list, or a source that started publishing something different. On anything shared, pin a build and diff before adopting. See [Watching the list](Watching-The-List).

### My file is much smaller than the published count

A failed or partial download. The troubleshooting guide's stated sizes are from an earlier era of the list, so compare against the live badge rather than against those numbers.

### Will six million domains work on my hardware?

Check before deploying. It is a different proposition from a default install's few hundred thousand entries. The [performance guide](https://github.com/fabriziosalmi/blacklists/blob/main/docs/PERFORMANCE.md) covers per-platform tuning.

### Can I run a local mirror?

Mirroring is the right approach for anything shared: you control when a change reaches your network. Fetch the release asset on a schedule and serve it with any static web server, then check it against the SHA-256 published on the statistics page. There is no image published by this project.

### Is the list GPL-3.0?

**Yes, both.** The tooling and the generated list are `GPL-3.0-only`. The list is a combined work - sources merged and deduplicated into one file - so the licences of the inputs govern the whole. This changed in September 2026; the wiki previously said the opposite. See [Redistributing it](Redistributing-It) and [`LICENSING.md`](https://github.com/fabriziosalmi/blacklists/blob/main/LICENSING.md).

### Can I use it in a commercial product?

Depends on the upstream sources, individually. Read `SOURCES.md` line by line rather than assuming the repository licence covers the output.

### How do I contribute?

Propose additions or removals, improve the processing, or improve the statistics. Whitelist entries can carry a comment explaining why, and writing that reason is what makes the entry reviewable a year later.
