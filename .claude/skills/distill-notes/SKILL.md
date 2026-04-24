---
name: distill-notes
description: Ingest selected raw notes or source files into a reviewable summary without modifying the sources.
---

Read one or more selected files from `Daily/` and/or `Sources/`.

Write a markdown report to `Wiki/` that includes:

1. Source files processed
2. Short summary
3. Key topics
4. People mentioned
5. Projects, systems, or processes mentioned
6. Decisions
7. Open questions
8. Durable note candidates
9. Proposed canonical updates

## Constraints

- Never delete or rewrite the source files.
- Do not directly update `Notes/` unless explicitly asked.
- Preserve provenance.
- Prefer concise summaries over exhaustive rewriting.
- Do not copy large chunks of proprietary material.