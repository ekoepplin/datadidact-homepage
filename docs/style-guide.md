# datadidact Style Guide

How datadidact blog posts look and read. Applies to every new post and cover.

**Reference covers**

| Post | Cover | Shows |
|---|---|---|
| Local AI for Development: You Own Everything | `public/assets/img/2026/remote-ai-dev-machine/cover-drawing.jpg` | one real object, hand + hardware |
| AI Subscriptions Meet Local Server | `public/assets/img/2026/pi-virtual-models/cover-drawing.jpg` (source: `cover-drawing.svg`) | concept diagram: several objects, dashed connections, tiny brand labels |
| Scaling Data Teams | `public/assets/img/2025/scaling-data-governance/cover-drawing.jpg` | hierarchy: one source, many receivers |
| Building a Lightweight Data Stack | `public/assets/img/2026/dwh-on-a-lake/cover-drawing.jpg` | left-to-right pipeline with dashed arrows |
| DuckLake | `public/assets/img/2026/ducklake/cover-drawing.jpg` | scene with metaphor (lake, duck, files on the lake bed) |

For a new SVG cover, start from `public/assets/img/2026/pi-virtual-models/cover-drawing.svg`:
it already has the canvas, background, pencil filters, line widths and label group.

## Cover images

**Look:** black ink line drawing on warm paper. Minimal, calm, hand-sketched.

| Rule | Value |
|---|---|
| Size | 1420 × 900 px (≈ 1.58:1), JPG ~85–90 % quality |
| Background | flat warm off-white `#FAF6ED`, no gradients, no texture |
| Lines | near-black `#1D1D1D`, ~2–2.5 px main strokes, 1–1.5 px detail; slightly wobbly, pencil/ink feel |
| Shading | sparse diagonal hatching only (cast shadows), never fills |
| Color | none. Monochrome only |
| Text | minimal. Only tiny name labels that identify a thing, set in a type close to the brand (e.g. `ANTHROPIC` spaced caps, `Microsoft`, `OpenAI`, `ZGX`, `pi` + `harness` in monospace). No sentences, captions or arrows with text. Labels stay crisp (no pencil filter) |
| Brand marks | small monochrome outline hints (provider marks in a cloud, `hp` on hardware). Pi = the coding agent's block logo (pi.dev), never the `π` glyph |
| Objects | 1–4 real, recognisable things (hardware, hands, devices). Metaphor objects allowed (brain, cloud) if drawn in the same line style |
| Composition | lots of empty space; main subject centred; connections as thin dashed lines |
| Avoid | stock-photo look, 3D renders, glow, neon, gradients, icons in boxes, long labels, arrows with text |

**Files:** `public/assets/img/<year>/<slug>/cover-drawing.jpg`. If the cover is drawn as SVG,
keep the source next to it as `cover-drawing.svg`.

**Render an SVG cover to JPG** (headless Chrome, no extra deps):

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
  --hide-scrollbars --window-size=1420,900 --screenshot=/tmp/cover.png file://$PWD/cover-drawing.svg
sips -s format jpeg -s formatOptions 88 /tmp/cover.png --out cover-drawing.jpg
```

**Prompt template for an image generator:**

> Minimalist hand-drawn black ink line illustration on a flat warm off-white background
> (#FAF6ED). Pencil-sketch line quality, slightly uneven strokes, sparse diagonal hatching for
> shadows, no color, no gradients, at most a few tiny name labels. Lots of empty space. Subject: <subject>.
> Wide format 1420×900.

## Writing

- First person, casual, honest about what didn't work ("It worked, kind of.").
- Big picture first, then the setup; explain every moving part.
- Short sentences, short sections; a plain-text diagram where it helps.
- Link runnable examples (e.g. `agentic-toolbox/examples/...`) instead of pasting long code.
- Claims must be reproduced, not assumed.
- Every post gets an editing pass against `docs/de-ai-voice.md` (AI tells, editing order,
  specificity rule) before it stops being a draft.
