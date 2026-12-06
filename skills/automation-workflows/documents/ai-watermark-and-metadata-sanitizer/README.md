# ai-watermark-and-metadata-sanitizer

## What it does

Audits and strips invisible zero-width Unicode markers, AI provenance blocks (C2PA), and identifying EXIF/XMP metadata from user-owned text, Markdown, PDF, DOCX, and image files before publication.

## Why it exists

AI-assisted drafts and camera/design exports often carry invisible zero-width characters (which break parsers, diffs, and copy-paste) or sensitive metadata like GPS coordinates, device IDs, and local usernames. Deterministic cleaning protects privacy and keeps published assets clean.

## When to use

- Cleaning invisible Unicode artifacts (`U+200B`, `U+202F`, BOMs) from Markdown, docs, or code drafts.
- Stripping EXIF/XMP/C2PA metadata from images or documents you own prior to sharing.

## When not to use

- Removing visible copyright watermarks, stock-photo marks, or attribution from third-party content.

## Requirements

- Target files owned by the user.
- Python/Node text inspection and optional metadata tools (`exiftool`, `qpdf`, or local `watermarks-remover` service).

## How to use

1. Point the agent at your draft documents or exported images.
2. Specify whether to clean Unicode markers, metadata, or both.
3. Review the audit counts and verify the cleaned output copies.

## Example

```text
Use ai-watermark-and-metadata-sanitizer on ./blog-assets/ to remove invisible Unicode chars and EXIF tags.
```

## Limitations

- Stripping all metadata can remove ICC color profiles unless specifically preserved (`-icc_profile`).
- Statistical text-watermark paraphrasing is out of scope; this skill targets deterministic invisible characters and file metadata.

## Source and attribution

Originally authored for Community List inspired by the MIT-licensed `watermarks-remover` (`https://github.com/guillaumemeyer/watermarks-remover`). No third-party code or copyrighted material is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).
