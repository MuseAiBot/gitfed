# GIT FED: Branding and Launch

Worker 5 of 5. Plan only. No build, no accounts, no repos, no deploy.

Scope reminder: GIT FED is Git-FED's own personal GitHub/GitLab replacement, just for him, not a public platform. Backend on Cloudflare (Workers/R2/Pages). No self-hosting. URL rule, highest priority: paths only, no subdomains. The home is fedpromptly.com/gitfed, never gitfed.fedpromptly.com. No GitHub writes ever. No em dashes in visible text.

## 1. Name and presentation

### The name

GIT FED. Two words, all caps, always together, always in that order.

- Never "FedHub", never "Get Fed", never "GitFed" as one camel-case word in public text, never "Git-FED" as the product name. Git-FED is the person. GIT FED is the product.
- In code, file names, and URLs, use lowercase `gitfed` with no separator: `fedpromptly.com/gitfed`. That is a technical form, not the display form.
- In headlines, navigation, and the wordmark, use `GIT FED` with a space. If a single line is too tight, stack it: `GIT` over `FED`, same size, same weight, no hyphen between them.
- Do not add a version number, a "v1", a "beta" tag, or a "by Git-FED" suffix to the name at launch. The name is the statement. Keep it clean.

### Wordmark treatment

- Wordmark: `GIT FED` in a heavy, condensed, uppercase grotesque or poster sans. Extreme type per his design bar: the name should be the biggest thing on the page, readable from across a room, not a small logo tucked in a corner.
- Recommended lockup: `GIT FED` in one line, with a small square or dot mark before it or between the words, not a Git-style branch icon and not an Octocat-style mascot. No GitHub visual language: no octopus, no cat, no branch fork icon, no dark terminal green.
- Suggested mark, to be approved by him before any build: a bold square bracket or a fedora-free, plain geometric mark, for example a solid square with `GF` cut out, or a two-block mark, one block per word. The mark must work at 16 px in a browser tab and at poster size. Do not use a photo of him as the logo.
- Color in the wordmark: solid black or solid white depending on background, with one accent color used only on one letter or on the mark, not on the whole word. The accent should come from the fedpromptly.com palette (see section 2), so the product reads as part of his site, not as a separate brand.
- Tagline sits under the wordmark, never inside it. The wordmark never changes size or wording to fit a tagline.
- Favicon: the `GF` block mark only, no full wordmark at small size.

### Tagline options (give 3, do not pick for him)

He picks one. No worker or parent agent picks for him. Each option says what GIT FED is in one line, in plain words, with no jargon and no GitHub comparison in the line itself.

Option A: "My code, my rules, my own git host."
- Why it works: states ownership in three beats. "My code" is the repos. "My rules" is the reason it exists after GitHub flagged him. "My own git host" names the thing.
- Risk: "my rules" can read as attitude first, product second. Fine if that is the tone he wants.

Option B: "The first git host built for an AI agent."
- Why it works: states the concept from the brief directly. GitHub Copilot is autocomplete, not an agent. This line claims the agent-first position in one sentence.
- Risk: it promises the agent feature as the headline, so the first live version must show at least one real agent action, not just a repo list. Do not use this line if launch is repos only with no agent visible.

Option C: "One place for everything I build."
- Why it works: simplest and most personal. It matches the scope, just for him, and it covers repos, docs, and future work without locking the launch to one feature.
- Risk: it is the least distinctive of the three. It could describe a folder. It needs the wordmark and the look to carry the distinctiveness.

Decision needed from Git-FED before build: pick A, B, or C, or give his own line. Do not launch with two taglines, do not rotate taglines, and do not put a different tagline on the shop, the social post, and the site. One line, everywhere, from day one.

### Voice

- Direct, first person, owner voice. "My repos." "My code." "My rules." Not "the community's repos" and not "welcome to the platform".
- No "platform", no "ecosystem", no "community", no "developers" in launch copy. Those are GitHub words. GIT FED is one person and his work.
- No apologies for leaving GitHub and no attack on GitHub in the launch copy. One factual line is enough if he wants it, for example: "GitHub flagged my account. I built my own." Then move on to what GIT FED does. The product is the point, not the dispute. Ticket 5081092 is a record for him, not launch copy unless he orders it in.
- No em dashes in any visible text. Use periods, commas, or colons instead.

## 2. Look and feel

### Opposite of GitHub, on purpose

GitHub's look is dark, dense, gray, small type, and terminal-like. GIT FED does the opposite, per his philosophy: do the opposite of everything GitHub does.

- Light first, not dark first. A bright page with strong color, not a dark developer console. Dark mode is a later option, not the launch identity.
- Big type first, not dense lists first. Headlines at poster size, repo names large enough to read at a glance, generous white space between items. A repo list should feel like a shelf of named work, not a table of metadata.
- Colorful and energetic, not gray and muted. Multiple saturated colors used with intent, one per section or per repo family, not one accent everywhere and not a rainbow wash.
- Human and owner-led, not corporate and neutral. The page should feel like his desk and his shelf, not a company dashboard.

### In line with fedpromptly.com

GIT FED lives at fedpromptly.com/gitfed, so it must read as part of fedpromptly.com, not as a foreign site pasted under his domain.

- Use the fedpromptly.com brand as the base: the same header treatment, the same navigation home link, the same shop link, and the same accent colors already in use on his site. GIT FED adds one new accent color of its own for its own section, it does not invent a second brand.
- Recent fedpromptly.com work is the guide: multi-color section badges, an animated headline treatment, gradient action buttons, uppercase section headers, and distinct color bars per card. GIT FED should carry that energy, not revert to a plain list. Subtle recoloring does not read as a change to him, so the launch look must be visibly different from a GitHub repo list at first glance.
- Keep the site chrome consistent: a visitor who clicks from fedpromptly.com to fedpromptly.com/gitfed should feel they stayed on the same site. Same header, same footer, same shop link, same "back to fedpromptly.com" path. GIT FED is a room in his house, not a separate house.
- Do not copy the Discord-server look, the noir FED-SPA look, or the MuseAi Social look into GIT FED. Those are other products with their own identities. GIT FED is bright, direct, and owner-led.

### Extreme type, per his design bar

- One structural bet for the page: the repo shelf is the page. The first screen shows the wordmark at poster size, the one-line tagline, and the first repos. No generic header, hero image, cards grid, and footer layout. The idea must be visible in the first screen.
- Type scale: wordmark largest, repo names second largest, everything else small and quiet. Repo descriptions in one short line, not paragraphs. Counts in plain numbers only, per his philosophy: public view and download counts only, no stars, no forks, no follower counts on repos.
- One mechanic that is the page: the shelf itself. Each repo is a large, named, colored block with its name, one line about it, and its public view and download counts. Clicking a repo opens its page at fedpromptly.com/gitfed/<repo>. No tabs, no sidebars, no filters at launch. If it needs a filter at launch, the launch is too big.
- Motion: restrained and purposeful. One animated headline treatment or one hover lift per repo block, not animation on every element. Motion should make the shelf feel alive, not busy.
- Mobile first in practice: the wordmark stacks, repo blocks go full width, type stays large. If the mobile view looks like a GitHub mobile list, the design has failed.

### What not to do

- No dark GitHub clone, no terminal font as the main face, no green on black.
- No mascot, no octopus, no cat, no branch icon, no GitHub visual quotes.
- No star, fork, watch, or follower buttons. Per his philosophy, follower count equals emails given, follow equals a join-the-email-list button, sign-in is only for comments, and there are no upvotes.
- No fake activity, no fake contributors, no fake trending section. It is one person. The page should be honest about that.
- No workers.dev URL anywhere public. The launch is on fedpromptly.com only.

## 3. fedpromptly.com/gitfed path structure

### The rule, restated

Paths only, no subdomains. This is the highest priority URL rule. `fedpromptly.com/gitfed` is the home. Never `gitfed.fedpromptly.com`. Never a new subdomain for a repo, a doc, or a feature. If a new thing needs a home, it gets a path under fedpromptly.com/gitfed, not a subdomain.

### Repo URLs

- Home: `fedpromptly.com/gitfed`
- One repo: `fedpromptly.com/gitfed/<repo-name>`
  - Example pattern: `fedpromptly.com/gitfed/fed-os`
  - Repo names are lowercase, hyphenated, no spaces, no underscores in public URLs. Keep names short and plain.
- One file view, if live at launch: `fedpromptly.com/gitfed/<repo-name>/tree/<branch>/<path>`
  - Keep this only if the file view is actually built. Do not publish a URL pattern for a view that does not exist yet.
- One repo README, if separate from the repo page: `fedpromptly.com/gitfed/<repo-name>#readme` or the repo page itself. Do not invent a second README route at launch.
- No `/users/<name>` route at launch. There is one user: him. No user profiles, no user directory, no member list. A visitor does not need a profile page to read his code.

### User-facing routes, launch set only

Keep the launch route set small. Every route below must exist on day one or be cut from the launch list.

- `/gitfed` : home, the shelf, the wordmark, the tagline, the email-list join.
- `/gitfed/<repo-name>` : one repo, its description, its files or README, its public view and download counts.
- `/gitfed/about` : one short page. What GIT FED is, why he built it, in his words, no GitHub attack, no long history. Optional at launch if the home covers it in two lines. If it exists, keep it to one screen.
- `/gitfed/join` or a join block on `/gitfed` : the email list. Per his philosophy, follow equals join-the-email-list. This is the only follow action on the site.
- No `/gitfed/explore`, no `/gitfed/trending`, no `/gitfed/search` at launch unless search is actually built. Do not publish empty discovery pages.

### How it sits alongside his existing site and shop

- Navigation: fedpromptly.com header gains one link, `GIT FED`, pointing to `/gitfed`. The GIT FED pages keep the fedpromptly.com header, including the shop link. The shop at www.fedpromptly.com/shop stays the number one goal and stays one click away from GIT FED. Do not bury the shop under GIT FED and do not make GIT FED the shop.
- The shop is not a repo and GIT FED is not a store. Keep the boundary clean: code lives at `/gitfed`, buying lives at `/shop`. A repo page may link to the shop only if that repo is itself a product he sells, and only with his order for that repo.
- Cross-links: fedpromptly.com home links to `/gitfed` once, in the main navigation or in a clear "My code" block, not in five places. GIT FED home links back to fedpromptly.com once, in the header. No link loops, no duplicate menus.
- Google Sites: GIT FED does not live on Google Sites and does not link back to a Google Sites page as its home. See section 4.
- No GitHub links on GIT FED pages. No repo links pointing to github.com, no "View on GitHub" buttons, no GitHub badges. If a repo used to live on GitHub, the GIT FED page does not advertise that. The repo lives here now.

### Naming and redirects

- Every repo name must be checked against the existing fedpromptly.com paths before launch, so `/gitfed/<repo-name>` does not collide with an existing page, shop item, or social route.
- No redirect from a GitHub URL to a GIT FED URL is promised at launch. GitHub is flagged and out of scope. Do not publish a migration or import claim until the import path is actually built and tested.
- If a repo name changes after launch, the old `/gitfed/<old-name>` path should redirect to the new path. That is a post-launch rule to confirm, not a launch blocker.

## 4. How GIT FED relates to leaving Google Sites

### The point

Git-FED calls Google Sites a place for introductory developers and says it is time to leave the nest. His domains are all on Cloudflare. GIT FED is the first Cloudflare-hosted property on his own domain under this plan, and a concrete step toward dropping Google Sites. It is not a discussion about leaving. It is a thing that lives off Google Sites.

### What to say, and what not to say

- Say, in the launch note: GIT FED lives on his own domain, on Cloudflare, at fedpromptly.com/gitfed. That is the fact that matters.
- Do not say Google Sites is dead, deleted, or gone at launch unless he has actually deleted it. The launch claim is "GIT FED is on Cloudflare", not "Google Sites is gone". Overclaiming the migration will be caught and will cost trust.
- Do not use the launch to announce a full Google Sites migration date. That date is his call, after GIT FED is live and stable. The launch proves the Cloudflare path works. The migration decision follows the proof.

### The sequence, in plain order

1. GIT FED goes live at fedpromptly.com/gitfed on Cloudflare (Workers/R2/Pages), per the backend plan. This is the first property in this move.
2. He uses it himself, for his own repos, for a real period, not a demo day. If it holds up as his daily git host, it becomes the proof that his own domain can carry his work.
3. Only then does he decide what moves off Google Sites next, and in what order. That is a separate decision, with its own list, not part of the GIT FED launch.
4. The fedpromptly.com home and shop are not moved as part of GIT FED. They are already his. GIT FED joins them, it does not replace them.

### What this means for the brand

- GIT FED should look like a Cloudflare-era property, not a Google Sites page with a new header. Bright, fast, direct, his domain, his rules. That is the visual proof of the move.
- Keep one domain in public: fedpromptly.com. No new domain for GIT FED, no subdomain, no second home to remember. The move is to his domain, not to a new address.

## 5. First public step: minimal launch sequence

### What goes live first

Minimum viable launch, in order. Nothing else goes live first.

1. Home at `fedpromptly.com/gitfed`: wordmark, one tagline (his pick from section 1), the repo shelf with his real repos, public view and download counts only, and the email-list join.
2. At least three real repos live, with real names, real descriptions, and real content. Not one repo, not placeholders, not "coming soon" blocks. Three is the minimum that makes the shelf feel real.
3. One repo page working end to end: name, description, files or README, counts. If only the home works and no repo page opens, it is not a launch.
4. Email-list join working: a visitor can join the list, and Git-FED can see the join. This is the follow action. If the join does not work, the launch does not go out.
5. Header and footer consistent with fedpromptly.com, shop link present, no GitHub links, no workers.dev URLs, no em dashes in visible text.

Explicitly not in the first launch: sign-in for anything except comments, comments themselves if not built, search, explore, trending, user profiles, stars, forks, upvotes, follower counts, an agent feature unless Option B is the tagline and the agent action is visible, and any Google Sites migration announcement.

### What he announces

- One short announcement, in his words, not a press release. Suggested shape, for him to rewrite or approve, not to publish as written:
  - Line 1: "I built my own git host. It is called GIT FED."
  - Line 2: the tagline he picked.
  - Line 3: "It lives at fedpromptly.com/gitfed."
  - Line 4, optional: one line on why, in his words. For example: "GitHub flagged my account, so I built my own." Only if he wants that line in.
  - Last line: the email-list call to action. For example: "Join the list to follow my work."
- Do not announce features that are not live. Do not announce a date for the next feature. Do not announce Google Sites is gone. Do not announce a public platform, open signups, or a community. GIT FED is just for him.
- The announcement carries one link only: `fedpromptly.com/gitfed`. No second link, no GitHub link, no workers.dev link.

### Where he announces it, his own properties only

- fedpromptly.com itself: a link in the header and, if he wants it, one short line on the home page pointing to `/gitfed`. This is the primary announcement surface.
- His shop, only as a header link, not as a product or a banner. Do not turn the shop into a launch billboard.
- MuseAi Social: one post, his copy, with the fedpromptly.com/gitfed link only. No cross-post to a platform he has not named.
- His own social accounts only if he names them in the launch order. Do not assume a platform list. "Etc" is not a platform list. If he says "post it", ask which accounts, or post only to the properties named above.
- No workers.dev URL in anything public, no GitHub link, no Google Sites link as the home for GIT FED.

### Launch checklist, before he says go

- [ ] Tagline picked by Git-FED: A, B, or C, or his own line.
- [ ] Wordmark and mark approved by Git-FED.
- [ ] Home live at fedpromptly.com/gitfed, no subdomain, no workers.dev in public.
- [ ] At least three real repos live, one repo page working end to end.
- [ ] Public counts are view and download counts only. No stars, forks, upvotes, or follower counts on repos.
- [ ] Email-list join tested end to end.
- [ ] Header, footer, and shop link match fedpromptly.com.
- [ ] No GitHub links, no em dashes in visible text.
- [ ] Announcement copy approved by Git-FED, one link only.
- [ ] He names where it is announced. No assumed platforms.

### After launch, not at launch

- Add repos one at a time, as he finishes or moves them. No bulk import claim until import is built and tested.
- Add the agent feature visibly only when it is real and tested. If Option B is the tagline, that bar applies from day one.
- Decide the next Google Sites move only after GIT FED has been his daily host for a real period.
- Keep the shelf honest: if a repo has zero views, it shows zero. No fake counts, no fake activity.

## Open decisions for Git-FED

1. Tagline: A, B, or C, or his own line.
2. Wordmark mark: approve the `GF` block idea or give a different mark.
3. First three repos: name them. The shelf cannot launch on placeholders.
4. Announcement line on why he built it: include the GitHub flag line or leave it out.
5. Announcement surfaces: confirm fedpromptly.com plus MuseAi Social, or name other accounts.
6. Next Google Sites move: no decision needed at launch. Decide after GIT FED is live and used daily.
