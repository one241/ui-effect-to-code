# UI Effect → Code

Turn a high-fidelity UI mockup into shippable front-end code — reliably.

An agent skill that runs a five-stage pipeline: **mockup → UI Schema → asset board → transparent PNG assets → page code**, with explicit inputs, outputs and acceptance criteria at every stage.

[中文](README.md) · [Skill definition](skills/ui-effect-to-code-pipeline/SKILL.md) · [MIT](LICENSE)

![license](https://img.shields.io/badge/license-MIT-2ea44f)
![type](https://img.shields.io/badge/type-agent%20skill-1f6feb)
![docs](https://img.shields.io/badge/docs-%E4%B8%AD%20%2F%20EN-8957e5)

---

## Why this exists

"Look at this image and write the page" produces work you can only look at once: structure is welded into boilerplate, icons are guessed, and the whole thing falls apart at the next breakpoint. The hard part was never the final HTML — it is that **there is no structured intermediate artifact between a mockup and code**.

This skill splits the work into five reproducible stages with acceptance criteria. The goal is not a prettier one-shot render; it is a pipeline that can be **re-run, handed over, and regression-tested** — when an upstream mockup changes, downstream knows exactly what to update.

## Pipeline

```text
①  Mockups            high-fidelity per-page screens, one visual system
     │
②  UI Schema JSON    production-grade structure: pages / layout blocks / text nodes / states / assetRefs
     │
③  Asset board       white background, regular grid, one asset per cell (1:1 lift, never redraw)
     │
④  Transparent PNGs  vision-assisted locating + scripted batch extraction → asset_manifest.json (stable assetId)
     │
⑤  Page code         HTML / uni-app / Vue: structure follows the Schema, visuals follow the mockup
```

## The five stages

| Stage | Input | Output | Hard constraint |
| --- | --- | --- | --- |
| ① Mockups | Brand and product brief | Per-page high-fidelity screens | One visual system; finished screens, not wireframes or annotated specs |
| ② UI Schema | Accepted mockups | `ui_schema.json` | Describe only what exists in the screens; map to components and bind to assets |
| ③ Asset board | Mockups | White-background, regular-grid composite | 1:1 extraction; only placement may change |
| ④ Asset extraction | Asset board | `*.png` + `asset_manifest.json` + preview | One file per asset; states split out; exported by script |
| ⑤ Code restoration | Mockups + Schema + assets | Previewable page | Structure follows the Schema; the mockup only calibrates visuals |

One rule applies end to end: **when upstream changes, downstream must change with it.** Back-fill the Schema the moment PNGs are extracted; if a mockup and the Schema disagree, fix the Schema first — never code around the conflict.

## Skills in this repository

| Skill | Location | Purpose |
| --- | --- | --- |
| `ui-effect-to-code-pipeline` | [`skills/ui-effect-to-code-pipeline/`](skills/ui-effect-to-code-pipeline/) | The five-stage flow and its delivery standards |

Reference files are loaded on demand and cost no context at rest:

- [`references/prompts.md`](skills/ui-effect-to-code-pipeline/references/prompts.md) — prompt templates per stage
- [`references/schema-spec.md`](skills/ui-effect-to-code-pipeline/references/schema-spec.md) — field-level Schema specification
- [`references/deliverables.md`](skills/ui-effect-to-code-pipeline/references/deliverables.md) — deliverables and directory layout

## Install

The directory name is the skill name. Copy the whole directory — a lone `SKILL.md` is not enough:

```bash
git clone https://github.com/one241/ui-effect-to-code.git
cp -R ui-effect-to-code/skills/ui-effect-to-code-pipeline ~/.codex/skills/
```

- **Codex**: `~/.codex/skills/` (see the official docs)
- **Other agents**: drop it into their skill directory; `SKILL.md` is the entry point
- `references/` and `agents/` are part of the flow; removing them breaks stages

## Invocation

Name the skill explicitly, or describe the task in natural language:

- generate screens, then a Schema, then restore the code
- run this set of mockups through to code
- start with the UI Schema / start with the asset board
- extract icons from the mockups, then rebuild the HTML

Hosts that support it can call `$ui-effect-to-code-pipeline` directly; the default prompt lives in [`agents/openai.yaml`](skills/ui-effect-to-code-pipeline/agents/openai.yaml).

## Layout

```text
skills/ui-effect-to-code-pipeline/
├── SKILL.md                  main flow: five stages, acceptance criteria, triggers
├── agents/openai.yaml        host integration: display name, summary, default prompt
└── references/
    ├── prompts.md            per-stage prompt templates
    ├── schema-spec.md        UI Schema specification
    └── deliverables.md       deliverables and directory conventions
```

## What the output looks like

Illustrative; names follow your project:

```text
output/
├── screens/          home.png  menu.png  cart.png  orders.png  profile.png
├── ui_schema.json
├── asset-board.png
├── assets/
│   ├── *.png                    transparent PNG assets
│   ├── asset_manifest.json      engineering input: assetId / file name / states
│   ├── manifest.json            extraction record: bbox / grid cell / order
│   └── preview.png              human review
└── index.html  styles.css
```

## Design decisions

1. **Single source of truth** — structure lives in `ui_schema.json` only. The mockup answers "does it look right"; the Schema answers "is it built right".
2. **Assets separated from structure** — what deserves an image gets one; what should be drawn in code stays in code. Both sides meet at `assetId`.
3. **Locate first, then batch** — the vision model only locates and attributes; final PNGs always come from a script so output is consistent at scale.
4. **States made explicit** — default / active / selected / out-of-stock / badge all land in the Schema instead of being improvised during restoration.
5. **Never invent design** — no modules that are absent from the mockups, no opportunistic "improvements" while restoring.

## Known limitations

- Skill bodies are written in Chinese; this repository ships bilingual READMEs and welcomes an English `SKILL.md`.
- Prompt templates use a food-ordering app as the running example; other categories need a new brief, though the flow itself is category-agnostic.
- Asset extraction needs a host with vision and image tooling; text-only hosts should stop after stage ②.
- Screens come from generative image models, so detail stability varies; always regenerate the asset board rather than reusing an old one.

## Contributing

Issues and PRs are welcome: new category templates, an English `SKILL.md`, extraction-script adapters. Before submitting, make sure there are no client names, real endpoints, credentials or absolute local paths.

## License

[MIT](LICENSE)
