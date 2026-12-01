# Spec: mengwei.me personal site

> - **Status:** built
> - **Applies to:** the whole repo: the Jekyll site served by GitHub Pages
>   at <https://mengwei.me>
> - **Current rules:** this spec; [`_config.yml`](../../_config.yml);
>   [`.github/workflows/jekyll.yml`](../../.github/workflows/jekyll.yml)
> - **Built:** [#6](https://github.com/mw-ding/mw-ding.github.io/issues/6) /
>   [PR #7](https://github.com/mw-ding/mw-ding.github.io/pull/7) (home page
>   cleanup); [PR #4](https://github.com/mw-ding/mw-ding.github.io/pull/4) and
>   [PR #5](https://github.com/mw-ding/mw-ding.github.io/pull/5) (policy pages)
> - **Last checked:** 2026-12-01 at `dfddbd9`

## Goal

<https://mengwei.me> is Mengwei's personal blog: a home page with a short
intro and the post list, an About page, and the blog posts. The same site
also hosts four policy pages that Google OAuth verification points at. This
spec records how the site is built and served and the rules that changes
must keep.

## Non-goals

- A PR build check. Today no workflow runs on pull requests; adding one is an
  open follow-up, not covered here (see [Open questions](#open-questions)).
- Theme, layout or navigation redesign, and the About page rewrite (out of
  scope in [#6](https://github.com/mw-ding/mw-ding.github.io/issues/6)).
- Publishing the drafts in `_draft/`.

## Requirements

### REQ-SITE-1: Pages builds and deploys from `master`

- **Applies when:** a commit lands on `master`.
- **Obligation:** the site must be built by Jekyll and deployed to GitHub
  Pages only by the
  [`Deploy Jekyll site to Pages`](../../.github/workflows/jekyll.yml)
  workflow, which runs on push to `master` and on manual dispatch.
- **Acceptance criteria:**
  1. The workflow run for the landed commit passes its `build` and `deploy`
     jobs.
  2. <https://mengwei.me> serves the new content after that run.
- **Verification:** the Actions run for the `master` commit, then a live
  check of <https://mengwei.me>. Example: the
  [production check after PR #7](https://github.com/mw-ding/mw-ding.github.io/issues/6#issuecomment-7250861133).

### REQ-SITE-2: Home page is a personal intro with no Hermes section

- **Applies when:** a change touches [`index.markdown`](../../index.markdown).
- **Obligation:** the home page must keep `layout: home` and show only one
  neutral intro line above the post list. It must not carry a Hermes, MD
  Hermes Bot or Kai Email Forward Router section
  ([#6](https://github.com/mw-ding/mw-ding.github.io/issues/6),
  [PR #7](https://github.com/mw-ding/mw-ding.github.io/pull/7)).
- **Acceptance criteria:**
  1. `index.markdown` front matter has `layout: home`.
  2. The body is the single line "Hi, I'm Mengwei. I write about software
     engineering here." or another neutral intro line.
  3. `git grep -n -i -E 'hermes|kai email|mengwei\.assistant' -- index.markdown`
     returns no matches.
- **Verification:** the `git grep` above, plus a live check that the
  rendered home page lists the posts below the intro.

### REQ-SITE-3: OAuth policy pages stay at their URLs, unedited

- **Applies when:** any change touches `_pages/`.
- **Obligation:** these four pages must stay published at their URLs with
  their content unchanged, because Google OAuth verification links to them
  ([#6 scope steer](https://github.com/mw-ding/mw-ding.github.io/issues/6#issuecomment-7249078584),
  [PR #7](https://github.com/mw-ding/mw-ding.github.io/pull/7)):

  | URL | Source |
  |---|---|
  | `/privacy` | [`_pages/privacy.md`](../../_pages/privacy.md) |
  | `/terms` | [`_pages/terms.md`](../../_pages/terms.md) |
  | `/md-hermes-bot/privacy` | [`_pages/md-hermes-bot-privacy.md`](../../_pages/md-hermes-bot-privacy.md) |
  | `/md-hermes-bot/terms` | [`_pages/md-hermes-bot-terms.md`](../../_pages/md-hermes-bot-terms.md) |

  Only an owner decision recorded on an issue can change or remove them.
- **Acceptance criteria:**
  1. `git diff origin/master -- _pages/privacy.md _pages/terms.md _pages/md-hermes-bot-privacy.md _pages/md-hermes-bot-terms.md`
     is empty for any PR without such a decision.
  2. After deploy, each URL returns 200 with its current title.
- **Verification:** the `git diff` above in review; a live check of the four
  URLs after the Pages run.

### REQ-SITE-4: Production is verified after the Pages run

- **Applies when:** a PR changes published content.
- **Obligation:** because no workflow builds pull requests
  ([`jekyll.yml`](../../.github/workflows/jekyll.yml) triggers only on push to
  `master` and `workflow_dispatch`), the first real build is the Pages run
  after merge. The coordinator must check production after that run and
  revert if the page renders wrong ([PR #7](https://github.com/mw-ding/mw-ding.github.io/pull/7)).
  A PR without rendered proof needs a per-PR owner decision that accepts the
  unverified render, as PR #7 had.
- **Acceptance criteria:**
  1. A post-merge note on the item records the Pages run and the live check
     of the changed URLs.
- **Verification:** the coordinator's production note, as in the
  [#6 production check](https://github.com/mw-ding/mw-ding.github.io/issues/6#issuecomment-7250861133).

## Target environment (verified on 2026-12-01)

N/A: a static site. It is built on a GitHub-hosted `ubuntu-latest` runner
with Ruby 3.1 ([`jekyll.yml`](../../.github/workflows/jekyll.yml)) and served
by GitHub Pages. No host or device setup applies.

- **Toolchain:** Jekyll 3.9.2, `github-pages` 227, `minimal-mistakes-jekyll`
  4.24.0 (`grep -nE '^    (jekyll|github-pages|minimal-mistakes-jekyll) \(' Gemfile.lock`)
- **Hosting:** GitHub Pages, `build_type: workflow`, custom domain
  `mengwei.me` (`gh api repos/mw-ding/mw-ding.github.io/pages`)

## Owner prerequisites

None.

## Design

| Path | Role |
|---|---|
| [`_config.yml`](../../_config.yml) | Site title, theme `minimal-mistakes-jekyll` with skin `air`, author profile, front-matter defaults for posts and pages; `include: [_pages]` |
| [`index.markdown`](../../index.markdown) | Home page (`layout: home`): intro line, then recent posts |
| [`_posts/`](../../_posts/) | Published posts: four 2018 InsightIO posts |
| [`_pages/`](../../_pages/) | Standalone pages: About (`/about/`) and the four policy pages in REQ-SITE-3 |
| [`_data/navigation.yml`](../../_data/navigation.yml) | Top nav: one link, About |
| [`_draft/`](../../_draft/) | Unpublished drafts. The leading underscore keeps Jekyll from building them, and `_config.yml` does not include the folder |
| [`404.html`](../../404.html) | Not-found page (`permalink: /404.html`) |
| [`assets/images/`](../../assets/images/) | Avatar and post images |
| [`Gemfile`](../../Gemfile), [`Gemfile.lock`](../../Gemfile.lock) | Ruby dependencies for the build |
| [`.github/workflows/jekyll.yml`](../../.github/workflows/jekyll.yml) | Build with `bundle exec jekyll build`, upload the `_site` artifact, deploy to Pages |

The custom domain `mengwei.me` is set in the repo's Pages settings; the repo
has no `CNAME` file. `_config.yml` leaves `url` empty and `baseurl` set to
`""`, and the workflow passes the Pages base path to `jekyll build`.

`.github/workflows/` is a sensitive path: changes to it are separate items
([#6](https://github.com/mw-ding/mw-ding.github.io/issues/6) out of scope).

## Open questions

- Add a PR build check, so a pull request runs `jekyll build` before merge.
  The owner decides; no issue is filed yet (raised in
  [PR #7](https://github.com/mw-ding/mw-ding.github.io/pull/7)).
- Whether to add `docs/` to `exclude:` in `_config.yml`. `docs/` is not
  excluded today, so the Pages build may publish this spec as a page. The
  owner decides; it needs its own item.

## Changes

| Date | Version | Change | Issue or PR |
|---|---|---|---|
| 2026-12-01 | v0.1 | First draft, describing `master` at `dfddbd9` | [#8](https://github.com/mw-ding/mw-ding.github.io/issues/8) |
