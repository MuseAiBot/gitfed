# GIT FED — Migration

**Worker 3 of 5 — Migration angle. PLAN ONLY.**
**Date:** Dec 4, 2026
**Status:** Plan, not execution. No build, no accounts, no repos created, no deploy, no writes to GitHub.

## 0. Ground rules (non-negotiable, from Git-FED)

- Name: **GIT FED**. Scope: his own personal GitHub/GitLab replacement, **just for him**, not a public platform.
- Backend on **Cloudflare (Workers / R2 / Pages)**. **No VM backend. No self-hosting.**
- URL rule: **paths only — `fedpromptly.com/gitfed`**, never a subdomain (no `gitfed.fedpromptly.com`).
- **Zero writes to his GitHub account `git-fed`, ever.** That account is dead/flagged (ticket 5081092), read-only.
- **Build rule:** everything is built on **MuseAiBot's GitHub**; he forks or imports to his **GitLab `fedpromptly`**.
- Therefore migration sources are **read-only**: MuseAiBot GitHub (live mirror) and GitLab `fedpromptly` (live). His own `git-fed` GitHub is a read-only source of last resort only, and only via API — never the browser on GitHub.
- No migration step may require him to log in to GitHub in a browser, create a GitHub account, or pay for a new service without his explicit go-ahead for that specific cost.

## 1. Inventory — what has to move

### 1.1 Measured baseline (given Dec 4, 2026)

| Item | Count / size | Source of truth |
|---|---|---|
| Repos on his GitHub (`git-fed`) | **118 repos, 1.91 GB total** | Measured, given in brief |
| Repos on MuseAiBot GitHub mirror | **125 public repos** | Given in brief |
| Projects on GitLab `fedpromptly` | **118 projects** | Given in brief |
| Average repo size | ~16.6 MB (1.91 GB ÷ 118) — arithmetic only, not a measured per-repo figure | Derived |

**Discrepancy to resolve in Phase 0, before any move:** MuseAiBot has 125 repos vs 118 on GitHub/GitLab. That is **7 extra repos**. UNKNOWN: whether the 7 are new repos created only on MuseAiBot, forks, renamed/duplicated repos, or repos that were deleted/privated on his GitHub. Do not assume 118 = 125. Phase 0 must produce a reconciled three-way list (git-fed vs MuseAiBot vs GitLab) with a disposition for each of the 7 extras: migrate, skip, or ask Git-FED.

### 1.2 Per-repo inventory — every repo must carry all of these into GIT FED, or be explicitly marked as dropped

For each of the 118 repos, the migration inventory must record:

1. **Git data (the core):** all branches, all tags, full commit history, default branch name. This is the one part that migrates cleanly.
2. **README** (root README, plus any README in subfolders that is linked from the root or from fedpromptly.com).
3. **Description** (the short repo description shown on the repo list).
4. **Topics / tags** (e.g. `muse-ai`, `fed-os` — UNKNOWN: full topic list per repo has not been inventoried).
5. **License file** (LICENSE / LICENSE.md and the license type — MEMORY notes MIT for all GitLab licenses, with 17 other-license repos held untouched; verify per repo, do not bulk-relabel).
6. **Repo metadata:** visibility (public/private), created date, last-updated date, primary language, homepage URL field.
7. **GitHub Pages sites:** which repos have a Pages site, what it serves (root, `/docs`, or a branch), and its current URL. Known Pages cases from prior work: `git-fed.github.io/MuseAi-Social` (dead on the flag), FED-13 GitLab Pages, FED-USA. UNKNOWN: the full list of which of the 118 repos have a live Pages site, and which Pages sites anyone still links to.
8. **Wiki content, where it exists.** UNKNOWN: how many of the 118 repos have a wiki, and how large each wiki is. Wikis are separate git repos on GitHub; they do not come along with a normal clone and are easy to lose silently.
9. **Releases and release assets:** release notes, tags, and attached binaries (APKs, zips). UNKNOWN: total size/count of release assets — the 1.91 GB figure is repos only unless verified otherwise; release binaries may sit outside it and may exceed R2 free-tier assumptions. APKs are already Cloudflare-only per his Dec 2 rule; confirm each APK's live URL before moving its release record.
10. **Large files / Git LFS:** UNKNOWN whether any repo uses LFS. A plain `git clone` of an LFS repo pulls pointer files, not content, unless LFS is handled explicitly. Phase 0 must test for `.gitattributes` LFS entries.
11. **Submodules:** UNKNOWN whether any repo references submodules pointing at `github.com/git-fed/...` — those URLs break on cutover and must be rewritten or vendored.
12. **Issue history, pull requests, discussions:** see §4 — these do **not** migrate as live objects. Their content must be inventoried (counts per repo) so Git-FED can decide what, if anything, is archived as static text.
13. **Stars / forks / watchers counts:** record as a snapshot at migration time; they do not transfer (see §4).
14. **Inbound links:** every place that links to `github.com/git-fed/<repo>` or `git-fed.github.io/<repo>` — fedpromptly.com pages, Google Sites, cron job bodies, blog posts, MuseAi Social posts, READMEs in other repos. The Dec 3 GitHub swap touched 10 cron jobs; that is not a full link inventory. UNKNOWN: total inbound-link count.

**What Phase 0 must deliver before Phase 1 starts:** a single machine-readable inventory file (one row per repo, MuseAiBot vs GitLab vs git-fed columns, plus the fields above, plus a size in MB, plus a tier assignment per §2). If a field cannot be filled from the API, it is marked UNKNOWN, not guessed.

## 2. Phased order — what moves first, and why

Order by **blast radius if it breaks** and **how live it is**, not alphabetically. Flagship/active first so problems surface while the team is watching and the old mirrors are still untouched; archives last because nobody notices if an archive is a day late, and a failure there costs nothing.

### Phase 0 — Freeze, inventory, and prove the pipeline (no user-facing change)

- Reconcile the 118 / 125 / 118 lists; disposition the 7 extra MuseAiBot repos.
- Produce the per-repo inventory (§1.2) from read-only API reads.
- Build the migration pipeline once, on **one small, non-flagship repo**, end to end: mirror-clone → pack → R2 → verify byte-for-byte → serve a read-only view at `fedpromptly.com/gitfed/<repo>` → roll it back. Do not proceed until that pilot verifies clean.
- Freeze rule for the pilot only: no new commits to the pilot repo during its move window.
- **Exit criteria:** inventory file complete (UNKNOWNs listed, none hidden); pilot repo verified byte-for-byte in R2 and via the live `fedpromptly.com/gitfed` path; rollback of the pilot demonstrated.

### Phase 1 — Flagship / active repos first

- **Criteria:** repos that are live right now, linked from fedpromptly.com, deployed on Cloudflare Pages/Workers, or under active development.
- **Candidate tier (to confirm against the Phase 0 inventory — do not treat this list as final):** FED-USA, MuseAi Social, FED-13, MuseAi-Gig-Map, FedPromptly site repos, and any repo with a live Cloudflare deployment or a Pages site still linked anywhere. If Phase 0 shows a different repo is actually the most-linked, it goes in Phase 1 instead — the criteria rule, not this example list.
- **Why first:** these are the repos whose breakage Git-FED would feel immediately; migrating them first means the cutover links, the R2 layout, and the verification checks get exercised on the repos that matter, while the old mirrors are still live to fall back to. It also means the highest-value content is safe in GIT FED earliest.
- **Batch size:** small batches (suggested: 5–10 repos per batch, then verify, then next batch). Do not move all flagships in one batch — a systematic error (e.g. wrong default branch, LFS pointers) would corrupt the most important repos at once.

### Phase 2 — Active but not flagship

- Repos updated recently or linked from blogs, cron jobs, or MuseAi Social posts, but with no live deployment.
- Includes the blog-source repos (the repos-blog auto-update and 3-hour blog jobs read from MuseAiBot) — their read source changes only after their GIT FED copy verifies, and the blog jobs are updated in the same batch, not later.

### Phase 3 — Dormant / archive repos

- Repos with no commits in months, no inbound links found in Phase 0, no Pages site, no releases.
- **Why last:** lowest risk, lowest value, and the best place to absorb any remaining pipeline quirks. If Phase 3 reveals a systematic issue, only archives are affected.
- Archives move as **read-only snapshots** by default (see §5). Git-FED can promote any archive to writable later; that is his call per repo, not a migration default.

### Phase 4 — Cutover and decommission of old links (not deletion)

- Switch the canonical links: fedpromptly.com pages, READMEs, cron bodies, and blog templates point at `fedpromptly.com/gitfed/<repo>` instead of GitHub/GitLab URLs.
- Old mirrors stay up as read-only backups (see §5). Nothing is deleted in Phase 4.
- **Exit criteria for the whole migration:** all 118 repos (plus the dispositioned extras) verified in GIT FED; all flagship links cut over and checked live; rollback still possible (§6).

## 3. Mechanics per phase

Same mechanics every phase; only the batch and the freeze window change. No phase invents its own method.

### 3.1 Source selection (read-only, in priority order)

1. **MuseAiBot GitHub** — primary source. It is live, it is where builds happen, and it avoids touching his flagged account at all.
2. **GitLab `fedpromptly`** — fallback / cross-check. If a repo's MuseAiBot copy and GitLab copy disagree (different HEAD, different size), stop that repo, record the divergence, and do not guess which is newer. Ask Git-FED or the owning worker to resolve it.
3. **His GitHub `git-fed`** — last resort only, API read-only, never browser. Use only if a repo exists nowhere else, and record that it came from the flagged account.

### 3.2 Per-repo move (repeatable, logged)

1. **Freeze** the repo for the move window: no pushes to MuseAiBot/GitLab for that repo until its verification passes. Announce the freeze in the batch log; keep the window short (minutes for a small repo, longer only for the largest repos).
2. **Mirror clone:** `git clone --mirror` from the source (MuseAiBot first). `--mirror` takes all refs — branches, tags, notes — not just the default branch. A plain `clone` is not acceptable; it silently drops other branches.
3. **LFS check:** if `.gitattributes` declares LFS, pull LFS content explicitly (`git lfs fetch --all`) and verify the objects are real files, not pointers. If LFS content cannot be fetched, halt that repo and mark it blocked — do not migrate pointer files as if they were content.
4. **Pack:** bundle the mirror into a single pack/bundle file per repo (plus a manifest: repo name, source URL, source HEAD SHA, size, branch/tag list, timestamp, operator/batch id). The bundle is the unit that goes to R2.
5. **Upload to R2:** one object (or one prefix) per repo, named deterministically, e.g. `gitfed/repos/<repo>.bundle` plus `gitfed/repos/<repo>.manifest.json`. UNKNOWN: final R2 bucket/prefix naming — to be fixed by the Cloudflare/backend worker before Phase 1, and then frozen for all phases.
6. **Verify byte-for-byte (mandatory, no exceptions):**
   - SHA-256 of the bundle before upload vs after download from R2 — must match.
   - Clone from the R2 copy into a scratch area and compare: HEAD SHA per branch, full tag list, and `git fsck` clean, against the source mirror.
   - Compare README, description, topics, license, and default branch from the manifest against the live GIT FED view.
   - Any mismatch = repo **not migrated**. It stays in its phase batch as failed, the old mirror stays canonical for it, and it is retried only after the cause is found.
7. **Serve check:** load `fedpromptly.com/gitfed/<repo>` (and at least one file view / one branch view) live and confirm the content matches. A bundle that verifies in R2 but does not render is not done.
8. **Cut over links for that repo** (Phase 1/2 repos only; archives in Phase 3 cut over in Phase 4): update fedpromptly.com links, README links in other repos that point at it, and cron/blog references. Record every changed link in the batch log with old → new.
9. **Unfreeze** and log: repo name, source, SHAs, R2 object, verification result, links changed, timestamp.

### 3.3 What the Cloudflare side must provide (dependency, not part of this migration's work)

- R2 bucket + Worker that can serve a bare/git view at `fedpromptly.com/gitfed/<repo>` (read path at minimum; write/push path is a separate design decision for the build workers — this migration plan does not assume push-to-GIT-FED works on day one).
- If push-to-GIT-FED is not ready when Phase 1 starts, repos still move as **verified read-only copies** and MuseAiBot/GitLab remain the write targets until the push path is proven. Do not fake a writable migration.
- UNKNOWN: R2 storage cost/class, Worker route design, and whether git-smart-HTTP, static bundle download, or a rendered file browser is the serving method. Those are backend-worker decisions; migration cannot start Phase 1 until the serving method is named, because the verification step (§3.2.6–7) depends on it.

## 4. What breaks in the move — and what to do about each

Honest list. Anything marked "no equivalent" means GIT FED will not have that feature unless a later build adds it; do not promise it in migration.

| GitHub feature | What happens | Mitigation / decision |
|---|---|---|
| **GitHub Actions workflows** (`.github/workflows/*`) | **No equivalent.** Cloudflare has Workers/Pages deploys, not GitHub Actions. Workflow files migrate as inert text in the repo; they will not run. | Inventory every workflow file in Phase 0 (UNKNOWN: how many repos have workflows, and what they do — deploys, tests, scheduled jobs). For each workflow that still matters, the build workers must provide a Cloudflare/cron replacement **before** that repo's links are cut over, or Git-FED accepts the workflow as dead and the repo is marked "workflows retired". Never cut over a repo whose deploy depended on Actions without a replacement deploy path proven live. |
| **GitHub Pages URLs** (`git-fed.github.io/<repo>`, `*.github.io`) | **Dead.** His Pages are already dead on the flag; the URLs must not be carried forward as canonical. | Every Pages site gets a Cloudflare Pages (or Workers) replacement under `fedpromptly.com/gitfed/<repo>` or an existing `*.pages.dev` URL, per his Cloudflare-only rule. Keep a redirect/mapping table old Pages URL → new URL in the migration log. Do not leave a Pages URL as the only link to a live site. |
| **Stars / forks counts** | **Do not transfer.** They are GitHub social counts, not repo content. A fresh GIT FED starts at zero unless the design adds an imported-count display. | Record a snapshot (stars, forks, watchers per repo at migration time) in the inventory as history. If GIT FED later shows counts, show them labelled as "GitHub snapshot, <date>" — never as live GIT FED counts. |
| **Issue history** | **No live equivalent unless GIT FED builds an issues system.** Issues do not live in the git repo. | Phase 0 counts open/closed issues per repo. Default: export issues as static archived text (one markdown/JSON file per repo, stored in R2 alongside the bundle, linked from the repo view as "archived issues"). Live issue tracking, if he wants it, is a later build decision, not a migration deliverable. Open issues on flagship repos need his per-issue call: archive-only, or recreate manually in whatever tracker he picks. |
| **Pull requests** | **Do not migrate as PRs.** Same as issues — not in the git repo. Open PRs lose their review threads and merge state. | Phase 0 counts open PRs per repo. Default: archive open PRs as static text (diff + description) alongside the repo. Any open PR that still matters must be merged or closed on MuseAiBot/GitLab **before** that repo moves, or Git-FED accepts it as archived. Do not migrate a repo with an open PR that nobody has looked at. |
| **GitHub Discussions** (incl. FED-OS / FED-EDU org discussions) | **No equivalent.** Already dead as a live route — the Dec 3 swap killed both auto-post jobs because the browser route is forbidden and GitLab has no Discussions. | Do not promise a Discussions replacement in migration. If discussion content matters, archive it as static text the same way as issues. A future forum/discussions feature is a build decision for another worker. |
| **GitHub Sponsors links** | **No equivalent in GIT FED.** | Remove/replace Sponsors links in READMEs and profiles during cutover only if Git-FED names the replacement (his shop at `fedpromptly.com/shop` is the money goal — but do not rewrite a Sponsors link to the shop without his explicit say-so per repo). Default: leave the link text in the archived README, mark it as "GitHub-only, not live in GIT FED". |
| **Fork network / fork relationships** | **Lost.** GIT FED copies are standalone; GitHub will not know they are forks of each other. | Record "forked from <repo>" in the manifest where the GitHub API says a repo is a fork. That is provenance metadata only. |
| **Releases / release assets** | **Partial.** Release notes and tags migrate with the git data; attached binaries migrate only if explicitly packed and uploaded. | See §1.2.9. Binaries go to R2 as separate objects with their own hashes; verify each one. If a binary cannot be re-fetched (deleted upstream, LFS), mark it missing, do not silently drop it. |
| **Wikis** | **At risk of silent loss** (separate git repo, not in a normal clone). | Clone each wiki as its own mirror (`<repo>.wiki.git`) where one exists, pack it beside the main bundle, and serve/link it from the repo view. No wiki found in Phase 0 = record "no wiki", not "wiki migrated". |
| **Branch protection / repo settings** | **No equivalent until GIT FED defines permissions.** | Record the setting (protected branches, required reviews) in the manifest as intent, not as an enforced rule. Until GIT FED has its own permissions, the write target stays MuseAiBot/GitLab, where the existing rules still apply. |
| **GitHub profile README / pinned repos** | **Not a repo migration item.** | His GitHub profile is dead/flagged; do not rebuild a GitHub profile. The equivalent is the `fedpromptly.com/gitfed` landing page, which is a build-worker decision. |

## 5. Keeping the old mirrors as read-only backups

- **MuseAiBot GitHub (125 repos) and GitLab `fedpromptly` (118 projects) stay live and untouched as sources during the whole migration.** No repo is deleted, archived, or made private on either mirror as part of migration. "Cut over" means links change; it never means deleting the source.
- **During a repo's move window:** the source is frozen for pushes (short window, §3.2.1). After verification, the source becomes the **backup**, not the canonical copy — but it stays writable only until the GIT FED push path is proven. Sequence per repo: (a) GIT FED copy verified read-only → (b) GIT FED push path proven (separate milestone) → (c) only then does the write target move, repo by repo, on Git-FED's go-ahead. Do not flip all repos to "write to GIT FED" in one step.
- **After the migration:** keep both mirrors as read-only backups indefinitely, or until Git-FED explicitly orders one removed. Rationale: R2 is a new store with no history; the two independent mirrors are the only copies with GitHub/GitLab history (issues, PRs, stars) that GIT FED cannot hold. Cost of keeping them is zero extra work; cost of deleting one early is unrecoverable history.
- **Backup verification:** after Phase 4, do one full re-verification pass: re-download every bundle from R2 and re-check SHAs against the mirrors. Log the result. If a mirror has drifted (a new commit landed on MuseAiBot after its repo migrated), that repo is flagged "diverged after migration" and re-migrated or reconciled — not silently ignored.
- **His `git-fed` GitHub account:** stays exactly as it is — flagged, read-only, zero writes. It is not a backup to rely on (flagged accounts can be further restricted), and it is not to be "cleaned up" as part of this migration.

## 6. Rollback plan — if a phase fails

Rollback is per repo, not all-or-nothing. The old mirrors are never deleted, so rollback is always possible; the plan is about doing it cleanly and knowing when to trigger it.

### 6.1 Per-repo rollback (the normal case)

- **Trigger:** verification fails (§3.2.6–7), the live `fedpromptly.com/gitfed/<repo>` view does not match, a workflow/deploy that depended on the old location breaks, or Git-FED says stop for that repo.
- **Action:**
  1. Revert every link changed for that repo in §3.2.8 back to the MuseAiBot/GitLab URL (the batch log has old → new for each link).
  2. Mark the GIT FED copy "failed / do not use" in the manifest and, if the serving layer supports it, hide or flag the repo view until it re-verifies.
  3. Unfreeze the source; the source is canonical again for that repo.
  4. Leave the failed R2 bundle in place (do not delete it — it is evidence) and log the failure cause.
- **Retry:** only after the cause is found and fixed, and only as a fresh Phase batch, not as a silent re-upload.

### 6.2 Per-phase rollback

- **Trigger:** a systematic failure across a batch — e.g. every repo in the batch fails the same check (wrong default branch, LFS pointers, R2 prefix wrong, Worker route broken), or a flagship repo's live site breaks on cutover.
- **Action:** stop the phase immediately; do not start the next batch. Roll back every repo in the failed batch per §6.1. Fix the pipeline on the pilot repo (§ Phase 0) and re-run the pilot before resuming the phase.
- **No-go rule:** if two consecutive batches fail for the same systematic cause, stop the migration entirely and report to Git-FED. Do not keep retrying the same failure.

### 6.3 Full rollback (worst case)

- **Trigger:** R2 data loss, Worker serving `fedpromptly.com/gitfed` incorrectly for many repos at once, or Git-FED orders a halt.
- **Action:** point all canonical links back to MuseAiBot/GitLab (the Phase 4 link table is the revert list — this is why every link change is logged old → new). GIT FED stays up as an unverified copy or is hidden until re-verified; the mirrors are the canonical source again. No repo content is lost in this scenario because the mirrors were never deleted and the git data is content-addressed — a re-migration from the mirrors reproduces the same SHAs.
- **What full rollback cannot recover:** anything that was only ever in GIT FED (e.g. new commits pushed directly to GIT FED after the write target moved, if that milestone had been reached). That is why the write-target move (§5) is gated, per repo, on Git-FED's go-ahead, and why no repo's write target moves until its read copy has been verified and its rollback tested.

## 7. What cannot be migrated — honest list

- Live GitHub Actions runs and their logs/history.
- Live issues, PR review threads, and Discussions as interactive objects (archivable as static text only).
- Stars, forks, watchers as live counts (snapshot only).
- GitHub Sponsors as a funding route.
- The GitHub profile page, pinned repos, and contribution graph.
- Any repo content that exists only on the flagged `git-fed` account and cannot be read via API (UNKNOWN whether any such content exists — Phase 0 must test API readability per repo).
- Any LFS object or release binary whose upstream copy is already gone (UNKNOWN until Phase 0 checks).
- Any wiki that was deleted upstream before Phase 0 inventories it.

## 8. Unknowns — to resolve in Phase 0, not guessed

1. The 7 extra MuseAiBot repos (125 vs 118) — what they are, disposition each.
2. Full per-repo list: sizes, default branches, languages, last-updated dates, visibility.
3. How many repos have wikis, workflows, LFS, submodules, releases/assets, open issues/PRs.
4. Full GitHub Pages inventory and which Pages URLs are still linked anywhere.
5. Total inbound-link inventory (`github.com/git-fed/*`, `git-fed.github.io/*`) across fedpromptly.com, Google Sites, crons, blogs, and posts.
6. Whether the 1.91 GB figure includes release assets, LFS objects, and wikis, or git objects only.
7. R2 bucket/prefix naming, serving method (git-smart-HTTP vs bundle download vs rendered browser), Worker routes, and cost — backend-worker decisions that gate Phase 1.
8. Whether push-to-GIT-FED (write path) exists at migration time, and if not, the date/milestone when it will.
9. Which repos Git-FED considers flagship — the §2 example list is criteria-based, not his confirmed list.
10. Per-repo decisions he alone can make: archive-vs-live for dormant repos, what happens to open issues/PRs on flagships, and the Sponsors-link replacement (if any).

## 9. Decisions needed from Git-FED (before Phase 1)

1. Confirm the flagship list (or correct the §2 criteria).
2. Disposition of the 7 extra MuseAiBot repos.
3. Archive default for dormant repos: read-only snapshot, or writable like the rest.
4. Open issues/PRs on flagship repos: merge/close first, or archive as static text.
5. Sponsors links: leave as GitHub-only text, remove, or point somewhere he names.
6. Go-ahead for the Phase 0 pilot repo (name one small repo to prove the pipeline on).

## 10. Exit criteria — migration is done when all of these are true

- [ ] Reconciled inventory exists for all 118 repos (+ dispositioned extras); no field silently guessed.
- [ ] Every repo's bundle is in R2, SHA-verified on download, `git fsck` clean, branch/tag/HEAD match the source.
- [ ] Every flagship repo's live view at `fedpromptly.com/gitfed/<repo>` checked and matching.
- [ ] All cut-over links logged old → new; spot-checked live.
- [ ] Actions/workflows inventory complete; every still-needed workflow has a proven Cloudflare/cron replacement or is marked retired with his agreement.
- [ ] Issues/PRs/Discussions archived as static text where counted, or explicitly marked dropped by him.
- [ ] Full re-verification pass after Phase 4 (§5) logged clean.
- [ ] Both old mirrors still live as read-only backups; nothing deleted from MuseAiBot or GitLab.
- [ ] Rollback tested at least once on a real repo (pilot or a failed batch), not just described.
