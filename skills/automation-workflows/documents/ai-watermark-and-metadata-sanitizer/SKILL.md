---
name: ai-watermark-and-metadata-sanitizer
description: Strips hidden Unicode zero-width watermarks, AI provenance markers (C2PA), and sensitive EXIF/XMP metadata from user-owned text, Markdown, PDF, DOCX, and image files before publishing. Use when cleaning invisible character artifacts or metadata privacy leaks from files you own.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# AI Watermark and Metadata Sanitizer

Inspects and cleans invisible Unicode characters (zero-width spaces, soft hyphens, homoglyph spaces), AI provenance tags (C2PA Content Credentials), and EXIF/XMP/document metadata from **user-owned** files so drafts, prompts, and exports publish cleanly without hidden tracking markers or privacy leaks.

## When to use

- Removing invisible zero-width Unicode watermarks (`U+200B`, `U+200C`, `U+200D`, `U+FEFF`, narrow non-breaking spaces) from Markdown, plain text, or DOCX drafts you authored.
- Stripping GPS EXIF coordinates, camera serials, author names, and C2PA provenance metadata from user-owned images, PDFs, and office documents prior to public release.
- Auditing whether a file contains hidden non-printing Unicode markers or embedded metadata blocks before sharing.

Do not use this skill to strip copyright notices, visible brand/stock-photo watermarks, or ownership attribution from third-party copyrighted media.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Target file(s) or folder | yes | `.txt`, `.md`, `.docx`, `.pdf`, `.png`, `.jpg`, `.webp` owned by the user |
| Cleanup scope | no | `unicode-only`, `metadata-only`, or `full` (default) |
| Output path | no | Clean output directory or in-place overwrite with backup copy |

## Workflow

### 1. Confirm ownership and create a backup

Verify the user owns or has full rights to modify the target files, and write cleaned outputs to a new file or preserve an original backup unless in-place editing is explicitly requested.

### 2. Audit invisible Unicode & provenance markers

- **Text / Markdown / Code:** Scan for zero-width joiners/spaces (`\u200B-\u200D`, `\uFEFF`, `\u2060`, `\u00AD`), unusual space variants (`\u202F`, `\u00A0` where unintended), and directional overrides (`\u202A-\u202E`). Report exact line numbers and character counts before cleaning.
- **Images & Documents:** Inspect embedded EXIF, XMP, IPTC, PDF Info/XMP streams, and C2PA manifests (e.g., via `exiftool`, `qpdf`, or the `guillaumemeyer/watermarks-remover` service) to inventory GPS coordinates, device IDs, author fields, and revision history.

### 3. Clean deterministically without corrupting content

- Normalize whitespace and strip unintended zero-width markers from text while preserving valid emoji ZWJ sequences or intentional formatting characters.
- Re-encode or strip metadata blocks (`exiftool -all=`, safe PNG/JPEG chunk copy, or PDF metadata sanitization) while keeping visual fidelity intact.

### 4. Re-verify the cleaned output

Re-scan the output files to confirm zero residual hidden Unicode characters or unintended EXIF/XMP tags remain, and verify the cleaned document or image still opens and renders properly.

## Rules

- Never remove visible copyright watermarks, stock-agency overlays, or third-party attribution from media you do not own.
- Preserve intentional emoji ZWJ sequences (`\u200D` inside emoji clusters) and required UTF-8 formatting when cleaning text.
- Always back up or write to a separate output file first so formatting is never destructively lost.
- Do not fabricate clean status—re-scan the output and report exact removed marker counts.

## Output format

```markdown
# Sanitization Report

- **Target:** `<path>`
- **Markers Found:** `<zero-width chars count, EXIF/XMP/C2PA fields>`
- **Cleaned Output:** `<output path>`
- **Verification:** `<re-scan result confirming 0 remaining hidden markers>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Request involves removing third-party copyright watermarks | Refuse and explain scope is limited to user-owned metadata/invisible character cleanup |
| File format unsupported or encrypted PDF | Report the unsupported/locked file and skip without modifying |
| Binary tool (`exiftool` / companion service) unavailable | Perform Unicode audit via script/Python and mark binary metadata step `BLOCKED` |

## Examples

**Input:** `Clean invisible Unicode characters and EXIF GPS metadata from ./drafts/post.md and ./drafts/hero.png.`

**Output:** Detects 14 `U+200B` zero-width spaces in `post.md` and GPS/Author XMP tags in `hero.png`, writes cleaned copies to `./drafts/clean/`, and verifies zero remaining invisible markers or EXIF tags on re-scan.
