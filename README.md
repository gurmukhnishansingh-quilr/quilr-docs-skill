# Quilr AI Document Generator — Claude Code Skill

A self-contained, shareable [Claude Code](https://claude.com/claude-code) skill that
generates **Quilr AI** branded integration/configuration guides as both Markdown and a
styled PDF.

Everything the skill needs is bundled in this repo — there are **no machine-specific
paths**, so it works on any computer.

## What's inside

```
quilr-docs-skill/
├── SKILL.md                          # Skill definition + instructions
├── README.md                         # This file
└── assets/
    ├── generate_pdf_template.py      # Reusable Quilr-branded PDF generator
    └── QuilrIcons/
        └── logo_128x128.png          # Quilr AI logo used on the cover/header
```

## Install

Clone this repo directly into your Claude Code skills directory as `quilr-doc`:

**Windows (PowerShell):**
```powershell
git clone git@github.com:gurmukhnishansingh-quilr/quilr-docs-skill.git `
  "$env:USERPROFILE\.claude\skills\quilr-doc"
```

**macOS / Linux:**
```bash
git clone git@github.com:gurmukhnishansingh-quilr/quilr-docs-skill.git \
  ~/.claude/skills/quilr-doc
```

(Or clone into a project's `.claude/skills/quilr-doc/` to scope it to one repo.)

Then restart Claude Code (or start a new session) so it picks up the skill.

## Usage

```
/quilr-doc <document topic>
```

e.g. `/quilr-doc Splunk SIEM Integration Guide`

## Requirements

- Python 3. The PDF template **auto-installs** its dependencies (`fpdf2`, `Pillow`)
  on first run if they're missing — no manual setup needed. To install them ahead of
  time anyway:
  ```
  pip install fpdf2 Pillow
  ```

## How it works

When invoked, the skill copies `assets/generate_pdf_template.py` and `assets/QuilrIcons/`
into your current working directory, generates a Markdown draft and a customized PDF
generator script, then runs it to produce the final branded PDF — all in the working
directory.
