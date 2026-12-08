# 📝 Markdown Preview

A live Markdown previewer for a safe subset of Markdown — raw HTML is always escaped, never executed.

## What it does

Markdown Preview renders Markdown as you type, side by side: your source
on the left, the rendered result on the right, updated on every
keystroke. It is deliberately built around a **safe subset** of Markdown
rather than a full parser: raw HTML in the source is escaped and shown as
plain text, links are restricted to safe URL schemes, and fenced code
blocks are pulled out before parsing so their contents are never
interpreted as Markdown.

That makes it a good fit for previewing READMEs, notes, documentation
drafts, and comments — including Markdown written by other people — with
no risk of a pasted `<script>` tag or a `javascript:` link doing anything
but sitting there as visible text.

## Features

**Supported Markdown:**

- Headings (`#` through `######`)
- **Bold** (`**text**` or `__text__`) and *italic* (`*text*`)
- `Inline code` and fenced code blocks (with an optional language label
  on the fence, which is ignored)
- Links — `[text](url)`
- Unordered lists (`-`, `*`, or `+`) and ordered lists (`1.` or `1)`)
- Blockquotes (`>`)
- Horizontal rules (`---`, `***`, `___`)
- Paragraphs

**Safety behavior:**

- All raw HTML is HTML-escaped before rendering — tags display as text.
- Link URLs are allow-listed: only `http:`, `https:`, `mailto:`, `#`
  anchors, and `/` paths are kept. Anything else (including
  `javascript:`) is replaced with `#`.
- Links open in a new tab with `rel="noopener noreferrer"`.
- Code spans and code blocks are escaped too — code that looks like HTML
  stays code.
- Styled preview pane with readable typography for headings, code,
  quotes, and lists, on a layout that stacks vertically on narrow
  screens.

## How to use

1. Type or paste Markdown into the left pane. The page opens with a
   sample document so you can see the rendering immediately.
2. Watch the right pane update live as you type.
3. Click **Clear** to empty the editor and start from a blank page.
4. Try pasting raw HTML — it renders as literal text, which is the
   point.

## Example

Input:

```markdown
# Release notes

This build adds **bulk generation** and a *safer* parser.

- Escapes raw HTML
- Blocks `javascript:` links

> Try pasting a <script> tag here — it just shows as text.

[Author's GitHub](https://github.com/SensiCode99)
```

Output: a rendered "Release notes" heading, a paragraph with **bulk
generation** in bold and *safer* in italic, a two-item bullet list with
`javascript:` shown as inline code, the blockquote rendered as a quote
with the `<script>` tag visible as plain text (not executed), and a
working link to the author's GitHub.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/markdown-preview/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers, and notably **no Markdown
library**: the parser is hand-rolled. Fenced code blocks are extracted
first and restored afterward, inline code is placeholder-protected while
the rest of the line is processed, and every byte of user input passes
through an HTML escaper before it can reach the page.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
