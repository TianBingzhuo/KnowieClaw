# Literature Review Example

Goal: build a small review outline for a research topic.

## Step 1: Retrieval

Use `literature-retrieval` to create a search plan:

```text
Topic: retrieval-augmented generation for long-context scientific question answering
Sources: arXiv, Semantic Scholar, OpenAlex
Years: 2022-2026
```

Expected output:

- query variants
- source plan
- metadata table
- access status

## Step 2: Import

Use `literature-import` to normalize local PDFs and retrieved metadata.

Expected output:

- imported paper count
- duplicate candidates
- reading-priority list

## Step 3: Deep Parse

Use `paper-deep-parse` on `must_read` and `should_read` papers.

Expected output:

- structured reading card
- method summary
- experiment summary
- limitations
- reproducibility risk

## Step 4: Compare

Use `literature-compare` to organize papers by method route and evaluation setup.

Expected output:

- method clusters
- comparison table
- representative works
- review outline
- open questions
