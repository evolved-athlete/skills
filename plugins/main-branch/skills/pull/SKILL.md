---
name: pull
description: Update Main Branch engine skills from the upstream vip repo. Use when you want to get the latest skill improvements, new features, or bug fixes from the vip engine. For a managed update that diffs and applies changes intelligently, use /update-vip instead.
---

# Pull

Update the Main Branch plugin from the upstream vip engine.

---

## What This Does

The Main Branch plugin is a simplified, self-contained version of the vip engine. The upstream source is `git@github-brandon:mainbranch-ai/vip.git`.

For a full managed update (diff, review, selective apply):

```
/update-vip
```

For a quick pull of your business repo only:

```bash
REPO_PATH=$(python3 -c "
import yaml, os
try:
    with open(os.path.expanduser('~/.config/main-branch/config.yaml')) as f:
        print(yaml.safe_load(f).get('repo_path', ''))
except: print('')
" 2>/dev/null)

[ -n "$REPO_PATH" ] && git -C "$REPO_PATH" pull origin main 2>&1
```

---

## Recommended: Use /update-vip

`/update-vip` is the right tool for pulling engine improvements. It:

1. Clones the latest vip to a temp directory
2. Diffs the new skill content against your current plugin skills
3. Shows you what changed
4. Applies the meaningful logic changes while skipping the path detection code that was intentionally removed
5. Updates lenses and reference files automatically

Run `/update-vip` after Devon announces new features or fixes in Skool.
