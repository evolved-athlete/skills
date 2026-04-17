---
name: start
description: "Main entry point for Main Branch. Detects state and routes to the right skill. Use when: user says start/help/begin, is new/returning/lost, opens a session without a task, or needs triage. Routes to /setup, /think, /ads, /vsl, /organic, /wiki, /help."
---

# Start

Single entry point for Main Branch. Detect user state, context level, experience — route to the right skill.

---

## CRITICAL: Repo Selection Rules

**CWD-first wins.** If `reference/core/` exists in CWD, the user is already in their business repo — no selection needed. Just confirm: "Working in **[repo-name]**."

**Only ask which repo when CWD is NOT a business repo** (fallback to config):

```bash
python3 -c "
import yaml, os
try:
    with open(os.path.expanduser('~/.config/main-branch/config.yaml')) as f:
        print(yaml.safe_load(f).get('repo_path', ''))
except: print('')
" 2>/dev/null
```

If a `repo_path` is found, confirm: "Found your saved repo: **[name]**. Use this?"

**If no config found:** Route to `/setup`.

**Exceptions (skip selection entirely):**
- CWD has `reference/core/` — user chose their repo by cd'ing into it
- User explicitly ran `/start [repo-name]` with a specific path

---

## Numbered Options Pattern

Always use numbered lists for multi-choice. User replies with just a number.

Apply to: business repo selection, skill routing, any multiple choice.

---

## Detection Flow

```
/start [optional: repo-name] [optional: offer-name]
│
├── Check context level ──────────────→ Fresh? Full load. Heavy? Warn user.
│
├── Detect business repo ─────────────→ CWD-first detection (see Step 0)
│   ├── CWD has reference/core/? ─────→ This IS the repo. Proceed.
│   └── Neither? ────────────────────→ Check config, then ask user.
│
├── Load config ──────────────────────→ Read ~/.config/main-branch/config.yaml
│   └── [repo]/.vip/config.yaml ──────→ Team settings, MCP requirements
│
├── MCP pre-flight ───────────────────→ See [mcp-preflight.md](references/mcp-preflight.md)
│   └── Missing required MCP? ────────→ Offer setup or skip
│
├── No business repo found? ──────────→ /setup
│
├── Pull business repo updates ───────→ (your repo, silently)
│
├── Offer detection ──────────────────→ (multi-offer only, see Step 1.5)
│   ├── offers/ exists? ─────────────→ Prompt or restore from .vip/local.yaml
│   └── no offers/ ──────────────────→ Single-offer mode, skip
│
├── Has repo but thin? ───────────────→ /think codify
│   (reference files exist but incomplete)
│
├── Present menu ────────────────────→ Readiness gates which options show
│   (option 1 = triage, recommended)
│
├── User picks option 1? ───────────→ Spawn triage agents (see triage-agent.md)
│
├── Ready to work? ───────────────────→ Route by intent:
│   │
│   ├── "research" / "decide" ────────→ /think
│   ├── "ads" / "copy" ───────────────→ /ads
│   ├── "vsl" / "sales video" ────────→ /vsl
│   ├── "content" / "organic" ────────→ /organic
│   ├── "wiki" / "notes" ─────────────→ /wiki
│   ├── "help" / questions ───────────→ /help
│   ├── "done" / "wrapping up" ──────→ /end
│   └── unclear ──────────────────────→ Show options + mention /help
│
└── "done" / "end my day" ───────────→ /end
```

---

## Step 0: Detect Business Repo (CWD-First)

The user starts Claude in their business repo. Check CWD first before falling back to config.

### CWD Detection (Primary — Fast Path)

```
1. Check CWD for business repo fingerprint:
   test -d "reference/core"
   ├── YES → This IS the business repo. Use CWD. Skip to config loading.
   └── NO → Continue to step 2.

2. Fall back to config:
   Read ~/.config/main-branch/config.yaml → repo_path
   ├── Found valid repo? → Confirm with user
   └── Nothing valid? → Route to /setup
```

### Config Loading

Once business repo is identified (from CWD or config), load settings:

```
1. Read ~/.config/main-branch/config.yaml
   ├── Found? → Get repo_path
   └── Missing? → Route to /setup

2. Read [repo]/.vip/config.yaml
   ├── Found? → Get team settings, MCP requirements
   └── Missing? → Use defaults, offer to create later
```

### When CWD IS the Business Repo (Happy Path)

No repo selection needed. Confirm briefly and move on:

> "Working in **[repo-name]**."

### Canonical Repo Variable (Required)

After repo detection/selection, set one canonical variable and use it everywhere:

```bash
REPO_PATH="[absolute-path-to-selected-business-repo]"
```

**Rule:** All business-repo operations must target `REPO_PATH` (not implicit CWD).

If `~/.config/main-branch/config.yaml` doesn't have this repo saved, offer to save:

> "Want me to save [repo-name] as your default? (faster startup next time)"

If yes, update `~/.config/main-branch/config.yaml`:

```yaml
repo_path: /full/path/to/repo
```

---

## Step 0.5: Pull Business Repo Updates

Once business repo is confirmed, pull its latest updates from `REPO_PATH`:

```bash
if git -C "$REPO_PATH" remote get-url origin >/dev/null 2>&1; then
  git -C "$REPO_PATH" pull origin main 2>&1
else
  echo "NO_REMOTE"
fi
```

**Handle the result:**

| Result | What to say |
|--------|-------------|
| "Already up to date." | Say nothing |
| "Updating..." / files changed | "Pulled latest updates for [repo-name]." |
| "NO_REMOTE" | Say nothing — local-only repo |
| Any other error | "Couldn't pull updates for [repo-name]. Try: Open GitHub Desktop → select [repo-name] → click 'Fetch origin'" |

---

## Step 0.75: MCP Pre-Flight (Not Full Research Detection)

Check for MCPs required by skills user might invoke. See [mcp-preflight.md](references/mcp-preflight.md).

**Full research tool detection still happens in /think** — deferred to when user actually needs research.

---

## Step 0.8: Tool Status Audit (Lightweight Self-Heal)

Run a lightweight `.vip/config.yaml` audit before readiness to repair stale `status: false` entries and normalize missing `last_checked` values.

- Re-probe only stale false entries (missing/invalid/old `last_checked`)
- Write updates immediately when status or metadata is repaired
- Notify only when status changes

See [tool-status-audit.md](references/tool-status-audit.md) for the full procedure and messaging rules.

---

## Step 0.9: Readiness Assessment

**Run AFTER MCP pre-flight and tool-status audit, BEFORE routing.** Scores reference files, checks session state, and gates routing so users don't jump into output skills with thin context.

See [readiness-assessment.md](references/readiness-assessment.md) for complete scoring rubric, session state checks, soul health check, skill-specific requirements, and display format.

### Quick summary:

1. **Score reference files** (soul, offer, audience, voice, testimonials, angles) on 0-3 scale each. Composite max = 18.
2. **Check session state** — recent commits, open decisions, uncodified research.
3. **Soul health check** — for returning users (last commit >3 days ago), read soul.md and ask: "Is your current work feeling like pull or push?"
4. **Gate routing** based on composite score:

| Score | Status | Action |
|-------|--------|--------|
| 0-3 | EMPTY | Route to `/setup` |
| 4-7 | MINIMAL | Block output skills, route to `/think` |
| 8-11 | THIN | Warn before output skills, suggest `/think` first |
| 12-14 | GOOD | All skills, note gaps |
| 15-18 | FULL | All skills available |

---

## Step 1: Defer Full Context Loading

**Do NOT read full reference files into main.** Readiness (Step 0.9) already scored them — that's enough for routing. Full context loading happens in the selected skill or triage agents, not here.

**What main knows after Step 0.9:** Readiness scores, which files exist, composite score, gaps. That's enough to present the menu and gate routing.

**Exception:** Read `[repo]/CLAUDE.md` (the business brain) — it's small and needed for personality/routing awareness.

---

## Step 1.5: Offer Detection (Multi-Offer Only)

After loading core context, check for multi-offer:

```bash
find "$REPO_PATH/reference/offers" -mindepth 2 -maxdepth 2 -name "offer.md" 2>/dev/null
```

**If no offers/ folder:** Single-offer mode. Skip to Step 2.

**If offers/ found:** Multi-offer mode.
1. Check `.vip/local.yaml` for `current_offer`
2. If set: Confirm — "Working on **[offer]**. Continue? (y / type offer name to switch)"
3. If not set: Present numbered list of offers + "all (brand-level work)"
4. Write selection to `.vip/local.yaml`:
   ```bash
   mkdir -p .vip && echo "current_offer: [name]" > .vip/local.yaml
   ```

**Shortcut:** `/start [offer-name]` sets `current_offer` directly.

---

## Step 2: Detect State and Assess Completeness

Check `reference/core/*.md`. No folder → `/setup`. Exists → check completeness:

| File | Complete If |
|------|------------|
| soul.md | >30 lines or "Beliefs" section |
| offer.md | >50 lines or "Price" section |
| audience.md | >30 lines or "Pains" section |
| voice.md | >20 lines or "Tone" section |

2+ empty/missing → `/think codify`. Complete → route by intent.

---

## Step 3: Route by Intent

**Respect readiness gates from Step 0.9.**

**Show context:** Before presenting options, show: "Business: **[repo name]** | Offer: **[current_offer or 'single']**"

### Triage (Option 1 — User-Initiated)

**Triage is option 1 on the menu.** It runs when the user selects it or when intent keywords match. It does NOT run automatically every session.

**Present the menu:**

> "What would you like to do?
>
> 1. **What should I focus on?** (triage — analyzes your full state) → see [triage-agent.md](references/triage-agent.md)
> 2. Enrich the core (research, decide, codify) → `/think`
> 3. Create ads (image or video) → `/ads`
> 4. Write a VSL script → `/vsl`
> 5. Create organic content → `/organic`
> 6. Work on my wiki → `/wiki`
> 7. Build/update a site → `/site`
> 8. Add more context → `/think codify`
> 9. Get help → `/help`
>
> (hit a number, or just tell me what you need)"

**When user picks option 1:** Spawn triage agents. See [triage-agent.md](references/triage-agent.md) for gating, tiered spawning, agent prompts, and synthesis format.

**While agents work:**

> "Spinning up [1/2/3] analysis agents — this takes about **2-3 minutes**. They're reading your full reference, decisions, git history, and soul alignment so I can give you something actually useful.
>
> **Good news:** These run as sub-agents in their own context windows, so they won't eat into your session. You'll still have plenty of room for whatever comes next.
>
> While we wait: [pick ONE at random per session]
> - *The word 'decide' comes from Latin 'decidere' — literally 'to cut off.' Every decision is choosing what to let go of.*
> - *Hemingway rewrote the ending of A Farewell to Arms 47 times. When asked why, he said: 'Getting the words right.'*
> - *The best time to plant a tree was 20 years ago. The second best time is now.*
> - *Your reference files are like compound interest — small deposits now, massive returns later.*
> - *'If you can't explain it simply, you don't understand it well enough.' — Einstein. That's what codifying does.*"

**Auto-suggest option 1 when:**
- Returning user (last commit >3 days ago) and no stated intent
- Readiness is THIN (8-11)
- User says "what should I work on", "help me prioritize", "what to do next"

**Skip triage entirely when:**
- Readiness is EMPTY or MINIMAL (0-7) — answer is obvious: `/setup` or `/think`
- User stated clear intent with `/start ads` or similar

---

## Step 4: Help Mode

"Help" or confused → route to `/help`. Give quick overview first:

> "1. **Main Branch** = plugin with skills. 2. **Your repo** = data (offer, audience, voice).
> Daily: `cd your-business-repo && claude` then `/start`.
> For detailed help: `/help` + your question."

---

## Context Awareness

| Level | Action |
|-------|--------|
| Fresh (0-20%) | Full load, explain briefly |
| Working (20-70%) | Route to task |
| Heavy (70-85%) | Warn: "Finish this, then new session" |
| Critical (85%+) | "Context nearly full. Wrap up." |

---

## Adapt to Experience

Read `user.experience` from `.vip/config.yaml` in the business repo (defaults to `beginner` if missing).

| Experience | Behavior |
|------------|----------|
| `beginner` | Verbose explanations, show context tips, more hand-holding |
| `intermediate` | Balanced — explain when relevant, skip basics |
| `advanced` | Minimal — get out of the way, route fast |

---

## Intent Keywords

| Keywords | Route To |
|----------|----------|
| "what should I work on", "help me prioritize", "what to do next" | Option 1 → Triage |
| "help", "confused", "stuck", "don't understand" | `/help` |
| "new", "first time", "get started", "set up" | `/setup` |
| "add", "update", "more context", "enrich" | `/think codify` |
| "research", "decide", "figure out", "explore", "mine" | `/think` |
| "content strategy", "pillars", "platforms", "cadence" | `/think` |
| "ads", "copy", "static", "image ads", "video ads" | `/ads` |
| "vsl", "sales video" | `/vsl` |
| "content", "reels", "tiktok", "organic", "carousel" | `/organic` |
| "site", "landing page", "website", "deploy site" | `/site` |
| "wiki", "notes", "atomic" | `/wiki` |
| "update vip", "get latest", "pull engine" | `/update-vip` |
| "done", "wrapping up", "end my day", "closing out" | `/end` |

---

## Recovering from Compaction

If re-invoked after compaction: re-read `~/.config/main-branch/config.yaml` for repo path, and `.vip/local.yaml` in the business repo for `current_offer`. Don't re-prompt — confirm: "Restored context: working in **[repo-name]**."

---

## Remember

Router, not worker. Detect → route → let the skill do the work. One clarifying question max. Skill loads its own context — main stays lean.
