# Contributing to copywriting-vault

Thank you for your interest in contributing to the most comprehensive open-source copywriting resource for AI agents and humans. This guide explains how to add content effectively.

## How to Contribute

### Adding New Frameworks

1. Determine which file in `01-frameworks/` your framework belongs to:
   - `core-frameworks.md` — Widely known, essential frameworks (AIDA, PAS, etc.)
   - `extended-frameworks.md` — Advanced or niche frameworks
   - `headline-formulas.md` — Headline-specific formulas
   - `email-frameworks.md` — Email copywriting frameworks
   - `persuasion-psychology.md` — Psychology and persuasion techniques

2. Use this format for each framework:

```markdown
### Framework Name (ACRONYM)

**Author/Origin:** [Name, year if known]

**Components:**
1. **Step One** — Description of what to do
2. **Step Two** — Description of what to do
3. **Step Three** — Description of what to do

**Best used for:** [type of copy — ads, emails, sales pages, etc.]

**Example:**
> [Brief example of the framework in action]
```

3. Update the framework count in `01-frameworks/README.md`

### Adding New Swipe Files

1. Choose the appropriate file in `02-swipe-files/`:
   - `headlines/` — Headline examples and templates
   - `ads/` — Print, digital, and platform-specific ads
   - `sales-pages.md` — Sales page examples
   - `email-sequences.md` — Email examples
   - `landing-pages.md` — Landing page examples
   - `direct-mail.md` — Direct mail pieces
   - `vsls-video-sales.md` — Video sales letters
   - `microcopy-ux.md` — UI/UX copy

2. For each swipe file entry, include:
   - The copy itself (or a link if copyrighted)
   - Who wrote it and when
   - Why it works (brief analysis)
   - Source/attribution

### Adding Master Profiles

Add to the appropriate file in `03-masters/` or create a new one for a copywriter not yet covered. Follow the existing format:
- Brief biography
- Major works with links
- Key principles (numbered list)
- Notable quotes
- Links to free archives
- Framework cross-references

### Adding Resources

Add to the appropriate file in `07-resources/`:
- `books.md` — Include title, author, year, description, and where to find
- `blogs-newsletters.md` — Include name, author, URL, and what makes it valuable
- `tools.md` — Include name, URL, free/paid status, and description
- `courses.md` — Include name, instructor, URL, free/paid, and what it covers
- `podcasts.md` — Include name, host, URL, and description

### Contributing PT-BR Content

Brazilian Portuguese content is especially welcome. Add to `06-source-repos/` for raw content or create curated files in the appropriate sections. We welcome:
- Copywriting guides in Portuguese
- PT-BR swipe files and examples
- Translations of key frameworks
- Brazilian copywriter profiles
- PT-BR email marketing resources

## Markdown Style Guide

- Use `#` for H1 (one per file — the title)
- Use `##` for H2 (main sections)
- Use `###` for H3 (subsections)
- Never skip heading levels (H1 → H3 without H2)
- Use tables for structured data
- Use blockquotes (`>`) for quotes and examples
- Use bold (`**text**`) for emphasis, not ALL CAPS
- Include a blank line between sections
- End files with a single newline
- Keep line lengths reasonable (no hard wrap required)

## Attribution Requirements

**Always attribute content to its original source.** This is critical.

- When copying frameworks, cite the original author and source
- When referencing swipe files, link to the original site
- When including repository content, link to the original GitHub repo
- When quoting copywriters, attribute the quote

Format: `— [Author Name](URL)` or `Source: [Repository Name](URL)`

## File Template

```markdown
# Title

> Brief description of what this file contains.

## Overview

[2-3 paragraphs explaining the content, its value, and how to use it]

## [Main Content Sections]

[Organized content with proper formatting]

## Sources

- [Source 1](URL)
- [Source 2](URL)

---

*Part of [copywriting-vault](https://github.com/YOUR_USERNAME/copywriting-vault)*
```

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`git checkout -b add-new-framework`)
3. Make your changes following the style guide above
4. Ensure all links work
5. Update relevant README.md files with new content counts
6. Submit a pull request with a clear description

## What We're Looking For

High-priority contributions:
- New copywriting frameworks not yet in our collection
- Analysis of classic ads and sales letters
- PT-BR content (severely underrepresented)
- Corrections to existing content
- New Claude Code skills for copywriting
- HuggingFace datasets for copywriting
- Industry-specific email playbooks

## Code of Conduct

- Be respectful and constructive
- Attribute all content properly
- Do not add copyrighted content without permission
- Focus on quality over quantity
- Help maintain the vault as a valuable resource for the community
