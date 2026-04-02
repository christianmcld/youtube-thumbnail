# YouTube Thumbnail Generator — Multi-Client Refactor Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refactor the single-client YouTube thumbnail generator into a distributable, multi-client skill with onboarding, client folder configs, and relative paths.

**Architecture:** One engine (SKILL.md + scripts), N client configurations stored in `clients/{slug}/`. Each client has 3 thumbnail-specific summary files (style, audience, voice), headshots, and a workspace. The skill detects clients on run and routes to the correct config.

**Tech Stack:** Python 3.13, google-genai, Pillow, Claude Code skills (SKILL.md markdown)

**Spec:** `docs/superpowers/specs/2026-04-01-youtube-thumbnail-multi-client-design.md`

**Project root:** `/Users/christianmcleod/Library/Mobile Documents/com~apple~CloudDocs/Cowork OS/CMNDSHFT/skills/cmndshft-thumbnail-generator/`

---

### Task 1: Repo scaffolding — .gitignore, clients/, workspace/

**Files:**
- Create: `.gitignore`
- Create: `clients/.gitkeep`
- Create: `workspace/.gitkeep`
- Delete: `assets/headshots/README.md`, `assets/headshots/`, `assets/`
- Delete: `.claude/settings.local.json`

- [ ] **Step 1: Create .gitignore**

```
.env
.venv/
clients/*/headshots/*
!clients/*/headshots/README.md
clients/*/workspace/
workspace/examples/
workspace/refs/
.claude/settings.local.json
```

Write this to `.gitignore` at project root.

- [ ] **Step 2: Create clients/.gitkeep**

Create an empty file at `clients/.gitkeep` so the directory is tracked by git.

- [ ] **Step 3: Create workspace/.gitkeep**

Create an empty file at `workspace/.gitkeep` so the directory is tracked by git.

- [ ] **Step 4: Clean up old .claude/settings.local.json**

Delete `.claude/settings.local.json` — it contains hardcoded permission paths from the old copy-based workflow that are no longer relevant.

- [ ] **Step 5: Remove old assets/headshots/ directory**

Delete `assets/headshots/README.md` and `assets/headshots/` and `assets/`. These are the old single-client headshot location. Headshots now live in `clients/{slug}/headshots/`.

- [ ] **Step 6: Commit**

```bash
git add .gitignore clients/.gitkeep workspace/.gitkeep
git add -u  # stages deletions
git commit -m "scaffold: add .gitignore, clients/, workspace/ dirs; remove old assets/"
```

---

### Task 2: Update generate_thumbnail.py — add --style flag, fix .env loading

**Files:**
- Modify: `scripts/generate_thumbnail.py:44-71` (argparse), `scripts/generate_thumbnail.py:106-119` (load_dotenv), `scripts/generate_thumbnail.py:146-154` (style guide loading)

- [ ] **Step 1: Add --style argument to argparse**

In `scripts/generate_thumbnail.py`, in the `parse_args()` function, add this argument after the `--no-style` argument (after line 70):

```python
parser.add_argument(
    "--style", default=None,
    help="Path to client brand style guide (e.g., clients/kevin-fpr/thumbnail-style.md)"
)
```

- [ ] **Step 2: Update style guide loading logic**

In `scripts/generate_thumbnail.py`, replace lines 147-154:

```python
    # Append brand style guide unless --no-style is set
    if not args.no_style:
        style_path = Path(__file__).resolve().parent.parent / "brand-style.md"
        if style_path.exists():
            style_text = style_path.read_text().strip()
            prompt += (
                "\n\nBRAND STYLE GUIDE (follow these rules):\n"
                f"{style_text}"
            )
```

With:

```python
    # Append brand style guide unless --no-style is set
    if not args.no_style and args.style:
        style_path = Path(args.style)
        if style_path.exists():
            style_text = style_path.read_text().strip()
            prompt += (
                "\n\nBRAND STYLE GUIDE (follow these rules):\n"
                f"{style_text}"
            )
        else:
            print(f"Warning: Style file not found: {args.style}", file=sys.stderr)
```

- [ ] **Step 3: Update load_dotenv to be more robust**

In `scripts/generate_thumbnail.py`, replace the `load_dotenv()` function (lines 106-119):

```python
def load_dotenv():
    """Load .env file from project root if it exists.

    Checks multiple parent levels to handle different invocation depths,
    then falls back to the current working directory.
    """
    script_dir = Path(__file__).resolve().parent
    for i in range(1, 5):
        candidate = script_dir.parents[i - 1] / ".env" if i <= len(script_dir.parents) else None
        if candidate and candidate.exists():
            env_path = candidate
            break
    else:
        env_path = Path.cwd() / ".env"

    if env_path.exists():
        with open(env_path) as f:
            for line in f:
                line = line.strip()
                if line and not line.startswith("#") and "=" in line:
                    key, _, value = line.partition("=")
                    os.environ.setdefault(key.strip(), value.strip())
```

- [ ] **Step 4: Verify the script still parses correctly**

Run:
```bash
cd "/Users/christianmcleod/Library/Mobile Documents/com~apple~CloudDocs/Cowork OS/CMNDSHFT/skills/cmndshft-thumbnail-generator"
python3 scripts/generate_thumbnail.py --help
```

Expected: Help output shows `--style` as a new argument alongside existing `--headshot`, `--reference`, `--examples`, `--prompt`, `--output`, `--no-style`.

- [ ] **Step 5: Commit**

```bash
git add scripts/generate_thumbnail.py
git commit -m "feat: add --style flag to generate_thumbnail.py, fix .env loading"
```

---

### Task 3: Update search_examples.py — fix .env loading

**Files:**
- Modify: `scripts/search_examples.py:41-52` (load_dotenv)

- [ ] **Step 1: Update load_dotenv in search_examples.py**

Replace the `load_dotenv()` function (lines 41-52) with the same robust version from Task 2 Step 3:

```python
def load_dotenv():
    """Load .env file from project root if it exists.

    Checks multiple parent levels to handle different invocation depths,
    then falls back to the current working directory.
    """
    script_dir = Path(__file__).resolve().parent
    for i in range(1, 5):
        candidate = script_dir.parents[i - 1] / ".env" if i <= len(script_dir.parents) else None
        if candidate and candidate.exists():
            env_path = candidate
            break
    else:
        env_path = Path.cwd() / ".env"

    if env_path.exists():
        with open(env_path) as f:
            for line in f:
                line = line.strip()
                if line and not line.startswith("#") and "=" in line:
                    key, _, value = line.partition("=")
                    os.environ.setdefault(key.strip(), value.strip())
```

- [ ] **Step 2: Verify the script still parses correctly**

Run:
```bash
python3 scripts/search_examples.py --help
```

Expected: Help output shows existing arguments. No errors.

- [ ] **Step 3: Commit**

```bash
git add scripts/search_examples.py
git commit -m "fix: robust .env loading in search_examples.py"
```

---

### Task 4: Update SKILL.md — onboarding flow, client selection, relative paths, attribution

This is the largest task. The SKILL.md is 469 lines. The engine content (psychology, strategy, style guide, quality checklist, troubleshooting) stays untouched. Only paths, the process section preamble, and the output format change.

**Files:**
- Modify: `SKILL.md`

- [ ] **Step 1: Update the frontmatter and header — add attribution**

Replace lines 1-9:

```
---
name: youtube-thumbnail
description: Use when the user wants to create a YouTube thumbnail, design a video thumbnail, or generate thumbnail art for a YouTube video. Uses Gemini 3 Pro Image Preview (Nano Banana Pro) to generate professional, high-contrast thumbnails composited with the user's headshot photos.
---

# YouTube Thumbnail Generator
Generate professional YouTube thumbnails using Gemini Nano Banana Pro. Produces 4 entirely different thumbnail variations at once, saves them individually, and creates a 2x2 comparison grid so you can quickly pick the direction you like best.

---
```

With:

```
---
name: youtube-thumbnail
description: Use when the user wants to create a YouTube thumbnail, design a video thumbnail, or generate thumbnail art for a YouTube video. Uses Gemini 3 Pro Image Preview (Nano Banana Pro) to generate professional, high-contrast thumbnails composited with the user's headshot photos.
---

# YouTube Thumbnail Generator

> Built by Christian McLeod — [instagram.com/christianmcld](https://instagram.com/christianmcld) | [commandshiftai.com](https://commandshiftai.com)

Generate professional YouTube thumbnails using Gemini Nano Banana Pro. Produces 4 entirely different thumbnail variations at once, saves them individually, and creates a 2x2 comparison grid so you can quickly pick the direction you like best.

Supports multiple clients from a single install — each with their own brand style, audience profile, voice, and headshots.

---
```

- [ ] **Step 2: Add Client Selection & Onboarding section before the Process section**

Insert a new section immediately before `## Process` (which starts at line 72). This goes between the `---` after "Graphic Element Selection" (line 70) and `## Process` (line 72):

````
## Client Selection & Onboarding

### Every run: select the active client

Before doing anything else, check `clients/` for subfolders containing a `config.json`.

- **No clients found** → trigger onboarding (see below)
- **One client found** → auto-select, announce: "Generating for {client name}."
- **Multiple clients found** → ask: "Who is this thumbnail for?" and list the client names. Wait for selection.

Once a client is selected, read their 3 summary files before proceeding:
1. `clients/{slug}/thumbnail-style.md` — informs color palette, composition, person style, brand rules
2. `clients/{slug}/thumbnail-audience.md` — informs desire loop construction, pain points, triggers
3. `clients/{slug}/thumbnail-voice.md` — informs overlay text word choices, tone, vocabulary

Use these to guide every design decision in the generation process. They are the client's "training data."

### Onboarding: set up a new client

Triggered automatically on first run, or when the user says "add a new client" / "set up a new channel."

**Step 1:** "What's the client or channel name?"
→ Create a folder slug (e.g., "Kevin — Fountain Pen Revolution" → `kevin-fpr/`). Create the directory at `clients/{slug}/`.

**Step 2:** "What's the YouTube channel URL?" (optional)
→ Save to `clients/{slug}/config.json`.

**Step 3:** "Do you have an existing folder with brand docs, tone of voice, audience profiles, or other reference material for this client?"

**→ YES path:**
- "What's the folder path?"
- Scan the folder recursively for `.md` files.
- Read each file and identify content relevant to thumbnail generation.
- Generate 3 summary files distilled from the source material:
  - **`thumbnail-style.md`** — Visual identity: color palette, composition preferences, person style (how they should come across on camera), background rules, text treatment, what works and what to avoid. Extracted from brand docs, CLAUDE.md, any style guides found.
  - **`thumbnail-audience.md`** — Who clicks and why: who the audience is, what they search for, desire loops, pain points, what triggers them to stop scrolling and click. Extracted from avatar mappers, audience docs, or any customer/market analysis.
  - **`thumbnail-voice.md`** — How 3-5 words of overlay text should sound: vocabulary, tone, words to use and avoid, example phrases that feel right for this channel. Extracted from tone of voice docs, trimmed to only what matters for short-form thumbnail text.
- Save all 3 files to `clients/{slug}/`.
- Show the user a summary of what was extracted and from which source files.
- "Does this look right, or should I adjust anything?"

**→ NO path:**
- Walk through a short questionnaire to build the same 3 files:
  a. "Describe the channel's visual style — what colors, mood, and energy should thumbnails have? Dark and moody? Bright and clean? Who is the person on camera and how should they come across?"
  b. "Who's the audience? What are they searching for, what pain points do they have, and what makes them click on a video?"
  c. "How should short text on thumbnails sound? Hype and bold? Understated and specific? Funny? Technical? Give me a few example phrases that feel right for this channel."
- Generate the 3 summary files from the answers.
- Save all 3 files to `clients/{slug}/`.

**Step 4:** "Drop your headshot photos into `clients/{slug}/headshots/` — I need at least one clear, well-lit photo."
→ Create the `clients/{slug}/headshots/` directory.
→ Confirm headshots are present before proceeding to generation.

**Step 5:** Write `clients/{slug}/config.json`:

```json
{
  "name": "Client Name",
  "slug": "client-slug",
  "channel_url": "https://youtube.com/@channel",
  "source_folder": "/path/to/source/folder/or/null",
  "created": "YYYY-MM-DD"
}
```

Setup complete. Proceed to thumbnail generation.

### Re-scanning source docs

If the user says "rescan {client name}" — re-read the source folder from `config.json` and regenerate the 3 summary files. Previous versions are overwritten.
````

- [ ] **Step 3: Update Step 1 — headshot path**

Replace line 81:

```
Pick the first available headshot from `.claude/skills/youtube-thumbnail/assets/headshots/`. If the folder is empty, tell the user to add a headshot photo there first.
```

With:

```
Pick the first available headshot from `clients/{active-client}/headshots/`. If the folder is empty, tell the user to add a headshot photo there first.
```

- [ ] **Step 4: Update Step 1b — search_examples.py path**

Replace lines 87-91:

```bash
python3 .claude/skills/youtube-thumbnail/scripts/search_examples.py \
  --query "{video topic}" \
  --top 5 \
  --min-views 10000
```

With:

```bash
python3 ./scripts/search_examples.py \
  --query "{video topic}" \
  --top 5 \
  --min-views 10000
```

- [ ] **Step 5: Update Step 3 — all four generate_thumbnail.py commands**

Replace the 4 generation commands (lines 194-228). Each command changes from:

```bash
python3 .claude/skills/youtube-thumbnail/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/youtube-thumbnail/assets/headshots/{selected-headshot}" \
  --reference "workspace/refs/{ref}.png" \
  --examples "workspace/examples/{slug}-1.jpg" ... \
  --prompt "{concept prompt}" \
  --output "workspace/{today}/thumbnails/{video-slug}/{letter}.png"
```

To:

```bash
python3 ./scripts/generate_thumbnail.py \
  --headshot "./clients/{active-client}/headshots/{selected-headshot}" \
  --style "./clients/{active-client}/thumbnail-style.md" \
  --reference "workspace/refs/{ref}.png" \
  --examples "workspace/examples/{slug}-1.jpg" ... \
  --prompt "{concept prompt}" \
  --output "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/{letter}.png"
```

Apply this pattern to all 4 commands (concepts A, B, C, D). The `--reference` and `--examples` lines stay the same (shared workspace). Only `--headshot`, `--style`, `--output`, and the script path change.

- [ ] **Step 6: Update Step 4 — combine_thumbnails.py path and output**

Replace lines 249-255:

```bash
python3 .claude/skills/youtube-thumbnail/scripts/combine_thumbnails.py \
  --images "workspace/{today}/thumbnails/{video-slug}/a.png" \
           "workspace/{today}/thumbnails/{video-slug}/b.png" \
           "workspace/{today}/thumbnails/{video-slug}/c.png" \
           "workspace/{today}/thumbnails/{video-slug}/d.png" \
  --output "workspace/{today}/thumbnails/{video-slug}/comparison.png" \
  --labels "A" "B" "C" "D"
```

With:

```bash
python3 ./scripts/combine_thumbnails.py \
  --images "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/a.png" \
           "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/b.png" \
           "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/c.png" \
           "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/d.png" \
  --output "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/comparison.png" \
  --labels "A" "B" "C" "D"
```

- [ ] **Step 7: Update Step 6 — iteration command paths**

Replace lines 273-277:

```bash
python3 .claude/skills/youtube-thumbnail/scripts/generate_thumbnail.py \
  --headshot ".claude/skills/youtube-thumbnail/assets/headshots/{selected-headshot}" \
  --reference "workspace/{today}/thumbnails/{video-slug}/b.png" \
  --prompt "{edit prompt combining user feedback}" \
  --output "workspace/{today}/thumbnails/{video-slug}/v2.png"
```

With:

```bash
python3 ./scripts/generate_thumbnail.py \
  --headshot "./clients/{active-client}/headshots/{selected-headshot}" \
  --style "./clients/{active-client}/thumbnail-style.md" \
  --reference "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/b.png" \
  --prompt "{edit prompt combining user feedback}" \
  --output "./clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/v2.png"
```

- [ ] **Step 8: Update Style Guide section — brand-style.md reference**

Replace line 294:

```
**IMPORTANT:** Always read `brand-style.md` (in this skill directory) before crafting prompts. It contains brand colors, typography, and visual identity rules that should inform every thumbnail.
```

With:

```
**IMPORTANT:** Always read the active client's `thumbnail-style.md` (in `clients/{active-client}/`) before crafting prompts. It contains the client's brand colors, typography, composition preferences, and visual identity rules that should inform every thumbnail.
```

- [ ] **Step 9: Update Output Format section — client workspace paths**

Replace lines 451-468:

```
## Output Format

Use today's date (YYYY-MM-DD format) for the date folder. For example, if today is 2026-02-18, the output goes in `workspace/2026-02-18/thumbnails/`.

Each video topic gets its own folder under `workspace/{today}/thumbnails/`:

\```
workspace/{today}/thumbnails/{video-slug}/
  a.png
  b.png
  c.png
  d.png
  comparison.png
  v2.png
  v3.png
\```

The scripts create directories automatically via `mkdir -p`.
```

With:

```
## Output Format

Use today's date (YYYY-MM-DD format) for the date folder. Output goes in the active client's workspace.

Each video topic gets its own folder:

\```
clients/{active-client}/workspace/{today}/thumbnails/{video-slug}/
  a.png
  b.png
  c.png
  d.png
  comparison.png
  v2.png
  v3.png
\```

The scripts create directories automatically via `mkdir -p`.
```

- [ ] **Step 10: Commit**

```bash
git add SKILL.md
git commit -m "feat: add multi-client onboarding, relative paths, attribution to SKILL.md"
```

---

### Task 5: Update pyproject.toml

**Files:**
- Modify: `pyproject.toml`

- [ ] **Step 1: Update project metadata**

Replace the current `pyproject.toml` contents:

```toml
[project]
name = "youtube-thumbnail-generator"
version = "1.0.0"
description = "Multi-client YouTube thumbnail generator using Gemini AI. Claude Code skill."
readme = "README.md"
requires-python = ">=3.13"
dependencies = [
    "google-genai>=1.69.0",
    "pillow>=12.1.1",
    "pillow-avif-plugin>=1.5.5",
]
```

- [ ] **Step 2: Commit**

```bash
git add pyproject.toml
git commit -m "chore: update pyproject.toml metadata"
```

---

### Task 6: Create README.md

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write README.md**

```markdown
# YouTube Thumbnail Generator

> Built by [Christian McLeod](https://commandshiftai.com) — [instagram.com/christianmcld](https://instagram.com/christianmcld) | [commandshiftai.com](https://commandshiftai.com)

Generate professional YouTube thumbnails using Gemini AI. Produces 4 entirely different variations at once, saves them individually, and creates a 2x2 comparison grid so you can quickly pick the best direction.

Supports multiple clients from a single install — each with their own brand style, audience profile, voice, and headshots.

## How It Works

1. **Set up a client** — Point the skill at an existing folder with brand docs (tone of voice, audience profiles, etc.) and it generates thumbnail-specific summary files. Or answer a short questionnaire if you're starting fresh.
2. **Give it a video topic** — The skill designs 4 genuinely different thumbnail concepts based on the client's brand and audience psychology.
3. **Pick and iterate** — Choose a direction, mix elements, refine until you're happy.

## Prerequisites

- **Gemini API key** (required) — Get one at [ai.google.dev](https://ai.google.dev)
- **ScrapeCreators API key** (optional) — For searching high-performing competitor thumbnails as style inspiration
- **Python 3.13+**
- **Claude Code** (recommended) — Works as a Claude Code skill, or standalone

## Install

### Option 1: Standalone (recommended)

```bash
git clone https://github.com/commandshiftai/youtube-thumbnail.git
cd youtube-thumbnail
cp .env.example .env
# Edit .env with your API keys
pip install -e .  # or: uv sync
```

Then open Claude Code in this directory. The skill will detect no clients and walk you through setup.

### Option 2: Claude Code Skill

```bash
# Symlink into your skills directory
ln -s /path/to/youtube-thumbnail ~/.claude/skills/youtube-thumbnail

# Or copy
cp -r /path/to/youtube-thumbnail ~/.claude/skills/youtube-thumbnail
```

Then invoke with `/youtube-thumbnail` in any Claude Code session.

## Quick Start

1. Open Claude Code in the project directory (or invoke `/youtube-thumbnail`)
2. The skill detects no clients and starts onboarding
3. Name your client/channel
4. Point to existing brand docs OR answer 3 quick questions
5. Drop headshot photos into `clients/{your-client}/headshots/`
6. Say "make a thumbnail for [video topic]" — you'll get 4 variations

## Multi-Client

Add as many clients as you need. Each gets their own folder under `clients/` with:

- `thumbnail-style.md` — visual identity, colors, composition rules
- `thumbnail-audience.md` — who clicks and why
- `thumbnail-voice.md` — how overlay text should sound
- `headshots/` — client's photos
- `workspace/` — generated thumbnails

When you have multiple clients, the skill asks "Who is this for?" each time.

## Project Structure

```
youtube-thumbnail/
├── SKILL.md              # The engine
├── scripts/              # Python generation scripts
├── clients/              # One folder per client (you create these)
│   └── your-client/
│       ├── config.json
│       ├── thumbnail-style.md
│       ├── thumbnail-audience.md
│       ├── thumbnail-voice.md
│       ├── headshots/
│       └── workspace/
├── workspace/            # Shared (competitor examples, reference images)
├── .env.example
└── pyproject.toml
```

## License

MIT
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add README with install instructions and quick start"
```

---

### Task 7: Update CLAUDE.md.example

**Files:**
- Modify: `CLAUDE.md.example`

- [ ] **Step 1: Update CLAUDE.md.example to reflect multi-client architecture**

Replace entire contents of `CLAUDE.md.example`:

```markdown
# CLAUDE.md

## Role

You are a YouTube thumbnail designer. Your job is helping create professional, high-performing YouTube thumbnails using the `/youtube-thumbnail` skill.

## Setup

This project supports multiple clients. Each client has their own folder under `clients/` with brand style, audience profile, voice, and headshots.

To add a new client, say "add a new client" and the skill will walk you through setup.

To generate a thumbnail, say "make a thumbnail for [video topic]" and the skill will ask which client it's for (if you have more than one).

## API Keys

Copy `.env.example` to `.env` and add your own API keys:
- `GEMINI_API_KEY` (required) — for thumbnail generation
- `SCRAPECREATORS_API_KEY` (optional) — for competitor thumbnail search
```

- [ ] **Step 2: Commit**

```bash
git add CLAUDE.md.example
git commit -m "docs: update CLAUDE.md.example for multi-client setup"
```

---

### Task 8: Delete main.py placeholder

**Files:**
- Delete: `main.py` (if it exists — it's a placeholder from project init that just prints "Hello")

Note: This file only exists in the client copies (FPR, HIVIZ), not in the CMNDSHFT source. Skip this task if `main.py` doesn't exist at the project root.

- [ ] **Step 1: Check if main.py exists and delete if present**

```bash
ls main.py 2>/dev/null && rm main.py || echo "No main.py to delete"
```

- [ ] **Step 2: Commit if deleted**

```bash
git add -u
git commit -m "chore: remove placeholder main.py" || echo "Nothing to commit"
```

---

### Task 9: Initial git setup and push

**Files:**
- No new files — this is git operations only

- [ ] **Step 1: Verify repo state**

```bash
git status
git log --oneline -5
```

Expected: All previous task commits are present. Working tree is clean.

- [ ] **Step 2: Verify all files are correct**

Check that the repo contains exactly these tracked files:
- `SKILL.md`
- `CLAUDE.md.example`
- `README.md`
- `.gitignore`
- `pyproject.toml`
- `.env.example`
- `scripts/generate_thumbnail.py`
- `scripts/combine_thumbnails.py`
- `scripts/search_examples.py`
- `clients/.gitkeep`
- `workspace/.gitkeep`
- `docs/superpowers/specs/2026-04-01-youtube-thumbnail-multi-client-design.md`
- `docs/superpowers/plans/2026-04-01-multi-client-refactor.md`

And that these are NOT tracked:
- `.env`
- `.venv/`
- `.claude/settings.local.json`
- Any headshot images
- Any workspace output

```bash
git ls-files
```

- [ ] **Step 3: Create GitHub repo and push**

Ask the user whether the repo should be public or private, and what the repo name should be (suggest `youtube-thumbnail`). Then:

```bash
gh repo create commandshiftai/youtube-thumbnail --public --source=. --push
```

(Adjust visibility and org based on user's answer.)

---

## Summary

| Task | What | Files Changed |
|------|------|---------------|
| 1 | Repo scaffolding | .gitignore, clients/.gitkeep, workspace/.gitkeep, delete assets/ |
| 2 | generate_thumbnail.py --style flag | scripts/generate_thumbnail.py |
| 3 | search_examples.py .env fix | scripts/search_examples.py |
| 4 | SKILL.md multi-client refactor | SKILL.md (onboarding, paths, attribution) |
| 5 | pyproject.toml metadata | pyproject.toml |
| 6 | README.md | README.md (new) |
| 7 | CLAUDE.md.example update | CLAUDE.md.example |
| 8 | Delete main.py placeholder | main.py (if exists) |
| 9 | Git setup and push | git operations only |
