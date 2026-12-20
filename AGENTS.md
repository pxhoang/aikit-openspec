# Agent Rules

- **Project:** `aikit-openspec` — Standalone OpenSpec `2.4+` Preset Collection
  used by `aikit` targets via `repo:` + `sha:`.
- **Commits:** `openspec(<scope>): <summary>` (`scope`: `presets`, `schemas`,
  `docs`), imperative lowercase, `<= 72` chars, no period.

## Rules

- `[MUST]` **Untouched legacy upstream schema:** Keep
  `schemas/superpowers-bridge/` unmodified from upstream
  `JiangWay/openspec-schemas` (tracking `VERSION`).
- `[MUST]` **Clean owned schemas:** Keep `schemas/aikit-superpowers/` in Simple
  English with LF line endings and OpenSpec `2.4+` native rules.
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
- Smoke-test `aikit-superpowers`, `superpowers`, and `spec-driven` presets in a
  temporary project using `openspec validate --all --strict`.
