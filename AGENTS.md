# Agent Rules

- **Project:** `aikit-openspec` — Standalone OpenSpec `2.4+` Preset Collection
  used by `aikit` targets via `repo:` + `sha:`.
- **Commits:** `openspec(<scope>): <summary>` (`scope`: `presets`, `schemas`,
  `docs`), imperative lowercase, `<= 72` chars, no period.

## Rules

- `[MUST]` **Untouched legacy upstream schema:** Keep
  `schemas/superpowers-bridge/` and `presets/superpowers.yaml` unmodified for
  existing targets.
- `[MUST]` **Repo-agnostic owned schemas:** Keep `schemas/aikit-superpowers/`
  free of `aikit` doc paths (`AGENTS.md`, `docs/system.md`, `docs/memory.md`,
  `docs/decisions/`) and free of `aiworks` engineering rules (style,
  `.env.test`, E2E, hardware), using LF line endings.
- `[MUST]` **Thin, non-duplicating presets:** Keep `presets/aikit-superpowers.yaml`
  and `presets/spec-driven.yaml` limited to `aikit` project-brain glue
  (`AGENTS.md`, `docs/system.md`, `docs/memory.md`, `Constitution Check`,
  `AGENTS.md` rule pointers, and archive curation). Never repeat `schema.yaml`
  mechanics or copy `aiworks` engineering rules (`Simple English`, `.env.test`,
  `test-e2e.md`).
- `[MUST]` **Route rules through `AGENTS.md` only:** Never hardcode
  `.agents/rules/` or `~/.claude/` inside `presets/*.yaml`.
- `[MUST]` **Quote YAML colon-space:** Wrap any `rules:` or `guidance:` item
  containing a colon-space in double quotes so OpenSpec YAML parsing succeeds.
- `[MUST]` **Simple English:** Write new docs, comments, and replies in short
  sentences with common words.
- `[MUST NOT]` **No secrets or lab data:** Never commit internal IPs,
  hostnames, ports, tokens, keys, or hardware IDs.

## Verify

- Run `markdownlint` on `README.md`, `AGENTS.md`, `CLAUDE.md`, and
  `schemas/aikit-superpowers/templates`.
- Smoke-test `aikit-superpowers` and `spec-driven` presets in temporary
  projects using `openspec validate --all --strict`.
