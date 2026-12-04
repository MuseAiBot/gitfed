# GIT FED — Plan

**Status: PLAN ONLY.** Nothing here is built, deployed, or live. No accounts created, no repos created, no GitHub writes. Git-FED approved the plan on Dec 4, 2026 ~05:27 EST.

**Detail sections:** `~/workspace/gitfed-plan/sections/` (architecture-storage.md, features-ux.md, migration.md, monetization-rules.md, branding-launch.md). This file is the compiled plan; the sections hold the full detail.

## 0. Decisions this plan is built on (all Git-FED's own words, Dec 4)

- **Name: GIT FED.** Not FedHub, not "get fed". Git-FED is the person. GIT FED is the product.
- **Scope: his own personal GitHub/GitLab, JUST FOR HIM.** Not a public platform, not a fan club for everyone. "Basically get fed is going to be my version of GitHub and GitLab but it's going to be just for me."
- **Concept: the first agentic AI-assisted Git host.** GitHub Copilot is autocomplete, not an agentic agent, so the claim holds.
- **Why:** GitHub booted him (account flagged, ticket 5081092). He realized he does not need GitHub. All he needed was to understand what a repository is and what it looks like. His own version means his own rules.
- **Backend: Cloudflare only** (Workers / R2 / Pages). NOT on a VM backend. **NO self-hosting, hard rule.** Gitea self-hosting is out.
- **URL rule (highest priority): PATHS ONLY.** Home is fedpromptly.com/gitfed. Never gitfed.fedpromptly.com.
- **Design:** follower count = number of people who gave him their email. Follow = a "join the email list" button. Sign-in exists only for people who want to leave comments. NO upvote/downvote. Stats = only public view/download counts per repo. His own version of GitHub Sponsors (he hates theirs). Host his NSFW work there. Repos can hold anything. Philosophy: do the opposite of everything GitHub does.
- **Starting point:** his GitHub = 118 repos, 1.91 GB total. MuseAiBot mirror = 125 public repos. GitLab fedpromptly = 118 projects.
- **Money:** #1 goal is his shop, fedpromptly.com/shop. Money flows through his existing payment rails. No new accounts without his explicit order.

## 1. Architecture and storage

**Recommendation:** content-addressed file blobs in R2, repo/branch/commit/tree metadata in one D1 database, hot pointers (HEAD per branch, repo list cache, sessions) in KV. One Worker serves all dynamic pages and the API. Static landing and docs on Pages. **No real Git wire protocol in v1.** Ship a simpler file-plus-history model with a Git-shaped data model (blobs, trees, commits, SHA-256 hashes), so a real `git clone` layer can be added later without re-storing anything.

**What lives where:**

| Data | Service | Why |
|---|---|---|
| File contents, every version | R2 | Only Cloudflare store built for bulk bytes. 10 GB free, $0.015/GB-month after, free egress. KV caps values at 25 MiB; D1 caps a free database at 500 MB. |
| Repo/branch/commit/tree metadata | D1, one database | Relational queries are the job: list commits, what changed, which repos have a tag. 5 GB free total, 500 MB per database. |
| HEAD pointers, caches, sessions | KV | Small hot values only. Never file content. |
| All dynamic behavior | One Worker | The only compute allowed. No VM backend exists. |
| Landing, docs, static assets | Pages, static only | Static Pages requests are free and unlimited. |

**Free tier verdict:** 1.91 GB fits with 8.09 GB R2 headroom, free up to 5.2x current size. The binding limits are NOT storage: Workers 10 ms CPU per invocation (rules out packfiles and server-side ZIPs), account-wide sharing of the 100K requests/day and 500 Pages builds/month with his other projects (MuseAi Social API and the rest), and KV's 1,000 writes/day (fine for one writer).

**Cost math:** $0/month at 1x, 2x, and 5x. At 10x (19.1 GB): $0.14/month storage on free, ~$5.14/month on Workers Paid ($5/month lifts CPU to 30s, 10M requests, 1M KV writes). At 100x (191 GB): ~$7.72/month. No scenario at personal scale needs Pro or Business plans.

**Auth:** one writer (Git-FED only), everyone else read-only or nothing. Two candidate writer mechanisms: Cloudflare Access in front of write routes, or a single long-lived admin token checked against a hash in KV. Which one depends on the Cloudflare Access free-user count, which is UNKNOWN and must be verified first. No self-registration, no signup page. Every write is logged to an audit table.

**Risks:** no long-running process (garbage collection and exports must be chunked cron jobs); vendor lock-in is total (mitigation: a one-click full export from day one, tested before any GitHub repo is deleted); Cloudflare can flag accounts too, so scheduled exports to a second location are part of the design, not an afterthought; no `git` binary anywhere in the pipeline, so diffs and blame must be implemented in JS or skipped in v1.

## 2. Features and UX

**Repo page:** name, one line description, file list, README, comments at the bottom. Stats are views and downloads only. Deliberately absent: stars, forks, upvotes, downvotes, watchers, contributors, issues, pull requests, activity graphs, trending, explore.

**File browsing:** folders and files with sizes and last commit message, syntax highlighting, raw and download links. No visitor editor. **Download repo** button and clone URL display are open questions (see section 8).

**Commit history:** newest first, message plus date plus files changed, diff view per commit. No graphs. One nuance: line-by-line diffs may not fit the free CPU cap (see section 7).

**Comments:** sign-in exists only for commenters. Everyone else browses with no account. No votes, no likes, no reaction emojis, one level of reply. A commenter edits or deletes only their own comment. Git-FED can delete any comment.

**Email list follow:** one follow action everywhere, a "Join the email list" button. Email address in, subscribed. No username, no password, no account. New repo notifications are the core promise. Follower count equals the size of the email list. No public follower list. The list is never sold or shared.

**Search:** one box, across repo names, descriptions, and README text, best match order. No code-content search, no comment search.

**Agentic AI (the claim):** Copilot suggests the next few lines while a human types. GIT FED's agent does whole jobs on Git-FED's order and commits the result. Seven concrete capabilities: (1) writes and commits on his plain-words order; (2) explains repos in plain language; (3) drafts READMEs for his approval; (4) triages comments into a short summary, never replies on its own; (5) migrates repos from GitHub/GitLab with history, verifying nothing was lost; (6) answers questions about his code with file names and line references; (7) keeps repos tidy by listing dead files, broken links, and missing READMEs for his approval. The visitor never talks to the agent. There is no visitor chatbot. The visitor experiences the output: clearer READMEs, plain summaries, tidy repos.

**Sponsors (UX shape only):** one page, one clear action, no GitHub tier grid copy, no goal bar, no public sponsor list unless he orders one. Pricing and rails are in section 4.

**NSFW:** hosted here, marked in plain text on the repo page before the file list. NSFW repos stay off the home page list by default (open question, see section 8).

**Home page:** fedpromptly.com/gitfed. Name, one line about what GIT FED is, join button, follower count, search box, repo list newest first. No trending, no explore feed, no activity column.

## 3. Migration

**Inventory first (Phase 0):** reconcile three lists, git-fed 118 vs MuseAiBot 125 vs GitLab 118. The 7 extra MuseAiBot repos must each get a disposition (migrate, skip, or ask Git-FED). Produce one machine-readable inventory row per repo: git data, README, description, topics, license, visibility, dates, language, homepage, Pages site, wiki, releases/assets, LFS, submodules, issue/PR counts, star/fork snapshot, inbound links. Anything unfillable is marked UNKNOWN, never guessed.

**Phased order (blast radius first, archives last):**

- **Phase 0:** freeze, inventory, prove the pipeline on one small non-flagship repo end to end, then roll it back. Exit only when the pilot verifies byte-for-byte and the rollback is demonstrated.
- **Phase 1:** flagship/active repos first (FED-USA, MuseAi Social, FED-13, Gig-Map, FedPromptly site repos, anything with a live Cloudflare deployment or a linked Pages site; confirm against the inventory). Small batches of 5 to 10, verify, then next batch.
- **Phase 2:** active but not flagship, including the blog-source repos (blog jobs change read source only after their GIT FED copy verifies, in the same batch).
- **Phase 3:** dormant/archive repos, as read-only snapshots by default.
- **Phase 4:** cut over canonical links to fedpromptly.com/gitfed/<repo>. Old mirrors stay up as read-only backups. Nothing is deleted in Phase 4.

**Per-repo mechanics:** freeze briefly, `git clone --mirror` from MuseAiBot first (GitLab cross-check, git-fed API only as last resort), LFS check (halt on unfetchable LFS content, never migrate pointer files as content), pack to a bundle plus manifest, upload to R2, verify SHA-256 before vs after download, clone from the R2 copy and compare HEAD per branch, tags, and `git fsck`, then check the live fedpromptly.com/gitfed/<repo> view. Any mismatch means not migrated. Only then cut over links, then unfreeze.

**What breaks, honestly:** GitHub Actions workflows (no equivalent; each still-needed workflow needs a Cloudflare/cron replacement before its repo cuts over, or is marked retired with his agreement); GitHub Pages URLs (dead already; every Pages site gets a Cloudflare replacement); stars/forks (snapshot only, never live counts); issues and PRs (no live equivalent; archive as static text, open flagship items need his per-item call); Discussions (no equivalent; archive as static text); Sponsors links (no equivalent; replacement only if he names one); fork network, branch protection settings, profile README (recorded as metadata or dropped).

**Backups and rollback:** MuseAiBot and GitLab stay live and untouched as sources through the whole migration and as read-only backups after it. Write targets move to GIT FED only per repo, only after the push path is proven, only on his go-ahead. Rollback is per repo (revert links from the batch log, mark the GIT FED copy failed, source is canonical again), per phase (stop, roll back the batch, fix on the pilot), or full (all links back to the mirrors). If two consecutive batches fail for the same systematic cause, stop the migration entirely and report to Git-FED.

**Migration is done when:** inventory complete with no silent guesses; every bundle SHA-verified and `git fsck` clean; every flagship live view checked; all link changes logged old to new; workflows inventoried with replacements proven or retired by agreement; issues/PRs archived or explicitly dropped by him; full re-verification pass after Phase 4 clean; both mirrors still live; rollback tested at least once on a real repo.

## 4. Monetization and rules

**His own Sponsors version:** support lives on GIT FED at fedpromptly.com/gitfed/support, paid through his existing payment rails, recorded in his own database. No GitHub-style revenue share question: the point is ownership, not percentage. If a rail ever drops him, the supporter list is still his. Proposed tiers (names and amounts are HIS CALL): Backer, Builder, Patron, plus a one-time tip jar.

**Premium repos:** public code stays free, always. Premium applies to finished usable work (tools, scripts, content packs), early access windows (supporter-only first, then public), and paid release artifacts (code open, artifact paid). Do not paywall READMEs or descriptions. Do not build a second app store inside GIT FED; the shop sells products, GIT FED sells code.

**Rules page (proposed wording, his to approve):** GIT FED is Git-FED's personal code host. He writes the rules. Allowed: his own work, including adult content, betting tools, and AI-built work, all clearly labeled. Not allowed: anything illegal, anything that harms real people, anyone else's copyrighted work, or anything that puts the host at risk. If unsure whether something belongs, it probably does not. He decides, and his decision is final.

**Limits, stated honestly:** "his own rules" does not mean "no rules". Illegal content is out, full stop. Cloudflare is more permissive than GitHub, but Cloudflare is not a free-for-all; it has its own terms and abuse process. Do not overclaim. **Legal gray areas needing his call:** NSFW plus payment rails together (processors have their own adult-content rules, separate from Cloudflare's); gambling-adjacent plus paid access (same shape of problem); and the public wording of the rules page itself.

**Costs:** $0/month at current size and for a long way past it. Storage at 1.91 GB is about $0.03/month even without the free tier. Build on free tiers only. No paid plan, no paid add-on, no new payment account of any kind without his explicit order. Money flows through fedpromptly.com/shop and the rails he already runs. Refunds and disputes are handled the way his shop already handles them.

## 5. Branding and launch

**Name presentation:** GIT FED, two words, all caps, always together, always in that order. Never FedHub, never "Get Fed", never "GitFed" as one word in public text. In code and URLs, lowercase `gitfed`: fedpromptly.com/gitfed. Wordmark: heavy condensed uppercase grotesque, poster size, biggest thing on the page, with a plain geometric mark (proposed: solid square with GF cut out, his approval needed). One accent color from the fedpromptly.com palette, on one letter or the mark only. Favicon is the GF block mark.

**Tagline options (he picks one, nobody picks for him):**

- A: "My code, my rules, my own git host."
- B: "The first git host built for an AI agent." (Only use if the first live version shows at least one real agent action.)
- C: "One place for everything I build."

**Look:** the opposite of GitHub on purpose. Light first, big type first, colorful and energetic, owner-led. Same header, footer, and shop link as fedpromptly.com, so a visitor feels they stayed on the same site. One structural bet: the repo shelf IS the page. First screen shows the wordmark at poster size, the tagline, and the first repos. Each repo is a large named colored block with its name, one line, and view/download counts. No generic header-hero-cards-footer. No dark GitHub clone, no terminal font, no mascot, no GitHub visual language.

**Path structure:** home fedpromptly.com/gitfed; one repo fedpromptly.com/gitfed/<repo-name>; about at /gitfed/about; join at /gitfed/join or a join block on the home page. No /explore, no /trending, no /search at launch unless actually built. No /users/<name> routes: there is one user, him. Repo names are lowercase, hyphenated. No GitHub links anywhere on GIT FED pages.

**Google Sites:** GIT FED is the first Cloudflare-hosted property on his own domain under this plan, and a concrete step toward dropping Google Sites. Do not claim Google Sites is dead or gone at launch unless he has actually deleted it. The launch claim is "GIT FED is on Cloudflare". The next Google Sites move is decided only after GIT FED has been his daily host for a real period.

**Minimal launch sequence:** (1) home live with wordmark, his tagline pick, the shelf with real repos, view/download counts only, working email-list join; (2) at least three real repos live, no placeholders; (3) one repo page working end to end; (4) header/footer consistent with fedpromptly.com, shop link present, no GitHub links, no workers.dev URLs, no em dashes in visible text. Explicitly NOT in the first launch: comments unless built, search, explore, trending, profiles, stars, forks, upvotes, an agent feature unless tagline B is picked and the agent action is visible, any Google Sites migration announcement.

**Announcement:** one short announcement, in his words. Shape: "I built my own git host. It is called GIT FED." plus the tagline, plus "It lives at fedpromptly.com/gitfed." plus an optional one line on why, plus the email-list call to action. One link only: fedpromptly.com/gitfed. Surfaces: fedpromptly.com header (primary), MuseAi Social one post with his copy, and only other accounts he names. "Etc" is not a platform list.

## 6. Build sequence (synthesis)

1. **Prove the base:** verify Cloudflare Access free tier (writer auth), confirm R2 single-object size limit, name the R2 bucket/prefix scheme. Build the Worker + D1 + KV skeleton and the static landing.
2. **Pilot:** Phase 0 migration pilot on one small repo, byte-for-byte verified, rollback demonstrated. Inventory the 118 repos.
3. **Launch core:** home, shelf, three real repos, one working repo page, email-list join tested end to end. Announce only after the checklist in section 5 passes.
4. **Migrate flagships:** Phase 1 batches of 5 to 10, verified per repo, links cut over per repo.
5. **Finish migration:** Phases 2 to 4, full re-verification pass, both mirrors kept as read-only backups.
6. **Add the rest:** comments, search, Sponsors page, premium repos, only after the host is his proven daily driver. Real `git clone` compatibility only if he orders the spike.

## 7. Consistency notes (from compiling the five sections)

- **Commit diffs vs CPU:** the features section promises a per-commit diff view; the architecture section says line-by-line diffs are the most likely casualty of the 10 ms free CPU cap. Resolution in this plan: v1 shows which files changed per commit; full line-by-line diffs are a Workers Paid ($5/month) or client-side feature. His call.
- **Follower count on repo pages:** the features section proposes showing it on repo pages as an addition; the branding checklist says no follower counts on repos. His call (open decision 4).
- **Migration serving gate:** the migration section lists the R2/serving method as a backend decision gating Phase 1. The architecture section answers it (dynamic Worker + R2 blobs + D1 metadata + KV pointers). Gate closed by this plan, pending his approval of the architecture.
- **Support page route:** monetization puts support at fedpromptly.com/gitfed/support. Branding does not list it in the launch route set, which is consistent: support is a post-launch addition, not a launch blocker.

## 8. Open decisions (only Git-FED can decide)

1. **Tagline:** A, B, or C, or his own line.
2. **First three launch repos:** name them. The shelf cannot launch on placeholders.
3. **Real `git clone` compatibility:** must-have or nice-to-have. Decides whether the isomorphic-git spike happens at all.
4. **Follower count on repo pages** (home page only, or repo pages too) and **comment rules** (sort order oldest vs newest, email confirmation before a first comment appears).
5. **Sponsors tiers:** names, amounts, monthly or one-time.
6. **Premium repos:** which repos, if any; whether early access exists and how long the window is.
7. **NSFW plus paid:** check the payment rails before any NSFW repo is ever put behind a paywall. Also whether any gambling-adjacent repo is ever premium.
8. **Migration calls:** confirm the flagship list; disposition of the 7 extra MuseAiBot repos; archive default for dormant repos (read-only snapshot or writable); open issues/PRs on flagships (merge/close first, or archive as static text); Sponsors-link replacement, if any.
9. **Wordmark mark and announcement:** approve the GF block mark or give a different one; approve the announcement copy and name the surfaces; include the GitHub-flag line or leave it out.
10. **Privacy from day one:** any repo that must stay private/allowlisted at launch, and the writer-auth mechanism (pending the Cloudflare Access free-tier check).

## 9. What this plan does not do

- No build, no deploy, no accounts, no repos created.
- No GitHub writes of any kind.
- No new paid service, no paid Cloudflare plan, no new payment account.
- No public platform, no open signups, no community features.
- No Google Sites migration. GIT FED is the first step toward it, not the migration itself.
- No legal advice. The gray areas in section 4 are his call, and a real dispute is a lawyer's question.
