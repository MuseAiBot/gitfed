# GIT FED — Architecture and Storage

Worker 1 of 5 — PLAN ONLY. No building, no accounts, no repos, no deploys.
Decisions this section is built on: name GIT FED; personal-only host for Git-FED, not a
public platform; backend on Cloudflare (Workers / R2 / Pages) only; NO self-hosting, NO VM
backend; URL is a path, fedpromptly.com/gitfed, never a subdomain; all web apps Cloudflare
only; zero GitHub writes ever.

Measured starting point: his GitHub is 118 repos, 1.91 GB total.
All Cloudflare numbers below were checked against Cloudflare's own docs/pricing pages
(developers.cloudflare.com) and secondary summaries of those pages on Dec 4, 2026.
Anything not verified is marked UNKNOWN.

---

## 1. Recommendation in one paragraph

Store repo content as content-addressed blobs in R2, repo/branch/commit metadata in one
D1 database, and hot pointers (HEAD per branch, repo list cache) in KV. Serve the web UI
from a Worker (dynamic) with the marketing/landing pages as static Pages assets. Do NOT
implement the real Git wire protocol in v1: use a simpler file-plus-history model with a
Git-shaped data model (blobs, trees, commits, SHA hashes) so a real `git clone` / `git push`
layer can be added later without re-storing anything. The whole thing fits inside the
Cloudflare free tier today, and even at 10x current size the bill is about $5.14/month.

---

## 2. What lives where

| Data | Lives in | Why this service and not the others |
|---|---|---|
| File contents (every version of every file) | **R2** (Standard storage class) | Files belong in object storage. R2 is the only Cloudflare store built for bulk bytes: 10 GB free, $0.015/GB-month after, free egress. KV caps values at 25 MiB and charges per write; D1 caps a free database at 500 MB total. Neither can hold 1.91 GB of files. |
| Repo / branch / commit / tree metadata | **D1** (one database, e.g. `gitfed-meta`) | Relational queries are the whole job here: "list commits on branch X", "what changed in commit Y", "which repos have tag v1.2". D1 is SQLite at the edge, 5 GB free total, 5M rows read/day and 100K rows written/day free. |
| HEAD pointers, repo-list cache, session tokens | **KV** (one namespace, e.g. `gitfed-cache`) | Small, hot, read-often values. KV reads are globally fast and cheap. A HEAD pointer is ~100 bytes. KV is for pointers and caches ONLY, never file content. |
| All request handling (API, auth checks, page rendering, uploads, downloads) | **Workers** (one Worker, e.g. `gitfed-api`) | The only compute allowed: there is no VM backend. Every dynamic action is a Worker invocation. |
| Landing page, docs, static marketing assets | **Pages** (one project, static only) | Static Pages requests are free and unlimited. Keep Pages dumb and static; all dynamic behavior lives in the Worker. |

### Object key scheme (R2)

One bucket, e.g. `gitfed-repos`. Keys are content-addressed so identical files are
stored once, across all 118 repos:

```
blobs/<sha256>/<first-2-chars>/<full-sha256>     # raw file bytes, immutable
```

A commit never copies file bytes. It stores a tree (in D1) that maps paths to blob
hashes. Pushing a new version of one file = one new R2 object + D1 rows. Unchanged
files cost zero new storage. This is the same idea Git uses (Git hashes by SHA-1;
GIT FED should use SHA-256, which is what R2/Workers crypto gives natively).

### Metadata schema (D1, one database)

```
repos       (id, slug, name, description, visibility, created_at, default_branch)
branches    (repo_id, name, head_commit_id)          -- head also mirrored in KV
commits     (id, repo_id, parent_ids, author, message, created_at, tree_id)
trees       (id, repo_id, commit_id, path, blob_sha256, mode, size)
tags        (repo_id, name, commit_id)
allowlist   (email, added_at)                        -- reader access list
audit_log   (actor, action, repo_id, at)             -- who pushed/deleted what
```

Scale check (estimate, not measured): 118 repos. If the average repo has ~500 commits,
that is ~59,000 commit rows; at ~200 bytes a row, ~12 MB. Trees dominate: if the
average repo has ~200 files and ~500 commits, worst case ~11.8M tree rows — but trees
are only written for files that changed in a commit, so realistically far less.
Even at 1M tree rows, D1 is well inside its 500 MB per-database free cap. The exact
commit/file counts of his 118 repos are UNKNOWN until the migration inventory is done
(another worker's job); the architecture holds either way because D1's free cap is
500 MB per database and metadata is text, not bytes.

### KV keys (small values only)

```
repo:<slug>:head:<branch>      -> commit id (string, ~40-64 bytes)
repo:<slug>:meta               -> cached repo card JSON (name, desc, counts)
session:<token-hash>           -> { email, role, expires_at }
```

KV free limits: 100,000 reads/day, 1,000 writes/day, 1,000 deletes/day, 1 GB stored.
A single writer pushing commits writes one KV key per branch HEAD update. The 1,000
writes/day cap means at most ~1,000 branch updates a day on free — far above one
person's push rate. Reads are the bigger number (every page view reads HEAD), but
100K/day is generous for a personal host.

---

## 3. Git protocol vs. the simpler file-plus-history model

### Option A — Full Git wire protocol (NOT recommended for v1)

Real `git clone https://fedpromptly.com/gitfed/<repo>.git` means implementing the Git
smart-HTTP protocol in a Worker: `git-upload-pack` (serve packfiles) and
`git-receive-pack` (accept packfiles), plus packfile generation — delta compression,
object negotiation ("have/want"), and streaming multi-megabyte responses.

Why it fails on this stack:

- **CPU:** Workers Free allows 10 ms of CPU per invocation. Generating a packfile for
  even a small repo is orders of magnitude over 10 ms. On Workers Paid the cap lifts
  to 30 seconds by default (up to 5 minutes), so it becomes physically possible — but
  still a large build.
- **Memory:** Workers Free allows 128 MB per invocation. Packing a repo bigger than
  that in memory is impossible without streaming object-by-object, which is a
  hard engineering job.
- **No existing drop-in:** there is no official Cloudflare "Git server on Workers"
  product. The only realistic path is a library like isomorphic-git (pure-JS Git)
  running inside the Worker, which can speak the Git HTTP protocol. Whether
  isomorphic-git's clone/fetch/push works reliably inside a Worker's CPU/memory
  limits at 118-repo scale is UNKNOWN — it has not been tested for this project.
  Treat it as a research spike, not a plan assumption.
- **No long-running process:** pack negotiation is a stateful, multi-round exchange.
  Workers are stateless per request; every round is a cold-ish invocation that must
  re-read state from R2/D1/KV. Doable, but slow and fiddly.

### Option B — File-plus-history model (RECOMMENDED)

A purpose-built API + web UI + small CLI, with a Git-shaped data model underneath:

- **Browse:** web UI lists repos, branches, files, commit history. File view reads
  the blob from R2 through the Worker (or a signed R2 URL).
- **Download any version:** per-file download, or a whole repo/branch/commit as a
  ZIP. ZIPs are the one hard part: generating a ZIP inside a Worker costs CPU and
  memory. v1 answer: assemble the ZIP client-side (browser/CLI fetches the blobs
  and zips locally), or pre-build ZIPs as a background step. Server-side ZIP
  generation is a Workers Paid feature (30 s CPU), not a free-tier one.
- **Upload / push:** web UI drag-and-drop for files, or a small `gitfed` CLI that
  hashes the working directory, uploads only changed blobs to R2, and records the
  commit in D1. This is rsync-style syncing, not `git push` — simpler, and it is
  all one person needs.
- **History:** every upload is a commit with parent pointers, author, message, and
  timestamp. Full history is preserved and browsable. What you lose vs. real Git:
  merging, rebasing, and local offline work with `git` itself. For a personal
  single-writer host, that is an acceptable v1 trade.
- **Migration path:** because blobs are content-addressed and commits/trees mirror
  Git's object model, a real Git protocol layer (Option A) can be bolted on later
  using the same R2 objects and D1 rows. Nothing is re-stored. This is the key
  design decision: **build Git-shaped, ship HTTP-simple.**

### Verdict

Ship Option B. Spike Option A (isomorphic-git in a Worker) only after B is live and
only if Git-FED explicitly asks for real `git clone` compatibility. Do not let the
Git protocol question block the host.

---

## 4. How repo pages are served

Two layers, kept separate:

1. **Pages (static):** the landing page at fedpromptly.com/gitfed, docs, and any
   marketing assets. Static Pages requests are free and unlimited, so the front
   door costs nothing no matter how much traffic it gets. No Pages Functions for
   the app itself — Functions count against the Workers 100K/day quota, so they
   add nothing over a plain Worker.
2. **Worker (dynamic):** every repo page, file view, commit view, search, upload,
   and download goes through the `gitfed-api` Worker. The Worker reads metadata
   from D1, pointers from KV, and bytes from R2, and returns HTML or JSON.
   Repo pages are rendered server-side by the Worker (no client-side framework
   needed for v1), which keeps the page fast and the request count low: one
   Worker invocation per page view.

Why not generate the repo browser as static Pages files: Pages Free caps a site at
20,000 files and 25 MiB per file. 118 repos with per-file and per-commit pages
would blow the 20,000-file cap quickly, and any file over 25 MiB could not be a
static asset at all. Dynamic Worker serving has no file-count cap; large files
stream from R2 through the Worker (or via signed R2 URLs for direct download).

Caching: public repo pages can be cached at the Cloudflare edge (Cache API /
`cacheEverything`-style rules) so repeat views of the same commit do not hit the
Worker quota at all. Exact cache behavior and TTLs are a build detail, not a plan
decision — but the design assumes edge caching is used for all public read paths.

---

## 5. What the Cloudflare free tier covers (verified Dec 4, 2026)

Sources: Cloudflare Workers / R2 / KV / D1 / Pages pricing and limits pages
(developers.cloudflare.com). Free-tier limits are hard caps: past them, operations
fail with an error until the limit resets at 00:00 UTC. Nothing is billed on free.

| Service | Free allowance | GIT FED usage at current size | Verdict |
|---|---|---|---|
| Workers requests | 100,000/day, account-wide | Personal host: hundreds to low thousands/day at most (estimate) | Fits, with huge headroom — BUT the 100K is shared with every other Worker on the same Cloudflare account, including his existing ones (e.g. MuseAi Social API). GIT FED does not get 100K to itself. |
| Workers CPU | 10 ms per invocation | Page renders, small API calls: fine. Packfile generation, ZIP building, big diffs: NOT fine | Fits for Option B. This is the cap that kills Option A on free. |
| Workers memory | 128 MB per invocation | File views stream; no big in-memory work in v1 | Fits |
| R2 storage (Standard) | 10 GB-month/month | 1.91 GB | Fits — 8.09 GB headroom |
| R2 Class A ops (writes/lists) | 1,000,000/month | One write per new/changed file version; a personal push rate is hundreds per month at most (estimate) | Fits |
| R2 Class B ops (reads) | 10,000,000/month | One read per file view/download | Fits |
| R2 egress | Free, no cap | Downloads are free | Fits — this is R2's biggest advantage |
| KV reads | 100,000/day | HEAD + cache reads per page view | Fits |
| KV writes | 1,000/day | One write per branch HEAD update | Fits for a single writer |
| KV storage | 1 GB | Pointers and sessions: kilobytes | Fits |
| D1 rows read | 5,000,000/day | Commit/file-list queries | Fits |
| D1 rows written | 100,000/day | One row per commit/tree entry | Fits |
| D1 storage | 5 GB total, 500 MB per database, 10 databases | Metadata estimate: tens of MB (see §2) | Fits — one database is enough |
| Pages builds | 500/month, 1 at a time, 20-min timeout | Landing page rebuilds only; the app is a Worker, not a Pages build | Fits — but the 500 builds/month is shared across ALL Pages projects on the account |
| Pages files | 20,000 files/site, 25 MiB per file | Static landing/docs only | Fits if repo browsing stays dynamic (§4) |
| Cron triggers | 5 per account on Workers Free (per secondary summaries of the limits page) | 1 trigger for GC/backups (see §8) | Fits, barely — the account-wide count matters |

The binding constraints on free are NOT storage. They are: (a) Workers 10 ms CPU per
invocation, which rules out packfiles and server-side ZIPs; (b) account-wide sharing
of the 100K requests/day and 500 Pages builds/month with his other projects; and
(c) KV's 1,000 writes/day, which is fine for one writer but would break the moment
any automation writes HEAD pointers in a loop.

---

## 6. Outgrowing free — cost math

Assumptions: R2 Standard storage $0.015/GB-month past the free 10 GB; Workers Paid
$5/month base (includes 10M requests/month, 30M CPU-ms/month, KV 10M reads + 1M
writes/month, D1 25B rows read + 50M rows written/month, 5 GB D1 storage, CPU up to
30 s default / 5 min max). Overage rates: Workers requests $0.30/million past 10M;
KV reads $0.50/million, writes $5.00/million past included; D1 storage $0.75/GB-month
past 5 GB; R2 Class A $4.50/million, Class B $0.36/million past free allowances.
Storage math uses his measured 1.91 GB as the 1x baseline.

| Scale | Total stored | R2 storage bill | Workers plan needed | Total / month |
|---|---|---|---|---|
| 1x — today | 1.91 GB | $0 (under 10 GB free) | Free | **$0** |
| 2x | 3.82 GB | $0 (under 10 GB free) | Free | **$0** |
| 5x | 9.55 GB | $0 (under 10 GB free, by 0.45 GB) | Free | **$0** |
| 10x | 19.1 GB | 9.1 GB billable x $0.015 = $0.14 | Free still fits storage-wise, but Paid is recommended at this point for CPU headroom (ZIPs, search) | **$0.14 on Free / ~$5.14 on Paid** |
| 100x | 191 GB | 181 GB billable x $0.015 = $2.72 | Paid | **~$7.72** |

Notes on the math:

- **5x is the cliff edge, not 2x.** The 10 GB free allowance covers him up to 5.2x
  current size. Past that, every additional GB costs $0.015/month — so growth is
  pennies, not a cliff. 10x costs 14 cents of storage.
- **The real upgrade is Workers Paid at $5/month, and it is a single switch.**
  One $5 subscription lifts Workers, KV, and D1 allowances together. At 10x the
  honest monthly number is $5.14, and that $5 buys 30-second CPU (server-side ZIPs,
  packfile experiments), 10M requests/month, and 1M KV writes/month. There is no
  scenario at personal scale where GIT FED needs Pro ($20/month) or Business
  ($200/month) Cloudflare plans — those buy zone features and build concurrency,
  not storage or compute this project uses.
- **Operations will not be the bill.** R2 Class A/B free allowances (1M writes,
  10M reads/month) are far above a single writer's traffic. Even at 10x, if reads
  grew 10x with storage, they would still sit inside free allowances. If traffic
  ever did exceed them, Class B reads are $0.36/million — 10M extra reads is $3.60.
- **Rounding caveat:** secondary sources report Cloudflare rounds each meter up to
  the next billing unit (e.g. 10.1 GB-month bills as 11). Treat the cents above as
  approximate; the Cloudflare dashboard is the bill that counts.
- **D1 at 10x:** metadata scales with commits, not bytes. Even 10x the commit
  history stays well under the 500 MB per-database free cap (estimate). D1 storage
  overage ($0.75/GB-month past 5 GB) is not expected to trigger at any realistic
  personal scale. UNKNOWN: exact commit/file counts until the migration inventory
  is done.

---

## 7. Auth model (high level)

One writer, everyone else read-only or nothing. No multi-user permissions system
in v1.

- **Writer (Git-FED only):** a single admin identity. Two candidate mechanisms:
  (a) Cloudflare Access (Zero Trust) in front of all write routes — no code, no
  passwords in the Worker, login via his existing identity provider; (b) a single
  long-lived admin token sent as a header, checked by the Worker against a hash
  stored in KV. Access is the cleaner choice if its free tier covers one user —
  the free-user count for Cloudflare Access is UNKNOWN and must be verified before
  choosing. Either way: write routes reject everything that is not the admin, and
  every write is logged to the D1 audit_log.
- **Readers:** repos are either public (anyone can browse/download, no login) or
  allowlisted (email list in D1; reader gets a signed, expiring token link).
  Public-by-default matches how his GitHub repos mostly were; anything sensitive
  starts private/allowlisted. There is no "anyone with a GitHub account can fork"
  concept — readers cannot write, fork, or open pull requests in v1.
- **No self-registration:** nobody can create an account on GIT FED. There is no
  signup page. This is a personal host, not a platform; that is the whole point.
- **Secrets hygiene:** no credentials, tokens, or keys are ever stored in R2, D1,
  or the repo contents themselves. Admin token hashes live in KV; the plaintext
  token exists only in Git-FED's hands. Worker secrets use Cloudflare's secrets
  store (wrangler secret), never environment variables in code.

---

## 8. Risks and limits (no VM backend, no self-hosting)

1. **No long-running process.** There is no server to run a daemon, a queue
   worker, or a background job. Everything is request-driven or cron-driven.
   Consequences: garbage collection of orphaned R2 blobs (blobs no commit points
   to anymore) must run as a Cron Trigger Worker, and on free each cron invocation
   gets 10 ms of CPU — so GC must be chunked across many tiny runs, paging through
   keys a few hundred at a time. Same for any future search indexing. Design every
   background task as small, resumable, idempotent steps. Cron triggers on free are
   capped at 5 per account (shared with his other projects).
2. **10 ms CPU is a design constraint, not a footnote.** Anything that needs real
   computation — packfiles, ZIPs, large diffs, image processing, full-text search
   indexing — either moves to the client, moves to Workers Paid ($5/month, 30 s
   CPU), or does not happen. Every feature must pass the question: "can this run
   in 10 ms?" If not, it is a Paid feature or a client-side feature.
3. **Vendor lock-in is total.** Repos live in R2 with a custom key scheme and
   metadata in D1. There is no "export to a standard Git server" button in v1.
   Mitigation, mandatory from day one: a one-click full export (all blobs + a
   metadata dump + a script that rebuilds a plain Git repo from them) so GIT FED
   can never hold his own code hostage. Export format design belongs to the
   migration worker's scope; the architecture requirement is that export exists
   and is tested before the GitHub repos are deleted.
4. **Single point of failure is Cloudflare's account.** If the Cloudflare account
   is suspended, locked, or compromised, GIT FED is down and its data is inside
   that account. Mitigation: scheduled exports to a second location (another R2
   bucket in a different account, or local download) — the cron-driven export is
   part of the design, not an afterthought. Note the irony: he is leaving GitHub
   because GitHub flagged him; Cloudflare can flag accounts too. The export
   habit is the insurance.
5. **R2 is eventually consistent on overwrites/lists in some paths; KV is
   eventually consistent globally.** Design around it: blobs are immutable and
   content-addressed (never overwritten, so consistency does not matter), and HEAD
   pointers are the only mutable hot values — a stale HEAD read for a few seconds
   after a push is acceptable for a personal host. Do not build anything that
   needs strong read-after-write consistency across the edge.
6. **No Git protocol in v1 means no `git clone`.** Stated plainly so it is a
   decision, not a surprise: collaborators (if any ever exist) and Git-FED himself
   use the web UI or the `gitfed` CLI. Anyone expecting a `.git` URL will not get
   one until/unless the Option A spike succeeds.
7. **Account-wide quota sharing.** The 100K Workers requests/day, 500 Pages
   builds/month, 5 cron triggers, and 10 D1 databases on free are per ACCOUNT,
   not per project. His account already runs MuseAi Social and other Workers.
   GIT FED's real budget is whatever is left after those. If the shared budget
   ever pinches, the fix is the $5 Workers Paid plan, not re-architecture.
8. **D1 free database cap: 500 MB per database, 10 databases.** One database is
   planned, so this is fine — but it means metadata growth has a ceiling that
   would force a Paid upgrade or a sharding decision if commit history ever
   exploded (not expected at personal scale; see §2 estimate).
9. **Pages 25 MiB per-file cap.** Any single file over 25 MiB cannot be served as
   a Pages static asset. The design already serves repo files through the Worker
   from R2, so this only bites the static landing/docs layer (large binaries there
   go to R2 too). R2's own per-object size limit was not verified for this plan —
   UNKNOWN; confirm before promising support for multi-GB single files.
10. **No VM means no `git` binary anywhere in the pipeline.** There is no server
    to shell out to `git` for a diff, a blame, or a merge. Every Git-like operation
    (diff, history, blame) must be implemented in the Worker in JS, or skipped in
    v1. Diff rendering is the most likely casualty: v1 can show "file changed"
    without a line-by-line diff, and add diffs later on Paid CPU.

---

## 9. Open questions for the other workers / Git-FED

- Exact commit and file counts across the 118 repos (drives the D1 sizing
  estimate from §2 from estimate to fact).
- Cloudflare Access free-user count — decides the writer-auth mechanism (§7).
- R2 maximum single-object size — decides whether multi-GB files are supported.
- Whether real `git clone` compatibility is a must-have or a nice-to-have
  (decides whether the Option A spike happens at all).
- Whether any repo must stay private from day one (decides the allowlist design).
- Backup/export destination: second Cloudflare account, local disk, or both.

---

## 10. Sources

- Cloudflare R2 pricing — developers.cloudflare.com/r2/pricing/ (free: 10 GB-month,
  1M Class A, 10M Class B/month; Standard $0.015/GB-month, Class A $4.50/M,
  Class B $0.36/M; egress free; free tier Standard only)
- Cloudflare Workers limits — developers.cloudflare.com/workers/platform/limits/
  (100,000 requests/day, 10 ms CPU, 128 MB memory on Free)
- Cloudflare Workers pricing — 100K req/day free; Paid $5/month, 10M requests +
  30M CPU-ms included, then $0.30/M requests, $0.02/M CPU-ms; CPU 30 s default,
  up to 5 min
- Cloudflare KV pricing — developers.cloudflare.com/kv/platform/pricing/ (Free:
  100K reads/day, 1K writes/deletes/lists/day, 1 GB stored, 25 MiB max value;
  Paid: 10M reads + 1M writes/month included, then $0.50/M reads, $5.00/M writes,
  $0.50/GB-month past 1 GB)
- Cloudflare D1 pricing — developers.cloudflare.com/d1/platform/pricing/ (Free:
  5M rows read/day, 100K rows written/day, 5 GB total, 500 MB per database,
  10 databases; Paid: 25B reads + 50M writes/month included, then $0.001/M reads,
  $1.00/M writes, $0.75/GB-month past 5 GB)
- Cloudflare Pages limits — developers.cloudflare.com/pages/platform/limits/
  (Free: 500 builds/month, 1 concurrent, 20-min timeout, 20,000 files/site,
  25 MiB per file, unlimited static requests)
- Starting inventory (from the task brief, Git-FED's measurement): 118 repos,
  1.91 GB total.
