# ArtLovers Presentation Skill — Setup Guide

This guide is written for Claude Code to follow when setting up this skill on a new Mac.

## Prerequisites

- **Claude Code** installed and working
- **Node.js** (v18+) and **npm**
- **Python 3.10+** and **pip**
- **Homebrew** (recommended for installing Node/Python if missing)

## Step 1: Clone this repo

```bash
git clone git@github.com:robertwhittle/artlovers-skills.git ~/github/artlovers-skills
```

## Step 2: Install the Dependent Skills

This skill depends on three output-format skills that live in `~/.claude/.agents/skills/`. These are managed by Claude Code and should already be present if the user has them installed. Verify they exist:

```bash
ls ~/.claude/.agents/skills/pptx/SKILL.md
ls ~/.claude/.agents/skills/pdf/SKILL.md
ls ~/.claude/.agents/skills/frontend-design/SKILL.md
```

If any are missing, the user needs to install them through Claude Code's skill/agent system first.

## Step 3: Create Symlinks

Symlink the skill from this repo into the Claude Code skills directory:

```bash
# ArtLovers skills from this repo
ln -sfn ~/github/artlovers-skills/artlovers-presentation ~/.claude/skills/artlovers-presentation

# Dependent agent skills
ln -sfn ~/.claude/.agents/skills/pptx ~/.claude/skills/pptx
ln -sfn ~/.claude/.agents/skills/pdf ~/.claude/skills/pdf
ln -sfn ~/.claude/.agents/skills/frontend-design ~/.claude/skills/frontend-design
```

## Step 4: Install Runtime Dependencies

### For .pptx output (pptxgenjs)

```bash
npm install -g pptxgenjs
```

### For reading/analysing existing .pptx files

```bash
pip install "markitdown[pptx]" Pillow
```

### For PDF output

```bash
pip install pypdf reportlab
```

### For OCR on scanned PDFs (optional)

```bash
brew install tesseract
pip install pytesseract pdf2image
```

## Step 5: Verify

Run these checks to confirm everything is working:

```bash
# Node and pptxgenjs
node -e "require('pptxgenjs'); console.log('pptxgenjs OK')"

# Python PDF tools
python3 -c "import pypdf; print('pypdf OK')"

# markitdown
python3 -c "import markitdown; print('markitdown OK')"
```

## Quick Reference

| What | Where |
|------|-------|
| This repo | `~/github/artlovers-skills/` |
| Skill definition + brand guide | `artlovers-presentation/SKILL.md` |
| ArtLovers logo SVG | `artlovers-presentation/brand/logo.svg` |
| PPTX creation guide | `~/.claude/skills/pptx/SKILL.md` |
| PDF processing guide | `~/.claude/skills/pdf/SKILL.md` |
| Frontend/HTML guide | `~/.claude/skills/frontend-design/SKILL.md` |

## Usage

Once set up, trigger this skill by asking Claude Code to create an ArtLovers presentation, deck, or slides. Examples:

- "Create an ArtLovers investor deck"
- "Make an ArtLovers presentation about Q1 results"
- "Build ArtLovers slides from this data"

Claude will automatically read `SKILL.md`, apply the ArtLovers brand, and use the appropriate output skill (pptx by default).
