---
name: setup
description: Configure the Main Branch plugin for your business repo, or bootstrap a new business repo from scratch. Use when: (1) First time using the plugin (2) User says "set up", "get started", "initialize", "bootstrap", "create my repo", "new business" (3) Migrating existing business context into the Main Branch structure (4) User wants to add a second offer to an existing repo. Saves business repo path to plugin config, then gathers context and scaffolds reference files. Applies domain rubrics by business type. Teaches concepts during setup.
---

# Setup

Configure the plugin and get your business repo ready.

---

## Before We Begin

**Need help?** Type `/help` + your question anytime. If conversation compacts (gets summarized), `/help` reloads fresh context.

---

## Step 0: Configure Plugin (CRITICAL — DO THIS FIRST)

**This must happen BEFORE context gathering.** If the conversation compacts later, the essential config is already saved.

### Check if already configured

```bash
python3 -c "
import yaml, os
try:
    with open(os.path.expanduser('~/.config/main-branch/config.yaml')) as f:
        data = yaml.safe_load(f)
        print(data.get('repo_path', ''))
except: print('')
" 2>/dev/null
```

**If a `repo_path` is returned and the folder exists:**
> "Found your business repo: [path]. Is this the one you want to work with? (y/n)"

If yes: skip to Step 0b (verify repo structure) and then proceed to business onboarding.

**If nothing is returned or the path is empty:** Continue to Step 0a.

### Step 0a: Find or Create the Business Repo

Ask:
> "Where is your business repo? This is the folder where your reference files, research, and decisions live. Give me the full path, or I can create one now."

**If user has an existing repo:** Validate it:
```bash
test -d "[path]/reference/core" && echo "HAS_STRUCTURE"
```
- If `HAS_STRUCTURE` → the repo already has Main Branch structure. Save path and continue to onboarding.
- If not → the folder exists but has no structure. Continue to scaffolding (Step 4).

**If user wants to create a new repo:**
1. Ask for business name (e.g., "evolved-athlete", "my-coaching-biz")
2. Ask where to create it (default: `~/Documents/GitHub/[business-name]`)
3. Create and init:
```bash
mkdir -p [path]
git -C [path] init
```

### Step 0b: Save Plugin Config

Write `~/.config/main-branch/config.yaml`:

```bash
mkdir -p ~/.config/main-branch
python3 -c "
import yaml, os
config = {'repo_path': '[absolute-path-to-repo]'}
with open(os.path.expanduser('~/.config/main-branch/config.yaml'), 'w') as f:
    yaml.dump(config, f)
print('Saved.')
"
```

Confirm:
> "Configured. Business repo set to: [path]"

---

## Step 1: Check Chrome Extension (Optional, Helpful for Skool)

**Before gathering context, mention the Chrome extension:**

> "The Claude in Chrome extension lets me read your sales pages, Skool community, and web content directly. It's optional but helpful.
>
> To check if it's installed: open Chrome, go to `chrome://extensions`, and look for 'Claude'. If you don't have it: https://claude.ai/chrome"

**If not installed or user declines:** Proceed with URL fetching, Playwright, or manual screenshots. The extension is convenient but not required.

---

## Step 2: Confirm Git + Working Directory

```bash
git -C [repo-path] status  # Verify it's a git repo
```

If not a git repo:
```bash
git -C [repo-path] init
```

---

## Step 2a: Check Optional Tools (Inform, Don't Block)

**Local transcription (for mining your own recordings):**
```bash
which mlx_whisper 2>/dev/null || which whisper-cli 2>/dev/null; which ffmpeg
```

If missing, note for later:
> "Optional: For transcribing your own videos/voice memos, you'll want a whisper variant. `pip3 install mlx-whisper` is fastest on Apple Silicon. We can set that up later with `/think`."

Don't block setup on this. Continue and mention it at the end.

---

## Step 3: Ask Business Type

> What type of business is this?

| Type | Domain Rubric |
|------|---------------|
| **Community/Skool** | Classroom, membership, funnel |
| **E-commerce** | Products, fulfillment, materials |
| **Coaching/Services** | Offers, delivery, packages |
| **Agency** | Services, clients, processes |
| **Other** | Core only, no domain-specific |

**IMPORTANT:** If user has a Skool community, choose **Community/Skool** even if they also do coaching, courses, or services outside Skool. The community is the hub — other offerings feed into it.

Read the appropriate rubric from `${CLAUDE_PLUGIN_ROOT}/reference/domain-rubrics/`.

---

## Step 3.5: Offer Structure

After business type, determine offer structure:

> "How many distinct products or services do you sell?"

**If one:** "Single offer — clean and simple. All your details go in `reference/core/`. Most people start here."

**If multiple:** "Multiple offers under one brand. You share the same soul and voice, but each offer has its own specifics."
- Ask: "What should we call each offer? Short slugs work best (e.g., 'community', 'newsletter', 'done-for-you')"
- Ask: "How do these relate? Is there a natural progression — like a free tier that feeds into a paid one?" (This builds `product-ladder.md`)
- Store offer names for Step 4 folder creation
- Note: The multi-offer rubric lives at `${CLAUDE_PLUGIN_ROOT}/reference/domain-rubrics/multi-offer.md` — read it if the user has multiple offers

**Multi-business check (brief, not interrogating):**
> "Are any other business repos relevant right now? If you run completely separate brands, they each get their own repo. We're setting up this one."

---

## Step 4: Gather Context (Be a Ruthless Journalist)

Your job: extract every fact possible. Don't settle for partial info. Users provide context in batches — keep asking until YOU say "we have enough."

See **[references/context-gathering.md](references/context-gathering.md)** for:
- URL fetching fallback chain (WebFetch → Chrome → Playwright → manual)
- Business-type specific checklists (Skool, E-commerce, Coaching)
- Completeness criteria

**Opening prompt:**
> Dump everything about this business — sales pages, offer details, testimonials, notes, whatever exists.
>
> **Pro tip:** You can drag screenshots directly into this terminal window and I'll read them. If you have a Skool community, screenshot your about page, classroom, pricing — drag them all in. Fastest way to get me up to speed.
>
> Paste text, share file paths, give me URLs to fetch, or drag in images. I'll sort it all into the right files.

**After each batch, assess gaps:**
> "Got it. I still need [X, Y, Z] to complete your reference files. Can you share those?"

**Only say "we have enough" when you can fill:**
- offer.md (price, mechanism, deliverables, guarantee)
- audience.md (who, pains, desires, objections)
- voice.md (tone, phrases, personality)
- testimonials.md (3-5 with specific outcomes)
- domain/ (business-type specific structure)

---

## Step 5: Create Folder Structure

```bash
# Always create (run from repo path):
mkdir -p .vip
mkdir -p reference/core reference/brand reference/proof/angles reference/domain
mkdir -p research decisions outputs
```

**Multi-offer only (if user has multiple offers from Step 3.5):**

```bash
for offer in [offer-names]; do
  mkdir -p "reference/offers/$offer"
done

echo "current_offer: [first-offer]" > .vip/local.yaml
grep -q ".vip/local.yaml" .gitignore 2>/dev/null || echo ".vip/local.yaml" >> .gitignore
mkdir -p reference/domain
```

Full structure (single-offer):
```
{business-name}/
├── CLAUDE.md              # Always loaded - business brain
├── README.md              # Human-readable overview
├── .env                   # Secrets (gitignored)
├── .gitignore
│
├── .vip/                  # VIP configuration
│   └── config.yaml        # User preferences, infrastructure refs
│
├── reference/             # Evergreen truth
│   ├── core/              # REQUIRED
│   │   ├── offer.md
│   │   ├── audience.md
│   │   └── voice.md
│   ├── brand/
│   ├── proof/
│   │   ├── testimonials.md
│   │   └── angles/
│   └── domain/
│       └── content-strategy.md
│
├── research/
├── decisions/
└── outputs/
```

---

## Step 5a: API Key Environment, Config, and .gitignore

See **[references/repo-scaffolding.md](references/repo-scaffolding.md)** for:
- API key environment setup (`~/.config/main-branch/env.sh`)
- Initial `.vip/config.yaml` template (includes `mcps:` section for MCP server tracking)
- `.gitignore` creation

---

## Step 6: Sort Content into Files

**The repo is a precision instrument, not a dumping ground.** Not everything the user provides makes it into reference files. Filter for what helps LLMs produce great outputs.

Use templates from `references/templates.md`.

**Teach WHY each file matters as you create it.** Don't just scaffold — explain. This is the user's first encounter with the system. The act of writing these files IS the learning.

**Educational context for each core file:**

**soul.md** — Present before writing:
> "soul.md is WHY you exist. Not the marketing answer — the real one. Three questions: What do you research when no one's watching? What intersections excite you? What decisions feel like discovery vs obligation? This file is your reconnection fuel — when you're grinding and feel nothing, re-read it."

**offer.md** — Present before writing:
> "offer.md is WHAT you sell. Price, mechanism, deliverables, guarantee. Every ad, script, and piece of content reads this file. The clearer it is, the better everything downstream works."

**audience.md** — Present before writing:
> "audience.md is WHO buys. Not demographics — real people with specific pains, desires, and objections. The words in this file become the words in your ads."

**voice.md** — Present before writing:
> "voice.md is HOW you sound. Tone, vocabulary, phrases you always use, phrases you never say. This is what keeps AI sounding like you instead of generic."

**Priority order:**
1. `reference/core/soul.md`
2. `reference/core/offer.md`
3. `reference/core/audience.md`
4. `reference/core/voice.md`
5. `reference/proof/testimonials.md`
6. `reference/proof/angles/`
7. `reference/brand/visual-style.md`
8. `reference/domain/content-strategy.md`
9. `reference/domain/funnel/skool-surfaces.md` (community businesses with Skool)

**Visual style scaffolding:** After core reference is drafted, ask 3 quick questions to seed `visual-style.md`:
1. "What's your brand's visual mood?" (minimal/bold/editorial/playful/dark)
2. "What are your brand colors?" (hex codes or descriptions)
3. "What photography style fits?" (lifestyle/product/abstract/editorial)

Use answers + audience data to generate a starter `visual-style.md` from the template at `${CLAUDE_PLUGIN_ROOT}/templates/modules/brand-style-template.md`.

---

## Step 7: Apply Domain Rubric

Based on business type, create domain-specific folders:

**E-commerce:** `reference/domain/products/`, `reference/domain/fulfillment/`
**Community:** `reference/domain/classroom/`, `reference/domain/membership/`, `reference/domain/funnel/`, `reference/domain/content-strategy.md`, `reference/domain/funnel/skool-surfaces.md`

See `${CLAUDE_PLUGIN_ROOT}/reference/domain-rubrics/` for full specifications.

---

## Step 8: Draft CLAUDE.md

See `references/claude-md-guide.md` for structure.

**Key sections:**
- One-line description
- Folder structure diagram
- Business summary
- Quick reference (audience, voice, offer)
- Key decisions/research index
- Reference tiers

---

## Step 9: Create README.md

Simple human-readable overview:
- What the business is
- How to use the repo with Main Branch
- Quick stats

---

## Step 10: Initial Commit

```bash
git -C [repo-path] add -A
git -C [repo-path] commit -m "$(cat <<'EOF'
[init] Bootstrap business repo with Main Branch structure

- Created reference/core/ (offer, audience, voice)
- Created reference/proof/ (testimonials, angles)
- Created reference/domain/ ([domain-type] specific)
- Drafted CLAUDE.md and README.md

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

---

## Step 11: Report Gaps

| File | Status |
|------|--------|
| core/soul.md | ✅ Complete / ⚠️ Missing [X] |
| core/offer.md | ✅ Complete / ⚠️ Missing [X] |
| core/audience.md | ✅ Complete / ⚠️ Missing [X] |
| core/voice.md | ✅ Complete / ⚠️ Missing [X] |
| proof/testimonials.md | ✅ Has content / ❌ Empty |
| proof/angles/ | ✅ [N] angles / ⚠️ None yet |
| domain/ | ✅ Populated / ⚠️ Needs [X] |

Ask user for missing pieces or note for later.

---

## After Setup: What's Next

Once setup is complete, tell the user:

> "Your business repo is ready! Here's what to do next:
>
> **Daily workflow:**
> ```
> cd [your-business-repo]
> claude
> /start
> ```
>
> **Key skills to try:**
> - `/think` — Research topics, make decisions, update reference
> - `/ads` — Generate image ads, video scripts, or review for compliance
> - `/vsl` — Write video sales letters (Skool or B2B)
> - `/organic` — Create social content aligned to your content pillars
> - `/help` — Get answers anytime you're stuck
>
> **The core loop:** Use `/think` regularly. Research → Decide → Codify. This is how your reference files get smarter over time."

**If whisper was missing during setup:**

> "One more thing: To transcribe your own videos and voice memos, install whisper-cpp:
> ```bash
> brew install whisper-cpp ffmpeg
> mkdir -p ~/.whisper
> curl -o ~/.whisper/ggml-base.en.bin -L \
>   'https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin'
> ```
> Then `/think` can mine your recordings directly."

---

## Migration: Single-Offer to Multi-Offer

When an existing user wants to add another offer (says "I want to add another offer", "I have a second product", or similar), follow the migration guide.

See **[references/migration-multi-offer.md](references/migration-multi-offer.md)** for the complete migration flow.

---

## Git Workflow

Format: `[type] Brief description` with Co-Authored-By line. Types: `[init]`, `[add]`, `[update]`, `[fix]`, `[refactor]`, `[docs]`. See `references/git-workflow.md` for full guide.

---

## Recovering from Compaction

If conversation compacts mid-setup:

**For the user:** Type `/setup` again and describe where you were:
- "We're in the middle of gathering context for my Skool community"
- "I was giving you screenshots, you hadn't created files yet"
- "You created the folder structure but we haven't sorted content"

**For Claude:** When resuming:
1. Check plugin config: `cat ~/.config/main-branch/config.yaml`
2. Check if business repo exists (look for `reference/core/`)
3. If exists, check which files are populated vs empty
4. Resume from the appropriate step based on what's done
5. Confirm with user: "I see [business-name] with [X] files. Looks like we're at step [N]. Continue?"

---

## References

- **Context Gathering:** `references/context-gathering.md`
- **Templates:** `references/templates.md`
- **CLAUDE.md Guide:** `references/claude-md-guide.md`
- **Git Workflow:** `references/git-workflow.md`
- **Repo Scaffolding:** `references/repo-scaffolding.md`
- **Multi-Offer Migration:** `references/migration-multi-offer.md`
