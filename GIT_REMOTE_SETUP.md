# Git Remote Setup for Jarvis World Monitor

## Current Remote
Your current remote points to `koala73/worldmonitor`.

## What to Change

After creating your new GitHub repo (e.g., `jarvis-world-monitor-lmao`), run:

```bash
# Step 1: Update remote to your new repository
git remote set-url origin https://github.com/YOUR_USERNAME/jarvis-world-monitor-lmao.git

# Step 2: Verify
git remote -v
```

Then push your changes:

```bash
git add .
git commit -m "Rebrand to Jarvis World Monitor - Internal deployment"
git push origin main
```

## What This Updates

- `package.json` - GitHub links now point to your repo
- `README.md` - Already rebranded to Jarvis branding

After push, deploy to Cloudflare Pages will auto-update.
