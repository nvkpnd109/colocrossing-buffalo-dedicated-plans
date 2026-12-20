# ColoCrossing Buffalo Dedicated Server: What $34.95 a Month Buys, Which Plan Fits, and the Add-Ons That Move the Bill (Full Plan Table)

The cheapest dedicated machine ColoCrossing lists in Buffalo is **$34.95 a month**: an Intel Xeon E3-1240v3 (4 cores, 8 threads, 3.4/3.8 GHz), 16 GB RAM, a 1 TB SSD and 40 TB of transfer on a 1 Gbps port, with IPMI, remote reboot and a /30 IPv4 block thrown in. It is a flat monthly rate rather than an intro price, so month 13 costs the same as month 1.

The Buffalo page also prices a 32 GB version of that same CPU at $34.95, which is worth knowing before you click anything. Below: the full plan list, what the Buffalo facility actually contains, a realistic first-year bill once add-ons and payment surcharges are counted, and the contract clauses that decide whether this provider suits you.

> **Quick pick.** Most buyers should start with the $34.95 E3-1240v3 and ask for the 32 GB configuration, since the Buffalo page prices it identically to the 16 GB model. If you need 128 GB of RAM plus a 10 Gbps port, the dual Xeon E5-2683v4 at $129.95 is the only sub-$160 entry with 10 Gbps.
> 👉 [See the current Buffalo dedicated server list and prices](https://cloud.colocrossing.com/aff.php?aff=2350)

## Full plan list for Buffalo

These are the configurations published on the Buffalo dedicated server page.

| Plan | CPU and RAM | Storage / port | Price | Order |
| --- | --- | --- | --- | --- |
| Xeon E3-1240v3, 16 GB | 4C/8T, 3.4–3.8 GHz, 16 GB | 1 TB SSD / 1 Gbps | $34.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Xeon E3-1240v3, 32 GB | 4C/8T, 3.4–3.8 GHz, 32 GB | 1 TB SSD / 1 Gbps | $34.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Xeon E3-1270v6, 32 GB | 4C/8T, 3.8–4.2 GHz, 32 GB | 1 TB SSD / 1 Gbps | $59.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Xeon E3-1270v6, 64 GB | 4C/8T, 3.8–4.2 GHz, 64 GB | 1 TB SSD / 1 Gbps | $79.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2683v4 | 32C/64T, 2.1–3.0 GHz, 128 GB DDR4 | 1 TB SSD / 10 Gbps | $129.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2697v2 ("Gold Plus") | 2× E5-2697v2, 128 GB | 1 TB SSD / 1 Gbps | $159.95/mo | [Order this plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Second table, the numbers that decide between the two cheaper boxes:

| Plan | PassMark CPU score | Transfer | Annual cost at list price |
| --- | --- | --- | --- |
| E3-1240v3, 16 GB | 7,011 | 40 TB | $419.40 |
| E3-1240v3, 32 GB | 7,011 | 40 TB | $419.40 |
| E3-1270v6, 32 GB | 8,866 | 40 TB | $719.40 |
| E3-1270v6, 64 GB | 8,866 | 40 TB | $959.40 |
| Dual E5-2683v4, 128 GB | not published for the pair | 40 TB | $1,559.40 |
| Dual E5-2697v2, 128 GB | not published for the pair | 40 TB | $1,919.40 |

The E3-1270v6 scores roughly 26% higher than the E3-1240v3 on PassMark and runs on a newer platform, so the $59.95 tier is not just double the RAM. Whether that matters depends on your workload: a single busy WordPress site or a game server will not notice, a database with heavy single-thread queries will.

The 32 GB E3-1240v3 at $34.95 is the odd row. Same CPU, same disk, same bandwidth, double the memory, identical price. It may be a listing error that gets corrected at checkout, so put both configurations in the cart and see which one the order page honours before you pay.

👉 [Check what the $34.95 E3-1240v3 includes on the order page](https://cloud.colocrossing.com/aff.php?aff=2350)

### What every Buffalo plan includes

- 40 TB of monthly transfer, metered on a 1 Gbps port except where 10 Gbps is listed
- Full root access, IPMI, remote reboot and self-service OS reinstall
- One /30 IPv4 block (four addresses, two usable)
- Free basic migration
- Standard servers provisioned within 24 hours
- Unmanaged by default: no control panel, no managed backups, no security hardening

DDoS mitigation, monitoring and system administration are sold as add-ons, not bundled. A home page FAQ claims most data center solutions include DDoS protection without saying whether that covers ColoCrossing's own servers, so budget for it as a paid extra until someone confirms in writing.

## Above $160: the rest of the catalog

The Buffalo page's own filter panel runs from a Business Series through Enterprise, Performance, Ryzen and EPYC series, and the full dedicated catalog holds 28 bare-metal configurations priced from $35 to $875 a month. Individual configuration and price data for the upper tiers is thinner on the official pages, which quote the whole range without per-machine detail. A third-party catalog that tracks the order page recorded these in December 2026; treat them as leads to confirm at checkout rather than as fixed quotes.

| CPU | Cores/threads | RAM / disk | Port | Price |
| --- | --- | --- | --- | --- |
| 2× Xeon E5-2660v2 | 20C/40T | 32 GB / 1 TB SSD | 1 Gbps | $139.95 |
| 2× Xeon E5-2683v4 | 32C/64T | 256 GB / 1 TB SSD | 10 Gbps | $149.95 (also listed at $189.95) |
| 2× Xeon E5-2699v4 | 44C/88T | 128 GB / 1 TB SSD | 10 Gbps | $169.95 |
| Ryzen 9 3900X | 12C/24T | 128 GB / 1 TB NVMe | 1 Gbps | $179 |
| Ryzen 9 7950X | 16C/32T | 128 GB DDR5 / 2×1.92 TB NVMe | 10 Gbps | $179 |
| 2× Xeon Gold 6152 | 44C/88T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $199.95 |
| Ryzen 9 5950X | 16C/32T | 128 GB / 1 TB NVMe | 1 Gbps | $209 |
| 2× Xeon Platinum 8180 | 56C/112T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $249.95 |
| Ryzen 9 7950X | 16C/32T | 192 GB DDR5 / 1.92 TB NVMe | 10 Gbps | $259 |
| 2× Xeon Gold 6252 | 48C/96T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $369 |
| 2× Xeon Platinum 8280 | 56C/112T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $399 |
| EPYC 7402P | 24C/48T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $479 |
| 2× EPYC 7551 | 64C/128T | 128 GB / 2×1.92 TB NVMe | 10 Gbps | $550 |
| Ryzen 9 9950X | 16C/32T | 192 GB DDR5 / 1.92 TB NVMe | 10 Gbps | $585 |
| 2× EPYC 7551 | 64C/128T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $750 |
| EPYC 7C13 | 64C/128T | 256 GB / 2×1.92 TB NVMe | 10 Gbps | $875 |

Two things to watch in that list. Several machines appear twice at different prices (the 256 GB E5-2683v4 shows up at both $149.95 and $189.95), and a public deal board has advertised a Ryzen 9 9950X in Buffalo at $194.35 a month with 100 TB of transfer, well below the $585 catalog figure. Both are the kind of discrepancy you resolve in the cart or with sales, not from a price table.

## Inside the Buffalo facility

BUF1 sits at 325 Delaware Avenue in Buffalo, New York, 13,000 square feet of space roughly between New York City, Chicago and Toronto. The official pitch is low latency to the Northeast US and Canada plus decent routes into Europe.

| Spec | Figure |
| --- | --- |
| Utility power capacity | 1.44 MW |
| Generator capacity | 1.4 MW |
| Cooling | 130 tons total |
| Network capacity | 1 Tbps |
| Security | 24/7/365 electronic monitoring, biometric card access |
| Power source | Hydro-electric from Niagara Falls |

The carrier list is where the documentation splits. The data center page names Arelion, Crown Castle, Cogent and GTT on a "fully redundant native 100Gbps network". The Buffalo dedicated server page, updated later, still names XO Communications, TeliaSonera and Hibernia Atlantic. Go with the data center page, which is the more specific document, and confirm the transit mix with sales if a particular route matters to you. There is a public Looking Glass at lg.buf.colocrossing.com for latency checks from the facility.

One date is genuinely unresolved: the same data center page says ColoCrossing opened its second New York facility in July 2012 and, a few lines later, lists the site as "Commissioned: 2014". Neither figure changes a buying decision.

## What the bill actually looks like after year one

$34.95 is the sticker, not the total. Here is the arithmetic with the numbers that are published.

| Item | Monthly | Per year |
| --- | --- | --- |
| E3-1240v3, 16 GB | $34.95 | $419.40 |
| 3.5% card or PayPal surcharge | +$1.22 | +$14.68 |
| ColoSafe backup plan | $25.00 | $300.00 |
| Two extra IPv4 addresses | $4.00 | $48.00 |
| Two hours of billable support | — | $250.00 |

The surcharge comes from the master services agreement, which lists a 3.5% service charge on credit card and PayPal payments and brings the $34.95 server to about $36.17 a month. ACH, wire transfer and cheque are named as alternatives with no surcharge attached. Whether the 3.5% applies to self-service orders placed through the cloud store is not stated anywhere on the site, so check your first invoice.

Backups are the other line most people miss. Servers ship unmanaged, which means data recovery is your problem, and ColoCrossing's own recovery attempts are billed at the system administrator hourly rate. The ColoSafe plan is $25 a month for one endpoint including 1 TB, with +$10 per additional endpoint and +$25 per additional terabyte, backed up direct to cloud.

Support is billable too. All support requests are charged at **$125 per hour in 15-minute increments**, and the older terms do not spell out which requests count as free. A reboot you can do yourself through IPMI, and an OS reinstall is self-service, so the meter mostly runs on anything that needs a human to log in.

A realistic first year for a single server with backups and card payment lands near $734. Add two extra IPs and a couple of support hours across the year and you are around $1,030. That is still cheap for 40 TB of transfer and a whole machine, but it is not $34.95.

👉 [Compare the 10 Gbps dual E5-2683v4 configuration](https://cloud.colocrossing.com/aff.php?aff=2350)

## Terms: refunds, cancellation, SLA and who you are contracting with

This is the part that separates ColoCrossing from providers with cleaner paperwork, and it is worth ten minutes before you pay.

> The master services agreement promises 100% uninterrupted transit to the Internet "to all colocation Customers", with a credit of one day of prorated fees for each hour of downtime and a **cap of 50% of that month's fees**. An older terms of service PDF still on the site says ColoCrossing "makes no guarantees of service of any kind" and contains no credit schedule at all.

Marketing pages say "100% uptime SLA" without qualification. Three documents, three positions. Ask which one covers the server you are buying.

> All support requests are billable at $125 per hour in 15-minute increments.

On refunds, there is **no money-back guarantee** on any product page. The older terms say unused fees "may be returned" pro rata after cancellation, which is a possibility rather than a promise.

Cancellation runs through the online billing center. A request submitted less than six days before the invoice due date gets pushed to the next billing cycle, so cancel early rather than on the last day. Contract customers on the master services agreement auto-renew and need 60 days of written notice before the end of term.

The contracting entity is the last loose end. The site footer carries a Managed.com logo marked "Deluxe company" with no explanation, the master services agreement is issued by "HostPapa, Inc., doing business as ColoCrossing" under Ontario law, and the older terms PDF names "ColoCrossing, a division of Velocity Servers Inc." Read whichever agreement appears at checkout, because that is the one you are accepting.

A third-party database records a Trustpilot score of 2.7 for the brand. It is a single number without context on sample size, so weigh it against the written terms rather than instead of them.

## Which plan fits your workload

**Cheapest thing that works: E3-1240v3, 16 GB, $34.95.** One site, one game server, a small database, a VPN endpoint, a backup target. Four cores and eight threads with 16 GB is plenty for that, and 40 TB of transfer removes bandwidth from the conversation. Ask for the 32 GB variant at the same price first.

**Slightly newer platform: E3-1270v6, 32 GB, $59.95.** Roughly 26% more PassMark score, higher clocks, newer architecture. Worth the extra $25 if you run anything CPU-bound and single-threaded.

**Many threads and lots of RAM: dual E5-2683v4, 128 GB, $129.95.** 32 cores and 64 threads with a 10 Gbps port, which no other sub-$160 plan offers. Suits virtualisation, CI runners, large in-memory datasets and busy multi-tenant application stacks. The E5 v4 generation is old, so per-core speed is modest.

**Fast cores: Ryzen 9 7950X or 9950X, from $179.** The page's own hardware note points here if per-core performance matters. Newer DDR5 platforms, NVMe storage and 10 Gbps on most of the Ryzen listings.

**You do not need a whole machine.** ColoCrossing's VPS line starts at $3.95 a month for 1 vCPU, 1 GB RAM, 25 GB SSD and 20 TB of transfer, available in Buffalo, Los Angeles, Chicago, Dallas, Toronto and Dublin. If your project fits in 8 GB of RAM, a $34.95 server is money spent on idle hardware.

## How it compares with other budget providers

| Provider | Entry dedicated | Entry VPS | Notes |
| --- | --- | --- | --- |
| RackNerd | from $139/mo | from $1.83/mo billed annually | More locations across North America, Europe and Asia; Trustpilot 4.3 |
| ServerHub | Xeon from $48/mo | from $5 per 30 days | IPMI and 20 TB included; accepts PayPal |
| Database Mart | from $27/mo | from $2.52/mo | US facilities; cards, PayPal, wire; Trustpilot 4.4 |

CrownCloud also sells VPS and dedicated servers in the US, Germany and the Netherlands and takes cards, PayPal and crypto, though pricing was not available in the data checked here.

The pattern: ColoCrossing wins on transfer per dollar (40 TB on every dedicated listing) and on having a genuinely cheap 10 Gbps option. It loses on entry hardware age, on the absence of a refund window, and on paperwork that names three different companies. Database Mart undercuts it on entry price. RackNerd has more locations and a much stronger Trustpilot record.

## FAQ

**Where exactly is the Buffalo data center?**
325 Delaware Avenue, Buffalo, New York 14202, a 13,000 sq ft facility labelled BUF1. It is positioned for the Northeast US and Canada with onward routes to Europe. Use the Looking Glass at lg.buf.colocrossing.com to test latency from your own users before ordering.

**Is the 100% uptime SLA real?**
A 100% commitment exists in the master services agreement, but it is written for colocation customers, credits one day of prorated fees per hour of downtime, and caps the payout at 50% of the monthly fee. Scheduled maintenance up to 20 minutes a month and causes outside the company's control are excluded. An older terms document promises nothing at all.

**Can I get a refund if I do not like it?**
No money-back guarantee is published on any product page. Cancellation goes through the billing center and needs to be filed at least six days before the invoice due date. Contract customers need 60 days of written notice.

**Is the $34.95 server enough for a busy website?**
For a single site or app on 16 GB, usually yes. The limit is single-thread performance, not capacity: the E3-1240v3 dates from the Haswell era. If your stack is PHP or a heavy database, the $59.95 E3-1270v6 buys about 26% more CPU score for $25 more.

**Do I need to buy backup separately?**
Yes. Servers are unmanaged and recovery work is billable. ColoSafe is $25 a month for 1 TB on one endpoint, or you run your own backup to another provider.

## Before you order

Pick by the constraint that actually binds you. Tight budget and light load: E3-1240v3 at $34.95, with the 32 GB configuration requested first. Modern single-core speed: a Ryzen 7950X or 9950X from $179. Many threads plus 10 Gbps on a budget: the dual E5-2683v4 at $129.95. Not sure you need a whole server: start on a $3.95 VPS and move up when you outgrow it.

Two things to settle at checkout. First, which entity and which SLA document your order is governed by, since the site hosts at least three versions. Second, whether the 32 GB E3-1240v3 really bills at $34.95 or reverts to a higher price once it is in the cart.

👉 [Start from the Buffalo dedicated server page and confirm the 32 GB option in the cart](https://cloud.colocrossing.com/aff.php?aff=2350)
