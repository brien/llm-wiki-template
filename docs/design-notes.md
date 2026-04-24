# Design Notes

## Purpose of this repo

This repo exists to capture and evolve the method for running an LLM wiki, separate from any specific live notes vault.

It is not a strict upstream dependency. It is a design lab and reference implementation.

## Current assumptions

- `AGENTS.md` is the canonical cross-agent charter.
- `CLAUDE.md` and `.github/copilot-instructions.md` are thin adapters.
- Workflows belong in skills.
- `Wiki/` is the safe default output zone.
- Canonical notes should remain reviewable and conservative early on.

## Open questions

- When should `Notes/` be split into subfolders, if ever?
- When do `index.md` and `log.md` become worth adding?
- Should provenance live in frontmatter, body text, or both?
- Which workflows are generic enough to belong in the template?