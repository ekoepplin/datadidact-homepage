# AGENTS.md
## Style
- Read both guides before writing or editing any post or cover:
  - `docs/style-guide.md`: cover images (reference covers + SVG template) and general writing rules.
  - `docs/de-ai-voice.md`: language editing pass (AI tells, editing order) — required before a draft stops being a draft.

## New Blog Post Workflow
- If user says “new blog post” without topic/title: ask for topic/title first.
- Pick branch name: short slug from topic/title.
- Scaffold file: `src/content/blog/<year>/<slug>.md`.
- Frontmatter: only set `title` from user input; keep required placeholders minimal (`description: "TBD"`, `draft: true`, `pubDatetime: <today>`).
- No body content; no invented outline.
- Open editor: `code <new-post-path>`.
