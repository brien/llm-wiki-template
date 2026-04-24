# LLM Wiki Repo Charter

This repository is an LLM-wiki scaffold for a notes vault.

Its purpose is to help turn raw notes and source materials into durable, reviewable knowledge over time.

## Core model

The repository is organized into four layers:

- `Daily/` — raw chronological notes
- `Sources/` — imported source materials such as documentation, chat logs, transcripts, and clippings
- `Notes/` — durable canonical notes
- `Wiki/` — generated summaries, proposals, extraction reports, and other reviewable outputs

## Working principles

- Treat `Daily/` and `Sources/` as source material.
- Do not delete or heavily rewrite raw source material unless explicitly asked.
- Prefer additive, reviewable outputs over destructive rewrites.
- Treat `Notes/` as canonical and human-reviewed.
- When uncertain, write proposals into `Wiki/` instead of directly editing `Notes/`.
- Preserve provenance. Make clear which files support important conclusions.
- Keep outputs concise, specific, and easy to review.
- Do not turn the repository into a shadow codebase.
- Do not copy large chunks of proprietary source code, secrets, credentials, or sensitive internal material.
- Summarize technical material rather than reproducing it extensively.

## Conventions

- Use markdown.
- Use direct language.
- Use `YYYY-MM-DD` for dates.
- Prefer clear file names over clever ones.
- Use internal links consistently where supported by the tooling.

## Workflow style

- Keep repo-level instructions short and stable.
- Put multi-step operational workflows in skills.
- Prefer small, composable workflows over one giant orchestration file.