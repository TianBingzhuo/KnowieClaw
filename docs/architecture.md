# Architecture

KnowieClaw treats an AI workspace as a set of small, composable skills instead of one large prompt.

## Design Principles

- Keep each skill responsible for one job.
- Use a shared schema for handoff between literature skills.
- Separate retrieval, import, parsing, comparison, and final writing.
- Keep reviewer skills separate from executor skills.
- Keep public-safe workspace runtime files versioned, while keeping local memory, private overrides, and credentials out of the public repository.

## Skill Groups

### Literature Workflow

```text
literature-retrieval
  -> literature-import
  -> paper-deep-parse
  -> literature-compare
```

This group is for turning scattered sources into structured paper records, reading cards, comparison tables, and review outlines.

### Learning And Tooling

- `onion-english-tutor`: uses satirical news to teach English expressions, cultural context, and satire mechanisms.
- `software-cli-tutor`: maps software goals to version-aware command-line steps and explains them to the user.

### Review

- `tianjin-daye`: reviews plans and drafts, points out vague parts, and suggests concrete fixes.

## Data Contract

`docs/schema.md` defines shared objects such as `Paper`, `SourceRecord`, `DocumentAsset`, `PaperInsight`, `ReadingCard`, `ComparisonTable`, and `ResearchOutline`.

Markdown outputs are for human reading. Structured objects should remain the source of truth when building automation around the workflow.
