# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** (an "awesome list" of AI products in Chinese). It contains only Markdown files and images — no application code, no build system, no runtime dependencies.

### Repository structure

- `README.md` — Main catalog of AI products organized by category
- `Prompt.md` — Prompt engineering templates and resources
- `AI NEWS.md` — AI industry news, articles, and reports
- `img/` — Images used in the markdown files

### Linting

```bash
markdownlint "README.md" "Prompt.md" "AI NEWS.md"
```

Note: The existing markdown files have many style warnings (line length, table alignment, multiple H1 headings). These are pre-existing and expected for a curated-list repo with Chinese content.

### Local preview

```bash
grip 0.0.0.0:6419
```

This starts a GitHub-style markdown preview server at `http://localhost:6419/`. You can view individual files at paths like `/Prompt.md` or `/AI%20NEWS.md`. Requires the Python `grip` package.
