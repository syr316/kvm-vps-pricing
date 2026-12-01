# Cheap KVM VPS hosting: what $3 a month actually buys, why the plan page and the cart disagree, and which slice to pick

BuyVM's cheapest KVM slice costs $3.00 a month for 512MB of RAM, 10GB of SSD and unmetered transfer on a 1Gbps port. That runs one small site, a proxy, a bot or an uptime monitor, and it will fall over under a MySQL instance you actually care about. One gigabyte of RAM costs $5.00 at checkout, and that is the smallest plan most readers should be looking at.

Two things complicate the decision on this brand. The public plan page still shows prices from before an October price adjustment, so the number you read and the number the cart charges are not the same. And the entry price looks weak next to InterServer's $3 for 2GB, until you notice BuyVM throws in unmetered bandwidth, which almost nobody else does in this bracket.

> **Most readers should start with Slice 1024 at $5.00/month.** That buys 1GB of RAM, 20GB of SSD, one fair-share core and unmetered 1Gbps, enough for a small web app or a handful of containers. It is also the smallest slice where Windows Server templates carry no extra licence charge. 👉 [Check current slice pricing and stock at BuyVM](https://my.frantech.ca/aff.php?aff=7343)

## The full BuyVM slice lineup

BuyVM is the consumer brand of FranTech Solutions, which has been selling these slices since 2010. Everything below is KVM with full root access.

| Slice | vCPU | RAM | SSD | Price for new orders | Order |
| --- | --- | --- | --- | --- | --- |
| KVM Slice 512 | 1 fair-share core | 512MB | 10GB | $3.00/mo | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 1024 | 1 fair-share core | 1GB | 20GB | $5.00/mo | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 2048 | 1 fair-share core | 2GB | 40GB | $10.00/mo | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 4096 | 1 dedicated core | 4GB | 80GB | $20.00/mo | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 8GB | 2 dedicated cores | 8GB | 160GB | $38.00/mo | [Order the 8GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 12GB | 3 dedicated cores | 12GB | 240GB | $56.00/mo | [Order the 12GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 4 dedicated cores | 16GB | 320GB | $75.00/mo | [Order the 16GB slice](https://my.frantech.ca/aff.php?aff=7343) |

The ladder keeps going up to 32GB of RAM. Storage for these four is not published in the same notice, so confirm capacity with support if it matters:

| Slice | Dedicated cores | RAM | Price for new orders |
| --- | --- | --- | --- |
| KVM Slice 20GB | 5 | 20GB | $95.00/mo |
| KVM Slice 24GB | 6 | 24GB | $115.00/mo |
| KVM Slice 28GB | 7 | 28GB | $130.00/mo |
| KVM Slice 32GB | 8 | 32GB | $145.00/mo |

Every slice includes one IPv4 and a /48 IPv6 block, 1Gbps unmetered, five free snapshots per location, and access to 100+ OS templates through the Stallion control panel. There is a SolusVM-compatible API for automation, and payment runs through card, PayPal, crypto or Alipay.

## What cheap looks like elsewhere, and where BuyVM sits

The sub-$10 KVM market has three or four reference points worth memorising. Prices below are the ones each provider published on its own site; the Luxvps figures were read in August 2026 and are shown including tax.

| Provider | Entry price | What that buys | The catch |
| --- | --- | --- | --- |
| InterServer | $3.00/mo | 2GB RAM, 30GB SSD, 2TB transfer, KVM, root | Sold in slices you add or remove; monthly billing |
| Luxvps (Xeon Tiny) | €4.50/mo | 1 vCore, 4GB RAM, 30GB NVMe, 5TB, 4 daily backups, IPv4 and Windows included | Entry price applies to the Xeon line only |
| Rad Web Hosting | $11.57/mo | 256MB RAM, 4GB SSD, 1TB transfer | Promo price requires a 36-month prepayment |
| Vyper Hosting | £8.00/mo | 4GB DDR5, 2 vCores, 50GB NVMe, 500Mbps | The advertised "from £2.50" tier is not listed with specs |
| BuyVM | $3.00/mo | 512MB RAM, 10GB SSD, unmetered 1Gbps | Least RAM in this group |

Read that as a RAM-per-dollar contest and BuyVM loses badly. Its ladder sits at a flat $5 per gigabyte of RAM from 512MB all the way to 32GB. InterServer charges $1.50 per gigabyte. Luxvps charges a little over €1. If your workload is memory-bound, a small Postgres instance or a JVM app, you are paying a premium here for something you are not using.

Read it as a bandwidth contest and the picture flips. Unmetered gigabit at $3 a month is rare; Contabo throttles its €5.50 tier to a 200Mbit port, and Rad's cheapest plans cap transfer at 1TB. If you are running a media proxy, a download mirror, a seedbox-adjacent job or anything that moves terabytes, per-gigabyte RAM pricing is the wrong metric.

One caveat on the word "unmetered": no cap is published, and the acceptable use policy is where the real limit lives. Read it before you plan to saturate a gigabit for days at a time.

## The price you see is not the price you pay

This is the part that catches people who research first and buy later. BuyVM's plan page still advertises the older ladder: $2 for 512MB, $3.50 for 1GB, $7 for 2GB, $15 for 4GB. The cart charges $3, $5, $10 and $20.

The company sent customers a notice in October explaining why. After what it describes as more than 15% increases from most of its data centre and bandwidth suppliers over six months, it revised the ladder. Existing services move to $2.50, $4.50, $8.50 and $17 at the next renewal, no earlier than July 1. New orders pay the higher column from the moment they check out.

The notice also states that BuyVM had never raised prices before this. That claim is worth weighing against what it means for you: the plan page has not been updated to match the cart, so budget from the cart figure, not the marketing page.

The legacy Intel Slice 512, advertised at $24 per year, has been showing as out of stock.

👉 [See what each slice costs at checkout](https://my.frantech.ca/aff.php?aff=7343)

## Backups, DDoS filtering and the real monthly number

BuyVM's headline price is not the whole bill if you want the features most people assume are included.

Nightly backups are a paid add-on at 10% of the plan's base price, or $0.50/month flat on the 512MB and 1GB plans. Backups run nightly, seven days are retained, and you restore them yourself from the Backups & Snapshots tab. There is no documented way to download a copy, and the terms put backup responsibility on you. The five free snapshots per location are a separate feature and not a substitute for off-server copies.

DDoS filtering is listed at $3/month per IPv4. Block storage runs $1.25/month per 256GB.

Do the arithmetic on the $3 slice: $3.00 plus $0.50 for backups is $3.50 a month, or $42 a year. Add DDoS filtering and you are at $6.50 a month, which is more than double the sticker. The same comparison across the market shows why this matters. Luxvps includes four daily backups, IPv4 and Windows in its €6.95 EPYC price with no add-ons. Hetzner charges 20% of the plan price for backups plus €0.50/month for an IPv4 address, Contabo charges €1.65/month for auto backup and €8.00/month for Windows, and OVH charges €1.84/month to extend backup retention from 24 hours to seven days.

Tax makes it worse. Hetzner, Contabo and OVH all publish net prices, and Contabo's site renders whichever VAT rate it detects on your connection, so the same €5.50 plan shows as €6.55 at Germany's 19% and €6.88 at 25%. If you compare headline numbers across providers without fixing the tax basis, the ranking you produce is meaningless.

👉 [Order the 512MB slice and add nightly backups](https://my.frantech.ca/aff.php?aff=7343)

## Stock, support and the things that are genuinely missing

Small slices go out of stock regularly. Several product pages carry an out-of-stock notice, and the FAQ says stock is restocked daily. Check before you plan a migration around a weekend.

Support is tickets only, through the billing portal, with billing and pre-sales questions also accepted by email. The stated hours are 24 hours on weekdays, with weekend tickets typically answered within about two hours; different pages on the site give different business hours, so treat the weekday window as the reliable one and the rest as approximate. There is an active Discord where staff and long-term users answer questions, often faster than a ticket.

The service is unmanaged. No uptime SLA is published. If a broken kernel at 2am needs to be someone else's problem, this is the wrong product, and Liquid Web's $17/month memory tier with 24/7/365 support across phone, chat and ticket is the shape of what you would be buying instead. If you want a control panel with a support scope attached, InterServer sells cPanel and DirectAdmin on top of its $3 slices.

Independent review coverage is mixed rather than glowing. Trustpilot sits at 3.8 out of 5 across 948 reviews, and the recurring complaints are the ones you would expect from a budget provider: stock, and the unmanaged model. The recurring praise is price and bandwidth.

Billing is prorated to the first of the month, which is worth knowing if you sign up on the 28th.

## Which slice fits which job

**512MB, $3.00.** A static site behind Caddy, a WireGuard endpoint, a monitoring agent, a small Telegram bot, an IRC bouncer. Anything with a memory footprint under about 300MB after the OS. Not a database host.

**1GB, $5.00.** One small web app with SQLite or a lightly used MySQL, a Docker host running two or three small containers, a game server for a handful of players. Also the cheapest slice where Windows Server templates are licensed at no extra charge, though the OS list on the site still names Server 2008 R2 and 2012 R2, which reads as stale copy; confirm what you will actually get.

**2GB, $10.00.** A real database, a CI runner, a Mastodon or Matrix node for personal use, a build machine. This is the first slice with enough headroom that you stop thinking about memory every week.

**4GB and up, $20+.** The jump to a dedicated core at Slice 4096 is the meaningful upgrade in the whole ladder; everything below it shares a core. Above 4GB you are buying for multi-site hosting, container fleets or game servers with real player counts.

Most readers land on 1GB or 2GB. The 20GB to 32GB slices exist for people consolidating several small VPS instances onto one box, and if you are not already doing that, the price difference buys a lot of InterServer slices.

## FAQ

**Is this actually KVM, or OpenVZ with a new label?**
KVM. Full hardware-level virtualisation with its own kernel, which is why custom ISO installation and Windows templates are possible at all. OpenVZ containers share the host kernel and cannot do either.

**Can I run Windows?**
Windows Server templates are included at no licence charge on slices with 1GB of RAM or more. The published OS list still shows Server 2008 R2 and 2012 R2, so verify the current image list before you buy for that reason alone.

**What happens at renewal?**
There is no promotional price that expires into a higher one; the plan price is the plan price. The October adjustment is a general increase, and customers on existing services were moved to $2.50, $4.50, $8.50 and $17 at renewal rather than to the new-customer column. Whether that holds for accounts opened today is a question for a pre-sales ticket.

**Can I get a refund?**
Three days, per third-party plan documentation. Confirm the window and conditions in the terms before ordering, because three days is short and it is not a free trial.

**Can I add extra IPv4 addresses?**
Yes, and DDoS filtering is priced per IPv4 at $3/month, so a stack of extra addresses multiplies that line.

## Before you order

Two things to check on the order form, both of which change the total: whether the cart is charging you $3/$5/$10 or the older plan-page figures, and whether backups are ticked on at $0.50/month. The first decides whether your budget is right, the second decides whether you have a recovery path when a disk goes bad.

The rule of thumb that survives all of this: one small site or a proxy goes on the 512MB slice at $3, a small app or a container host goes on 1GB at $5, and anything with a database you would miss goes on 2GB at $10. The dedicated core at $20 is the upgrade to make when you notice CPU steal, not before.

👉 [Start with Slice 1024 at BuyVM](https://my.frantech.ca/aff.php?aff=7343)
