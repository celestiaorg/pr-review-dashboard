# PR Review Dashboard

A live dashboard that shows each protocol team member's pending PR review queue, with color-coded wait times. Designed to be displayed during team stand-ups.

**Live site:** https://celestiaorg.github.io/pr-review-dashboard/

## Features

- Card grid showing each team member's pending reviews
- Dismissed reviews return to the reviewer's queue even without a new review request; the wait starts at dismissal (or a later explicit request), and a replacement review clears the entry
- New commits after an approval also return the PR to that reviewer's queue until they submit another review. Merge commits (for example, merging the base branch into a stacked PR) do not count. Wait time starts at the latest non-merge commit's push date (commit date if unavailable, bounded by the approval date). If GitHub ties the approval to a commit that is not in the PR (for example one it made when auto-merge was enabled), only the dates decide.
- Wait times color-coded: green (≤12h), yellow (12-24h), red (>24h)
- **Unassigned** card lists open, non-draft PRs that no user has been asked to review and no human (other than the author) has reviewed, so the team can see which PRs still need a reviewer. A team-only review request (e.g. from CODEOWNERS) and bot reviews do not count as assigned. The wait starts when the PR was opened, or when it was last marked ready for review.
- Toggle buttons to show/hide members (e.g., when they're on another project), listed alphabetically
- Each queue is ordered by PR author — coworkers (org members and repo collaborators) first, then bots like dependabot, then external contributors — and by longest wait within each group
- Cards with more than 4 pending reviews collapse to the first 3 with a "+N more" expander
- Auto-refreshes every 5 minutes
- Only shows open, non-draft PRs in [protocol repos](https://github.com/celestiaorg/protocol?tab=readme-ov-file#repos)
- **Reviews completed** section at the top of the page with per-teammate bar charts for this week, this month, and YTD
- Completed-review totals count each PR once per teammate, at their first review date; re-reviews after new commits or dismissals do not add to the totals

## Prerequisites

- Node.js 18 or later (for built-in `fetch` support)
- A GitHub personal access token with `repo` scope, or the [`gh` CLI](https://cli.github.com/) authenticated

## Running locally

1. Clone the repo and install dependencies:

   ```bash
   git clone git@github.com:celestiaorg/pr-review-dashboard.git
   cd pr-review-dashboard
   npm install
   ```

2. Create a `.env` file with your GitHub token:

   ```bash
   echo "GITHUB_TOKEN=$(gh auth token)" > .env
   ```

   Or set it manually:

   ```bash
   echo "GITHUB_TOKEN=ghp_your_token_here" > .env
   ```

3. Fetch data and start the local server:

   ```bash
   npm start
   ```

   This runs `npm run fetch` (writes `public/data.json`) then `npm run dev` (serves `public/` at http://localhost:3000).

4. Open http://localhost:3000 in your browser.

## Configuration

Team members, repos, and color thresholds are defined in [`config.js`](./config.js). Edit that file to add/remove members or repos, or adjust the color thresholds.

To change the default-hidden members, set `defaultHidden: true` on their entry. Users can override visibility via toggle buttons in the UI (state is persisted in `localStorage`).

## Deployment

The dashboard is deployed to GitHub Pages via [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml):

- One long-running job ([`scripts/refresh-loop.js`](./scripts/refresh-loop.js)) refreshes the data every 5 minutes for about 5.5 hours, then starts its successor with `gh workflow run`. GitHub runs this repo's `schedule` events only a few times a day, so a plain cron cannot keep the data fresh.
- Each refresh pulls the latest daily review data from `main`, fetches PR data using `REVIEW_DASHBOARD_TOKEN` if that secret is set (otherwise the default `GITHUB_TOKEN`), and adds a commit with `public/` to the `gh-pages` branch ([`scripts/publish-gh-pages.js`](./scripts/publish-gh-pages.js)). PR previews under `pr-preview/` are kept.
- One failed refresh is logged and skipped. Three failures in a row fail the job, and the next loop starts.
- A push to `main` or a manual dispatch replaces the running loop, so new code goes live at once. An hourly cron is a watchdog: it starts a loop only if none is running.
- The browser re-fetches the data every 5 minutes and bypasses the 10-minute GitHub Pages cache.

To restart the loop now (for example after an outage): `gh workflow run deploy.yml`.

### Private repos require `REVIEW_DASHBOARD_TOKEN`

The default `GITHUB_TOKEN` is scoped to this repository only, so it cannot read
private repos elsewhere in the org — `infrastructure` and `da-proxy` are both
private, and their PRs silently drop out of the dashboard when the fetch runs on
the default token.

To include them, set a `REVIEW_DASHBOARD_TOKEN` repository secret to a token
that can read those repos (a classic PAT with `repo` scope, or a fine-grained
PAT granting `Pull requests: read` and `Metadata: read` on every repo in
[`config.js`](./config.js)):

```bash
gh secret set REVIEW_DASHBOARD_TOKEN -R celestiaorg/pr-review-dashboard
```

Any repo the token cannot read is reported as a warning annotation on the
Actions run rather than failing the deploy, so the rest of the dashboard keeps
updating. Fine-grained PATs expire — if private repos vanish from the dashboard,
check the deploy run's annotations first.

A second workflow ([`.github/workflows/fetch-review-data.yml`](./.github/workflows/fetch-review-data.yml)) runs daily at 00:00 UTC to regenerate `public/review-counts.json` and `public/review-latencies.json` (committed to the repo). Its commit does not start a deploy run (pushes made with `GITHUB_TOKEN` do not trigger workflows), so the refresh loop pulls these files from `main` on each refresh and publishes them within about 5 minutes.

### PR previews

Every pull request automatically gets a live preview. The [`pr-preview.yml`](./.github/workflows/pr-preview.yml) workflow builds the site from the PR branch and deploys it to a subdirectory on the `gh-pages` branch. A bot comment on the PR links to the preview (e.g. `https://celestiaorg.github.io/pr-review-dashboard/pr-preview/pr-42/`). The preview is cleaned up when the PR is closed or merged.

## Testing

```bash
npm test
```
