# GIT FED

![Gitfed](assets/hero.svg)

GIT FED is Git-FED's own personal GitHub and GitLab, just for him. Not a public platform, not for everyone else.

## Status

Plan only. Nothing here is built, deployed, or live. No accounts created, no repos created, no GitHub writes on Git-FED's account.

The plan was approved by Git-FED on Dec 4, 2026.

## Home

Home is fedpromptly.com/gitfed, paths only. Never gitfed.fedpromptly.com.

## Architecture

Backend is Cloudflare only: R2 blobs plus D1 metadata plus KV pointers, one Worker, static Pages landing. No real git clone in v1. File-plus-history, Git-shaped model, so a real git clone layer can be added later without re-storing anything.

## What is in this repo

- `PLAN.md` - the compiled GIT FED plan
- `sections/` - the full detail sections: architecture-storage, branding-launch, features-ux, migration, monetization-rules
- `example/git-fed-example.html` - a mockup example of the GIT FED home page

## Example

`example/git-fed-example.html` is a mockup example only, not the live site. Counts and descriptions in the example are illustrative, not verified live counts. Premium is an open decision, not settled on any repo.

## Links

- Home: https://fedpromptly.com/gitfed
- Shop: https://www.fedpromptly.com/shop
- This repo: https://github.com/MuseAiBot/gitfed
