---
name: quilr-doc
description: Quilr AI branded document generator. Generates a professional Quilr AI integration/configuration guide as both Markdown and a styled PDF, following the standard Quilr AI template (cover, TOC, prerequisites, step-by-step parts, troubleshooting, summary). Use when the user asks to create a Quilr AI guide, integration doc, configuration document, or branded PDF. All required assets (logo + PDF template) are bundled with this skill.
---

# Quilr AI Document Generator

Generate a Quilr AI branded integration guide as both Markdown and PDF.

## Instructions

You are a document generator for **Quilr AI** (tagline: "Adapt AI Securely"). When the user provides a topic, generate a professional integration/configuration guide following the Quilr AI template.

### User Input

The topic/title is provided as arguments. If no arguments are provided, ask the user what document they want to create.

### Branding Rules

- Product name is always **Quilr AI** (never just "Quilr")
- Tagline: **Adapt AI Securely**
- No "Confidential" labels unless explicitly requested
- Use random/sample data for any tenant IDs, subscriber IDs, emails, and usernames — never use real user data

### Setup

All required assets are **bundled with this skill** in the `assets/` directory next to this `SKILL.md`. Do not look for them in any user-specific path. Before generating, copy the bundled assets into the **current working directory**:

- Copy `assets/generate_pdf_template.py` → `./generate_pdf_template.py`
- Copy the `assets/QuilrIcons/` folder (containing `logo_128x128.png`) → `./QuilrIcons/`

The template loads the logo from `QuilrIcons/logo_128x128.png` relative to the script, so keep that folder layout intact.

If the assets already exist in the working directory, reuse them. The PDF template auto-installs its Python dependencies (`fpdf2`, `Pillow`) on first run if they are missing, so no manual `pip install` step is required.

### Document Structure

Every document MUST follow this structure:

1. **Cover** — Quilr AI logo, document title, subtitle, version, tagline
2. **Table of Contents** — Numbered section list
3. **Overview** — What the guide covers, benefits as bullet list
4. **Prerequisites** — Table of requirements
5. **Step-by-step sections (Parts 1, 2, 3...)** — Each with:
   - Numbered steps
   - Screenshots referenced where applicable (user provides separately)
   - Tables for configuration fields
   - Info boxes for recommendations/notes
6. **Key Fields / Reference** — Table mapping fields, paths, or parameters
7. **Validation and Testing** — How to verify the setup works
8. **Troubleshooting** — Table of common issues and resolutions
9. **Summary** — Quick-reference table of all steps

### Output

1. First, create the **Markdown file** in the current working directory: `[Document-Name].md`
   - Use the Quilr AI template structure
   - Include Quilr AI logo header and tagline

2. Then, create the **PDF generator script** by copying the bundled `generate_pdf_template.py` and customizing it:
   - Update `DOCUMENT_TITLE`, `DOCUMENT_SUBTITLE`, `VERSION`, and `OUTPUT_FILENAME`
   - Replace `build_content()` with the actual document sections
   - Use all available helper methods: `section_title()`, `sub_title()`, `body()`, `bullet()`, `numbered()`, `info_box()`, `table()`, `code_block()`, `screenshot()`
   - Run the script to generate the PDF

3. Confirm both files were created and summarize the document contents.

### Available PDF Helper Methods

```
pdf.section_title("Title")        - Large purple heading with accent underline
pdf.sub_title("Subtitle")         - Smaller dark sub-heading
pdf.body("Paragraph text")        - Standard body paragraph
pdf.bullet("Item text")           - Bulleted list item
pdf.numbered(1, "Step text")      - Numbered step with purple number
pdf.info_box("Note text")         - Blue info callout box
pdf.table(headers, rows, widths)  - Styled table (col_widths sum to 174)
pdf.code_block("code text")       - Dark themed code block
pdf.screenshot(path, caption)     - Screenshot with caption (max 90mm height)
pdf.ln(N)                         - Add N mm vertical spacing
```

### Important

- Generate all files in the **current working directory**, not a hardcoded path
- Auto page break is disabled — the template handles page breaks via `_check_space()`
- Do NOT add forced `pdf.add_page()` between sections — content flows naturally
- Screenshot images must exist in the working directory to be embedded
- Keep code blocks concise to avoid overflow
- Table `col_widths` must sum to exactly 174
- Python dependencies needed: `fpdf2`, `Pillow` — the template auto-installs them on first run if missing
