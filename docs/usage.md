# Usage

## Use One Skill

Copy a skill directory into your OpenClaw skills directory and invoke it by task intent.

Example:

```text
skills/onion-english-tutor/
```

Use it when you want to read a satirical article, compare it with real-world context, and extract useful English expressions.

## Use The Literature Workflow

1. Use `literature-retrieval` to collect academic metadata.
2. Use `literature-import` to import local PDFs or bibliographic files, normalize records, and remove duplicates.
3. Use `paper-deep-parse` on high-priority papers.
4. Use `literature-compare` to produce comparison axes, method clusters, and a review outline.
5. Use `tianjin-daye` to review the outline before turning it into a formal report.

## Recommended Output Style

Prefer structured outputs:

- retrieval plan
- normalized paper list
- duplicate report
- reading queue
- reading cards
- comparison table
- review outline
- open questions

This keeps the workflow debuggable and avoids turning every step into a long unstructured essay.

## Local Files

Keep these outside Git:

- local memory files
- private user profile files
- downloaded papers
- generated reports
- service credentials
- temporary compilation files
