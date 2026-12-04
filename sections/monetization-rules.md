# GIT FED — Monetization and Rules

Worker 4 of 5 — planning section. Plan only. No prices set, no payment links created, no accounts opened, no legal advice given. Every dollar figure marked as a proposal or a known cost is either grounded in the brief or labeled as such; everything else is HIS CALL.

## 1. His own Sponsors version

GitHub Sponsors is a middleman model: GitHub sets the tiers, takes the cut, owns the relationship, and can pull the plug when an account gets flagged — which is exactly what happened to him (account flagged, ticket 5081092). GIT FED flips that. He is the platform, so he sets the terms, keeps the relationship, and nobody can deplatform his own host.

### How it works (proposed)

- **Support lives on GIT FED itself, at fedpromptly.com/gitfed/support** (paths only, per his URL rule — no subdomain, no third-party page as the home of it).
- A visitor picks a support tier, pays through his existing payment rails, and gets a supporter badge + access listed under that tier. Payment is processed by his own shop stack (fedpromptly.com/shop), not by a platform.
- **No GitHub-style revenue share.** GitHub Sponsors takes 0% today but GitHub controls the rails and the account; the point here is not the percentage, it is ownership. His existing payment rails carry whatever processing cost they already carry — no new fee is invented here.
- Supporters are recorded in his own database (Cloudflare Worker + KV/D1), not on a third party's dashboard. If a rail ever drops him, the supporter list is still his.

### What supporters get (proposed tiers — NAMES AND AMOUNTS ARE HIS CALL)

- **Backer** — supporter badge on GIT FED, name on a supporters page, early look at public repo updates.
- **Builder** — everything above, plus early access to new repos before they go public, and access to premium repos (see section 2).
- **Patron** — everything above, plus direct input on what gets built next (a private request channel, not a vote he is bound by), and credit in release notes.
- **One-time tip** — no tier, no recurring anything, just a tip jar. Some people will never subscribe and will still throw money once; the tip jar catches that.

HIS CALL: tier names, tier amounts, whether tiers are monthly or one-time, and whether the supporters page lists real names, handles, or is anonymous by default.

### How it differs from GitHub Sponsors (the part he hates, fixed)

| GitHub Sponsors | GIT FED version |
|---|---|
| GitHub owns the page, the rails, the account | He owns the page, the rails, the account |
| Flagged account = sponsors gone overnight | His host, his rules, no flag to fear from his own platform |
| Tiers and features set by GitHub | Tiers and perks set by him, changeable any time |
| Supporters are GitHub's users first | Supporters are his visitors, recorded in his own database |
| Payouts on GitHub's schedule and rules | Payouts are his shop's payouts, on rails he already runs |

## 2. Premium repos: what is paid vs free on a personal-only host

This is the awkward question, because GIT FED is personal-only — it is not a public platform with other people's repos. "Premium" here does not mean a marketplace. It means: some of his own work is free to look at, some of it you pay to get.

### Proposed split

- **Free, always:** public repos, READMEs, browsing, cloning public code. The whole point of replacing GitHub is that his work stays visible and his links stop dying. Locking everything behind pay would defeat that.
- **Premium (paid) repos:** repos that contain finished, usable, money-adjacent work — the kind of thing someone would otherwise buy. Examples from his own stack, as categories only: finished tools and scripts, the good versions of things he has iterated on, content packs, and anything he built specifically to sell.
- **Early access:** a new repo is supporter-only for a window (his call on the length, e.g. 30 days is a common shape, not a recommendation), then goes public. This turns his normal building habit into a supporter perk without permanently locking anything away.
- **Paid downloads:** a repo's release artifact (a built APK, a zip, a finished bundle) can be paid while the source stays free to read. Code open, artifact paid. This matches how he already sells: the shop is the storefront, GIT FED is the shelf.

### What NOT to do

- Do not paywall the README or the repo description. A paywalled repo nobody can see is a repo nobody buys.
- Do not invent per-repo prices per file or per clone. One price per repo or per release, set by him, or it is free.
- Do not build a second app store inside GIT FED. He already has the Muse AI App Store concept and fedpromptly.com/shop. GIT FED sells his code; the shop sells his products. Keep the two lanes separate unless he orders a merge.

HIS CALL: which repos, if any, are premium; whether early access exists at all; the length of any early-access window; and whether paid downloads live on GIT FED or stay on the shop with GIT FED only linking to them.

## 3. Content rules page — plain English, for HIS platform

GIT FED is his own host with his own rules. That is the whole reason it exists. But "his own rules" does not mean "no rules" — it means he writes them, and Cloudflare still sits underneath him, so the rules have two layers: what he allows, and what the layer below him still forbids.

### What he allows (his stated intent)

- **NSFW work.** He wants to host NSFW work there and set his own rules for it. GitHub flagged him; his own host does not have to. Adult content he makes, clearly labeled, is allowed on GIT FED.
- **Gambling-adjacent work.** Betting tools, odds work, the sports-betting lane — allowed. It is his work, and his own host does not answer to GitHub's content policies.
- **AI work.** AI-assisted and AI-generated code, agents, and content — allowed, obviously. This is the first agentic AI-assisted Git host; AI work is the point, not an edge case.
- **Anything legal that GitHub would have flagged anyway.** That is the use case: the stuff that got his account in trouble, hosted where he makes the call.

### What he still must not host

- **Illegal content, full stop.** His own rules do not override the law. No CSAM, no non-consensual intimate content, no stolen credentials or live payment data, no malware built to harm others, no content that facilitates real-world crime. "My own rules" ends where the law begins.
- **Cloudflare's own limits still bite.** Cloudflare is more permissive than GitHub, and that is a real difference — but Cloudflare is not a free-for-all. Cloudflare has its own terms and its own abuse process, and a host sitting on Workers/R2/Pages can still be actioned if it hosts content Cloudflare will not carry. Do not overclaim this: Cloudflare being "far more permissive than GitHub" is true as a comparison, not a guarantee. The exact line of what Cloudflare will and will not carry for a small personal host is a legal gray area.
- **Copyrighted material he does not own.** Hosting other people's copyrighted work as if it were his is a DMCA problem no matter whose server it sits on. His own work is fine; other people's is not, unless licensed.

### Legal gray areas — NEEDS HIS CALL

- **NSFW + payment rails together.** Adult content is one thing; taking money for adult content through his existing payment rails is another. Payment processors have their own adult-content rules that are separate from Cloudflare's. If a premium repo is NSFW and paid, which rail processes it matters. HIS CALL, and worth a real check before any NSFW repo is ever put behind a paywall.
- **Gambling-adjacent + paid access.** Same shape of problem: betting tools are fine to host, but selling access to them can trip a payment rail's gambling policy. HIS CALL whether any gambling-adjacent repo is ever premium.
- **How public the rules page itself is.** The rules page lives at fedpromptly.com/gitfed/rules. Does it name NSFW explicitly, or say "adult content, labeled"? The wording is his, and it is public-facing, so it is also a statement about his brand. HIS CALL.
- **No legal advice in this section.** Nothing here is legal advice. If a gray area turns into a real dispute, that is a lawyer's question, not a plan document's.

### Draft rules page (proposed wording, his to approve or rewrite)

> GIT FED is Git-FED's personal code host. He writes the rules here.
> Allowed: his own work, including adult content, betting tools, and AI-built work — all clearly labeled.
> Not allowed: anything illegal, anything that harms real people, anyone else's copyrighted work, or anything that puts the host itself at risk.
> If you are not sure whether something belongs here, it probably does not. He decides, and his decision is final.

## 4. Running costs

### Today (grounded in the brief)

- **Storage: 118 repos, 1.91 GB.** That is the whole current footprint.
- **Cloudflare R2 free tier: 10 GB.** His 1.91 GB fits inside free with about 8 GB of headroom.
- **Past free: $0.015/GB-month.** At current size, even if the free tier vanished tomorrow, storage would be about $0.03/month. Storage is not the cost driver here.
- **Workers and Pages free tiers** cover the hosting and the site itself at personal scale. No spend is required to stand this up.

### If it grows (math, not a forecast)

- R2 at $0.015/GB-month: 10 GB is $0.15/month, 50 GB is $0.75/month, 100 GB is $1.50/month. Storage stays trivial until he is storing hundreds of gigabytes, which 118 repos at 1.91 GB is nowhere near.
- The real cost driver is not storage, it is **egress and operations if traffic ever spikes** — R2 has no egress fees, which is the reason it is the right pick, but Workers request volume and any database reads (KV/D1) scale with use. At personal scale this is still free-tier territory.
- **Honest shape of the bill:** $0/month at current size and for a long way past it; single-digit dollars a month even if the repo count triples and traffic grows with it. The spend to watch is not R2, it is any paid tier he ever opts into on Workers or the database — and he opts into nothing without his own order.

### Cost rules for the build

- Build on free tiers only. No paid Cloudflare plan, no paid add-on, no upgrade of any kind without his explicit order.
- No new paid service of any kind introduced by this plan. If a worker's design needs a paid tier, the design is wrong.

## 5. How money flows

- **Through his existing shop and payment rails.** Support payments, premium repos, paid downloads, and tips all flow through fedpromptly.com/shop and the payment rails he already runs. GIT FED is the shelf and the supporters page; the shop is the till.
- **No new payment accounts.** No new Stripe account, no new PayPal account, no new processor, no new payout setup — none of it is proposed here, and none of it happens without his explicit order.
- **No new middleman.** The entire point of the Sponsors replacement is cutting out the platform in the middle. Adding a new payment middleman inside GIT FED would rebuild the thing he is escaping.
- **Supporter records are his.** Who paid, what tier, when it renews — stored in his own database on his own host. If a rail changes its rules, he still has the list and can move it.
- **Refunds and disputes** are handled the way his shop already handles them, on the rail that took the payment. GIT FED does not invent a second refund policy.

HIS CALL: whether support payments live on the shop as products, or GIT FED calls the rails directly; and whether supporter status is checked at purchase time only, or re-verified on an ongoing basis.
