# Agent Instructions

This file tells the agent (Antigravity, Claude Code, Cursor, or similar) what to do with this directory.

## Context

This package contains a sample Digital Report Card audit (Jets.com) and the technical specification for an automated lead-magnet version of the recon tool, prepared for Shane at Omniscient Marketing. The goal: push to GitHub as a **public repository** and turn on GitHub Pages so the report becomes a shareable live URL.

## Goal

1. Create a public GitHub repo named `omniscient-recon-jets`
2. Push everything in this directory to it
3. Enable GitHub Pages so the report renders at a live URL
4. Report back to Shane with the URLs

## Prerequisites to verify

Before doing anything, check:

```bash
git --version          # git installed
gh --version           # GitHub CLI installed
gh auth status         # authenticated to GitHub
```

If `gh` is not authenticated, prompt Shane to run `gh auth login` and pick: GitHub.com → HTTPS → Login with web browser. Wait for confirmation before proceeding.

If `gh` is not installed at all, suggest:
- macOS: `brew install gh`
- Windows: `winget install --id GitHub.cli`
- Linux: see https://github.com/cli/cli#installation

## Execution plan

### Step 1 — Sanity check the directory

```bash
ls -la
```

Expected files:
- `README.md` (repo-level overview, ~3.3KB)
- `.gitignore` (Node-friendly defaults)
- `AGENT.md` (this file)
- `reports/jets-com/digital-report-card.html` (~139KB, the audit)
- `reports/jets-com/recon-brief.json` (~26KB)
- `docs/lead-magnet-readme.md` (~8KB)
- `docs/lead-magnet-technical-spec.md` (~25KB)

If anything is missing, stop and tell Shane. Don't proceed.

### Step 2 — Initialize git

```bash
git init
git add .
git status                                    # show Shane what's about to be committed
```

Pause here, show Shane the output, confirm it looks right before committing.

### Step 3 — First commit

```bash
git commit -m "Initial commit: Jets.com recon report + lead magnet spec"
git branch -M main
```

### Step 4 — Create the public repo and push

```bash
gh repo create omniscient-recon-jets \
  --public \
  --description "Sample Digital Report Card audit (Jets.com) + technical spec for an automated lead-magnet version of the Omniscient Recon tool" \
  --source=. \
  --remote=origin \
  --push
```

If the repo name is already taken on Shane's account:
- Suggest `omniscient-recon-jets-v2` or `omniscient-jets-recon`
- Confirm with Shane before retrying
- Don't pick a name unilaterally

### Step 5 — Enable GitHub Pages

Get Shane's GitHub username:
```bash
GH_USER=$(gh api user --jq .login)
echo "Pushing as: $GH_USER"
```

Enable Pages from main branch root:
```bash
gh api -X POST "repos/$GH_USER/omniscient-recon-jets/pages" \
  -f "source[branch]=main" \
  -f "source[path]=/"
```

If this fails (Pages already enabled, scope missing, or API quirk), fall back to instructing Shane to enable manually:

> Go to https://github.com/$GH_USER/omniscient-recon-jets/settings/pages → Source: Deploy from a branch → Branch: main, folder: / (root) → Save

### Step 6 — Report back

Give Shane these three URLs:

1. **Repo:** `https://github.com/$GH_USER/omniscient-recon-jets`
2. **Live report (GitHub Pages, ~60 sec to deploy):** `https://$GH_USER.github.io/omniscient-recon-jets/reports/jets-com/digital-report-card.html`
3. **Instant render (raw.githack.com, no wait):** `https://raw.githack.com/$GH_USER/omniscient-recon-jets/main/reports/jets-com/digital-report-card.html`

Suggest he share #3 immediately if he wants to send the report somewhere right now, and use #2 once Pages finishes deploying for the cleaner long-term URL.

## Hard rules

- **Don't unilaterally rename anything.** Repo name, files, branch — confirm with Shane before deviating from the plan.
- **Don't run the recon skill.** This directory is the deliverable, not the source. Don't try to regenerate or modify the report.
- **Don't commit secrets.** The `.gitignore` should catch any `.env` or credential files; verify with `git status` before committing.
- **Don't make this private.** Shane explicitly chose public. If you have concerns about specific content, raise them once and proceed unless he says stop.
- **Stop on errors.** Don't push through gh auth failures or push rejections by guessing. Surface the error, ask Shane.

## Adding more reports later

If Shane asks to add more reports to this same repo down the line, the convention is:

```
reports/<company-slug>/
  digital-report-card.html
  recon-brief.json
```

Then `git add reports/<company-slug>/`, commit with a message like `Add <Company> recon report`, push.

## What this file is

`AGENT.md` is a convention used by agentic coding tools (Antigravity, Cursor, Aider, and others) to provide standing instructions about a repo. Claude Code uses `CLAUDE.md` for the same purpose. This file works for both — read it, execute the plan, report back.

After the push is complete, Shane can keep this file in the repo (helpful breadcrumb for anyone who clones it) or delete it (`git rm AGENT.md && git commit -m "Remove agent instructions" && git push`). Default: leave it.
