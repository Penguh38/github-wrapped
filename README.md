# GitHub Wrapped

See your year on GitHub — personality type, top languages, commit activity, peak coding hours, and your best projects. All in one shareable card.

![GitHub Wrapped Preview](preview.png)

## How it works

Open `index.html` in your browser, type your GitHub username, and hit generate. No server, no backend, no install — everything runs client-side using the GitHub public API.

## Rate limits

GitHub allows 60 requests/hour without authentication. If you hit the limit or have a lot of repos, click **"Add token"** and paste a personal access token with `public_repo` read scope. You can generate one at [github.com/settings/tokens](https://github.com/settings/tokens) — no special permissions needed.

## Run locally

```bash
git clone https://github.com/Penguh38/github-wrapped.git
cd github-wrapped
# open index.html in your browser
```

That's it. No npm, no build step.

## What it shows

- **Developer personality** — based on your language stack, activity patterns, and repo count
- **Stats** — public repos, total stars, followers, languages used, recent commits
- **Language breakdown** — animated bars with percentages
- **Activity by day** — which day of the week you're most active
- **Peak coding hour** — based on your recent public events
- **Top repositories** — sorted by stars
- **Projects** — repos with descriptions, shown as cards

## Export

Click **Save as image** to get a clean PNG share card with your personality and stats.

## Tech

Plain HTML, CSS, and JavaScript. No frameworks, no dependencies except html2canvas for the PNG export. GitHub REST API v3.

## License

MIT
