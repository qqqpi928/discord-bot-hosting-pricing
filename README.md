# Buy Discord Bot Hosting: What $0 Gets You, When $1–$3 a Month Beats Free, and How the 30% First-Payment Discount Actually Works (Plans, Prices, RAM Sizing)

Discord bot hosting costs between $0 and roughly $15 a month, and the number is set by RAM, not by features. For a first bot, start on Bot-Hosting.net's free plan and only pay once the panel shows your process using more memory than the free tier gives you; premium upgrades, credit top-ups and AI token packs on the same account all take **30% off the first payment** when the account is created through a referral link. A moderation or utility bot in a handful of servers usually sits well under 512MB, so buying a $6–$15 tier on day one is the most common way people overspend here.

> **Quick pick:** moderation, tickets, welcome messages or slash commands in one to a dozen servers → Bot-Hosting.net's free plan at $0, upgrade later from the same dashboard. Music, voice, image generation or a web dashboard → budget $3–$7 a month for 2–4GB elsewhere. Either way, register through the referral link before your first payment, because the 30% can only be attached to an account that hasn't paid anything yet.
>
> 👉 [Create a Bot-Hosting.net account with 30% off the first payment](https://bot-hosting.net/?aff=vipgo)

## What Bot-Hosting.net sells, and what each option is for

Bot-Hosting.net runs on a free-plus-upgrade model: the free plan hosts a live bot around the clock, and paid capacity, credits and AI token packs sit in the same account for projects that outgrow it.

| Option | Who it fits | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Free plan | Moderation, utility, ticket and welcome bots in a few servers | $0 | Renewal required to keep the project active | [Start on the free plan](https://bot-hosting.net/?aff=vipgo) |
| Premium plan | Bots that need more resources than the free tier, plus priority support | Quoted when you configure the plan | Monthly or term, chosen at order | [Compare the premium plans](https://bot-hosting.net/?aff=vipgo) |
| Credit top-up | Paying per top-up instead of holding a subscription | 30% off the first top-up with a referral code | One-off | [Top up credits](https://bot-hosting.net/?aff=vipgo) |
| AI token pack | Bots that call AI models as part of their commands | Quoted at order | One-off | [Check the AI token packs](https://bot-hosting.net/?aff=vipgo) |

The paid rows are priced at the point where you configure them, so treat the figure on the order screen as the real one and check it before you confirm. The free row is the part worth understanding first, because that is where most readers will spend their first months.

## How the free plan stays free, and where it bites

The free plan is funded by renewals. The company's own explanation is that the renewal system keeps resources with active projects rather than abandoned servers, which is why a bot that stops being renewed eventually gets suspended. Long-term users describe renewal as easy now, and one complained that the old coin-collecting routine used to eat five minutes per cycle; that routine has been replaced.

Two things follow from this. First, put a recurring reminder in your calendar for whatever renewal interval your project shows, since a lapsed project is not a temporary inconvenience. Second, keep your own copy of the code. When Bot-Hosting.net retired its legacy panel, projects that weren't renewed inside the six-month migration window were deleted, and the company's stated position is that recovery isn't possible because hosting is meant to run a project, not store the only copy of it. Reviews from that migration are the angriest ones on their Trustpilot page; the same page has five-year users praising the price and support replies that resolve tickets within a day or two.

On the reliability side, the public status page for the EU node reported **99.99% uptime over 90 days** and 100% over the previous 30 and 365 days at the time of writing, with measured latency of 41ms from Frankfurt, 100ms from New York, 195ms from Singapore and 225ms from Mumbai. Latency to Discord's gateway is what decides whether slash commands feel instant, and those figures are fine for EU and US communities.

## What bot hosting costs across the market

Entry tiers sit between $1.07 and $1.99 a month, and they are all small: 256MB to 512MB of RAM with 5–10GB of disk. Paying more buys memory and CPU, not extra features.

| Host | Entry plan | Price | What you get, and the next step up |
| --- | --- | --- | --- |
| Gravel Host | Basic | $1.20/mo | 10GB NVMe, one bot, Node/Python/Java; Diamond $2.95, Pro $6.95 with 40GB |
| LuxuryNodes | Rover | $1.07/mo | 512MB RAM, 1 vCPU, 5GB NVMe; 2GB Orbiter $3.78, 8GB Starship Sharded $11.89 |
| EmpireServers | Bot 256 | $1.25/mo | 256MB RAM, 5GB disk; Bot 1G $4.49, Bot 2G $6.99; yearly billing takes 20% off |
| PrivateByte | Nano | $1.99/mo | 512MB KVM, 10GB SSD, dedicated IPv4; $1.58/mo on annual; Spark 1GB $3.49 |
| ZAP-Hosting | Spark | $3.79/mo | 1GB RAM, 1 CPU, 10GB NVMe; Core 2GB $6.79, Pulse 4GB $14.99 |

Two patterns are worth noting. Annual billing moves the entry price by 20–25% at some hosts, which matters only if you're sure the bot survives a year. And the cheapest plans are containers with a fixed memory ceiling, so the upgrade path is a bigger plan, not a settings tweak.

## How the 30% first-payment discount works

The discount is a referral credit, and the rules are narrower than coupon pages usually admit.

- It applies to the **first payment only**, whether that's a plan invoice, a credit top-up or an AI token pack.
- It can be attached by signing up through a referral link, or by typing the code into the Referrals tab **before any payment has been made**. After that it can't be added, and it can't be your own code.
- It **replaces any promotion code or seasonal offer** on that payment rather than stacking with it.
- Gift links are excluded, and if you open several payment pages at once, the first one you actually complete gets the discount.

If you're inviting friends, the referrer earns 30% of what they pay for 90 days, withdrawable from €25 by PayPal or bank transfer once a month. That part costs the buyer nothing and doesn't change the plan or support they get.

👉 [Sign up through the referral link so the 30% attaches to your first invoice](https://bot-hosting.net/?aff=vipgo)

## How much RAM does your bot actually need?

Two hosts quote different baselines for a typical bot: 100–300MB and 40–120MB. The honest answer is that a lean discord.js or discord.py bot with slash commands and moderation fits in a few hundred megabytes, and anything you measure beyond that comes from what you cache.

| What the bot does | Memory to plan for |
| --- | --- |
| Slash commands, moderation, welcome messages, tickets | Under 512MB |
| A local SQLite database, or presence in dozens of servers | 512MB–1GB |
| Member/message caching, a web dashboard, scheduled jobs | 1–2GB |
| Music or voice (Lavalink, ffmpeg), image generation | 2GB and up |
| Already sharded across processes | 4–8GB, sized for every shard |

Sharding becomes mandatory at 2,500 servers, and each shard is its own process, so memory has to cover all of them. Run the bot for a day on the cheapest tier, look at the memory graph, and move up only when that line stays near the ceiling. A dashboard or webhook endpoint also needs a port, which managed panels usually expose without extra cost.

## Traps that take bots offline after you've paid

- **A token in the code.** Keep the Discord token in an environment variable or a `.env` file that never enters Git. If it leaks, regenerate it in the Developer Portal; a leaked token is the fastest way to lose a bot to someone else's commands.
- **Restart loops.** Auto-restart recovers crashes and gateway disconnects, but a bot that dies on startup will crash-loop forever. Invalid tokens, missing privileged intents and syntax errors all look identical in the console, and all of them are code problems the host can't fix.
- **Assuming backups are storage.** Nightly or daily backups are a safety net for the host's disk, not an archive of your project. Keep the repository somewhere else.
- **Forgetting the renewal.** This is the one that actually deletes projects on free tiers, and it's the complaint behind most of the negative reviews on any free host.
- **Buying more than the bot uses.** Upgrading before measuring is how a $0 project turns into a $7 monthly bill for a bot that idles at 80MB.

## Who shouldn't buy hosting at all

If the bot only runs in a server with your friends and you're still learning discord.js or discord.py, run it on your own machine and skip hosting until the code is stable. If you need root access, Docker Compose, several services next to the bot, or a database you administer yourself, a small KVM VPS from $1.99 a month is a better fit than a bot panel, at the cost of maintaining the OS and the process manager.

Managed bot hosting wins in the middle: the bot is written, a community depends on it, and you'd rather not babysit systemd.

## Questions people ask before buying

**Is there a free option that doesn't sleep?** Bot-Hosting.net's free plan is advertised as 24/7 and its status page backs that up, with the renewal requirement as the trade-off. Free tiers elsewhere commonly suspend idle containers after 15–30 minutes, which breaks slash commands.

**Can I run discord.js and discord.py on the same plan?** On Bot-Hosting.net each bot runs its own project, so yes, as long as the combined memory fits. Runtimes elsewhere in the market cover Node.js 20–26, Python 3.12–3.14, Bun, Java, Rust and Go.

**What does it cost to start?** $0 on the free plan. Your first paid invoice, top-up or AI pack is 30% lower with the referral code.

**What happens if I skip a renewal?** The project is suspended, and after the grace period it can be removed. There is no recovery path once it's gone.

**Do I need a VPS instead?** Only if the bot shares a machine with other services you administer. For a single bot, a panel does the same job with less maintenance.

## The decision, in one pass

Buy the free plan if your bot does moderation, tickets or slash commands and lives in fewer than a few dozen servers. Buy a 1–2GB paid tier at $3–$7 a month if it plays music, generates images, caches members or serves a dashboard. Buy a 4–8GB sharded plan only after you've counted shards, and consider a KVM VPS if you want root and Docker.

Before you pay, do three things: measure the bot's memory for a full day, confirm the renewal interval on your project page, and attach the referral code before the first payment leaves your account.

👉 [Start with the free plan or a discounted first payment at Bot-Hosting.net](https://bot-hosting.net/?aff=vipgo)
