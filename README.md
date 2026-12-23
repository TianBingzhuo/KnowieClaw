# KnowieClaw

> **许可证变更 · MITNC-1.0**　从本版起，指定技能入口和工作流文档中的自有内容由 Apache-2.0 调整为 MITNC-1.0。本次变更不含OpenClaw 模板及其上游部分、示例、引用、外部工具和未列材料。 [许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for original contributions to the listed skill entry points and workflow documents. This change excludes OpenClaw templates and upstream portions, examples, quotes, external tools and unlisted files. [Licence](LICENSES/LicenseRef-MITNC-1.0.txt) · [Scope](LICENSE_SCOPE.md)

KnowieClaw is an OpenClaw workspace for academic reading, literature-review preparation, English learning from satirical news, and command-line tutoring for research software.

KnowieClaw 是一套面向 OpenClaw 的个人技能配置：它把文献检索、文献导入、单篇论文深读、多文献比较、洋葱新闻英语精读、科研软件命令行教学和草稿把关拆成独立 skills，方便按任务组合使用。

## One paragraph, two tasks · 同一段话，两种读法

Try this fictional research note with the reading and review skills.

> A student timed one cold start at 620 ms. After enabling caching, the student timed one warm start at 140 ms and attributed the entire difference to caching.

| Task | Example of what to look for |
|---|---|
| `paper-deep-parse` | Record both measurements and the change in starting conditions. |
| `tianjin-daye` | Ask for repeated cold and warm runs with caching both enabled and disabled. |

同一段虚构记录，精读时先找出 620 ms 和 140 ms 分别测了什么。评审时再追问，缓存和冷热启动同时变了，怎样才能区分各自的影响？

These are illustrative reading targets. Outputs depend on the model and its setup. Use synthetic notes to try the templates before supplying any unpublished material.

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

## Local State And Credentials

The workspace definitions and skills are reusable; machine-specific state is not. Local memories, raw sessions, generated outputs, and installed tool packages should stay in the local OpenClaw workspace rather than being committed with the template.

Credentials for OCR, cloud APIs, or other services belong in environment variables or an ignored local `.env` file. The checked-in examples use placeholders only.

See `docs/openclaw-workspace.md` for the role of each workspace file and the recommended local/private split.

## Maintenance and contributions · 维护与贡献

The maintainer has limited time and uses AI tools for maintenance and occasional refactoring. Bug reports, fixes, tests, documentation and other useful improvements are welcome through issues and pull requests. The maintainer aims to review contributions and prioritize changes that fit the project and are easy to verify. Use fictional examples to show how a skill should behave. Keep local memory, raw sessions, unpublished papers, credentials and material you cannot share out of submissions. There is no fixed review or release schedule, and not every pull request can be merged.

维护者时间有限，会借助 AI 工具按需维护和重构。欢迎通过 Issue 反馈问题，也欢迎提交修复、测试、文档等改进 PR。维护者会尽量审阅，优先合并符合项目方向、便于验证的改进。请用虚构示例说明技能的预期行为。不要提交本地记忆、原始会话、未公开论文、凭据或无权分享的材料。回复和发布没有固定时间，也无法保证每个 PR 都会合并。

## License

See [LICENSE_SCOPE.md](LICENSE_SCOPE.md) for the listed MITNC-1.0 materials, and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for OpenClaw. Unlisted original content previously offered under Apache-2.0 stays under that licence.

Third-party services, papers, course templates, vendor files, and installed skills keep their original licenses and should not be copied into this repository without review.
