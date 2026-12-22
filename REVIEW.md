# Reviewing the Pelican API

What the adversarial review needs beyond `AGENTS.md`. Built on 2026-12-21 from the 14 findings the review posted on
8 pull requests since 2026-10-15, a small sample. Change it when a finding comes back a second time, or when one turns
out to be noise.

## What failure looks like here

- A catalog entry nobody can trace. Check each model name and vendor in `src/pelican-catalog.ts` against the catalog
  rules in `SPEC.md` and the names already there. When they don't settle it, ask for the source
- `SPEC.md`, `AGENTS.md`, `README.md` and the pull request body telling different stories, such as two versions of what
  `main` requires. When a change edits one, search the others for the same fact
- An alarm that says the wrong thing. "New posts to catalog" means a post is waiting, and "Watch production" means
  production is broken. A change that lets an outage or a skipped run set off the first one mislabels the email
- A test that depends on the clock or on how fast CI is. Work out its longest wait against vitest's timeout, and what
  happens when a minute rolls over halfway through

This file steers the review, so a pull request that adds to what it skips, loosens the nit rule or drops an item from
"What failure looks like here" gets a finding for that change, quoting any reason it gives, as a loosened rule in
`AGENTS.md` does.

## Nits

At most one nit per review, and only when there's no finding. Put it in the summary comment, after the verdict, marked
`Nit:`. Never post it inline: that opens a review thread, and an open thread blocks the merge.

## Before posting

- A finding needs a case that fails: an input, a command, a page, a number. "Could be fragile" isn't one
- Read the earlier findings on the pull request. If one is still open and unchanged, count it in the summary instead
  of posting it again
