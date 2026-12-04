# GIT FED: Features and UX

Worker 2 of 5. Plan only. Nothing in this section is built, deployed, or live.

Scope reminder: GIT FED is Git-FED's own personal Git host, just for him, at fedpromptly.com/gitfed. It is not a public platform. It is not a GitHub clone. Where this section says YOUR ADDITION, that idea goes beyond what Git-FED stated on Dec 4, 2026, and needs his go before it is treated as spec.

Design rule carried through every feature below: do the opposite of everything GitHub does, where GitHub's way conflicts with his rules. No em dashes appear anywhere in the visible text proposed in this section.

## 1. The repo page: what a visitor sees

### 1.1 Layout at a glance

Top of the page, in order:

1. Repo name and one line description, written by Git-FED or by his agent on his order.
2. README rendered below the file list, the same as GitHub, because the README is the repo's front door.
3. File list, then README, then comments at the bottom.

A visitor understands a repo in under ten seconds from three things only: the one line description, the top of the README, and the stats line described in 1.2. If those three do not explain it, the repo page has failed, and the fix is a better README, not more widgets.

### 1.2 Stats shown: only public view and download counts

The only stats on a repo page are:

- Views: how many times the repo page was viewed.
- Downloads: how many times the repo was downloaded or cloned, counted as one number.

That is the full stats line. Example wording on the page: "Views: 1,204. Downloads: 318."

### 1.3 What is deliberately NOT shown, versus GitHub

GitHub shows stars, forks, watchers, contributors, issues counts, pull request counts, commit activity graphs, and a social graph around every repo. GIT FED shows none of that. Specifically absent:

- No stars. There is no star button and no star count.
- No forks. There is no fork button and no fork count.
- No upvote or downvote anywhere. Git-FED ordered no upvote and no downvote, and that applies to repos, comments, and everything else on the site.
- No watcher count. Watching is replaced by the email list in Section 4.
- No contributor list or contributor graph. This is his personal host, just for him. Other people do not contribute code here.
- No issues tab and no pull requests tab. There is no public issue tracker and no public pull request flow. Feedback goes through comments only, see Section 3.
- No commit activity graph, no contribution calendar, no trending or explore feed.
- No social proof numbers of any other kind. Views and downloads are the only counts, because those are the only two he ordered.

If a visitor wants to know whether a repo is popular, views and downloads answer it. If a visitor wants to know whether it is good, the README and the files answer it.

### 1.4 Follower count

Follower count equals the number of people who gave him their email. It is shown as a plain number on the profile or home page, for example "1,204 people on the email list." It is not a social follow. There is no follow button that follows an account in the GitHub sense. The only follow action is the join the email list button, covered in Section 4.

YOUR ADDITION: showing the follower count on each repo page as well as the home page, so a visitor sees the size of the audience without leaving the repo. Git-FED ordered the definition of follower count, not where it is displayed. Needs his go.

## 2. File browsing, commit history, and understanding a repo at a glance

### 2.1 File browsing

- The file list shows file and folder names, file sizes, and the last commit message for each item, in one row per item.
- Clicking a folder opens that folder. Clicking a file opens that file.
- Code files open with syntax highlighting and line numbers.
- Text files, Markdown files, and images open rendered in the browser. Images show inline. Markdown renders as formatted text.
- A raw view link and a download link sit on every file page.
- There is no web based file editor for visitors. Only Git-FED, through his agent, changes files. See Section 6.
- There is no blame view, no web based code search inside a single file beyond the browser's own find, and no GitHub style code navigation sidebar.

YOUR ADDITION: a "Download repo" button at the top of every repo page that downloads the whole repo as a zip, and a copyable clone URL shown next to it for people who use Git. Git-FED ordered download counts, which implies downloads exist, but he did not order the button placement or the clone URL display. Needs his go.

### 2.2 Commit history view

- A History link on every repo page opens the commit list.
- Each commit shows: the commit message, the date and time, and how many files changed.
- Clicking a commit shows the diff: what was added, removed, and changed, file by file.
- The commit list is newest first. There is no commit graph, no branch graph, and no network graph.
- Branches: Git-FED's repos are presented as a single main line by default. If a repo has branches, they are listed on the History page as a plain list, not a graph.

YOUR ADDITION: every commit message is written in plain language, and the agent drafts the message for Git-FED's approval before committing, so the history reads like a changelog a non coder can follow. Git-FED ordered agentic assistance generally, not this specific commit message rule. Needs his go.

### 2.3 Understanding a repo at a glance

Three elements carry the whole job:

1. The one line description at the top.
2. A README that starts with what the repo is, who it is for, and how to use it, in that order, before any technical detail.
3. The stats line: views and downloads only.

YOUR ADDITION: a short "What is this" box at the top of the README, written by the agent on Git-FED's order, kept to three sentences maximum, so a visitor never has to scroll to understand the repo. Needs his go.

What is deliberately absent here: no topics tags cloud, no language percentage bar, no badges row, no license badge strip. If the license matters, it is stated in one line in the README. Git-FED did not order badges or language bars, and GitHub style badge clutter is the opposite of his design.

## 3. Comments: who can comment, and sign in only for commenters

### 3.1 The rule

Sign in exists only for people who want to leave comments. Everyone else browses, reads, views, and downloads with no account and no sign in. There is no sign in wall on any repo, file, or download.

### 3.2 Who can comment

- Anyone who signs in can leave a comment on a repo page.
- A commenter signs in once, then comments under a display name they choose at sign in.
- Comments sit at the bottom of the repo page, below the README, newest first or oldest first, one order only, picked at build time.

YOUR ADDITION: oldest first, so a repo page reads top to bottom like a thread, and a returning visitor picks up where they left off. Git-FED did not order the sort order. Needs his go.

### 3.3 What comments do not do

- No upvote or downvote on comments. No like button. No reaction emojis.
- No threading beyond one level of reply. A reply sits directly under the comment it answers, and that is as deep as it goes.
- No public issue filing through comments. A comment is a comment, not a ticket.
- No editing of other people's comments. A commenter can edit or delete only their own comment.
- Git-FED can delete any comment on his own repos. That is his host, his rules.

YOUR ADDITION: a commenter must confirm their email address before their first comment appears, so comments come from real email addresses and spam accounts cannot post freely. Git-FED ordered sign in for commenters, not email confirmation. Needs his go.

### 3.4 What sign in does not unlock

Signing in unlocks comments only. It does not unlock downloads, private repos, extra stats, badges, or any other feature. There is no premium commenter tier and no commenter profile page with activity stats.

## 4. The email list follow system

### 4.1 The join button

- Every page on GIT FED carries one follow action: a "Join the email list" button.
- The button asks for one thing only: an email address.
- No username, no password, no profile, no account creation. Email address in, subscribed.
- The button label uses his words: "Join the email list." Not "Follow," not "Subscribe for updates," not "Stay in the loop."

### 4.2 What followers get

- New repo notifications: when Git-FED publishes a new repo, people on the list get an email about it.
- That is the core promise. The email says the repo name, the one line description, and the link, and nothing else is guaranteed.

YOUR ADDITION: the same email also goes out when an existing repo gets a major update Git-FED marks as worth announcing, and a follower can unsubscribe with one click in any email, with no sign in required to leave. Git-FED ordered new repo notifications; he did not order update emails or the unsubscribe flow. Needs his go.

### 4.3 Follower count, restated as a feature

- Follower count is the size of the email list. It is a real number of real email addresses, not a social graph.
- It is shown on the home page. See Section 1.4 for the open question about showing it on repo pages too.
- There is no public list of who follows. No follower names, no follower profiles, no "followed by" display. The list belongs to Git-FED only.

### 4.4 What the email list is not

- It is not a newsletter with articles, not a marketing list, and not a social feed.
- It does not track opens or clicks for public display.
- It is never sold, shared, or shown to anyone. Git-FED owns the list.

## 5. Search across his repos

### 5.1 What search covers

- One search box on the home page and on every repo page.
- Search looks across repo names, one line descriptions, and README text.
- Results list matching repos by name, with the one line description under each, and the view and download counts beside it.
- Results are ordered by best match, not by popularity, so a new repo can outrank an old one when it matches better.

YOUR ADDITION: search also covers file names inside repos, so searching for a file name finds the repo that holds it, with the matching file name shown under the repo name. Git-FED did not order search scope. Needs his go.

### 5.2 What search does not do

- No search across code contents inside files. File names and README text are the searchable surface, not every line of code.
- No search across comments.
- No search across other people's repos, because there are no other people's repos. This host holds his repos only.
- No trending searches, no suggested searches, no search history.

### 5.3 When there are no results

- The no results page says so plainly and shows his most viewed repos instead, so the visitor still has somewhere useful to go.

YOUR ADDITION: the no results page also shows the join the email list button, so a visitor who did not find what they wanted can get notified when it appears. Needs his go.

## 6. Agentic AI assistance: the first agentic AI-assisted Git host

### 6.1 The claim, stated plainly

GitHub Copilot is autocomplete. It suggests the next few lines while a human types. GIT FED is different: an agent that does whole jobs on Git-FED's order, from start to finish, and commits the result. That is what "first agentic AI-assisted Git host" means here. The agent works for Git-FED, not for visitors. Visitors see the results of the agent's work, not a chatbot they can command.

### 6.2 Concrete agent capabilities Copilot does not do

Each capability below is something Copilot, as autocomplete, does not do. Each one is done by Git-FED's agent, on his order, with the result committed to the repo.

1. Agent writes and commits on his order. Git-FED says, in plain words, "add a download button to this repo" or "fix the broken link in the README," and the agent edits the files, writes the commit message, and commits. Copilot suggests code. The agent finishes the job.
2. Agent explains repos. The agent writes and keeps current the "What is this" summary for each repo, in plain language, so a visitor understands it without reading code.
3. Agent drafts READMEs. Git-FED describes the repo in a sentence or two, and the agent drafts the full README for his approval before it goes live.
4. Agent triages. The agent reads new comments on a repo, groups them by topic, and gives Git-FED a short summary: what people are asking for, what is broken, what is praise. It does not reply on its own. Git-FED decides every reply.
5. Agent migrates. The agent moves a repo from GitHub or GitLab to GIT FED, file by file, history included, and checks that nothing was lost. This is how his existing work gets onto his own host.
6. Agent answers questions about his code. Git-FED asks, in plain words, "where is the login handled in this repo" or "what does this function do," and the agent answers from the actual code, with file names and line references.
7. Agent keeps repos tidy. On Git-FED's order, the agent finds dead files, broken links, outdated descriptions, and repos with no README, and lists them for him to approve fixing. It deletes nothing and renames nothing without his go.

YOUR ADDITION: the agent also writes a plain language changelog entry for every significant commit, so the History page reads like release notes, and it flags any repo that has had no update in 90 days for Git-FED to review. Git-FED ordered agentic assistance generally, not a changelog rule or a 90 day flag. Needs his go.

### 6.3 How a visitor experiences the agent

- The visitor never talks to the agent. There is no visitor facing chatbot, no "Ask AI about this repo" box, and no agent replies in comments.
- What the visitor experiences is the output: clearer READMEs, plain language summaries, tidy file lists, and repos that stay up to date.
- Where the agent wrote or rewrote a README or summary, the page says so in one line, for example: "Summary written by Git-FED's agent." That keeps the agent's work honest and visible without turning it into a feature visitors can poke at.

YOUR ADDITION: that one line attribution on agent written text. Git-FED did not order attribution wording. Needs his go.

### 6.4 What the agent never does

- It never posts, comments, or replies as Git-FED without his explicit order for that specific action.
- It never changes a repo's public stats, view counts, or download counts.
- It never accepts code from visitors. There are no pull requests, so there is nothing for the agent to merge from outside.
- It never speaks for Git-FED in public. Its words appear only where Git-FED approved them, in README and summary text.

## 7. Sponsors, his own version

Git-FED ordered his own version of GitHub Sponsors, and said he hates theirs. This section records the UX shape only. Pricing, tiers, and payment rails are for the worker covering money and payments, not this section.

- The Sponsors page is one page, reached from the home page, with one clear action: support Git-FED.
- It says what the money supports, in his words, and what a supporter gets, in his words, once he writes them.
- No GitHub style tier grid copied over. No monthly goal bar, no sponsor logos wall, no public sponsor list unless Git-FED orders one.
- A supporter is a supporter, not a backer badge on a profile. There is no badge, no flair, and no public rank.

YOUR ADDITION: a supporter can choose to be thanked by name on the Sponsors page or stay anonymous, decided by a single checkbox at payment time, default anonymous. Git-FED did not order this. Needs his go.

## 8. NSFW work and repos that can hold anything

- Git-FED ordered that he can host his NSFW work there, and that repos can hold anything.
- NSFW repos are marked as NSFW on the repo page, in plain text, before the file list, so a visitor knows before they open anything.
- NSFW repos do not appear on the home page repo list by default. A visitor reaches them by direct link or by search, not by browsing the front page.
- There is no age gate pop up ordered. If Git-FED orders one, it goes here. Until then, the plain text NSFW mark is the warning.
- "Repos can hold anything" means no content policy list of banned file types, no takedown queue, and no moderation desk for his own files. His host, his rules.

YOUR ADDITION: the NSFW mark wording, "NSFW: adult content inside," and the rule that NSFW repos stay off the home page list. Git-FED ordered hosting NSFW work and repos holding anything; he did not order the exact mark wording or the home page exclusion. Needs his go.

## 9. Home page: the front door

- One page, fedpromptly.com/gitfed, with: his name, one line about what GIT FED is, the join the email list button, the follower count, the search box, and the list of his repos.
- Repos are listed newest first, each with name, one line description, views, and downloads.
- No trending section, no explore feed, no activity feed, no "what is happening" column. The home page is a list of his work and a way to join the list. Nothing else competes for attention.

## 10. Open questions for Git-FED

These are decisions only he can make. Nothing in this section assumes an answer.

1. Follower count on repo pages as well as the home page, or home page only?
2. Clone URL shown on repo pages, or download zip only?
3. Comment sort order: oldest first or newest first?
4. Email confirmation before a first comment appears, or sign in alone is enough?
5. Major update emails to the list, or new repo emails only?
6. Search across file names as well as repo names and READMEs, or the narrower scope only?
7. Plain language changelog entries on commits, and the 90 day stale repo flag, or neither?
8. NSFW mark wording, and NSFW repos off the home page list, or listed with everything else?
9. Sponsors page: anonymous by default, or named by default?
10. Attribution line on agent written README and summary text, or no attribution shown?

## 11. Feature list, condensed

For the parent orchestrator, the full feature set in one place:

- Repo page: name, one line description, file list, README, comments, views and downloads only. No stars, no forks, no upvotes, no downvotes, no watchers, no contributors, no issues, no pull requests, no activity graphs.
- File browsing: folders, files, syntax highlighting, raw and download links, no visitor editor.
- Commit history: newest first, message plus date plus files changed, diff view, no graphs.
- Comments: sign in only for commenters, no sign in wall for anyone else, no votes, one level of reply, Git-FED can delete any comment.
- Email list follow: "Join the email list" button, email address only, new repo notifications, follower count equals list size, no public follower list.
- Search: repo names, descriptions, README text, best match order, plain no results page.
- Agentic AI: writes and commits on his order, explains repos, drafts READMEs, triages comments, migrates repos, answers questions about his code, keeps repos tidy. Visitor facing result only, no visitor chatbot.
- Sponsors: his own version, one page, one action, no GitHub tier grid copy.
- NSFW: hosted here, marked in plain text, off the home page list.
- Home page: name, one line, join button, follower count, search box, repo list newest first.
