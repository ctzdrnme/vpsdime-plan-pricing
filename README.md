# VPSDime plans: all 25 packages priced per GB, when Premium is worth 4x Linux, and the limits the sales pages skip (full tables)

VPSDime lists 25 packages right now: 11 Linux, 7 Premium, 7 Windows. The cheapest is Linux4GB at $5/month for 2 vCPU, 4GB of dedicated RAM, 20GB of NVMe and 1TB of monthly traffic, and for most people who search for VPSDime plans that is the one to buy. Premium starts at $20/month. Windows starts at $15/month with the Server licence included.

What follows is the arithmetic behind those numbers: what each package costs per gigabyte of RAM, what an annual prepay actually saves, which line fits container stacks and remote desktops, and the rules that decide whether VPSDime works for you at all. Prices come from the VPSDime product catalogue as read on 14 November 2026.

> **Quick pick.** Most readers: Linux4GB at $5/mo. Need more than 6GB of RAM: Linux6GB at $7 and up, about $1.17 per GB. Need dedicated cores, custom ISOs or kubeadm: Premium from $20. Need a Windows desktop: WIN6GB at $15 with the licence bundled.
>
> 👉 [See all VPSDime plans and what is in stock](https://vpsdime.com/a/4877)

## All 25 VPSDime plans

### Linux VPS (11 plans)

| Plan | vCPU | RAM | NVMe | Traffic | Price |
| --- | --- | --- | --- | --- | --- |
| Linux4GB | 2 | 4GB | 20GB | 1TB | [ $5/mo](https://vpsdime.com/a/4877) |
| Linux6GB | 4 | 6GB | 30GB | 2TB | [ $7/mo](https://vpsdime.com/a/4877) |
| Linux12GB | 4 | 12GB | 60GB | 4TB | [ $14/mo](https://vpsdime.com/a/4877) |
| Linux18GB | 4 | 18GB | 90GB | 6TB | [ $21/mo](https://vpsdime.com/a/4877) |
| Linux24GB | 4 | 24GB | 120GB | 8TB | [ $28/mo](https://vpsdime.com/a/4877) |
| Linux30GB | 4 | 30GB | 150GB | 10TB | [ $35/mo](https://vpsdime.com/a/4877) |
| Linux36GB | 4 | 36GB | 180GB | 12TB | [ $42/mo](https://vpsdime.com/a/4877) |
| Linux72GB | 4 | 72GB | 360GB | 24TB | [ $84/mo](https://vpsdime.com/a/4877) |
| Linux108GB | 4 | 108GB | 540GB | 36TB | [ $126/mo](https://vpsdime.com/a/4877) |
| Linux144GB | 4 | 144GB | 720GB | 48TB | [ $168/mo](https://vpsdime.com/a/4877) |
| Linux288GB | 4 | 288GB | 1440GB | 96TB | [ $336/mo](https://vpsdime.com/a/4877) |

### Premium VPS (7 plans, dedicated cores)

| Plan | Dedicated cores | RAM | NVMe | Traffic | Price |
| --- | --- | --- | --- | --- | --- |
| Premium4GB | 1 | 4GB | 60GB | 2TB | [ $20/mo](https://vpsdime.com/a/4877) |
| Premium8GB | 2 | 8GB | 120GB | 4TB | [ $40/mo](https://vpsdime.com/a/4877) |
| Premium12GB | 3 | 12GB | 180GB | 6TB | [ $60/mo](https://vpsdime.com/a/4877) |
| Premium16GB | 4 | 16GB | 240GB | 8TB | [ $80/mo](https://vpsdime.com/a/4877) |
| Premium24GB | 6 | 24GB | 360GB | 12TB | [ $120/mo](https://vpsdime.com/a/4877) |
| Premium32GB | 8 | 32GB | 480GB | 16TB | [ $160/mo](https://vpsdime.com/a/4877) |
| Premium64GB | 16 | 64GB | 960GB | 32TB | [ $360/mo](https://vpsdime.com/a/4877) |

### Windows VPS (7 plans, licence included)

| Plan | vCPU | RAM | NVMe | Traffic | Price |
| --- | --- | --- | --- | --- | --- |
| WIN6GB | 2 | 6GB | 50GB | 4TB | [ $15/mo](https://vpsdime.com/a/4877) |
| WIN8GB | 4 | 8GB | 100GB | 8TB | [ $20/mo](https://vpsdime.com/a/4877) |
| WIN12GB | 5 | 12GB | 150GB | 12TB | [ $30/mo](https://vpsdime.com/a/4877) |
| WIN16GB | 6 | 16GB | 200GB | 16TB | [ $40/mo](https://vpsdime.com/a/4877) |
| WIN32GB | 8 | 32GB | 400GB | 32TB | [ $80/mo](https://vpsdime.com/a/4877) |
| WIN64GB | 12 | 64GB | 800GB | 64TB | [ $160/mo](https://vpsdime.com/a/4877) |
| WIN128GB | 16 | 128GB | 1600GB | 128TB | [ $320/mo](https://vpsdime.com/a/4877) |

All prices are USD per month, exclude tax, carry no setup fee and renew at the same rate. Linux vCPU figures are shared Intel Xeon cores and the RAM is dedicated to your container. Premium cores are yours alone. There is a fourth line, Storage VPS, built on HDD RAID10 for backups and archiving, but the official catalogue currently marks every Storage plan out of stock, so it is not in these tables. A couple of third-party directories still list Storage prices; treat those as unconfirmed until the order form shows the plan as available.

## What a year of VPSDime actually costs

An annual prepay is the monthly price multiplied by twelve, with no discount attached. Linux4GB bills $60 for a year, Linux6GB $84, Linux12GB $168, Linux24GB $336. A third-party tracker that re-checked the 4GB plan 53 times between 11 October and 3 December 2026 recorded $5.00 every single time, with the annual option at $60 up front and no setup fee. Quarterly and semi-annual terms are priced proportionally, so they land in the same place.

That stability is worth more than it sounds. Hosts that advertise a cheap first year and raise the renewal later make the second invoice the real decision point; here the renewal rate is the rate on the page, and VPSDime states prices have not been raised since 2013. Three years of Linux4GB comes to $180. Three years of Linux12GB comes to $504. You can put those numbers in a budget without setting a reminder to check a renewal email in month thirteen.

There are no coupons, promotions or bulk discounts either, which is why you will not find a working VPSDime promo code. Anything advertising one is stale or not from VPSDime.

The entry price also holds up against the market. A comparison of 96 monthly 4GB plans puts Linux4GB third cheapest, against a median of $17.16.

👉 [Check the Linux 4GB plan at $5/mo and its billing options](https://vpsdime.com/a/4877)

## The per-GB math behind each line

Divide price by RAM and three clean numbers fall out.

**Linux:** $1.17 per GB on every plan above the entry tier. $7 ÷ 6GB, $14 ÷ 12GB, $42 ÷ 36GB, $126 ÷ 108GB and $336 ÷ 288GB all land at roughly $1.167. Linux4GB is the outlier at $1.25 per GB, about 7% more per gigabyte for being the smallest size.

**Premium:** $5 per GB on the first six tiers, rising to $5.63 per GB on Premium64GB. That is roughly 4.3 times the Linux rate.

**Windows:** exactly $2.50 per GB on all seven plans, from $15 ÷ 6GB up to $320 ÷ 128GB. The Windows Server Datacenter licence sits inside that figure, so the RAM comparison with the Linux line overstates the Windows markup.

The $3.83 per GB premium on Premium buys dedicated CPU cores, NVMe dedicated for write-heavy workloads, a KVM stack that accepts custom ISOs, BSD and kernel modules, kubeadm for a real Kubernetes node, and nightly backups included instead of $5/month extra. Containers, a database, a game server or a mail relay will run happily on the Linux rate. A workload that needs its own kernel or predictable single-core throughput is the case where 4.3x is simply the price of entry.

## Linux, Premium or Windows?

**Linux VPS** runs on LXC containers for new deployments, with dedicated RAM, enterprise NVMe in RAID10 and a managed network firewall. You can resize up or down online without a reboot and without losing the IP, which matters if you are still guessing at how much RAM your stack needs. The OS list runs from Ubuntu 26.04 and Debian 13 through AlmaLinux, Rocky, CentOS Stream, Fedora, OpenSUSE, Alpine Edge and Oracle Linux 9; Ubuntu 24.04 also gets one-click Coolify, Traccar, Immich and Code Server. Optional nightly backups cost $5/month.

One detail the plan table makes easy to miss: every Linux plan from 6GB to 288GB has 4 vCPU. Going from Linux6GB to Linux288GB multiplies your memory by 48 and your core count by one. If you need more CPU, it is $5/month per additional core, or a move to Premium, where core counts scale with the plan up to 16.

**Premium VPS** is KVM with CPU, RAM and write-intensive NVMe all dedicated to you. Nightly backups are included, kept three days, stored off-site and downloadable as a disk image. Resizing is one-way: you can upgrade, but you cannot move to a smaller Premium plan later.

**Windows VPS** is Hyper-V with Windows Server Datacenter licensing bundled, RDP plus a browser console, and a choice of Windows Server 2025, 2022 or 2019. Core counts are more generous here than on the Linux line, which is why the 128GB tier carries 16 vCPU.

## Limits that decide whether VPSDime fits

Every product is self-managed. VPSDime runs the hardware, network and virtualisation; the operating system and everything inside it is your job. No managed migrations, no software management, no cPanel or Plesk licences for sale. Paid one-off help exists if you get stuck: server management at $10 per 10 minutes, plus setup work for Varnish, FTP, remote desktop and cPanel hardening.

Other things worth knowing before you pay:

- No free trial, no GPU instances, no nested virtualisation, no Terraform provider. A management API exists but has to be enabled by ticket.
- One dedicated IPv4 per VPS. IPv6 on request by ticket. Self-service reverse DNS. No floating IPs and no private VLAN, so multi-server private networking needs an overlay such as Tailscale.
- 10 Gbps uplink with metered monthly traffic. Outbound port 25 is open for low-volume mail. Large DDoS attacks are null-routed rather than absorbed.
- Prohibited: torrents and P2P, Tor nodes, public VPN or proxy services, crypto mining (staking is allowed), bulk email, email address verification or list cleaning, adult content, gambling and reselling. The full list lives in the AUP.
- Two-factor authentication is mandatory on every account.
- Orders placed over a VPN or proxy are flagged, and service is not offered to nationals or residents of Türkiye.
- Support is ticket-only, in English, around the clock. The stated SLA is 99.9% network uptime and 99.99% power uptime, with credits on request rather than automatic.

Add-ons, if you need them: extra vCPU $5/month per core, extra storage $2.50/month per 10GB, extra bandwidth $4/month per 1TB, extra IP $2/month, Offloaded MySQL $20 one-off, free DNS hosting, and a $4 one-off charge to move a VPS to another location.

## Refunds, ordering and stock

The 72-hour money-back guarantee applies to your first service only. To claim it, set the cancellation type to "Immediate" in the client area and open a ticket. After that window there are no prorated refunds. Refunds for cryptocurrency and Alipay payments are issued as account credit rather than back to the source.

Sign-up needs accurate contact and billing details. There is no ID or KYC check, but every order gets a human review, and a first order can take about 15 minutes to come through.

Stock and locations move, so the order form is the authority. The 14 November 2026 catalogue snapshot had Linux orderable in Dallas, Los Angeles, Amsterdam and London, and Premium and Windows in Los Angeles, Dallas and Amsterdam. The site's data-centre list is longer, including Seattle, Piscataway NJ and Maidenhead in the UK, but not every line is sold in every one of them, and moving a VPS between locations changes its IP.

👉 [Open the order form to confirm your plan and location](https://vpsdime.com/a/4877)

## FAQ

### Will my renewal price go up?

VPSDime states prices have not been raised since 2013 and that plans renew at the same rate. Because there are no promotional rates, there is also no promotional rate to expire.

### Is there an annual discount?

No. Twelve months costs twelve times the monthly price: $60 for Linux4GB, $84 for Linux6GB, $168 for Linux12GB, $336 for Linux24GB. Prepaying buys convenience, not a lower rate.

### Can I downgrade later?

On Linux, yes. Resizing works in both directions, online, without a reboot and without changing the IP. On Premium you can upgrade but cannot move down to a smaller Premium plan.

### Is the Windows licence included?

Yes. Windows VPS runs Windows Server Datacenter with the licence inside the monthly price, so $15 for WIN6GB covers the OS as well as 6GB of RAM, 50GB of NVMe and 4TB of traffic.

### How do I get IPv6?

Open a ticket after ordering. One IPv4 address is included by default; IPv6 is added on request.

### Can I run Docker or Coolify?

Yes. Self-hosted applications are one of the stated use cases, and Ubuntu 24.04 images come with one-click installs for Coolify, Traccar, Immich and Code Server.

## Which VPSDime plan to buy

Match the plan to the workload rather than to the biggest number in the table:

- A single Docker stack, a low-traffic site, a dev box: **Linux4GB, $5/mo**. It is the third cheapest 4GB plan in its monthly comparison group and there is no renewal jump to plan around.
- Several self-hosted services, a database with cache, a game server: **Linux12GB at $14** or **Linux24GB at $28**. The per-GB rate is the same from 6GB to 288GB, so pick by memory pressure, not by tier.
- Needing your own kernel, custom ISO, BSD, kubeadm or write-heavy disk: **Premium4GB at $20**, accepting the one-way resize.
- A Windows desktop, RDP host or Windows-only tool: **WIN6GB at $15**, with the licence included.
- Backup and archive storage: Storage VPS is marked out of stock in the official catalogue, so check the order form before you plan around it.

Two things to confirm before you pay. First, that your preferred location shows stock for that specific line on the order form. Second, whether you genuinely need dedicated CPU cores, because that decision alone moves the price from about $1.17 per GB to $5 per GB.

👉 [Pick your VPSDime plan and check current stock](https://vpsdime.com/a/4877)
