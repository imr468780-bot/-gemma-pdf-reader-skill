# PDF Evidence Reader for Google AI Edge Gallery

A page-aware PDF text extraction Agent Skill for Google AI Edge Gallery.

## Import URL

After GitHub Pages is enabled, import this **skill folder URL** in Agent Skills → Skills → + → Load skill from URL:

`https://imr468780-bot.github.io/-gemma-pdf-reader-skill/`

The URL must serve `SKILL.md` at the same path with the `SKILL.md` suffix appended.

## What it does

- Opens a direct, publicly reachable HTTPS PDF URL.
- Extracts selectable text from up to 10 requested pages per call.
- Reports the total PDF page count.
- Preserves PDF page indices for evidence citations.
- Flags pages with no selectable text instead of inventing their contents.

## Important limitations

- **No OCR:** scanned/image-only pages are not readable in this version.
- **No local Mac file access:** the PDF must be reachable through a public HTTPS URL. A local path such as `/Users/...` will not work.
- Some PDF hosts block cross-origin browser requests (CORS), login-gated URLs, or downloads. Use a direct PDF link from a host that permits browser access.
- It does not guarantee that a model reads an entire book at once. Large documents must be processed in batches, and the model must cite only pages actually returned.

## Files

- `SKILL.md` — Agent Skill instructions and tool schema.
- `scripts/index.html` — JavaScript PDF.js runtime.
- `.nojekyll` — prevents GitHub Pages from transforming the Markdown file.

Community-made skill; not affiliated with Google.
