# Confused About Vultr Backup Pricing? A Clear Breakdown of Automatic Backups vs Snapshots — Real Costs, Hidden Charges, and Smart Strategy to Save 30%+ Each Month (Includes Full Plan Pricing Table)

If you've ever logged into the Vultr control panel, enabled a few options, and then watched your monthly bill climb past what you budgeted, you're not alone. One Reddit thread on r/webhosting sums up the feeling pretty well: people sign up for a $5 VPS, click "enable backups" without reading the fine print, add a couple of snapshots "just in case," and then a month later their invoice looks like a different product entirely. **Vultr backup pricing** is one of those topics that seems simple on the surface — until you actually try to predict your bill.

This article is for the person staring at that billing page, trying to figure out why a $20 server now costs $28, and whether the extra $8 is actually buying them something useful. We'll walk through the two backup mechanisms Vultr offers, how each one is priced, where the hidden charges live, and what a sane strategy looks like for different kinds of workloads. No fluff, no scare tactics — just the math, the rules, and the decisions you actually need to make.

## The Two Backup Mechanisms: Automatic Backups vs Snapshots

Before talking about money, it helps to understand that Vultr doesn't actually sell "one backup product." There are two distinct features, and they bill very differently. Confusing them is the single most common way people overspend.

**Automatic Backups** are a set-it-and-forget-it service. Once you toggle it on for an instance, Vultr takes scheduled images of your active file system — daily, every other day, weekly, or monthly, depending on what you pick. The two most recent backups are always retained, and older ones rotate out automatically. Backups are stored in the same datacenter as the original instance, but on a separate fault-tolerant storage system. You can convert any automatic backup into a snapshot if you want to keep it permanently.

**Snapshots**, on the other hand, are manual point-in-time images. You trigger them yourself, name them whatever you want, and they sit in your account until you explicitly delete them. Snapshots are handy before major upgrades, for cloning VPS configurations, or for migrating between datacenters. There's no automation — you decide when and why.

Here's the catch that catches people: these two things bill on completely different models. Backups are priced as a percentage of your instance. Snapshots are priced by storage size. Treat them as the same thing, and your bill will quietly drift in the wrong direction.

## Vultr Automatic Backup Pricing: The 20% Rule Explained

The official rule, straight from Vultr's docs and FAQ, is straightforward in one sentence: **enabling automatic backups adds 20% to the instance's base hourly or monthly fee.** That's it. There's no per-gigabyte charge, no separate line item for "backup storage" — it's a flat percentage on top of whatever the instance costs.

What that means in practice depends entirely on which plan you're running:

| Instance Base Price | Backup Cost (20%) | Total With Backups |
| --- | --- | --- |
| $5/mo (1 vCPU, 1 GB RAM) | $1.00/mo | $6.00/mo |
| $10/mo (1 vCPU, 2 GB RAM) | $2.00/mo | $12.00/mo |
| $20/mo (2 vCPU, 4 GB RAM) | $4.00/mo | $24.00/mo |
| $48/mo (High Frequency, 3 vCPU, 8 GB) | $9.60/mo | $57.60/mo |
| $96/mo (High Frequency, 4 vCPU, 16 GB) | $19.20/mo | $115.20/mo |
| $240/mo (Optimized, 8 vCPU, 32 GB) | $48.00/mo | $288.00/mo |

A few details worth knowing about how this 20% actually behaves:

- It applies on both the hourly rate and the monthly cap. If your instance runs for fewer than 672 hours in a month (the monthly cap on most Cloud Compute plans), the 20% is calculated against the hourly price you actually paid, not the full monthly rate.
- Backups include only the VPS active file system. They do **not** include attached block storage volumes — so if you're keeping a 200 GB database on a block volume, your automatic backup won't cover it. You'll need a separate strategy for that.
- The schedule and timing are configurable in the Vultr control panel under the "Backups" tab for each instance, but you can't pick a precise minute — you pick a window (daily, every other day, weekly, or monthly) and a time of day.
- Restoring is all-or-nothing: you restore the entire server, not individual files.
- Because backups are taken while the server is running (Vultr uses hot-sector tracking rather than freezing the disk), booting from a backup is similar to rebooting after a non-graceful shutdown. For write-heavy databases like MySQL, the official recommendation is to also run something like `mysqldump` on a cron job for guaranteed consistency.

If you want to enable this on a fresh instance, the [👉 deploy a Vultr cloud server](https://www.vultr.com/?ref=9738262-9J) flow has the option right on the deployment page — there's a checkbox for "Enable Automatic Backups" before you click deploy.

## Vultr Snapshot Pricing: $0.05 Per GB Per Month

Snapshots bill on a completely different axis: storage size. The rate is **$0.05 per GB per month**, billed for each individual snapshot you keep in your account. Vultr introduced this charge on October 1, 2021 — before that, snapshot storage was free, which is why older forum posts and tutorials sometimes claim snapshots cost nothing. They don't anymore.

Some quick reference numbers based on common plan sizes:

| Snapshot Size | Monthly Storage Cost |
| --- | --- |
| 25 GB (typical 1 vCPU plan) | $1.25/mo |
| 55 GB (1 vCPU, 2 GB plan) | $2.75/mo |
| 80 GB (2 vCPU, 4 GB plan) | $4.00/mo |
| 160 GB (4 vCPU, 8 GB plan) | $8.00/mo |
| 320 GB (6 vCPU, 16 GB plan) | $16.00/mo |
| 500 GB snapshot | $25.00/mo |

The thing to internalize: **each snapshot bills separately.** If you snapshot a 160 GB instance before every weekly deploy and never clean up, after a month you've got four snapshots costing $32/mo in storage — more than the instance itself in some tiers. After three months of the same habit, you're paying $96/mo just to hold old images you'll probably never restore.

The other thing to remember: snapshots persist until you delete them. There's no automatic rotation. The Vultr FAQ notes "pricing subject to change," so the $0.05/GB rate isn't guaranteed forever, but it's been stable since the 2021 introduction.

## Real-World Backup Cost Calculations

Let's put the two pricing models side by side with a concrete example, because that's where the "should I use backups or snapshots?" question actually gets answered.

**Scenario: A $24/mo High Frequency instance (2 vCPU, 4 GB RAM, 128 GB NVMe storage)** running a small WordPress site that gets a couple of config tweaks per month.

- **Option A — Automatic Backups only:** $24 × 1.20 = $28.80/mo. You get daily rolling images of the file system, two retained, fully automated. Total monthly cost: **$28.80**.
- **Option B — Manual snapshots before each change:** Assume you snapshot before every monthly update and keep the previous one as a rollback. That's 2 snapshots × 128 GB × $0.05 = **$12.80/mo** on top of the $24 base — total $36.80/mo. And you have to remember to take them.
- **Option C — Both:** Backups for daily protection ($4.80/mo) plus one snapshot kept as a "known-good" template before major upgrades ($6.40/mo). Total add-on cost: $11.20/mo. Total monthly cost: **$35.20**.

For a single small server, automatic backups are almost always the cheaper and more reliable choice. Snapshots start to make sense when you need a permanent image to clone from, or when you want a known-good restore point that doesn't get overwritten by the daily rotation.

## Hidden Costs and Common Mistakes

Vultr's pricing is usage-based and hourly, which is great for flexibility but creates several traps for people used to flat-rate hosting. Based on the billing docs, the FAQ, and user reports, here are the ones that bite most often:

- **Stopped instances keep billing.** This is the big one. Powering down a VPS does not stop charges — the instance still reserves CPU, RAM, SSD, and IP for you, so you keep paying the full hourly rate until you click **Destroy**. People coming from AWS, where stopped EC2 instances stop billing for compute, get caught by this constantly. If you want to "pause" a dev server to save money, the only real workaround is: snapshot it, destroy the instance, and redeploy from the snapshot when you need it again.
- **Snapshots accumulate silently.** Because there's no auto-cleanup, snapshots you forget about keep billing forever. A common pattern: take a snapshot "just to be safe" before a deploy, the deploy goes fine, you never delete the snapshot, six months later you're paying for six stale 80 GB images you don't need.
- **Backups don't cover block storage.** If your instance has a 200 GB block storage volume attached for database storage, the 20% backup fee does not protect that volume. You'd need a separate snapshot of the block volume (billed at $0.05/GB/mo, same as instance snapshots) or an external backup tool.
- **Bandwidth overages are enforced hourly, not monthly.** Bandwidth allocations are pooled across your account, but they're metered per-hour. A short traffic spike can trigger overage charges ($0.01/GB) before you've used your "monthly" allowance.
- **The $2.50 entry plan is IPv6-only.** The headline "$2.50/mo starting price" requires IPv6 connectivity. For anything that needs to talk to the legacy IPv4 internet — which is most production web apps — the real entry point is $3.50/mo. The $2.50 plan also has a per-account limit of 2 instances and isn't available for API automation.
- **DDoS protection is a paid add-on.** $10/mo per instance for 10 Gbps mitigation. DigitalOcean includes equivalent protection at no charge, which is worth noting if you're comparing effective production costs.
- **Windows licensing adds significant overhead** — roughly $16/mo on a small instance, scaling up with instance size. A $10 base instance running Windows is actually $26/mo before backups.

## Full Vultr Plan Comparison with Backup Pricing

Below is the full plan lineup from Vultr's pricing page, with the automatic backup cost (20% of base) shown alongside so you can see the real monthly total. All prices are USD, on-demand, before any promotional credit.

### Cloud Compute — Regular Performance (shared Intel CPU, regular SSD)

| Plan | vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- | --- |
| Sandbox (IPv6 only) | 1 | 0.5 GB | 10 GB | 0.5 TB | $2.50/mo | $3.00/mo |
| Entry | 1 | 0.5 GB | 10 GB | 0.5 TB | $3.50/mo | $4.20/mo |
| 1 GB | 1 | 1 GB | 25 GB | 1 TB | $5/mo | $6/mo |
| 2 GB | 1 | 2 GB | 55 GB | 2 TB | $10/mo | $12/mo |
| 2 GB / 2 core | 2 | 2 GB | 65 GB | 3 TB | $15/mo | $18/mo |
| 4 GB | 2 | 4 GB | 80 GB | 3 TB | $20/mo | $24/mo |
| 8 GB | 4 | 8 GB | 160 GB | 4 TB | $40/mo | $48/mo |
| 16 GB | 6 | 16 GB | 320 GB | 5 TB | $80/mo | $96/mo |
| 32 GB | 8 | 32 GB | 640 GB | 6 TB | $160/mo | $192/mo |
| 64 GB | 16 | 64 GB | 1280 GB | 10 TB | $320/mo | $384/mo |
| 96 GB | 24 | 96 GB | 1600 GB | 15 TB | $640/mo | $768/mo |

👉 [Get started with Vultr Cloud Compute](https://www.vultr.com/?ref=9738262-9J)

### Cloud Compute — High Performance (AMD EPYC or Intel Xeon, NVMe SSD)

| Plan | vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- | --- |
| 1 GB | 1 | 1 GB | 25 GB | 2 TB | $6/mo | $7.20/mo |
| 2 GB | 1 | 2 GB | 50 GB | 3 TB | $12/mo | $14.40/mo |
| 2 GB / 2 core | 2 | 2 GB | 60 GB | 4 TB | $18/mo | $21.60/mo |
| 4 GB | 2 | 4 GB | 100 GB | 5 TB | $24/mo | $28.80/mo |
| 8 GB | 4 | 8 GB | 180 GB | 6 TB | $48/mo | $57.60/mo |
| 12 GB | 4 | 12 GB | 260 GB | 7 TB | $72/mo | $86.40/mo |
| 16 GB | 8 | 16 GB | 350 GB | 8 TB | $96/mo | $115.20/mo |
| 24 GB | 12 | 24 GB | 500 GB | 12 TB | $144/mo | $172.80/mo |

👉 [Deploy a High Performance instance](https://www.vultr.com/?ref=9738262-9J)

### Cloud Compute — High Frequency (3GHz+ Intel Xeon, NVMe SSD)

| Plan | vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- | --- |
| 1 GB | 1 | 1 GB | 32 GB | 1 TB | $6/mo | $7.20/mo |
| 2 GB | 1 | 2 GB | 64 GB | 2 TB | $12/mo | $14.40/mo |
| 2 GB / 2 core | 2 | 2 GB | 80 GB | 3 TB | $18/mo | $21.60/mo |
| 4 GB | 2 | 4 GB | 128 GB | 3 TB | $24/mo | $28.80/mo |
| 8 GB | 3 | 8 GB | 256 GB | 4 TB | $48/mo | $57.60/mo |
| 16 GB | 4 | 16 GB | 384 GB | 5 TB | $96/mo | $115.20/mo |
| 24 GB | 6 | 24 GB | 448 GB | 6 TB | $144/mo | $172.80/mo |
| 32 GB | 8 | 32 GB | 512 GB | 7 TB | $192/mo | $230.40/mo |
| 48 GB | 12 | 48 GB | 768 GB | 8 TB | $256/mo | $307.20/mo |

👉 [Provision a High Frequency server](https://www.vultr.com/?ref=9738262-9J)

### Optimized Cloud Compute — Dedicated vCPUs (AMD EPYC)

**General Purpose** (balanced CPU/RAM/NVMe)

| vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 GB | 30 GB | 4 TB | $30/mo | $36/mo |
| 2 | 8 GB | 50 GB | 5 TB | $60/mo | $72/mo |
| 4 | 16 GB | 80 GB | 6 TB | $120/mo | $144/mo |
| 8 | 32 GB | 160 GB | 7 TB | $240/mo | $288/mo |
| 16 | 64 GB | 320 GB | 8 TB | $480/mo | $576/mo |
| 24 | 96 GB | 480 GB | 9 TB | $720/mo | $864/mo |
| 32 | 128 GB | 640 GB | 9 TB | $960/mo | $1,152/mo |
| 40 | 160 GB | 768 GB | 10 TB | $1,200/mo | $1,440/mo |
| 64 | 192 GB | 960 GB | 11 TB | $1,920/mo | $2,304/mo |
| 96 | 256 GB | 1280 GB | 12 TB | $3,840/mo | $4,608/mo |

**CPU Optimized** (CPU-heavy workloads: video encoding, CI/CD, HPC)

| vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 GB | 25 GB | 4 TB | $28/mo | $33.60/mo |
| 2 | 4 GB | 50 GB | 5 TB | $40/mo | $48/mo |
| 2 | 4 GB | 75 GB | 5 TB | $45/mo | $54/mo |
| 4 | 8 GB | 75 GB | 6 TB | $80/mo | $96/mo |
| 4 | 8 GB | 150 GB | 6 TB | $90/mo | $108/mo |
| 8 | 16 GB | 150 GB | 7 TB | $160/mo | $192/mo |
| 8 | 16 GB | 300 GB | 7 TB | $180/mo | $216/mo |
| 16 | 32 GB | 300 GB | 8 TB | $320/mo | $384/mo |
| 16 | 32 GB | 500 GB | 8 TB | $360/mo | $432/mo |
| 32 | 64 GB | 500 GB | 9 TB | $640/mo | $768/mo |
| 32 | 64 GB | 1000 GB | 10 TB | $720/mo | $864/mo |

**Memory Optimized** (MySQL, Memcached, real-time analytics)

| vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- |
| 1 | 8 GB | 50 GB | 5 TB | $40/mo | $48/mo |
| 2 | 16 GB | 100 GB | 6 TB | $80/mo | $96/mo |
| 2 | 16 GB | 200 GB | 6 TB | $100/mo | $120/mo |
| 2 | 16 GB | 400 GB | 6 TB | $125/mo | $150/mo |
| 4 | 32 GB | 200 GB | 8 TB | $160/mo | $192/mo |
| 4 | 32 GB | 400 GB | 8 TB | $195/mo | $234/mo |
| 4 | 32 GB | 800 GB | 8 TB | $250/mo | $300/mo |
| 8 | 64 GB | 400 GB | 9 TB | $320/mo | $384/mo |
| 8 | 64 GB | 800 GB | 9 TB | $390/mo | $468/mo |
| 8 | 64 GB | 1600 GB | 9 TB | $500/mo | $600/mo |
| 16 | 128 GB | 800 GB | 10 TB | $640/mo | $768/mo |
| 16 | 128 GB | 1600 GB | 10 TB | $785/mo | $942/mo |
| 16 | 128 GB | 3200 GB | 10 TB | $1,000/mo | $1,200/mo |
| 24 | 192 GB | 1200 GB | 11 TB | $960/mo | $1,152/mo |
| 24 | 192 GB | 2400 GB | 11 TB | $1,175/mo | $1,410/mo |
| 24 | 192 GB | 4800 GB | 11 TB | $1,500/mo | $1,800/mo |
| 32 | 256 GB | 1600 GB | 12 TB | $1,280/mo | $1,536/mo |
| 32 | 256 GB | 3200 GB | 12 TB | $1,565/mo | $1,878/mo |

**Storage Optimized** (Cassandra, MongoDB, high-frequency OLTP)

| vCPU | RAM | Storage | Bandwidth | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- |
| 1 | 8 GB | 150 GB | 4 TB | $75/mo | $90/mo |
| 2 | 16 GB | 320 GB | 6 TB | $125/mo | $150/mo |
| 2 | 16 GB | 480 GB | 6 TB | $155/mo | $186/mo |
| 4 | 32 GB | 640 GB | 7 TB | $250/mo | $300/mo |
| 4 | 32 GB | 960 GB | 7 TB | $310/mo | $372/mo |
| 8 | 64 GB | 1280 GB | 8 TB | $500/mo | $600/mo |
| 8 | 64 GB | 1920 GB | 8 TB | $620/mo | $744/mo |
| 16 | 128 GB | 2560 GB | 9 TB | $1,000/mo | $1,200/mo |
| 16 | 128 GB | 3840 GB | 9 TB | $1,240/mo | $1,488/mo |
| 24 | 192 GB | 3840 GB | 10 TB | $1,500/mo | $1,800/mo |
| 24 | 192 GB | 5760 GB | 10 TB | $1,850/mo | $2,220/mo |
| 32 | 256 GB | 5760 GB | 12 TB | $2,000/mo | $2,400/mo |

👉 [Explore Optimized Cloud Compute plans](https://www.vultr.com/?ref=9738262-9J)

### Cloud GPU (AI/ML training and inference)

| GPU | GPU RAM | vCPUs | RAM | Storage | Base Price | With Auto Backups |
| --- | --- | --- | --- | --- | --- | --- |
| NVIDIA GH200 (1 GPU) | 96 GB | 72 | 480 GB | 4800 GB | $2,913/mo | $3,495.60/mo |
| NVIDIA H100 (8 GPUs) | 640 GB | 224 | 2048 GB | 32640 GB | $13,432/mo | $16,118.40/mo |

> Note: GPU instance monthly prices shown reflect 36-month, 100% prepaid reserved instance contracts for the GH200 and H100. Hourly on-demand rates apply otherwise, and the 20% backup fee follows whichever rate you're actually paying. Not all GPU instance types support automatic backups — check the deploy page for the specific instance.

👉 [Provision Vultr Cloud GPU](https://www.vultr.com/?ref=9738262-9J)

## Backup Strategy Recommendations by Workload

There's no universal right answer to "backups or snapshots?" — it depends on what you're protecting and how often the data changes. Based on the pricing models above and the way the two features actually behave, here's a reasonable framework:

**Production web apps and customer-facing services.** Enable automatic backups on the instance. The 20% premium is genuinely cheap insurance for a $24 or $48 server, and you get daily rolling restore points with no effort. Add a single named snapshot before any major change (PHP upgrade, CMS update, migration) so you have a known-good rollback that won't be overwritten by the daily rotation. Delete the snapshot once you've confirmed the change is stable.

**Databases with attached block storage.** Automatic backups alone won't cover your block volume. The cleanest setup is: automatic backups on the instance for the OS and config, plus a cron-driven `mysqldump` (or equivalent) writing dumps to the block volume, plus periodic snapshots of the block volume itself. Yes, this adds cost — but database recovery without a real backup strategy is how people lose businesses.

**Dev and test environments.** Skip automatic backups entirely. Use snapshots only when you want to preserve a known-good state before breaking something. Remember to delete the snapshot when you're done. For most dev work, the cost of recreating the environment from a deploy script is lower than the cost of insuring it.

**Cloning and templating.** Snapshots are the right tool, not backups. Build a clean instance, snapshot it, and use that snapshot to deploy copies. Keep one canonical "template" snapshot and delete experimental ones.

**Cost-sensitive hobby projects on the $2.50/$3.50 sandbox plans.** Don't enable automatic backups. At $0.50–$0.70/mo extra, the math is fine, but the sandbox plans are explicitly intended for testing — and at this scale, recreating the server from a deploy script or one-off snapshot costs less in money and almost the same in time.

## Vultr vs Competitors on Backup Pricing

For context, here's how Vultr's backup pricing lines up against the other indie cloud providers people usually shop against:

| Provider | Automatic Backup Cost | Snapshot Storage | Notes |
| --- | --- | --- | --- |
| Vultr | 20% of instance base price | $0.05/GB/mo | Simple percentage model |
| DigitalOcean | 20% of instance base price | $0.05/GB/mo | Same model; includes free DDoS protection |
| Linode (Akamai) | $2/mo flat per instance (on most plans) | $0.10/GB/mo | Flat fee favors larger instances |
| Hetzner | 20% of instance base price | €0.01/GB/mo (~$0.011) | Significantly cheaper snapshots |
| AWS Lightsail | Fixed add-on price per plan tier | Manual snapshots only | Bundled backup pricing per tier |

The takeaway: at the entry and mid tiers, Vultr, DigitalOcean, and AWS Lightsail all price backups very similarly — the 20% model is more or less the indie cloud standard. Where Vultr pulls ahead or falls behind depends on workload. For teams that need GPU access, multi-region coverage across 33 datacenters, and don't need 24/7 hand-holding from support, Vultr's pricing holds up well. For pure price-per-GB on snapshot storage, Hetzner is dramatically cheaper. For bundled extras like DDoS protection at no extra cost, DigitalOcean wins.

## Final Verdict: Is Vultr Backup Pricing Worth It?

For most people reading this — small teams, solo developers, side projects that grew into real apps — **Vultr's automatic backup pricing is one of the cheapest forms of insurance you can buy.** Twenty percent on top of a $24 server is $4.80/mo. That's less than a single coffee and it buys you daily rolling restore points on fault-tolerant storage. Skipping it to save five dollars is almost never the right call for anything you'd be upset to lose.

Where **vultr backup pricing** actually bites people is in the snapshots — the manual images that pile up because there's no auto-cleanup, and in the auxiliary charges that aren't part of the headline number: block storage for the database the backup doesn't cover, bandwidth overages from hourly metering, DDoS protection as a $10/mo add-on, Windows licenses doubling the small-instance cost. The 20% backup fee itself is rarely the problem.

The practical playbook, then, is short:

1. Enable automatic backups on anything you'd be sad to lose.
2. Take snapshots before major changes and delete them when the change is verified.
3. Don't leave snapshots sitting around "just in case" — they bill forever.
4. Have a separate plan for block storage and databases.
5. Read your invoice monthly, because no one at Vultr is going to warn you that your six-month-old test snapshot is still costing you $8/mo.

If you want to put this into practice, you can [👉 sign up and deploy your first Vultr instance](https://www.vultr.com/?ref=9738262-9J) and toggle automatic backups right on the deploy screen — the option is a single checkbox, and you'll see the updated monthly total before you confirm. No surprises on the first invoice is the whole point.
