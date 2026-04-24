# llm-wiki-template

A reusable, agent-agnostic scaffold for building an LLM-maintained wiki over a notes vault. Inspired by Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern.

This repository does not contain real notes. It captures the method:

- separate raw inputs from durable notes
- keep machine-generated output in a safe reviewable area
- use thin tool-specific adapter files
- keep multi-step workflows in skills
- prefer additive, reviewable synthesis over destructive rewrites

## Intended folder model

- `Daily/` — raw chronological notes
- `Sources/` — imported material such as docs, chats, transcripts, clippings
- `Notes/` — durable canonical notes
- `Wiki/` — agent-generated summaries, proposals, and reports

## Instruction files

- `AGENTS.md` — canonical cross-agent repo charter
- `CLAUDE.md` — Claude Code adapter
- `.github/copilot-instructions.md` — GitHub Copilot adapter

## Skills

- `distill-notes` — distill selected raw sources into a reviewable summary