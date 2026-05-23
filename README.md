# KnowieClaw

KnowieClaw is an OpenClaw workspace for academic reading, literature-review preparation, English learning from satirical news, and command-line tutoring for research software.

KnowieClaw 是一套面向 OpenClaw 的个人技能配置：它把文献检索、文献导入、单篇论文深读、多文献比较、洋葱新闻英语精读、科研软件命令行教学和草稿把关拆成独立 skills，方便按任务组合使用。

## What Is Inside

At the workspace root, the OpenClaw runtime files define the agent's operating rules, voice, first-run bootstrap, heartbeat policy, user template, and local tool-note template:

```text
AGENTS.md
SOUL.md
IDENTITY.md
USER.md
TOOLS.md
HEARTBEAT.md
BOOTSTRAP.md
```

The `skills/` directory provides the reusable task skills:

| Skill | Purpose |
|---|---|
| `literature-retrieval` | Search academic sources such as arXiv, Crossref, Semantic Scholar, OpenAlex, and PubMed. |
| `literature-import` | Import local papers, normalize metadata, detect duplicates, and build a reading queue. |
| `paper-deep-parse` | Parse a single paper and generate structured reading cards. |
| `literature-compare` | Compare multiple papers, organize method clusters, and draft review outlines. |
| `onion-english-tutor` | Read satirical news as English-learning material, with context and expression notes. |
| `software-cli-tutor` | Teach and generate command-line workflows for research and experiment software. |
| `tianjin-daye` | Review plans, outlines, drafts, and technical ideas as a blunt but constructive reviewer. |

## Workflow

```text
topic / local papers
  -> literature-retrieval
  -> literature-import
  -> paper-deep-parse
  -> literature-compare
  -> review outline / reading cards / action list
```

The skills share a common schema in `docs/schema.md`, so outputs from one stage can be consumed by the next stage.

## Repository Layout

```text
skills/
  literature-retrieval/
  literature-import/
  paper-deep-parse/
  literature-compare/
  onion-english-tutor/
  software-cli-tutor/
  tianjin-daye/
docs/
  schema.md
  literature-review-workflow.md
  openclaw-workspace.md
  architecture.md
  usage.md
  security.md
examples/
  literature-review-example.md
  onion-english-example.md
```

## Install Or Reuse

Use it in either of two ways:

- Clone the repository as an OpenClaw workspace when you want the full agent behavior, runtime files, and skills together.
- Copy any folder under `skills/` into another OpenClaw skills directory when you only want a specific skill.

The skills are intentionally text-first: most of the value is in task framing, workflow boundaries, structured outputs, and review discipline.

For the complete literature-review flow, start from `docs/literature-review-workflow.md`.

## Safety

This repository keeps the public-safe OpenClaw runtime files and skills. It intentionally excludes local memories, temporary build products, generated reports, credentials, API keys, raw sessions, and third-party installed tool packages.

If you add OCR, cloud API, or external-service integrations later, keep credentials in environment variables or local `.env` files that are ignored by Git.

See `docs/openclaw-workspace.md` for the workspace file map and what should stay private.

## License

Unless otherwise stated, the content authored for this repository is released under the Apache License 2.0.

Third-party services, papers, course templates, vendor files, and installed skills keep their original licenses and should not be copied into this repository without review.
