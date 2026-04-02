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
