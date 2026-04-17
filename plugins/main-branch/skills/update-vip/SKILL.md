---
name: update-vip
description: Pull the latest improvements from the upstream vip engine and apply them to this plugin. Diffs new skill content against current skills, surfaces what changed, and applies meaningful logic changes while preserving the simplified architecture. Use when Devon announces new features or fixes, or when you want to stay current with the upstream engine.
---

# Update VIP

Pull upstream engine improvements and apply them to this plugin intelligently.

---

## What This Does

The Main Branch plugin is a simplified version of the vip engine (`mainbranch-ai/vip`). This skill:

1. Clones the latest vip to a temp directory
2. Diffs each vip skill against the corresponding plugin skill
3. Shows you what changed (new logic, new reference files, updated workflows)
4. Applies meaningful changes — skipping the path detection code that was intentionally removed

---

## Step 1: Clone Upstream to Temp

```bash
TEMP_DIR=$(mktemp -d)
git clone git@github-brandon:mainbranch-ai/vip.git "$TEMP_DIR/vip" --depth=1 2>&1
echo "Cloned to: $TEMP_DIR/vip"
```

If clone fails (auth, network), stop and report:
> "Couldn't reach the vip repo. Check your GitHub SSH access or try again when you have a connection."

---

## Step 2: Diff Skills

For each skill in `${CLAUDE_PLUGIN_ROOT}/skills/`, compare against its counterpart in `$TEMP_DIR/vip/.claude/skills/`:

```bash
PLUGIN_SKILLS="${CLAUDE_PLUGIN_ROOT}/skills"
VIP_SKILLS="$TEMP_DIR/vip/.claude/skills"

for skill_dir in "$PLUGIN_SKILLS"/*/; do
  skill=$(basename "$skill_dir")
  vip_skill="$VIP_SKILLS/$skill/SKILL.md"
  plugin_skill="$PLUGIN_SKILLS/$skill/SKILL.md"

  if [ -f "$vip_skill" ]; then
    diff "$plugin_skill" "$vip_skill" > /dev/null 2>&1 || echo "CHANGED: $skill"
  fi
done
```

Also check for new skills in vip that don't exist in the plugin:
```bash
for vip_skill_dir in "$VIP_SKILLS"/*/; do
  skill=$(basename "$vip_skill_dir")
  [ ! -d "$PLUGIN_SKILLS/$skill" ] && echo "NEW: $skill"
done
```

---

## Step 3: Analyze Changes

For each changed skill, read both versions and identify what changed:

**Preserve (never overwrite):**
- The simplified repo-finding logic (`~/.config/main-branch/config.yaml`)
- Removal of the Python path detection block
- `${CLAUDE_PLUGIN_ROOT}/lenses/` and `${CLAUDE_PLUGIN_ROOT}/reference/` paths
- `~/.config/main-branch/env.sh` references

**Apply (if present in vip but missing/different in plugin):**
- New routing logic or intent detection
- New skill modes or workflows
- Updated prompts, frameworks, or quality checklists
- New reference file names or structures
- Bug fixes and edge case handling
- New sections (e.g., new compliance rules, new content types)

**Present a summary to the user:**

> "Found changes in [N] skills:
>
> - **start** — New soul health check logic in readiness assessment
> - **ads** — Updated Andromeda algorithm notes for hook library
> - **think** — New document ingestion mode (PDF/DOCX support)
>
> New skills in upstream (not in plugin):
> - **newsletter** — Keystone long-form content generation
>
> What would you like to update?"

Give the user numbered options:
1. Apply all changes
2. Review and apply skill by skill
3. Apply only specific skills (user names them)
4. Skip for now

---

## Step 4: Apply Changes

For each skill the user approves:

1. Read the vip SKILL.md
2. Read the current plugin SKILL.md
3. Produce a merged version:
   - Keep the plugin's simplified architecture (config-based repo finding, plugin paths)
   - Incorporate the new/changed content from vip
4. Write the merged version to the plugin skill file
5. Report: "Updated [skill] — added [brief description of what changed]"

**For new skills:** Ask the user:
> "[skill] is a new skill in the upstream engine. It [brief description]. Add it to the plugin?"

If yes: copy the skill directory from vip to the plugin, then update it to use the plugin architecture (replace Python path detection with config read, update lenses paths).

---

## Step 5: Diff Non-Skill Content

Check lenses, reference, and templates for changes:

```bash
# Lenses
diff -rq "$TEMP_DIR/vip/.claude/lenses/" "${CLAUDE_PLUGIN_ROOT}/lenses/" 2>/dev/null

# Reference (compliance, domain-rubrics)
diff -rq "$TEMP_DIR/vip/.claude/reference/" "${CLAUDE_PLUGIN_ROOT}/reference/" 2>/dev/null

# Templates
diff -rq "$TEMP_DIR/vip/templates/" "${CLAUDE_PLUGIN_ROOT}/templates/" 2>/dev/null
```

These files have no path detection — copy them directly if changed:

> "Also found updates to:
> - lenses/meta-policy.md — Updated Meta policy rules
> - reference/compliance/angle-playbook.md — New angle types
>
> Apply these? (y/n)"

If yes, copy the updated files.

---

## Step 6: Cleanup

```bash
rm -rf "$TEMP_DIR"
echo "Cleaned up temp directory."
```

---

## Step 7: Summary

Report what was updated:

> "Update complete:
>
> **Skills updated:** start, ads, think
> **New skills added:** newsletter
> **Reference files updated:** lenses/meta-policy.md, reference/compliance/angle-playbook.md
>
> Nothing was lost — your simplified architecture is intact. Run `/start` to continue."

---

## When to Run

- After Devon announces new features in Skool
- When a skill isn't behaving as expected (compare against upstream)
- Periodically (monthly is usually enough)
- Before starting a major work session after a long break

---

## If Something Goes Wrong

The plugin skills are in `${CLAUDE_PLUGIN_ROOT}/skills/`. If an update produces unexpected behavior:

1. Check git history in the plugin directory (if it's tracked)
2. Re-run `/update-vip` and choose to review skill by skill
3. Manually restore from `$TEMP_DIR/vip` if the temp dir still exists

The update never touches your business repo — only the plugin's own skill files.
