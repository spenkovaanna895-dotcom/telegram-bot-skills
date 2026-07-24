---
name: deploying-telegram-bots-to-vps
description: Use when setting up, running, or fixing automated deployment of a Python Telegram bot to a VPS via GitHub Actions — push-to-deploy, systemd daemon restart, "code is on GitHub but the bot still runs the old version", or a deploy that fails with git pull / SSH permission errors on the server.
---

# Deploying Telegram Bots to a VPS

## Overview

A Telegram bot that answers buttons in real time must run as a long-lived process (systemd daemon), not a cron job. GitHub stores the code; the VPS runs it. Deployment ships new code to the server and restarts the daemon.

**Core principle:** the GitHub Actions runner is already authenticated to GitHub and holds the exact commit — let it *push* code to the VPS. Never make the VPS *pull* from GitHub: that needs a second, fragile VPS→GitHub credential that silently breaks and fails every deploy.

## When to Use

- Setting up push-to-deploy for a Python Telegram bot on a VPS.
- A deploy failed with `git@github.com: Permission denied (publickey)` or `Could not read from remote repository` **on the server**.
- You merged/pushed a feature but the bot still shows the old behavior.
- Deciding how a bot should run on a server (daemon vs cron).

## The Pipeline

```
push to main → GitHub Actions: run tests → deliver code to VPS → restart daemon → verify active
```

Tests run **first** as a gate: the daemon restarts on every deploy, so broken code would take the bot's buttons down until the next push.

## Deliver Code Without VPS→GitHub Auth

The runner sends the commit over the SSH channel it already uses to restart the daemon. `git archive` contains only tracked files, so `venv/`, `data/`, and `.env` on the server are untouched.

```yaml
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: SSH key
        run: |
          mkdir -p ~/.ssh
          printf '%s\n' "${{ secrets.VPS_SSH_KEY }}" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          ssh-keyscan -H "${{ secrets.VPS_HOST }}" >> ~/.ssh/known_hosts
      - name: Deliver code and restart
        run: |
          git archive --format=tar HEAD | \
            ssh -i ~/.ssh/deploy_key "${{ secrets.VPS_USER }}@${{ secrets.VPS_HOST }}" '
              set -e
              cd /opt/your-bot
              tar -x --overwrite -f -
              ./venv/bin/pip install -r requirements.txt
              systemctl restart your-bot
              systemctl is-active your-bot
            '
```

Secrets needed (Settings → Secrets and variables → Actions): `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY` (private key whose public half is in the server user's `~/.ssh/authorized_keys`). This is the **only** key pair required — Actions→VPS. There is deliberately no VPS→GitHub key.

## Verify Green — Every Time

"Code is on GitHub" ≠ "the bot runs it." A push only reaches the bot after a **green** deploy.

```bash
gh run list --branch main --limit 1        # wait for: completed  success
gh run view <id> --log-failed              # if it failed, read the last step
```

Never report "the feature is live in the bot" on the strength of a merge or push alone. Confirm the deploy went green first.

## Dependency Discipline

`pip install -r requirements.txt` runs on every deploy under `set -e`, so a green deploy proves the listed deps are installed and the daemon booted with them (`systemctl is-active` returns active). But pip installs **only what's listed**: add a new import to the code → add it to `requirements.txt` in the same change, or the deploy installs the old set and the daemon crashes on import (visible as a red `is-active`).

## Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| VPS does `git pull` from GitHub | Deploy dies when the VPS→GitHub key is removed/reset | Runner delivers via `git archive \| ssh \| tar` |
| Running the bot from cron | Buttons/callbacks answer with seconds of lag or not at all | Long-lived systemd daemon with long polling |
| No test gate before restart | A bad commit takes the live bot down | `deploy` job `needs: test` |
| Assuming push = live | You tell the user it works; it doesn't | Wait for `gh run list` → success |
| New import not in requirements.txt | Daemon crashes on import after deploy | Add to `requirements.txt` in the same commit |
| `git archive` with `--delete`-style sync | Wipes server-local `venv/`/`data/`/`.env` | Archive holds only tracked files; no delete |
