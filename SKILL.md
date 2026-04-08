---
name: feishu-md-docx
description: Create a single Feishu/Lark Docx document from a Markdown file while preserving block order (batched sequential appends) and basic formatting (H1-H3, paragraphs, bullet/ordered lists, blockquotes, bold/italic/inline code). Use when you need to write/upload Markdown into Feishu Docx without乱序 and without losing formatting.
---

# Feishu Markdown → Docx

Use the bundled script to create one Docx document from a Markdown file with stable ordering.

## Files

- Script: `scripts/feishu-md-docx.js`
- Formatting reference: `references/format-support.md`
- Env template: `assets/env.example`

## Quick use

1) Set env vars (recommended: copy `assets/env.example` → `.env` where you run it)

- Required: `FEISHU_APP_ID`, `FEISHU_APP_SECRET`
- Optional: `FEISHU_DOCX_BASE_URL` to print a clickable URL

2) Run

```bash
node scripts/feishu-md-docx.js "你的文档标题" ./article.md
```

Optional: grant edit permission to a specific user open_id:

```bash
node scripts/feishu-md-docx.js "你的文档标题" ./article.md ou_xxx
```

## Output

The script prints JSON:

- `document_id`
- `url` (null unless `FEISHU_DOCX_BASE_URL` is set)
- `blocks`
- `ok` (whether all batches appended successfully)
- `permission_granted` (null if not requested)

## Notes

- Order stability comes from batching (`FEISHU_DOCX_BATCH_SIZE`, default 45) and appending sequentially.
- Token is cached locally (override with `FEISHU_TOKEN_CACHE`).
