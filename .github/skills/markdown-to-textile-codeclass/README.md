# markdown-to-textile-codeclass

[日本語版 README](README.ja.md)

This skill converts Japanese technical Markdown to Textile with explicit code class tags.

## Location

- Skill file: `SKILL.md`
- Full path: `.github/skills/markdown-to-textile-codeclass/SKILL.md`

## When To Use

- You want Markdown converted to Textile.
- Your renderer requires `<pre><code class="...">` for syntax highlighting.
- You want class names such as `javascript`, `shell`, or custom names.

## What It Converts

- Headings (`#`, `##`, `###`) to Textile headings (`h1.`, `h2.`, `h3.`)
- Inline code (backticks) to Textile inline code (`@...@`)
- Markdown links to Textile links
- Ordered and unordered lists to Textile list markers
- Fenced code blocks to HTML code tags:

```html
<pre><code class="CLASS">
...</code></pre>
```

## Class Name Rules

1. If the user specifies class names, use them exactly.
2. Otherwise infer from fence language hints.
3. If ambiguous, use defaults:

- `js` -> `javascript`
- `sh` / `bash` -> `shell`

## Example Prompt

- "textileに変換して"
- "Convert this markdown to textile and use javascript for js fences"

## Validation Checklist

- No triple-backtick fences remain
- Every `<pre><code ...>` has a matching `</code></pre>`
- All inline backticks are converted to `@...@`
