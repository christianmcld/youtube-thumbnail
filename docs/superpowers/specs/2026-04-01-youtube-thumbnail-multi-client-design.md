# YouTube Thumbnail Generator — Multi-Client Architecture Redesign

**Date:** 2026-04-01
**Author:** Christian McLeod + Claude
**Status:** Design approved, pending implementation

---

## Problem

The YouTube thumbnail generator skill exists as a single-client tool that gets manually copied per client. The core engine (SKILL.md, scripts, psychology framework) is duplicated across 3+ locations with no shared upstream. Paths are hardcoded to `.claude/skills/youtube-thumbnail/`. There's no onboarding flow, no multi-client support, and no way to distribute the skill to other people.

## Goal

Refactor into a distributable, multi-client skill that:

1. Lives in one place (GitHub repo) as the single source of truth
2. Supports multiple clients from one install — each with their own brand style, tone, audience profile, and headshots
3. Includes an onboarding flow that either reads existing client docs or walks the user through a questionnaire
4. Generates small, thumbnail-specific summary files per client so the engine has focused context
5. Works both as a standalone repo and as a Claude Code skill
6. Ships with attribution to Christian McLeod

## Non-Goals

- Changing the core generation engine (psychology framework, 4-concept strategy, Gemini generation, quality checklist, iteration flow)
- Building a web UI or API wrapper
- Automating YouTube uploads or publishing

---

## Architecture

### Single engine, pluggable client configs

The skill has one engine (SKILL.md + scripts) and N client configurations. Each client config is a folder containing 3 thumbnail-specific summary files, headshots, and a small config.json. The engine reads from the active client's folder on every run.

### Folder Structure

```
youtube-thumbnail/
├── SKILL.md                  # The engine — psychology, process, prompts, onboarding
├── CLAUDE.md.example         # Example project-level CLAUDE.md
├── README.md                 # Install instructions, quick start, attribution
├── .env.example              # GEMINI_API_KEY, SCRAPECREATORS_API_KEY
├── .env                      # (gitignored) user's actual keys
├── .gitignore
├── pyproject.toml            # Dependencies: google-genai, pillow, pillow-avif-plugin
├── scripts/
│   ├── generate_thumbnail.py
│   ├── combine_thumbnails.py
│   └── search_examples.py
├── clients/
│   ├── .gitkeep
│   └── {client-slug}/           # One folder per client
│       ├── config.json          # Channel name, URL, source folder path (optional)
│       ├── thumbnail-style.md   # Visual identity — colors, composition, brand rules
│       ├── thumbnail-audience.md # Who clicks — desire loops, pain points, triggers
│       ├── thumbnail-voice.md   # How overlay text should sound — tone, vocabulary
│       ├── headshots/
│       │   └── headshot1.jpg
│       └── workspace/           # Per-client output
│           └── {YYYY-MM-DD}/
│               └── thumbnails/
│                   └── {video-slug}/
│                       ├── a.png, b.png, c.png, d.png
│                       └── comparison.png
└── workspace/                   # Shared workspace
    ├── examples/                # Downloaded competitor thumbnails (topic-specific)
    └── refs/                    # Downloaded logos, icons, screenshots (topic-specific)
```

### What ships in the repo

- SKILL.md (engine + onboarding flow + attribution)
- README.md (install instructions, quick start, both install methods)
- scripts/ (3 Python scripts)
- .env.example
- CLAUDE.md.example
- clients/ with .gitkeep only
- .gitignore
- pyproject.toml

### What does NOT ship

- .env with real API keys
- Headshot photos
- Workspace output
- Filled-in client folders

### .gitignore

```
.env
.venv/
clients/*/headshots/*
!clients/*/headshots/README.md
clients/*/workspace/
workspace/examples/
workspace/refs/
```

---

## Onboarding Flow

### First run detection

The skill checks if `clients/` has any subfolders with a `config.json`. If none exist, onboarding triggers automatically. Users can also trigger it explicitly by saying "add a new client" or "set up a new channel."

### Onboarding conversation

```
Step 1: "What's the client or channel name?"
  → Creates folder slug (e.g., "Kevin — Fountain Pen Revolution" → kevin-fpr/)

Step 2: "What's the YouTube channel URL?" (optional)
  → Saved to config.json

Step 3: "Do you have an existing folder with brand docs, tone of voice,
         audience profiles, or other reference material for this client?"

  → YES path:
    - "What's the folder path?"
    - Skill scans recursively for .md files
    - Reads each file, identifies content relevant to thumbnail generation
    - Generates 3 summary files:
      • thumbnail-style.md  — visual identity, colors, composition, person style,
        background rules, text treatment, what works/what to avoid
      • thumbnail-audience.md — who the audience is, what they search for,
        desire loops, pain points, what triggers clicks
      • thumbnail-voice.md — how 3-5 word overlay text should sound,
        vocabulary, tone, words to use and avoid
    - Shows user a summary of what was extracted and from which source files
    - "Does this look right, or should I adjust anything?"

  → NO path:
    - Short questionnaire to build the same 3 files:
      a. "Describe the channel's visual style — what colors, mood, and energy
          should thumbnails have? Dark and moody? Bright and clean? Who is the
          person on camera and how should they come across?"
      b. "Who's the audience? What are they searching for, what pain points
          do they have, and what makes them click on a video?"
      c. "How should short text on thumbnails sound? Hype and bold? Understated
          and specific? Funny? Technical? Give me a few example phrases that
          feel right for this channel."
    - Generates the 3 summary files from answers

Step 4: "Drop your headshot photos into clients/{slug}/headshots/ —
         I need at least one clear, well-lit photo."
  → Skill confirms headshots are present before proceeding

Step 5: config.json written. Setup complete. Ready to generate.
```

### config.json schema

```json
{
  "name": "Kevin Thiemann — Fountain Pen Revolution",
  "slug": "kevin-fpr",
  "channel_url": "https://youtube.com/@FountainPenRevolution",
  "source_folder": "/path/to/existing/client/folder/or/null",
  "created": "2026-04-01"
}
```

### Re-scanning

If source docs change, the user says "rescan {client name}" and the skill re-reads the source folder and regenerates the 3 summary files. Previous versions are overwritten.

### Every subsequent run

- One client → auto-selected, straight to "What's the video topic?"
- Multiple clients → "Who is this thumbnail for?" → list → select → topic

---

## Generation Flow Changes

### What changes

1. **Path resolution** — All paths become relative to the skill root. No more hardcoded `.claude/skills/youtube-thumbnail/` references. Scripts are at `./scripts/`, client assets at `./clients/{client}/`.

2. **Context injection** — Before crafting the 4 concept prompts, the skill reads the active client's 3 summary files and uses them to inform:
   - Color palette and composition choices (from thumbnail-style.md)
   - Desire loop construction (from thumbnail-audience.md)
   - Overlay text word choices (from thumbnail-voice.md)

3. **`--style` flag on generate_thumbnail.py** — The script currently looks for `brand-style.md` adjacent to the scripts folder. This changes to accept a `--style` argument pointing to the client's `thumbnail-style.md`. If omitted, no style guide is appended (for users who want raw control).

4. **Output routing** — Thumbnails save to the client's workspace folder: `./clients/{client}/workspace/{date}/thumbnails/{slug}/`

5. **Headshot path** — Read from `./clients/{client}/headshots/`

### Example generation command (updated)

```bash
python3 ./scripts/generate_thumbnail.py \
  --headshot "./clients/kevin-fpr/headshots/headshot1.jpg" \
  --style "./clients/kevin-fpr/thumbnail-style.md" \
  --reference "workspace/refs/logo.png" \
  --examples "workspace/examples/topic-1.jpg" \
  --prompt "{concept A prompt}" \
  --output "./clients/kevin-fpr/workspace/2026-04-01/thumbnails/video-slug/a.png"
```

### What does NOT change

- The 3-Step Viewer Psychology Flow
- Thumbnail + Title Relationship rules
- Desire Loop Framework
- The 7 Visual Stun Gun Elements
- 3 Composition Types
- Graphic Element Selection criteria
- 4-concept variation strategy (varying across desire loop angle, visual focus, text, colors, emotion, layout)
- Prompt template structure
- Step 1b competitor thumbnail search
- Step 2b reference image gathering
- Quality checklist (technical, psychology flow, strategic)
- Comparison grid generation
- Iteration flow (pick direction → refine → v2, v3, etc.)
- Troubleshooting table

---

## Script Changes

### generate_thumbnail.py

**One change:** Replace the hardcoded `brand-style.md` lookup with a `--style` CLI argument.

Current behavior (lines 147-154):
```python
if not args.no_style:
    style_path = Path(__file__).resolve().parent.parent / "brand-style.md"
    if style_path.exists():
        style_text = style_path.read_text().strip()
        prompt += "\n\nBRAND STYLE GUIDE (follow these rules):\n" + style_text
```

New behavior:
```python
if not args.no_style and args.style:
    style_path = Path(args.style)
    if style_path.exists():
        style_text = style_path.read_text().strip()
        prompt += "\n\nBRAND STYLE GUIDE (follow these rules):\n" + style_text
```

Add `--style` to argparse:
```python
parser.add_argument(
    "--style", default=None,
    help="Path to client brand style guide (thumbnail-style.md)"
)
```

The `--no-style` flag still works as an override to skip style injection entirely.

### combine_thumbnails.py

No changes.

### search_examples.py

No changes.

### .env loading

The `load_dotenv()` function in generate_thumbnail.py and search_examples.py currently looks 3 parents up for `.env`. This needs to also check the skill root (which may be at different depths depending on how the script is invoked). Change to check: script's parent chain up to 4 levels, then cwd. This is a minor robustness fix, not a behavior change.

---

## Distribution

### Two install methods

**Standalone (recommended for most users):**
```bash
git clone https://github.com/{owner}/youtube-thumbnail.git
cd youtube-thumbnail
cp .env.example .env
# Edit .env with your API keys
# Run the skill — onboarding will guide you through client setup
```

**Claude Code skill:**
```bash
# Option 1: Symlink
ln -s /path/to/youtube-thumbnail ~/.claude/skills/youtube-thumbnail

# Option 2: Copy
cp -r /path/to/youtube-thumbnail ~/.claude/skills/youtube-thumbnail
```

When installed as a Claude Code skill, invoke with `/youtube-thumbnail`.

### README.md contents

- What it does (1-2 sentences)
- Prerequisites (Gemini API key, optional ScrapeCreators API key)
- Install instructions (both methods)
- Quick start (clone → .env → run → onboarding walks you through the rest)
- Attribution
- License

---

## Attribution

Present in SKILL.md header and README.md:

```
Built by Christian McLeod
instagram.com/christianmcld
commandshiftai.com
```

---

## Migration Path (for Christian's existing setup)

After implementation, Christian's existing client instances (FPR, HIVIZ) migrate to the new structure:

1. Install the updated skill once (likely at the CMNDSHFT source location or as a Claude Code skill)
2. Run onboarding for Kevin → point to existing FPR client folder → skill generates the 3 summary files
3. Run onboarding for Christian/HIVIZ → point to existing HIVIZ client folder → same
4. Copy headshots from old locations into new `clients/{slug}/headshots/`
5. Old duplicated instances (storyos-thumbnail-generator, fpr-thumbnail-generator, hiviz thumbnail-generator) can be archived/deleted

---

## Summary of All Changes

| Component | Change | Scope |
|-----------|--------|-------|
| SKILL.md | Add onboarding flow, relative paths, client selection, attribution | Moderate — new sections added, path references updated |
| generate_thumbnail.py | Add `--style` flag, update .env loading | Minimal — ~10 lines changed |
| combine_thumbnails.py | None | None |
| search_examples.py | Update .env loading | Minimal — 2 lines |
| README.md | New file | New |
| .gitignore | New file | New |
| pyproject.toml | Already exists, may need description update | Minimal |
| clients/ folder structure | New convention | New |
| Core engine (psychology, prompts, quality checklist) | None | None |
