# Is BuyVM Reliable? Cheap Slices, a Two-Month Backup Outage, and a 3-Day Refund Window (Full Plan Table, Stock, Port 25, SLA)

BuyVM is reliable enough for a Plex library, an IRC bouncer, a WireGuard endpoint, or a staging box you can rebuild from a script. It is not reliable enough to be the only home for a store that takes orders while you sleep. The 99.9% uptime figure has no SLA credits behind it, backups in Las Vegas sat broken for roughly two months in 2026 according to the customer who reported it, and support sometimes goes quiet for days in the middle of an outage.

The prices have also moved. New orders now start at **$3/month for the 512MB slice and $5/month for 1GB**, following a price adjustment BuyVM circulated in October 2026. The $2 and $3.50 numbers in most reviews are what existing customers were paying, and their renewals are climbing too. That gap explains a lot of the confusion in older threads.

> **Quick pick:** the 1GB slice at $5/month handles a VPN, a bouncer, a small mail relay, or two or three containers. Step up to 2GB at $10/month if a database shares the box. If your actual need is media storage, skip the slices and price a Block Storage Slab: $1.25 per 256GB per month, up to 10TB, served over a 40Gbit InfiniBand fabric.
> 👉 [See the current slice lineup and pricing](https://my.frantech.ca/aff.php?aff=7343)

## The full plan list, and what the October price change did to it

The ladder runs from a 512MB slice to 32GB of RAM with 8 cores, all on Ryzen 3900X hosts with NVMe storage and unmetered 1Gbps ports. Four locations: Las Vegas, Piscataway (New Jersey), Miami, and Luxembourg.

| Plan | RAM | Cores | NVMe | Monthly (new orders) | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512MB | 512 MB | 1 | 10 GB | $3.00 | [ Order 512MB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1GB | 1 GB | 1 | 20 GB | $5.00 | [ Order 1GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2GB | 2 GB | 1 | 40 GB | $10.00 | [ Order 2GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4GB | 4 GB | 1 | 80 GB | $20.00 | [ Order 4GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 8 GB | 2 | 160 GB | $38.00 | [ Order 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 12 GB | 3 | — | $56.00 | [ Order 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB | 4 | 320 GB | $75.00 | [ Order 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB | 5 | — | $95.00 | [ Order 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB | 6 | — | $115.00 | [ Order 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 28GB | 28 GB | 7 | — | $130.00 | [ Order 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 32GB | 32 GB | 8 | 640 GB | $145.00 | [ Order 32GB](https://my.frantech.ca/aff.php?aff=7343) |

All prices USD, monthly. Two footnotes worth knowing before you compare against a review written last spring:

- Existing customers renew at $2.50 / $4.50 / $8.50 / $17 / $34 / $50 / $66 / $83 / $100 / $116 / $132 depending on tier. Still below the new-order column, but the grandfathered $2 and $3.50 rates are ending.
- BuyVM's price notice lists RAM and core counts for the 12GB through 28GB tiers but not disk size. Published NVMe figures run 10GB on the 512MB slice up to 640GB on the 32GB slice. The 4GB tier and above are sold as dedicated cores.

Add-ons that change the maths:

- **Block Storage Slabs:** $1.25 per 256GB per month, capped at 10TB, separate from your slice.
- **DDoS protection:** $3/month per IP. Not bundled. Unprotected IPs get upstream-only filtering.
- **Backups:** 10% of the slice price, taken nightly with 7-day retention, restored from the Stallion panel.
- **Snapshots:** 5 free per location.
- **Licences:** free DirectAdmin, free Windows Server on the older 2008 R2 and 2012 templates.
- **IPv6:** a /48 per slice.
- **Not offered:** GPU, ARM, managed databases, object storage, load balancers, CDN, managed Kubernetes.

## Is BuyVM reliable? What the public record shows

The advertised uptime is 99.9%, and there is no formal SLA with credits attached. Treat that number as a marketing claim rather than a term you can invoice against. What you actually get is a ticket queue and an unusually active community.

### Where it holds up

Two customer write-ups from late 2025 cover months rather than days, which makes them more useful than the one-star reviews. One ran a 1GB KVM in Las Vegas for eight months and reported no reboot he didn't cause himself, latency to Portland steady around 35ms, and a support agent who had a KVM console open within 20 minutes after he locked himself out with netfilter rules. The other ran a 1TB storage KVM in the same city: two network hiccups and one six-hour outage in the first ten days, then months of stability, plus a broken fstab fixed on a Sunday in four hours. That customer had moved from an $80/month provider in Madrid and said BuyVM's replies were faster.

Longer-term users describe multi-year stretches with little downtime. One 2026 thread has a long-standing customer saying nothing much changed after Francisco sold the business, apart from buying block storage or extra VMs becoming a chore.

### Where it breaks

Backups are the clearest 2026 failure. A Las Vegas customer reported that from May 13 he could not create new backups or snapshots. On June 2, support told him the backup servers were under maintenance and it would be a week or more, then stopped answering his follow-ups. His July update: still no response, still broken, moving providers. He also pointed to another public report of the same problem running since January 2026. If your workflow depends on snapshotting before a change, that is the failure that matters, and it ran for weeks without a public explanation.

Outages follow a pattern. A March 2026 thread has a customer down for eight hours with a high-priority ticket left unanswered for days, and other users in the same thread describing 24+ hours of silence on a dead server, followed by an apology and no root-cause writeup. Threads from late 2025 and early 2026 record multi-hour interruptions where the status page lagged reality, plus a Miami incident with 12 hours of degraded bandwidth.

Node quality varies. Some slices land on quiet hosts and some share a contended one, which is why two people on the same plan can report completely different experiences. Luxembourg has documented peak-hour bandwidth contention; the US locations come out cleaner.

## Support: minutes in business hours, days when a node dies

During US business hours, ticket replies are often minutes. A review of the provider puts the median at 15 to 30 minutes, with sub-five-minute responses common. There is no live chat and no phone number.

That queue behaves very differently when a whole node goes down. The same review documents 24+ hour silences on unreachable servers and snapshot failures, and customers in the threads above describe waiting days for a first reply. Discord is the informal fast lane: staff read the questions channel, and customers ping their ticket numbers there when the portal goes quiet. It works when someone is around, and it is not a support contract.

## Refunds, and the real monthly cost of a $3 slice

Refunds are limited to **three days from the order, and only on PayPal or credit card payments**. Crypto and Alipay are non-refundable. Cancel on day four and unused time becomes account credit that can never be withdrawn.

Test everything inside 72 hours: provisioning, panel access, IPv6, disk speed, and whether the port you need is open. After that, you are committed.

Then add the extras. A 512MB slice with DDoS protection and backups comes to about **$6.30/month**, more than double the sticker price. On the 1GB slice it is $5 plus $0.50 for backups plus $3 for protection, so $8.50. Skip the protection if nothing you run attracts attacks. Game servers, IRC networks, and anything politically loud do attract them.

👉 [Check the plan ladder and start with the smallest slice that fits](https://my.frantech.ca/aff.php?aff=7343)

## Stock decides whether you can buy at all

KVM slices and Block Storage Slabs go out of stock across all four locations in unpredictable batches. Community trackers and Discord notification bots exist because of it. Customers report occasionally catching the cheap tiers during a restock window, while block storage almost never reappears; a 2024 thread describes slabs selling out within minutes of a drop, with people running scripts to watch the store.

The order of operations that works: subscribe to a stock notifier first, buy when capacity appears, and plan the migration afterwards. Do not schedule a launch around a restock date you cannot predict.

## Port 25, IP reputation, and the other network limits

Outbound ports 25, 465, 587 and 2525 are dropped at the network edge by default. Unblocking takes a Billing/Sales ticket. Established accounts often get approval within minutes; new accounts with no payment history can be refused. If you are building a mail server, open that ticket the moment the VPS is provisioned and keep MX records pointed elsewhere until you have written confirmation.

IP reputation is the harder problem. One customer's personal mail relay was rejected by Gmail within a day of going live. Forum users describe BuyVM's address pools as among the dirtiest they have dealt with, with IPs sitting on Spamhaus and abuse lists. That is what happens when anyone can rent an address for $3.

IPv6 arrives as a /48 per slice, but routing depends on the upstream path. Users report v6 connectivity dropping for minutes while v4 stays up, and Matrix federation timing out over v6. BGP sessions are not available on slices below a certain price point; one customer who asked was told no.

"Unmetered" means fair use, with the details scattered across the knowledge base and Discord. One customer reports pushing 40–60TB a month without suspension and contrasts that with providers who cut the port at the first overage. Sustained saturation of a 1Gbps port is a different conversation.

## Which slice fits which job

- **Media library, Plex, Jellyfin, rsync backups:** a Block Storage Slab at $1.25 per 256GB, mounted from a small slice. This is the one thing BuyVM prices better than almost anyone else in the budget tier.
- **Mail relay:** the smallest slice that fits, port unblock first, and expect deliverability problems from the IP you are given.
- **VPN, IRC bouncer, monitoring node, bot:** 512MB or 1GB.
- **Dev and staging:** 2GB at $10 is comfortable, and snapshots make rollbacks easy when they are working.
- **Anything customer-facing:** run it somewhere with an SLA, or run it here with your eyes open and backups elsewhere.

## Who should not buy BuyVM

- Anyone who wants a money-back window longer than 72 hours.
- Anyone who needs SLA credits, live chat, or a phone number during an incident.
- Anyone whose launch date depends on getting capacity on a specific day.
- Anyone hosting mail for other people from a brand-new account.
- Anyone who needs managed databases, object storage, or a load balancer in the same bill.

## A price anchor from outside

A forum poster weighing alternatives quoted Servarica's V3 KVM Slice 2 at $4/month or $44/year: 2GB RAM, 2 vCPU, 60GB NVMe, 6TB of transfer on a 10Gbps port. That is more transfer for less per year than BuyVM's 1GB slice, and he passed on it because the 1:1 CPU-to-RAM ratio did not suit his workload. People frustrated by BuyVM's ticket queue also name Vultr, Netcup and Hetzner as landing spots. None of them price bulk storage the way the slabs do.

## FAQ

**Can I get a refund if I don't like it?**
Within three days, and only if you paid by PayPal or card. Crypto and Alipay payments are not refundable, and credit from a later cancellation cannot be cashed out.

**Can I send email from a BuyVM VPS?**
Yes, after a ticket to unblock the mail ports. The address you receive may already be on blocklists, so test delivery to Gmail and Outlook before moving a real mailbox over.

**Will Plex run on the cheapest slice?**
The slice runs Plex; the media lives on a Block Storage Slab. Slab availability is the limiting factor, not CPU.

**Is there an SLA?**
99.9% is advertised with no credit framework. Nothing is refunded automatically when uptime slips, so the only remedy is a ticket.

**Was BuyVM acquired?**
Customers have been asking since at least early 2026, and one long-term user says nothing changed after Francisco sold the business. Nobody has produced an announcement confirming a buyer or a date, and out-of-stock pages that point visitors toward Cloudzy are part of why the story keeps circulating. Treat the specifics as forum talk.

## Before you pay

1. Decide which failure you can absorb: a 72-hour refund window, no SLA credits, and a queue that can go quiet mid-incident.
2. Pick the smallest slice that runs the workload, and put bulk data on a slab rather than a bigger slice.
3. Open the port-25 ticket and set a stock notification before you need either one.
4. Keep your own backups. Las Vegas backup and snapshot failures ran for weeks in 2026, and the terms put backup responsibility on you regardless.

If a $5 slice plus a $1.25-per-256GB slab covers your project, this is still one of the cheapest ways to run it.

👉 [Order the slice that matches your workload](https://my.frantech.ca/aff.php?aff=7343)
