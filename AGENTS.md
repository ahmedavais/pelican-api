# Pelican API

An open, read-only hobby API of every "pelican riding a bicycle" Simon Willison posts, and which AI model drew it.

## Purpose

Anyone can use it, and it's linked from https://ahmedavais.com/p/pelican-api, where the scoreboard is embedded.
The definition of done is met, so most work now is cataloging new posts and keeping it running.
It freezes on 2027-09-30 (see SPEC.md's Decisions): don't plan work that outlives that date.
Feedback doesn't delay or skip any freeze step; only Ahmed decides whether to reopen.

- Metadata only. Never copy Simon's images, SVGs or post text; every record links back to his post.
- Read his feed at most once a day.
- Stay inside Cloudflare's free plan.

SPEC.md holds the design, the decisions with their reasons, and the catalog rules. Read it before changing
behavior, and don't re-decide a catalog rule without asking Ahmed.

## Stack

- Cloudflare Worker with Hono and `@hono/zod-openapi`, so `/openapi.json` and `/docs` come from the route definitions.
- D1 for storage, schema in `migrations/`.
- A daily cron at 06:17 UTC reads the Atom feed and re-applies the catalog.
- Workers static assets serve the scoreboard (`ui/index.html`) at `/`.
- Live at https://pelican-api.dynamicalchange.workers.dev.
- CI: `.github/workflows/ci.yml` runs `npm run verify` on every PR and every push to main. A push to main then applies pending D1 migrations, deploys, and applies the catalog to production, through the `production` environment.
- Duplication: the `duplication` job in `.github/workflows/ci.yml`, shared from
  [karkhana](https://github.com/ahmedavais/karkhana), fails when a change adds code duplicated elsewhere in the repo,
  tests included. `.jscpd.json` lists the lock and generated files it skips.
- Adversarial review: `.github/workflows/adversarial-review.yml` has Claude Code review every PR with the shared
  workflow and brief from [karkhana](https://github.com/ahmedavais/karkhana). It comments, and an open finding blocks
  the merge. The reviewer takes this repo's checks and conventions from this file, so keep them current here.
  `REVIEW.md` tells the review what failure looks like here and how many nits to post; update it when a finding comes
  back a second time.
- Review by risk: the `risk-tier` job in `.github/workflows/ci.yml` labels each pull request `risk: low`, `medium` or
  `high` from its changed files, with this project's own high-risk paths in `.github/risk-paths`; high gets an Opus
  review and a security pass. `.github/workflows/body-check.yml` fails a pull request whose body lacks Testing, Risk
  and How to revert sections. The ruleset requires the body check and every review thread resolved, so a finding
  blocks the merge until it is fixed or resolved with a reason. All shared from
  [karkhana](https://github.com/ahmedavais/karkhana)
- When the review runs: on a pull request that isn't a draft, when it opens or becomes ready for review, and when the
  `review-requested` label is added. Renovate's pull requests are also reviewed on every push and when reopened, because
  they merge themselves; don't add the label there, since it cancels the push's review and the cancelled run blocks the
  merge. On any other pull request a later push isn't reviewed: after pushing more than a trivial fix, or any change to
  a high-risk path (see Review by risk), remove the label if it's there and add it again, and wait for that review
  before merging. Never merge one until a whole review job has finished and passed. Green checks don't show that: a
  commit pushed during a review, or after a failed one, shows the review as skipped. A running review covers only the
  commit it started on, so the rule above still decides whether to ask again. After a failed one, always ask again.
- Fast checks: `npm run check:fast` runs the type checks and the full test suite, which is `verify` without the American
  English check. Ahmed's global Claude Code Stop hook runs it when Claude stops on a branch that differs from main, and
  blocks the stop once with the failing output. It is the quick check while working; `npm run verify` stays the check
  before calling a change done
- Watch production: `.github/workflows/watch-production.yml`, with steps shared from
  [karkhana](https://github.com/ahmedavais/karkhana), runs the live checks in `sensors/live/production.test.ts` after
  every deploy, daily at 07:23 UTC and on demand. A failed run is the alarm (GitHub emails it): production is broken.
- New posts to catalog: `.github/workflows/watch-catalog.yml` runs `sensors/live/catalog.test.ts` after every
  passing Watch production run, with the same shared steps. A failed run means a post is waiting to be cataloged, not that
  anything broke. Keeping it a separate workflow puts that difference in the email's subject.

## Commands

- `npm run verify`: typecheck, American English check, tests. Run before calling any change done.
- `npm test`: vitest in the Workers runtime against a local D1, emptied before each test.
- `npm run typecheck`: the Worker and the scripts.
- `npm run test:mutation`: Stryker, about three minutes. Run after changing logic in `src/`, not on every commit.
- `npm run dev`: local Worker at http://localhost:8787. Needs `npx wrangler d1 migrations apply pelican-api --local`
  and `npm run backfill:local` once.
- `npm run catalog:local` / `npm run catalog:remote`: apply the whole catalog to the stored posts. CI runs the remote one after every deploy.
- `npm run watch-production`: live checks against production (`API_URL` overrides it): the scoreboard, docs and API answer,
  and the daily refresh succeeded within 26 hours.
- `npm run watch-catalog`: the live check that no post is unclassified (`API_URL` overrides it too).
- `npm run ingest:status`: the latest seven daily runs, read with a read-only token from the macOS Keychain.

## Layout

- `src/index.ts`: the Worker's two entry points, requests and the daily cron.
- `src/app.ts` and `src/routes/`: the API. `src/pages.ts`, `src/cursor.ts` and `src/newest-first-query.ts` page through results.
- `src/ingest.ts`, `src/feed.ts`, `src/post-store.ts`, `src/catalog-sync.ts`: the daily refresh, from feed to stored posts to catalog applied.
- `src/pelican-catalog.ts`: the hand-kept catalog, keyed by post URL. The only source of model attribution.
- `src/domain.ts`: post kinds and the `VENDORS` list.
- `scripts/backfill.ts`: one-time load from Simon's Datasette mirror into SQL for `wrangler d1 execute`.
- `scripts/catalog.ts`: turns the stored posts into SQL that applies the catalog, for `wrangler d1 execute`.
- `ui/index.html`: the scoreboard, one static file reading the live API.
- `sensors/live/`: checks against the live API, run by `npm run watch-production` and `npm run watch-catalog`, never by `npm test`.
- `test/`: one test file per module or route group. `test/fixtures/` holds a saved feed and mirror rows; never fetch live data in tests.

## Brand

Follow the design rules in `~/brand/DESIGN.md`, and write in the voice described in
`~/Documents/Development/dynamicalchange/docs/brand.md`. `~/brand` is a link on Ahmed's Mac, so the Worker can't read it:
copy the values you need from `~/brand/tokens/` into one place in the project, and use that copy.

The scoreboard in `ui/index.html` is an exception: it keeps the look it has. The project freezes on 2027-09-30, so don't restyle it.

## Conventions

- Never commit on `main`. Make a branch named `<prefix>/<what>` with the commit's semantic prefix (`content/catalog-kimi-and-watercolor`), and open a PR when Ahmed says to. `main` is protected: it takes only PRs with `verify`, the duplication gate and the body check green and every review thread resolved, admins included.
- Ask Ahmed before every commit and push. Merging to main deploys, so it is the deploy approval.
- Never print or commit tokens or the Cloudflare account ID. Both live in the macOS Keychain.
- Keep rate-limit enforcement details out of public text.
- Each run stays under the free plan's 50 D1 queries and 10 ms CPU; see SPEC.md's Decisions before adding queries to the cron.
- Tests are sociable and state-based against a real local D1. No mocks.
- `/openapi.json` is snapshot-tested. Review the diff before accepting it with `npx vitest run -u`.
- After changing the scoreboard, look at it in the browser at desktop and 375px widths.
- Write in American English: catalog, behavior, color. `npm run check:american-english` (part of verify) names the US spelling for each British one it knows.
- `playground/` is for throwaway experiments and is gitignored.
